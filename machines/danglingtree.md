---
title: DanglingTree
subtitle: Anonymous File Exposure, Web/Mail Boundary Seams & AD CS ESC1 PKINIT Abuse
difficulty: hard
tags: [active-directory, adcs, dpapi, pkinit, windows]
date: 2026-11
---

# DanglingTree: Anonymous File Exposure, Web/Mail Boundary Seams & AD CS ESC1 PKINIT Abuse

An architectural security analysis examining how unauthenticated internal share exposure, administrative management and mail-server boundary vulnerabilities (`CVE-2026-26119` and `CVE-2026-23760`), DPAPI secret protection weaknesses, delegated Active Directory ACL permissions, and misconfigured AD CS certificate templates combine into full domain compromise.

---

## 1. Architectural Scope

Active Directory enterprise domains frequently bridge internal file storage, browser-based administrative gateways, and collaborative mail infrastructure inside a single Windows Server trust boundary. When unauthenticated perimeter disclosures expose internal artifacts or administrative interfaces lack strict input and identity isolation, local credentials can be leveraged across directory ACLs and certificate enrollment authorities.

```text
[Internal Network Surface]
  Unauthenticated File Share Disclosure
        │
        ▼ (Web Admin & Mail Service Vulnerabilities)
  Host Service Context Execution & DPAPI Secret Recovery
        │
        ▼ (Delegated Directory ACL Abuse)
  Lateral Directory Privilege Pivot
        │
        ▼ (AD CS ESC1 Certificate Template + PKINIT)
  Domain Administrative Control
```

---

## 2. Abstract Vulnerability Classes

### 2.1 Unauthenticated Internal Artifact Disclosure
Shared network storage accessible without explicit authentication exposes internal documentation and operational context outside the intended administrative boundary.
- **The Defect:** Anonymous or broad read permissions on internal shares provide attackers with actionable infrastructure details without prior credential validation.

### 2.2 Administrative Management & Mail Service Boundary Weaknesses (`CVE-2026-26119` / `CVE-2026-23760`)
Exposed administrative portals and mail services running with elevated host privileges translate request-handling flaws directly into underlying operating system execution and configuration exposure.
- **The Defect:** Unpatched vulnerabilities (`CVE-2026-26119` in web management and `CVE-2026-23760` in mail services) allow breaking service containment, while host secrets protected via Windows DPAPI can be recovered once execution reaches the same security context.

### 2.3 Delegated Directory ACLs & AD CS Template Misconfiguration (ESC1 + PKINIT)
Delegated password-reset rights (`ForceChangePassword`) over directory principals combined with an enrollment-enabled certificate template permitting caller-specified Subject Alternative Names (`CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT`) allow arbitrary principal impersonation.
- **The Defect:** An account holding delegated directory write/reset permissions over an enrolled principal can authenticate via PKINIT using a forged SAN certificate mapped to a privileged domain account, obtaining Kerberos TGT material and full domain control.

---

## 3. Engineering & Blue Team Mitigations

### 3.1 MITRE ATT&CK Mapping
- **T1083 / T1552.001** — File and Directory Discovery / Credentials in Files (Anonymous SMB Disclosure & DPAPI)
- **T1190** — Exploit Public-Facing Application (`CVE-2026-26119`, `CVE-2026-23760`)
- **T1098** — Account Manipulation (Delegated `ForceChangePassword` ACL Abuse)
- **T1649** — Steal or Forge Authentication Certificates (AD CS ESC1 + PKINIT)

### 3.2 Concrete Hardening Controls
- **Eliminate Anonymous Share Access:** Disable guest/anonymous SMB access (`RestrictAnonymous = 2`), audit NTFS/Share ACLs on internal shares, require **SMB Signing domain-wide**, and remove operational documents from shared directories.
- **Patch & Isolate Management Surfaces:** Immediately update Windows management and mail services beyond `CVE-2026-26119` and `CVE-2026-23760`; restrict administrative consoles to dedicated management VLANs/bastions rather than general corporate subnets.
- **Directory ACL Least Privilege:** Continuously audit Active Directory DACLs (e.g., PingCastle / BloodHound audits) and remove non-administrative `ForceChangePassword`, `GenericWrite`, and `WriteDacl` permissions from service or standard accounts.
- **AD CS Template Lockdown:** Disable `CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT` on templates not explicitly gated by **Manager Approval (`CT_FLAG_PEND_ALL_REQUESTS`)** and authorized application policies; monitor and restrict certificate authentication (`PKINIT`) for Tier-0 accounts.

### 3.3 Observable IOCs & SIEM Detections
- **Directory & Certificate Telemetry:** Windows Security `Event ID 4724` (password reset attempt by a non-Tier-0 principal), `Event ID 4886` / `4887` (AD CS certificate request/issuance with explicit SAN mismatch between requester and subject), and `Event ID 4768` (Kerberos AS-REQ via PKINIT for Domain Admin accounts from non-admin workstations).
- **Host / Process Signals:** Suspicious child processes spawned under administrative web or mail service accounts (`Sysmon Event ID 1`), and anomalous access to DPAPI masterkey paths or LSASS/directory replication traffic (`Event ID 4662` for `DS-Replication-Get-Changes`).

---

## 4. Conclusion

DanglingTree demonstrates how perimeter artifact disclosure and unpatched service boundaries rapidly cascade into complete Active Directory compromise when delegated directory ACLs intersect with unhardened AD CS ESC1 certificate templates.
