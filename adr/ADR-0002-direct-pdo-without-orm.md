# ADR-0002: Direct PDO Data Access Without an ORM

## Status
Accepted

## Context
The application manages 14 relational tables covering users, job listings, applications, wishlists, education/experience history, and employee timesheets. A database access strategy was needed that prevents SQL injection while remaining lightweight and compatible with procedural PHP scripts.

## Decision Drivers
- Native PHP support without requiring Composer/ORM runtime overhead on every request
- Protection against SQL injection via prepared statements
- Direct control over complex reporting and join queries (e.g., job search with wishlist state and date-range reports)

## Considered Options
- PHP Data Objects (PDO) with prepared statements and `PDO::FETCH_OBJ`
- Third-party ORM (e.g., Eloquent or Doctrine)
- Legacy `mysqli` procedural calls

## Decision
The codebase uses PHP Data Objects (`PDO`) initialized in shared configuration files (`includes/config.php`, `admin/includes/dbconnection.php`, `employers/includes/dbconnection.php`) to execute SQL queries directly.

## Consequences
### Positive
- Built into PHP with zero external dependencies and minimal runtime overhead.
- Supports parameterized queries (`bindParam` / `execute([...])`) and straightforward mapping to objects (`PDO::FETCH_OBJ`).

### Negative / Trade-offs
- No built-in schema migration or model validation layer; schema changes must be applied via raw SQL dumps.
- Some older scripts still interpolate variables into SQL strings, requiring ongoing discipline to enforce prepared statements everywhere.
