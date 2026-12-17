# TryHackMe SOC Analyst Roadmap — verified free rooms only

Checked **3 December 2026**. Every room below was opened and confirmed as free (no Premium/Max lock), or confirmed in TryHackMe's own free-only catalogue. Premium-only rooms are listed at the end so you don't waste time on them.

One platform, one account, one progress bar — works in a phone browser and on PC. The paid tier is not needed for this roadmap.

**Legend**
- Difficulty / time: TryHackMe's own listed values.
- Device: **Phone** = reading, static labs, browser-only analysis. **PC** = needs a lab VM, Elastic, Windows or AttackBox.

---

## Track 1 — SOC Analyst (main focus, in this order)

| # | Room | Link | Diff. | Time | Device | Why it matters | Skill you leave with |
|---|------|------|-------|------|--------|-----------------|----------------------|
| 1 | Junior Security Analyst Intro | https://tryhackme.com/room/jrsecanalystintrouxo | Easy | 15 min | Phone | Shows the actual day job before you commit months to it | Knows the L1 shift: queues, escalation, reporting |
| 2 | Defensive Security Intro | https://tryhackme.com/room/defensivesecurityintro | Easy | 10 min | Phone | 10-minute reality check on what defenders do | Can pick the suspicious alert out of the noise |
| 3 | SOC Fundamentals | https://tryhackme.com/room/socfundamentals | Easy | 45 min | Phone | Defines the SOC, its three pillars and the L1/L2/L3 split | Can explain a SOC and triage an alert with the 5 Ws |
| 4 | Introductory Networking | https://tryhackme.com/room/introtonetworking | Easy | 20 min | Phone | You cannot read a network log without OSI/TCP-IP | Reads a packet or log and knows which layer it is |
| 5 | Linux Fundamentals 1 | https://tryhackme.com/room/linuxfundamentalspart1 | Easy | 15 min | PC | Nearly all SOC tooling sits on Linux | Navigates a filesystem, greps logs, chains commands |
| 6 | Windows Fundamentals 1 | https://tryhackme.com/room/windowsfundamentals1xbx | Info | 30 min | PC | Most corporate endpoints and event logs are Windows | Understands NTFS, UAC, user accounts, Control Panel |
| 7 | Introduction to SIEM | https://tryhackme.com/room/introtosiem | Easy | 120 min | PC | The core tool of the job; concepts transfer to Splunk/ELK/Sentinel | Knows log sources, normalisation, correlation, why SIEM exists |
| 8 | IR Playbooks | https://tryhackme.com/room/irplaybooks | Easy | 60 min | PC | Shows how an alert becomes documented action and handover | Can map detection to containment, eradication and recovery |
| 9 | Phishing Analysis Fundamentals | https://tryhackme.com/room/phishingemails1tryoe | Easy | 30 min | Phone | Phishing is the single most common L1 queue item | Reads headers, spots spoofing, analyses body and source |
| 10 | Phishing Emails in Action | https://tryhackme.com/room/phishingemails2rytmuv | Easy | 30 min | Phone | Real samples; fastest way to build pattern recognition | Recognises credential harvesting, link tricks, attachment lures |
| 11 | ParrotPost: Phishing Analysis | https://tryhackme.com/room/parrotpost | Easy | 30 min | Phone | Client-side phishing pages that slip past filters | Deobfuscates HTML/CSS/JS and explains the lure |
| 12 | Intro to Cyber Threat Intel | https://tryhackme.com/room/cyberthreatintel | Easy | 45 min | Phone | Teaches whether an IOC matters, not just that it exists | Enriches an IP/hash, applies TLP, writes ATT&CK IDs in a note |
| 13 | SOC L2 Alert Triage | https://tryhackme.com/room/socl2alerttriage | Easy | 45 min | Phone | This is the actual Tier 2 job: quality over speed | Triages an escalated case, builds a timeline, picks a response |
| 14 | Introduction to EDR | https://tryhackme.com/room/introductiontoedrs | Easy | 60 min | PC | Endpoint telemetry is half of modern alerting | Reads a process tree, spots suspicious parent-child, uses EDR data |
| 15 | Introduction to Antivirus | https://tryhackme.com/room/introtoav | Easy | 90 min | PC | Explains signature vs behavioural detection and the gap EDR fills | Understands static/dynamic detection, YARA basics, false positives |

