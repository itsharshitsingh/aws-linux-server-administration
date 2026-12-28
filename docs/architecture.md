# AWS Project Architecture

## 1. Overview

This project uses AWS infrastructure to host a web application on a Linux EC2 instance and automate backups to Amazon S3.

## 2. Network Architecture

The project uses an Amazon VPC with a public subnet.

Components:

- **VPC:** Provides an isolated network environment.
- **Public Subnet:** Hosts the EC2 instance.
- **Internet Gateway:** Enables internet connectivity.
- **Route Table:** Routes internet-bound traffic through the Internet Gateway.
- **Security Group:** Controls inbound and outbound traffic.

## 3. Compute Architecture

An Amazon EC2 instance runs Amazon Linux 2023.

Responsibilities:

- Linux server administration.
- Nginx web server hosting.
- Bash script execution.
- Automated backup operations.
- Communication with Amazon S3.

## 4. Web Server Architecture

Nginx is used to serve the hosted web application.

The web server accepts HTTP requests and delivers application files to users.

## 5. Backup Architecture

The backup workflow consists of:

1. Accessing the web application files.
2. Creating a compressed archive using tar.
3. Uploading the archive using AWS CLI.
4. Authenticating through the EC2 IAM Role.
5. Storing backup files in Amazon S3.

## 6. Architecture Flow

### Web Hosting

Internet  
↓  
Internet Gateway  
↓  
Public Subnet  
↓  
EC2 Instance  
↓  
Amazon Linux 2023  
↓  
Nginx  
↓  
Web Application

### Automated Backup

Web Application Files  
↓  
Bash Backup Script  
↓  
Compressed Archive (.tar.gz)  
↓  
AWS CLI  
↓  
IAM Role  
↓  
Amazon S3 Bucket

## 7. Security

- IAM Role-based authentication.
- Security Group network restrictions.
- Private S3 bucket.
- No hardcoded AWS credentials.

## 8. Conclusion

This architecture demonstrates AWS infrastructure configuration, Linux server administration, web hosting and automated backup integration with Amazon S3.
