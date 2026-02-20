<!-- Canonical operational document: version-controlled markdown source -->

# IT & SECURITY

## TROUBLESHOOTING PLAYBOOK

A Structured, Deterministic Diagnostic Framework

| Version | v2.1 |
| --- | --- |
| Author | Reginald Bell |
| Classification | Internal / Confidential |
| Scope | IT Support, Security Ops, Cloud |
| Last Revised | February 2026 |
| Scenario Count | 20 Scenarios |

Aligned to NIST SP 800-61, MITRE ATT&CK, and OSI Model best practices

# Executive Summary

This playbook establishes a repeatable, auditable troubleshooting methodology for IT support personnel, security analysts, and cloud engineers. It enforces a disciplined, bottom-up diagnostic approach rooted in the OSI model and aligned to industry-standard frameworks including NIST SP 800-61 (Incident Response), MITRE ATT&CK, and the CIS Controls.

Each scenario in this playbook provides a structured investigation path, maps symptoms to OSI layers, identifies root cause categories, and where applicable, references MITRE ATT&CK techniques for security-relevant scenarios. The goal is to eliminate guesswork, reduce mean time to resolution (MTTR), and create a traceable audit trail for every incident.

#### SCOPE
IT Support | Help Desk | Security Operations | Network Engineering | Cloud Infrastructure

# Section 1: Framework Philosophy & Standards Alignment

## 1.1 Design Principles

This playbook is built on four guiding principles that govern every diagnostic scenario:

- Determinism: Every troubleshooting path follows logical, reproducible steps. No guessing.
- Layer Discipline: Symptoms are always mapped to the OSI model before remediation begins. Layer skipping is a root cause of misdiagnosis.
- Security Awareness: Technical failures and security events are treated with equal rigor. Every anomaly is evaluated for threat indicators.
- Documentation: Root cause, remediation steps, and preventative controls are recorded for every incident.
## 1.2 Standards & Framework Alignment

The Bell IT & Security Troubleshooting Framework maps directly to the following industry standards:

| Standard / Framework | Applicability | Relevant Sections |
| --- | --- | --- |
| NIST SP 800-61 Rev. 2 | Incident Response lifecycle | Detection, Analysis, Containment, Recovery |
| MITRE ATT&CK | Adversary technique mapping | Security Scenarios 7, 10, 14, 17, 20 |
| CIS Controls v8 | Preventative control alignment | All Scenarios |
| OSI Model (ISO 7498) | Diagnostic layer mapping | All Scenarios |
| ITIL v4 | Incident & problem management | Escalation Matrix, Documentation |

## 1.3 Severity Classification System

All incidents and scenarios in this playbook are assigned a severity level that drives escalation timing and response urgency:

| Severity | Impact | Response SLA | Examples |
| --- | --- | --- | --- |
| Critical | Business-wide outage or confirmed breach | 15 minutes | DHCP failure, ARP spoofing, ransomware indicator |
| High | Multiple users affected or security threat | 1 hour | VPN failure, account lockout flood, cloud misconfiguration |
| Medium | Single user affected with workaround available | 4 hours | DNS failure, printer issue, slow PC |
| Low | Cosmetic or minor inconvenience | Next business day | Display issue, non-critical app lag |

| Sev Level | Classification | Entry Criteria | Initial Response Timeline | Primary Owner | Required Stakeholders |
| --- | --- | --- | --- | --- | --- |
| Sev-1 | Critical Outage / Active Breach | Widespread service outage, ransomware, data exfiltration, unauthorized privileged access | 0-15 minutes | Incident Commander (Ops or SOC Lead) | Network Lead, SOC Lead, IT Manager, CISO, Legal/Compliance as needed |
| Sev-2 | High Impact Security / Major Service Degradation | Multi-user impact, high-confidence threat indicator, cloud exposure without confirmed data loss | 15-60 minutes | Service Owner + Security Lead | IAM/Cloud Owner, Platform Team, Management |
| Sev-3 | Controlled Operational Incident | Limited user impact, no confirmed compromise, workaround available | <4 hours | Assigned Engineer / Analyst | Team Lead, Service Owner |
| Sev-4 | Minor / Cosmetic | Low business impact, no security risk, deferred fix acceptable | Next business day | Service Desk / Support | Team Lead (as needed) |

## 1.4 Playbook Focus Model

This playbook is intentionally dual-purpose and should be run in one of two tracks at incident intake:

| Track | When to Use | Primary Goal | Required Outputs |
| --- | --- | --- | --- |
| IT Operations Track | Service degradation, endpoint/network/service reliability issues | Restore service with minimum-risk change | Root cause, remediation, preventive control |
| Security Incident Track | Threat indicators, suspicious identity activity, confirmed or suspected compromise | Contain, eradicate, recover, preserve evidence | MITRE mapping, containment actions, eradication plan, evidence log |

Track selection rule:
- If any compromise indicator exists, default to Security Incident Track.
- If no threat indicators exist, proceed with IT Operations Track and continue active security checks during diagnosis.

# Section 2: Core Diagnostic Methodology

## 2.1 The Seven-Phase Diagnostic Flow

Every troubleshooting engagement, regardless of complexity, follows this seven-phase flow. Skipping phases - particularly scope definition and layer mapping - is the primary cause of diagnostic errors and prolonged outages.

