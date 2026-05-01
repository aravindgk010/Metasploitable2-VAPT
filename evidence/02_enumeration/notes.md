# Enumeration Notes

## Enumeration Overview
This phase focused on validating access conditions, exposed services, and web application attack surface identified during reconnaissance against the target host 192.168.1.20.

## SMB
SMB enumeration was performed using enum4linux and smbclient. The target exposed Samba services on ports 139 and 445. Results were collected for later review and potential exploitation validation.

Evidence files:
- smb/enum4linux.txt
- smb/smbclient_shares.txt

## NFS
NFS enumeration was performed using showmount to identify exported shares and assess whether remote file access was exposed.

Evidence files:
- nfs/showmount_exports.txt

## SMTP
SMTP enumeration was performed using smtp-user-enum against the VRFY command to determine whether valid usernames could be identified remotely.

Evidence files:
- smtp/smtp_vrfy_users.txt

## FTP
Anonymous FTP access was successfully established against 192.168.1.20 using the username anonymous. The server accepted login and allowed directory listing from the root directory. This confirms weak access control and unnecessary service exposure.

Evidence files:
- ftp/ftp_anonymous_test.txt

## HTTP
Directory and content enumeration identified several exposed paths and applications, including:
- /phpMyAdmin/
- /phpinfo.php
- /test/
- /twiki/
- /dav/
- /cgi-bin/ returned 403

These results indicate exposed administrative functionality, information disclosure, legacy web content, and additional attack surface requiring manual validation.

Nikto also identified multiple relevant issues, including:
- outdated Apache version
- outdated PHP version
- phpinfo page exposure
- directory indexing
- HTTP TRACE enabled
- missing security headers
- accessible phpMyAdmin related content
- test content exposure

Evidence files:
- http/gobuster_dirs.txt
- http/nikto.txt

## MySQL
MySQL access was successfully established to 192.168.1.20 using the username root with a blank password after disabling SSL negotiation. The session allowed database enumeration and access to the mysql.user table.

Confirmed databases:
- information_schema
- dvwa
- metasploit
- mysql
- owasp10
- tikiwiki
- tikiwiki195

Confirmed accounts observed:
- debian-sys-maint
- guest
- root

This confirms a high risk database exposure condition involving weak or absent authentication controls.

Evidence files:
- mysql/mysql_unauth_root.txt

## Enumeration Conclusions
Enumeration confirmed that the target exposes multiple weak, legacy, and potentially exploitable services. The most important candidates moving into vulnerability discovery are:
- anonymous FTP access
- MySQL root access with blank password
- exposed phpMyAdmin interface
- exposed phpinfo page
- directory indexing and test content exposure
- HTTP TRACE enabled
- Samba service exposure
- vsftpd 2.3.4
- UnrealIRCd
- distccd
