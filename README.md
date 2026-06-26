# splunk-siem-log-analysis
A hands on lab deploying Splunk and configuring input.
# 🔮 Splunk SIEM Lab
### Building a Security Operations Pipeline from Scratch ✨

![Tool](https://img.shields.io/badge/Tool-Splunk%20Enterprise-c084fc?style=flat-square&logo=splunk&logoColor=white)
![Cost](https://img.shields.io/badge/Cost-Free%20Tier-hotpink?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner%20Friendly-a78bfa?style=flat-square)
![Role](https://img.shields.io/badge/Role-SOC%20Analyst%20·%20Cloud%20Security-D4537E?style=flat-square)

---

## 💡 Why This Lab Exists

A medium-sized organisation generates millions of log events every day — Windows Event Logs, authentication logs from Active Directory, firewall logs, web server access logs, cloud resource logs. Without a SIEM, all of that data sits in separate systems and nobody can search across it, correlate events, or spot the patterns that indicate an attack.

The SIEM is the security operations centre's primary tool. When an alert fires, the SOC analyst opens the SIEM and searches the logs to understand what happened, when, where, and what was affected.

Splunk is the most widely deployed commercial SIEM. Learning it in a free home lab gives you a concrete, demonstrable skill that appears on job descriptions for nearly every security operations role. 💜

---

## 🎯 Who This Lab Is For

| Role | How this applies to you |
|------|------------------------|
| 🛡️ SOC Analyst (Tier 1) | Monitor dashboards, search logs for suspicious activity, escalate findings |
| 🕵️ SOC Analyst (Tier 2–3) | Build detection rules, correlate events across sources, threat hunt |
| ☁️ Cloud Security Engineer | Microsoft Sentinel and AWS Security Hub use the same SIEM concepts this lab teaches |
| 🚨 Incident Responder | Search logs during an active incident, build a timeline, scope the compromise |

---

## 🏗️ Architecture — How Splunk Receives and Processes Logs

Your Windows Server VM (from Lab 1) forwards logs to a separate Ubuntu VM running Splunk. Splunk indexes those logs and makes them searchable through the web UI, dashboards, and alerts.

```
┌──────────────────────────┐         ┌──────────────────────────────────┐
│   Windows Server VM      │         │       Splunk Server              │
│   (from Lab 1)           │         │       Ubuntu 22.04 VM             │
│                          │         │                                  │
│  Windows Event Logs      │         │   Receiving port (9997)          │
│  Security · System · App │         │           │                     │
│         │                │         │           ▼                     │
│         ▼                │         │   windows_logs index             │
│  Universal Forwarder     │ ──────► │           │                     │
│  inputs.conf · port 9997 │ forwards│           ▼                     │
│                          │         │   SPL search & reporting         │
└──────────────────────────┘         │     │              │            │
                                      │     ▼              ▼            │
                                      │  Dashboard       Alert          │
                                      └──────────────┬───────────────────┘
                                                     │
                                                     ▼
                                            SOC analyst — you ✨
```

**Key insight:** The Universal Forwarder is a lightweight agent — it collects logs at the source and sends them to Splunk's indexer. Once data is indexed, you query it with SPL (Splunk Processing Language) and the results power dashboards and automated alerts.

---

## 🧠 Key Concepts — Read Before You Start

### What is a SIEM?
**S**ecurity **I**nformation and **E**vent **M**anagement. A SIEM collects log data from across your entire environment — servers, workstations, firewalls, cloud services, applications — and makes it all searchable in one place. Its two core jobs:
1. 🔗 **Correlation** — connecting events across systems to reveal patterns no single system would show alone
2. 🔔 **Alerting** — automatically notifying analysts when suspicious conditions are met

### What is SPL?
SPL (Splunk Processing Language) is how you ask Splunk questions. It works as a **pipeline** — start with a search, then pipe results through commands that filter, transform, and visualise:

```spl
index=windows_logs EventCode=4625 | stats count by Account_Name | sort -count
```

This finds all failed logins, counts them by username, and sorts highest to lowest. Every SPL search follows the same pattern: **find the events, then shape the results.**

### What is a Splunk index?
An index is like a database table — a named storage bucket where events live. You search a specific index with `index=name`. Separate indexes let you control retention, permissions, and storage independently per data source. In this lab, you'll create one called `windows_logs`.

### What is the Universal Forwarder?
A lightweight, free agent that Splunk provides. Installed on the machine whose logs you want to send to Splunk, it monitors log files and Windows Event Logs, compresses and encrypts the data, and forwards it over port `9997`. It uses minimal CPU and RAM — built to run invisibly in production.

### Windows Event IDs you need to know 🔑

| Event ID | Meaning |
|----------|---------|
| `4624` | A user successfully logged on |
| `4625` | A logon attempt failed |
| `4740` | A user account was locked out |

> A spike in `4625` events for **one** account = possible brute force. Hundreds of `4625` events spread across **many** accounts = possible password spray attack.

---

## 🛠️ Step 1 — Get Splunk Free

Splunk Enterprise gives you a 60-day full trial that converts to a free licence afterward — limited to 500MB/day of indexing, which is plenty for a home lab.

> 💌 **Use a temporary email for registration.** Splunk requires an account to download, but doesn't verify your details.
> 1. Go to [temp-mail.org/en](https://temp-mail.org/en/) — a disposable email is generated automatically
> 2. Use it on the Splunk registration form along with any dummy name/company info
> 3. Check the temp-mail inbox for the confirmation email and click the link

👉 Download at: [splunk.com/en_us/download/splunk-enterprise.html](https://www.splunk.com/en_us/download/splunk-enterprise.html) — make sure you select **Splunk Enterprise** (not Splunk Cloud, not SOAR).

### ☁️ Deploy on an Azure VM (Recommended)

| Setting | Value |
|---------|-------|
| OS | Ubuntu 22.04 LTS |
| Size | Standard_B2s (2 vCPU, 4GB RAM minimum) |
| Disk | 30GB minimum |
| Inbound ports | `8000` (web UI) · `9997` (forwarder input) · `22` (SSH) |

> 🔒 **Security tip:** Open ports `8000` and `22` to your IP only. Open `9997` to your VNet range only (e.g. `10.0.0.0/16`) — never to the public internet.

### 🔑 Connecting via SSH

**Mac/Linux** — built in, just run:
```bash
ssh yourusername@YOUR_VM_PUBLIC_IP
```

**Windows** — install [PuTTY](https://www.putty.org) first, then enter your VM's public IP, port `22`, connection type `SSH`, and click **Open**.

> When typing your password in PuTTY, nothing appears on screen — no dots, no asterisks. That's normal. Type it anyway and press Enter.

### 📦 Install Splunk on the Ubuntu VM

```bash
# Download Splunk Enterprise (check splunk.com for the current version/URL)
wget -O splunk-10.2.2-linux-amd64.deb "https://download.splunk.com/products/splunk/releases/10.2.2/linux/splunk-10.2.2-80b90d638de6-linux-amd64.deb"

# Install the package
sudo dpkg -i splunk-10.2.2-linux-amd64.deb

# Start Splunk and accept the license — you'll set admin credentials here
sudo /opt/splunk/bin/splunk start --accept-license

# Enable Splunk to auto-start on VM reboot
sudo /opt/splunk/bin/splunk enable boot-start
```

🌐 Open the web UI: `http://<YOUR_VM_PUBLIC_IP>:8000`

---

## 🔌 Step 2 — Configure Data Inputs

### Part A — Enable receiving in Splunk

1. Log into the Splunk web UI
2. **Settings → Forwarding and Receiving → Configure Receiving → New Receiving Port** → enter `9997` → **Save**
3. **Settings → Indexes → Create New Index** → name it `windows_logs` → **Save**

### Part B — Install the Universal Forwarder (on your Windows Server VM)

> ⚠️ Do this on your **Windows Server VM** from Lab 1 — not the Splunk Ubuntu VM.

1. Download from [splunk.com/en_us/download/universal-forwarder.html](https://www.splunk.com/en_us/download/universal-forwarder.html)
2. Run the installer
3. **Deployment Server** → your Splunk VM's private IP, port `8089`
4. **Receiving Indexer** → your Splunk VM's private IP, port `9997`
5. Complete with default settings

### Part C — Configure `inputs.conf`

Create/edit this file on the Windows Server VM at:
```
C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
```

```ini
[WinEventLog://Security]
# Contains all authentication events — logins, failures, lockouts
disabled = 0
start_from = oldest
current_only = 0
evt_resolve_ad_obj = 1
# Resolves AD object names so usernames appear instead of SIDs

[WinEventLog://System]
# OS-level events — service starts/stops, driver failures
disabled = 0

[WinEventLog://Application]
# Events from installed applications
disabled = 0
```

```powershell
# Restart the forwarder to apply changes (run as Administrator)
Restart-Service SplunkForwarder
```

> 💡 **No Lab 1 VM yet?** Splunk ships with built-in sample data. Go to **Search → Data Summary** to find sample indexes and practice the searches below while you build out Lab 1.

---

## 🔍 Step 3 — Essential SPL Searches

Type these into the **Search & Reporting** app search bar. Set your time range using the picker on the right.

### ✅ Confirm data is flowing

```spl
index=windows_logs | head 100
```
Returns results → forwarder is working. Nothing returned → check that the `SplunkForwarder` service is running on the Windows VM.

### 🚨 Find failed login attempts (`EventCode=4625`)

```spl
index=windows_logs sourcetype=WinEventLog:Security EventCode=4625
| stats count by Account_Name, Workstation_Name
| sort -count
```
A count of 5+ for one account in a short window = possible brute force attempt.

### ✅ Find successful logins (`EventCode=4624`)

```spl
index=windows_logs sourcetype=WinEventLog:Security EventCode=4624
| stats count by Account_Name, Logon_Type
| sort -count
```

| Logon_Type | Meaning |
|------------|---------|
| `2` | Interactive (someone at the keyboard) |
| `3` | Network (file share / network resource) |
| `5` | Service account (automated, usually expected) |
| `10` | Remote interactive (RDP session) |

### 🔒 Find account lockout events (`EventCode=4740`)

```spl
index=windows_logs sourcetype=WinEventLog:Security EventCode=4740
| table _time, Account_Name, Caller_Computer_Name
| sort -_time
```
Multiple lockouts for the same account = likely brute force or password spray.

### 🎯 Top 10 failed login usernames — threat hunting

```spl
index=windows_logs sourcetype=WinEventLog:Security EventCode=4625 earliest=-24h
| stats count as failures by Account_Name
| sort -failures
| head 10
```
Accounts with 20+ failures in 24 hours warrant investigation. Usernames that don't exist in AD indicate an account enumeration attack.

### 🌙 Detect after-hours logins

```spl
index=windows_logs sourcetype=WinEventLog:Security EventCode=4624
| eval hour=strftime(_time, "%H")
| where hour < 7 OR hour > 19
| table _time, Account_Name, Workstation_Name, Logon_Type
| sort -_time
```
After-hours **service account** logins (Type 5) are normal. After-hours **interactive** logins (Type 2 or 10) from regular users warrant review.

---

## 📊 Step 4 — Build a Security Dashboard

Dashboards give you a permanent view of your security posture without re-running searches manually.

1. **Dashboards → Create New Dashboard** → name it `Windows Security Overview` → **Create**
2. **Add Panel** for each row below:

| Panel | Search | Visualisation |
|-------|--------|----------------|
| 🚨 Failed Logins — Last 24h | `EventCode=4625` with `stats count by Account_Name` | Bar chart |
| 🔒 Account Lockouts — Last 7d | `EventCode=4740` with table output | Events list |
| 📈 Login Activity Over Time | `EventCode=4624` with `timechart count` | Line chart |
| 🌙 Top Source IPs — After Hours | After-hours search with `stats count by Workstation_Name` | Column chart |

---

## 🔔 Step 5 — Create an Automated Alert

Alerts automate detection — Splunk runs a search on a schedule and notifies you when conditions are met. This is how real SOC detection works.

**1. Confirm the search works:**
```spl
index=windows_logs sourcetype=WinEventLog:Security EventCode=4625
| stats count as failures by Account_Name
| where failures > 10
```

**2. Save it as an alert:**
| Field | Value |
|-------|-------|
| Name | `Potential Brute Force — High Failure Count` |
| Alert type | Scheduled |
| Run every | 15 minutes |
| Trigger condition | Number of Results > 0 |
| Trigger action | Add to Triggered Alerts |

> 💭 **Tuning matters:** Too broad = alert fatigue, analysts stop paying attention. Too narrow = real threats slip through. 10 failures is a starting point — tune it based on false positives you observe over time.

---

## ✅ Verification — Confirm the Lab is Working

| Check | How to verify |
|-------|---------------|
| Data is flowing into Splunk | `index=windows_logs \| head 10` returns recent events |
| Failed login search works | `EventCode=4625` search returns results (intentionally fail a login a few times if empty) |
| Dashboard displays data | `Windows Security Overview` shows populated panels with charts |
| Alert is active | **Settings → Searches, Reports, and Alerts** shows your alert as Enabled |

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---------|-----|
| `wget` returns a 404 | Splunk updates download URLs with every release — log into splunk.com and copy the current `wget` command from the download page |
| No data appearing in `windows_logs` | Check `Restart-Service SplunkForwarder` ran without error, and confirm port `9997` is reachable between the two VMs |
| `inputs.conf` changes not applying | Confirm the file is saved exactly at `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`, then restart the forwarder service |
| Dashboard panel shows "No results found" | Check your time range picker — it may be set to a window before your data started flowing |
| Alert never fires | Confirm the underlying search actually returns results when run manually, and check the schedule is enabled under Settings → Alerts |
| Can't reach Splunk web UI | Confirm NSG inbound rule for port `8000` is open to your IP, and that Splunk is running: `sudo /opt/splunk/bin/splunk status` |

---

## 📁 Portfolio Entry for This Lab

Take screenshots of your **dashboard** and your **alert configuration**. Export a few interesting searches as reports. Write a one-paragraph summary of what each panel shows and why it matters — this is concrete, demonstrable evidence of SIEM experience before your first job. 💜

---

## 🎓 Skills Demonstrated

- Splunk Enterprise deployment and configuration
- Universal Forwarder setup and `inputs.conf` configuration
- SPL (Splunk Processing Language) query writing
- Security dashboard design and visualisation
- Brute force / password spray detection logic
- Automated alert creation and tuning
- Windows Event Log analysis (4624, 4625, 4740)

---

## ☁️ How This Maps to Cloud

| Splunk concept | Cloud equivalent |
|----------------|------------------|
| Universal Forwarder | Azure Monitor Agent · AWS CloudWatch Agent |
| Index | Log Analytics Workspace (Azure) · CloudWatch Log Group (AWS) |
| SPL search | KQL in Microsoft Sentinel · CloudWatch Insights queries |
| Dashboard | Sentinel Workbooks · AWS Security Hub dashboards |
| Scheduled alert | Sentinel Analytics Rules · AWS GuardDuty findings |

---

## 📚 References

- [Splunk Enterprise Documentation](https://docs.splunk.com/Documentation/Splunk)
- [Splunk Search Reference (SPL)](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/WhatsInThisManual)
- [Splunk Universal Forwarder Documentation](https://docs.splunk.com/Documentation/Forwarder)
- [Windows Security Event IDs Reference](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)
- [Splunk Free Download](https://www.splunk.com/en_us/download/splunk-enterprise.html)
