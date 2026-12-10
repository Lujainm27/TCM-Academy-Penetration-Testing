# 01 – Reconnaissance

## Objective

Identify the target machine, discover open ports, and determine which services are running.

## Nmap Scan

I started by scanning the target using Nmap with service detection and default scripts enabled.

**Command:**

```bash
nmap 192.168.244.143 -sV -sC
```

### Results

| Port | Service | Version |
|---|---|---|
| 21 | FTP | vsFTPd 3.0.3 |
| 22 | SSH | OpenSSH 7.9p1 |
| 80 | HTTP | Apache 2.4.38 (Debian) |

### Observations

- FTP allowed anonymous authentication.
- SSH was accessible on port 22.
- An Apache web server was running on port 80.
- The anonymous FTP service provided an opportunity for further enumeration.

## Outcome

The Nmap scan identified three open services. FTP was the first service I investigated because anonymous access was available.
