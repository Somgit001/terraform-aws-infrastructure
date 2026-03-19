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
| IAM User Created | !(<img width="2806" height="1674" alt="Pasted Graphic" src="https://github.com/user-attachments/assets/6601270a-9015-4af2-a8a9-bb5ebe7120c1" />
) |
| AWS CLI Configured | ![<img width="1680" height="282" alt="Pasted Graphic 1" src="https://github.com/user-attachments/assets/8d76df7a-0bea-4971-b256-72073e84561b" />
) |
| VS Code Project | !<img width="1914" height="1284" alt="Pasted Graphic 2" src="https://github.com/user-attachments/assets/6d0fbfe6-ee3f-4159-b1fa-aed7d2ba7fcc" />
) |
| terraform init | !<img width="1556" height="564" alt="Pasted Graphic 3" src="https://github.com/user-attachments/assets/7df56489-64fe-4147-81ca-4cea18ba5a33" />
 |
| terraform plan | !<img width="976" height="332" alt="Plan 8 to add," src="https://github.com/user-attachments/assets/9d55d5cc-7f48-4b59-a7c9-46f930581364" />
 |
| terraform apply | !<img width="986" height="326" alt="Pasted Graphic 5" src="https://github.com/user-attachments/assets/e179c0e9-9aee-44e2-a81f-f93dfb1a7958" />
 |
| EC2 Running | !<img width="3064" height="1446" alt="Pasted Graphic 6" src="https://github.com/user-attachments/assets/77e25406-df0a-401b-bebb-86735454d107" />
 |
| VPC Dashboard | !<img width="2882" height="1092" alt="Pasted Graphic 7" src="https://github.com/user-attachments/assets/ae473b8e-606d-426d-a565-8c824088d314" />
 |
| Security Group | !<img width="2914" height="894" alt="Pasted Graphic 8" src="https://github.com/user-attachments/assets/234a3d85-10cd-4b3f-8a87-cd530ed918c7" />
 |
| Live Website | !<img width="2928" height="1278" alt="Pasted Graphic 9" src="https://github.com/user-attachments/assets/ca867975-d166-45cc-9db6-025a17127a7b" />
 |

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