| Phase | Action | Key Questions | Output |
| --- | --- | --- | --- |
| 1. Scope Definition | Define blast radius before touching anything | Single user or multiple? When did it start? What changed? | Incident ticket with initial scope |
| 2. Layer Mapping | Map symptoms to OSI layer | Which layer does this symptom indicate? Is this endpoint or network? | OSI layer hypothesis |
| 3. Baseline Validation | Compare against known-good state | What does a working system look like? What is different here? | Deviation identified |
| 4. Variable Isolation | Narrow the failure domain | Is it Endpoint / Network / Service / Cloud control plane? | Single failure domain confirmed |
| 5. Hypothesis Testing | Command-based validation | Can I reproduce the issue? Does my fix resolve it? | Validated root cause |
| 6. Remediation | Apply minimum necessary fix | What is the least invasive corrective action? | Service restored |
| 7. Document & Prevent | Record and harden | What caused this? How do we prevent recurrence? | Post-incident report |

## 2.2 Scope Definition Checklist

Use this checklist at the start of every incident before any commands are run:

- Affected population: Single user, floor, building, or all users?
- Onset: When did the issue first occur? Was there a maintenance window?
- Change correlation: Was any software, hardware, or configuration changed recently?
- Reproducibility: Can the issue be consistently reproduced?
- Workaround: Is there a partial workaround in place?
- Business impact: What systems or processes are blocked?
- Security flag: Does this look like it could be malicious activity?
## 2.3 OSI Model Quick Reference

| Layer | Name | Function | Common Failure Examples | Primary Tools |
| --- | --- | --- | --- | --- |
| 1 | Physical | Hardware signal transmission | Disabled NIC, bad cable, failed SFP | Physical inspection, NIC status |
| 2 | Data Link | MAC addressing, framing | ARP spoofing, VLAN misconfiguration, switch port error | arp -a, Wireshark, port mirroring |
| 3 | Network | IP routing, addressing | Wrong gateway, incorrect subnet, routing loop | ping, tracert, ipconfig, route print |
| 4 | Transport | Port-based communication | Blocked port, firewall rule, dropped session | netstat, Test-NetConnection, nmap |
| 5 | Session | Session establishment | Session timeout, authentication session drop | netstat -an, application logs |
| 6 | Presentation | Data encoding, encryption | TLS mismatch, certificate error, encoding issue | openssl, browser dev tools |
| 7 | Application | End-user services | DNS failure, HTTP 5xx errors, auth failure | nslookup, curl, browser logs, SIEM |

## 2.4 Scenario Authoring Contract

Every scenario entry must contain these blocks to remain actionable and reviewable in Git:

| Required Block | Minimum Content |
| --- | --- |
| Symptom -> OSI Layer Mapping | Symptom bullets tied to one or more likely OSI layers |
| Diagnostic Tests | Ordered command/test sequence with expected healthy vs unhealthy outputs |
| Likely Root Causes | 3-6 hypotheses ranked by probability or impact |
| Remediation | Minimum-risk corrective actions with validation checks |
| Prevention | Control changes that reduce recurrence probability |
| Security Addendum (if applicable) | MITRE ATT&CK mapping + containment + eradication/recovery actions |

# Section 3: Diagnostic Command Reference

## 3.1 Windows Command Cheat Sheet

| Purpose | Command | What to Look For |
| --- | --- | --- |
| View IP config | ipconfig /all | 169.254.x.x = DHCP fail \| correct gateway assigned |
| Flush DNS cache | ipconfig /flushdns | Confirm "Successfully flushed" message |
| Release/renew DHCP | ipconfig /release && ipconfig /renew | New IP assignment from correct DHCP server |
| Test gateway reachability | ping <gateway_ip> -t | Packet loss or timeout = Layer 3 issue |
| Test DNS resolution | nslookup <domain> | NXDOMAIN or timeout = DNS Layer 7 issue |
| Check open ports/connections | netstat -ano | Listen on expected ports \| unexpected ESTABLISHED connections |
| Test remote port | Test-NetConnection -Port 443 -ComputerName <host> | TcpTestSucceeded: True/False |
| View ARP table | arp -a | Duplicate MACs for gateway = MITM indicator |
| View routing table | route print | Missing or incorrect default route |
| Restart print spooler | net stop spooler && net start spooler | Service restarts cleanly |
| View event logs | eventvwr.msc | System/Security logs for errors and logon failures |

## 3.2 Linux Command Cheat Sheet

| Purpose | Command | What to Look For |
| --- | --- | --- |
| View IP config | ip addr show | Correct IP, subnet, and interface state |
| Test reachability | ping -c 4 8.8.8.8 | Packet loss or timeout = routing issue |
| DNS resolution test | dig google.com @8.8.8.8 | ANSWER section populated = DNS working |
| Trace route to host | traceroute <host> | Where the path stops = failure point |
| Check listening ports | ss -tuln | Service listening on expected port |
| View established sessions | netstat -an \| grep ESTABLISHED | Unexpected outbound connections |
| View ARP table | arp -n | Duplicate MACs = possible MITM |
| Test port reachability | nc -zv <host> <port> | Connection succeeded/refused |
| View routing table | ip route show | Default route present and correct |
| View firewall rules | sudo iptables -L -n -v | Rules blocking expected traffic |
| Check service status | systemctl status <service> | Active (running) or failed |

## 3.3 Cloud / Azure / AWS Diagnostics

| Purpose | Command / Action | What to Look For |
| --- | --- | --- |
| Check VM status (Azure) | az vm show --name <vm> --resource-group <rg> | powerState: running |
| List NSG rules (Azure) | az network nsg rule list --nsg-name <nsg> --rg <rg> | Inbound allow rules for required ports |
| Check EC2 security group | aws ec2 describe-security-groups --group-id <sg> | Inbound rules allowing expected traffic |
| Test port connectivity | nc -zv <public_ip> <port> | Validates firewall and routing |
| Check public IP assignment | az network public-ip show / aws ec2 describe-addresses | IP associated with correct resource |
| View NACL rules (AWS) | aws ec2 describe-network-acls | Both inbound and outbound rules checked |

