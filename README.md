<p align="center">
  <img src="./assets/header.svg?v=2" width="900" alt="DAMNZ — Case Files"/>
</p>

<!-- STATS:START -->
<p align="center">
  <img src="https://img.shields.io/badge/case_files-19-7c3aed?style=for-the-badge&labelColor=070312" alt="total"/>
  <img src="https://img.shields.io/badge/Machines-19-a855f7?style=for-the-badge&labelColor=070312" alt="Machines"/>
</p>
<!-- STATS:END -->

<p align="center"><sub>
Sanitized case studies from purple team (defensive &amp; offensive) security labs and CTFs. Each file documents <b>architecture, protocol behavior and mitigations</b>,
never flags, credentials, target addresses or copy-paste exploitation steps.
</sub></p>

<p align="center"><img src="./assets/divider.svg" width="900" alt=""/></p>

### `$ ls -t case-files/`

<!-- INDEX:START -->
| # | Case | Category | Difficulty | Tags | &nbsp;&nbsp;&nbsp;Link&nbsp;&nbsp;&nbsp; |
|:-:|:-----|:--------:|:----------:|:-----|:----:|
| `19` | **Unclaimed**<br><sub>Text-to-SQL Prompt Injection, Database Impersonation & SeBackupPrivilege Abuse</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Medium-fbbf24?style=flat-square&labelColor=0d0620" alt="medium"/> | `prompt-injection` `llm-security` `mssql` `dpapi` `sebackupprivilege` `windows` | <a href="./machines/unclaimed.md"><img src="./assets/btn-open.svg?v=2" alt="Open Unclaimed" width="74" height="26"/></a> |
| `18` | **Takeoff**<br><sub>Go Template SSTI, Custom Binary Token Forgery & Container Bind Escapes</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Hard-f43f5e?style=flat-square&labelColor=0d0620" alt="hard"/> | `ssti` `golang` `containers` `privesc` | <a href="./machines/takeoff.md"><img src="./assets/btn-open.svg?v=2" alt="Open Takeoff" width="74" height="26"/></a> |
| `17` | **Paperwork**<br><sub>Printer Job Language Traversal & UNIX Socket Descriptor Exposure</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Easy-34d399?style=flat-square&labelColor=0d0620" alt="easy"/> | `pjl` `path-traversal` `ipc` `linux` | <a href="./machines/paperwork.md"><img src="./assets/btn-open.svg?v=2" alt="Open Paperwork" width="74" height="26"/></a> |
| `16` | **Nimbus**<br><sub>SSRF Metadata Bypass, Async Queue RCE & Build Container Escape</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Hard-f43f5e?style=flat-square&labelColor=0d0620" alt="hard"/> | `cloud` `ssrf` `deserialization` `containers` | <a href="./machines/nimbus.md"><img src="./assets/btn-open.svg?v=2" alt="Open Nimbus" width="74" height="26"/></a> |
| `15` | **Enigma**<br><sub>NFS/Mail Exposure, Authenticated CMS RCE & Loopback Console Injection</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Easy-34d399?style=flat-square&labelColor=0d0620" alt="easy"/> | `nfs` `cms` `command-injection` `linux` | <a href="./machines/enigma.md"><img src="./assets/btn-open.svg?v=2" alt="Open Enigma" width="74" height="26"/></a> |
| `14` | **DutyBound**<br><sub>Barcode Audit Injection, X11 Socket Hijacking & Systemd Path Eval</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Medium-fbbf24?style=flat-square&labelColor=0d0620" alt="medium"/> | `sqli` `x11` `systemd` `linux` | <a href="./machines/dutybound.md"><img src="./assets/btn-open.svg?v=2" alt="Open DutyBound" width="74" height="26"/></a> |
| `13` | **DarkZeroReturns**<br><sub>CI/CD Runner Abuse, Kerberos Collision & Cross-Forest Trust Forgery</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Hard-f43f5e?style=flat-square&labelColor=0d0620" alt="hard"/> | `active-directory` `cross-forest` `kerberos` `cicd` | <a href="./machines/darkzeroreturns.md"><img src="./assets/btn-open.svg?v=2" alt="Open DarkZeroReturns" width="74" height="26"/></a> |
| `12` | **DanglingTree**<br><sub>Anonymous File Exposure, Web/Mail Boundary Seams & AD CS ESC1 PKINIT Abuse</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Hard-f43f5e?style=flat-square&labelColor=0d0620" alt="hard"/> | `active-directory` `adcs` `dpapi` `pkinit` `windows` | <a href="./machines/danglingtree.md"><img src="./assets/btn-open.svg?v=2" alt="Open DanglingTree" width="74" height="26"/></a> |
| `11` | **Connected**<br><sub>Exposed VoIP Management Surface & Local Linux Privilege Escalation</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Medium-fbbf24?style=flat-square&labelColor=0d0620" alt="medium"/> | `voip` `freepbx` `web-appsec` `linux` `privesc` | <a href="./machines/connected.md"><img src="./assets/btn-open.svg?v=2" alt="Open Connected" width="74" height="26"/></a> |
| `10` | **Cap**<br><sub>Authorization Gaps in Telemetry Capture & POSIX Capabilities</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Easy-34d399?style=flat-square&labelColor=0d0620" alt="easy"/> | `idor` `pcap` `capabilities` `linux` | <a href="./machines/cap.md"><img src="./assets/btn-open.svg?v=2" alt="Open Cap" width="74" height="26"/></a> |
| `09` | **Bedside**<br><sub>Unsafe Model Deserialization & Internal Service Traversal</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Medium-fbbf24?style=flat-square&labelColor=0d0620" alt="medium"/> | `deserialization` `path-traversal` `containers` `linux` | <a href="./machines/bedside.md"><img src="./assets/btn-open.svg?v=2" alt="Open Bedside" width="74" height="26"/></a> |
| `08` | **Autopilot**<br><sub>Protocol Breakdown & Hybrid Cross-Relay Analysis</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Insane-e879f9?style=flat-square&labelColor=0d0620" alt="insane"/> | `active-directory` `linux` `ntlm-relay` `webdav` | <a href="./machines/autopilot.md"><img src="./assets/btn-open.svg?v=2" alt="Open Autopilot" width="74" height="26"/></a> |
| `07` | **Vaccine**<br><sub>Legacy Archive Exposure, PostgreSQL Execution & Restricted Editor Escape</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Easy-34d399?style=flat-square&labelColor=0d0620" alt="easy"/> | `ftp` `sqli` `postgresql` `linux` | <a href="./machines/vaccine.md"><img src="./assets/btn-open.svg?v=2" alt="Open Vaccine" width="74" height="26"/></a> |
| `06` | **Touch**<br><sub>Unauthenticated Hardware API, CSS Masking & Browser Kiosk Breakout</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Easy-34d399?style=flat-square&labelColor=0d0620" alt="easy"/> | `kiosk-escape` `rdp` `database-udf` `windows` | <a href="./machines/touch.md"><img src="./assets/btn-open.svg?v=2" alt="Open Touch" width="74" height="26"/></a> |
| `05` | **Three**<br><sub>Virtual Host Discovery, Permissive S3 Buckets & Webroot Execution</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Easy-34d399?style=flat-square&labelColor=0d0620" alt="easy"/> | `cloud` `s3` `virtual-hosting` `web` | <a href="./machines/three.md"><img src="./assets/btn-open.svg?v=2" alt="Open Three" width="74" height="26"/></a> |
| `04` | **Stream**<br><sub>Actuator Heapdump Secrets, Async Kafka XXE & Process Argument Races</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Medium-fbbf24?style=flat-square&labelColor=0d0620" alt="medium"/> | `spring-boot` `xxe` `kafka` `clickhouse` | <a href="./machines/stream.md"><img src="./assets/btn-open.svg?v=2" alt="Open Stream" width="74" height="26"/></a> |
| `03` | **Scaffold**<br><sub>Directory ACL Chaining, DCOM Lateral Movement & AD CS Weak Binding</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Hard-f43f5e?style=flat-square&labelColor=0d0620" alt="hard"/> | `active-directory` `adcs` `acl` `dcom` | <a href="./machines/scaffold.md"><img src="./assets/btn-open.svg?v=2" alt="Open Scaffold" width="74" height="26"/></a> |
| `02` | **Responder**<br><sub>Remote File Inclusion Coercion & NetNTLM Hash Recovery</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Easy-34d399?style=flat-square&labelColor=0d0620" alt="easy"/> | `rfi` `ntlm` `winrm` `windows` | <a href="./machines/responder.md"><img src="./assets/btn-open.svg?v=2" alt="Open Responder" width="74" height="26"/></a> |
| `01` | **Orion**<br><sub>CMS Behavior Injection, Session File Poisoning & Telnetd Option Abuse</sub> | <img src="https://img.shields.io/badge/Machines-a855f7?style=flat-square&labelColor=0d0620" alt="Machines"/> | <img src="https://img.shields.io/badge/Easy-34d399?style=flat-square&labelColor=0d0620" alt="easy"/> | `cms` `object-injection` `session-poisoning` `linux` | <a href="./machines/orion.md"><img src="./assets/btn-open.svg?v=2" alt="Open Orion" width="74" height="26"/></a> |
<!-- INDEX:END -->

