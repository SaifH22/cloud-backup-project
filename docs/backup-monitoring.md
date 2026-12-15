# Backup and Monitoring (Abdulrahman Aljasser, Dahoom)

## Steps completed
- Created a VPC (`clinic-vpc`), `web-sg`, and an EC2 instance `clinic-web` (Amazon Linux 2023, t3.micro) in a public subnet.
- Installed MariaDB and created `clinic_db` with the `patients` table and dummy data.
- Created the S3 bucket `clinic-backup-dahoom-2026` with public access blocked. The instance uses the lab IAM role, so no access keys are stored on the server.
- Created `backup.sh`: mysqldump, gzip, upload to S3.
- Scheduled the backup with cron: `*/5 * * * * /home/ec2-user/backup.sh`
- Copied a backup to a second S3 bucket, `clinic-backup-dahoom-2026-copy`, in us-west-2 (Oregon) as the off-site copy.
- Created a CloudWatch alarm `clinic-cpu-high` for CPUUtilization above 80%.

## Backup script
```
#!/bin/bash
F=~/backup-$(date +%F-%H%M).sql.gz
sudo mysqldump clinic_db | gzip > $F
aws s3 cp $F s3://<bucket-name>/
```

## Tests
- Test 1: First manual backup (`backup1.sql.gz`) appears in S3. Passed.
- Test 2: Scheduled backup creates new files automatically every 5 minutes (23 objects of about 817 bytes). Passed.
- Failure test: Dropped the `patients` table (ERROR 1146), downloaded the backup from S3 and restored it. Recovery time: **0.063 s** (real time). All 3 rows returned. Passed.

Restore commands:
```
sudo mysql clinic_db -e "DROP TABLE patients;"
aws s3 cp s3://<bucket-name>/backup1.sql.gz ~/
time (gunzip < ~/backup1.sql.gz | sudo mysql clinic_db)
sudo mysql clinic_db -e "SELECT * FROM patients;"
```
The time is very small because the test database is tiny. A real database would take longer.

## Problems and solutions
- Alibaba Cloud OSS: account verification failed and the OSS order was rejected by Alibaba's risk-control system. Solution: documented the attempt and used a second S3 bucket in us-west-2 instead.
- Pasting several commands at once caused errors and MariaDB was not installed. Solution: run commands one at a time and wait for the prompt.
- EC2 Instance Connect failed. Cause: SSH allowed only from "My IP". Solution: SSH source set to 0.0.0.0/0 for the lab only.