## 3.4 Interpretation and Attack-Indicator Checks

Use these quick checks during both tracks to avoid missing active compromise while troubleshooting:

| Platform | Quick Check | Why It Matters | Escalate If |
| --- | --- | --- | --- |
| Windows | `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20` | Detect brute-force or password spray signals | Bursts from same source, multiple targets, repeated lockouts |
| Windows | `netstat -ano` then map PID in Task Manager | Identify suspicious outbound sessions and owning process | Unknown process maintains external persistent connections |
| Linux | `ss -tupna` and `ps -ef` correlation | Links live sockets to running binaries | Untrusted binary with beacon-like outbound traffic |
| Linux | `journalctl -p err -n 100` | Quickly surfaces service/auth failures and anomalies | Repeated auth failures or unexplained privileged activity |
| Cloud | Azure Activity Log / AWS CloudTrail filter for IAM changes | Detect privilege escalation or policy tampering | New admin role grants, wildcard policies, unusual geography |
| Cloud | Storage access logs and firewall flow logs | Detect data staging/exfiltration patterns | Large outbound transfers or unfamiliar destination ranges |

# Section 4: Scenario Library - Networking & Infrastructure

### Scenario 1: WiFi Connected, No Internet
- **Layer/Domain:** Layer 3 / 7
- **Severity:** Medium

#### Symptoms
- Connected to WiFi, no browser access
- Other users on same network unaffected
- No DHCP lease or shows 169.254.x.x (APIPA)

#### Root Cause Categories
- DHCP server unreachable or lease exhausted
- Incorrect VLAN assignment on switch port
- Gateway misconfiguration or ARP failure
- DNS server unreachable or misconfigured resolver

#### Diagnostic Steps
- ipconfig /all - verify IP address and default gateway
- If 169.254.x.x - DHCP not responding; escalate to network team
- ping <gateway> - verify Layer 3 reachability
- ping 8.8.8.8 - bypass DNS; confirm routing works
- nslookup google.com - test DNS resolution separately
- Compare results with a working device on same SSID
- ipconfig /release && ipconfig /renew - attempt DHCP renew

#### Interview Layer Questions
- Why does 169.254.x.x indicate Layer 3 failure?
- Why test 8.8.8.8 before testing a domain name?
- What is the difference between a DNS failure and a routing failure?

#### PREVENT
Configure DHCP failover with redundant DHCP servers. Set DHCP scope monitoring alerts. Document correct VLAN-to-SSID mappings.

### Scenario 2: Network Printer Not Printing
- **Layer/Domain:** Layer 7 / 3
- **Severity:** Low

#### Symptoms
- Print job stuck in queue with no output
- Other users on same network can print
- Printer shows online in UI but job fails

#### Root Cause Categories
- Corrupt or outdated print driver
- Print spooler service hung or crashed
- Printer IP changed without DNS/host update
- Port monitor misconfigured (wrong IP/port)

#### Diagnostic Steps
- Open Print Queue - clear all pending jobs
- net stop spooler && net start spooler - restart Print Spooler
- ping <printer_ip> - confirm Layer 3 reachability
- Verify printer port IP in printer Properties > Ports
- Reinstall print driver if issue persists after spooler restart
- Test print from another device to isolate endpoint vs shared issue

#### PREVENT
Assign static IPs or DHCP reservations to all network printers. Use DNS hostnames instead of raw IPs in port configs to survive IP changes.

### Scenario 3: Incorrect Default Gateway
- **Layer/Domain:** Layer 3
- **Severity:** High

#### Symptoms
- LAN connectivity works fine between local devices
- Internet and remote site access completely unreachable
- No packet loss on local pings; all remote pings fail

#### Root Cause Categories
- Manual gateway misconfiguration by user or technician
- DHCP scope option 3 (gateway) set incorrectly
- Static IP configured without correct gateway
- VPN client overriding gateway without authorization

#### Diagnostic Steps
- ipconfig /all - document current gateway
- Compare gateway with known-good device on same subnet
- route print - inspect full routing table for anomalies
- ping correct_gateway - test if correct router is reachable
- If static IP: correct gateway manually
- If DHCP: check DHCP scope options on server; renew lease
- Verify fix: ping 8.8.8.8, then browse internet

#### PREVENT
Audit DHCP scope options quarterly. Use DHCP exclusively; restrict manual static IP configuration to only servers and infrastructure. Document all static assignments in IPAM.

### Scenario 4: DNS Resolution Failure
- **Layer/Domain:** Layer 7
- **Severity:** Medium

#### Symptoms
- Can successfully ping 8.8.8.8 (IP works)
- Cannot ping google.com or any domain name
- Browser shows DNS_PROBE_FINISHED_NXDOMAIN

#### Root Cause Categories
- DNS server down or unreachable
- Incorrect DNS server IP configured on endpoint
- Stale DNS cache with corrupted records
- Corporate DNS filtering/blocking the query
- ISP DNS outage (use Google/Cloudflare as fallback)

#### Diagnostic Steps
- ping 8.8.8.8 - confirm IP routing is functional
- nslookup google.com - check DNS resolution
- nslookup google.com 8.8.8.8 - test against Google DNS
- If Google DNS works: internal DNS server issue
- ipconfig /flushdns - clear local DNS cache
- Check DNS server setting in ipconfig /all
- Temporarily set DNS to 8.8.8.8 to confirm fix
- Investigate internal DNS server health if systemic

#### PREVENT
Configure secondary/tertiary DNS servers. Monitor DNS server health with uptime checks. Implement DNS over HTTPS (DoH) where appropriate. Set DNS TTLs appropriately for critical records.

