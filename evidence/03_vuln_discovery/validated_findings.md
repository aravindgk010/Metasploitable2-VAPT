# Validated Findings Shortlist

## Candidate Findings Identified After Enumeration

### F-01 Anonymous FTP Access
- Service: FTP
- Port: 21
- Status: Confirmed
- Evidence Source: successful anonymous login and directory listing
- Notes: weak access control

### F-02 MySQL Root Access with Blank Password
- Service: MySQL
- Port: 3306
- Status: Confirmed
- Evidence Source: successful login as root with blank password after SSL disabled
- Notes: database exposure and weak authentication

### F-03 Exposed phpMyAdmin Interface
- Service: HTTP
- Port: 80
- Status: Confirmed
- Evidence Source: Gobuster and Nikto
- Notes: administrative surface exposed

### F-04 Exposed phpinfo Page
- Service: HTTP
- Port: 80
- Status: Confirmed
- Evidence Source: Gobuster and Nikto
- Notes: information disclosure

### F-05 Directory Indexing and Test Content Exposure
- Service: HTTP
- Port: 80
- Status: Confirmed
- Evidence Source: Gobuster and Nikto
- Notes: unnecessary content exposure

### F-06 HTTP TRACE Enabled
- Service: HTTP
- Port: 80
- Status: Confirmed
- Evidence Source: Nikto
- Notes: insecure HTTP method enabled

### F-07 vsftpd 2.3.4
- Service: FTP
- Port: 21
- Status: Version identified
- Evidence Source: Nmap
- Notes: requires CVE mapping and exploit validation

### F-08 Samba 3.0.20-Debian
- Service: SMB
- Ports: 139, 445
- Status: Exploited successfully
- Notes: Metasploit `usermap_script` module resulted in root command shell access

### F-09 UnrealIRCd
- Service: IRC
- Ports: 6667, 6697
- Status: Exploited successfully
- Notes: Metasploit exploitation resulted in a Meterpreter session and root shell access

### F-10 distccd
- Service: distcc
- Port: 3632
- Status: Exploitation attempted, no session created
- Notes: target responded to the exploit attempt, but the reverse shell payload failed in the current environment

## Confirmed by Nessus Baseline Scan

### F-11 Ubuntu 8.04 End of Life
- Service: Operating system
- Status: Confirmed by Nessus
- Severity: Critical
- Notes: unsupported operating system with widespread exposure risk

### F-12 VNC Default or Weak Password
- Service: VNC
- Port: 5900
- Status: Confirmed by Nessus
- Severity: Critical
- Notes: remote access weakness using password "password"

### F-13 Apache Tomcat AJP Request Injection (Ghostcat)
- Service: Tomcat / AJP
- Status: Confirmed by Nessus
- Severity: Critical
- Notes: requires manual validation against exposed Tomcat related service

### F-14 SSL Version 2 and 3 Supported
- Service: SSL/TLS
- Status: Confirmed by Nessus
- Severity: Critical
- Notes: obsolete and insecure protocol support

### F-15 Bind Shell Backdoor Detection
- Service: Backdoor shell
- Port: 1524
- Status: Confirmed by Nessus
- Severity: Critical
- Notes: known Metasploitable backdoor, not to be used as main project exploit path

### F-16 Samba Badlock
- Service: SMB
- Ports: 139, 445
- Status: Confirmed by Nessus
- Severity: High
- Notes: aligns with earlier Samba exposure

### F-17 rlogin Service Exposure
- Service: rlogin
- Port: 513
- Status: Confirmed by Nessus
- Severity: High
- Notes: insecure legacy remote service

### F-18 NFS Shares World Readable
- Service: NFS
- Port: 2049
- Status: Confirmed by Nessus
- Severity: High
- Notes: weak file share exposure

### F-19 Apache Tomcat AJP Connector Request Injection
- Service: Apache Tomcat AJP
- Port: 8009
- Status: Confirmed by Nessus
- Severity: Critical
- Evidence: Nessus plugin 134862
- Notes: Nessus indicates the issue was exploitable and successfully tested against the host

### F-20 Bind Shell Backdoor Detection
- Service: Backdoor shell
- Port: 1524
- Status: Confirmed by Nessus
- Severity: Critical
- Evidence: Nessus plugin 51988
- Notes: Nessus executed the `id` command and received root output

### F-21 NFS Shares World Readable
- Service: NFS
- Port: 2049
- Status: Confirmed by Nessus
- Severity: High
- Evidence: Nessus plugin 42256
- Notes: unrestricted export of `/` share detected

### F-22 Samba Badlock Vulnerability
- Service: SMB
- Port: 445
- Status: Confirmed by Nessus
- Severity: High
- Evidence: Nessus plugin 90509
- Notes: Samba patch missing on exposed SMB service
