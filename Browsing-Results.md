# Browsing Results

After any scan, results are saved locally. You can browse them without rescanning using `--show` and `--detail`.

## Where results are stored

Scan results are automatically saved to:

```
~/.awsault/last_scan.json
```

This file is overwritten on each new scan. It contains the full scan data including services, deep enumeration, findings, loot, and recon.

## Listing permissions (`--show`)

Use `--show` to list which API calls succeeded or were denied for a service:

```bash
# check IAM permissions
awsault --show iam

# check multiple services
awsault --show iam,s3,lambda

# check all services
awsault --show all
```

### Output format

For each service, `--show` displays three categories:

**Allowed** — API calls that succeeded, with the number of items returned:
```
ALLOWED:
  list_buckets                    5 items
  list_objects_v2                 23 items
  get_bucket_acl                  5 items
```

**Denied** — API calls blocked by IAM policy:
```
DENIED:
  put_bucket_policy               AccessDenied
  delete_bucket                   AccessDenied
```

**Errors** — API calls that failed for non-permission reasons:
```
ERRORS:
  list_multipart_uploads          NoSuchBucket
```

## Viewing result data (`--detail`)

Use `--detail` with `--show` to drill into the actual data returned by a specific API call:

```bash
# view the IAM users data
awsault --show iam --detail list_users

# view S3 buckets
awsault --show s3 --detail list_buckets

# view EC2 instances
awsault --show ec2 --detail describe_instances

# view Lambda functions
awsault --show lambda --detail list_functions
```

### Requirements

- `--detail` requires exactly **one service** in `--show` (not multiple, not `all`)
- The method name must match an API call that returned data (status: OK)
- Output is the full JSON response data for that call

### Example

```bash
$ awsault --show iam --detail list_users
```
```json
[
  {
    "UserName": "admin",
    "UserId": "AIDAEXAMPLE1",
    "Arn": "arn:aws:iam::123456789012:user/admin",
    "CreateDate": "2023-01-15T10:30:00+00:00",
    "PasswordLastUsed": "2024-03-20T14:22:00+00:00"
  },
  {
    "UserName": "developer",
    "UserId": "AIDAEXAMPLE2",
    "Arn": "arn:aws:iam::123456789012:user/developer",
    "CreateDate": "2023-06-01T08:00:00+00:00"
  }
]
```

## Browsing deep scan data

After a `--godeep` scan, you can revisit the identity recon, security findings, and extracted loot without rescanning.

### Identity recon (`--recon`)

View the full identity permission map: who you are, effective policies, assumable roles, and privilege escalation paths.

```bash
awsault --recon
```

Output includes:

- Identity info (user/role name, account ID, ARN, groups)
- All effective policies with their Allow/Deny statements and resources
- Alternate policy versions (if any exist)
- Assumable roles with their attached policies
- Privilege escalation paths with severity ratings
- Suggested next step commands you can copy-paste

### Security findings (`--findings`)

View all security audit findings from the last scan, sorted by severity:

```bash
awsault --findings
```

Output is a table with severity, service, resource, and finding description, followed by a severity summary count.

### Extracted loot (`--loot`)

View extracted secrets and credentials with their actual values:

```bash
awsault --loot
```

Output shows each loot source (Secrets Manager, SSM, Lambda env vars, etc.) with the items found and their readable values.

### Combining views

You can combine any of these flags in a single command:

```bash
# view recon and findings together
awsault --recon --findings

# view everything at once
awsault --recon --findings --loot
```

## Reading policy and role documents (`--policy`)

Use `--policy` to fetch the full raw JSON document of any policy or role directly from AWS. AWSault automatically detects whether the name is an inline policy, managed policy, or role.

### Inline policy

```bash
awsault --policy AssumeRole
```

Output:
```
POLICY: AssumeRole
  Type:        inline
  Attached to: user/s3enum

  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": "sts:AssumeRole",
        "Resource": "arn:aws:iam::549936768638:role/AccountIDFromS3"
      }
    ]
  }
```

### Managed policy

```bash
awsault --policy AmazonS3ReadOnlyAccess
```

Output:
```
POLICY: AmazonS3ReadOnlyAccess
  Type:        AWS managed
  ARN:         arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
  Attached to: user/s3enum
  Version:     v1 (default)
  Available:   v1 (default), v2, v3

  {
    "Version": "2012-10-17",
    "Statement": [...]
  }

  Tip: awsault --policy AmazonS3ReadOnlyAccess --version v2
```

Use `--version` to read a specific version:

```bash
awsault --policy AmazonS3ReadOnlyAccess --version v2
```

### Role

If the name matches a role, AWSault shows both the trust policy and all attached policies:

```bash
awsault --policy AccountIDFromS3
```

Output:
```
ROLE: AccountIDFromS3
  ARN: arn:aws:iam::549936768638:role/AccountIDFromS3

  Trust Policy (who can assume this role):
  {
    "Version": "2012-10-17",
    "Statement": [...]
  }

  Attached Policies:

    > InlineDbAccess (inline)
    { ... }

    > AmazonEC2ReadOnlyAccess (AWS managed, v1)
    { ... }
```

### Access denied handling

If your credentials don't have permission to read a specific resource, AWSault tells you exactly which IAM action is missing:

```
  Trust Policy:
    Access denied -- your credentials don't have iam:GetRole permission

  Attached Policies:
    Inline policies: Access denied -- requires iam:ListRolePolicies
    Managed policies: Access denied -- requires iam:ListAttachedRolePolicies
```

### Reading multiple policies at once

Pass comma-separated names to read several policies in one command:

```bash
awsault --policy AssumeRole,ReadPolicy,DescribeSnapshots
```

Each one is resolved and displayed independently. If one isn't found, the others still show.

### Listing all policies (`--all-policies`)

Use `--all-policies` to dump every policy attached to the current user or role, both inline and managed:

```bash
awsault --all-policies
```

Output:
```
ALL POLICIES FOR: user/s3enum

  3 policies found (3 inline, 0 managed)

POLICY: AssumeRole
  Type:        inline
  Attached to: user/s3enum
  { ... }

POLICY: DescribeSnapshots
  Type:        inline
  Attached to: user/s3enum
  { ... }

POLICY: ReadPolicy
  Type:        inline
  Attached to: user/s3enum
  { ... }
```

If any listing permission is denied, AWSault tells you exactly which IAM action is missing.

### Using with a specific profile

```bash
awsault --policy AssumeRole --profile staging
awsault --all-policies --profile staging
```

## Exporting without rescanning

Use `--output` to export the last scan to a file without running a new scan:

```bash
awsault --output report.html
awsault --output report.json
awsault --output report.csv
```

See [Output Formats](Output-Formats) for details on each format.

## Limitations

- `--show` and `--output` cannot be used together in the same command
- `--detail` requires a single service in `--show`
- Only the most recent scan is available (previous scans are overwritten)
- If no scan has been run yet, `--show` will tell you to run a scan first
