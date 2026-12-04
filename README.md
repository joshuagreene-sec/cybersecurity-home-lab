# Cybersecurity Home Lab Portfolio

Welcome! I am transitioning from **Injection Molding Manufacturing** into **Cybersecurity**. Working in precision molding taught me strict adherence to standard operating procedures (SOPs), tight quality tolerances, root-cause troubleshooting, and change control—habits I apply directly to system hardening, log analysis, and incident response. This repository documents my hands-on cloud and Linux labs.

---

## Lab 01: Cloud Linux Provisioning & Nmap Attack Surface Audit

### Objective
Deploy an isolated cloud-based Ubuntu Linux server from a Chromebook, apply baseline security patches, and verify exposed network services to confirm a minimal attack surface.

### Architecture & Environment
* **Client Device:** Google Chromebook (ChromeOS) via browser-based SSH
* **Cloud Platform:** Google Cloud Platform (Compute Engine — `us-east4` region)
* **Target System:** Ubuntu 24.04 LTS (`x86/64`, `e2-medium`, 30 GB Balanced Persistent Disk)
* **Security Tool:** Nmap (`nmap -sV`)

### Key Steps & Findings
1. **Isolated Provisioning:** Created a dedicated GCP project and deployed `ubuntu-sec-lab` without opening public HTTP/HTTPS firewall ports to limit unnecessary external exposure.
2. **Baseline Patching:** Updated OS packages (`sudo apt update && sudo apt upgrade -y`) immediately after deployment to close known software vulnerabilities before installing tools.
3. **Service & Port Audit:** Ran `nmap -sV localhost` and verified that **only Port 22 (`22/tcp open ssh`)** was actively listening on loopback—confirming no unintended local services were running, while external reachability remained governed by GCP firewall rules and SSH access controls.
4. **Log Timestamp Verification:** Confirmed the server runs on **UTC (Coordinated Universal Time)** rather than local EST time, ensuring future security logs align accurately across distributed systems during incident investigations.

### Security Takeaways & Lessons Learned
* **Cloud Cost & Resource Governance:** Stopped (deallocated) the VM immediately after testing and used budget controls to prevent idle cloud resource spend—mirroring strict production resource discipline.
* **Browser-Based Administration:** Verified that full Linux security administration and port/service auditing can be executed securely over GCP's browser SSH without local virtual machine overhead.

### Proof
![Lab 01 Nmap Scan](lab01-nmap-port-scan.png)


---

## Lab 02: Simulated SSH Brute-Force & Linux Auth Log Investigation

### Objective
Simulate unauthorized SSH login attempts safely over loopback (`127.0.0.1`) and investigate `/var/log/auth.log` to identify targeted accounts, invalid user probes, and source IP attack volume.

### Architecture & Environment
* **Client Device:** Google Chromebook (ChromeOS) via browser-based SSH
* **Cloud Platform:** Google Cloud Platform (Compute Engine — `ubuntu-sec-lab`)
* **Target Log File:** `/var/log/auth.log` (Ubuntu 24.04 LTS)
* **Analysis Tools:** `grep`, `awk`, `sort`, `uniq`

### Key Steps & Findings
1. **Controlled Test Setup:** Created a temporary `labtarget` account and scoped password authentication strictly to `Match Address 127.0.0.1` so external network exposure remained locked down.
2. **Brute-Force Simulation:** Executed repeated failed SSH login attempts against a valid test user (`labtarget`) and a non-existent privileged account (`admin`).
3. **Log Triage & Correlation:** Filtered `/var/log/auth.log` for `"Failed password"` and `"Invalid user"` events, confirming UTC timestamps, targeted usernames, and aggregating total failed attempts by source IP (`127.0.0.1`).
4. **Post-Lab Hardening & Teardown:** Removed the temporary SSH override config, restarted the `ssh` daemon, deleted the `labtarget` user, and stopped the VM instance.

### Security Takeaways & Lessons Learned
* **Distinguishing Probe Types:** Separating `Invalid user` entries (attacker enumerating common names like `admin`) from `Failed password` entries against real accounts helps Tier 1 SOC analysts prioritize compromised-credential risk.
* **Least Privilege & Hygiene:** Restricting test rules to `127.0.0.1` and cleaning up temporary accounts immediately prevents configuration drift—mirroring strict change control in manufacturing operations.

### Proof
![Lab 02 SSH Log Investigation Part 1](lab02-ssh-log-investigation-1.png)
![Lab 02 SSH Log Investigation Part 2](lab02-ssh-log-investigation-2.png)


---

## Lab 03: Host Firewall Hardening (UFW) & Automated Intrusion Prevention (Fail2Ban)

### Objective
Configure a default-deny host firewall using UFW and deploy Fail2Ban to monitor `/var/log/auth.log` and automatically ban IP addresses after repeated failed SSH login attempts.

### Architecture & Environment
* **Client Device:** Google Chromebook (ChromeOS) via browser-based SSH
* **Cloud Platform:** Google Cloud Platform (Compute Engine — `ubuntu-sec-lab`)
* **Operating System:** Ubuntu 24.04 LTS (`x86_64`)
* **Security Controls:** UFW (Uncomplicated Firewall), Fail2Ban (`sshd` jail)

### Key Steps & Findings
1. **Host Firewall Hardening (UFW):** Installed `ufw`, configured a default-deny incoming policy (`ufw default deny incoming`), allowed outbound traffic, explicitly permitted `OpenSSH` (`22/tcp`) and loopback (`lo`) traffic prior to activation to prevent administrative lockout, and verified `Status: active`.
2. **Intrusion Prevention Setup (Fail2Ban):** Installed `fail2ban` and configured `/etc/fail2ban/jail.local` to poll `/var/log/auth.log` with `maxretry = 3`, `findtime = 10m`, and `bantime = 10m`.
3. **Log-Driven Troubleshooting (`ignoreself`):** During loopback testing, inspected `/var/log/fail2ban.log` and identified `Ignore 127.0.0.1 by ignoreself rule` blocking test triggers; temporarily set `ignoreself = false` to safely validate detection behavior.
4. **Automated Ban Verification:** Executed 3 failed SSH password attempts against `labtarget@127.0.0.1` and confirmed Fail2Ban recorded `Total failed: 3` and placed `127.0.0.1` into the active `sshd` ban list (`Currently banned: 1`).
5. **Post-Lab Remediation & Cleanup:** Unbanned the test IP, restored `ignoreself = true` and `ignoreip = 127.0.0.1/8 ::1`, removed temporary SSH overrides and the `labtarget` account, and stopped the VM instance.

### Security Takeaways & Lessons Learned
* **Defense-in-Depth:** Combining a default-deny host firewall with automated log-based IP banning shields essential remote administration ports from brute-force attacks.
* **Service Log Verification:** Inspecting `/var/log/fail2ban.log` quickly isolated Fail2Ban's default `ignoreself` rule when loopback tests did not trigger a ban—mirroring root-cause fault isolation in industrial process systems.
* **OS & Service Nuances (Ubuntu 24.04):** Verified how `sshd_config.d` file precedence, PAM multi-prompt grouping, and polling `/var/log/auth.log` affect brute-force detection rules in modern Linux environments.

### Proof
![Lab 03 UFW and Fail2Ban](lab03-ufw-fail2ban.png)
