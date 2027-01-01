---
title: "Lian_Yu [THM]: Reconnaissance Notes"
date: 2026-03-26 08:13:07 +0000
categories: [CTF, TryHackMe]
tags: [nmap, enumeration, ftp]
status: draft
---

> **Draft — not published.** The current Notion page contains reconnaissance notes only. The exploitation path and room completion steps are missing.

Use `<TARGET_IP>` for the address assigned to your own TryHackMe session; the address in the original notes was session-specific.

## Port scan

The Nmap notes list these open services:

| Port | Service | Version or note |
| --- | --- | --- |
| 21 | FTP | vsftpd 3.0.2 |
| 22 | SSH | OpenSSH 6.7p1 on Debian |
| 80 | HTTP | Apache; page title was “Purgatory” |
| 111 | RPC | rpcbind |
| 39326 | RPC status | rpc.statd status service |

The original scan covered all TCP ports and used service detection and OS discovery. Its output is left out here because the notes contain a long raw fingerprint that does not yet contribute to the walkthrough.

## Directory discovery

The notes report an initial Gobuster result for `/island/`, followed by a second scan against that path that found `/2100/`.

- **TODO:** Re-run the directory scans in the room and verify the exact commands, status codes, and final paths. The first recorded redirect points back to `/`, so the path sequence needs confirmation.
- **TODO:** Record what the discovered pages contain and what clue leads to the next step.

## Missing walkthrough steps

- **TODO:** Continue enumeration and document any FTP, web, or other service findings.
- **TODO:** Add the confirmed vulnerability or credential-discovery path.
- **TODO:** Document initial access and any privilege-escalation steps.
- **TODO:** Add the locations of the room’s user and root flags, but do not include flag values.
- **TODO:** Replace the empty code block in the Notion source with the actual command or remove it.
- **TODO:** Export and add screenshots with useful alt text.

Keep this page in `_drafts` until the challenge path has been completed and each step has been checked against the authorized room.
