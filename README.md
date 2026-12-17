# Staffing & Employment Portal

A full-stack web platform connecting jobseekers, employers, and staffing administrators for job discovery, candidate management, and employee timesheet tracking.

## What This Project Does

The platform serves as an end-to-end digital staffing and employment hub. Jobseekers can register, verify their accounts, build detailed profiles with resumes and work history, search and save job listings, apply to open roles, and log daily work hours through an integrated punch-in/punch-out timesheet system.

Employers use a dedicated portal to publish and manage job openings, review applicant pipelines, search candidate listings, and monitor workforce timesheets. Platform administrators oversee the entire ecosystem through a centralized back-office dashboard with role-based access, application status workflows, date-range reporting, and Excel data exports.

By combining recruitment workflows with post-hire time tracking in a single web application, the platform streamlines both talent acquisition and ongoing workforce operations for the client.

## Architecture Overview

```mermaid
flowchart TD
    Client["Web Browser (Jobseeker / Employer / Admin)"]
    Apache["Apache Web Server (.htaccess URL Rewriting)"]
    PublicFE["Public & Jobseeker Portal (Root PHP + Bootstrap/jQuery)"]
    EmployerFE["Employer Portal (/employers PHP + Bootstrap)"]
    AdminFE["Admin Back-Office (/admin PHP + Codebase UI)"]
    PDO["PHP Data Objects (PDO) Layer"]
    MySQL[("MySQL / MariaDB Database")]
    SMTP["External SMTP Mail Server (PHPMailer)"]
    FS["Local File Storage (/Jobseekersresumes, /employers/employerslogo)"]

    Client --> Apache
    Apache --> PublicFE
    Apache --> EmployerFE
    Apache --> AdminFE
    PublicFE --> PDO
    EmployerFE --> PDO
    AdminFE --> PDO
    PDO --> MySQL
    PublicFE --> SMTP
    EmployerFE --> SMTP
    AdminFE --> SMTP
    PublicFE --> FS
    EmployerFE --> FS
```

See [docs/architecture.md](docs/architecture.md) for component responsibilities and detailed request flows.

## Tech Stack

| Layer | Technology | Why It Was Chosen |
| --- | --- | --- |
| Backend Runtime | PHP (7.4+ / 8.x) | Widely supported on shared/cPanel and Apache/XAMPP hosting with minimal deployment overhead. |
| Web Server & Routing | Apache HTTP Server + `mod_rewrite` | Provides clean extensionless URLs via `.htaccess` rewrite rules and custom 404 handling. |
| Database | MySQL / MariaDB | Reliable relational storage for structured entities (users, jobs, applications, timesheets). |
| Data Access | PHP Data Objects (PDO) | Native prepared-statement support for parameterized SQL queries without heavy ORM overhead. |
| Frontend UI | HTML5, CSS3, Bootstrap 4, jQuery, CKEditor | Rapid server-rendered UI development, responsive layouts, AJAX filtering, and rich-text job descriptions. |
| Admin Asset Pipeline | Gulp 3.9, Sass, UglifyJS (`admin/package.json`) | Compiles and minifies the Codebase Bootstrap 4 admin theme assets. |
| Email Delivery | PHPMailer (SMTP / STARTTLS) | Reliable transactional email delivery for OTPs, registration confirmations, and password resets. |

## Prerequisites

- **PHP**: 7.4 or higher (with `pdo_mysql`, `mbstring`, `openssl`, and `curl` extensions enabled)
- **Web Server**: Apache with `mod_rewrite` enabled (e.g., XAMPP, LAMP, or cPanel hosting)
- **Database**: MySQL 5.7+ or MariaDB 10.4+
- **Composer** (optional, if reinstalling PHP dependencies in `vendor/`)
- **Node.js & npm** (optional, only required if rebuilding admin theme assets via Gulp in `admin/`)

## Local Setup Steps

1. **Clone the repository** into your web server's document root (e.g., `htdocs/`):
   ```bash
   git clone <repository-url> staffing-portal
   cd staffing-portal
   ```

2. **Create and import the database**:
   - Create a new MySQL/MariaDB database (e.g., `staffing_platform_db`).
   - Import the provided SQL schema dump (e.g., via phpMyAdmin or MySQL CLI):
     ```bash
     mysql -u root -p staffing_platform_db < <schema-dump-file>.sql
     ```

3. **Configure database credentials**:
   - Update `DB_HOST`, `DB_USER`, `DB_PASS`, and `DB_NAME` in:
     - `includes/config.php`
     - `admin/includes/dbconnection.php`
     - `employers/includes/config.php`
     - `employers/includes/dbconnection.php`

4. **Configure SMTP settings**:
   - Update the PHPMailer SMTP host, port, username, and password placeholders in the mail-sending scripts (e.g., `employees.php`, `send_reset_link.php`, `contact-us.php`).

5. **Enable Apache `mod_rewrite`**:
   - Ensure `.htaccess` overrides (`AllowOverride All`) are enabled in your Apache virtual host configuration so extensionless URLs resolve properly.

