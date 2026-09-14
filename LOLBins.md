- [[Home]]
## Task 1: LOLBin Identification and Documentation (25 points)
**Objective:** Read both advisories and extract every LOLBin referenced. Update your Tech Journal mapping each binary to its legitimate purpose, abuse capability, and MITRE ATT&CK technique ID.

| Binary | Legitimate Purpose | Abuse Method | MITRE ATT&CK ID |
|--------|--------------------|--------------|--------------------|
`wmic.exe` | Query system/mgmt info | Runs `ntdsutil` remotely via `wmic process call create` | T1047 |
`ntdsutil.exe` | AD database maintenance | Dumps `ntds.dit` + SYSTEM hive via VSS + `ifm` | T1003.003 |
`vssadmin.exe` | Creates volume shadow copies | Snapshots DC volume to bypass file lock on `ntds.dit` | T1006 |
`netsh.exe` | Network/firewall config | Creates `portproxy` rules for covert traffic relay | T1090.001 |
`powershell.exe` | Scripting/automation | Queries logon events (4624), exfils to `.dat` files | T1059.001 |
`certutil.exe` | Manage certificates | Downloads/encodes payloads under a trusted binary | T1105 |
`dnscmd.exe` | Administer DNS server | Enumerates zones/records to map network | T1590 |
`systeminfo.exe` | Import/export AD objects | Dumps full AD structure to text file | T1069.002 |
`ping.exe` | Tests network connectivity | Sweeps internal IPs to map reachable hosts | T1016.001 |
`net.exe` | Manage users/groups/shares | Enumerates admins, maps `IPC$` shares | T1087.001 |
`wevtutil.exe` | Query/manage event logs | Queries logons, then clears logs to hide activity | T1070.001 |
`tasklist.exe` | List running processes | Finds PIDs/security tools before `taskkill` or dumping | T1057 |
`xcopy.exe` | Copy files/directories | Stages stolen files for exfiltration | T1074 |
`reg.exe` | Query/edit registry | Checks stored creds, saves SAM/SYSTEM hives | T1012 |
`ipconfig /all` | Display your IP/TCP configuration | Get a map of the victim's environment | T1016

**Questions to Answer:**<br>
Which LOLBin appears in both advisories?<br>
* Most of them are in both advisories because ACSC builds on the CISA/NSA advisory.<br>
Why do state-sponsored actors prefer LOLBins over custom malware?<br>
* They rely on LOLBins because it is easier to maintain and expand access while blending in with normal Windows system and network activities. 
What is the "living off the land" naming convention based on?<br>
* You are only using resources already available on a machine instead of downloading malware or sending a payload

## Task 2: Discovery and Reconnaissance LOLBin Execution 
**Objective:** Execute LOLBins used for system discovery and reconnaissance. Capture output and explain what each reveals to an attacker.<br>
