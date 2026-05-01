# Scope and Rules of Engagement

## Project Title
Internal Host Vulnerability Assessment and Penetration Test — Simulated Corporate Asset (MS2-LAB-01)

## Assessment Overview
This project documents a structured vulnerability assessment and penetration test conducted against a single intentionally vulnerable Linux host in an isolated lab environment. The engagement simulates an internal network security assessment of a corporate asset and is intended for educational and portfolio purposes only.

## Target Information
- Target Host: Metasploitable2
- Target Label: MS2-LAB-01
- Target IP: 192.168.1.20
- Attacker Host: Kali Linux
- Attacker IP: 192.168.1.1
- Network Type: Host-only isolated virtual network
- Lab Range: 192.168.1.0/24

## Scope Statement
This assessment targets one host only: Metasploitable2 operating within an isolated host-only VMware or VirtualBox lab network. No external systems, production infrastructure, public IPs, cloud assets, or third party services are in scope.

## In Scope
- Host discovery within the isolated lab subnet
- Port and service enumeration on the target
- Web application enumeration on services exposed by the target
- Vulnerability discovery using manual and scanner based methods
- Controlled exploitation of selected validated findings
- Post exploitation enumeration for impact demonstration
- Collection of screenshots, terminal evidence, and structured notes
- Remediation guidance for validated findings

## Out of Scope
- Any live system outside the isolated lab
- Denial of service beyond proof of concept
- Disk wiping, destructive payloads, or service sabotage
- Persistence left in place after demonstration
- Attacks against the host machine, router, or internet connected assets
- Social engineering, phishing, or credential theft outside the lab context

## Rules of Engagement
- All testing will be performed from the designated Kali Linux attacker host
- The testing window is unrestricted because this is a private lab
- Only the approved target system is to be scanned or exploited
- Evidence will be collected for all major actions and findings
- Successful exploitation will be demonstrated only to the extent needed to prove impact
- Persistence techniques may be documented or briefly demonstrated, but no backdoor or unauthorized access mechanism will be left active
- Any unstable exploit that risks crashing the target will be used carefully and only when necessary for validation

## Assessment Objectives
- Identify exposed services and attack surface on the target
- Discover and validate vulnerabilities affecting the target
- Demonstrate realistic attack paths through selected exploitation
- Establish technical and business impact of successful compromise
- Produce a professional VAPT report with evidence, CVSS scoring, and remediation guidance

## Assessment Assumptions
- Initial assessment begins from a black box position with no trusted prior knowledge of the target
- The engagement may transition into grey box style validation during exploitation and post exploitation to maximize learning and evidence quality
- The target is intentionally vulnerable and exists solely for controlled assessment
- Findings are interpreted as if the target were a corporate internal asset for business impact narrative purposes

## Methodology Alignment
This project follows a PTES inspired workflow and incorporates OWASP style web testing where applicable:
1. Pre-engagement and scoping
2. Reconnaissance
3. Enumeration
4. Vulnerability discovery
5. Exploitation
6. Post exploitation
7. Reporting and remediation

## Legal and Ethical Notice
This project was performed in a controlled local lab using intentionally vulnerable software. No real world systems were targeted. The techniques documented here must not be used against unauthorized systems.
