# Security Policy
**Procyberian Systems Distribution (PSD)**

Security and transparency are foundational pillars of PSD. Because we serve both open-source communities and enterprise ecosystems, we treat every vulnerability report with urgency, rigor, and complete accountability.

---

## 1. Reporting a Vulnerability
**Do NOT open public GitHub/Forgejo issues, mailing list threads, or chat messages for undisclosed security vulnerabilities.**

Please report all security issues, infrastructure exposures, or supply-chain concerns directly to our security response team:

* **Security Contact Email:** `abuse@qbnetworks.xyz`
* **Official GPG Key ID:** `0xA45FAA3685170E38`
* **Encryption:** Strongly recommended for all reports (see PGP Key Structure below).
* **Required Details:**
  * Affected package, subsystem, or infrastructure endpoint.
  * Step-by-step reproduction instructions or proof-of-concept (PoC) exploit code.
  * Potential impact assessment (privilege escalation, RCE, dependency poisoning, etc.).

---

## 2. PGP Key Structure & Verification
To ensure end-to-end confidentiality and cryptographic authenticity, PSD utilizes a compartmentalized OpenPGP key hierarchy anchored to our official key:

* **Primary GPG Key ID:** `0xA45FAA3685170E38`
* **Offline Primary Certification Key (`[C]`):** Kept strictly air-gapped; used solely to certify and revoke operational subkeys.
* **Security Response Encryption Subkey (`[E]`):** Dedicated subkey bound to `abuse@qbnetworks.xyz` under `0xA45FAA3685170E38` for receiving encrypted vulnerability reports.
* **Security Advisory Signing Subkey (`[S]`):** Used exclusively to sign official PSD Security Advisories (PSDSA) and emergency patch releases.

Always verify the full fingerprint of key `0xA45FAA3685170E38` via our official repository (`keys/psd-security.asc`) or keyservers before transmitting sensitive exploit material:

```bash
gpg --keyserver hkps://keys.openpgp.org --recv-keys 0xA45FAA3685170E38
gpg --fingerprint 0xA45FAA3685170E38
```

---

## 3. Response & Disclosure Timeline (SLA)
Upon receiving a report at `abuse@qbnetworks.xyz`, PSD commits to the following transparent response schedule:

| Phase | Target Timeline | Action Taken |
| :--- | :--- | :--- |
| **Acknowledgment** | Within **24 hours** | Confirm receipt of the report and assign a tracking identifier. |
| **Triage & Reproduction** | Within **72 hours** | Validate the vulnerability, determine affected versions (`free` / `non-free`), and assess severity (CVSS). |
| **Patch Development** | **3 – 14 days** | Develop, cryptographically sign, and test the fix in an isolated GCC build environment. |
| **Coordinated Disclosure** | Upon patch release | Publish the signed package update and release a public PSD Security Advisory crediting the reporter (unless anonymity is requested). |

---

## 4. Scope & Safe Harbor
* **In Scope:** PSD core system packages, package manager tooling, build/CI infrastructure, official mirrors, and `qbnetworks.xyz` services.
* **Safe Harbor:** Good-faith security research and testing conducted without disrupting public availability or compromising user data will not face legal action from PSD. We welcome collaboration from independent researchers and red teams worldwide.