Note: the SOC Level 1 path itself is **not** fully free — only the rooms above are. Enrol free to keep the module order visible, but ignore locked rooms.

---

## Track 2 — Adjacent paths (short tasters)

### Digital forensics / DFIR

| Room | Link | Diff. | Time | Device | Why it matters | Skill you leave with |
|------|------|------|------|--------|-----------------|----------------------|
| Intro to Digital Forensics | https://tryhackme.com/room/introdigitalforensics | Easy | 90 min | PC | Chain of custody and evidence handling is DFIR's baseline | Handles evidence properly; reads EXIF and PDF metadata |
| Windows Forensics 1 | https://tryhackme.com/room/windowsforensics1 | Medium | 60 min | PC | The registry is where Windows records intent | Loads hives and answers who/what/when from registry artefacts |
| Plaso Timeline Analysis | https://tryhackme.com/room/plasotimelineanalysis | Medium | 60 min | PC | Super-timelines are how DFIR answers when | Builds, trims and reads a timeline in Timeline Explorer |

### Threat hunting

| Room | Link | Diff. | Time | Device | Why it matters | Skill you leave with |
|------|------|------|------|--------|-----------------|----------------------|
| Threat Hunting: Introduction | https://tryhackme.com/room/threathuntingintroduction | Easy | 60 min | Phone | Explains hunt vs incident response and hypotheses | Forms a hunt hypothesis and picks the right data source |
| Threat Hunting: Foothold | https://tryhackme.com/room/threathuntingfoothold | Medium | 90 min | PC | Hands-on hunting of initial access in ELK with KQL | Hunts execution, persistence and C2 across three indices |

### Malware analysis (intro only)

| Room | Link | Diff. | Time | Device | Why it matters | Skill you leave with |
|------|------|------|------|--------|-----------------|----------------------|
| History of Malware | https://tryhackme.com/room/historyofmalware | Info | 30 min | Phone | Gives the family tree behind the names in alerts | Recognises worm/virus/bootkit lineage and why it matters |
| Introduction to Antivirus | https://tryhackme.com/room/introtoav | Easy | 90 min | PC | Detection mechanics you will meet in every malware alert | Explains why an AV alert fired, and when it is a false positive |

### Penetration testing (to understand attackers)

| Room | Link | Diff. | Time | Device | Why it matters | Skill you leave with |
|------|------|------|------|--------|-----------------|----------------------|
| Offensive Security Intro | https://tryhackme.com/room/offensivesecurityintro | Easy | 5 min | PC | Five minutes in the attacker's chair | Knows what dir busting and exposed admin pages look like |
| Web Application Basics | https://tryhackme.com/room/webapplicationbasics | Easy | 120 min | PC | Most initial access is web-facing | Understands HTTP requests, headers and common web flaws |
| Burp Suite: Repeater | https://tryhackme.com/room/burpsuiterepeater | Info | 60 min | PC | Lets you inspect traffic the way an attacker does | Can replay and modify requests |

### Cloud security

| Room | Link | Diff. | Time | Device | Why it matters | Skill you leave with |
|------|------|------|------|--------|-----------------|----------------------|
| Cloud Security Pitfalls | https://tryhackme.com/room/cloudsecuritypitfalls | Easy | 30 min | Phone | Cloud is where SOC visibility is thinnest | Understands IaaS/PaaS/SaaS shared responsibility and cloud log gaps |

---

## Do these first, second, third

1. **Junior Security Analyst Intro** — 15 minutes, tells you if the job is what you think it is.
2. **Defensive Security Intro** — 10 minutes, teaches the triage reflex you'll use daily.
3. **SOC Fundamentals** — 45 minutes, gives you the vocabulary every other room assumes.

Then: Introductory Networking → Linux Fundamentals 1 → Windows Fundamentals 1 → Introduction to SIEM → IR Playbooks → phishing three → CTI → SOC L2 Alert Triage → EDR → Antivirus.

---

## Phone vs PC

**Best on phone (reading, static labs, no VM):** Junior Security Analyst Intro, Defensive Security Intro, SOC Fundamentals, Introductory Networking, Phishing Analysis Fundamentals, Phishing Emails in Action, ParrotPost, Intro to Cyber Threat Intel, SOC L2 Alert Triage, History of Malware, Threat Hunting: Introduction, Cloud Security Pitfalls.

