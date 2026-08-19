# 🔍 Project 1: Local Network Security Audit

## 📊 1. Executive Summary
`hephaestus.lan` currently presents significant security risks due to unencrypted administrative channels that allow potential attackers to intercept network traffic and steal login credentials. Immediate hardening is required to prevent unauthorized system access and protect target assets.

## 🌐 2. Audit Scope & Target Environment
| Asset IP 📍 | Hostname / System 💻 | System Role 🛠️ | Impact Level ⚠️ |
| :--- | :--- | :--- | :--- |
| `192.168.86.1` | Gateway Router | Network Gateway & DNS | High 🔴 |
| `192.168.86.32` | `hephaestus.lan` | Multi-Service Linux Server | High 🔴 |

## 🔓 3. Key Vulnerability Findings
* 🛑 **Unencrypted Remote Access (Port 23):** Active Telnet service transmits administrative credentials in plain cleartext.
* ⚠️ **Unrestricted HTTP Methods (Port 8081):** Web server configuration exposes file modification methods (`PUT`/`DELETE`).
* 🔑 **Authentication Vulnerability (Port 22):** Standard password authentication leaves SSH open to credential-guessing attacks.

## 🛠️ 4. Remediation & Hardening Plan

### 🛑 Action Item 1: Secure Remote Management (Ports 23 & 22)
* **Disable Telnet Service:** Stop and disable the `telnetd` service immediately to eliminate plain-text credential sniffing.
* **Enforce SSH Access:** Restrict remote shell access strictly to SSH on Port 22.
* **Harden SSH Configuration (`/etc/ssh/sshd_config`):**
  1. Generate and deploy SSH public/private key pairs to authorized devices.
  2. Test key authentication to confirm access.
  3. Set `PasswordAuthentication no` to prevent brute-force attacks.
  4. Set `PermitRootLogin no` to enforce individual admin account accountability.

### ⚠️ Action Item 2: Secure Web Services & Restrict HTTP Methods (Port 8081)
* **Disable Unnecessary HTTP Methods:** Reconfigure the web server to disable `PUT` and `DELETE` requests to prevent unauthorized file uploads or file deletions.
* **Enforce Least Privilege Methods:** Restrict public-facing web responses strictly to safe methods (`GET`, `POST`, `HEAD`).
* **Segment Management Traffic:** Ensure internal administrative ports and landing services are accessible only from secure local segments.

## 🔍 5. Remediation Verification
To confirm that all security controls were applied successfully, re-audit the target systems using **Nmap** and manual verification 🛠️:

* 🔒 **Verify Telnet Disable (Port 23):**
  * Command: `nmap -p 23 192.168.86.32`
  * Expected Result: Port 23 state reports as `closed` or `filtered`.
* 🔑 **Verify SSH Hardening (Port 22):**
  * Command: `ssh -o PreferredAuthentications=password user@192.168.86.32`
  * Expected Result: Password login attempt is rejected, confirming key-based authentication is strictly enforced.
* ⚠️ **Verify HTTP Method Restrictions (Port 8081):**
  * Command: `nmap --script http-methods -p 8081 192.168.86.32`
  * Expected Result: `PUT` and `DELETE` are no longer active or allowed.
