---
title: "Building MWAVS: A Plugin-Based OWASP Top 10 Scanner in Python"
date: 2026-12-28 10:00:00 +0530
permalink: /posts/building-mwavs-a-plugin-based-owasp-top-10-scanner-in-python/
categories: [Projects, AppSec]
tags: [python, owasp, vulnerability-scanner, appsec, mwavs]
image:
  path: /assets/img/posts/mwavs-architecture.jpg
  alt: MWAVS modular web vulnerability scanner architecture
---

When learning web application security, it is easy to end up with a folder full of one-off scripts for XSS, SQLi, or directory brute-forcing. I built **[MWAVS](https://github.com/r0zx/mwavs)** (Modular Web Application Vulnerability Scanner) to organize those checks into a single, extensible Python framework.

## Why a Plugin Architecture?

Instead of hardcoding every check into one loop, MWAVS separates the HTTP transport layer from the detection logic:

- **Core engine (`mwavs/core/`):** Handles request building, rate pacing, retries, WAF detection, and response wrapping.
- **Plugins (`mwavs/plugins/`):** Each vulnerability class (`headers`, `xss`, `js_xss`, `sqli`, `lfi`, `idor`, `openredirect`, `ssrf`, `cors`, `dir`) subclasses `BasePlugin` or `ActivePlugin` and is auto-discovered at runtime.
- **Reporters (`mwavs/reports/`):** Outputs findings in HTML, JSON, or plain text.

## Key Lessons While Building It

1. **String matching causes false positives in XSS:** Parsing the response with `BeautifulSoup4` and `lxml` to check whether the marker landed in an HTML body, attribute, or script context cuts down noisy alerts—and stopping once a context is confirmed avoids reporting five duplicate findings for one parameter.
2. **Soft-404 checks need a real baseline:** Comparing a `200 OK` page's byte length against a baseline only makes sense when the baseline itself returned `200` (a catch-all soft-404). If the server returned a real `404`, comparing lengths can accidentally hide small legitimate pages like `/admin`.
3. **SSRF probes must not follow redirects:** When testing an open redirect or URL parameter for SSRF, the scanner's HTTP client must disable redirect following (`.no_redirects()`), otherwise the scanner itself will try to connect to `169.254.169.254` and stall.

## Source Code

The full code, CLI, interactive Rich console (`cyber_console.py`), and test suite are available on GitHub: [github.com/r0zx/mwavs](https://github.com/r0zx/mwavs).
