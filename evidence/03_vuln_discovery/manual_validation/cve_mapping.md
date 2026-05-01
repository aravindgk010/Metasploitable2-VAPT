# CVE Mapping Notes

## F-01 Anonymous FTP Access
- Type: Misconfiguration / weak access control
- CVE: N/A
- Validation status: confirmed through manual login
- Notes: anonymous access allowed and directory listing possible

## F-02 MySQL Root Access with Blank Password
- Type: Weak authentication / insecure configuration
- CVE: N/A
- Validation status: confirmed through manual login
- Notes: root access succeeded with blank password after disabling SSL negotiation

## F-03 Exposed phpMyAdmin Interface
- Type: Exposure / administrative interface
- CVE: pending version-specific review
- Validation status: confirmed exposed
- Notes: review for version details if available

## F-04 Exposed phpinfo Page
- Type: Information disclosure
- CVE: N/A
- Validation status: confirmed exposed
- Notes: leaks environment and application details

## F-05 Directory Indexing and Test Content Exposure
- Type: Misconfiguration / information exposure
- CVE: N/A
- Validation status: confirmed exposed
- Notes: unnecessary content available to unauthenticated users

## F-06 HTTP TRACE Enabled
- Type: Insecure HTTP method enabled
- CVE: N/A
- Validation status: confirmed by Nikto
- Notes: relevant to XST style abuse in some scenarios

## F-07 vsftpd 2.3.4
- Type: Backdoored service / remote code execution
- CVE: to validate manually
- Validation status: pending
- Notes: candidate for Metasploit validation

## F-08 Samba 3.0.20-Debian
- Type: Remote command execution
- CVE: CVE-2007-2447
- Validation status: exploited successfully
- Notes: `exploit/multi/samba/usermap_script` returned a root shell on the target

## F-09 UnrealIRCd
- Type: Backdoored service / remote code execution
- CVE: CVE-2010-2075
- Validation status: exploited successfully
- Notes: exploitation returned a Meterpreter session and confirmed root access on the target

## F-10 distccd
- Type: Remote command execution exposure
- CVE: pending or not mapped in current project notes
- Validation status: exploitation attempted, no session created
- Notes: service interaction occurred, but practical exploitation through the selected Metasploit payload did not succeed

## F-11 Ubuntu 8.04 End of Life
- Type: Unsupported operating system / insecure legacy platform
- CVE: N/A
- Validation status: confirmed by Nessus
- Notes: system is end of life and no longer receives security updates

## F-12 VNC Default or Weak Password
- Type: Weak authentication
- CVE: N/A
- Validation status: confirmed by Nessus
- Notes: Nessus detected VNC password as `password`

## F-13 SSL Version 2 and 3 Supported
- Type: Insecure protocol support
- CVE: N/A
- Validation status: confirmed by Nessus
- Notes: obsolete SSL protocols enabled on exposed services

## F-14 SSL Multiple Issues
- Type: Cryptographic weakness / insecure configuration
- CVE: N/A
- Validation status: confirmed by Nessus
- Notes: multiple SSL weaknesses reported across exposed services

## F-15 rlogin Service Exposure
- Type: Insecure legacy service exposure
- CVE: N/A
- Validation status: confirmed by Nessus
- Notes: rlogin detected on port 513

## F-16 Apache Tomcat AJP Connector Request Injection
- Type: Remote file read / possible remote code execution path
- CVE: CVE-2020-1938
- Validation status: confirmed by Nessus on port 8009
- Notes: Nessus indicates successful issue validation

## F-17 Bind Shell Backdoor Detection
- Type: Backdoor / unauthenticated command execution
- CVE: N/A in this context
- Validation status: confirmed by Nessus using command execution
- Notes: port 1524 exposed a root shell style service and Nessus executed `id`

## F-18 NFS Shares World Readable
- Type: Misconfiguration / unauthorized file access
- CVE: N/A
- Validation status: confirmed by Nessus
- Notes: root filesystem export `/` reported without access restrictions

## F-19 Samba Badlock Vulnerability
- Type: SMB protocol vulnerability
- CVE: CVE-2016-2118
- Validation status: confirmed by Nessus
- Notes: patch missing on Samba service
