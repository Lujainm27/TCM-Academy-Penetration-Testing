# 05 – Findings and Lessons Learned

## Security Findings

### 1. Anonymous FTP Access

The FTP service allowed anonymous authentication, exposing files that contained potentially sensitive information.

**Security recommendation:** Disable anonymous FTP access unless explicitly required. Restrict file permissions and avoid storing credentials in accessible files.

### 2. Exposed Credential Information

The `note.txt` file contained a hashed password and student number. Additional SQL credentials were discovered during LinPEAS enumeration.

**Security recommendation:** Avoid storing credentials in accessible files, use secure secret management, and rotate exposed credentials.

### 3. Insecure File Upload Functionality

The student ID photo upload functionality provided an initial access vector through a PHP reverse shell.

**Security recommendation:** Validate uploaded files, restrict accepted file types, prevent execution within upload directories, and enforce appropriate permissions.

### 4. Privileged Backup Script

The `backup.sh` script was identified during privilege escalation enumeration. Its contents could be modified, and its execution provided a path to root access.

**Security recommendation:** Restrict write permissions on privileged scripts, review scheduled tasks, and ensure privileged processes execute only trusted files.

## Key Takeaways

Through this lab, I practised:

- Network reconnaissance using Nmap.
- FTP enumeration and file retrieval.
- Password hash identification and cracking.
- Web directory enumeration using Gobuster.
- Exploiting insecure file upload functionality.
- Establishing PHP reverse shells.
- Transferring and executing LinPEAS.
- Discovering credentials through Linux enumeration.
- SSH authentication and lateral movement between user accounts.
- Investigating privileged scripts.
- Linux privilege escalation and obtaining root access.

## Conclusion

This lab provided practical experience with the full penetration testing workflow, from initial reconnaissance to root access.

It reinforced the importance of thorough enumeration and demonstrated how exposed information, insecure upload functionality, and improperly secured privileged scripts can create opportunities for further access.

