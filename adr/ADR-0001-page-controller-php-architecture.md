# ADR-0001: Multi-Portal Page-Controller PHP Architecture

## Status
Accepted

## Context
The platform serves three distinct user personas—jobseekers/employees, employers, and platform administrators—each with separate dashboards, workflows, and UI requirements. The codebase needed a structure that could be deployed easily on standard Apache/cPanel hosting without complex build or container orchestration.

## Decision Drivers
- Simplicity of deployment on standard LAMP/cPanel shared or VPS hosting
- Clear separation of URLs and UI templates for jobseekers (`/`), employers (`/employers`), and admins (`/admin`)
- Fast iteration with minimal framework abstraction

## Considered Options
- Multi-portal page-controller PHP scripts with `.htaccess` extensionless URL rewriting
- Single-page application (SPA) frontend backed by a REST API
- Full MVC framework (e.g., Laravel or CodeIgniter) for all portals

## Decision
The platform is structured as a multi-portal, server-rendered PHP application using page-controller scripts organized by persona (`/`, `/employers`, `/admin`), with Apache `mod_rewrite` rules in `.htaccess` providing clean extensionless URLs.

## Consequences
### Positive
- Zero-build backend deployment: copying files to an Apache document root with PHP 7.4+ is sufficient to run the application.
- Clear URL and permission boundaries between the public/jobseeker, employer, and admin portals.

### Negative / Trade-offs
- Business logic, SQL queries, and HTML rendering are co-located in page scripts, increasing duplication across portals.
- Adding a dedicated mobile client or third-party API consumers later would require extracting logic into separate JSON endpoints.
