# Hi, I'm Brayden 👋

`Application Security @ American Express` · `Independent Security Researcher` · `Speaker` · `Atlanta → London`

I work on the Application Security Team at American Express. In my own time I find and report vulnerabilities in open-source software through coordinated disclosure, and I teach others how I do it. Nine CVEs credit me as reporter, two of them shared with researchers who found the same issue independently. I write up the technical details on my [blog](https://builtbybrayden.github.io).

---

## 🔍 Independent Security Research

### Snipe-IT (Grokability) · fixed by the maintainer in 8.5.0–8.7.0

- **CVE-2026-55516**: cross-tenant data exposure in multi-company mode. A missing ownership check on maintenance records let a user in one company attach or re-point records onto another company's equipment. CVSS 7.7 (High). *Co-reported: 5h1kh4r found it independently and we are both credited.*
  - 📝 [Write-up](https://builtbybrayden.github.io/blog/snipeit-maintenance-cross-tenant/) · [Advisory (GHSA-575r-357h-fhch)](https://github.com/grokability/snipe-it/security/advisories/GHSA-575r-357h-fhch)

- **CVE-2026-86765**: checkout authorisation bypass through the asset update endpoint. A role with asset-edit rights but checkout explicitly denied could still check out equipment through a different endpoint from the one that was gated. CVSS 6.5 (Medium). *Co-reported: nullbenny found it independently and we are both credited.*
  - 📝 [Write-up](https://builtbybrayden.github.io/blog/snipeit-asset-update-checkout-bypass/) · [Advisory (GHSA-6g2g-83pc-6365)](https://github.com/grokability/snipe-it/security/advisories/GHSA-6g2g-83pc-6365)

- **CVE-2026-116201**: SAML single sign-on assertion replay. A non-atomic nonce check with no database uniqueness constraint let one captured assertion be replayed into several concurrent sessions, so revoking one session left the others alive. Medium (maintainer advisory).
  - 📝 [Write-up](https://builtbybrayden.github.io/blog/snipeit-saml-assertion-replay/) · [Advisory (GHSA-w49g-f2jc-qxhg)](https://github.com/grokability/snipe-it/security/advisories/GHSA-w49g-f2jc-qxhg)

- **CVE-2026-116200**: LDAP StartTLS downgrade to cleartext. The login code never checked whether the StartTLS upgrade succeeded, so a failed or stripped handshake sent the directory service account's and users' passwords in cleartext while login still looked normal. Medium (maintainer advisory).
  - 📝 [Write-up](https://builtbybrayden.github.io/blog/snipeit-ldap-starttls-downgrade/) · [Advisory (GHSA-wx48-r3qh-jvh5)](https://github.com/grokability/snipe-it/security/advisories/GHSA-wx48-r3qh-jvh5)

- **CVE-2026-116199**: Google SSO accepted deactivated users. The active-account check ran on every login path except Google sign-in, so a deactivated user whose Google identity was still live could log back in with their original permissions. Medium (maintainer advisory).
  - 📝 [Write-up](https://builtbybrayden.github.io/blog/snipeit-google-sso-deactivated-user/) · [Advisory (GHSA-xf36-wx48-5rqp)](https://github.com/grokability/snipe-it/security/advisories/GHSA-xf36-wx48-5rqp)

- **CVE-2026-116198**: plaintext written to encrypted custom fields. One asset-creation API path skipped encryption but still wrote the value when the caller lacked the encrypted-fields permission, storing plaintext in a column marked as encrypted. Low (maintainer advisory).
  - 📝 [Write-up](https://builtbybrayden.github.io/blog/snipeit-encrypted-field-plaintext-write/) · [Advisory (GHSA-jh4g-98fm-jcqc)](https://github.com/grokability/snipe-it/security/advisories/GHSA-jh4g-98fm-jcqc)

- **GHSA-5hmv-jc73-vf84** (no CVE): `created_by` mass assignment, affecting audit-trail integrity. Low.

### PrivateGPT (Zylon) · published through VulDB; no vendor fix yet

- **CVE-2026-138434**: API authentication disabled by default. The shipped config turns auth off, which swaps the real check for a stub that approves every request, and the launcher binds to all interfaces, so anyone who can reach the port can list, read, poison or delete the private document collection. CVSS 7.3 (High).
  - 📝 [Write-up](https://builtbybrayden.github.io/blog/privategpt-062-unauthenticated-by-default/#pgpt-004-authentication-is-off-and-the-server-is-listening) · [VulDB (VDB-445258)](https://vuldb.com/vuln/445258)

- **CVE-2026-138433**: unbounded result count on chunk search. The `limit` and `prev_next_chunks` parameters on `/v1/chunks` have no upper bound, so one request can force an arbitrarily expensive vector search. CVSS 5.3 (Medium).
  - 📝 [Write-up](https://builtbybrayden.github.io/blog/privategpt-062-unauthenticated-by-default/#pgpt-002-ask-for-two-billion-results) · [VulDB (VDB-445257)](https://vuldb.com/vuln/445257)

- **CVE-2026-138432**: no size limit on document ingest. The ingest endpoints read the whole upload into memory, write it to disk and embed it without checking its size, so memory, disk and compute grow with whatever the client sends. CVSS 5.3 (Medium).
  - 📝 [Write-up](https://builtbybrayden.github.io/blog/privategpt-062-unauthenticated-by-default/#pgpt-001-no-limit-on-how-much-you-can-upload) · [VulDB (VDB-445256)](https://vuldb.com/vuln/445256)

**How I work:** every finding is reproduced in an isolated lab before I report it privately. The Snipe-IT maintainer confirmed and fixed every finding above. For PrivateGPT, I reported four findings to Zylon on 28 April 2026 under a 90-day window. Zylon's founder acknowledged the report on 30 July and enabled private security reporting, and I filed GitHub advisories in August. After further follow-ups went unanswered and no fix had shipped, I published code-level mitigations on 30 October and requested CVEs through VulDB.

---

## 🎤 Speaking

- **OWASP Atlanta**, 19 November 2026: *We're Gonna Need a Bigger Lab: AI-Assisted CVE Hunting from Repo to Real World* (invited talk, with Phil Brass). I covered the open-source side: choosing projects to review, getting oriented in an unfamiliar codebase, and verifying a suspected bug before reporting it.
  - 📺 [Recording (OWASP Atlanta)](https://youtu.be/DKBy_4lIrzo) · [Event page](https://owasp.org/meetings/6250f494-18cd-4ad5-80e2-e749c3aece4e)
- **BSides Atlanta**, 3 October 2026: *ChatCVE: How I Used AI to Compress Years of Cybersecurity Learning Into Weeks* (selected through the call for papers).
  - 📺 [Recording](https://youtu.be/W418eMw0w9s) · [Programme entry](https://pretalx.com/bsidesatl-2026/talk/CJZT8S/)

---

## 🛠️ Projects

- **[threat-feed](https://github.com/builtbybrayden/threat-feed)**: a personal prototype that collects and scores vulnerability intelligence, indexes CVE references in public Nuclei templates and surfaces candidates for manual review.
- **Self-hosted DevSecOps pipeline (personal lab)**: GitHub Actions on a self-hosted runner runs SAST (Semgrep) and SCA (OWASP Dependency-Check) on every push and pull request. An event-driven ingestion service imports the findings into DefectDojo, tagged by product and scan type.
- **CVE-hunting labs**: practice environments for fingerprinting real-world software and matching it against known CVEs with Nuclei, plus work against intentionally vulnerable applications.

---

## 🎓 Certifications

**Application & web security**
- Burp Suite Certified Practitioner (BSCP), PortSwigger, Apr 2026
- Certified Web Exploitation Specialist (CWES), Hack The Box, Feb 2026
- Practical Web Pentest Associate, TCM Security, Apr 2024

**Offensive security & analysis**
- Certified Penetration Testing Specialist (CPTS), Hack The Box, Oct 2026
- CompTIA PenTest+, Dec 2025
- CompTIA CySA+, Nov 2025
- CompTIA Advanced Security Practitioner (CASP+ / SecurityX), Dec 2025

**Security management & governance**
- Certified Information Security Manager (CISM), ISACA, Dec 2025
- Certified in Cybersecurity (CC), ISC2, Nov 2025

**IT service management**
- ITIL 4 Leader: Digital & IT Strategy, Nov 2025
- ITIL Foundation, Jan 2024

**Education:** M.S. Cybersecurity and Information Assurance, Western Governors University (Dec 2025) · B.S. University Studies, Texas A&M University (Dec 2022)

---

## 💻 Technologies & Tools

**AppSec / security:** `Burp Suite` · `Semgrep` · `OWASP Dependency-Check` · `Nuclei` · `DefectDojo` · `SIEM` · `EDR`

**Languages:** `Python` · `PowerShell` · `SQL` · `Java`

**DevOps & cloud:** `Docker` · `GitHub Actions` · `Azure` · `Microsoft 365` · `Windows Server`

**IT & identity:** `Active Directory` · `Firewalls` · `Ticketing systems (Freshservice / ServiceNow)`

---

## 🎯 What's next

- 🇬🇧 Moving to London and pursuing application security and detection engineering roles, especially on teams that own customer-facing applications in financial services and other regulated sectors
- 🔍 Continuing independent vulnerability research and coordinated disclosure
- 🎤 Joining OWASP London chapter meetings and preparing a BSides London proposal: a walkthrough of a public vulnerability assessment, with a checklist attendees can take back to their teams
- 📚 Studying for OSCP and CISSP

---

## 🤝 Connect

- 📝 Blog: https://builtbybrayden.github.io
- 🌐 Website: https://builtbybrayden.com
- 💼 LinkedIn: https://www.linkedin.com/in/builtbybrayden
- 📺 YouTube: https://www.youtube.com/@builtbybrayden1
- ✉️ Email: brayden@builtbybrayden.com