### Scenario 5: VPN Connected, No Internal Access
- **Layer/Domain:** Layer 3 / 4
- **Severity:** High

#### Symptoms
- VPN client reports successful connection
- Cannot reach internal servers, shares, or intranet
- Internet access may still work (split tunnel indicator)

#### Root Cause Categories
- No route injected for internal subnets on client
- Split tunneling policy misconfigured or missing routes
- Firewall blocking traffic from VPN IP pool
- Internal DNS not resolving over VPN tunnel
- MFA/re-authentication required mid-session

#### Diagnostic Steps
- ipconfig /all - confirm VPN IP assigned (e.g., 10.x range)
- route print - verify internal subnet routes are present
- ping <internal_server_IP> - test basic reachability
- Test-NetConnection -Port 445 <file_server> - test SMB
- nslookup <internal_host> - confirm internal DNS over VPN
- Check VPN split tunnel policy: ensure internal routes injected
- Review firewall logs for traffic from VPN IP pool being blocked

#### PREVENT
Document and test VPN route injection after every network change. Use a VPN health monitoring script to validate split tunnel routes post-connection. Review firewall policies for VPN IP pool quarterly.

### Scenario 6: Slow Computer Performance
- **Layer/Domain:** Endpoint (Non-OSI)
- **Severity:** Medium

#### Symptoms
- High CPU, memory, or disk utilization in Task Manager
- Applications take minutes to open or respond
- System may have recently had software installed

#### Root Cause Categories
- Malware consuming resources (security priority)
- Runaway background process or Windows Update
- HDD degradation or near-full disk (< 10% free)
- Insufficient RAM causing excessive paging
- Too many startup programs degrading boot time

#### Diagnostic Steps
- Task Manager > Processes - sort by CPU, Memory, Disk
- Identify and note any suspicious unnamed processes
- Check Startup tab - disable unnecessary startup items
- Run Defender full scan or EDR scan immediately
- Check disk: Get-PhysicalDisk | Select MediaType, OperationalStatus
- Review disk space: if < 10% free, clean up and expand
- If RAM < 8GB and paging is high: escalate hardware upgrade

#### SECURITY NOTE
Unexplained CPU/disk spikes are a crypto-mining or malware indicator. Always run an EDR scan before assuming a benign cause. Investigate any process you cannot identify in Task Manager.

# Section 5: Scenario Library - Security Incidents

Security scenario standard:
- Each security scenario includes symptom-to-layer mapping, root cause hypotheses, MITRE ATT&CK references, and concrete containment/eradication actions.
- If evidence handling is required, preserve volatile artifacts before destructive remediation.
- Where practical, annotate response steps with ATT&CK tags (for example, `[T1110]`) in case notes and tickets.

| Scenario | Primary MITRE ATT&CK Mapping | Containment Actions | Eradication / Recovery Actions |
| --- | --- | --- | --- |
| 7: Account Lockout Flood | T1110, T1078 | Block offending source, force reset impacted identities, enforce MFA | Remove stale credentials/tasks, harden lockout policy, validate clean sign-ins |
| 11: Cloud Security Group Blocking SSH | Misconfiguration with external exposure risk | Restrict source IP ranges, remove broad inbound allow rules | Apply least-privilege network policy and validate bastion-only administrative access |
| 10: ARP Spoofing / MITM | T1557, T1557.002 | Isolate rogue host and affected segment, enforce switch protections | Rebuild trust state (ARP/cache), enable DAI/DHCP snooping, verify gateway integrity |
| 12: Ransomware Indicator | T1486, T1566, T1078 | Isolate host immediately, disable lateral movement paths, activate IR bridge | Reimage affected hosts, restore from verified backups, rotate credentials, close initial vector |
| 13: Phishing Investigation | T1566, T1566.001, T1566.002 | Quarantine message campaign, block sender/domain/IoCs, isolate clicked endpoints | Purge tenant-wide messages, reset credentials/tokens, tune detections and user controls |
| 14: Data Exfiltration Indicator | T1071, T1048, T1041 | Block C2/destination, isolate source endpoint/workload, preserve packet/process evidence | Remove malware/persistence, rotate secrets, verify egress controls and DLP coverage |
| 15: Unauthorized Admin Account | T1136, T1136.001, T1136.002 | Disable unauthorized accounts, revoke sessions/tokens, freeze high-risk changes | Reset privileged credentials, review admin path compromise, implement JIT/PIM controls |
| 16: Public Storage Exposure | Cloud exposure + data access abuse patterns | Block public access at account and resource level, preserve access logs | Remove insecure policy/IaC, rotate exposed secrets, complete legal/compliance workflow |
| 17: IAM Role Misuse | T1098 (account manipulation) | Revoke over-privileged roles and active tokens | Replace with least privilege, enforce CI/CD guardrails, add continuous IAM analyzer checks |
| 18: MFA Fatigue | T1621 | Block login flow, revoke active sessions, reset account secrets | Move to phishing-resistant MFA, update conditional access, conduct user awareness follow-up |

### Scenario 7: Account Lockout Flood
- **Layer/Domain:** Layer 7 / Identity
- **Severity:** High

#### Symptoms
- User reports repeated account lockouts across a short window
- Security logs show high volume of Event ID 4625 (failed logon)
- May be targeted at one account or sweeping multiple accounts

#### Root Cause Categories
- Credential stuffing or brute force attack (MITRE T1110)
- Old password cached on mobile device or mapped drive
- Misconfigured scheduled task using stale credentials
- Service account with expired password attempting logon

