---
title: "Testing Web Security Scanners Locally Without Touching Production"
date: 2027-01-01 11:00:00 +0530
permalink: /posts/testing-web-security-scanners-locally-without-touching-production/
categories: [AppSec, Testing]
tags: [testing, pytest, python, security-tooling, mwavs]
image:
  path: /assets/img/posts/local-testbed.jpg
  alt: Testing web security scanners against a local vulnerable server
---

Scanning third-party websites without explicit permission is illegal and unreliable for regression testing. To test **[MWAVS](https://github.com/r0zx/mwavs)** safely and deterministically, I bundled a lightweight local vulnerable server (`demo_environment/vulnerable_demo_server.py`) and wired it directly into `pytest`.

## Local Vulnerable Endpoints

The test server binds to `127.0.0.1` and exposes isolated endpoints for each OWASP category:

- `/xss?query=...` — Reflected XSS in the HTML body
- `/sqli?id=...` — Simulated MySQL syntax error on quote injection
- `/redirect?url=...` — Unvalidated `302 Location` redirect
- `/lfi?file=...` — Simulated `/etc/passwd` and `win.ini` traversal responses
- `/idor?id=...` — Predictable object IDs returning distinct account records
- `/cors` — Reflects the `Origin` header with `Access-Control-Allow-Credentials: true`
- `/admin`, `/backup`, `/secret` — Small `200 OK` endpoints alongside a real `404`

## Running It in `pytest`

Using Python's `http.server.HTTPServer` bound to port `0` (ephemeral port) in a `module`-scoped fixture lets every plugin run against a real HTTP server in a few seconds inside CI:

```python
server = HTTPServer(("127.0.0.1", 0), VulnerableHandler)
```

Catching real regressions this way immediately surfaced abstract-method load errors in `lfi`/`idor`, the soft-404 length bug hiding `/admin`, and the `ssrf` redirect stall—all before pushing to GitHub.
