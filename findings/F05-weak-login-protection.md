# F05: Weak Login Protection

- **Severity:** Medium
- **Category:** • Identification and Authentication Failures (OWASP Top 10 A07:2021) / CWE-307
- **Endpoint:** `POST /rest/user/login`
- **Status:** Open / Exploitable

## Description

The authentication endpoint lacks rate limiting, account and lockout mechanisms, while allowing accounts to use weak, easily guessable passwords.

## Steps To Reproduce

1. Capture a `POST /rest/user/login` request for a target user (e.g. admin@juice-sh.op) in Burp Suite.
2. Send the request to Burp Intruder tab, set the password field as the payload position, and load a common password wordlist.
3. Run the attack and observe hundreds of rapid 401 Unauthorized attempts with no lockout or throttling.

## Evidence

![Weak Login Protection](../screenshots/16_burp_weak_login_protection_history.png)

## Impact

Attackers can perform automated brute-force or credential-stuffing attacks to compromise user and administrative accounts.

## Remediation

Implement rate limiting (e.g., express-rate-limit), progressive delays or temporary account lockouts after repeated failed logins, and enforce strong password policies.

## References

[OWASP Authentication Failures](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)
|
[CWE-307](https://cwe.mitre.org/data/definitions/307.html)