#### Diagnostic Steps
- Review AD Security logs: filter Event ID 4625 for target account
- Identify source IP/hostname driving the failed logons
- If external IP: block at perimeter firewall immediately
- Check Credential Manager on user device for stale credentials
- Inspect scheduled tasks and services running as that account
- Reset account password and unlock; notify user of new password
- Enable MFA if not already present; document MITRE T1110

#### MITRE ATT&CK
T1110 - Brute Force | T1078 - Valid Accounts. Correlate with SIEM. If from external IP, escalate to Tier 2 SOC immediately and consider temporary geo-block.

#### PREVENT
Enforce MFA on all accounts. Set lockout threshold to 5 attempts / 15 min window. Configure SIEM alert on > 10 failed logons per account per 5-minute window. Use privileged identity management (PIM) for admin accounts.

### Scenario 8: Cannot RDP to Server
- **Layer/Domain:** Layer 4
- **Severity:** Medium

#### Symptoms
- Ping to server IP succeeds
- RDP connection attempt times out or is refused
- Other services on the server may be reachable

#### Root Cause Categories
- Port 3389 blocked by firewall or NSG rule
- Remote Desktop Service stopped on target server
- Network Level Authentication (NLA) mismatch
- RDP not enabled in System Properties
- Security group restriction in cloud environment

#### Diagnostic Steps
- ping <server_ip> - confirm Layer 3 reachability first
- Test-NetConnection -Port 3389 -ComputerName <server>
- If blocked: check Windows Firewall rules on server
- Verify Remote Desktop enabled: System Properties > Remote tab
- Check TermService: Get-Service -Name TermService
- For cloud VMs: inspect NSG inbound rules for port 3389
- Consider: restrict RDP to VPN only; never expose 3389 publicly

#### SECURITY NOTE
Exposing RDP (port 3389) to the public internet is a critical vulnerability and a primary attack vector for ransomware. RDP should only be accessible via VPN or Azure Bastion/AWS Session Manager. If found exposed, remediate immediately.

### Scenario 9: DHCP Failure Across Floor / Building
- **Layer/Domain:** Layer 7 -> Layer 3
- **Severity:** Critical

#### Symptoms
- Multiple users across a floor or building report no internet
- All affected devices show 169.254.x.x APIPA addresses
- Wired and wireless users equally affected in same VLAN

#### Root Cause Categories
- DHCP service stopped on primary DHCP server
- DHCP scope exhausted (IP pool depleted)
- DHCP helper-address (relay) misconfigured on switch
- Network segmentation blocking relay traffic (UDP 67/68)
- Rogue DHCP server distributing incorrect IP information

#### Diagnostic Steps
- Confirm scope: How many users? Which floors? Which VLAN?
- Access DHCP server: check service status and scope lease count
- Review DHCP scope statistics: look for near-full or full scope
- Check switch helper-address config on affected VLANs
- Test manual IP: assign static IP - confirm network works
- If rogue DHCP suspected: use DHCP snooping logs to identify
- Restart DHCP service or expand scope; issue ipconfig /renew to clients

#### CRITICAL RESPONSE
DHCP outage affecting multiple users is Severity 1. Escalate to Network Team immediately. Estimated impact: all affected users have zero network access. Activate incident response procedure. Communicate ETR to management within 15 minutes.

#### PREVENT
Deploy DHCP failover with split scope across two servers. Monitor scope utilization > 80% and alert. Enable DHCP snooping on all access switches. Document correct helper-address configuration for all VLANs.

### Scenario 10: ARP Spoofing / Man-in-the-Middle Suspicion
- **Layer/Domain:** Layer 2
- **Severity:** Critical

#### Symptoms
- Users report intermittent connectivity and connection drops
- ARP table shows duplicate or unexpected MAC for gateway IP
- SIEM or IDS alerts on ARP anomalies or gateway MAC changes

#### Root Cause Categories
- Active ARP poisoning attack - attacker redirecting traffic
- Rogue device impersonating gateway on network segment
- Network misconfiguration causing duplicate IPs
- Badly behaved software generating ARP floods

#### Diagnostic Steps
- arp -a - document current ARP table on multiple affected devices
- Compare gateway MAC with known-good value from switch
- If MAC mismatch: treat as active attack - escalate immediately
- Capture traffic: Wireshark on affected segment, filter arp
- Identify source MAC of spoofed ARP replies
- Locate and isolate offending device via switch port lookup
- Enable Dynamic ARP Inspection (DAI) on access switches

#### MITRE ATT&CK
T1557 - Adversary-in-the-Middle | T1557.002 - ARP Cache Poisoning. This is a confirmed security incident if ARP spoofing is verified. Activate IR plan, preserve evidence, and notify SOC.

### Scenario 11: Cloud Security Group Blocking SSH
- **Layer/Domain:** Layer 3 / 4 (Cloud)
- **Severity:** High

#### Symptoms
- Cloud VM is running and healthy per console
- SSH connection attempt times out immediately
- Other ports may be reachable (e.g., HTTP on 80)

#### Root Cause Categories
- NSG / Security Group has no inbound rule for port 22
- Network ACL (NACL) blocking at subnet level (AWS)
- Public IP not assigned to the VM interface
- SSH service stopped on the VM itself
- Host-based firewall (iptables/ufw) blocking port 22

#### Diagnostic Steps
- Confirm VM is running in cloud console
- Verify public IP is assigned to VM NIC/interface
- Inspect NSG / Security Group inbound rules for port 22
- nc -zv <public_ip> 22 - test port 22 from external client
- If AWS: check NACL for subnet - NACLs are stateless and bidirectional
- Use Azure Bastion or AWS SSM for console access to check sshd status
- Check: sudo systemctl status sshd / sudo iptables -L

