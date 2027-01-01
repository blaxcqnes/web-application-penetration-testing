# F04: Exposed Files

- **Severity:** Medium to High
- **Category:** Security Misconfiguration (OWASP Top 10 A05:2021) / CWE-538
- **Endpoint:** `GET /ftp` `(e.g., /ftp/acquisitions.md, /ftp/package.json.bak)`
- **Status:** Open / Exploitable

## Description

The web server exposes an unauthenticated /ftp directory listing containing sensitive internal documents, backup files, and configuration metadata.

## Steps To Reproduce

1. Navigate directly to `http://localhost:3000/ftp` in a web browser.
2. Browse the exposed directory listing and click on sensitive files such as acquisitions.md or download restricted .bak files using a null-byte bypass (%2500.md).

## Evidence

![Exposed Files](../screenshots/14_burp_exposed_files.png)

## Impact

Disclosure of confidential corporate plans, internal credentials/keys, dependency versions, and source configuration details that aid further targeted attacks.

## Remediation

Remove sensitive and backup files from public web directories, disable directory indexing, and require authentication for file download endpoints.

## References

[OWASP Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)
|
[CWE-538](https://cwe.mitre.org/data/definitions/538.html)
