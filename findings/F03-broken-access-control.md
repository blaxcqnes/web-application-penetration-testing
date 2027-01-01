# F03: Broken Access Control

- **Severity:** High
- **Category:** Broken Access Control (OWASP Top 10 A01:2021) / CWE-284 & CWE-639
- **Endpoint:** `GET /rest/basket/<id>`
- **Status:** Open / Exploitable

## Description

The application fails to enforce server-side role that checks on administrative routes and fails to verify resource ownership when retrieving user shopping baskets.

## Steps To Reproduce

1. Log in as a non-admin customer account.
2. Manually navigate to `http://localhost:3000/#/administration` in the browser to view the Admin panel.
3. (Optional API check) Intercept `GET /rest/basket/2` in Burp Suite and change the ID to 1 to view another user's shopping cart.

## Evidence

![Broken Access Control](../screenshots/13_burp_broken_access_control_histroy.png)

## Impact

Unauthorized users can access privileged administrative views, inspect user lists, delete customer feedback, and view other customers' private basket contents.

## Remediation

Enforce strict role-based access control middleware on all administrative endpoints and validate that the authenticated user's ID matches the requested resource owner.

## References

[OWASP Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
|
[CWE-639](https://cwe.mitre.org/data/definitions/639.html)
