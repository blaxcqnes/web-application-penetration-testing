# F02: DOM XSS (search)

- **Severity:** Medium to High
- **Category:** Injection (OWASP Top 10 A03:2021) / CWE-79
- **Endpoint:** `/rest/products/search?q=` (Client-side Angular Router)
- **Status:** Open / Exploitable

## Description

The search bar takes the q query parameter from the URL fragment and bypasses Angular's built-in DOM sanitization, causing an alert box to appear in the browser.

## Steps To Reproduce

1. Locate the top navigation search bar.
2. Enter <iframe src="javascript:alert(xss)"> and press enter.
3. The browser executes an embedded JavaScript and displays an alert box.

## Evidence

![DOM XSS](../screenshots/11_dom_xss.png)

## Impact

Attackers can craft malicious links to steal session tokens, hijack user sessions, or perform unauthorized actions on behalf of a victim.

## Remediation

Remove bypassSecurityTrustHtml() from the search component and rely on Angular's default contextual output encoding.

## References

[OWASP DOM Based XSS](https://owasp.org/www-community/attacks/DOM_Based_XSS)
|
[CWE-79](https://cwe.mitre.org/data/definitions/79.html)
