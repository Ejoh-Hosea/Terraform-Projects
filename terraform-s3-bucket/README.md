# Terraform AWS S3 Bucket Infrastructure

## Project Overview

This project demonstrates how to provision and manage secure AWS S3 infrastructure using Terraform.

Infrastructure as Code (IaC) allows cloud resources to be defined, deployed, modified, and destroyed through configuration files rather than manual provisioning.

The project creates an Amazon S3 bucket with versioning, server-side encryption, and public access protection enabled.

## Architecture

Terraform uses the official AWS provider to provision and configure the following resources:

- Amazon S3 Bucket
- S3 Bucket Versioning
- S3 Server-Side Encryption Configuration
- S3 Public Access Block

## Project Structure

```text
terraform-s3-project/
│
├── provider.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── .gitignore
└── README.md
```

## AWS Resources

### 1. S3 Bucket

Resource: `aws_s3_bucket`

Creates an Amazon S3 bucket using a globally unique bucket name supplied through a Terraform variable.

The bucket is also configured with resource tags to identify its name, environment, and management tool.

### 2. Bucket Versioning

Resource: `aws_s3_bucket_versioning`

Enables versioning on the S3 bucket.

Versioning maintains multiple versions of objects, helping protect against accidental deletion and overwriting.

### 3. Server-Side Encryption

Resource: `aws_s3_bucket_server_side_encryption_configuration`

Enables default server-side encryption using SSE-S3.

The encryption algorithm is AES256, which uses Amazon S3-managed encryption keys to encrypt objects at rest.

### 4. Public Access Block

Resource: `aws_s3_bucket_public_access_block`

Enables all four public access protection settings:

- `block_public_acls`
- `block_public_policy`
- `ignore_public_acls`
- `restrict_public_buckets`

These settings help prevent unauthorized public access to the bucket.

## Terraform Concepts Demonstrated

This project covers several fundamental Terraform concepts:

- **Providers:** Configuring Terraform to communicate with AWS.
- **Resources:** Defining infrastructure components.
- **Variables:** Making configurations reusable and customizable.
- **Outputs:** Displaying useful information about deployed resources.
- **Resource References:** Referencing attributes of other Terraform resources.
- **Dependencies:** Understanding implicit resource dependencies.
- **Terraform State:** Tracking deployed infrastructure.
- **Execution Plans:** Reviewing infrastructure changes before deployment.
- **Infrastructure Lifecycle:** Creating, updating, and destroying resources.

## Prerequisites

Before deploying this project, ensure you have:

- An AWS account.
- Terraform CLI (version 1.5.0 or later).
- AWS CLI.
- Configured AWS credentials with appropriate S3 permissions.

AWS CloudShell can also be used to execute the Terraform commands.

## Configuration

Update the `terraform.tfvars` file with your desired configuration:

```hcl
aws_region  = "us-east-1"
bucket_name = "your-globally-unique-bucket-name"
environment = "dev"
```

**Note:** S3 bucket names must be globally unique across all AWS accounts.

## Deployment Instructions

### 1. Initialize Terraform

Downloads the required providers and initializes the working directory.

```bash
terraform init
```

### 2. Format Configuration

Formats Terraform configuration files.

```bash
terraform fmt
```

### 3. Validate Configuration

Checks the configuration for syntax and consistency errors.

```bash
terraform validate
```

### 4. Preview Infrastructure Changes

Displays the resources Terraform intends to create or modify.

```bash
terraform plan
```

Expected initial result:

```text
Plan: 4 to add, 0 to change, 0 to destroy.
```

### 5. Deploy Infrastructure

Creates the configured AWS resources.

```bash
terraform apply
```

Review the execution plan and enter `yes` to confirm deployment.

### 6. View Terraform Outputs

Displays the bucket name, ARN, and AWS region.

```bash
terraform output
```

## Infrastructure Verification

Use the AWS CLI to independently verify the deployed resources.

### Verify S3 Bucket

```bash
aws s3 ls
```

### Verify Bucket Versioning

```bash
aws s3api get-bucket-versioning \
  --bucket YOUR_BUCKET_NAME
```

### Verify Server-Side Encryption

```bash
aws s3api get-bucket-encryption \
  --bucket YOUR_BUCKET_NAME
```

### Verify Public Access Protection

```bash
aws s3api get-public-access-block \
  --bucket YOUR_BUCKET_NAME
```

All four public access settings should return `true`.

## Updating Infrastructure

Terraform automatically detects configuration changes.

For example, changing the environment variable from `dev` to `staging` updates the bucket's Environment tag.

Run the following commands:

```bash
terraform plan
terraform apply
```

Terraform will identify and apply the required changes.

## Cleanup

To remove the infrastructure created by this project:

```bash
terraform destroy
```

Review the proposed changes and enter `yes` to confirm.

**Important:** If objects have been uploaded, empty the bucket, including all previous object versions and delete markers, before destroying it.

## Security Considerations

- Public access is blocked at the bucket level.
- Server-side encryption is enabled by default.
- AWS credentials should never be hardcoded into Terraform configuration files.
- Terraform state files should never be committed to public repositories.
- IAM permissions should follow the principle of least privilege.

## Learning Outcomes

After completing this project, you should understand how to:

1. Configure the AWS Terraform provider.
2. Provision AWS resources using HCL.
3. Define and reference Terraform variables.
4. Export resource attributes using outputs.
5. Understand implicit resource dependencies.
6. Initialize, validate, plan, and apply Terraform configurations.
7. Verify deployed infrastructure using AWS CLI.
8. Manage the infrastructure lifecycle using Terraform.

## Technologies Used

- Terraform
- AWS
- Amazon S3
- AWS CLI
- HashiCorp Configuration Language (HCL)
