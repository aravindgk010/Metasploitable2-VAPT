# Tools Used

## Primary Platform
- Kali Linux
  - Purpose: attacker workstation used for reconnaissance, enumeration, exploitation, and evidence collection

## Reconnaissance and Service Discovery
- netdiscover
  - Purpose: identify active hosts in the isolated subnet
- Nmap
  - Purpose: host discovery, full TCP port scanning, service detection, default script execution, OS fingerprinting, targeted validation scans
  - Key outputs collected:
    - `.nmap`
    - `.xml`
    - `.gnmap`

## Enumeration Tools
- enum4linux
  - Purpose: SMB and NetBIOS enumeration
- smbclient
  - Purpose: list and access SMB shares
- showmount
  - Purpose: enumerate NFS exports
- smtp-user-enum
  - Purpose: SMTP user enumeration where supported
- ftp
  - Purpose: test anonymous or weak access
- mysql client
  - Purpose: validate unauthenticated or weak MySQL access
- gobuster
  - Purpose: discover web directories and content
- nikto
  - Purpose: identify common web misconfigurations and server issues
- curl
  - Purpose: manual HTTP validation and response checking
- Burp Suite
  - Purpose: intercept and manually test web application inputs such as SQL injection and related flaws

## Vulnerability Discovery
- GVM / OpenVAS
  - Purpose: automated vulnerability scanning and report export
- Manual CVE validation
  - Sources used during report writing:
    - NVD
    - CVE Details
    - vendor references where relevant

## Exploitation and Validation
- Metasploit Framework
  - Purpose: controlled exploitation of selected validated findings such as vsftpd, Samba, UnrealIRCd, distcc, and Tomcat
- Manual command line validation
  - Purpose: prove access, enumerate impact, and gather evidence after exploitation

## Post Exploitation and Privilege Escalation
- Python PTY spawn
  - Purpose: stabilize basic shell access where needed
- LinPEAS
  - Purpose: privilege escalation enumeration
- Native Linux commands
  - Examples:
    - `id`
    - `whoami`
    - `hostname`
    - `uname -a`
    - `ifconfig` or `ip a`
    - `find / -perm -4000 -type f 2>/dev/null`
    - `cat /etc/crontab`
    - `sudo -l`
    - `ls /home/`

## Evidence Collection
- xfce4-screenshooter
  - Purpose: region based screenshots for commands, shells, and findings
- Markdown notes
  - Purpose: preserve command history, observations, and interpretation
- Exported scanner reports
  - Purpose: attach scanner evidence while still prioritizing manual validation

## Reporting and Documentation
- Markdown
  - Purpose: README, methodology files, remediation notes, and report drafting
- PDF export
  - Purpose: final professional report delivery
- draw.io or equivalent
  - Purpose: lab topology and attack path diagrams

## Evidence Standards
For each major finding or exploit path, capture:
- exact command used
- raw terminal output
- screenshot showing proof
- short analyst note describing what the result means

## Notes
Automated tools support the assessment, but they do not replace analyst validation. Scanner findings will not be accepted blindly. Versions, exposures, exploitability, business impact, and remediation must be checked manually before inclusion in the final report.
