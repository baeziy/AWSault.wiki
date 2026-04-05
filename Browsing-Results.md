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
