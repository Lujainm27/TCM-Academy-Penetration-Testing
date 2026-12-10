# 02 – Enumeration

## 1. FTP Enumeration

I connected to the FTP service after discovering that anonymous authentication was enabled.

```bash
ftp 192.168.244.143
```

I used `anonymous` as the username.

After connecting, I listed the available files:

```bash
ls
```

I discovered a file named `note.txt`.

I downloaded it using:

```bash
get note.txt
```

## 2. Examining note.txt

After downloading the file, I examined its contents:

```bash
cat note.txt
```

The note contained a SQL-related line with a student number and a hashed password.

## 3. Password Cracking

I copied the discovered hash and used CrackStation to identify its plaintext value.

Website: https://crackstation.net/

The hash was successfully cracked, providing another credential to investigate.

## 4. Web Enumeration

I moved on to investigating the HTTP service running on port 80.

I used Gobuster to enumerate directories and discover accessible resources.

```bash
gobuster dir -u http://192.168.244.143 -w /usr/share/wordlists/dirb/common.txt
```

During web enumeration, I discovered a directory that I could log into using the student ID and cracked password, after logging in I found a student ID photo upload functionality.

This discovery became important during the initial access stage.

## Tools Used

- FTP
- CrackStation
- Gobuster
- Nmap

## Outcome

FTP enumeration exposed a file containing credential information. After cracking the password hash, I continued with web enumeration and discovered the student ID photo upload functionality.

