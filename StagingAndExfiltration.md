# Task 1: Enumeration

### Enumeration Commands
| # | Command | Description
-- | -- | --
1 | `whoami /all` | Current user, groups, and privileges
2 | `tasklist /v` | Running processes
3 | `netstat -ano` | Open network sockets and connections
4 | `sc query` | Running services
5 | `net user` | All local user accounts
6 | `net localgroup` | All local groups
7 | `net localgroup Administrators` | Users in the Administrators group
8 | `ipconfig /all` | Network configuration (IP, gateway, DNS)
9 | `netsh advfirewall firewall show rule name=all` | Firewall policies
10 | `arp -a` | ARP table
11 | `net session` | SMB sessions
12 | `systeminfo` | System information

Create a script that redirects all commands to files in `C:\temp`
```
whoami /all > C:\temp\01_groups_and_privileges.txt
tasklist /v > C:\temp\02_running_processes.txt
netstat -ano > C:\temp\03_net_connections.txt
sc query > C:\temp\04_running_services.txt
net user > C:\temp\05_local_users.txt
net localgroup > C:\temp\06_local_groups.txt
net localgroup Administrators > C:\temp\07_admins.txt
ipconfig /all > C:\temp\08_net_configurations.txt
netsh advfirewall firewall show rule name=all > C:\temp\09_firewall_policies.txt
arp -a > C:\temp\10_arp_table.txt
net session > C:\temp\11_smb_sessions.txt
systeminfo > C:\temp\12_system_info.txt
```
# Task 2: Exfiltration via C2 Channel

# Task 3: Archive Decompression and Verification

# Task 4: Non-Standard Protocol Exfiltration

