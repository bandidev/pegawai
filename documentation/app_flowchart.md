flowchart TD
    A[Start] --> B[User Login]
    B --> C[Main Dashboard]
    C --> D[Employee Profile Management]
    C --> E[Attendance and Leave Tracking]
    C --> F[Leave Management]
    F --> G{Leave Approval Required}
    G --> H[Approve Leave]
    G --> I[Reject Leave]
    H --> C
    I --> C
    C --> J[Payroll and Compensation]
    J --> C
    C --> K[Department and Role Assignment]
    K --> C
    C --> L[Reporting and Analytics]
    L --> C
    C --> M[API Integration]
    M --> C