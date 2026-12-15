CREATE DATABASE clinic_db;
USE clinic_db;
CREATE TABLE patients (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(100), phone VARCHAR(20), visit_date DATE);
INSERT INTO patients (name, phone, visit_date) VALUES ('Patient One','0500000001','2026-12-01'),('Patient Two','0500000002','2026-12-02'),('Patient Three','0500000003','2026-12-03');
