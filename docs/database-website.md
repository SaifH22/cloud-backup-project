- Created clinic_db database and patients table with dummy data on MariaDB.
- 
- Installed Apache and PHP, created a read-only DB user (SELECT only), and built a simple page that displays patients from clinic_db. Verified the site works via the instance's public IP.

- Failure test: stopped Apache on clinic-web, confirmed the website became unreachable, then restarted it and confirmed recovery.
