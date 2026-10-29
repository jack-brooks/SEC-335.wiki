- [[Home]]
# Task 1: Enumeration
## Baseline Commands

### 1. Current user, groups, and privileges
Command: `id` <br>
<img width="538" height="36" alt="{94FC811F-2FE1-416B-949C-7CDA56909B8F}" src="https://github.com/user-attachments/assets/63b81ac4-bebf-429f-89bf-d1c664737a74" />
<br>
What it does: Prints the current UID/GID and all group memberships. <br>
Reveals: Group memberships (sudo, docker, adm) that point to privilege-escalation paths; UID 0 = already root. <br>
MITRE: T1033, T1087.001 <br>

### 2. Running processes

Command: `ps aux` <br>
<img width="823" height="467" alt="{1698B8F5-2628-4AF4-B39E-0ED7CCBA722A}" src="https://github.com/user-attachments/assets/866c91b2-a01a-44a5-b328-9a51b3f62fe7" />
<br>
What it does: Lists every running process with user, PID, and full command line. <br>
Reveals: Services to target, credentials passed on command lines, and which security agents are running. <br>
MITRE: T1057 <br>

### 3. Open network sockets and connections

Command: `ss -tulpn`<br>
<img width="802" height="483" alt="{24DBFB3F-5B3B-4E0D-AE2F-3B02B8A60C56}" src="https://github.com/user-attachments/assets/d1019a44-7529-4f1b-b82e-645ac11151af" />
<br>
What it does: Shows listening TCP/UDP sockets plus the owning process/PID. <br>
Reveals: Exposed services and ports, and active connections for lateral-movement targeting. <br>
MITRE: T1049 <br>

### 4. Running services

Command: `systemctl list-units --type=service --state=running`<br>
<img width="820" height="434" alt="{99C50CF9-C256-479E-9315-7BC17B10AD8F}" src="https://github.com/user-attachments/assets/13b3bc3f-961d-49bb-ac16-fefb4e99bcd1" />
<br>
What it does: Lists active systemd services. <br>
Reveals: What the host does (web, db, SMB) and which services could be abused for persistence. <br>
MITRE: T1007 <br>

### 5. All local user accounts
Command: `cat /etc/passwd` <br>
<img width="724" height="490" alt="{FA7B1CFB-6A53-432D-A6D7-8E10E657ED37}" src="https://github.com/user-attachments/assets/9b6f6f42-d903-4e94-a3bf-3cb762e5cf54" />
<br>
What it does: Dumps every local account, its UID, home dir, and login shell. <br>
Reveals: Valid usernames for targeting, service accounts, and who has a real shell. <br>
MITRE: T1087.001 <br>

### 6. All local groups
Command: `cat /etc/group`<br>
<img width="357" height="579" alt="{9AACB4BD-E56B-4D4A-86F8-49F389B9B137}" src="https://github.com/user-attachments/assets/7a582004-84d3-40c8-8162-cbb17a8fbfde" />
What it does: Lists all local groups and their members. <br>
Reveals: High-value group memberships (sudo, docker, adm) that grant elevated access(in this screenshot: syslog, ubuntu, tcarpenter, rnovelli, nkatz). <br>
MITRE: T1069.001 <br>

### 7. Users in the sudo (administrators) group
Command: `getent group sudo`<br>
<img width="351" height="37" alt="{E41ED628-49A1-43C0-BB04-635E557C0DA0}" src="https://github.com/user-attachments/assets/ff846948-b1d4-449b-971f-f0fcef680e4f" />
<br>
What it does: Shows the members of the admin group. <br>
Reveals: Exactly which accounts can escalate to root, accounts worth compromising. <br>
MITRE: T1069.001 <br>

### 8. Network configuration (IP, gateway, DNS)
Command: `ip addr; ip route; cat /etc/resolv.conf` <br>
<img width="817" height="652" alt="{748875A8-5F91-4BA4-99BE-945D922D6BB9}" src="https://github.com/user-attachments/assets/c7a8fd42-d5f5-47f2-96db-e31aeb1911ab" />
<br>
What it does: Shows interfaces/IPs, routing table, and DNS servers. <br>
Reveals: Internal subnets and gateways to pivot into, plus internal DNS infrastructure. <br>
MITRE: T1016 <br>

### 9. Firewall policies
Command: `sudo iptables -L -n -v` <br>
<img width="836" height="57" alt="{E5B791FF-ECCF-4737-BFFB-111B9B9D72E9}" src="https://github.com/user-attachments/assets/acead1eb-808d-4fc2-a53b-e4402e1bad0b" /><br>
What it does: Prints firewall rule chains and counters. <br>
Reveals: Which ports/egress paths are allowed. Useful for choosing C2 and exfil channels. Requires root so could not execute.<br>
MITRE: T1016 <br>

### 10. ARP table
Command: `ip neigh`<br>
<img width="463" height="36" alt="{0D63854E-857A-4ADF-ACD1-A2D4ED9E76BE}" src="https://github.com/user-attachments/assets/8e3a6f73-c935-4a54-a648-4d7857ec35db" /><br>
What it does: Lists recently contacted neighbors (IP↔MAC). <br>
Reveals: Other live hosts on the segment for lateral movement. <br>
MITRE: T1016, T1018 <br>

### 11. SMB sessions
Command: `sudo smbstatus`<br>
<img width="465" height="68" alt="{3D65A954-9B9F-4034-9272-0EB5E40CA76E}" src="https://github.com/user-attachments/assets/70a3c060-20b4-41bf-9e48-0e41f13513d2" />
<br>
What it does: Shows active Samba sessions, connections, and locked files. Samba is not installed so doesn't show anything. <br>
Reveals: Connected users and shared resources; absence/error documents SMB isn't present.<br>
MITRE: T1049<br>

### 12. System information
Command: `uname -a; hostnamectl`<br>
<img width="827" height="195" alt="{BC964C0E-58AC-40B2-9D0B-4DF672A0B43D}" src="https://github.com/user-attachments/assets/bce9b62f-2a43-4f97-88ee-d261ffd63f12" />
<br>
What it does: Prints kernel, architecture, OS, and machine identity. <br>
Reveals: OS/kernel version to match against known exploits; hostname for context. <br>
MITRE: T1082  <br>

## Commands to Discover
### 13. 
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 14. 
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 15. 

### 16. 
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 17. 
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 18. 
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 19.
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 20.
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 21.
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 22.
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 23.
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 24.
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 25.
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 26.
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 27. 
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 28. 
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 29.
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 30. 
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 31. 
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>

### 32. 
Command: <br>
What it does: <br>
Reveals: <br>
MITRE: <br>
