<h1 align="center">Othmane Mrichcha</h1>
<p align="center">Offensive Security | Red Team | Penetration Testing</p>

<p align="center">
  <a href="https://www.linkedin.com/in/othmane-mrichcha/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://app.hackthebox.com/users/3272941"><img src="https://img.shields.io/badge/Hack%20The%20Box-9FEF00?style=flat-square&logo=hackthebox&logoColor=black" alt="Hack The Box"></a>
  <a href="https://github.com/othmanemr-c"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="mailto:othmane.mr.pro@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

## About

I work on the offensive side of security, with a focus on Active Directory, Microsoft cloud and hybrid identity, and web application testing. Most of my time goes into internal assessments and adversary emulation: mapping how an environment is actually put together, finding the paths that matter, and writing up findings that a defender can act on.

I also spend a fair amount of time on the other half of the problem. Reverse engineering and detection engineering keep me honest about what tooling really leaves behind, and they make the recommendations at the end of a report a lot more concrete.

Always happy to talk shop, compare notes on a technique, or look at something together.

## Certification

**CRTP** (Certified Red Team Professional), Altered Security

## Areas of Focus

### Active Directory and Windows Environments

Enumeration and attack path analysis, Kerberos abuse (Kerberoasting, AS-REP roasting, delegation, ticket forging), ACL and object permission abuse, AD CS certificate template misconfigurations, credential access and lateral movement, trust and forest boundary attacks, domain and enterprise admin escalation paths.

### Azure, Entra ID and Hybrid Identity

Entra ID tenant reconnaissance and enumeration, token and refresh token abuse, device code and illicit consent phishing flows, application and service principal permission abuse, Microsoft Graph API based access, Conditional Access review and bypass analysis, hybrid join and sync account attack paths, Azure RBAC escalation, and the seams between on-premises AD and the tenant where most real findings live.

### Web Application Security

Testing aligned with the OWASP Top 10 and the OWASP Testing Guide: broken access control and IDOR, authentication and session handling, injection, SSRF, deserialization, file upload and path traversal, and business logic flaws.

On the identity side, OAuth 2.0 and OpenID Connect implementation review: redirect URI validation, state and PKCE handling, implicit and hybrid flow weaknesses, scope and consent abuse, token leakage and validation errors, JWT signature and claim handling, and SSO and federation misconfigurations.

### Reverse Engineering and Detection Engineering

Static and dynamic analysis of Windows binaries, signature isolation and evasion research, and understanding how AV and EDR actually make decisions. On the defensive side, writing YARA and Sigma rules, memory forensics, and working with CTI platforms to turn adversary behaviour into detection content.

### Network Pivoting and Post-Exploitation

Tunnelling and proxying through segmented networks, SOCKS and port forwarding over SSH and purpose built tooling, situational awareness and persistence in restricted environments.

## Tooling

**Active Directory**
Impacket, BloodHound, SharpHound, Rubeus, Certify, NetExec, Mimikatz

**Cloud and Identity**
AADInternals, ROADtools, AzureHound, TokenTacticsV2, GraphRunner

**Web**
Burp Suite, ffuf, Nuclei, SQLMap

**Pivoting**
Chisel, Ligolo-ng, sshuttle, proxychains

**Reverse Engineering**
Ghidra, x64dbg, radare2, GDB with pwndbg

**Detection and CTI**
YARA, Sigma, Volatility 3, OpenCTI, MISP

## Projects

**[sigcheck](https://github.com/othmanemr-c/sigcheck)**
A Go based tool that isolates the exact bytes Windows Defender flags in a binary. Built as a faster, more capable alternative to DefenderCheck for signature level evasion research.

**GraphHound** (in progress)
A BloodHound CE OpenGraph collector for Microsoft 365 workloads, built on Microsoft Graph. The goal is to bring Exchange, SharePoint, Teams and application permission relationships into the same attack path graph as the rest of the tenant.

## CTF

8th place, INPT CTF
Top 10, Cyberdune CTF

## Contact

Open to collaboration on offensive security research, detection engineering, and tooling. Reach me on [LinkedIn](https://www.linkedin.com/in/othmane-mrichcha/) or at [othmane.mr.pro@gmail.com](mailto:othmane.mr.pro@gmail.com).
