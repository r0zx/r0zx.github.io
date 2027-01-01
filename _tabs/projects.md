---
title: Projects
icon: fas fa-code-branch
order: 1
---

Tools and experiments focused on practical application security. My main project, MWAVS, is built to make repeatable web checks easier to run and review.

## MWAVS

**Modular Web Application Vulnerability Scanner** is a Python 3.10+ scanner built around a core engine and independently implemented plugins. It includes an interactive Rich terminal console, a command-line runner, and HTML, JSON, and text reports.

### What it checks

| Area | Coverage |
| --- | --- |
| Browser and response security | CSP, HSTS, frame protections, content type options, and server information leaks |
| Injection | Context-aware reflected XSS, JavaScript sink probes, and error-based SQL injection checks for MySQL, PostgreSQL, MSSQL, and Oracle |
| Access and URL handling | IDOR boundaries, open redirects, SSRF probes, and CORS configuration |
| File and content discovery | Path traversal / LFI and directory discovery with 404 baseline calibration |

### Built for repeatable testing

The repository includes a small vulnerable demo server for local testing, plus a pytest suite. This makes it possible to exercise scanner behavior against controlled endpoints instead of relying on production targets.

```bash
python demo_environment/vulnerable_demo_server.py 8888
```

Then run a local check with the Windows wrapper:

```powershell
.\run_mwavs.bat --url "http://127.0.0.1:8888/" --scan headers --output html --output-file reports/headers_report.html
```

Only scan systems you own or have explicit permission to test.

### Links

- [Source code, setup, and full usage guide](https://github.com/r0zx/mwavs)
- [How I designed the plugin architecture](/posts/building-mwavs-a-plugin-based-owasp-top-10-scanner-in-python/)
- [How I test scanner behavior locally](/posts/testing-web-security-scanners-locally-without-touching-production/)

## Sec-Utils

A collection of Python security utilities.

- [Source code on GitHub](https://github.com/r0zx/Sec-Utils)

## Writing

For implementation notes, CTF walkthroughs, and security testing lessons, visit the [writing archive](/archives/) or the [CTF walkthrough index](/ctf/).