#### SECURITY NOTE
Never open port 22 to 0.0.0.0/0 (all internet). Restrict SSH inbound rules to specific IP ranges, corporate egress IPs, or use Azure Bastion / AWS Systems Manager Session Manager for zero-port-exposure remote access.

# Section 6: Scenario Library - Advanced & Security Operations

### Scenario 12: Ransomware Indicator Detected
- **Layer/Domain:** Layer 7 / Endpoint
- **Severity:** Critical

#### Symptoms
- Files renamed with unknown extension (e.g., .locked, .crypt)
- Ransom note file appears on desktop or file shares
- Antivirus or EDR alerts on suspicious file encryption activity
- High disk I/O with no identifiable user process

#### Root Cause Categories
- Ransomware execution via phishing email attachment (T1566)
- Exploitation of unpatched vulnerability (T1190)
- Compromised credentials used to access file shares (T1078)
- Malicious script execution via macro or browser (T1059)

#### Immediate Response Steps
- ISOLATE: Immediately disconnect affected device from network
- DO NOT POWER OFF - preserve memory forensics
- Notify SOC / IR team and management within 5 minutes
- Identify patient zero: review EDR telemetry for initial execution
- Check file share access logs for lateral encryption spread
- Review backup integrity before any recovery attempt
- Do not pay ransom without legal and executive consultation

#### MITRE ATT&CK
T1486 - Data Encrypted for Impact | T1566 - Phishing | T1078 - Valid Accounts. Activate full Incident Response Plan. Preserve evidence. Engage legal, compliance, and executive teams.

### Scenario 13: Phishing Email Investigation
- **Layer/Domain:** Layer 7 / Email Security
- **Severity:** High

#### Symptoms
- User reports suspicious email with unexpected attachment or link
- Email impersonates executive, vendor, or IT department
- User may have already clicked the link or opened the attachment

#### Investigation Steps
- Collect: sender address, reply-to, links, attachment hashes
- Check email headers for SPF/DKIM/DMARC pass/fail
- Submit suspicious links to VirusTotal or URLscan.io (sandboxed)
- Query SIEM: was link clicked? Which users received the email?
- If clicked: isolate device and reset user credentials immediately
- Block sender domain and IoC in email gateway and DNS filter

#### Response Actions
- Have user forward phishing email as attachment to security team
- Analyze headers: look for X-Originating-IP, SPF fail, DKIM fail
- Extract and hash all attachments for IoC submission
- Search mail gateway logs for all recipients of same campaign
- Purge email from all mailboxes using mail admin tools
- File incident report; send awareness notification to all staff
- Update email security rules and threat intel platform with IoCs

#### MITRE ATT&CK
T1566 - Phishing | T1566.001 - Spearphishing Attachment | T1566.002 - Spearphishing Link. Collect all IoCs (IPs, domains, hashes) and push to threat intel platform.

### Scenario 14: Unusual Outbound Traffic / Data Exfiltration Indicator
- **Layer/Domain:** Layer 3 / 4 / 7
- **Severity:** Critical

#### Symptoms
- SIEM alert: high-volume outbound traffic to unknown external IP
- Firewall logs show repeated connections to geo-blocked country
- User workstation with unusually high network utilization
- Unexpected DNS queries for unusual TLDs (e.g., .ru, .cn, .xyz)

#### Root Cause Categories
- Command and control (C2) beacon from malware (T1071)
- Insider threat data exfiltration (T1048)
- Compromised service account exfiltrating credentials (T1003)

#### Investigation Steps
- Identify source host from SIEM/firewall alert
- Correlate outbound IP with threat intel (VirusTotal, Shodan)
- netstat -ano on suspect host - identify process ID of connection
- Capture 5-10 minute packet trace on affected endpoint
- Review process tree in EDR for parent/child relationship
- If confirmed C2: isolate host immediately; preserve memory
- Block destination IP/domain at perimeter firewall and DNS

#### MITRE ATT&CK
T1071 - Application Layer Protocol (C2) | T1048 - Exfiltration Over Alternative Protocol | T1041 - Exfiltration Over C2 Channel. Activate IR Plan. Preserve forensic evidence before remediation.

### Scenario 15: Unauthorized Admin Account Creation
- **Layer/Domain:** Layer 7 / Identity
- **Severity:** Critical

#### Symptoms
- SIEM alert: Event ID 4720 (user account created) at unusual hour
- New account found in Domain Admins or local Administrators group
- No change request or ticket correlates to the account creation

#### Root Cause Categories
- Attacker with admin credentials creating persistence (T1136)
- Insider threat creating backdoor account
- Compromised admin workstation used to create account
- Misconfigured automation script with excessive permissions

#### Response Steps
- Immediately disable the unauthorized account in AD
- Review Security log for creating admin account (Event 4720, 4728)
- Identify which admin account was used to create it
- Check if creating account shows signs of compromise
- Audit all recent group membership changes (Event 4728, 4732)
- Review affected admin account for lateral movement indicators
- Reset all admin account passwords; review admin count

#### MITRE ATT&CK
T1136 - Create Account | T1136.001 - Local Account | T1136.002 - Domain Account. Treat as active compromise until proven otherwise. Correlate with recent logon events and lateral movement indicators.

# Section 7: Scenario Library - Cloud Security

### Scenario 16: Azure / AWS Storage Bucket Exposed to Public
- **Layer/Domain:** Cloud / Layer 7
- **Severity:** Critical

#### Symptoms
- Cloud security posture tool (Defender for Cloud, AWS Security Hub) flags public blob/bucket
- Bucket allows anonymous read or write via public ACL
- Sensitive files may have been indexed by search engines

#### Root Cause Categories
- Public access not blocked at account/subscription level
- Developer set public ACL during testing and forgot to revert
- Misconfigured Terraform/ARM/CloudFormation template
- Overly permissive IAM role granting public access

