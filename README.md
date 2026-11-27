# Week4--Web-Application-Penetration-Testing
Black-Box Web Application penetration testing assessment environment : NETWORKWALKS Cybersecurity Internship Batch : B084  

# Week 4 | Web Application Penetration Testing

**Mediroza Hospital – Security Assessment**  
Networkwalks Cybersecurity Internship | Batch B084

## Project Overview
This repository documents my Week 4 practical web application penetration-testing assessment, focusing on reconnaissance, vulnerability identification, authentication, access control, and document security.

The assessment followed a structured security-testing methodology, including enumeration, vulnerability analysis, evidence review, and remediation recommendations.

**Public Repository Notice:** Sensitive information, patient records, credentials, and confidential evidence have been excluded.

## Objectives
- Perform domain, DNS, and web reconnaissance.
- Identify exposed application resources.
- Assess authentication and access controls.
- Investigate potential SQL injection vulnerabilities.
- Analyze PDF encryption and metadata security.
- Document security findings and remediation measures.

## Activities Performed

**1. Reconnaissance & Enumeration**
- WHOIS and DNS enumeration.
- HTTP header and technology inspection.
- Port and service discovery using Nmap.
- Directory and resource exposure review.

**2. Web Application Security**
- Authentication and username-enumeration testing.
- SQL injection investigation.
- Access-control assessment.
- Database backup exposure review.

**3. Document Security**
- PDF encryption and permissions analysis.
- Offline password-strength assessment.
- PDF metadata inspection.

## Tools & Technologies
- Kali Linux
- WHOIS, Dig, DNSRecon
- WhatWeb, cURL, Wget
- Nmap, Nessus
- Burp Suite
- Firefox Developer Tools
- John the Ripper
- pdf2john, qpdf
- ExifTool

## Findings Summary
A total of **6 security findings** were documented:

| Severity | Findings |
|---|---:|
| 🔴 Critical | 1 |
| 🟠 High | 2 |
| 🟡 Medium | 1 |
| 🔵 Low | 2 |
| **Total** | **6** |

## Remediation Recommendations
- Implement parameterized SQL queries.
- Enforce server-side access controls.
- Secure database backups.
- Strengthen authentication mechanisms.
- Apply appropriate PDF encryption policies.
- Remove sensitive document metadata.
- Disable unnecessary directory indexing and services.
- Improve security monitoring and logging.

## Learning Outcomes
Gained practical experience in web application reconnaissance, vulnerability assessment, authentication testing, document security analysis, and security reporting.

**Disclaimer:** Conducted as an authorized educational exercise within the defined internship scope.
