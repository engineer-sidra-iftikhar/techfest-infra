# FJWU Tech Fest Infrastructure

## Architecture
```mermaid
graph TD
  U[User] --> ALB[Application Load Balancer]
  ALB --> W1[web-1, us-east-1a]
  ALB --> W2[web-2, us-east-1b]
  A[Ansible] --> W1
  A --> W2
  T[Terraform] --> S[(S3 remote state)]
```

## Decisions
- Network: VPC 10.0.0.0/16 with two public subnets (10.0.1.0/24, 10.0.2.0/24) in two AZs.
- Web server: Nginx. The page is sent with the Ansible copy module.
- Security: SSH only from my IP, HTTP open. Keys and tfvars are in .gitignore.
- Cost: t3.micro instances, destroyed after use.
- Extra feature: GitHub Actions runs terraform validate.

## Run
1. cd terraform && terraform init && terraform apply
2. Update ansible/inventory.ini with the output IPs
3. cd ../ansible && ansible-playbook -i inventory.ini playbook.yml
4. cd ../terraform && terraform destroy
