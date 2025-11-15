# Project Requirements Document (PRD)

## 1. Project Overview

The **Pegawai Employee Management System** is a web-based application designed to centralize all core HR functions—employee records, attendance tracking, leave management, payroll processing, departmental hierarchy, and reporting—into a single platform. Instead of juggling spreadsheets and manual processes, HR teams, managers, and employees will access up-to-date information in real time, reducing errors and saving administrative time.

This system is being built to solve inefficiencies in traditional HR workflows: fragmented data, manual calculations, and difficulty generating insights. The key success criteria are: (1) reduce HR processing time by at least 50%, (2) maintain system uptime above 99%, and (3) deliver accurate payroll and attendance data with zero critical errors in the first six months of production use.

---

## 2. In-Scope vs. Out-of-Scope

**In-Scope (Version 1.0):**
- Employee Profile Management (CRUD on personal and job data)
- Attendance Tracking (check-in/check-out logging)
- Leave Management (apply, approve/reject, balance calculation)
- Payroll Calculation & Payslip Generation (base pay, deductions, bonuses)
- Department & Role Hierarchy (department charts, role assignments)
- Reporting & Analytics Dashboard (basic filters, export to CSV)
- Role-Based Access Control (HR, manager, employee roles)
- RESTful API for core data (profiles, attendance, payroll)
- Audit Logging (recording all create/update/delete operations)

**Out-of-Scope (Later Phases):**
- Mobile-native apps (Android/iOS)
- Multi-currency or global payroll rules
- Third-party payroll system integrations
- Real-time push notifications (beyond email)
- Machine-learning analytics or forecasting
- API versioning or public developer portal

---

## 3. User Flow

**First Paragraph:** A new HR user navigates to the login page, enters their credentials, and lands on the **Dashboard**. The dashboard displays a top navigation bar with links to **Employees**, **Attendance**, **Leave**, **Payroll**, and **Reports**. Below the nav bar, the main content area shows key metrics: total active employees, pending leave requests, and payroll summary. From here, the HR user clicks “Employees” to view a searchable table of all staff profiles.

**Second Paragraph:** A manager logs in and goes straight to the **Attendance** section. On that screen, they see today’s check-in/check-out statuses for their team and any pending leave requests. To approve a leave, the manager clicks into the request detail, chooses “Approve” or “Reject,” and the system updates both the attendance log and the employee’s leave balance. Meanwhile, an employee can log in, update their personal details under **My Profile**, submit leave requests under **Leave**, and download their payslip under **Payroll**.

---

## 4. Core Features

- **Employee Profile CRUD:** Create, read, update, delete personal and job-related details (name, contact, hire date, qualifications).
- **Attendance Tracking:** Record daily check-ins and check-outs with timestamps and optional photo or Wi-Fi location data.
- **Leave Management:** Submit, approve, or reject leave requests; auto-calculate remaining leave based on configured accrual policies.
- **Payroll Engine:** Compute salary per pay period using base salary, overtime, deductions, bonuses, and tax rules; generate downloadable PDF payslips.
- **Department & Role Hierarchy:** Define departments and sub-teams; assign employees to roles; visualize org charts.
- **Reports & Analytics:** Generate dynamic reports (attendance trends, headcount by department, payroll costs); export to CSV/Excel.
- **Authentication & Authorization:** Secure login (JWT tokens), password hashing (bcrypt), role checks on every endpoint.
- **Audit Trail:** Log all data modifications with user ID, timestamp, and change details.
- **RESTful API:** Expose endpoints for integration: `/api/employees`, `/api/attendance`, `/api/leave`, `/api/payroll`.

---

## 5. Tech Stack & Tools

- **Frontend:** React (with TypeScript), React Router for page routing, Axios for HTTP calls, Material-UI for components.
- **Backend:** Node.js (v16+) with Express.js, TypeScript, Sequelize ORM for PostgreSQL.
- **Database:** PostgreSQL for relational data; migrations managed by Sequelize.
- **Authentication:** JSON Web Tokens (JWT), bcrypt for password hashing.
- **Dev & Deployment:** Docker (containers), GitHub Actions CI for lint/test/build, YAML configs for environment variables.
- **Dev Tools:** VS Code, ESLint, Prettier, Git, Docker Compose.
- **Monitoring & Logging:** Winston logger, Prometheus/Grafana (optional in later phase).

No custom AI models are required for MVP.

---

## 6. Non-Functional Requirements

- **Performance:** API responses under 200 ms for simple reads; page loads under 2 s on a 4G connection.
- **Security:** Enforce HTTPS/TLS; follow OWASP Top 10 guidelines; store passwords hashed; implement rate limiting (e.g., 100 req/min).
- **Compliance:** GDPR-friendly data storage; encryption at rest for sensitive fields; daily database backups.
- **Usability:** Responsive design for desktop and tablet; WCAG Level AA accessibility compliance.
- **Reliability:** 99% uptime; automated tests (unit/integration) covering ≥80% code.

---

## 7. Constraints & Assumptions

- **Environment:** Assumes availability of a PostgreSQL instance and Docker on cloud or on-premises server.
- **Browser Support:** Modern evergreen browsers (latest Chrome, Firefox, Edge).
- **User Base:** Single-tenant (one organization per instance); multi-tenant support planned later.
- **Time Zones:** All timestamps stored in UTC; front end converts to local time.
- **Data Migration:** Initial import from CSV/Excel handled via a separate script.

---

## 8. Known Issues & Potential Pitfalls

- **Payroll Rule Complexity:** Tax laws and deduction rules vary by jurisdiction. Mitigation: design a configurable rule engine with modular tax calculators.
- **Attendance Time Zones:** Users traveling across time zones may cause check-in discrepancies. Mitigation: store UTC timestamps, clearly display local time, and offer manual adjustments.
- **Data Migration Errors:** Manual imports risk bad data. Mitigation: build a CSV validator with clear error reports before import.
- **Scalability:** High concurrent users could slow reporting queries. Mitigation: add database indexing, and consider caching hot reports in a later phase.

---

**End of PRD**

This document serves as the definitive blueprint for the AI model to generate all subsequent technical artifacts—detailed tech stack docs, frontend guidelines, backend architecture, API specs, file structure layouts, and IDE configuration rules—without ambiguity or missing information.