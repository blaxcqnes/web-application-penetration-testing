# F01: SQL Injection (login)

- **Severity:** Critical
- **Category:** Injection (OWASP Top 10 A03:2021) / CWE-89
- **Endpoint:** `POST /rest/user/login`
- **Status:** Open / Exploitable

## Description

The login endpoint chains user email input directly into an SQLite database query without sanitization, allowing attackers to manipulate the query database by simply entering `' OR 1=1--`  and any random string in the Password field.

## Steps To Reproduce

1. Navigate to the login page.
2. Enter `' OR 1=1--` in the email field and any random string in the password field.
3. Click Log in to authenticate directly as the first user in the database (typically admin@juice-sh.op).

## Evidence

![Login Bypass](../screenshots/09_burp_sql_injection_login.png)

## Impact

Full authentication bypass, granting unauthorized administrative access to the application, customer data, and backend functions.

## Remediation

Replace dynamic string chain with parameterized queries or safe ORM methods via Sequelize.

## References

[OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
|
[CWE-89](https://cwe.mitre.org/data/definitions/89.html)
