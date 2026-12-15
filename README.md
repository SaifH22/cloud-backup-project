# Secure and Highly Available Cloud Infrastructure with Backup and Monitoring (AWS)

ITCL 204 Applied Project - Cloud Computing Diploma, Applied College, Qassim University.
Instructor: Dr. Ali Fayez Al-Koradees. Submission date: 15 December 2026.

**Team:** Saif Alharbi, Faisal Alsaqabi, Abdullrahman Aljaser

## 1. Problem
Many small organizations (clinics, shops) keep their data on a single device. A failure, loss, or stopped service causes data loss and downtime. This project builds a low-cost AWS solution that protects the data and keeps the service available. All data used is dummy test data.

## 2. Architecture
See `docs/architecture.png` (source: `docs/architecture.mmd`, Mermaid).
Each member worked in their own AWS Academy Learner Lab (isolated accounts, region `us-east-1`), using the same network design:
- VPC `clinic-vpc` (`10.0.0.0/16`), 2 public + 2 private subnets in 2 AZs, S3 gateway endpoint, **no NAT gateway** (to avoid cost).
- Security groups: `web-sg` (HTTP 80, SSH 22) and `db-sg` (MySQL 3306 from `web-sg` only).

| Member | Part | Documentation |
|---|---|---|
| Saif Alharbi | VPC, security groups, EC2 `clinic-web`, MariaDB, Apache + PHP site, read-only DB user, Apache failure test | `docs/plan.md`, `docs/database-website.md` |
| Faisal Alsaqabi | Two EC2 web servers, target group `clinic-tg`, Application Load Balancer `clinic-alb` | `docs/network-vpc.md` |
| Abdullrahman Aljaser | EC2 and MariaDB, S3 backups (cron, every 5 min), second-region copy (`us-west-2`), restore test, CloudWatch alarm, Alibaba Cloud OSS attempt | `docs/backup-monitoring.md` |

Alibaba Cloud OSS was planned as a second cloud but could not be activated due to risk-control rejection, so the second backup copy was stored in another AWS region (`us-west-2`).

## 3. Installation and Configuration (Web and Database Tier)
1. Create a VPC using "VPC and more": name `clinic`, 2 AZs, 2 public + 2 private subnets, NAT gateways: None, S3 Gateway endpoint.
2. Create security groups `web-sg` (HTTP 80, SSH 22) and `db-sg` (MySQL 3306, source `web-sg`).
3. Launch an EC2 instance `clinic-web` (Amazon Linux 2023, `t3.micro`) in a public subnet with `web-sg` and a public IP.
4. Connect with EC2 Instance Connect and install the database:
   ```bash
   sudo dnf install -y mariadb105-server
   sudo systemctl start mariadb
   sudo systemctl enable mariadb


   
## 4. Create the database and dummy data
CREATE DATABASE clinic_db;
USE clinic_db;
CREATE TABLE patients (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(100), phone VARCHAR(20), visit_date DATE);
INSERT INTO patients (name, phone, visit_date) VALUES ('Patient One','0500000001','2026-12-01'),('Patient Two','0500000002','2026-12-02'),('Patient Three','0500000003','2026-12-03');




## 5. Install the web server and PHP, and create a read-only database user
sudo dnf install -y httpd php8.2 php8.2-mysqlnd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo mysql -e "CREATE USER 'clinic_user'@'localhost' IDENTIFIED BY '<password>'; GRANT SELECT ON clinic_db.* TO 'clinic_user'@'localhost'; FLUSH PRIVILEGES;"
