Project Plan: Secure Cloud Infrastructure with Backup

# Backup and Monitoring (Dahoom)
## Steps completed
- Created a VPC, web-sg, and an EC2 instance.
- Installed MariaDB and created clinic_db with dummy data.
- Created an S3 bucket and a backup script that uploads compressed dumps.
- Scheduled the backup with cron.
- Copied a backup to Alibaba Cloud OSS as a second cloud copy.
- Created a CloudWatch alarm for CPU above 80%.
