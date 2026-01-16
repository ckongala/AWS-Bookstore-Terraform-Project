<div align="center">

# 📚 AWS Bookstore Infrastructure

### *Production-Grade AWS Infrastructure with Terraform*

[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://terraform.io)
[![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)

---

**A complete, production-ready AWS infrastructure for a bookstore inventory application, fully provisioned with Terraform. Features VPC networking, Application Load Balancer, DynamoDB, S3, CloudFront CDN, security monitoring, and more.**

[Architecture](#-architecture) •
[Features](#-features) •
[Quick Start](#-quick-start) •
[Infrastructure](#-infrastructure-components) •
[Deployment](#-deployment)

</div>

---

## 📑 Table of Contents

- [Architecture](#-architecture)
- [Features](#-features)
- [Infrastructure Components](#-infrastructure-components)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [Configuration](#-configuration)
- [Security Features](#-security-features)
- [Outputs](#-outputs)
- [Terraform Commands](#-terraform-commands)

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    AWS CLOUD                                                 │
├─────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                              │
│   ┌──────────────────┐                                                                      │
│   │     Route 53     │◄─────────────── www.domain.com                                       │
│   │       DNS        │◄─────────────── covers.domain.com                                    │
│   └────────┬─────────┘                                                                      │
│            │                                                                                 │
│            ▼                                                                                 │
│   ┌──────────────────┐         ┌──────────────────────────────────────────────────────┐    │
│   │   CloudFront     │         │                        VPC                            │    │
│   │      CDN         │         │                   (10.100.0.0/16)                     │    │
│   │  (Cover Images)  │         │                                                       │    │
│   └────────┬─────────┘         │   ┌─────────────────────────────────────────────┐    │    │
│            │                   │   │          Application Load Balancer          │    │    │
│            │                   │   │              (HTTPS:443)                     │    │    │
│            │                   │   │         ┌───────────────────────┐           │    │    │
│            │                   │   │         │   ACM Certificate     │           │    │    │
│            │                   │   │         └───────────────────────┘           │    │    │
│            │                   │   └───────────────────┬─────────────────────────┘    │    │
│            │                   │                       │                              │    │
│            ▼                   │                       ▼                              │    │
│   ┌──────────────────┐         │   ┌─────────────────────────────────────────────┐    │    │
│   │        S3        │         │   │              Subnet (AZ1)                   │    │    │
│   │  (Cover Images)  │         │   │           (10.100.1.0/24)                   │    │    │
│   │                  │         │   │                                             │    │    │
│   └──────────────────┘         │   │   ┌───────────────────────────────────┐     │    │    │
│                                │   │   │           EC2 Instance            │     │    │    │
│                                │   │   │     (Flask Inventory Server)      │     │    │    │
│                                │   │   │                                   │     │    │    │
│                                │   │   │   ┌─────────┐    ┌─────────┐     │     │    │    │
│                                │   │   │   │  Nginx  │    │  Flask  │     │     │    │    │
│                                │   │   │   │  :80    │    │  :8080  │     │     │    │    │
│                                │   │   │   └─────────┘    └─────────┘     │     │    │    │
│                                │   │   │                                   │     │    │    │
│                                │   │   └───────────────────────────────────┘     │    │    │
│                                │   │                                             │    │    │
│                                │   └─────────────────────────────────────────────┘    │    │
│                                │                                                       │    │
│                                │   ┌─────────────────────────────────────────────┐    │    │
│                                │   │              Subnet (AZ2)                   │    │    │
│                                │   │           (10.100.2.0/24)                   │    │    │
│                                │   │         (ALB High Availability)             │    │    │
│                                │   └─────────────────────────────────────────────┘    │    │
│                                │                                                       │    │
│                                └───────────────────────────────────────────────────────┘    │
│                                                      │                                       │
│                                                      ▼                                       │
│   ┌────────────────────────────────────────────────────────────────────────────────────┐   │
│   │                              BACKEND SERVICES                                       │   │
│   │                                                                                     │   │
│   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │   │
│   │   │   DynamoDB   │  │  CloudWatch  │  │  CloudTrail  │  │  GuardDuty   │          │   │
│   │   │  (Inventory) │  │   (Logs &    │  │   (Audit)    │  │  (Threat     │          │   │
│   │   │              │  │   Alarms)    │  │              │  │  Detection)  │          │   │
│   │   └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘          │   │
│   │                                                                                     │   │
│   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                             │   │
│   │   │     SNS      │  │  AWS Backup  │  │     IAM      │                             │   │
│   │   │ (Alerts)     │  │  (DynamoDB)  │  │   (Roles)    │                             │   │
│   │   └──────────────┘  └──────────────┘  └──────────────┘                             │   │
│   │                                                                                     │   │
│   └────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                              │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🖥️ Application Features

- 📚 **Book Inventory System** - Display books with cover images
- 🗄️ **DynamoDB Backend** - Serverless NoSQL database
- 🖼️ **Image CDN** - CloudFront for fast image delivery
- 🔒 **HTTPS Everywhere** - SSL/TLS with ACM certificates
- 🌐 **Custom Domain** - Route53 DNS management

</td>
<td width="50%">

### 🛡️ Infrastructure Features

- 🏗️ **Infrastructure as Code** - 100% Terraform managed
- 📊 **Multi-AZ ALB** - High availability load balancing
- 🔐 **Security Monitoring** - GuardDuty threat detection
- 📝 **Audit Logging** - CloudTrail for compliance
- ⏰ **Alerting** - CloudWatch alarms + SNS notifications
- 💾 **Automated Backups** - AWS Backup for DynamoDB

</td>
</tr>
</table>

---

## 🧩 Infrastructure Components

### Compute & Networking

| Resource | Description |
|:---------|:------------|
| **VPC** | Isolated network (10.100.0.0/16) |
| **Subnets** | 2 public subnets across AZs |
| **Internet Gateway** | Internet access for VPC |
| **Route Tables** | Routing to IGW |
| **Security Groups** | EC2 and ALB access control |
| **NACLs** | Network layer firewall |
| **EC2 Instance** | Ubuntu server running Flask app |

### Application Layer

| Resource | Description |
|:---------|:------------|
| **Application Load Balancer** | HTTPS termination, path-based routing |
| **Target Groups** | Nginx (80) and Flask (8080) |
| **ACM Certificates** | SSL/TLS for ALB and CloudFront |
| **Route53 Records** | DNS for www and covers subdomains |

### Data & Storage

| Resource | Description |
|:---------|:------------|
| **DynamoDB** | Book inventory table (ISBN13 key) |
| **S3 (Cover Images)** | Public bucket for book covers |
| **S3 (ALB Logs)** | Access and connection logs |
| **CloudFront** | CDN for cover images |

### Security & Monitoring

| Resource | Description |
|:---------|:------------|
| **GuardDuty** | Threat detection service |
| **CloudTrail** | API activity logging |
| **CloudWatch Logs** | Centralized logging |
| **CloudWatch Alarms** | Failed SSH authentication alerts |
| **SNS** | Email notifications for alarms |
| **IAM** | Instance profiles and policies |
| **AWS Backup** | Automated DynamoDB backups |

---

## 📋 Prerequisites

- [Terraform](https://terraform.io/downloads) >= 1.0
- [AWS CLI](https://aws.amazon.com/cli/) configured
- AWS Account with appropriate permissions
- Domain configured in Route53

### Required AWS Permissions

```
EC2, VPC, ALB, ACM, Route53, S3, CloudFront,
DynamoDB, CloudWatch, CloudTrail, GuardDuty,
SNS, IAM, Backup
```

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd AWS-Bookstore-Terraform-Project/inventory/terraform
```

### 2. Generate SSH Key Pair

```bash
# Run the key generation script
./keypairgen.sh

# Or manually create
mkdir -p ../etc
ssh-keygen -t rsa -b 4096 -f ../etc/ec2user -N ""
```

### 3. Configure Variables

Edit `terraform.tfvars`:

```hcl
region          = "us-east-1"
domain          = "yourdomain.com"
alarm_email     = "alerts@yourdomain.com"
route53_zone_id = "YOUR_ZONE_ID"
```

### 4. Initialize and Deploy

```bash
# Initialize Terraform
terraform init

# Preview changes
terraform plan

# Apply infrastructure
terraform apply
```

### 5. Access the Application

After deployment, Terraform will output:

```bash
# Get the outputs
terraform output

# Outputs:
# inventory_url = "http://<public-ip>:8080"
# alb_cname = "inventoy-tb-default-xxxxx.region.elb.amazonaws.com"
# covers_url = "https://covers.yourdomain.com"
```

---

## 📁 Project Structure

```
AWS-Bookstore-Terraform-Project/
│
├── 📁 inventory/
│   │
│   ├── 📁 terraform/                 # Main Terraform configuration
│   │   ├── 📄 main.tf                # EC2 instance and key pair
│   │   ├── 📄 variables.tf           # Input variables
│   │   ├── 📄 providers.tf           # AWS provider config
│   │   ├── 📄 terraform.tfvars       # Variable values
│   │   │
│   │   ├── 📄 network.tf             # VPC, Subnets, IGW, Routes, SG, NACL
│   │   ├── 📄 alb.tf                 # Application Load Balancer
│   │   ├── 📄 acm.tf                 # ACM certificates
│   │   ├── 📄 acm_alb.tf             # ALB-specific certificate
│   │   │
│   │   ├── 📄 dynamodb.tf            # DynamoDB table + data loading
│   │   ├── 📄 covers.tf              # S3, CloudFront, Route53 for images
│   │   ├── 📄 files.tf               # File uploads to S3
│   │   │
│   │   ├── 📄 iam.tf                 # IAM roles and policies
│   │   ├── 📄 cloudwatch.tf          # Logs, metrics, alarms
│   │   ├── 📄 cloudtrail.tf          # Audit logging
│   │   ├── 📄 guardduty.tf           # Threat detection
│   │   ├── 📄 backup.tf              # AWS Backup configuration
│   │   │
│   │   ├── 📄 image.tf               # AMI data source
│   │   ├── 📄 other_vpc.tf           # Additional VPC resources
│   │   └── 📄 keypairgen.sh          # SSH key generation script
│   │
│   ├── 📁 server/                    # Flask application
│   │   ├── 📄 inventory.py           # Main Flask app
│   │   ├── 📄 inventory_s.service    # Systemd service file
│   │   ├── 📄 deploygen.sh           # Deployment script
│   │   └── 📁 static/                # Static files (HTML, CSS, JS)
│   │
│   ├── 📁 books/                     # Book data (JSON)
│   │   ├── 📄 978-0139376818.json
│   │   ├── 📄 978-0672309939.json
│   │   └── ...
│   │
│   ├── 📁 cover_images/              # Book cover images (JPG)
│   │   ├── 🖼️ 978-0139376818.jpg
│   │   ├── 🖼️ 978-0672309939.jpg
│   │   └── ...
│   │
│   ├── 📁 python/                    # Python utilities
│   │   └── 📄 search_books.py
│   │
│   └── 📁 ansible/                   # Ansible playbooks
│       └── 📄 inventory-playbook.yml
│
├── 📁 terraform/                     # Additional Terraform modules
│   ├── 📄 comms.tf
│   ├── 📄 route53.tf
│   ├── 📄 providers.tf
│   └── 📁 demo_simple/
│   └── 📁 data_block/
│
├── 📄 README.md
└── 📄 .gitignore
```

---

## ⚙️ Configuration

### Variables Reference

| Variable | Description | Default |
|:---------|:------------|:--------|
| `region` | AWS Region | Required |
| `domain` | Domain name | `ajmusgrove.net` |
| `alarm_email` | Email for alerts | Required |
| `route53_zone_id` | Route53 hosted zone ID | Required |
| `vpc_cidr` | VPC CIDR block | `10.100.0.0/16` |
| `subnet_cidr` | Subnet 1 CIDR | `10.100.1.0/24` |
| `subnet2_cidr` | Subnet 2 CIDR | `10.100.2.0/24` |
| `instance_type` | EC2 instance type | `t4g.nano` |
| `service_port` | Flask app port | `8080` |

### Terraform Workspaces

The infrastructure supports multiple environments using Terraform workspaces:

```bash
# Create new workspace
terraform workspace new staging

# Switch workspace
terraform workspace select production

# List workspaces
terraform workspace list
```

Resources are automatically tagged with workspace name (e.g., `inventory-staging`).

---

## 🔐 Security Features

### Network Security

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          SECURITY LAYERS                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LAYER 1: NACL (Network ACL)                                              │
│   ───────────────────────────                                              │
│   ✅ Allow: ICMP, SSH (22), HTTPS (443), Service (8080)                    │
│   ❌ Deny: RDP (3389)                                                      │
│                                                                             │
│   LAYER 2: Security Groups                                                 │
│   ────────────────────────                                                 │
│   EC2: Allow SSH, HTTP, Service Port from anywhere                         │
│   ALB: Allow HTTP/HTTPS from anywhere, egress to subnet only               │
│                                                                             │
│   LAYER 3: IAM                                                             │
│   ──────────                                                               │
│   Instance Profile with least-privilege DynamoDB access                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Monitoring & Alerting

| Feature | Description |
|:--------|:------------|
| **Failed SSH Detection** | CloudWatch metric filter on auth logs |
| **Threshold Alarm** | Alert on 5+ failed attempts in 5 minutes |
| **SNS Notification** | Email alerts for security events |
| **GuardDuty** | Continuous threat detection |
| **CloudTrail** | Complete API audit trail |

---

## 📤 Outputs

After `terraform apply`, you'll receive:

| Output | Description |
|:-------|:------------|
| `inventory_public_ip` | EC2 instance public IP |
| `inventory_url` | Direct URL to Flask app |
| `alb_cname` | ALB DNS name |
| `covers_url` | CloudFront URL for images |
| `availability_zone` | Deployed AZ |

```bash
# View all outputs
terraform output

# Get specific output
terraform output inventory_url
```

---

## 🛠️ Terraform Commands

### Common Operations

```bash
# Initialize (first time or after adding providers)
terraform init

# Format code
terraform fmt -recursive

# Validate configuration
terraform validate

# Preview changes
terraform plan

# Apply changes
terraform apply

# Apply without confirmation
terraform apply -auto-approve

# Destroy infrastructure
terraform destroy
```

### State Management

```bash
# List resources in state
terraform state list

# Show resource details
terraform state show aws_instance.inventory_server

# Import existing resource
terraform import aws_instance.inventory_server i-1234567890abcdef0

# Remove from state (without destroying)
terraform state rm aws_instance.inventory_server
```

### Workspace Management

```bash
terraform workspace new dev
terraform workspace select prod
terraform workspace list
terraform workspace delete dev
```

---

## 📊 Cost Estimation

| Service | Estimated Monthly Cost |
|:--------|:----------------------|
| EC2 (t4g.nano) | ~$3-4 |
| ALB | ~$16-20 |
| Route53 | ~$0.50 per hosted zone |
| DynamoDB (On-demand) | Pay per request |
| S3 | < $1 (small storage) |
| CloudFront | Pay per request |
| CloudWatch | < $1 |
| **Total** | **~$25-35/month** |

> 💡 Use `terraform destroy` when not in use to minimize costs.

---

## 🔧 Troubleshooting

<details>
<summary><b>❌ Certificate validation pending</b></summary>

ACM certificates require DNS validation. Ensure Route53 records are created:

```bash
terraform apply -target=aws_acm_certificate.main
# Wait for DNS propagation, then apply the rest
```

</details>

<details>
<summary><b>❌ ALB health check failing</b></summary>

Ensure the Flask application is running and Nginx is configured:

```bash
# SSH into instance
ssh -i ../etc/ec2user ubuntu@<public-ip>

# Check services
sudo systemctl status nginx
sudo systemctl status inventory
```

</details>

<details>
<summary><b>❌ Cannot access DynamoDB</b></summary>

Verify IAM instance profile is attached:

```bash
# Check instance profile
aws ec2 describe-instances --instance-ids <instance-id> \
  --query 'Reservations[].Instances[].IamInstanceProfile'
```

</details>

---

Arch
# lab-terraform-project
![image](https://github.com/user-attachments/assets/60a6d114-7193-410b-8918-3bb2828d30b0)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run `terraform fmt` and `terraform validate`
5. Submit a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

**Built with ❤️ using Terraform and AWS**

⭐ Star this repo if you find it useful!

</div>
