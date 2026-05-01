# Recon Notes

## Assessment Context
- Attacker Host: Kali Linux
- Attacker IP: 192.168.1.1
- Target Host: Metasploitable2
- Target IP: 192.168.1.20
- Subnet: 192.168.1.0/24

## Host Discovery Summary
An Nmap ping sweep identified multiple live hosts in the subnet, including:
- 192.168.1.2
- 192.168.1.16
- 192.168.1.20

Only 192.168.1.20 was approved as the project target. All other discovered hosts were treated as out of scope.

## Full TCP Scan Summary
The target exposed a broad set of legacy and high risk services, including:
- 21/tcp FTP - vsftpd 2.3.4
- 22/tcp SSH - OpenSSH 4.7p1 Debian 8ubuntu1
- 23/tcp Telnet
- 25/tcp SMTP - Postfix smtpd
- 53/tcp DNS - ISC BIND 9.4.2
- 80/tcp HTTP - Apache httpd 2.2.8 Ubuntu DAV/2
- 111/tcp rpcbind
- 139/tcp netbios-ssn - Samba smbd
- 445/tcp netbios-ssn - Samba smbd 3.0.20-Debian
- 512/tcp exec
- 513/tcp login
- 514/tcp shell
- 1099/tcp Java RMI Registry
- 1524/tcp bindshell - Metasploitable root shell
- 2049/tcp NFS
- 2121/tcp FTP - ProFTPD 1.3.1
- 3306/tcp MySQL - MySQL 5.0.51a
- 3632/tcp distccd
- 5432/tcp PostgreSQL 8.3.x
- 5900/tcp VNC
- 6000/tcp X11
- 6667/tcp IRC - UnrealIRCd
- 6697/tcp IRC - UnrealIRCd
- 8180/tcp unknown, likely requiring further web or Tomcat related validation

## Initial Risk Observations
The target presents multiple services commonly associated with remote code execution, weak authentication, legacy exposure, and unauthenticated access risk. The most promising exploitation candidates from initial recon are:
- vsftpd 2.3.4
- Samba 3.0.20
- distcc
- UnrealIRCd
- MySQL unauthenticated access
- NFS exposure
- web application attack surface on port 80
- possible Tomcat related exposure on port 8180

The host also exposes a service on port 1524 identified as a Metasploitable root shell. While this confirms extreme insecurity, it should not be used as the main exploitation path for the project because it is too trivial and weakens the realism of the assessment.

## Analyst Notes
The scan confirms that the target is appropriate for a full internal host VAPT assessment. The next phase will focus on service specific enumeration to validate access conditions, identify exploitable weaknesses, and prioritize findings for controlled exploitation.
