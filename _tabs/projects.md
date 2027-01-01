---
title: Projects
icon: fas fa-code-branch
order: 1
---

Tools and experiments focused on practical web application security.

## MWAVS

**Modular Web Application Vulnerability Scanner** is a Python scanner organized around a core engine, plugins, and report formats. The repository includes checks for areas such as XSS, SQL injection, local file inclusion, IDOR, open redirects, SSRF, CORS, and security headers.

The project emphasizes actionable output: context-aware XSS checks, adaptive directory discovery, and reports in HTML, JSON, or plain text. A local vulnerable demo server supports repeatable testing without sending probes to production sites.

- [Source code on GitHub](https://github.com/r0zx/mwavs)
- [How the plugin architecture came together](/posts/building-mwavs-a-plugin-based-owasp-top-10-scanner-in-python/)
- [How I test scanner behavior locally](/posts/testing-web-security-scanners-locally-without-touching-production/)

## Sec-Utils

A collection of Python security utilities.

- [Source code on GitHub](https://github.com/r0zx/Sec-Utils)

## Writing

For implementation notes and security testing lessons, visit the [writing archive](/archives/).
