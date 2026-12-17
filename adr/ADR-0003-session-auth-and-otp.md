# ADR-0003: Session-Based Authentication with OTP and Role Separation

## Status
Accepted

## Context
Because jobseekers, employers, and administrators access different capabilities and sensitive workforce records (resumes, timesheets, application statuses), the platform requires isolated authentication flows and account verification before granting access.

## Decision Drivers
- Prevent unverified or automated spam registrations on the jobseeker portal
- Keep session state isolated per user persona (`jsid` for jobseekers, `emplogin` for employers, `jpaid` / `Role` for admins)
- Support self-service password recovery via time-limited email tokens

## Considered Options
- Native PHP `$_SESSION` cookies per portal with `password_verify()` and email OTP verification
- Stateless JWT authentication stored in browser `localStorage`
- Unified single-table login for all user types

## Decision
Each portal maintains its own login handler and PHP session keys (`$_SESSION['jsid']`, `$_SESSION['emplogin']`, `$_SESSION['jpaid']`). Jobseeker and employer passwords use `password_hash()` / `password_verify()`, jobseeker registration requires 5-digit OTP verification (`IsActive` / `IsOTPActive`), and password resets use 32-byte random hex tokens with a 30-minute expiration.

## Consequences
### Positive
- Works natively with server-rendered PHP pages without client-side token management.
- OTP verification and time-limited reset tokens reduce unauthorized account activation and stale reset links.

### Negative / Trade-offs
- Session state is stored on the web server, which assumes a single-node deployment unless sticky sessions or a shared session store are configured.
- The admin login (`admin/index.php`) still uses legacy `md5()` password hashing, which should be migrated to `password_hash()` / `password_verify()` for consistency.
