# Suggested Next Steps

After every scan (surface or `--godeep`), AWSault generates context-aware AWS CLI commands for every service where at least one API call succeeded. This tells you exactly what to try next without having to look up CLI syntax yourself.

## How it works

AWSault maintains a mapping of 240+ suggested commands across all 121 supported services. When a service returns at least one OK call, the relevant commands are shown with:

- The correct `--profile` flag (matching the profile you used)
- The correct `--region` flag (matching the region you scanned)
- The actual account ID where applicable (e.g., for listing public snapshots)

Commands are grouped by service and include a short description of what each one does.

## Example output

```
--------------------------------------------------
SUGGESTED NEXT STEPS

  Based on your scan results, here are commands to investigate further.

  EC2 (1/27 calls OK)
    # List your own EC2 snapshots
    aws ec2 describe-snapshots --owner-ids self --profile staging --region us-east-1
    # List public snapshots from this account
    aws ec2 describe-snapshots --owner-ids 123456789012 --include-deprecated --profile staging
    # Try describing snapshots across other regions
    aws ec2 describe-snapshots --owner-ids self --region us-west-2 --profile staging

  DYNAMODB (1/5 calls OK)
    # List DynamoDB tables
    aws dynamodb list-tables --profile staging --region us-east-1
    # Describe a table (keys, indexes, encryption)
    aws dynamodb describe-table --table-name <table-name> --profile staging --region us-east-1
    # Sample data from a table
    aws dynamodb scan --table-name <table-name> --max-items 10 --profile staging --region us-east-1

  S3 (FULL ACCESS)
    # List all S3 buckets
    aws s3 ls --profile staging
    # List contents of a specific bucket
    aws s3 ls s3://<bucket-name> --recursive --profile staging
    # Check bucket policy
    aws s3api get-bucket-policy --bucket <bucket-name> --profile staging
```

## What gets suggested

Commands are tailored to each service. High-value services get more suggestions focused on post-exploitation:

| Service | Examples of what gets suggested |
|---------|-------------------------------|
| EC2 | Snapshots (self + public), instances, security groups, user data, key pairs |
| S3 | Bucket listing, contents, policies, ACLs, public access blocks |
| IAM | Users, roles, policies, credential reports, account authorization details |
| Lambda | Functions, env vars (secrets), layers, code downloads |
| RDS | Instances (public access check), snapshots (public sharing check) |
| Secrets Manager | List secrets, read secret values |
| SSM | Parameters (with decryption), managed instances, command execution |
| ECS | Clusters, task definitions (secrets in env vars) |
| CloudTrail | Trails, status, event lookups |
| CodeBuild | Projects (env vars may contain secrets) |
| ECR | Repositories, images, login tokens |
| Glue | Connections (JDBC credentials), dev endpoints |
| CloudFormation | Stacks, outputs/parameters (secrets), templates |

Lower-value services still get basic listing commands so you have a complete picture.

## Suggestions vs. identity recon next steps

AWSault generates two types of suggested commands:

1. **Scan-based suggestions** (this page) — generated from the surface scan results. These fire for every service with OK calls, regardless of whether you ran `--godeep`. They tell you what to investigate based on what permissions you have.

2. **Identity recon suggestions** (see [Identity Recon](Identity-Recon)) — generated from the identity permission map during `--godeep`. These are more targeted: privilege escalation commands, role assumption, and resource-specific access based on your actual policy statements.

Both appear at the end of the scan output. The identity recon suggestions are inside the IDENTITY PERMISSION MAP section. The scan-based suggestions appear in a separate SUGGESTED NEXT STEPS section.

## Multi-region scans

When using `--all-regions`, the suggestions use the combined results across all regions. The `--region` flag is omitted from commands since you've already scanned all regions and the commands work in any region.

## Extending

To add suggestions for a new service or new commands for an existing service, edit `src/awsault/recon/suggestions.py`. Each entry maps a service name to a list of `(api_method, description, command_template)` tuples. Templates support `{profile}`, `{region}`, `{p}` (both), and `{account_id}` placeholders.
