# TCM-Academy-Penetration-Testing

# Academy – Penetration Testing Lab

## Overview

This repository documents my hands-on experience completing the Academy penetration testing lab.

The assessment involved network reconnaissance, FTP enumeration, credential discovery, web enumeration, exploiting a file upload functionality, obtaining initial access, and escalating privileges to root.

The objective was to identify potential attack vectors, gain access to the target machine, and investigate Linux privilege escalation opportunities.

## Lab Environment

| Machine | IP Address | Role |
|---|---|---|
| Kali Linux | 192.168.244.150 | Attacker |
| Academy | 192.168.244.143 | Target |

## Attack Path

1. Identified open ports using Nmap.
2. Discovered anonymous FTP access.
3. Retrieved `note.txt`.
4. Discovered and cracked a password hash.
5. Enumerated the web server using Gobuster.
6. Discovered the student ID photo upload functionality.
7. Uploaded a PHP reverse shell and obtained access as `www-data`.
8. Used LinPEAS to enumerate the target.
9. Discovered SQL credentials associated with `grimmie`.
10. Obtained SSH access as `grimmie`.
11. Identified and modified `backup.sh`.
12. Established another reverse shell and obtained root access.

## Repository Structure

- `01-Reconnaissance`: Initial network scanning.
- `02-Enumeration`: FTP, credential, and web enumeration.
- `03-Initial-Access`: PHP reverse shell and initial access.
- `04-Privilege-Escalation`: LinPEAS, SSH, and root access.
- `05-Findings`: Summary of vulnerabilities and security observations.
- `Screenshots`: Supporting evidence from the lab.

## Tools Used

Nmap, FTP, CrackStation, Gobuster, PHP Reverse Shell, Netcat, LinPEAS, SSH, and Python HTTP Server.

