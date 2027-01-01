---
title: "Simple CTF: CMS Made Simple SQL Injection to Root"
date: 2026-03-13 06:06:28 +0000
permalink: /posts/simple-ctf-thm-walkthrough/
categories: [CTF, Web Security]
tags: [tryhackme, cms-made-simple, sqli, privilege-escalation]
description: "A TryHackMe Simple CTF walkthrough covering service discovery, CMS Made Simple SQL injection, SSH access, and a sudo Vim misconfiguration."
image:
  path: /assets/img/posts/ctf-simple-cover.png
  alt: Web portal, command terminal, and server linked by an escalation path
---

This is my walkthrough for the TryHackMe **Simple CTF** room. The target address is assigned by the lab and changes between sessions; replace `<TARGET_IP>` with the address shown in your own room.

## Reconnaissance

An Nmap service scan found three open services:

| Port | Service | Finding |
| --- | --- | --- |
| 21 | FTP | Anonymous login was allowed, though listing the directory timed out. |
| 80 | HTTP | Apache served the web application. `robots.txt` pointed to additional paths. |
| 2222 | SSH | OpenSSH was listening on a non-standard port. |

I ran Gobuster against the web root and found a `/simple/` path. That application identified itself as **CMS Made Simple 2.2.8**.

## SQL injection and credentials

I checked the CMS version for known issues and found an SQL injection exploit applicable to the challenge instance. Running the exploit against the lab returned a username, email address, and password hash. Cracking the recovered hash gave the password `secret` for user `mitch`.

These credentials are specific to the intentionally vulnerable room. Do not reuse them outside the challenge.

## SSH access and privilege escalation

I connected as `mitch` over port `2222`, then checked the available sudo permissions with `sudo -l`. The account could run Vim with elevated privileges. Since Vim can launch a shell, that permission provided a path to root and the root flag.

## What I learned

- Check the actual application behind discovered paths and identify its version before choosing a test.
- Keep recovered challenge credentials scoped to the lab.
- A permitted editor can be an escalation path when it can execute commands with elevated privileges. Sudo rules should restrict the command and its capabilities, not only its executable name.
