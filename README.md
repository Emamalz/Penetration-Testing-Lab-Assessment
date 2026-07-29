<<<<<<< HEAD
# Penetration Testing Lab Assessment

![Cyber Security](https://img.shields.io/badge/domain-cybersecurity-blue)
![Testing](https://img.shields.io/badge/type-penetration%20testing-red)
![Environment](https://img.shields.io/badge/environment-authorised%20lab-green)

## Overview

This repository documents an authorised penetration testing assessment
completed within an isolated cybersecurity laboratory environment.

The project demonstrates a structured penetration testing methodology,
including reconnaissance, enumeration, vulnerability assessment,
controlled exploitation, impact analysis, and security recommendations.

The assessment was completed as part of the 6COSC019W Cyber Security
module and focused on evaluating deliberately vulnerable systems through
practical laboratory activities.

> **Ethical use:** All activities were performed in an isolated and
> authorised educational environment. The techniques documented here
> must not be used against systems without explicit permission.

## Objectives

The objectives of this project were to:

- Identify exposed information through reconnaissance.
- Discover active hosts, running services, and potential attack surfaces.
- Analyse network and web application vulnerabilities.
- Demonstrate security weaknesses through controlled testing.
- Evaluate the potential impact of identified vulnerabilities.
- Recommend mitigations to improve security.

## Testing Environment

The assessment used an isolated virtual laboratory consisting of:

- Kali Linux attacker machine
- OWASP Vulnerable Machine
- Windows victim machine
- Damn Vulnerable Web Application (DVWA)
- WebGoat
- Security Shepherd

## Methodology

The penetration testing process followed these phases:

1. Information gathering
2. Passive and active reconnaissance
3. Network scanning and enumeration
4. Vulnerability analysis
5. Controlled exploitation
6. Risk evaluation
7. Remediation recommendations

## Security Testing Areas

### 1. Reconnaissance

Activities included:

- DNS enumeration
- Domain analysis
- `robots.txt` analysis
- Directory discovery

DNS enumeration revealed infrastructure information such as server
addresses, name servers, mail servers, and subdomains. This demonstrated
how publicly available information can increase an organisation's attack
surface.

#### DNS enumeration

![DNS enumeration](assets/screenshots/reconnaissance/01-dns-enumeration.png)

*DNS enumeration used to identify infrastructure and subdomain information.*

#### robots.txt analysis

![robots.txt discovery](assets/screenshots/reconnaissance/02-robots-txt-discovery.png)

*The publicly accessible robots.txt file disclosed additional application paths.*

---

### 2. Network Enumeration

Testing included:

- Host discovery using Nmap
- TCP SYN scanning
- TCP Connect scanning
- UDP scanning
- Service enumeration
- SMB and SSH analysis

The assessment identified services including SSH, HTTP, HTTPS, SMB, IMAP,
and additional web services running on the vulnerable machine.

#### Host discovery

![Nmap host discovery](assets/screenshots/enumeration/03-nmap-host-discovery.png)

*Nmap host discovery identified active systems within the isolated network.*

#### TCP port scanning

![Nmap TCP port scanning](assets/screenshots/enumeration/04-nmap-tcp-port-scanning.png)

*TCP SYN and TCP Connect scans were used to identify exposed services.*

#### SMB enumeration

![SMB enum4linux enumeration](assets/screenshots/enumeration/05-smb-enum4linux.png)

*enum4linux revealed workgroup, NetBIOS, username, and null-session information.*

---

### 3. Exploitation Testing

Controlled exploitation activities included:

- SSH authentication testing
- Service exploitation using Metasploit
- Man-in-the-middle traffic analysis
- Session security testing
- Privilege-impact validation

#### Unencrypted HTTP traffic

![Wireshark MITM capture](assets/screenshots/exploitation/06-wireshark-mitm-capture.png)

*Wireshark demonstrated how credentials transmitted through unencrypted HTTP
could be intercepted during an authorised man-in-the-middle simulation.*

#### SSH session obtained through Metasploit

![Metasploit SSH session](assets/screenshots/exploitation/07-metasploit-ssh-session.png)

*Metasploit validated weak SSH authentication and opened a controlled shell
session on the vulnerable machine.*

#### Tomcat Manager exploitation

![Tomcat Manager exploitation](assets/screenshots/exploitation/08-tomcat-manager-exploitation.png)

*The Tomcat Manager assessment demonstrated the impact of weak credentials
and insecure service configuration.*

---

### 4. Web Application Security

The assessment analysed:

- SQL injection
- Cross-Site Scripting (XSS)
- Remote File Inclusion
- Cross-Site Request Forgery
- OS command injection

#### SQL injection identification

![DVWA SQL injection](assets/screenshots/web-security/09-sql-injection-dvwa.png)

*SQL injection caused DVWA to return multiple unintended database records.*

#### Database information extraction

![SQL password hash extraction](assets/screenshots/web-security/10-sql-password-hash-extraction.png)

*Further SQL injection testing demonstrated access to usernames and stored
password hashes.*

#### Reflected Cross-Site Scripting

![Reflected XSS vulnerability](assets/screenshots/web-security/11-xss-vulnerability.png)

*Security Shepherd executed untrusted input as JavaScript, confirming a
reflected XSS vulnerability.*

---

### 5. Password and Cryptographic Security

Testing included:

- Brute-force attacks
- Dictionary attacks
- Password hash identification
- Offline password cracking

The project demonstrated why weak passwords and fast, outdated hashing
algorithms provide insufficient protection against offline attacks.

#### Password hash cracking

![Password hash cracking](assets/screenshots/password-security/12-password-hash-cracking.png)

*John the Ripper demonstrated the weakness of simple passwords protected by
an unsuitable hashing configuration.*

---

### 6. Social Engineering

The assessment also examined human-layer weaknesses through a controlled
credential-harvesting simulation.

#### Credential capture analysis

![Social engineering credential capture](assets/screenshots/social-engineering/13-social-engineering-credential-capture.png)

*Wireshark was used to inspect HTTP traffic submitted during an authorised
cloned-login-page simulation.*

## Tools Used

- Kali Linux
- Nmap
- DirBuster
- enum4linux
- Metasploit Framework
- Wireshark
- Ettercap
- Hydra
- John the Ripper
- DVWA
- WebGoat
- Security Shepherd
- Social-Engineer Toolkit

## Key Findings

| Finding | Potential impact |
|---|---|
| Information disclosure | Increased attack surface |
| Exposed network services | Additional entry points |
| Weak authentication | Unauthorised system access |
| Unencrypted HTTP traffic | Credential and session exposure |
| SQL injection | Database information disclosure |
| Cross-Site Scripting | Execution of untrusted client-side code |
| Weak password protection | Offline password compromise |
| Social engineering susceptibility | User credential compromise |

## Recommendations

Recommended security improvements include:

- Enforce HTTPS across all web applications.
- Use secure session-cookie attributes.
- Apply parameterised SQL queries.
- Validate and encode untrusted input.
- Disable unnecessary services and close unused ports.
- Restrict administrative services through network segmentation.
- Disable anonymous SMB access and null sessions.
- Use Argon2id, bcrypt, or PBKDF2 for password storage.
- Apply multi-factor authentication and rate limiting.
- Provide security-awareness and phishing-resistance training.

## Repository Structure

```text
.
├── README.md
├── DISCLAIMER.md
├── SECURITY.md
├── assets/
│   └── screenshots/
│       ├── reconnaissance/
│       ├── enumeration/
│       ├── exploitation/
│       ├── web-security/
│       ├── password-security/
│       └── social-engineering/
├── docs/
└── report/
=======
# Penetration-Testing-Lab-Assessment
An authorised penetration testing lab project covering reconnaissance, enumeration, controlled exploitation, web application vulnerabilities, password security, and remediation.
>>>>>>> 09c9681657ae83bcd3af8e0b68e90c3f8ff14f5e
