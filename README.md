
# AWS-Based Linux Server Administration & Automated Backup

## Project Overview

This project demonstrates Linux server administration and web hosting using Amazon Web Services (AWS).

An Amazon EC2 instance running Amazon Linux 2023 is configured as a web server using Nginx. A web application is hosted on the server, and a Bash script automates the process of creating compressed backups and uploading them to Amazon S3.

The project also uses an IAM Role for secure AWS access and Cron for scheduled backup execution.

## Architecture

**Web Hosting Workflow**

Internet → Internet Gateway → Public Subnet → EC2 Instance → Nginx → Web Application

**Backup Workflow**

Web Application Files → Bash Script → Compressed Backup → AWS CLI → IAM Role → Amazon S3

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Network isolation |
| Public Subnet | Public network connectivity |
| Internet Gateway | Internet access |
| Amazon EC2 | Linux server hosting |
| AWS IAM Role | Secure AWS permissions |
| Amazon S3 | Backup storage |

## Technologies & Tools

- Amazon Linux 2023
- Linux System Administration
- Nginx Web Server
- Bash Shell Scripting
- AWS CLI
- Cron Job
- Git & GitHub

## Key Implementations

### 1. EC2 Instance Configuration
- Launched and configured an Amazon EC2 instance.
- Connected to the server using SSH.
- Performed Linux administration tasks.

### 2. Nginx Web Server
- Installed and configured Nginx.
- Hosted a web application on the EC2 instance.
- Verified website accessibility through a public IP address.

### 3. IAM Role Configuration
- Created an IAM Role for the EC2 instance.
- Configured permissions for Amazon S3 access.
- Avoided storing permanent AWS credentials on the server.

### 4. Automated Backup
- Created a Bash script to back up web application files.
- Compressed files using tar.
- Uploaded backup archives to Amazon S3 using AWS CLI.
- Configured Cron for scheduled backup execution.

## Backup Configuration

**Backup Script:** `backup.sh`

**Backup Storage:** Amazon S3

**Backup Format:** `.tar.gz`

**Scheduling:** Cron

## Repository Structure

```text
aws-linux-server-administration/
│
├── README.md
│
├── scripts/
│   └── backup.sh
│
├── docs/
│   ├── architecture.md
│   ├── backup-automation.md
│   └── security.md
│
├── screenshots/
│
└── .gitignore
```

## Security Practices

- Used IAM Role for AWS authentication.
- Avoided hardcoding AWS credentials.
- Configured Security Groups to control network traffic.
- Kept the S3 bucket private.
- Excluded sensitive files from GitHub.

## Learning Outcomes

- AWS EC2 provisioning and administration.
- Linux server management.
- Nginx installation and configuration.
- AWS IAM Role and S3 integration.
- Bash scripting and automation.
- Cron-based task scheduling.
- Git and GitHub documentation.

## Project Scope

This project focuses on single-instance Linux web server administration and automated backup to Amazon S3.

Load Balancer, Auto Scaling, CloudFormation, MySQL and CloudWatch are not included in this implementation.

## Author

**Harshit Singh**

GitHub: [Add Your GitHub Profile URL](https://github.com/)
