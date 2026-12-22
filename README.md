# DVWA — SQL Injection at High Security (Part C)

**Repository:** https://github.com/heyMateen/ast-dvwa-sqli

A hands-on SQL Injection exercise performed against a **local DVWA lab only**
(XAMPP + MariaDB on `localhost`), at the **High** security level. It walks through
UNION-based and purely blind boolean-based extraction of the authentication
database, finishing with offline hash cracking.

> ⚠️ **Scope:** Everything here was done inside an isolated local DVWA instance for
> learning. These techniques must never be used against any system you are not
> explicitly authorised to test.

## Contents

- **[`DVWA-SQLi-Report.md`](DVWA-SQLi-Report.md)** — the full write-up: method,
  payloads, results, answers, and the complete query log.
- **[`screenshots/`](screenshots/)** — evidence for each stage:

  | File | Shows |
  |------|-------|
  | `01-security-high.png` | Security level set to **High** |
  | `02-view-source-high.png` | Source of `high.php` |
  | `03-boolean-true-false.png` | Boolean baseline: `1' AND '1'='1` vs `1' AND '1'='2` |
  | `04-backend-version.png` | `@@version` / `database()` → MariaDB 10.4.32 / `dvwa` |
  | `05-schema-columns.png` | `users` columns via `information_schema` |
  | `06-blind-boolean.png` | Blind length probes ⇒ admin hash length = 32 (MD5) |
  | `07-union-dump.png` | Full dump of usernames + password hashes |
  | `08-crackstation.png` | Extracted hashes cracked offline (CrackStation) |

## Environment

- **Target:** DVWA (SQL Injection module), security level **High**
- **Back end:** MariaDB 10.4.32 (XAMPP)
- **Login:** `admin` / `password` (DVWA default)
