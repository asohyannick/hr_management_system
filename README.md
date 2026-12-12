# 👥 Human Resource Management System

> A modern, secure and AI-assisted **HR & Payroll Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Hire, onboard, schedule, track leave, run payroll and look after your people, all in one place. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [🔐 Security & Data Privacy](#-security--data-privacy)
10. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
11. [📚 API Documentation](#-api-documentation)
12. [🧪 Testing](#-testing)
13. [🐳 Docker](#-docker)
14. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
15. [🩹 Troubleshooting](#-troubleshooting)
16. [🗺️ Roadmap](#️-roadmap)
17. [👨‍💻 Author](#-author)
18. [📄 License](#-license)

---

## 📖 Overview

The Human Resource Management System (HRMS) covers the whole employee journey for a company or a group of companies: recruitment, onboarding, employee records, contracts, attendance, leave, payroll, payslips, benefits, performance and exit. It replaces spreadsheets, paper files and manual payroll with a single, auditable and secure platform.

Salaries and personal data are among the most confidential data a company holds, so access is **need-to-know**, every pay change needs a **second approver**, and a **locked payroll run is never edited**: corrections go into a later run. 🔒

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, manages companies, roles and settings |
| 🏢 **Company Admin** | Manages the organisation structure, policies and reports |
| 🧑‍💼 **HR Manager** | Manages employee records, contracts, recruitment, leave policy and approvals |
| 💵 **Payroll Officer** | Prepares, calculates and submits payroll runs, and produces payslips and payment files |
| 👔 **Line Manager** | Approves leave and time for their team, runs appraisals and requests hires |
| 🔎 **Recruiter** | Posts jobs, screens candidates and schedules interviews |
| 🕵️ **Auditor** | Read-only access to records, approvals and audit logs |
| 🧑 **Employee** | Views payslips, requests leave, updates details and downloads documents |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password login with **JWT** access + refresh tokens 🔑
- [ ] Optional **single sign-on** (Google Workspace, Microsoft Entra) through OIDC 🔵
- [ ] Account activation and forgot / reset password flow (email via Resend) 📧
- [ ] First-login password change
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `COMPANY_ADMIN`, `HR_MANAGER`, `PAYROLL_OFFICER`, `LINE_MANAGER`, `RECRUITER`, `AUDITOR`, `EMPLOYEE`
- [ ] Method-level security (`@PreAuthorize`) and data-scope rules (an employee sees **only their own record**, a manager sees **only their team**, and **salary data needs a separate permission**)
- [ ] **Maker-checker (four-eyes)** for payroll and salary changes: nobody approves their own work 👀
- [ ] Strict **company isolation**: no company can read another company's data 🧱
- [ ] 2FA mandatory for HR and payroll roles, account lock after repeated failed logins, logout and token revocation

### 🏢 2. Organisation Structure
- [ ] Companies, branches, departments and cost centres
- [ ] Job positions, grades and salary bands
- [ ] Reporting lines and organisation chart
- [ ] Headcount budget per department
- [ ] Work calendars and public holidays per country or branch

### 🪪 3. Employee Records
- [ ] Personal details, contact, address, next of kin and emergency contacts
- [ ] Unique **employee number**
- [ ] Employment status: `ONBOARDING`, `ACTIVE`, `ON_LEAVE`, `SUSPENDED`, `TERMINATED`
- [ ] Bank details and tax or social security numbers (encrypted at rest) 🔒
- [ ] Documents: contracts, IDs, certificates and permits (object storage) 📁
- [ ] Employment history: transfers, promotions and role changes with effective dates
- [ ] Probation tracking and confirmation
- [ ] Bulk import/export (CSV / Excel)
- [ ] Employee photo and directory

### 🧲 4. Recruitment & Onboarding
- [ ] Job requisitions with approval
- [ ] Job postings and a careers page
- [ ] Applicant tracking: `APPLIED → SCREENING → INTERVIEW → OFFER → HIRED / REJECTED`
- [ ] Interview scheduling and structured scorecards
- [ ] Offer letters (PDF) and acceptance
- [ ] Onboarding checklists for HR, IT and managers ✅
- [ ] Conversion of a hired candidate into an employee
- [ ] Retention and deletion of unsuccessful candidates' data

### 📄 5. Contracts & Employment Terms
- [ ] Contract types: permanent, fixed term, part time, intern, contractor
- [ ] **Effective-dated salary history**, never overwritten 📈
- [ ] Salary changes need a second approver
- [ ] Promotions, transfers and probation outcomes
- [ ] Contract expiry reminders ⏰
- [ ] Termination, notice periods and final pay
- [ ] Employment verification letters

### ⏰ 6. Attendance & Time
- [ ] Clock in / clock out from web or mobile
- [ ] Shifts, rosters and overtime rules
- [ ] Timesheets with manager approval
- [ ] Late arrival and absence tracking
- [ ] Biometric and device integration (future)
- [ ] Corrections keep a record of who changed what and why

### 🏖️ 7. Leave Management
- [ ] Leave types: annual, sick, maternity, paternity, unpaid, compassionate and custom
- [ ] Entitlements, accrual and carry-over rules
- [ ] Requests, manager approval and cancellation
- [ ] **No overlapping leave** for the same employee 🚫
- [ ] **Balances can never go negative** unless policy allows
- [ ] Team and company leave calendar
- [ ] Public holidays and weekends excluded from leave days
- [ ] Leave encashment and liability reports

### 💵 8. Payroll
- [ ] Salary structures with earnings, allowances, deductions and employer contributions
- [ ] Configurable **statutory rules per country**: income tax, social security and others
- [ ] Pay periods and run type: regular or off-cycle
- [ ] Run workflow: `DRAFT → CALCULATED → APPROVED → PAID → CLOSED`
- [ ] **One regular run per period**, enforced by the system
- [ ] Gross-to-net calculation with proration for joiners and leavers
- [ ] Overtime, bonuses, commissions, loans, advances and arrears
- [ ] **A locked run is never edited**: corrections are posted in a later run 🔒
- [ ] Payroll variance report before approval (compare with last month)
- [ ] Posting of payroll journals to accounting

### 🧾 9. Payslips & Payments
- [ ] One **payslip per employee per run**, with every line itemised
- [ ] Payslip PDF stored in object storage, sent by email and shown in the portal
- [ ] Bank payment file export and mobile money payment lists
- [ ] Payment status tracking and failed payment handling
- [ ] Net pay must always equal gross minus deductions
- [ ] Reissue of a payslip creates a new version

### 📑 10. Statutory & Compliance
- [ ] Tax and social contribution calculation and reports
- [ ] Year-end employee tax statements
- [ ] Returns and filings for authorities (per country, future)
- [ ] Retention of payroll records for the legal period
- [ ] Audit-ready history of every rule and rate change

### 🎁 11. Benefits, Loans & Expenses
- [ ] Benefits and allowances (health, transport, housing)
- [ ] Staff loans and salary advances, repaid through payroll
- [ ] Expense claims with receipts and approval
- [ ] Reimbursement paid through payroll
- [ ] Equipment and asset assignment

### 📈 12. Performance & Training
- [ ] Goals and objectives
- [ ] Appraisal cycles with self, manager and HR review
- [ ] Feedback and development plans
- [ ] Training catalogue, enrolment and records
- [ ] Certification and licence expiry reminders ⏰
- [ ] 360 feedback (future)

### 🌐 13. Employee Self-Service
- [ ] View and update personal details (sensitive changes need approval)
- [ ] Download payslips and tax statements
- [ ] Request leave, time off and documents
- [ ] Submit expense claims
- [ ] View policies, directory and organisation chart
- [ ] Flutter mobile app (future) 📱

### 📁 14. Documents Management
- [ ] Contracts, policies, letters, certificates and payslips
- [ ] Categories, versioning and retention rules
- [ ] Secure access with **pre-signed URLs**
- [ ] Digital signatures and policy acknowledgement ✍️

### 📣 15. Notifications & Communication
- [ ] Transactional emails via **Resend** (leave decisions, payslip ready, contract expiry, birthdays)
- [ ] In-app notifications for approvals waiting
- [ ] Company announcements
- [ ] Reminders for probation, contract and document expiry
- [ ] SMS / WhatsApp notifications (future)

### 🤖 16. AI-Powered Features (Spring AI)
- [ ] HR assistant chatbot answering policy questions from approved documents 💬
- [ ] Job description and offer letter drafts for HR review ✍️
- [ ] Summaries of candidate profiles for recruiters (assistive only)
- [ ] Suggested wording for appraisal feedback, edited by the manager
- [ ] Attrition and absence trend insights (future, aggregated only)

### 📊 17. Reporting & Analytics
- [ ] Headcount, joiners, leavers and turnover
- [ ] Absence, lateness and leave balances
- [ ] Payroll cost by department, branch and period
- [ ] Overtime and allowance costs
- [ ] Recruitment funnel and time to hire
- [ ] Training and compliance status
- [ ] Export to CSV / Excel / PDF

### 🛠️ 18. System Administration
- [ ] Manage roles, permissions and system settings
- [ ] Configurable pay components, tax rules, leave types, holidays, templates and approval flows
- [ ] **Audit logs** of every access to and change of employee and salary data (who, what, when, why) 📜
- [ ] Data backup, disaster recovery and retention policies

### 🧱 19. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Privacy**: least-privilege access to personal and salary data, and alignment with applicable data protection and labour law
- [ ] **Integrity**: ACID transactions, locked payroll runs, effective-dated history, no silent edits
- [ ] **Accuracy**: payroll calculated with `BigDecimal` and documented rounding rules
- [ ] **Performance**: payroll runs for large headcounts, pagination, indexed queries
- [ ] **Reliability**: idempotent, restartable payroll and export jobs
- [ ] **Observability**: structured logging, Actuator health and metrics
- [ ] **Quality**: ≥ 80 % unit-test coverage on services
- [ ] **Scalability**: stateless API, horizontally scalable via Docker

### ➕ 20. Future Modules *(to be added)*
- [ ] Succession planning and talent pools
- [ ] Multi-country payroll
- [ ] Shift bidding and workforce planning
- [ ] Biometric attendance devices
- [ ] Benefits administration with providers
- [ ] _Reserved for upcoming business requirements_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔵 SSO | **OAuth2 / OIDC** (optional) | Company single sign-on (e.g. Google Workspace, Microsoft Entra) |
| 🐘 Database | **PostgreSQL** | Primary datastore for HR and payroll records |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Caching & rate-limit counters |
| 🗂️ Storage | **S3-compatible** (SeaweedFS locally) | Contracts, payslips, employee documents |
| 🏦 Payments | **Bank file / mobile money export** | Salary payment files |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | HR assistant & drafting |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito + Testcontainers** | Unit & integration tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | HR back office and employee self-service |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
                    ┌─────────────────────────┐
                    │      Angular 22 SPA     │
                    │ (HR Staff / Employee)   │
                    └────────────┬────────────┘
                                 │ HTTPS + JWT / SSO
                    ┌────────────▼────────────┐
                    │   Spring Boot 4.2 API   │
                    │  Controller → Service → │
                    │ Repository (+DTO/Mapper)│
                    └───┬─────┬─────┬─────┬───┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │ S3 Storage │   │ External APIs  │
 │ HR + Pay-  │  │   (cache)   │ │ (contracts,│   │ Resend·OIDC    │
 │ roll+Flyway│  │             │ │  payslips) │   │ Bank files·AI  │
 └────────────┘  └─────────────┘ └────────────┘   └────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

**Tenancy rule:** every business record belongs to a **company**, and every query is filtered by it. 🔒

**Payroll rule:** only the **payroll service** may calculate and lock payroll runs and payslips. A locked run is never edited, only corrected in a later run. 💵

---

## 📂 Project Structure

```
hrPayRoll/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohPayroll/hrPayRoll/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, S3, OpenAPI, SSO, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, employee/leave/payroll status, etc.)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (money, payroll calculation, dates, JWT…)
│   │   │   └── 📄 HrPayRollApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email, payslip, contract & letter templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-dev.yaml       # Development (laptop and shared server)
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # Tests (mirrors main packages)
├── 📄 .env.example
├── 📄 docker-compose.yml
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `hr-ui/`) and talks to this API over REST.
> 📌 Adjust the base package (`com.asohPayroll.hrPayRoll`) and application class name to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd hrPayRoll

# 2️⃣ Create your local env file, then fill in the values (see Configuration)
cp .env.example .env

# 3️⃣ Start infrastructure (PostgreSQL, Redis, S3 storage)
docker compose up -d postgres redis storage

# 4️⃣ Load the variables and run the API with the "dev" profile
set -a; source .env; set +a
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Windows PowerShell:

```powershell
Get-Content .env | Where-Object { $_ -match '^\s*[^#].*=' } | ForEach-Object {
  $name, $value = $_ -split '=', 2
  Set-Item "env:$($name.Trim())" $value.Trim()
}
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| S3 endpoint | http://localhost:8333 |

### 🅰️ Run the Frontend

```bash
cd hr-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → your Spring Boot application**
2. Set **Active profiles** to `dev`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

> ⚠️ Use **synthetic test data only** in dev and test environments. Never copy real employee or salary data into a developer machine.

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `dev` | Your laptop with Docker services, and the shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `dev`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=hrpayroll
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ S3-compatible storage
S3_ENDPOINT=http://localhost:8333
S3_ACCESS_KEY=hrpayroll_local
S3_SECRET_KEY=change_me
S3_BUCKET=hrpayroll-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key (national IDs, bank account numbers, tax IDs)
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 👥 HR and payroll defaults
BASE_CURRENCY=XAF
BUSINESS_TIMEZONE=Africa/Douala
PAY_FREQUENCY=MONTHLY

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Single sign-on (optional)
OIDC_ISSUER_URI=https://accounts.example.com
OIDC_CLIENT_ID=xxx
OIDC_CLIENT_SECRET=xxx

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_employees_leave_and_payroll.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below shows how PostgreSQL can enforce **no overlapping salary periods**, **no overlapping leave**, **non-negative leave balances**, **four-eyes payroll approval**, **one regular run per period** and **locked payroll after approval**. Companies, departments and users live in other migrations, so their foreign keys are left out here.

```sql
-- V1__create_employees_leave_and_payroll.sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE employees (
    id              BIGSERIAL PRIMARY KEY,
    company_id      BIGINT      NOT NULL,
    employee_number VARCHAR(30) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'
                    CHECK (status IN ('ONBOARDING', 'ACTIVE', 'ON_LEAVE', 'SUSPENDED', 'TERMINATED')),
    hired_on        DATE        NOT NULL,
    terminated_on   DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (terminated_on IS NULL OR terminated_on >= hired_on),
    UNIQUE (company_id, employee_number),
    UNIQUE (id, company_id)
);

-- effective-dated salary history: new rows, never overwrites
CREATE TABLE salary_records (
    id             BIGSERIAL PRIMARY KEY,
    company_id     BIGINT        NOT NULL,
    employee_id    BIGINT        NOT NULL,
    base_salary    NUMERIC(19,4) NOT NULL CHECK (base_salary > 0),
    currency       CHAR(3)       NOT NULL,
    effective_from DATE          NOT NULL,
    effective_to   DATE,                              -- NULL = still current
    created_by     BIGINT        NOT NULL,
    approved_by    BIGINT        NOT NULL,
    CHECK (effective_to IS NULL OR effective_to > effective_from),
    -- maker-checker: a salary change cannot be approved by its creator
    CHECK (approved_by <> created_by),
    FOREIGN KEY (employee_id, company_id) REFERENCES employees (id, company_id),
    -- an employee cannot have two salaries for overlapping dates
    EXCLUDE USING gist (employee_id WITH =,
                        daterange(effective_from, effective_to, '[)') WITH &&)
);

CREATE TABLE leave_requests (
    id          BIGSERIAL PRIMARY KEY,
    company_id  BIGINT      NOT NULL,
    employee_id BIGINT      NOT NULL,
    leave_type  VARCHAR(30) NOT NULL,
    start_date  DATE        NOT NULL,
    end_date    DATE        NOT NULL,                 -- last day of leave
    status      VARCHAR(20) NOT NULL DEFAULT 'PENDING'
                CHECK (status IN ('PENDING', 'APPROVED', 'REJECTED', 'CANCELLED')),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (end_date >= start_date),
    FOREIGN KEY (employee_id, company_id) REFERENCES employees (id, company_id),
    -- no overlapping pending or approved leave for the same employee
    EXCLUDE USING gist (employee_id WITH =,
                        daterange(start_date, end_date, '[]') WITH &&)
        WHERE (status IN ('PENDING', 'APPROVED'))
);

CREATE TABLE leave_balances (
    employee_id   BIGINT        NOT NULL REFERENCES employees(id),
    leave_type    VARCHAR(30)   NOT NULL,
    year          INT           NOT NULL,
    entitled_days NUMERIC(5,2)  NOT NULL CHECK (entitled_days >= 0),
    used_days     NUMERIC(5,2)  NOT NULL DEFAULT 0 CHECK (used_days >= 0),
    PRIMARY KEY (employee_id, leave_type, year),
    -- a balance can never go negative
    CHECK (used_days <= entitled_days)
);

CREATE TABLE payroll_runs (
    id            BIGSERIAL PRIMARY KEY,
    company_id    BIGINT      NOT NULL,
    period_start  DATE        NOT NULL,
    period_end    DATE        NOT NULL,
    run_type      VARCHAR(20) NOT NULL DEFAULT 'REGULAR'
                  CHECK (run_type IN ('REGULAR', 'OFF_CYCLE')),
    status        VARCHAR(20) NOT NULL DEFAULT 'DRAFT'
                  CHECK (status IN ('DRAFT', 'CALCULATED', 'APPROVED', 'PAID', 'CLOSED', 'CANCELLED')),
    calculated_by BIGINT      NOT NULL,
    approved_by   BIGINT,
    version       BIGINT      NOT NULL DEFAULT 0,        -- optimistic locking
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (period_end >= period_start),
    -- maker-checker: the approver cannot be the person who calculated the run
    CHECK (approved_by IS NULL OR approved_by <> calculated_by),
    CHECK (status NOT IN ('APPROVED', 'PAID', 'CLOSED') OR approved_by IS NOT NULL),
    UNIQUE (id, company_id)
);

-- one regular run per company per period
CREATE UNIQUE INDEX uq_one_regular_run_per_period
    ON payroll_runs (company_id, period_start, period_end)
    WHERE run_type = 'REGULAR' AND status <> 'CANCELLED';

CREATE TABLE payslips (
    id               BIGSERIAL PRIMARY KEY,
    run_id           BIGINT        NOT NULL REFERENCES payroll_runs(id),
    employee_id      BIGINT        NOT NULL REFERENCES employees(id),
    currency         CHAR(3)       NOT NULL,
    gross            NUMERIC(19,4) NOT NULL CHECK (gross >= 0),
    total_deductions NUMERIC(19,4) NOT NULL CHECK (total_deductions >= 0),
    net              NUMERIC(19,4) NOT NULL,
    -- net pay always equals gross minus deductions
    CHECK (net = gross - total_deductions),
    -- one payslip per employee per run
    UNIQUE (run_id, employee_id)
);

CREATE TABLE payslip_lines (
    id             BIGSERIAL PRIMARY KEY,
    payslip_id     BIGINT        NOT NULL REFERENCES payslips(id),
    component_code VARCHAR(30)   NOT NULL,
    kind           VARCHAR(25)   NOT NULL
                   CHECK (kind IN ('EARNING', 'DEDUCTION', 'EMPLOYER_CONTRIBUTION')),
    amount         NUMERIC(19,4) NOT NULL CHECK (amount >= 0)
);

CREATE INDEX idx_salary_employee   ON salary_records (employee_id, effective_from);
CREATE INDEX idx_leave_employee    ON leave_requests (employee_id, start_date);
CREATE INDEX idx_payslips_employee ON payslips (employee_id);
CREATE INDEX idx_lines_payslip     ON payslip_lines (payslip_id);

-- once a run is approved, paid or closed, its payslips and lines are locked
CREATE FUNCTION forbid_change_after_approval() RETURNS TRIGGER AS $$
DECLARE
    v_run_id BIGINT;
    v_status VARCHAR(20);
BEGIN
    IF TG_TABLE_NAME = 'payslips' THEN
        v_run_id := COALESCE(NEW.run_id, OLD.run_id);
    ELSE
        SELECT run_id INTO v_run_id FROM payslips
        WHERE id = COALESCE(NEW.payslip_id, OLD.payslip_id);
    END IF;

    SELECT status INTO v_status FROM payroll_runs WHERE id = v_run_id;
    IF v_status IN ('APPROVED', 'PAID', 'CLOSED') THEN
        RAISE EXCEPTION 'Payroll run % is locked; post an adjustment in a later run', v_run_id;
    END IF;
    RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_payslips_locked
    BEFORE INSERT OR UPDATE OR DELETE ON payslips
    FOR EACH ROW EXECUTE FUNCTION forbid_change_after_approval();

CREATE TRIGGER trg_payslip_lines_locked
    BEFORE INSERT OR UPDATE OR DELETE ON payslip_lines
    FOR EACH ROW EXECUTE FUNCTION forbid_change_after_approval();
```

> 💡 These triggers do not stop `TRUNCATE` or a table owner disabling them. In production, run the application with a database role that does not own the tables. Tax bands, social contributions, proration and overtime rules change by country and over time, so keep them in the service layer and configuration, and calculate with `BigDecimal` and an explicit `RoundingMode`.

---

## 🔐 Security & Data Privacy

Employee files hold identity numbers, bank details, health information, performance reviews and salaries. 🛡️ Treat them as highly confidential, and follow the labour, tax and data protection laws that apply where you operate.

- 🔑 **JWT**: short-lived access token + rotating refresh token; stateless sessions
- 🛡️ **RBAC + data scoping**: roles enforced with `@PreAuthorize`, plus company, department, reporting-line and ownership checks in services
- 💰 **Salary data needs its own permission**: being a line manager or HR officer does not automatically allow seeing pay
- 👀 **Maker-checker** for salary changes, payroll approval, bank detail changes, terminations and role changes
- 🏦 **Bank detail changes** are a common fraud: require re-authentication, notify the employee and hold the change until verified
- 🔒 **Encryption**: national IDs, tax IDs and bank account numbers encrypted at rest (field-level); TLS everywhere in transit
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins
- ✅ Bean Validation on every request DTO
- 📜 **Append-only audit trail** for every **read** of salary and sensitive data, and every create, update and approval
- 🚫 Never log tokens, passwords, salaries, bank details, health data or personal identifiers
- 🧯 Rate limiting on login, password-reset and payslip download endpoints (Redis counters)
- 🔗 Contracts, payslips and documents are served via **short-lived pre-signed URLs**, after an access check and audit entry
- 🧾 Protect payment files: restrict who can export them, record each export and verify totals before sending to the bank
- ⚖️ **Fair hiring and treatment**: do not use protected characteristics in screening, and keep reasons for decisions
- 🗑️ Apply retention rules, delete unsuccessful candidate data on schedule, and support employee access and correction requests
- 🧪 Use anonymised or synthetic data outside production, **never real salaries**

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ⚠️ **Never send identifiable employee data, salaries or bank details to an external model** unless it is de-identified and your company has approved the provider and a data-processing agreement
- AI is **assistive only**. It never hires, rejects, promotes, disciplines, terminates, sets pay or approves payroll or leave
- Candidate summaries must not rank people on protected characteristics, and a human reviews every screening decision
- The HR assistant answers only from approved policies and the signed-in employee's **own** data, and refers sensitive cases to HR
- Label AI-generated content clearly in the UI and keep a record of what was generated and who approved it
- Treat user messages, CVs and uploaded documents as untrusted input (prompt injection)
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block HR or payroll operations

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

Example requests:

Request leave:

```http
POST /api/v1/leave-requests
Authorization: Bearer <token>
Content-Type: application/json

{
  "leaveType": "ANNUAL",
  "startDate": "2027-03-15",
  "endDate": "2027-03-19",
  "reason": "Family visit"
}
```

Start a payroll run, then approve it as a **different** user:

```http
POST /api/v1/payroll-runs
Authorization: Bearer <payroll-officer-token>
Content-Type: application/json

{
  "periodStart": "2027-01-01",
  "periodEnd": "2027-01-31",
  "runType": "REGULAR"
}
```

```http
POST /api/v1/payroll-runs/58/approve
Authorization: Bearer <second-approver-token>
```

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=PayrollServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🐘 Test leave, salary and payroll constraints against **real PostgreSQL** with Testcontainers, not H2
- 🧾 Name tests clearly: `shouldRejectApproval_whenApproverIsTheCalculator()`
- 📐 Follow **Arrange → Act → Assert**
- 🧮 Test gross-to-net, tax bands, proration, overtime and leave accrual with edge cases (mid-month hires and leavers, leap years, rounding, retroactive raises)
- ⚖️ Assert that net pay equals gross minus deductions for every payslip, and that a locked run never changes
- 🔐 Test access rules: an employee cannot see another employee's payslip, a manager cannot see team salaries without the salary permission
- 🔁 Test two payroll runs started at once for the same period, overlapping leave requests, repeated payment file exports and leave balance updates under concurrency
- 🚫 No real network calls (Resend, the identity provider and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure. It reads its values from your `.env` file.

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports: ["127.0.0.1:5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["127.0.0.1:6379:6379"]

  storage:
    image: chrislusf/seaweedfs   # pin a version tag for shared environments
    command: mini -dir=/data
    environment:
      AWS_ACCESS_KEY_ID: ${S3_ACCESS_KEY}
      AWS_SECRET_ACCESS_KEY: ${S3_SECRET_KEY}
      S3_BUCKET: ${S3_BUCKET}
    ports: ["127.0.0.1:8333:8333"]
    volumes: [s3data:/data]

volumes:
  pgdata:
  s3data:
```

> 💡 Use **path-style access** in your S3 client when pointing it at SeaweedFS.

Build the API image (requires a `Dockerfile` in the project root):

```bash
./mvnw clean package
docker build -t hrpayroll-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, SSO client secret, AI key…)
- [ ] 🔏 Read the data privacy rules and sign the team's confidentiality agreement
- [ ] ▶️ Run the app with the `dev` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and this guide
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/HR-21-payroll-run` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(leave): block overlapping leave requests
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(payroll): cover mid-month hire proration
refactor(employee): extract employee number generator
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1 approval**, or **2** for payroll, salary and security changes
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 💰 Use `BigDecimal` for money and rates, never `float` or `double`; always pair an amount with its **currency**; state the `RoundingMode`
- 🔄 Use `@Transactional` on service methods that modify data
- 🧱 Filter every query by **company** and check ownership or reporting line in the service layer
- 📤 Never call external services inside a database transaction; use a **transactional outbox**
- 📝 Locked payroll runs, payslips and salary history are never overwritten or hard deleted: use reversals and new versions
- 🌍 Store timestamps in UTC; keep due dates as `LocalDate`
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/employees`, `/api/v1/leave-requests/{id}`
- Correct HTTP verbs and status codes (`201` on create, `404`, `409` for conflicts, `422` for business rule failures, `429` for rate limits)
- Require an `Idempotency-Key` header on every payroll payment `POST`
- Send amounts as **decimal strings** with a currency code
- Paginate lists: `?page=0&size=20&sort=createdAt,desc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-08T17:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "Employee 42 already has leave booked for these dates",
  "path": "/api/v1/leave-requests"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (departments, positions, leave types, holidays, pay components)
- Always set a **TTL**
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- **Never** cache salary or personal data without a user-scoped key and a short TTL
- **Never** decide whether access rights from a stale cache

### 🗂️ File Upload Rules (S3 Storage)

- Validate content type and size, and scan for malware before accepting a file
- Store files under structured keys: `employees/{employeeId}/contracts/{uuid}.pdf`, `payslips/{payrollRunId}/{employeeId}/{uuid}.pdf`
- Use opaque keys: no names or national IDs in file paths
- Save only the object key in the database
- Serve private documents through **pre-signed URLs** with short expiry, after an access check and audit entry

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Tests added or updated
- [ ] No secrets, debug prints or commented-out code
- [ ] No employee, salary or bank data in logs, test fixtures or screenshots
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules, company isolation and audit logging reviewed for new endpoints
- [ ] Payroll and leave flows checked for concurrency and idempotency
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs (with no personal data)
- 🔐 Report security issues and suspected data exposure **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=dev` and check `DB_*` values |
| Flyway migrations do not run | Spring Boot 4 needs `spring-boot-starter-flyway`, plus `flyway-database-postgresql` |
| `gist operator class` / `daterange` error in migration | Enable the extension first: `CREATE EXTENSION IF NOT EXISTS btree_gist;` |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| `409 Conflict` when requesting leave | The employee already has pending or approved leave for those dates |
| Payroll run is locked | Approved, paid and closed runs cannot change. Post the correction as an adjustment in a later run |
| `403 Forbidden` on an employee record | The user is outside the company, team or ownership scope |
| `docker compose` cannot pull `minio/minio` | That image is no longer published. Use the `storage` service shown above |
| Port 5432/6379/8333 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, maker-checker, companies, global error handling, audit logs
- [ ] 🏢 Organisation structure and 🪪 employee records
- [ ] 📄 Contracts and salary history
- [ ] 🏖️ Leave and ⏰ attendance
- [ ] 💵 Payroll and 🧾 payslips
- [ ] 📑 Statutory reports and payment files
- [ ] 🧲 Recruitment and onboarding
- [ ] 🎁 Benefits, loans and expenses
- [ ] 📈 Performance and training
- [ ] 🌐 Employee self-service
- [ ] 📊 Analytics & reporting
- [ ] 🤖 AI HR assistant
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Happy coding! 🚀</p>