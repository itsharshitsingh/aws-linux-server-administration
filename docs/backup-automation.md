# Automated Backup Configuration

## 1. Overview

This document explains the automated backup process implemented on an AWS EC2 Linux instance.

A Bash script is used to create compressed backups of the hosted web application and upload them to Amazon S3.

## 2. Backup Requirements

Technologies used:

- Amazon EC2
- Amazon Linux 2023
- Bash Shell Scripting
- AWS CLI
- Amazon S3
- Cron

## 3. Backup Source

The backup source is the Nginx web server document root.

```bash
/usr/share/nginx/html
```

## 4. Backup Script

The backup script performs the following operations:

1. Identifies the web application directory.
2. Creates a compressed archive using tar.
3. Generates a timestamp-based backup filename.
4. Uploads the backup archive to Amazon S3.
5. Records the backup operation in a log file.

## 5. Amazon S3 Integration

Amazon S3 is used to store backup archives.

AWS CLI is used to transfer backup files from EC2 to S3.

The EC2 instance uses an IAM Role for authentication instead of storing permanent AWS access keys.

## 6. Cron Job Configuration

Cron is used to schedule automatic backups.

Example Cron expression:

```bash
30 18 * * * /bin/bash /home/ec2-user/backup.sh
```

This schedules the backup script to execute daily at 18:30 server local time.

## 7. Backup Verification

Check scheduled Cron jobs:

```bash
crontab -l
```

Check backup files in Amazon S3:

```bash
aws s3 ls s3://YOUR-BUCKET-NAME/backups/
```

Check backup logs:

```bash
cat /home/ec2-user/backup.log
```

## 8. Expected Result

Successful execution should:

- Generate a compressed backup archive.
- Upload the archive to Amazon S3.
- Record the operation in the backup log.
- Allow verification of uploaded backup files.

## 9. Conclusion

This implementation demonstrates Linux shell scripting, task scheduling, AWS CLI integration and automated backup storage using Amazon S3.
