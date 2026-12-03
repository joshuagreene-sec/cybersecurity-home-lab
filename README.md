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
