# 01 - Offensive Security Intro

- **Platform:** TryHackMe
- **Target:** FakeBank (`http://fakebank.thm`)
- **Date:** 2026-12-28

## What I Learned
- **Offensive Security:** Thinking like an attacker to find vulnerabilities in systems before real hackers do.
- **Defensive Security:** Protecting systems, detecting attacks, and responding to incidents.
- **Security through Obscurity:** Simply hiding a page link from the main menu is not real security, because automated tools can still discover it.

## Steps & Findings

### 1. Reconnaissance
- Opened `http://fakebank.thm` in the browser.
- Identified the target bank account number: **`8881`** (Mrs G. Benjamin, initial balance: `-$1,232.32`).

### 2. Directory Enumeration (`dirb`)
Used `dirb` to brute-force hidden directories/pages on the web server:
```bash
dirb [http://fakebank.thm](http://fakebank.thm)

Discovered hidden URLs:

http://fakebank.thm/images

http://fakebank.thm/bank-transfer