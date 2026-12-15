Abdullrahman aljaser
Project Plan: Secure Cloud Infrastructure with Backup 

# Backup and Monitoring (ِAbdullrahman)
## Steps completed
- Created a VPC, web-sg, and an EC2 instance.
- Installed MariaDB and created clinic_db with dummy data.
- Created an S3 bucket and a backup script that uploads compressed dumps.
- Scheduled the backup with cron.
- Copied a backup to Alibaba Cloud OSS as a second cloud copy.
- Created a CloudWatch alarm for CPU above 80%.

## Tests
- Test 1: Backup file appears in S3.
- Test 2: Scheduled backup creates new files automatically.
- Failure test: Dropped the patients table, then restored it from S3. Recovery time: (write the time).

## Problems and solutions
- (write any error you faced and how you fixed it)
