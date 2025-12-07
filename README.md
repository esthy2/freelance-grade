# AWS 3-Tier Architecture with Terraform (VPC, ALB, App, RDS)

## Overview

This project provisions a **production-style 3-tier application architecture on AWS using Terraform**.  
It demonstrates how to design and automate a real-world cloud environment consisting of:

- **Web Tier** – Application Load Balancer (ALB)
- **App Tier** – EC2 instances in private subnets
- **Database Tier** – Amazon RDS (MySQL) in private subnets

This architecture is suitable for:
- Startups & SaaS products  
- Enterprise applications  
- Dev/Test and production-ready cloud foundations  

---

## Architecture Diagram

![AWS 3-Tier Terraform Architecture](assets/project2-architecture.png)

---

## Infrastructure Components

The Terraform code deploys and manages:

- ✅ Custom **VPC**
- ✅ **Public Subnets** across multiple Availability Zones (for ALB)
- ✅ **Private App Subnets** across multiple AZs (for EC2 instances)
- ✅ **Private DB Subnets** across multiple AZs (for RDS)
- ✅ **Internet Gateway & Route Tables**
- ✅ **Application Load Balancer (ALB)**
- ✅ **Target Group & Listener**
- ✅ **EC2 App Instances** in private subnets
- ✅ **Amazon RDS (MySQL)** in private DB subnets
- ✅ **Security Groups with strict tier isolation**

### Security Group Rules

- **ALB Security Group**
  - Allows inbound HTTP (80) from the internet

- **App Security Group**
  - Allows inbound HTTP (80) only from the ALB

- **DB Security Group**
  - Allows inbound MySQL (3306) only from the App tier

This ensures:
✅ Internet → Web Tier  
✅ Web Tier → App Tier  
✅ App Tier → Database Tier  
❌ No direct public access to EC2 or RDS  

---

## Tech Stack

- **Cloud Provider:** AWS
- **Infrastructure as Code:** Terraform
- **Networking:** VPC, Subnets, Internet Gateway, Route Tables
- **Compute:** EC2
- **Load Balancing:** Application Load Balancer (ALB)
- **Database:** Amazon RDS (MySQL)
- **Security:** IAM, Security Groups
- **OS & Tools:** Linux, AWS CLI

---

## Project Structure

```text
freelance-terraform-aws-3tier/
├── provider.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars.example
├── .gitignore
├── modules/
│   └── vpc/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── assets/
    └── project2-architecture.png
Variables

All configurable inputs are defined in variables.tf, including:

AWS configuration:

aws_region

aws_profile

Network:

vpc_cidr

public_subnet_cidrs

app_subnet_cidrs

db_subnet_cidrs

Compute:

instance_type

ami_id

key_name

Database:

db_name

db_username

db_password

db_engine

db_engine_version

db_instance_class

A safe template is provided in:

terraform.tfvars.example

How to Deploy
1️⃣ Configure AWS CLI
aws configure
# or
aws configure --profile your-profile-name

2️⃣ Clone the Repository
git clone https://github.com/esthy2/freelance-terraform-aws-3tier.git
cd freelance-terraform-aws-3tier

3️⃣ Create Your Real Variables File
cp terraform.tfvars.example terraform.tfvars


Edit terraform.tfvars and set:

A valid x86_64 AMI ID

Your existing EC2 keypair name

A strong database password

4️⃣ Initialize & Deploy
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply


Type:

yes

5️⃣ View Outputs
terraform output
terraform output alb_dns_name
terraform output db_endpoint


Open the ALB DNS in your browser:

http://<alb_dns_name>

6️⃣ Destroy When Finished (Cost Control)
terraform destroy


Type:

yes

Outputs

vpc_id – ID of the created VPC

alb_dns_name – Public DNS of the Application Load Balancer

app_private_ips – Private IPs of the EC2 instances

db_endpoint – RDS database endpoint (sensitive)

Use Cases

This 3-tier architecture can be used for:

Enterprise web applications

SaaS platforms

Microservices backends

Secure API hosting

Internal business platforms

Author

Esther Egbe (@esthy2)
Freelance Cloud & DevOps Engineer
AWS • Terraform • Kubernetes • CI/CD • GitOps

⭐ If you find this project useful, feel free to star the repository and connect with me on LinkedIn.
