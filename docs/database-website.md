# Database and Website (Saif Hamoud Alharbi)

## Steps completed
- Launched EC2 `clinic-web` (Amazon Linux 2023, t3.micro) in a public subnet with `web-sg` and a public IP. Connected with EC2 Instance Connect.
- Installed and enabled MariaDB:
  ```
  sudo dnf install -y mariadb105-server
  sudo systemctl start mariadb
  sudo systemctl enable mariadb
  ```
- Created `clinic_db` and the `patients` table with 3 dummy rows (Patient One, Two, Three).
- Installed Apache and PHP:
  ```
  sudo dnf install -y httpd php8.2 php8.2-mysqlnd
  sudo systemctl start httpd
  sudo systemctl enable httpd
  ```
- Created a read-only database user (SELECT only on `clinic_db`) and a PHP page (`/var/www/html/index.php`) that displays the patients table.

## Secrets
The database password is **not stored in this repository**. It is for testing only. In production use AWS Secrets Manager or environment variables.

## Tests
- Test 1: Opened `http://<public-ip>`; the page shows the 3 patients read from MariaDB. Passed.
- Failure test F1: Stopped Apache (`sudo systemctl stop httpd`). Status showed inactive (dead) and the browser showed ERR_CONNECTION_REFUSED, which isolates the fault to the web service (network and security group were fine). After `sudo systemctl start httpd` the site recovered immediately. Passed.

## Problems and solutions
- Public IP changed and the site seemed down: stopping and starting an instance assigns a new public IP. Solution: read the new IP from the EC2 console.
- Pasting several commands at once caused errors. Solution: run commands one at a time.
- Instance Connect failed because SSH was allowed only from "My IP". Solution: SSH opened temporarily for the lab (restrict in production).
