# 🚀 AWS Infrastructure Automation with Terraform

![Terraform](https://img.shields.io/badge/Terraform-v1.5.7-7B42BC?style=for-the-badge&logo=terraform)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?style=for-the-badge&logo=amazonaws)
![Region](https://img.shields.io/badge/Region-ap--south--1-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

> Automated provisioning of a production-grade AWS infrastructure using Terraform (Infrastructure as Code). Zero manual clicks in AWS Console — everything is code.

---

## 📐 Architecture

```
Internet
   │
   ▼
Internet Gateway
   │
   ▼
VPC (10.0.0.0/16)
   │
   ├── Public Subnet (10.0.1.0/24) ── ap-south-1a
   │        │
   │    EC2 Instance (t2.micro)
   │        │
   │    Security Group
   │    ├── HTTP  :80
   │    ├── HTTPS :443
   │    └── SSH   :22
   │
   └── Private Subnet (10.0.2.0/24) ── ap-south-1b
            │
        [Reserved for DB/backend]
```

---

## 📁 Project Structure

```
terraform-aws-project/
├── provider.tf           # AWS provider configuration
├── variables.tf          # Input variable definitions
├── main.tf               # Core infrastructure resources
├── outputs.tf            # Output values after apply
├── terraform.tfvars      # Variable values (excluded from Git)
├── terraform.tfvars.example  # Safe template for reference
└── .gitignore            # Protects sensitive files
```

---

## ☁️ Resources Created (8 total)

| Resource | Name | Details |
|---|---|---|
| `aws_vpc` | som-terraform-project-vpc | CIDR: 10.0.0.0/16 |
| `aws_subnet` (public) | som-terraform-project-public-subnet | ap-south-1a |
| `aws_subnet` (private) | som-terraform-project-private-subnet | ap-south-1b |
| `aws_internet_gateway` | som-terraform-project-igw | Public internet access |
| `aws_route_table` | som-terraform-project-public-rt | Routes to IGW |
| `aws_route_table_association` | — | Links subnet to route table |
| `aws_security_group` | som-terraform-project-sg | HTTP, HTTPS, SSH |
| `aws_instance` | som-terraform-project-ec2 | t2.micro + Apache |

---

## ⚙️ Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) v1.5+
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) v2+
- AWS Account with IAM user (AdministratorAccess)
- macOS / Linux / Windows

---

## 🚀 Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/your-username/terraform-aws-project.git
cd terraform-aws-project
```

### 2. Configure AWS credentials
```bash
aws configure
# Enter your Access Key ID, Secret Access Key, region: ap-south-1
```

### 3. Create your tfvars file
```bash
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars with your values
```

### 4. Initialize Terraform
```bash
terraform init
```

### 5. Preview the plan
```bash
terraform plan
```

### 6. Deploy infrastructure
```bash
terraform apply
```

### 7. Access your website
After apply, copy the `website_url` output and open it in your browser!

### 8. Destroy when done ⚠️
```bash
terraform destroy
```

---

## 📤 Outputs

After `terraform apply`, you will see:

```
ec2_public_ip     = "x.x.x.x"
ec2_public_dns    = "ec2-x-x-x-x.ap-south-1.compute.amazonaws.com"
vpc_id            = "vpc-xxxxxxxxxx"
public_subnet_id  = "subnet-xxxxxxxxxx"
private_subnet_id = "subnet-xxxxxxxxxx"
security_group_id = "sg-xxxxxxxxxx"
website_url       = "http://x.x.x.x"
```

---

## 📸 Screenshots

| Step | Screenshot |
|---|---|
| IAM User Created | ![IAM](screenshots/01_iam_user.png) |
| AWS CLI Configured | ![CLI](screenshots/02_aws_cli.png) |
| VS Code Project | ![VSCode](screenshots/03_vscode.png) |
| terraform init | ![Init](screenshots/04_tf_init.png) |
| terraform plan | ![Plan](screenshots/05_tf_plan.png) |
| terraform apply | ![Apply](screenshots/06_tf_apply.png) |
| EC2 Running | ![EC2](screenshots/07_ec2.png) |
| VPC Dashboard | ![VPC](screenshots/08_vpc.png) |
| Security Group | ![SG](screenshots/09_sg.png) |
| Live Website | ![Website](screenshots/10_website.png) |

---

## 🔐 Security Notes

- `terraform.tfvars` is excluded from Git via `.gitignore`
- AWS credentials are stored in AWS CLI config, never in code
- Never commit Access Keys or Secret Keys to any repository

---

## 🛠️ Tech Stack

- **Terraform** — Infrastructure as Code
- **AWS VPC** — Virtual Private Cloud networking
- **AWS EC2** — Compute instance (t2.micro, free tier)
- **AWS Security Groups** — Virtual firewall
- **Apache HTTP Server** — Web server on EC2
- **AWS CLI** — Authentication and management
- **VS Code** — Development environment

---

## 👤 Author

**Som Athghara**
- 🎓 BCA Final Year — Sri Sri University (2023–2026)
- 📧 athgharasom@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/your-profile)
- 🐙 [GitHub](https://github.com/your-username)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