#### Immediate Response Steps
- IMMEDIATELY: enable "Block all public access" at account level
- Review blob/bucket ACLs and remove anonymous access policies
- Check access logs for evidence of unauthorized access/download
- Identify what data was stored: classify sensitivity level
- If PII/PHI/PCI data exposed: notify DPO/Legal for breach assessment
- Review IaC templates that deployed the resource for root cause
- Apply policy/SCP to prevent public storage in future

#### COMPLIANCE
Public exposure of regulated data (PII, PHI, PCI) may trigger mandatory breach notification requirements under GDPR, HIPAA, or PCI DSS. Notify legal and compliance within 1 hour of discovery. Preserve access logs.

### Scenario 17: Privileged IAM Role Misuse / Over-Permissioned Identity
- **Layer/Domain:** Cloud / Identity
- **Severity:** High

#### Symptoms
- Cloud audit logs show admin-level API calls from unusual user/service
- IAM role with wildcard (*) permissions attached to non-admin resource
- Service principal performing actions outside its documented scope

#### Root Cause Categories
- Developer attached overly broad role for convenience (T1098)
- Automated pipeline with accumulated excess permissions
- Compromised service principal credentials used by attacker
- IAM role misconfiguration in IaC not reviewed before deployment

#### Investigation & Response Steps
- Enumerate IAM roles: identify any with AdministratorAccess or * permissions
- Review CloudTrail/Azure Activity Logs for actions taken by suspect identity
- Determine if actions were authorized or anomalous
- If suspicious: revoke role/credentials immediately; rotate secrets
- Replace with least-privilege role scoped to specific required actions
- Run AWS IAM Access Analyzer or Azure Advisor to find similar exposures
- Document and implement IAM review process in CI/CD pipeline

#### PREVENT
Implement Just-In-Time (JIT) privileged access. Enforce least-privilege by default. Run quarterly IAM access reviews. Use AWS IAM Access Analyzer or Azure Privileged Identity Management (PIM). Alert on assignment of Owner/Administrator roles.

### Scenario 18: MFA Fatigue / Push Bombing Attack
- **Layer/Domain:** Layer 7 / Identity
- **Severity:** High

#### Symptoms
- User reports receiving dozens of unexpected MFA push notifications
- Sign-in logs show repeated failed MFA attempts from unknown IP/location
- User may accidentally approve a push notification (social engineering)

#### Root Cause Categories
- Attacker has valid credentials and is spamming MFA hoping for accidental approval (T1621)
- Credentials obtained via phishing or credential breach
- MFA fatigue social engineering campaign

#### Response Steps
- Block the sign-in for the user immediately in Identity Provider
- Reset user password - credentials are confirmed compromised
- Review sign-in logs for source IP and geolocation of attack
- If any approval was given: assume full session compromise; revoke all tokens
- Switch to number-matching MFA or FIDO2 hardware key for user
- Notify user with awareness information on MFA fatigue attacks
- Block originating IP/ASN at Identity Provider Conditional Access

#### MITRE ATT&CK
T1621 - Multi-Factor Authentication Request Generation. Switch from push-notification MFA to number-matching, TOTP, or FIDO2 hardware keys to eliminate fatigue attack surface.

### Scenario 19: Service Outage: Web Application Returning 5xx Errors
- **Layer/Domain:** Layer 7
- **Severity:** High

#### Symptoms
- Users report 502 Bad Gateway or 503 Service Unavailable errors
- Application was recently deployed or configuration was changed
- Load balancer health checks failing on one or more backend nodes

#### Root Cause Categories
- Backend service or API crashed post-deployment
- Database connection pool exhausted
- Load balancer misconfigured health check path or timeout
- Upstream dependency (third-party API, auth service) is down

#### Diagnostic Steps
- Check load balancer health check status - identify unhealthy targets
- Review application server logs: focus on stack traces and errors
- curl -v https://<app_url> - inspect response headers and code
- Check database connectivity and connection pool metrics
- Review recent deployment: consider rollback if change-correlated
- Verify upstream dependencies status pages (e.g., Azure Status, AWS Status)
- Scale out healthy nodes or redirect traffic while investigating

#### PREVENT
Implement blue/green deployments for zero-downtime releases. Add synthetic monitoring (uptime checks) on all production endpoints. Set automated rollback triggers on health check failure rate thresholds.

### Scenario 20: Certificate Expiry Causing Service Disruption
- **Layer/Domain:** Layer 6 / 7
- **Severity:** High

#### Symptoms
- Users see browser certificate error: NET::ERR_CERT_DATE_INVALID
- API clients failing with SSL handshake errors
- Email clients unable to connect (SMTPS/IMAPS cert expired)

#### Root Cause Categories
- Certificate renewal process not automated or not monitored
- Manual renewal missed due to alert going to departed employee
- Certificate pinned in application and not updated after renewal
- Let's Encrypt auto-renewal failed silently

#### Response Steps
- Confirm expiry: openssl s_client -connect <host>:443 | openssl x509 -noout -dates
- Identify certificate owner / CA / renewal process
- Renew immediately through CA or Let's Encrypt certbot
- Deploy new certificate to web server, load balancer, and CDN
- Test: openssl s_client again to confirm new expiry date
- Update all services that had the certificate pinned
- Add automated 30/14/7 day expiry monitoring alerts

