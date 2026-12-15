# Project Plan: Secure Cloud Infrastructure with Backup

## Timeline (2026)
- 5 Nov: Project topic defined and submitted to the instructor.
- 19-29 Nov: Instructor's conditions reviewed; Alibaba Cloud verification attempted and failed; GitHub repository created and collaborators added.
- 29 Nov: Created VPC (`clinic-vpc`) with 2 public and 2 private subnets and an S3 Gateway endpoint, no NAT gateway to keep cost at zero. Created `web-sg` (HTTP, SSH) and `db-sg` (MySQL only from `web-sg`). Launched EC2 `clinic-web` (t3.micro, Amazon Linux 2023) in a public subnet.
- 29 Nov - 1 Dec: MariaDB installed, `clinic_db` created with dummy data, PHP website running.
- 8 Dec: Dahoom: EC2, MariaDB, S3 bucket, backup script and cron. Faisal: VPC, `web-sg` and EC2 launched.
- 12 Dec: Saif: failure test (Apache stopped and restarted).
- 13 Dec: Dahoom: 5-minute backups verified, restore test (0.063 s), second-region copy (us-west-2), CloudWatch alarm; Alibaba OSS rejected by risk control.
- 14 Dec: Faisal: target group `clinic-tg` and Application Load Balancer `clinic-alb` created; Server 1 / Server 2 verified.
- 15 Dec: Final documentation, architecture diagram and report submitted.

## Known gaps
- Parts were built in separate Learner Labs (not one connected deployment).
- Failover test behind the load balancer was not completed.