6. **(Optional) Rebuild Admin UI assets**:
   ```bash
   cd admin
   npm install
   npx gulp
   ```

7. **Access the application**:
   - Public / Jobseeker Portal: `http://localhost/<project-folder>/`
   - Employer Portal: `http://localhost/<project-folder>/employers/`
   - Admin Portal: `http://localhost/<project-folder>/admin/`

## Environment Variables & Configuration

> **Note:** The codebase currently defines configuration values as PHP constants (`define(...)`) and inline variables rather than reading from a `.env` file. The table below documents the configuration keys required across the application using safe placeholders.

| Name | Purpose | Example Placeholder |
| --- | --- | --- |
| `DB_HOST` | MySQL/MariaDB server hostname | `localhost` |
| `DB_USER` | Database username | `db_user` |
| `DB_PASS` | Database user password | `<your-db-password>` |
| `DB_NAME` | Target database schema name | `staffing_platform_db` |
| `SMTP_HOST` | Outbound SMTP server hostname | `smtp.example.com` |
| `SMTP_PORT` | Outbound SMTP port (STARTTLS) | `587` |
| `SMTP_USER` | SMTP authentication username | `noreply@example.com` |
| `SMTP_PASS` | SMTP authentication password | `<your-smtp-password>` |
| `APP_URL` | Base URL used in password reset links | `https://example.com` |

## API & Endpoint Overview

Because the application uses page-controller PHP scripts with `.htaccess` extensionless routing, endpoints are exposed as HTTP routes mapped directly to PHP handlers.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` / `POST` | `/employees` | Jobseeker sign-in and multi-field registration with OTP generation and email dispatch. |
| `POST` | `/check_otp` | Verifies a jobseeker's 5-digit OTP and activates the account (`IsActive = 1`). |
| `POST` | `/send_reset_link` | Generates a 32-byte password reset token (30-minute expiry) and emails a reset link. |
| `GET` / `POST` | `/reset_password` | Validates reset token and updates the user's password. |
| `GET` / `POST` | `/fetch_data` | Returns filtered, sorted active job listings joined with the user's wishlist state. |
| `GET` | `/saveWishlist` | Adds a job posting to the authenticated jobseeker's wishlist (`tblwishlistjob`). |
| `GET` / `POST` | `/wishlist-remove` | Removes a saved job from the jobseeker's wishlist. |
| `POST` | `/addpunch` | Records employee daily punch-in/punch-out timestamps and calculates total hours (`timesheet`). |
| `GET` / `POST` | `/add-new-timesheet`, `/edit-timesheet`, `/delete-timesheet` | Creates, updates, or deletes employee timesheet entries. |
| `POST` | `/contact-us` | Persists contact inquiries (`contact`) and sends notification emails via PHPMailer. |
| `GET` / `POST` | `/employers/emp-login` | Authenticates employer accounts and initializes employer sessions. |
| `GET` / `POST` | `/employers/edit-job` | Creates or updates employer job postings (`tbljobs`). |
| `POST` | `/admin/update_status` | JSON endpoint to update a candidate's application placement `mode` (e.g., `Hired`, `On-Hold`). |
| `GET` | `/admin/export` | Exports filtered candidate/application/timesheet records as an Excel (`.xls`) download. |

## Project Structure

```text
.
├── admin/                  # Admin & sub-admin back-office portal, Gulp build config, and reports
├── css/                    # Public portal stylesheets
├── docs/                   # Architecture documentation and Architecture Decision Records (ADRs)
├── employers/              # Employer portal (login, job posting, candidate search, timesheets)
├── fonts/                  # Web fonts for the public frontend
├── images/                 # Static UI images and icons
├── includes/               # Shared DB config (`config.php`), header/footer partials, and legacy `application/`
├── Jobseekersresumes/      # Uploaded candidate resume files
├── js/                     # Public portal client-side JavaScript
├── old/                    # Archived snapshot of an earlier codebase version (legacy)
├── <legacy-snapshot>/      # Cleaned backup snapshot directory (renamed for public docs)
├── phpmailer/              # Bundled PHPMailer library
├── vendor/                 # Composer-installed PHP dependencies (PHPMailer)
├── .htaccess               # Apache mod_rewrite rules for extensionless URLs and 404 handling
└── *.php                   # Root page controllers (job search, profile, auth, timesheets, AJAX handlers)
```

## Design Decisions

Key architectural decisions are documented as Architecture Decision Records (ADRs) in `docs/adr/`:

- [ADR-0001: Multi-Portal Page-Controller PHP Architecture](docs/adr/ADR-0001-page-controller-php-architecture.md)
- [ADR-0002: Direct PDO Data Access Without an ORM](docs/adr/ADR-0002-direct-pdo-without-orm.md)
- [ADR-0003: Session-Based Authentication with OTP and Role Separation](docs/adr/ADR-0003-session-auth-and-otp.md)

## License

All rights reserved.
