- [[Home]]
# Task 1: Enumeration
## Baseline Commands
. Current user, groups, and privileges

Command: id What it does: Prints the current UID/GID and all group memberships. Reveals: Group memberships (sudo, docker, adm) that point to privilege-escalation paths; UID 0 = already root. MITRE: T1033, T1087.001 Screenshot: (paste screenshot)

2. Running processes

Command: ps aux What it does: Lists every running process with user, PID, and full command line. Reveals: Services to target, credentials passed on command lines, and which security agents are running. MITRE: T1057 Screenshot: (paste screenshot)

3. Open network sockets and connections

Command: sudo ss -tulpn What it does: Shows listening TCP/UDP sockets plus the owning process/PID. Reveals: Exposed services and ports, and active connections for lateral-movement targeting. MITRE: T1049 Screenshot: (paste screenshot)

4. Running services

Command: systemctl list-units --type=service --state=running What it does: Lists active systemd services. Reveals: What the host does (web, db, SMB) and which services could be abused for persistence. MITRE: T1007 Screenshot: (paste screenshot)

5. All local user accounts

Command: cat /etc/passwd What it does: Dumps every local account, its UID, home dir, and login shell. Reveals: Valid usernames for targeting, service accounts, and who has a real shell. MITRE: T1087.001 Screenshot: (paste screenshot)

6. All local groups

Command: cat /etc/group What it does: Lists all local groups and their members. Reveals: High-value group memberships (sudo, docker, adm) that grant elevated access. MITRE: T1069.001 Screenshot: (paste screenshot)

7. Users in the sudo (administrators) group

Command: getent group sudo (RHEL: getent group wheel) What it does: Shows the members of the admin group. Reveals: Exactly which accounts can escalate to root — the accounts worth compromising. MITRE: T1069.001 Screenshot: (paste screenshot)

8. Network configuration (IP, gateway, DNS)

Command: ip addr; ip route; cat /etc/resolv.conf What it does: Shows interfaces/IPs, routing table, and DNS servers. Reveals: Internal subnets and gateways to pivot into, plus internal DNS infrastructure. MITRE: T1016 Screenshot: (paste screenshot)

9. Firewall policies

Command: sudo iptables -L -n -v (also sudo nft list ruleset, sudo ufw status verbose) What it does: Prints firewall rule chains and counters. Reveals: Which ports/egress paths are allowed — useful for choosing C2 and exfil channels. MITRE: T1016 Screenshot: (paste screenshot)

10. ARP table

Command: ip neigh (or arp -a) What it does: Lists recently contacted neighbors (IP↔MAC). Reveals: Other live hosts on the segment for lateral movement. MITRE: T1016, T1018 Screenshot: (paste screenshot)

11. SMB sessions

Command: sudo smbstatus What it does: Shows active Samba sessions, connections, and locked files. Reveals: Connected users and shared resources; absence/error documents SMB isn't present. MITRE: T1049 Screenshot: (paste screenshot)

12. System information

Command: uname -a; hostnamectl What it does: Prints kernel, architecture, OS, and machine identity. Reveals: OS/kernel version to match against known exploits; hostname for context. MITRE: T1082 Screenshot: (paste screenshot)