# Terraform EC2 + VPC + Security Group

This Terraform project creates:

- One VPC
- One public subnet
- Internet gateway
- Public route table and association
- Security group
- One Amazon Linux 2023 EC2 instance
- Optional nginx test page on port 80

## Usage

```powershell
terraform init
terraform plan
terraform apply
```

To customize values:

```powershell
Copy-Item terraform.tfvars.example terraform.tfvars
```

Then edit `terraform.tfvars`.

## SSH Access

SSH is disabled by default because `ssh_cidr_blocks` is empty.

To enable SSH, set an existing EC2 key pair name and restrict access to your public IP:

```hcl
key_name        = "my-keypair"
ssh_cidr_blocks = ["203.0.113.10/32"]
```

Avoid using `0.0.0.0/0` for SSH.

## Cleanup

```powershell
terraform destroy
```