<p align="center"><sub>This table, the category index and <code>index.json</code> are rebuilt automatically by GitHub Actions; don't edit them by hand.</sub></p>

<p align="center"><img src="./assets/divider.svg" width="900" alt=""/></p>

### `$ tree -L 1`

```text
writeups/
├── assets/      galaxy SVG headers, dividers & buttons
├── machines/    full-chain lab machines (AD · Linux · hybrid)
├── scripts/     index generator (run by CI)
└── TEMPLATE.md  skeleton for new case files
```

### `$ cat HOWTO`

1. Copy [`TEMPLATE.md`](./TEMPLATE.md) into `machines/` (or a category folder) as `case-name.md`.
2. Fill in the header block (`title`, `subtitle`, `difficulty`, `tags`, `date`) and write the case.
3. Commit. The index, badges and category view update themselves.

<p align="center">
  <a href="https://github.com/damnz-dev">
    <img src="https://img.shields.io/badge/PROFILE-damnz--dev-0d0620?style=for-the-badge&labelColor=070312&color=7c3aed" alt="Back to damnz-dev profile"/>
  </a>
  <a href="https://github.com/damnz-dev/sherlocks-writeups">
    <img src="https://img.shields.io/badge/SHERLOCKS-DFIR_ARCHIVE-0d0620?style=for-the-badge&labelColor=070312&color=a855f7" alt="Sherlocks DFIR archive"/>
  </a>
</p>

<p align="center"><sub><code>// read the architecture, not the answer key</code></sub></p>
