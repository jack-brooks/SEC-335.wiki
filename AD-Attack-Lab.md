[[Home]]

# Part 1 - Foundations
## Task Index

Task | Exercise | Requirement | Evidence to submit (tech journal)
-- | -- | -- | --
Task 1 | Lab Access & Tool Check | Ungraded prerequisite | Position-check output showing 88/389/445 reachable + your mesh IP
Task 2 | Kerberos in Your Own Words | Ungraded prerequisite | Your diagram of AS/TGS exchange + one sentence on what the PAC claims
Task 3 | Initial Access: Catch the Callback | Required (must complete) | Meterpreter session opened + `sysinfo`/`getuid` output
Task 4 | Recon: Find the Planted Mistake | Elective (choose 3) | Domain Admins listing showing `svc_backup` + SPN list
Task 5 | Kerberoasting: Capture the Hashes | Required (must complete) | 3 × `$krb5tgs$23$` hashes with account names annotated
Task 6 | Crack the Hashes | Required (must complete) | john/hashcat output with `0 left` + which password belongs to which SPN
Task 7 | DCSync: Extract the Domain Keys | Elective (choose 3) | The `krbtg`t and `WS08-DC$` lines from the dump, annotated
Task 8 | Golden Ticket: Forge & Use | Required (must complete) | `describeTicket` summary + the DC's C$ listing with no credentials
Task 9 | Silver Ticket: Forge & Use | Elective (choose 3) | Service Name in the forged TGS (describeTicket) + one-paragraph golden-vs-silver comparison
Task 10 | Windows-Side: Ticket Injection | Elective (choose 3) | `klist` showing the forged ticket + `golden.txt` proof on the DC
Task 11 | Post-Exploitation: The Checklist | Required (must complete) | Backdoor account in Domain Admins + the DC scheduled task, plus artifacts each step left
Task 12 | Pass-the-Hash | Elective (choose 3) | Session opened with hash-only auth + one sentence on why the hash is a password
Task 13 | Detection Write-Up | Required (must complete) | For 3 attack steps: the event ID you would hunt, and the query you would run
Task 14 | Remediation (optional extra credit) | Optional extra credit | krbtgt double-reset evidence + the golden ticket failing afterwards

## Lab Network 

Host | IP (mesh) | Role
-- | -- | --
`kali` | `192.168.77.60` | Your attacker box (Proxmox VM). impacket, Metasploit, john, hashcat, faketime. All attacker commands start here.
`ws08-win11` | `192.168.77.100` | Windows 11 client — the only Windows workstation. Initial-access target and pivot host for lateral movement.
`ws08-dc` | `192.168.77.53` | Domain Controller (Server 2025 Core): AD DS + DNS + KDC. Holds every account's keys.

## Users
Account | Password | Role in the story
-- | -- | --
`student01` | `ChamplainWaze!` | Low-privilege domain user: your legitimate starting point. Enough to kerberoast (Lesson 6).
`svc_sql` | `sunshine1!` | Service account with SPN `MSSQLSvc/ws08-sql.ws08.local:1433`. Kerberoastable.
`svc_iis` | `chocolate1!` | Service account with SPN `HTTP/intranet.ws08.local`. Kerberoastable.
`svc_backup` | `trustno1!` | Service account with SPN `HTTP/ws08-backup.ws08.local`, and is member of Domain Admins. The planted mistake that makes the whole chain work.
`WS08\Administrator` | `LabAdmin!2025` | Domain Administrator (RID 500). You will impersonate this account with forged tickets.
`Docker` (local, ws08-win11) | `admin` | Workstation local admin: the context your RAT runs in. Also the RDP login for the Windows 11 desktop.

### Lab Access
RDP from Kali into the Windows 11 client `ws08-win11` (`192.168.77.100`):

```
xfreerdp /v:192.168.77.100 /u:<user> /p:<pass> /cert:ignore
```

## Tooling 
Tool | Used for
-- | --
impacket (`GetUserSPNs`, `secretsdump`, `ticketer`, `smbclient`, `wmiexec`…) | Every Kerberos/AD interaction from Kali: roasting, DCSync, ticket forging, use of forged tickets
Rubeus + mimikatz (on ws08-win11, `C:\Tools\`) | Windows-side roasting and ticket injection (pass-the-ticket) from the foothold
john / hashcat | Offline cracking of the TGS-REP hashes (Lesson 7)
Metasploit 6 | Listener/RAT (Lesson 4) and psexec delivery with password or hash (Lesson 13)
faketime | Working around the lab's VM clock skew for Kerberos commands (see the clock-skew box in Lesson 9)

## TASK 1: Lab Access & Tool Check
### Position Checks:
Commands:
```
hostname -I
ping -c 2 -W 2 192.168.77.53
nc -z -v -w 3 192.168.77.53 88
nc -z -v -w 3 192.168.77.53 389
nc -z -v -w 3 192.168.77.53 445
```
Output:<br>
<img width="503" height="466" alt="{96646A73-985E-4EBF-ACAB-3017FAA8558C}" src="https://github.com/user-attachments/assets/b1a7bb45-ba4b-4d33-80fe-427497e93ed0" />

## Write /tmp/krb5.conf
```
cat > /tmp/krb5.conf << 'EOF'
[libdefaults]
    default_realm = WS08.LOCAL
    dns_lookup_kdc = false
    dns_lookup_realm = false
    rdns = false
    ticket_lifetime = 24h
    forwardable = true
[realms]
    WS08.LOCAL = {
        kdc = 192.168.77.53
        admin_server = 192.168.77.53
    }
[domain_realm]
    .ws08.local = WS08.LOCAL
    ws08.local = WS08.LOCAL
EOF
```
## rdp and verify Desktop access
```
xfreerdp /v:192.168.77.100 /u:Docker /p:admin /cert:ignore
```
Remote Desktop:<br>
<img width="1024" height="748" alt="{746CDF1C-4810-4380-A039-B5E3EC34D185}" src="https://github.com/user-attachments/assets/27469fee-4b23-486d-8af6-bd06f2e15d39" />
