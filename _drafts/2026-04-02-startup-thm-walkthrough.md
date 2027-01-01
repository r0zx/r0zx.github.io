---
title: "Startup [THM]: Anonymous FTP to Privilege Escalation"
date: 2026-04-02 07:15:01 +0000
categories: [CTF, TryHackMe]
tags: [ftp, pcap, privilege-escalation]
status: draft
---

> **Draft — not published.** This draft organizes the current Notion notes. Resolve the TODOs and verify the commands before moving it into `_posts`.

The target address changes between TryHackMe sessions. Replace `<TARGET_IP>` with the address assigned to your room.

## Reconnaissance

The Nmap notes show three open services:

| Port | Service | Finding |
| --- | --- | --- |
| 21 | FTP | Anonymous login; the `ftp` directory appeared writable. The listing also showed `important.jpg` and `notice.txt`. |
| 22 | SSH | OpenSSH. |
| 80 | HTTP | Apache served a maintenance page. |

The room username `Maya` was also noted during reconnaissance.

## Initial access through FTP

The notes say a shell file was uploaded to the writable FTP directory and then reached with Netcat. This produced the first foothold and flag.

- **TODO:** Record the exact shell type, filename, upload command, and where the file landed.
- **TODO:** Add the listener command and the connection output, with the target IP replaced by `<TARGET_IP>` and the VPN callback replaced by `<ATTACKER_IP>`.
- **TODO:** Explain how `important.jpg` and `notice.txt` factored into the path, if they did.

## Credentials from the packet capture

The Notion notes record credentials for the challenge user `lennie`:

```text
username: lennie
password: c4ntg3t3n0ughsp1c3
```

- **TODO:** Document how the packet capture was obtained and which stream or protocol revealed these credentials.
- **TODO:** Verify that the credentials still apply to this room and keep them clearly labeled as lab-only.

## User access and privilege escalation

The notes say `user.txt` was found in Lennie’s directory. The privilege-escalation note mentions setting the SUID bit on `/tmp/bash`, but it does not explain how that binary was created or how root access was confirmed.

- **TODO:** Add the exact user access steps and the location of `user.txt`; do not include the flag value.
- **TODO:** Verify the intended SUID command and explain how `/tmp/bash` was obtained.
- **TODO:** Add the final root-access and flag-location steps; do not include the flag value.

## Before publishing

- Replace the current screenshots with exported copies and add alt text.
- Recheck every command inside the authorized TryHackMe room.
- Replace all changing target and callback addresses with placeholders.
- Finish the missing steps above and remove this draft banner.
