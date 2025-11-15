# Security Guidelines for the “Pegawai” Employee Management System

This document outlines mandatory security practices and controls for the Pegawai application (an Employee Management System). It embeds security by design, defense in depth, and least-privilege principles across all components:

---

## 1. Overview and Scope

**Project Name:** Pegawai ("employee" in Indonesian)

**Purpose:** Manage employee profiles, attendance, payroll, departmental hierarchy, reporting, and integrations via a RESTful API.

**Audience:** Developers, DevOps engineers, security reviewers, and architects.

---

## 2. Core Security Principles

1. **Security by Design**: Incorporate security from requirements through deployment.  
2. **Least Privilege**: Each service, module, and user only gets the permissions they absolutely need.  
3. **Defense in Depth**: Layer multiple controls (network, app, data, OS).  
4. **Fail Securely**: On error, default to secure state. Avoid leaking sensitive details.  
5. **Secure Defaults**: Ship with safe configurations; require explicit opt-in for relaxed settings.  
6. **Keep Security Simple**: Favor clarity over complexity to minimize implementation errors.  
7. **Input Validation & Output Encoding**: Treat all input as untrusted and sanitize thoroughly.  

---

## 3. Authentication & Access Control

### 3.1 Authentication
- Enforce **strong password policies**: minimum length (≥12 chars), complexity rules, and periodic rotation.  
- Store passwords using **Argon2** or **bcrypt** with per-user salts.  
- Implement **Multi-Factor Authentication (MFA)** for HR/admin roles.  
- Use secure session cookies or **JWT** with:
  - Signed tokens (no `alg=none`).  
  - Short expiration (e.g., 15 min) and refresh tokens with revocation.  
  - Secure storage (HttpOnly, Secure, SameSite=strict).  

### 3.2 Authorization (RBAC)
- Define roles: `ADMIN`, `HR_MANAGER`, `MANAGER`, `EMPLOYEE`.  
- Enforce **server-side** checks on every endpoint:
  - Only `HR_MANAGER` or `ADMIN` can modify payroll or employee records.  
  - `MANAGER` can view and approve attendance/leaves for their team.  
  - `EMPLOYEE` can only manage their own profile and submit leave requests.  
- Centralize access logic in a middleware or interceptor for consistency.  

---

## 4. Input Handling & Processing

- **Validation**: Validate all JSON/XML bodies and query parameters on server side. Reject unexpected fields.  
- **Sanitization**: Cleanse inputs to prevent SQL, command, LDAP, or template injection.  
  - Use parameterized queries or ORM prepared statements.  
  - For any HTML inputs (e.g., rich-text reports), apply a whitelist sanitizer.  
- **File Uploads**: If supporting profile pictures or documents:
  - Allow only specific MIME types and extensions.  
  - Enforce size limits (e.g., ≤5 MB).  
  - Store files outside the webroot, assign randomized filenames, and scan for malware.  
- **Redirects & Forwards**: Validate redirect URLs against an allow-list of known domains.  

---

## 5. Data Protection & Privacy

### 5.1 Data in Transit and at Rest
- Enforce **HTTPS/TLS 1.2+** on all endpoints, including API and web UI.  
- Use strong cipher suites; disable TLS 1.0/1.1 and weak ciphers.  
- Encrypt sensitive columns (e.g., PII, salary) at rest using **AES-256**.  

### 5.2 Secrets Management
- Do **not** hardcode credentials/secrets.  
- Use a centralized vault (e.g., HashiCorp Vault, AWS Secrets Manager) or Kubernetes Secrets.  
- Rotate secrets regularly and audit access logs.  

### 5.3 Logging & Error Handling
- Mask or truncate PII in logs.  
- Avoid exposing stack traces or SQL errors in API responses.  
- Log authentication failures and suspicious activity (e.g., repeated login attempts) at WARN/ERROR level.  

---

## 6. API & Service Security

- **Rate Limiting & Throttling**: Apply per-IP and per-user limits to protect against brute-force and DoS.  
- **CORS**: Restrict origins to trusted domains (e.g., HR portal URL).  
- **HTTP Methods**: Enforce correct usage (GET for reads, POST for creates, PUT/PATCH for updates, DELETE for removals).  
- **Versioning**: Expose APIs under `/v1/…` to allow safe evolution.  
- **Minimal Exposure**: Return only required fields; avoid dumping full entities unnecessarily.  

---

## 7. Web Application Security Hygiene

- **CSRF Protection**: Implement synchronizer tokens (anti-CSRF tokens) on state-changing requests.  
- **Security Headers**:
  - Strict-Transport-Security: `max-age=31536000; includeSubDomains`.  
  - X-Frame-Options: `DENY`.  
  - X-Content-Type-Options: `nosniff`.  
  - Content-Security-Policy: Restrict script sources to self and approved CDNs.  
  - Referrer-Policy: `no-referrer-when-downgrade`.  
- **Secure Cookies**: `HttpOnly`, `Secure`, `SameSite=Strict`.  
- **Subresource Integrity (SRI)**: Add integrity attributes for third-party scripts.  

---

## 8. Infrastructure & Configuration Management

- **Server Hardening**:
  - Disable unnecessary services and ports.  
  - Remove default accounts and credentials.  
- **Patch Management**: Automate OS, framework, and dependency updates.  
- **TLS Configuration**: Employ automated tools (e.g., SSL Labs) to verify strong TLS setup.  
- **File Permissions**: Restrict access to code, configs, and data directories to least-privileged accounts.  
- **Disable Debug**: Ensure production builds have debug endpoints and verbose logging disabled.  

---

## 9. Dependency Management

- Use lockfiles (`pom.xml`, `package-lock.json`, `requirements.txt`) for reproducible builds.  
- Vet and routinely scan dependencies with SCA tools (e.g., OWASP Dependency Check, Snyk).  
- Upgrade libraries promptly when security patches are released.  
- Remove unused packages to reduce attack surface.  

---

## 10. DevOps & CI/CD Security

- Store pipeline credentials in secure vaults; avoid plaintext environment variables.  
- Enforce code reviews and automated tests (linting, unit, integration, security scans) before merges.  
- Sign and verify artifacts for integrity.  
- Deploy from immutable artifacts (containers or versioned releases) instead of mutable branches.  

---

## 11. Monitoring, Auditing & Incident Response

- Centralize logs and metrics (ELK, Prometheus, Grafana).  
- Define alerts for anomalous patterns (failed logins, high error rates).  
- Maintain an incident response plan and conduct periodic drills.  

---

By following these guidelines, the Pegawai system will achieve strong, layered security, protecting sensitive employee data while maintaining functionality and performance.

*End of Document*