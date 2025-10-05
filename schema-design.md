# MySQL Database Schema Design

## 1. Users Table (Bảng Người dùng)
Chứa thông tin đăng nhập và vai trò.

| Field Name | Data Type | Constraints / Description |
|---|---|---|
| user_id | INT | PRIMARY KEY, AUTO_INCREMENT |
| username | VARCHAR(50) | NOT NULL, UNIQUE |
| password_hash | CHAR(60) | NOT NULL (Lưu trữ mật khẩu đã hash) |
| role | ENUM('Admin', 'Doctor', 'Patient') | NOT NULL |

## 2. Doctors Table (Bảng Bác sĩ)
Chi tiết về Bác sĩ.

| Field Name | Data Type | Constraints / Description |
|---|---|---|
| doctor_id | INT | PRIMARY KEY, AUTO_INCREMENT |
| user_id | INT | FOREIGN KEY (REFERENCES Users(user_id)) |
| full_name | VARCHAR(100) | NOT NULL |
| specialization | VARCHAR(100) | NOT NULL |
| phone_number | VARCHAR(15) | |

## 3. Patients Table (Bảng Bệnh nhân)
Chi tiết về Bệnh nhân.

| Field Name | Data Type | Constraints / Description |
|---|---|---|
| patient_id | INT | PRIMARY KEY, AUTO_INCREMENT |
| user_id | INT | FOREIGN KEY (REFERENCES Users(user_id)) |
| full_name | VARCHAR(100) | NOT NULL |
| date_of_birth | DATE | |
| address | VARCHAR(255) | |

## 4. Appointments Table (Bảng Cuộc hẹn)
Lịch sử và thông tin các cuộc hẹn.

| Field Name | Data Type | Constraints / Description |
|---|---|---|
| appointment_id | INT | PRIMARY KEY, AUTO_INCREMENT |
| patient_id | INT | FOREIGN KEY (REFERENCES Patients(patient_id)) |
| doctor_id | INT | FOREIGN KEY (REFERENCES Doctors(doctor_id)) |
| appointment_date | DATETIME | NOT NULL |
| status | ENUM('Scheduled', 'Completed', 'Cancelled') | NOT NULL |
