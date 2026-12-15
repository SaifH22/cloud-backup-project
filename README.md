# cloud-backup-project

# Secure and Highly Available Cloud Infrastructure with Backup and Monitoring

Applied Project, Cloud Computing Diploma, Applied College, Qassim University.

**Team:** Saif Hamoud Alharbi, Faisal, Dahoom
**Deadline:** 15 December 2026

## 1. Problem
Many small organizations (clinics, shops) keep their data on a single device. A failure or loss of that device causes data loss and downtime. This project builds a cloud solution that protects the data and keeps the service available. All data used is dummy test data.

## 2. Architecture
See `docs/architecture.png` (source: `docs/architecture.md`).

Main components:
- AWS VPC (`clinic-vpc`) with public and private subnets, no NAT gateway (to avoid cost)
- Security groups: `web-sg` (HTTP, SSH) and `db-sg` (MySQL 3306 from `web-sg` only)
- EC2 instances (Amazon Linux 2023, t3.micro) running Apache and PHP
- MariaDB (MySQL-compatible) database `clinic_db`
- Application Load Balancer with two web servers (high availability)
- Automated backups to Amazon S3, with a second copy on Alibaba Cloud OSS
- Amazon CloudWatch alarm for CPU usage

## 3. Team Responsibilities
| Member | Part | Documentation |
|---|---|---|
| Saif | VPC, security groups, EC2, MariaDB, PHP website | `docs/database-website.md` |
| Faisal | Two web servers, Load Balancer, server failure test | `docs/network-vpc.md` |
| Abdullrahman aljaser | S3 and Alibaba OSS backups, cron, CloudWatch, restore test | `docs/backup-monitoring.md` |

## 4. Installation and Configuration (Saif's part)
Each member works in their own AWS Academy Learner Lab (us-east-1).

1. Create a VPC using "VPC and more": name `clinic`, 2 AZs, 2 public and 2 private subnets, NAT gateways: None, S3 Gateway endpoint.
2. Create security groups `web-sg` (HTTP 80, SSH 22) and `db-sg` (MySQL 3306, source `web-sg`).
3. Launch an EC2 instance `clinic-web` (Amazon Linux 2023, t3.micro) in a public subnet with `web-sg` and a public IP.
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
| 1 | Website opens and shows data from MariaDB | Passed |
| 2 | Load Balancer alternates between Server 1 and Server 2 | (Faisal: Passed/Failed) |
| 3 | Backup file is uploaded to S3 and restored successfully | (Dahoom: Passed/Failed) |
| F | **Failure test:** Apache stopped, site unreachable, restarted, site recovered | Passed |

Screenshots are in the project report.

## 7. Security, Secrets and Cost
- The database accepts connections only from the web server (`db-sg` source is `web-sg`).
- The website uses a read-only database user (least privilege).
- The password in this project is for testing only. In production it should be stored in AWS Secrets Manager or environment variables, never in code.
- SSH was opened temporarily to use EC2 Instance Connect. In production it should be restricted.
- No NAT gateway is used. Instances are stopped after testing. Cost stays within the Learner Lab credit ($40 per student).
- Only dummy data is stored.

## 8. Failure Test
Apache was stopped on `clinic-web` (`sudo systemctl stop httpd`). The browser showed "refused to connect", which confirms the network and security group were fine and only the web service was down. After `sudo systemctl start httpd` the site recovered immediately.
