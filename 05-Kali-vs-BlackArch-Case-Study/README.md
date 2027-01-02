# ArcMind SOC Labs

## Kali vs BlackArch Case Study

**Achievement: Changing The OS Did Not Change The Defense, Changing The Thinking Increased The Information**

Closed port is secure but not a service. Hardened service is secure and useful.

### Setup

| Point | Detail |
|---|---|
| Target | AlmaLinux Server 1, 192.168.1.13, Bridged |
| Part 1 Attacker | Kali Linux, 192.168.1.12, Bridged |
| Part 2 Attacker | BlackArch Linux, 192.168.1.26, Bridged |
| Role | SOC, think like an attacker, catch like a defender |
| Workflow | Footprinting, Scanning, Enumeration, Vulnerability, System Hacking, Defender Logs |

### Part 1: Kali Linux to AlmaLinux Server 1

- 11 ports open, 783 closed, 64741 filtered
- DNS version not disclosed, SMB signing required, OpenSSH 9.9 on port 2222
- SMB anonymous access denied, NFS mount operation not permitted
- EternalBlue check could not reliably check, SambaCry not exploitable
- Nikto 8247 requests, 5 items
- Defender log: 12929 entries from 192.168.1.12, 12445 times 404
- Result: Attack failed, attack visible

Files: `ArcMind_Part1_Kali_to_Server1.mp4`, `ArcMind_Part1_Kali_to_Server1_Public.pdf`

### Part 2: BlackArch Linux to AlmaLinux Server 1

- Same 11 ports open, 783 closed, 64741 filtered
- traceroute missing in BlackArch Slim, tracepath gave the answer
- Extra tools ready: dig, dnsrecon, masscan, enum4linux-ng
- DNS recursion off, DNSSEC missing, server clock skew -26m55s
- masscan same 11 ports in about 6 seconds, nmap took 131 seconds
- enum4linux-ng null and guest session denied, tool aborted
- Nikto 8247 requests, 5 items, exactly like Kali
- Defender log: 10626 entries from 192.168.1.26
- Result: Same defense, extra depth

Files: `ArcMind_Part2_BlackArch_to_Server1.mp4`, `ArcMind_Part2_BlackArch_to_Server1_Public.pdf`

### Final Comparison

| Point | Kali Phase 1 | BlackArch Phase 2 |
|---|---|---|
| Open ports | 11 | 11, same |
| Closed and filtered | 783 and 64741 | 783 and 64741 |
| Access | Denied everywhere | Denied everywhere |
| Exploit check | Not exploitable | Not exploitable |
| Nikto | 8247 requests, 5 items | 8247 requests, 5 items |
| Extra findings | Log warning | Recursion off, no DNSSEC, clock skew |
| Log count | 12929 | 10626 |

### Final Finding

Attack failed because defense is strong, and attack was visible because logs are created on the server side at every step.

Changing the OS did not change the defense. Changing the thinking increased the information.

### Note

This lab was done only on my own home lab server. Screenshots and videos show the working. Personal study notes are not included.
