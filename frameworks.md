## 1. ASD Essential Eight

* **What it is:** A prioritized baseline of eight cyber mitigation strategies from the **Australian Signals Directorate (ASD)** aimed at preventing intrusions, limiting attacker impact, and maintaining availability.
* **The 8 Strategies:**
1. Application control
2. Patch applications
3. Configure Microsoft Office macro settings
4. User application hardening
5. Restrict administrative privileges
6. Patch operating systems
7. Multi-factor authentication (MFA)
8. Regular backups


* **Maturity Model (ML0–ML3):** Four levels (ML0 to ML3) tied to attacker tradecraft. Overall maturity is set by your **lowest-scoring strategy** (the weakest link).
* **Context:** Widely used across Australian government and enterprise security baselines; note that ASD also introduced **ASD Essentials** guidance in October 2026 alongside existing Essential Eight maturity practices.

---

## 2. CIS Controls v8 / v8.1 (CIS 18)

* **What it is:** **18 prioritized security controls** (broken down into actionable Safeguards) maintained by the **Center for Internet Security (CIS)**, designed around data-driven attacker behavior ("offense informs defense").
* **Implementation Groups (IG1–IG3):** Scales adoption by organizational size, resource availability, and risk profile:
* **IG1:** Essential cyber hygiene for smaller or resource-constrained organizations.
* **IG2:** Moderate risk and IT complexity.
* **IG3:** Higher risk, specialized environments, or greater maturity.


* **Key Themes:** Asset inventory (enterprise and software assets), data protection, secure configuration, account/access management, vulnerability management, logging/monitoring, malware defenses, network defense, and incident response/recovery.
* **Version Note:** **CIS Controls v8.1** refines v8 and aligns mappings with **NIST CSF 2.0**.

---

## 3. NIST (CSF 2.0 & Related Frameworks)

* **What it is:** Cybersecurity standards and frameworks from the **National Institute of Standards and Technology (NIST)**. Most commonly referenced via the **NIST Cybersecurity Framework (CSF)**—now at **CSF 2.0**—and **NIST SP 800-53** (detailed security and privacy controls).
* **CSF 2.0 Core Functions:**
* **Govern (GV):** Organizational context, risk strategy, roles, and oversight (added as a top-level function in CSF 2.0).
* **Identify (ID):** Asset management, risk assessment, and improvement.
* **Protect (PR):** Identity/access, awareness/training, data security, platform security, and resilience.
* **Detect (DE):** Continuous monitoring and adverse event analysis.
* **Respond (RS):** Incident management, analysis, mitigation, and reporting.
* **Recover (RC):** Incident recovery plan execution and communication.


* **How it's used:** Flexible, risk-based outcome framework that maps easily to other standards and regulations rather than prescribing a single rigid checklist.

---

## 4. ISO/IEC 27001

* **What it is:** The leading international standard for establishing, implementing, maintaining, and continually improving an **Information Security Management System (ISMS)**, published by ISO and IEC.
* **Core Pillars:**
* **Management System (Clauses 4–10):** Leadership commitment, risk assessment and treatment, scope, internal audits, management review, and continual improvement.
* **Annex A Controls:** Reference security controls (organized across organizational, people, physical, and technological themes in **ISO/IEC 27001:2022**) selected based on your Statement of Applicability (SoA) and risk treatment.


* **Certification:** Unlike the others, ISO/IEC 27001 is commonly audited and **certified** by accredited third-party certification bodies to prove compliance to clients, partners, and regulators.

---

## Quick Comparison

| Framework | Primary Focus | Structure | Certification / Assessment |
| --- | --- | --- | --- |
| **ASD Essential Eight** | Tactical intrusion & ransomware mitigation | 8 strategies across Maturity Levels 0–3 | Self-assessment or independent assessment (no official ISO-style badge) |
| **CIS Controls (v8 / v8.1)** | Actionable technical & operational safeguards | 18 controls, Safeguards, and IG1–IG3 tiers | Self-assessment / maturity scoring; widely mapped |
| **NIST (CSF 2.0 / 800-53)** | Risk-based governance & security outcomes | 6 CSF functions (Govern to Recover) + deep control catalogs | Assessment / conformance against profiles (not a single global cert) |
| **ISO/IEC 27001** | Formal ISMS & risk management lifecycle | Clauses 4–10 + Annex A risk-driven controls | Accredited third-party audit & certification |

