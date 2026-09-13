- [[Home]]
## Task 1: LOLBin Identification and Documentation (25 points)
**Objective:** Read both advisories and extract every LOLBin referenced. Update your Tech Journal mapping each binary to its legitimate purpose, abuse capability, and MITRE ATT&CK technique ID.

| Binary | Legitimate Purpose | Abuse Method | MITRE ATT&CK ID |
|--------|--------------------|--------------|--------------------|
| wmic.exe | Query system/management info | Invoke ntdsutil remotely via `wmic process call create` | T1047 |
| ntdsutil.exe | AD database maintenance | Dump ntds.dit via VSS + `ifm` flag | T1003.003 |