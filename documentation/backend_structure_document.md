# Backend Structure Document: Pegawai

This document describes the backend setup for **Pegawai**, an Employee Management System. It covers architecture, database design, APIs, hosting, infrastructure, security, and maintenance in clear, everyday language.

## 1. Backend Architecture

### Overall Design

- The backend follows a **layered architecture**:
  - **Controllers (API Layer):** Handle incoming HTTP requests and send responses.
  - **Services (Business Layer):** Contain core logic like calculating payroll or approving leave.
  - **Repositories (Data Layer):** Access and modify the database.
  - **Configuration & Utilities:** Manage settings, logging, and common helper functions.

### Frameworks and Patterns

- **Node.js with Express:** Provides a lightweight, fast HTTP server.
- **MVC Pattern (Model-View-Controller):** Splits responsibilities for clarity and maintainability.
- **Repository Pattern:** Keeps database code separate from business logic, making it easier to test and swap database engines if needed.
- **Dependency Injection:** Helps manage component dependencies in a clean, testable way.

### Scalability & Performance

- **Stateless Services:** Each request is self-contained, allowing easy horizontal scaling (adding more server instances).
- **Asynchronous I/O:** Node.js handles many requests concurrently without blocking.
- **Containerization (Docker):** Packages the application for consistent deployment and scaling.

## 2. Database Management

### Database Technology

- **Type:** Relational (SQL)
- **System:** PostgreSQL
- **ORM:** Sequelize (for Node.js)

### Data Structure & Practices

- Data is **normalized** into tables like employees, departments, roles, leave requests, attendance records, and payroll entries.
- **Migrations:** Manage schema changes over time using Sequelize migrations.
- **Backups & Snapshots:** Regular automated backups of the database to prevent data loss.
- **Connection Pooling:** Limits the number of open database connections for stability.

## 3. Database Schema

Below is a human-readable overview of the main tables, followed by example PostgreSQL `CREATE TABLE` statements.

#### Table Summaries (Human-Readable)

- **employees:** Stores each employee’s personal and job details.
  - Fields include ID, name, email, phone, hire date, department, role, salary grade.
- **departments:** Lists departments with unique ID and name.
- **roles:** Defines job roles with ID, name, and description.
- **users:** Manages system users (login accounts) linked to employees or HR staff.
- **attendance_records:** Tracks daily check-in/out times per employee.
- **leave_requests:** Holds leave applications, status, dates, and approvals.
- **payrolls:** Records salary calculations per pay period, including deductions and bonuses.

#### Example PostgreSQL Schema

```sql
CREATE TABLE departments (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL
);

CREATE TABLE roles (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  description TEXT
);

CREATE TABLE employees (
  id SERIAL PRIMARY KEY,
  first_name VARCHAR(50) NOT NULL,
  last_name VARCHAR(50) NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  phone VARCHAR(20),
  hire_date DATE NOT NULL,
  department_id INTEGER REFERENCES departments(id),
  role_id INTEGER REFERENCES roles(id),
  salary_grade VARCHAR(20)
);

CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  employee_id INTEGER REFERENCES employees(id),
  username VARCHAR(50) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(20) NOT NULL  -- e.g., 'admin', 'hr', 'manager'
);

CREATE TABLE attendance_records (
  id SERIAL PRIMARY KEY,
  employee_id INTEGER REFERENCES employees(id) NOT NULL,
  date DATE NOT NULL,
  check_in TIME,
  check_out TIME
);

CREATE TABLE leave_requests (
  id SERIAL PRIMARY KEY,
  employee_id INTEGER REFERENCES employees(id) NOT NULL,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  type VARCHAR(50),       -- e.g., 'sick', 'vacation'
  status VARCHAR(20),     -- 'pending', 'approved', 'rejected'
  submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE payrolls (
  id SERIAL PRIMARY KEY,
  employee_id INTEGER REFERENCES employees(id) NOT NULL,
  period_start DATE NOT NULL,
  period_end DATE NOT NULL,
  base_salary NUMERIC(12, 2) NOT NULL,
  overtime NUMERIC(12, 2) DEFAULT 0,
  deductions NUMERIC(12, 2) DEFAULT 0,
  bonuses NUMERIC(12, 2) DEFAULT 0,
  paid_at TIMESTAMP
);
```

## 4. API Design and Endpoints

### Approach

- Follows **RESTful principles**.
- All endpoints are prefixed with `/api/v1` for versioning.
- Uses standard HTTP methods (GET, POST, PUT, DELETE).

