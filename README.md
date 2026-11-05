# HRIS — Human Resource Information System

![Laravel CI](https://github.com/muhamadmuhibudin/hrisapp/actions/workflows/tests.yml/badge.svg)
![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-25%20Passed%20(105%20Assertions)-2ea44f)

A portfolio project simulating a real-world Human Resource Information System used in modern companies.

🔗 **Live Demo:** [https://hrisapp.up.railway.app](https://hrisapp.up.railway.app)

---

## Overview

HRIS is a Human Resource Information System built with **Laravel 12** and **PHP 8.3** to manage employee data, tasks, attendance, payroll, leave approval workflows, and audit logs in one integrated platform.

The application supports **Super Admin**, **HR Manager**, and **Employee** roles with distinct access levels, policy-driven authorization, background email notifications, and a versioned **RESTful API (`v1`)**. Built as a Fullstack & Backend Laravel portfolio project, it emphasizes clean architecture, data integrity, and production readiness.

---

## Key Features

- **Authentication & Role-Based Authorization (RBAC):** Custom role middleware and Laravel Policies enforced across Web routes and Sanctum-protected API endpoints (`Super Admin`, `HR Manager`, `Employee`).
- **Employee, Department & Role Management:** Full CRUD operations with soft deletes, relational integrity, and UTF-8 BOM CSV exports (Excel-ready).
- **Task Assignment & Status Tracking:** Assign tasks to employees and monitor completion progress.
- **Attendance (Presence) Management:** Daily check-in/check-out with duplicate check-in prevention and attendance recap exports.
- **Automated Payroll Engine & Payslips:** Dynamic net salary calculation (base salary, bonuses, and attendance deductions with zero-floor protection), CSV reporting, and printable PDF-ready payslips.
- **Leave Approval Workflow & Overlap Prevention:** Blocks conflicting leave dates, enforces idempotent state transitions (`pending`, `approved`, `rejected`), and tracks approver metadata (`approved_by`, `approved_at`, `rejected_by`, `rejected_at`).
- **Queued Email Notifications (`ShouldQueue`):** Dispatches background email alerts to HR/Admin upon new leave submissions and notifies employees when their leave request is approved or rejected.
- **Polymorphic Activity Audit Logs:** Immutable audit trail recording sensitive state changes (`leave.approved`, `leave.rejected`, `leave.updated`, `leave.deleted`, payroll runs, and employee updates).
- **RESTful API (`v1`) + Postman Collection:** 13 versioned endpoints secured with Laravel Sanctum Bearer tokens, complete with an importable Postman collection at [`docs/postman_collection.json`](docs/postman_collection.json).
- **Dashboard Analytics:** Summary metrics, interactive Chart.js visualizations, and recent activity feeds.

---

## Tech Stack

### Backend
- **Laravel 12** & **PHP 8.3**
- **Laravel Sanctum** (API Token Authentication)
- **Laravel Breeze** (Web Authentication)
- **MySQL** (Production) / **SQLite** (Local & Automated Testing)

### Frontend
- **Blade Template Engine**
- **Bootstrap 5 (Mazer Admin UI)** & **Tailwind CSS**
- **Alpine.js**, **Chart.js**, **Flatpickr**, & **Simple-DataTables**

### Testing & DevOps
- **PHPUnit** (25 automated tests, 105 assertions)
- **GitHub Actions CI** (Automated test pipeline on push/PR)
- **Railway** (Cloud Deployment)

---

## Database Design

The database schema was designed using an ERD prior to implementation with normalized relationships and auditability in mind. Main tables include:

- `users`
- `employees`
- `departments`
- `roles`
- `tasks`
- `presences`
- `payrolls`
- `leave_requests` (includes `approved_by`, `approved_at`, `rejected_by`, `rejected_at`)
- `activity_logs` (polymorphic audit trail)
- `personal_access_tokens` & `jobs`

---

## RESTful API (`v1`) Reference

Base URL: `/api/v1` — Protected endpoints require `Authorization: Bearer <token>`. Import [`docs/postman_collection.json`](docs/postman_collection.json) into Postman for ready-to-run requests with automatic token capture.

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/login` | Public | Authenticate user and issue Sanctum token |
| `GET` | `/api/v1/me` | Authenticated | Retrieve authenticated user profile and role |
| `POST` | `/api/v1/logout` | Authenticated | Revoke active Sanctum access token |
| `GET` | `/api/v1/employees` | Admin / HR | List paginated employee records |
| `GET` | `/api/v1/employees/{id}` | Admin / HR | View detailed employee profile |
| `GET` | `/api/v1/presences` | Authenticated | List attendance logs (scoped by role) |
| `POST` | `/api/v1/presences/check-in` | Employee | Record daily attendance check-in |
| `POST` | `/api/v1/presences/check-out` | Employee | Record daily attendance check-out |
| `GET` | `/api/v1/leave-requests` | Authenticated | List leave requests with approver metadata |
| `POST` | `/api/v1/leave-requests` | Employee | Submit leave request with overlap check |
| `PATCH` | `/api/v1/leave-requests/{id}/status` | Admin / HR | Approve (`approved`) or reject (`rejected`) leave |
| `GET` | `/api/v1/payrolls` | Authenticated | List payroll records (scoped by role) |
| `GET` | `/api/v1/payrolls/{id}` | Authenticated | View individual payroll breakdown |

---

## Automated Test Suite

The test suite runs against an isolated SQLite `:memory:` database using `RefreshDatabase` and `Notification::fake()` (**25 tests, 105 assertions**) and executes automatically via **GitHub Actions CI**:

- `Tests\Unit\HrisBusinessLogicTest` — Payroll deduction math, leave date overlap detection, and `ActivityLog::record()` persistence.
- `Tests\Feature\AuthAndRoleAccessTest` — Authentication flows and RBAC route restrictions.
- `Tests\Feature\LeaveAndPresenceTest` — Leave submission, immutability of processed leaves, and duplicate check-in prevention.
- `Tests\Feature\LeaveApprovalWorkflowTest` — HR approval/rejection permissions, double-processing guards, and approver metadata storage.
- `Tests\Feature\LeaveNotificationTest` — `ShouldQueue` contract verification and email notification dispatching across Web and API flows.
- `Tests\Feature\Api\HrisApiTest` — Sanctum token lifecycle, RBAC enforcement, overlap validation, and scoped payroll visibility.

Run the test suite locally:

```bash
php artisan test
```

---

## Installation Guide

```bash
# 1. Clone the repository
git clone https://github.com/muhamadmuhibudin/hrisapp.git
cd hrisapp

# 2. Install PHP & frontend dependencies
composer install
npm install
npm run build

# 3. Configure environment & database
cp .env.example .env
php artisan key:generate

# 4. Run migrations & seed demo accounts
php artisan migrate --seed

# 5. Start local server & queue worker
php artisan serve
php artisan queue:work
```

The application will be available at `http://localhost:8000`.

---

## Demo Accounts

### Super Admin
- **Email:** `superadmin@example.com`
- **Password:** `password`

### HR Manager
- **Email:** `hr@example.com`
- **Password:** `password`

### Employee
- **Email:** `employee@example.com`
- **Password:** `password`

---

## System Design Highlights

- **Policy-Driven Authorization:** Strict separation of privileges across Super Admin, HR Manager, and Employee roles in both Web controllers and REST API endpoints.
- **Idempotent State Machine:** Prevents race conditions or duplicate processing on leave approvals and daily attendance check-ins.
- **Auditability & Background Processing:** Critical HR mutations are logged polymorphically in `activity_logs`, while email notifications are decoupled via Laravel Queues (`ShouldQueue`).
- **API-First Extensibility:** Decoupled JSON API Resources (`v1`) ready for SPA or mobile client integration.

---

## Purpose of This Project

- Demonstrates fullstack & backend Laravel engineering capabilities
- Implements real-world HR business workflows and payroll calculations
- Applies policy-based authorization, automated testing, and CI/CD pipelines
- Uses relational database design and cloud-ready deployment practices

---

## Remote Readiness

- Clean, modular, and maintainable Laravel 12 codebase
- Automated test suite (25 tests) verified on every commit via GitHub Actions
- Complete RESTful API (`v1`) with Postman documentation for cross-team collaboration
- Deployed and verified in a cloud environment (Railway)

---

## Future Improvements

- Shift scheduling and dynamic work-hour rules per department
- Geolocation / IP-restricted attendance check-in validation
- Multi-level leave approval chains (Team Lead -> HR Manager)
- Two-Factor Authentication (2FA) for administrative accounts

---

## Author

**Muhammad Muhibudin**  
Fullstack & Backend Laravel Developer  
- GitHub: [github.com/muhamadmuhibudin](https://github.com/muhamadmuhibudin)
- Portfolio: [muhamadmuhibudin.github.io](https://muhamadmuhibudin.github.io)

---

## Notes for Recruiter

This project simulates a real-world HRIS commonly used in modern companies. It was engineered following Laravel best practices—combining RBAC policies, audit logging, queued notifications, RESTful API design, and automated PHPUnit testing verified by GitHub Actions CI.