**Needs a PC:** Linux Fundamentals 1, Windows Fundamentals 1, Introduction to SIEM, IR Playbooks, Introduction to EDR, Introduction to Antivirus, Intro to Digital Forensics, Windows Forensics 1, Plaso Timeline Analysis, Threat Hunting: Foothold, Offensive Security Intro, Web Application Basics, Burp Suite: Repeater.

Practical rule: phone for concepts and phishing on commutes; PC for anything with a VM icon, Elastic/Kibana, or AttackBox. Free accounts get **1 hour of AttackBox per day** — plan those sessions.

---

## 12-week schedule (~5 h/week)

| Week | Rooms | Hours | Notes |
|------|-------|-------|-------|
| 1 | Junior Sec Analyst Intro, Defensive Security Intro, SOC Fundamentals | ~1.5 h | Re-do the SOC Fundamentals lab; write your first triage note |
| 2 | Introductory Networking, Linux Fundamentals 1 | ~1 h | Spend 2 h practising ls/cd/grep/find until it's muscle memory |
| 3 | Windows Fundamentals 1 | ~1 h | 2 h in the Windows VM: users, NTFS, UAC, Event Viewer |
| 4 | Introduction to SIEM (part 1) | ~2 h | Half the room only; start a log-source cheat sheet |
| 5 | Introduction to SIEM (part 2) | ~2 h | Finish it; explain normalisation and correlation out loud |
| 6 | IR Playbooks | ~2 h | Write a one-page phishing playbook in your own words |
| 7 | Phishing Analysis Fundamentals, Phishing Emails in Action | ~1.5 h | List 10 red flags from memory before checking |
| 8 | ParrotPost, Intro to Cyber Threat Intel | ~1.5 h | Practise TLP + ATT&CK IDs in a triage note |
| 9 | SOC L2 Alert Triage | ~2 h | Rewrite the case as if handing it to a manager |
| 10 | Introduction to EDR, Introduction to Antivirus | ~2.5 h | Compare an AV alert vs an EDR alert side by side |
| 11 | Intro to Digital Forensics, History of Malware, Cloud Security Pitfalls | ~2.5 h | DFIR taster; note where cloud logs are missing |
| 12 | Windows Forensics 1, Threat Hunting: Introduction | ~2 h | Finish with a portfolio README of your six best notes |

Slack is built in (many weeks run under 5 h). Use it to redo a lab rather than racing ahead — repetition is what makes triage fast.

---

## Free rooms to skip

**Premium teasers — only Task 1 is readable, so skip until you subscribe:**
Splunk: The Basics, Splunk 2, Elastic Stack: The Basics, Sysmon, MITRE, Cyber Kill Chain, Incident Response Fundamentals, Phishing Analysis Tools, Intro to Cloud Security, Cloud Security Fundamentals, Cloud Computing Fundamentals.

