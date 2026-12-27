# SOC Incident Reports

Hands-on security investigations from my home lab.

## Simulated SSH Brute Force Attack
I simulated password guessing against my own account over SSH
(Secure Shell, remote login) on Kali Linux, then traced it in the logs.

- 8 failed attempts across 3 connections, then a successful login
- Includes timeline, evidence, MITRE ATT&CK (attacker techniques) mapping and fixes
## NexaCorp Network Breach: Packet Capture Analysis
A training exercise using a fictional company. All data is practice data.

I analysed a PCAP (packet capture, a recording of network traffic)
in Wireshark and rebuilt what the attacker did:

- Scanned 6 ports and found 2 open (21 and 80)
- Got into an admin account on the third login attempt
- Downloaded a backup file containing passwords and keys
- Took a salary file over FTP (File Transfer Protocol)
- Logged in to the network switch over Telnet (unencrypted remote login)

Main lesson for defenders: encrypt connections, use MFA
(Multi-Factor Authentication) and never store passwords on web pages.
