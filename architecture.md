# System Architecture

## Architecture Diagram

```mermaid
flowchart TD
    Client["Client Browser (Jobseeker / Employer / Admin)"]
    Apache["Apache Web Server (.htaccess mod_rewrite)"]

    subgraph Application["PHP Application Layer"]
        Public["Public & Jobseeker Portal (Root *.php)"]
        Employer["Employer Portal (/employers/*.php)"]
        Admin["Admin Portal (/admin/*.php)"]
        Includes["Shared Config & Layout Partials (/includes)"]
    end

    subgraph Data["Data & Storage Layer"]
        PDO["PDO Database Abstraction"]
        MySQL[("MySQL / MariaDB (staffing_platform_db)")]
        FileStore["Local File System (/Jobseekersresumes, /employers/employerslogo)"]
    end

    subgraph External["External Services"]
        SMTP["SMTP Server (PHPMailer STARTTLS:587)"]
    end

    Client -->|HTTPS / HTTP| Apache
    Apache --> Public
    Apache --> Employer
    Apache --> Admin
    Public --> Includes
    Employer --> Includes
    Admin --> Includes
    Includes --> PDO
    PDO --> MySQL
    Public --> FileStore
    Employer --> FileStore
    Public --> SMTP
    Employer --> SMTP
    Admin --> SMTP
```

## Component Responsibilities

- **Client Browser**: Renders server-generated HTML/Bootstrap pages and executes jQuery/AJAX requests for live job filtering, wishlist toggling, and admin status updates.
- **Apache Web Server (`.htaccess`)**: Terminates HTTP/HTTPS requests, strips `.php` extensions via `mod_rewrite` (`301` redirects and internal rewrites), and routes missing paths to `404.php`.
- **Public & Jobseeker Portal (`/*.php`)**: Handles job browsing, jobseeker registration/OTP verification, profile & resume uploads, job applications, wishlists, and employee timesheet punch-in/punch-out.
- **Employer Portal (`/employers/*.php`)**: Provides employer authentication, job posting management, candidate search, and employer-facing timesheet/application views.
- **Admin Portal (`/admin/*.php`)**: Provides role-based back-office management for administrators and sub-admins, including candidate/employer approval, job/category CRUD, application status updates, date-range reports, and Excel exports.
- **Shared Config & Layout Partials (`/includes`)**: Centralizes database connection initialization (`config.php`) and reusable navigation/header/footer templates.
- **PDO Database Abstraction & MySQL/MariaDB**: Executes parameterized SQL queries against relational tables (`tbljobseekers`, `tblemployers`, `tbladmin`, `tbljobs`, `tblapplyjob`, `timesheet`, etc.).
- **Local File System**: Stores uploaded candidate resumes, identity/license proofs, and employer company logos on disk.
- **SMTP Server (PHPMailer)**: Delivers transactional emails for account activation OTPs, registration confirmations, password reset tokens, and contact form inquiries.

## Data Flow

### 1. Jobseeker Registration & Account Activation Flow

1. A candidate submits the registration form on `/employees` (`POST`).
2. The controller validates inputs, hashes the password using PHP's `password_hash()`, generates a 5-digit numeric OTP, and uploads any attached resume/document files to `/Jobseekersresumes`.
3. A new record is inserted into `tbljobseekers` via PDO with `IsActive = 0`, and the user ID and OTP are stored in the PHP session.
4. PHPMailer connects to the configured SMTP server (port `587`, `STARTTLS`) to send a registration confirmation email to the candidate and a notification to the platform administrator.
5. The candidate submits the OTP on `/otp`, which posts to `/check_otp`.
6. `/check_otp` verifies the OTP against `tbljobseekers`, sets `IsActive = 1`, and unlocks sign-in.

### 2. Job Search, Application & Admin Status Update Flow

1. An authenticated jobseeker visits `/job-search` or `/jobs`, triggering an AJAX request to `/fetch_data` with optional search keywords and sort parameters.
2. `/fetch_data` queries active records from `tbljobs` (`isActive = '1'`) left-joined with `tblwishlistjob` for the current `$_SESSION['jsid']` and returns rendered job cards.
3. When the jobseeker applies to a job, a row is created in `tblapplyjob` linking `UserId`, `JobId`, and `employer_id`.
4. An administrator reviewing applicants in `/admin` changes an applicant's placement status (e.g., `Hired`, `On-Hold`, `Not Hired`) via an AJAX `POST` to `/admin/update_status`.
5. `/admin/update_status` validates the target mode against an allowlist, updates `tblapplyjob.mode` via PDO, and returns a JSON `{ "success": true }` response.

## Deployment Topology

No `Dockerfile` or `docker-compose.yml` is present in the repository. Based on `.htaccess` (`ea-php74` cPanel handler) and the directory layout, the application is designed for traditional **LAMP / cPanel shared or VPS hosting** (and local **XAMPP** for development):

- **Web + Application Tier**: Single Apache HTTP Server instance running `mod_php` / `lsphp` (PHP 7.4+ / 8.x), serving all three portals (`/`, `/employers`, `/admin`) from one document root.
- **Database Tier**: Co-located or host-local MySQL/MariaDB instance (`localhost`) accessed over TCP/socket via PDO.
- **File Storage**: Local disk directories within the web root for uploaded resumes and company logos.
