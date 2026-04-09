# Extending AWSault

AWSault is designed to be easily extensible. Each component has a clear registration pattern — write a function, add it to a dict.

## Adding a new service

**File:** `src/awsault/services.py`

Add an entry to the relevant category dict. The scanner picks it up automatically.

```python
# Example: adding AWS AppMesh
"appmesh": {
    "client": "appmesh",
    "calls": [
        {"method": "list_meshes", "key": "meshes", "paginate": True},
        {"method": "list_virtual_services", "key": "virtualServices"},
    ],
},
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `client` | Yes | The boto3 client name (what you'd pass to `boto3.client()`) |
| `global` | No | Set to `True` for region-independent services (IAM, S3, etc.) |
| `calls` | Yes | List of API call definitions |

### Call definition fields

| Field | Required | Description |
|-------|----------|-------------|
| `method` | Yes | The boto3 method name in snake_case |
| `key` | Yes | Response dict key containing the data, or `None` to capture the full response |
| `paginate` | No | Set to `True` if a boto3 paginator exists for this method |
| `params` | No | Dict of fixed parameters to pass with every call |

### Tips

- Only add **read-only** API calls (List, Get, Describe)
- Check if the method supports pagination: `boto3.client('service').can_paginate('method_name')`
- The `key` field should match the response structure. Check the [boto3 docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) for the exact response shape
- Test with `awsault --services your_service --verbose` to verify

## Adding a new deep enumeration chain

**File:** `src/awsault/recon/deep.py`

### Step 1: Write the chain function

```python
def chain_appmesh(session, quick_results):
    """Pull detailed mesh configurations."""
    results = {}
    
    # Get data from the surface scan
    meshes = _get_quick_data(quick_results, "appmesh", "list_meshes")
    if not meshes:
        return results
    
    client = session.client("appmesh")
    
    for mesh in meshes:
        mesh_name = mesh.get("meshName")
        if not mesh_name:
            continue
        
        detail = _try(lambda: client.describe_mesh(meshName=mesh_name))
        if detail:
            results[mesh_name] = detail
    
    return results
```

### Step 2: Register it

Add the function to the `CHAINS` dict at the bottom of `deep.py`:

```python
CHAINS = {
    "s3": chain_s3,
    "iam_users": chain_iam_users,
    # ... existing chains ...
    "appmesh": chain_appmesh,  # new
}
```

### Helper functions available

| Function | Description |
|----------|-------------|
| `_try(func, default=None)` | Run a callable and swallow exceptions. Returns `default` on failure. |
| `_get_quick_data(quick, service, method)` | Extract data from surface scan results for a given service and method |

### Tips

- Chain functions receive `(session, quick_results)` and return a dict
- Use `_try()` for optional API calls that may be denied
- Chains run in parallel — don't share mutable state between chains
- Keep chains focused on one service or resource type

## Adding a new security audit rule

**File:** `src/awsault/recon/audit.py`

### Step 1: Write the rule function

```python
def _rule_appmesh_encryption(quick, deep, findings):
    """Check AppMesh virtual services for missing TLS."""
    mesh_data = deep.get("appmesh", {})
    
    for mesh_name, detail in mesh_data.items():
        spec = detail.get("mesh", {}).get("spec", {})
        egress = spec.get("egressFilter", {}).get("type", "")
        
        if egress == "ALLOW_ALL":
            findings.append(Finding(
                severity="MEDIUM",
                service="appmesh",
                resource=mesh_name,
                title="Mesh allows all egress traffic",
                detail=f"Mesh '{mesh_name}' egress filter is ALLOW_ALL",
                recommendation="Set egress filter to DROP_ALL and explicitly allow required traffic",
            ))
```

### Step 2: Register it

Add the function to the `_ALL_RULES` list:

```python
_ALL_RULES = [
    _rule_s3_public,
    _rule_sg_open,
    # ... existing rules ...
    _rule_appmesh_encryption,  # new
]
```

### Rule function signature

```python
def _rule_name(quick_results, deep_results, findings_list):
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `quick` | dict | Surface scan results (service → ServiceResult) |
| `deep` | dict | Deep enumeration results (chain_name → data) |
| `findings` | list | Mutable list — append `Finding` objects to it |

### Finding fields

| Field | Description |
|-------|-------------|
| `severity` | CRITICAL, HIGH, MEDIUM, LOW, or INFO |
| `service` | AWS service name |
| `resource` | Specific resource identifier |
| `title` | Short description of the issue |
| `detail` | Longer explanation |
| `recommendation` | How to fix it |

## Adding a new loot source

**File:** `src/awsault/recon/loot.py`

### Step 1: Write the extractor function

```python
def _loot_amplify(session):
    """Extract environment variables from Amplify apps."""
    results = []
    try:
        amp = session.client("amplify")
        apps = amp.list_apps().get("apps", [])
        for app in apps:
            branches = amp.list_branches(appId=app["appId"]).get("branches", [])
            for branch in branches:
                env = branch.get("environmentVariables", {})
                if env:
                    results.append({
                        "Source": "Amplify",
                        "AppName": app.get("name"),
                        "Branch": branch.get("branchName"),
                        "Variables": env,
                    })
    except Exception:
        pass
    return results
```

### Step 2: Register it

Add the function to the `LOOT_SOURCES` dict:

```python
LOOT_SOURCES = {
    "SecretsManager": _loot_secrets_manager,
    "SSM Parameters": _loot_ssm,
    # ... existing sources ...
    "Amplify Env": _loot_amplify,  # new
}
```

### Tips

- Extractor functions receive a boto3 `session` and return a list of dicts
- Each dict should have a `"Source"` field matching the registry key
- Wrap everything in try/except — if you don't have access, return an empty list
- Functions run in parallel with other extractors
- Include a `"Readable"` boolean field if the source involves attempting to read protected values

## Adding suggested next-step commands

**File:** `src/awsault/recon/suggestions.py`

Add entries to the `_SUGGESTIONS` dict. Each service maps to a list of `(method, description, command_template)` tuples.

```python
"appmesh": [
    ("list_meshes", "List App Mesh meshes",
     "aws appmesh list-meshes {p}"),
    ("list_meshes", "Describe a mesh",
     "aws appmesh describe-mesh --mesh-name <mesh-name> {p}"),
],
```

### Template placeholders

| Placeholder | Expands to |
|-------------|------------|
| `{profile}` | `--profile <name>` or empty |
| `{region}` | `--region <name>` or empty |
| `{p}` | `{profile} {region}` combined |
| `{account_id}` | The AWS account ID |

### Tips

- The `method` field must match a method name from `services.py` — the suggestion only fires if that method returned OK
- Focus on post-exploitation value: what would a pentester want to try next?
- High-value services (IAM, EC2, S3, Lambda, RDS, etc.) should have more detailed suggestions
- Commands should be read-only by default

## Testing your changes

```bash
# test a new service
awsault --services your_service --verbose

# test deep enumeration
awsault --services your_service --godeep --verbose

# test with specific credentials
awsault --profile test --services your_service --godeep

# verify output formats
awsault --godeep --output test.html
awsault --godeep --output test.json
```

## Code conventions

- Use `_try()` for API calls that may fail due to permissions
- Keep functions focused — one chain per service, one rule per check category
- Use `_safe()` or `_serial()` for datetime/bytes serialization
- Follow the existing naming patterns (`chain_*`, `_rule_*`, `_loot_*`)
- All API calls should be read-only