**Free but low value for a SOC role right now:**
Pickle Rick, Simple CTF, Vulnversity, RootMe, Bounty Hacker, Mr Robot CTF, Expose, Blue (fun, but it's exploitation not triage), OhSINT (OSINT, not SOC), Bypass Disable Functions (too advanced/offensive for week 1), Linux Process Analysis (better after a few real investigations).

---

## Hands-on lab platforms

- **LabEx** — https://labex.io — interactive, browser-based Linux/DevOps/Cybersecurity labs (no VM setup needed). Free tier includes beginner skill trees and practice labs; useful for drilling Linux commands and tooling alongside the TryHackMe rooms above (especially Linux Fundamentals 1, Introductory Networking, Nmap/Wireshark rooms).

  **Skill trees:** Linux, DevOps, Cybersecurity, AWS.

  **Beginner courses/labs:** Quick Start with Linux, Cybersecurity Labs for Beginners, Docker for Beginners, AWS Foundations for Beginners, Linux Commands Practice Online, Kali Linux for Beginners, Kubernetes for Beginners, Nmap for Beginners, Shell for Beginners, Git for Beginners, Wireshark for Beginners, Ansible for Beginners, CTF for Beginners, Terraform for Beginners, 100 Days of Linux, Jenkins for Beginners.

  **Certification prep:** RHCSA, RHCE, CompTIA Linux+/A+/Network+/Security+, CKA, CKAD, CKS, LFCS.

  **Playgrounds (free, browser):** Online Linux Terminal, Online Kali Linux, Online Docker/Kubernetes/Ansible/Jenkins Playgrounds, Online Nmap/Wireshark/MySQL/PostgreSQL, Online Shell/Bash/Git Playgrounds.

### LabEx roadmap — paired with the 12-week SOC schedule

Work through each row in order alongside that week's TryHackMe rooms. Every LabEx item runs in the browser, so phone or PC both work.

| Weeks | LabEx labs (do in this order) | Pairs with |
|-------|-------------------------------|------------|
| 1 | Cybersecurity Labs for Beginners → Online Linux Terminal | Junior Sec Analyst Intro, Defensive Security Intro, SOC Fundamentals — get the security vocabulary and try a terminal |
| 2 | Quick Start with Linux → Linux Commands Practice Online → Shell for Beginners → Online Linux/Search playground | Introductory Networking, Linux Fundamentals 1 — make `ls/cd/grep/find` muscle memory |
| 3 | Nmap for Beginners → Wireshark for Beginners → Online Nmap / Online Wireshark Playgrounds | Introductory Networking, Windows Fundamentals 1 — see ports, packets and hosts you'll later read in logs |
| 4 | Linux Commands Practice Online (grep/awk/sort/uniq) → Online Linux Terminal | Introduction to SIEM (part 1) — practise reading raw text logs by hand before querying them |
| 5 | Git for Beginners → Online Git Playground | Introduction to SIEM (part 2) — version your log-source cheat sheet and SPL queries |
| 6 | Cybersecurity Labs for Beginners (incident/response scenarios) → CTF for Beginners | IR Playbooks — recognise suspicious activity and map it to response steps |
| 7 | Shell for Beginners → Online Shell/Bash Playground (parse email headers with grep) | Phishing Analysis Fundamentals, Phishing Emails in Action — read headers/source as text |
| 8 | Online Shell/Bash Playground (deobfuscate HTML/CSS/JS with grep/sed) → Kali Linux for Beginners | ParrotPost, Intro to Cyber Threat Intel — inspect lure pages and attacker tradecraft |
| 9 | Online Kali Linux → Online Wireshark Playground | SOC L2 Alert Triage — attacker-side tools and packet evidence for building a case timeline |
| 10 | Cybersecurity Labs for Beginners (detection/AV scenarios) → Online Kali Linux | Introduction to EDR, Introduction to Antivirus — compare attacker actions with what endpoint tooling would log |
| 11 | Wireshark for Beginners (PCAP review) → Online Wireshark Playground → AWS Foundations for Beginners | Intro to Digital Forensics, History of Malware, Cloud Security Pitfalls — evidence handling and cloud visibility gaps |
| 12 | Cybersecurity Labs for Beginners → CTF for Beginners → Online Linux Terminal | Windows Forensics 1, Threat Hunting: Introduction — capstone drill: investigate, timeline, write up |

**Gaps to know:** LabEx has no SIEM (Splunk/ELK), Windows, EDR/AV or phishing-mailbox lab of its own. Those rows use the closest browser lab so you keep the habit of touching the terminal/evidence; the TryHackMe room is the primary source for that week's tool.

**After the 12 weeks (optional, ordered):** Docker for Beginners → Kubernetes for Beginners → Ansible for Beginners → Terraform for Beginners → Jenkins for Beginners → certification prep (CompTIA Network+/Security+, LFCS, CKA). Use these when you move into cloud/SOC-engineering roles.

---

## Where the free tier runs out — and whether to pay

Free gives you roughly **9–10 hours of SOC-relevant content**, which is enough to know the job and be interview-credible at L1 level. It runs out at exactly the part that makes you hireable at Tier 2: hands-on Splunk, ELK and Sysmon. Those are the tool rooms employers actually screen on.

- Do **not** pay yet. Finish this list first; it costs nothing and is more than most candidates do.
- When you reach week 6+, buy **one month of Premium** (~€16.99 monthly, ~€10.50/month if annual) and blitz Splunk: The Basics, Elastic Stack: The Basics, Sysmon, MITRE and Incident Response Fundamentals. Then cancel if money is tight.
- Pay for a **year** only if you're certain about SOC as a career and will use the unlimited AttackBox — the free tier's 1 hour/day is the real constraint, not the room count.
- Certifications (SAL1, etc.) are separate purchases and are not required to start applying.
