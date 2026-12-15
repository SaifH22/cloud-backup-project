# cloud-backup-project

# Secure and Highly Available Cloud Infrastructure with Backup and Monitoring

Applied Project (ITCL 204), Cloud Computing Diploma, Applied College, Qassim University.

**Team:** Saif Hamoud Alharbi, Faisal Alsaqabi, Abdulrahman Aljasser (Dahoom)
**Instructor:** Dr. Ali Fayez Al-Koradees
**Deadline:** 15 December 2026
**Full report:** [ITCL204_Applied_Project_Report.pdf](ITCL204_Applied_Project_Report.pdf)

## 1. Problem
Many small organizations (clinics, shops) keep their data on a single device. A failure or loss of that device causes data loss and downtime. This project builds a cloud solution that protects the data and keeps the service available. All data used is dummy test data.

## 2. Architecture
See `docs/architecture.png` (source: `docs/architecture.md`).

Main components:
- AWS VPC (`clinic-vpc`) with 2 public and 2 private subnets in 2 AZs, S3 gateway endpoint, no NAT gateway (to avoid cost)
- Security groups: `web-sg` (HTTP, SSH) and `db-sg` (MySQL 3306 from `web-sg` only)
- EC2 instances (Amazon Linux 2023, t3.micro) running Apache and PHP
- MariaDB (MySQL-compatible) database `clinic_db`
- Application Load Balancer (`clinic-alb`) with two web servers (high availability)
- Automated backups (mysqldump + gzip, cron every 5 minutes) to Amazon S3 (us-east-1), with a second copy in another S3 bucket in us-west-2
- Amazon CloudWatch alarm `clinic-cpu-high` (CPU above 80%)

Note: Alibaba Cloud OSS was planned as the second cloud, but the account was rejected by Alibaba's risk-control system. The second copy was stored in another AWS region instead.

## 3. Team Responsibilities
| Member | Part | Documentation |
|---|---|---|
| Saif Hamoud Alharbi| VPC, security groups, EC2, MariaDB, PHP website, Apache failure test | `docs/database-website.md`, `docs/plan.md` |
|  Faisal Alsaqabi| Two web servers, target group, Load Balancer | `docs/network-vpc.md` |
| Abdulrahman Aljasser | S3 backups, second-region copy, cron, restore test, CloudWatch | `docs/backup-monitoring.md` |

## 4. Installation and Configuration (Saif's part)
Each member works in their own AWS Academy Learner Lab (us-east-1).

1. Create a VPC using "VPC and more": name `clinic`, 2 AZs, 2 public and 2 private subnets, NAT gateways: None, S3 Gateway endpoint.
2. Create security groups `web-sg` (HTTP 80, SSH 22) and `db-sg` (MySQL 3306, source `web-sg`).
3. Launch an EC2 instance `clinic-web` (Amazon Linux 2023, t3.micro) in a public subnet of `clinic-vpc` with `web-sg` and a public IP.
4. Connect with EC2 Instance Connect and install the database:
   ```
   sudo dnf install -y mariadb105-server
   sudo systemctl start mariadb
   sudo systemctl enable mariadb
   ```
5. Create the database and dummy data:
   ```
   sudo mysql
   CREATE DATABASE clinic_db;
   USE clinic_db;
   CREATE TABLE patients (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(100), phone VARCHAR(20), visit_date DATE);
   INSERT INTO patients (name, phone, visit_date) VALUES ('Patient One','0500000001','2026-12-01'),('Patient Two','0500000002','2026-12-02'),('Patient Three','0500000003','2026-12-03');
   ```
6. Install the web server and create a read-only database user:
   ```
   sudo dnf install -y httpd php8.2 php8.2-mysqlnd
   sudo systemctl start httpd
   sudo systemctl enable httpd
   ```
   ```
   CREATE USER 'clinic_user'@'localhost' IDENTIFIED BY '<password>';
   GRANT SELECT ON clinic_db.* TO 'clinic_user'@'localhost';
   ```
7. Create `/var/www/html/index.php` that reads the `patients` table and displays it.

Faisal's and Dahoom's steps are documented in their files under `docs/`.

## 5. Operation
- Open `http://<public-ip>` to see the patients page.
- The public IP changes after each stop/start of the instance.
- Stop instances and delete the Load Balancer after testing to save credit.

## 6. Testing
| # | Test | Result |
|---|---|---|
| T1 | Website opens and shows data from MariaDB | Passed |
| T2 | Load Balancer alternates between Server 1 and Server 2 | Passed |
| T3 | Backups appear automatically in S3 every 5 minutes | Passed (23 objects) |
| T4 | Restore database from the S3 backup (restore took 0.063 s) | Passed |
| F1 | **Failure test:** Apache stopped, site unreachable, restarted, site recovered | Passed |
| F2 | **Failure test:** `patients` table dropped, then restored from S3 backup | Passed |

Screenshots are in the project report.

## 7. Security, Secrets and Cost
- The website uses a read-only database user (least privilege).
- `db-sg` accepts MySQL only from `web-sg`. In the lab, MariaDB runs on the same instance as the web server and is reached through localhost, so `db-sg` is the control for the production design where the database moves to a private subnet.
- The S3 buckets block public access, and backups are uploaded with the lab IAM role (no access keys on the server).
- The password in this project is for testing only and is not stored in this repository. In production it should be stored in AWS Secrets Manager or environment variables, never in code.
- SSH was opened to 0.0.0.0/0 to use EC2 Instance Connect. In production it should be restricted or replaced by Session Manager.
- No NAT gateway is used. Instances are stopped after testing. Cost stays within the Learner Lab credit ($40 per student).
- Only dummy data is stored.

## 8. Failure Tests
**F1 (Apache):** Apache was stopped on `clinic-web` (`sudo systemctl stop httpd`). The browser showed "refused to connect", which confirms the network and security group were fine and only the web service was down. After `sudo systemctl start httpd` the site recovered immediately.

**F2 (database table):** The `patients` table was dropped (ERROR 1146 on SELECT). The latest backup was downloaded from S3 and restored with `gunzip | mysql` in 0.063 seconds, and all three rows returned.

## 9. Limitations
- Each member built their part in a separate, isolated Learner Lab, so the parts are demonstrated separately and are not one connected deployment.
- The test that stops one of the two servers behind the Load Balancer was not completed before the deadline. High availability under a server failure is documented by design, not by test.
- Alibaba Cloud OSS could not be activated; a second AWS region was used instead.
- In production: database in a private subnet or Amazon RDS, HTTPS, SNS email notification for the alarm, and infrastructure as code.
