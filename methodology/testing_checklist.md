# Testing Checklist

## Phase 1 — Pre-Engagement
- [x] Create project repository structure
- [ ] Record Kali IP address
- [ ] Record Metasploitable2 IP address
- [ ] Record lab subnet and network mode
- [ ] Finalize scope and rules of engagement
- [ ] Confirm target is isolated from external routing
- [ ] Confirm screenshot tool is working
- [ ] Create evidence naming convention

## Phase 2 — Reconnaissance
- [ ] Perform subnet host discovery with netdiscover
- [ ] Perform subnet host discovery with Nmap ping sweep
- [ ] Identify target host IP
- [ ] Run full TCP scan with service detection and default scripts
- [ ] Run targeted aggressive scan on key ports
- [ ] Save `.nmap`, `.xml`, and `.gnmap` outputs
- [ ] Take screenshots of important recon results
- [ ] Write short recon summary in notes

## Phase 3 — Enumeration
### SMB
- [ ] Run enum4linux
- [ ] Run smbclient share listing
- [ ] Save outputs under SMB evidence folder
- [ ] Screenshot notable findings

### NFS
- [ ] Run showmount export enumeration
- [ ] Save output
- [ ] Screenshot notable findings if present

### SMTP
- [ ] Run smtp-user-enum
- [ ] Save output
- [ ] Note whether user enumeration succeeded

### FTP
- [ ] Test anonymous FTP access
- [ ] Save session notes or transcript
- [ ] Screenshot any successful login or accessible files

### MySQL
- [ ] Test unauthenticated root or weak access
- [ ] Save commands and output
- [ ] Screenshot successful access if present

### HTTP / Web
- [ ] Run gobuster directory enumeration
- [ ] Run nikto web scan
- [ ] Identify installed applications or test targets such as DVWA or Mutillidae
- [ ] Save outputs and screenshots
- [ ] Note high value web attack surface

## Phase 4 — Vulnerability Discovery
- [ ] Run GVM scan against target
- [ ] Export vulnerability report
- [ ] Create manual validation notes for each major finding
- [ ] Map service versions to CVEs where appropriate
- [ ] Record tentative severity for each finding
- [ ] Identify which findings are worth exploiting for proof
- [ ] Separate scanner noise from validated findings

## Phase 5 — Exploitation
### Core exploit candidates
- [ ] Validate vsftpd 2.3.4 exposure
- [ ] Attempt vsftpd backdoor exploit if appropriate
- [ ] Validate UnrealIRCd exposure
- [ ] Attempt UnrealIRCd exploit if appropriate
- [ ] Validate Samba exposure
- [ ] Attempt Samba usermap_script exploit if appropriate
- [ ] Validate distcc exposure
- [ ] Attempt distcc RCE if appropriate
- [ ] Validate Tomcat manager exposure and credentials if appropriate
- [ ] Attempt Tomcat manager login or upload path if appropriate
- [ ] Validate MySQL unauthenticated access
- [ ] Test one meaningful web flaw such as DVWA SQL injection

### Evidence for each successful exploit
- [ ] Save exact exploit commands
- [ ] Save raw output
- [ ] Screenshot proof of access
- [ ] Capture `whoami`
- [ ] Capture `id`
- [ ] Capture `hostname`
- [ ] Capture `uname -a`
- [ ] Capture network identity with `ifconfig` or `ip a`
- [ ] Capture evidence of sensitive data exposure where relevant

## Phase 6 — Post Exploitation
- [ ] Stabilize shell where needed
- [ ] Run LinPEAS or equivalent privilege escalation enumeration
- [ ] Check SUID binaries
- [ ] Check cron configuration
- [ ] Check sudo permissions
- [ ] Check kernel version for known risk
- [ ] Enumerate local users and sensitive files
- [ ] Demonstrate impact without overdoing it
- [ ] Document possible persistence method without leaving it active

## Phase 7 — Analysis and Scoring
- [ ] Finalize validated findings list
- [ ] Assign CVSS v3.1 scores
- [ ] Record base metrics for each finding
- [ ] Add business impact narrative for each finding
- [ ] Prioritize findings by severity and exploitability
- [ ] Draft remediation recommendation for each finding
- [ ] Add verification step for each remediation

## Phase 8 — Reporting
- [ ] Write executive summary
- [ ] Write scope and methodology section
- [ ] Add lab topology diagram
- [ ] Write technical findings with evidence
- [ ] Build findings summary matrix
- [ ] Write remediation roadmap
- [ ] Add appendix references to Nmap, GVM, and tool outputs
- [ ] Export final report to PDF

## Phase 9 — GitHub Readiness
- [ ] Review folder cleanliness
- [ ] Remove junk files and duplicates
- [ ] Ensure screenshots are readable and cropped
- [ ] Ensure no real secrets or irrelevant clutter are included
- [ ] Add README with disclaimer and overview
- [ ] Add lessons learned section
- [ ] Upload final report and supporting evidence
