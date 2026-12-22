# Screenshots for Part C (DVWA SQL Injection)

Drop your screenshots here, named as referenced in `../DVWA-SQLi-Report.md`.
These require a **running local DVWA** set to **High** security. See the top-level
`../../SUBMISSION_GUIDE.md`, section **Part C**, for the full walkthrough.

| File name | What it shows |
| --------- | ------------- |
| `01-security-high.png` | DVWA Security page set to High. |
| `02-view-source-high.png` | View Source of `high.php`. |
| `03-boolean-true-false.png` | `1' AND '1'='1` (record) vs `1' AND '1'='2` (nothing). |
| `04-backend-version.png` | UNION showing DB version + `dvwa`. |
| `05-schema-columns.png` | `users` table columns from information_schema. |
| `06-blind-boolean.png` *(optional)* | One TRUE and one FALSE from the length search. |
| `07-union-dump.png` | Full username + hash dump. |
| `08-crackstation.png` | CrackStation resolving at least two hashes. |

> If you don't have a DVWA instance running, the written report (queries, dump, cracked
> plaintext and answers) is already complete and stands on its own. Screenshots are
> supporting evidence.