#### PREVENT
Use automated certificate management (ACM, Let's Encrypt with auto-renew, Azure Key Vault managed certs). Implement monitoring that alerts at 60, 30, 14, and 7 days before expiry. Maintain a certificate inventory with owner, expiry, and renewal process documented.

# Section 8: Escalation Matrix & Incident Severity

| Condition / Symptom | Severity | Escalate To | SLA |
| --- | --- | --- | --- |
| Multiple users, full floor outage | Critical | Network Team + Management | 15 min |
| Confirmed ransomware indicator | Critical | SOC + IR Lead + CISO + Legal | 5 min |
| Confirmed data breach / exposure | Critical | DPO / Legal + CISO + Management | 5 min |
| Confirmed ARP spoofing / MITM | Critical | Network Security + SOC | 15 min |
| Unauthorized admin account creation | Critical | SOC + IAM Admin + Management | 15 min |
| MFA fatigue attack / account compromise | High | IAM Admin + SOC | 30 min |
| VPN failure affecting remote workers | High | Network Team | 1 hr |
| Cloud security group misconfig | High | Cloud Infrastructure Team | 1 hr |
| Public storage bucket exposure | High | Cloud Team + DPO | 30 min |
| DNS resolution failure | Medium | Network Team / DNS Admin | 2 hr |
| Single user account lockout | Medium | IAM / AD Admin | 2 hr |
| Printer or single-device issue | Low | Desktop Support | Next business day |
| RDP blocked to non-critical server | Low | Desktop / Server Support | 4 hr |

## 8.1 Severity Criteria to Role Routing

| Severity | Incident Type | Trigger Threshold | Command Cadence | Executive Notification |
| --- | --- | --- | --- | --- |
| Sev-1 (Critical) | Outage or confirmed compromise | Org-wide outage, confirmed active breach, regulated data exposure | Every 15 minutes | Required immediately |
| Sev-2 (High) | Major degradation or high-confidence threat | Multi-team impact, privilege misuse, external exposure risk | Every 30-60 minutes | Required within 1 hour |
| Sev-3 (Medium) | Localized incident | Single team/service impact with workaround | At milestone changes | Optional based on duration |
| Sev-4 (Low) | Minor issue | Low business impact, no security implication | End-of-ticket summary | Not required |

| Role | Sev-1 | Sev-2 | Sev-3 | Sev-4 |
| --- | --- | --- | --- | --- |
| Incident Commander | Required | Required | Optional | Optional |
| SOC Lead | Required if security involved | Required if security involved | Consulted | Not required |
| Service Owner | Required | Required | Required | Optional |
| Legal / Compliance | Required for breach/exposure | Consulted for potential exposure | Not required | Not required |
| Communications Lead | Required for business-wide impact | Consulted | Optional | Not required |

# Section 9: Post-Incident Documentation Template

Every resolved incident - regardless of severity - requires a completed post-incident record. This creates an audit trail, enables root cause analysis, and drives continuous improvement.

| Field | Content |
| --- | --- |
| Incident ID | [Auto-generated from ticketing system] |
| Incident Type | IT Operations / Security Incident / Hybrid |
| Detection Source | User report / Monitoring alert / SIEM / EDR / Cloud posture tool |
| Date / Time Reported |  |
| Date / Time Resolved |  |
| Reported By |  |
| Assigned Technician |  |
| Incident Commander |  |
| Severity Level | Sev-1 / Sev-2 / Sev-3 / Sev-4 |
| Symptom Summary |  |
| Symptom -> OSI Mapping |  |
| OSI Layer(s) Affected |  |
| MITRE ATT&CK Technique (if security) |  |
| Timeline of Key Events (UTC) |  |
| Containment Actions Taken |  |
| Eradication Actions Taken |  |
| Recovery Validation Tests |  |
| Root Cause |  |
| Diagnostic Commands Used |  |
| Remediation Applied |  |
| Business Impact |  |
| Affected Systems / Users |  |
| Evidence Collected / Artifact Locations |  |
| Preventative Control Implemented |  |
| Follow-Up Actions Required |  |
| Lessons Learned |  |
| Knowledge Base Article Created? | Yes / No |

# Section 10: Versioning, Governance & Expansion Plan

## 10.1 Document Version History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| v1.0 | Q4 2025 | Reginald Bell | 11 scenarios, OSI mapping, core framework |
| v2.0 | February 2026 | Reginald Bell | 20 scenarios, MITRE ATT&CK mapping, cloud security, command cheat sheets, post-incident template, standards alignment |
| v2.1 | February 2026 | Reginald Bell | Added dual-track operating model, Sev-1..Sev-4 routing criteria, security containment/eradication matrix, and expanded post-incident fields |
| v3.0 (Planned) | Q2 2026 | Reginald Bell | Decision trees, visual diagnostic flowcharts, automated runbook integration |
| v4.0 (Planned) | Q3 2026 | Reginald Bell | Lab replication steps, tabletop exercise scenarios, purple team exercises |

## 10.2 Review & Governance

- This playbook is reviewed quarterly and after every Major Incident (Sev-1 or Sev-2)
- All revisions require approval by the primary author and security team lead
- Additions must include: scenario header, diagnostic steps, MITRE mapping (if applicable), and preventative controls
- Retired or superseded scenarios are archived in Appendix, not deleted
## 10.3 Roadmap

| Version | Planned Feature |
| --- | --- |
| v3.0 | Visual decision tree flowcharts for top 5 Critical scenarios |
| v3.0 | Integration with ServiceNow / Jira ticketing workflow |
| v4.0 | Automated diagnostic runbook scripts (PowerShell + Bash) |
| v4.0 | Purple team tabletop exercise scenarios with attack simulation |
| v5.0 | SOAR playbook integration (Sentinel / Splunk SOAR) |
| v5.0 | Metrics dashboard: MTTR by scenario category and severity |

Bell IT & Security Troubleshooting Framework - v2.1

Internal Use Only | Reginald Bell | February 2026
