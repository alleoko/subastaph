COMPLETE PROCESSES FOR subastaph.com (WITH TERRAFORM + JENKINS)
    1. Planning & Preparation Choose stack: 
      WordPress + WooCommerce + WCFM Marketplace
      Hosting: AWS (EC2, RDS, S3)
      DevOps: Docker + Jenkins CI/CD
      Domain: GoDaddy (subastaph.com)
      IaC: Terraform to automate AWS setup

Identify pages/features to clone: home, shop, product, vendor dashboard, checkout, categories

2. Local Development (MVP)

Create project folder: wp-marketplace

Create docker-compose.yml (WordPress + MySQL)

Run locally: docker compose up -d

Complete WordPress setup (http://localhost:8081)

Install and configure plugins:

WooCommerce

WCFM Marketplace

Theme: Astra / Hello Elementor

Configure WooCommerce (currency, shipping, sandbox payments)

Configure WCFM Marketplace (vendor registration, commission, dashboard)

Test local flows: vendor signup, product upload, cart/checkout, emails

Push code to GitHub

3. AWS Infrastructure with Terraform

Install Terraform from terraform.io

Create folder: subastaph-infrastructure

Initialize Terraform:

terraform init


Create main.tf and define AWS provider:

provider "aws" {
  region = "us-east-1"
}


Define VPC and Subnets:

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true
}


Define Internet Gateway & Route Table:

resource "aws_internet_gateway" "gw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route_table_association" "public_assoc" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}


Define Security Groups (HTTP, HTTPS, SSH)

Define EC2 Instance:

resource "aws_instance" "wordpress" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"
  key_name      = "<your-key-name>"
  security_groups = [aws_security_group.wp_sg.name]

  user_data = <<-EOF
              #!/bin/bash
              yum update -y
              amazon-linux-extras install docker -y
              systemctl enable docker
              systemctl start docker
              docker run -d -p 80:80 --name wordpress wordpress:latest
              EOF
}


Define RDS MySQL:

resource "aws_db_instance" "mysql" {
  allocated_storage    = 20
  engine               = "mysql"
  instance_class       = "db.t3.micro"
  name                 = "wpdb"
  username             = "admin"
  password             = "YourPassword123"
  publicly_accessible  = false
  vpc_security_group_ids = [aws_security_group.wp_sg.id]
}


Define S3 bucket for media & backups:

resource "aws_s3_bucket" "media" {
  bucket = "subastaph-media"
  acl    = "private"
}


Apply Terraform:

terraform plan
terraform apply

4. Deploy WordPress on EC2

SSH into EC2

Install Docker & Docker Compose (if not done via user_data)

Create docker-compose.yml pointing to RDS database

Run: docker compose up -d

Complete WordPress setup via browser (http://<EC2_PUBLIC_IP>)

Optional: import local site using All-in-One WP Migration

Update WordPress URLs → https://subastaph.com

5. Domain & SSL

GoDaddy → Manage DNS → add A record → EC2 public IP

Optional: CNAME for www → @

Enable HTTPS: Let’s Encrypt or AWS ACM

6. Marketplace Setup

Configure WooCommerce: products, categories, shipping, payments

Configure WCFM Marketplace: vendor registration, dashboards, commission

Test flows: vendor signup, product upload, checkout, emails

Optional:

Offload media to S3 (WP Offload Media Lite)

Enable caching (W3 Total Cache / Redis)

SEO plugins

7. DevOps / Jenkins CI/CD

Install Jenkins on same EC2 or separate instance

Install Git plugin

Add GitHub SSH credentials

Create deploy script on EC2:

cd /home/ec2-user/wp-marketplace
git pull origin main
docker compose pull
docker compose up -d


Create Jenkins job: pull code → deploy to EC2 via SSH

Optional: GitHub webhook → auto-deploy on push

Optional: backup DB/media to S3 before deployment

Optional: email/Slack notifications

8. Backup & Monitoring

RDS daily snapshots

S3 backups for uploads & DB

CloudWatch → CPU, memory, logs

Security: Wordfence, login limits

Optional: Prometheus + Grafana

9. Testing & Launch

Test all features live: vendor registration, product upload, cart/checkout, emails

Enable caching & optional CloudFront CDN

Confirm backups & security

10. Optional / Future Enhancements

Auction system (paid plugin)

Vendor subscription plans (WCFM Pro)

Auto payouts via Stripe

Kubernetes scaling

Full Terraform automation for infra updates

Advanced monitoring & alerts

This version combines Terraform (for infrastructure) + Jenkins CI/CD (for WordPress code deployment).
