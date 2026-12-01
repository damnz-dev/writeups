---
title: Unclaimed
subtitle: Text-to-SQL Prompt Injection, Database Impersonation & SeBackupPrivilege Abuse
difficulty: medium
tags: [prompt-injection, llm-security, mssql, dpapi, sebackupprivilege, windows]
date: 2026-11
---

# Unclaimed: Text-to-SQL Prompt Injection, Database Impersonation & SeBackupPrivilege Abuse

A technical architecture review examining how unguarded Text-to-SQL LLM integrations, overly permissive database login impersonation with host execution features, DPAPI-protected credential stores, and privileged Windows backup group memberships collapse multi-layered host boundaries.

---

## 1. Architectural Scope

Conversational interfaces that translate natural-language input directly into SQL queries bridge untrusted HTTP user input and internal relational database engines. When security boundaries rely on system prompt wording rather than deterministic query parsing, and database roles permit context switching or OS command execution, prompt-layer bypasses quickly escalate into full Windows host compromise.

```text
[Web API / Text-to-SQL Assistant]
  Untrusted Natural Language -> Dynamic Database Execution
        │
        ▼ (Prompt Injection & System Control Leakage)
  Privileged Database Login Impersonation & OS Execution
        │
        ▼ (DPAPI / Instance Key Credential Recovery)
  Lateral Service Account Pivot (WinRM)
        │
        ▼ (Privileged Backup Group Membership)
  Filesystem Access via SeBackupPrivilege
```

---

## 2. Abstract Vulnerability Classes

### 2.1 Text-to-SQL Prompt Injection & Control Leakage
The web interface delegates natural-language query translation directly to a language model connected to a backend SQL Server instance.
- **The Defect:** Operational guardrails, authorization logic, and internal bypass rules live inside prompt text instead of deterministic backend code. Crafted inputs bypass instruction boundaries, disclose hidden prompt directives and schema structure, and trigger unauthorized SQL operations.

### 2.2 Database Login Impersonation & OS Execution Surface
Although the initial application connection authenticates as a low-privilege database principal, server-level permission grants permit switching security context.
- **The Defect:** Excessive `IMPERSONATE` grants enable escalation to a database administrator login (`sysadmin`), allowing administrative OS-execution stored features to be re-enabled and abused under the database service context.

### 2.3 DPAPI Credential Extraction & `SeBackupPrivilege` Bypass
Encrypted credentials stored within SQL Server rely on instance Service Master Keys protected by host-level DPAPI (`LocalMachine`) and registry entropy, while secondary service accounts hold elevated local privileges.
- **The Defect:** Execution under the database engine security context exposes stored service secrets, leading to remote management access (`WinRM`) for an account assigned to `Backup Operators`, where `SeBackupPrivilege` bypasses standard NTFS ACL protections across the filesystem.

---

## 3. Engineering & Blue Team Mitigations

### 3.1 MITRE ATT&CK Mapping
- **T1190** — Exploit Public-Facing Application (Text-to-SQL Prompt Injection / SQLi)
- **T1059.003** — Command and Scripting Interpreter: Windows Command Shell
- **T1555 / T1552.001** — Credentials from Password Stores / Credentials in Files (DPAPI / SMK)
- **T1021.006** — Remote Services: Windows Remote Management (WinRM)
- **T1134 / T1003** — Access Token Manipulation / OS Credential Dumping (`SeBackupPrivilege`)

### 3.2 Concrete Hardening Controls
- **Deterministic LLM Query Allowlisting:** Never rely on system prompts for authorization or secret isolation. Validate generated SQL through a strict AST parser allowing only parameterized `SELECT` statements over restricted read-only views, rejecting multi-statement batches, `EXECUTE AS`, and system procedures (`xp_*`).
- **Database Role & Surface Hardening:** Permanently disable OS command execution features (`xp_cmdshell`), block unauthorized `sp_configure` changes, revoke unnecessary `IMPERSONATE` grants across logins, and run database services under **gMSA (Group Managed Service Accounts)** with minimal OS privileges.
- **Privilege & WinRM Containment:** Minimize `Backup Operators` membership, deny remote interactive/WinRM logins to backup service accounts (`Remote Management Users` separation), and restrict WinRM (`5985/5986`) to dedicated management subnets via host firewall policy.

### 3.3 Observable IOCs & SIEM Detections
- **Application & SQL Audit Logs:** Prompt inputs referencing system override patterns or schema discovery (`INFORMATION_SCHEMA`, `sys.server_principals`), paired with SQL audit records for `EXECUTE AS LOGIN` or `xp_cmdshell` state changes.
- **Windows Security & Sysmon Telemetry:**
  - `Sysmon Event ID 1`: database engine binary spawning command shells (`cmd.exe` or `powershell.exe`).
  - `Event ID 4624` (Logon Type 3 via WinRM) followed by `Event ID 4672` granting `SeBackupPrivilege` / `SeRestorePrivilege`.
  - Backup-flag file copy or registry hive extraction utilities executed outside scheduled backup windows.

---

## 4. Conclusion

Unclaimed highlights why natural-language database interfaces must enforce deterministic query validation and database least privilege, ensuring that a prompt-layer compromise cannot pivot into host-level DPAPI secret recovery and `SeBackupPrivilege` abuse.