### Key Endpoints

- **Authentication:**
  - POST `/api/v1/auth/login` – User login, returns a JWT.
  - POST `/api/v1/auth/logout` – Invalidates the JWT.

- **Employees:**
  - GET `/api/v1/employees` – List all employees.
  - POST `/api/v1/employees` – Create a new employee.
  - GET `/api/v1/employees/{id}` – Get details of one employee.
  - PUT `/api/v1/employees/{id}` – Update employee data.
  - DELETE `/api/v1/employees/{id}` – Remove an employee record.

- **Departments & Roles:**
  - GET/POST/PUT/DELETE `/api/v1/departments`
  - GET/POST/PUT/DELETE `/api/v1/roles`

- **Attendance:**
  - GET `/api/v1/attendance?date={date}` – View all attendance on a given date.
  - POST `/api/v1/attendance` – Record check-in or check-out.

- **Leave Requests:**
  - GET `/api/v1/leave-requests` – List leave applications (filterable by status).
  - POST `/api/v1/leave-requests` – Submit a new leave request.
  - PUT `/api/v1/leave-requests/{id}` – Approve or reject a request.

- **Payroll:**
  - GET `/api/v1/payrolls?employeeId={id}` – View payroll history for an employee.
  - POST `/api/v1/payrolls` – Generate a new payroll entry.

- **Reporting & Analytics:**
  - GET `/api/v1/reports/attendance` – Summary of attendance trends.
  - GET `/api/v1/reports/turnover` – Employee turnover statistics.

## 5. Hosting Solutions

- **Cloud Provider:** Amazon Web Services (AWS)
- **Compute:** Docker containers run on Amazon ECS or EKS (Kubernetes).
- **Database:** Amazon RDS for PostgreSQL with automated backups and easy scaling.
- **Object Storage:** Amazon S3 for storing documents, payslips, and static assets.

### Benefits

- High availability and automatic failover.
- Pay-as-you-go pricing minimizes cost for small teams.
- Built-in scaling options support growth without downtime.

## 6. Infrastructure Components

- **Load Balancer:** AWS Application Load Balancer distributes traffic across containers.
- **Caching:** Redis via AWS ElastiCache speeds up repetitive queries (e.g., session data).
- **Content Delivery Network (CDN):** AWS CloudFront caches static assets near users.
- **Message Queue (Optional):** AWS SQS for background tasks like sending emails or generating reports.
- **Infrastructure as Code:** Terraform defines and versions all AWS resources programmatically.

These components work together to ensure fast response times, handle high traffic, and keep user experience smooth.

## 7. Security Measures

- **Authentication:** JSON Web Tokens (JWT) secure API endpoints.
- **Authorization:** Role-Based Access Control (RBAC) ensures users see only permitted data.
- **Password Storage:** Bcrypt hashes passwords before saving them to the database.
- **HTTPS Everywhere:** TLS encrypts data in transit.
- **Encryption at Rest:** AWS RDS and S3 use managed encryption keys.
- **Input Validation & Sanitization:** Protects against SQL injection and cross-site scripting (XSS).
- **Audit Logging:** Records every change to critical data (who did what, when).
- **Regular Security Audits:** Automated vulnerability scans and periodic penetration testing.

## 8. Monitoring and Maintenance

- **Monitoring Tools:** AWS CloudWatch collects metrics and logs. Prometheus and Grafana provide custom dashboards.
- **Log Aggregation:** Centralized logs in Elasticsearch, searchable via Kibana.
- **Alerts:** Automated alerts notify the team of errors, high latency, or resource limits.
- **Automated Backups:** Daily database snapshots and S3 backups of critical data.
- **Maintenance Windows:** Scheduled times for updates and patches to minimize disruption.

## 9. Conclusion and Overall Backend Summary

Pegawai’s backend is built for **reliability, clarity, and growth**. It uses a clean, layered design with Node.js and Express, a robust PostgreSQL database, and modern AWS hosting. Security and monitoring are baked in from day one, and the infrastructure can scale smoothly as the user base grows. This setup ensures that HR teams can manage employees, attendance, leave, and payroll efficiently and securely.

Unique strengths:

- Modular design for easy future additions (e.g., new reporting modules).
- Cloud-native approach with managed services minimizes operational overhead.
- Strong security practices protect sensitive employee information.

With this backend structure, Pegawai is ready to support daily HR operations and scale as the organization expands.