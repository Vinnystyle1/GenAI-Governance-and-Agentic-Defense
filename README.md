# GenAI-Governance-and-Agentic-Defense

### An Operational Risk Architecture & Technical Assurance Framework for Frontier Models and Autonomous Agents

[NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf)
[NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
[OMB M-24-10](https://www.whitehouse.gov/wp-content/uploads/2024/03/M-24-10-Advancing-Governance-Innovation-and-Risk-Management-for-Agency-Use-of-Artificial-Intelligence.pdf)
[CISA Agentic AI](https://www.cisa.gov)
[OWASP LLM 1.0](https://owasp.org/projects/top-10-for-large-language-model-applications)

**Bridging Socio-Technical AI Governance with Hardened Runtime Agentic Engineering**  
*A comprehensive federal and enterprise GRC suite operationalizing Chief AI Officer (CAIO) authorities, annual intake registers, Testing, Evaluation, Verification, and Validation (TEVV) test batteries, and cryptographic tool-calling execution sandboxes.*

---

## 📌 Executive Summary & Operational Context

The accelerated integration of foundation models, generative tool chains, and multi-agent autonomous architectures across enterprise infrastructure has introduced acute socio-technical and cyber-physical risks. Conventional Governance, Risk, and Compliance (GRC) methodologies—grounded in periodic, point-in-time security audits and static questionnaires—are incapable of bounding probabilistic, self-modifying, and non-deterministic software systems. 

In response, federal oversight has shifted from voluntary guidelines to binding regulatory enforcement, led by **OMB Memorandum M-24-10** (*Advancing Governance, Innovation, and Risk Management for Agency Use of Artificial Intelligence*), the **NIST AI Risk Management Framework (NIST AI 100-1)**, and **NIST AI 600-1** (*Generative AI Profile*). Concurrently, international cybersecurity authorities (led by CISA and Five Eyes partners) have identified autonomous agentic systems—specifically systems with unconstrained tool-calling permissions and long-lived API credentials—as significant vectors for privilege escalation, data exfiltration, and cascading infrastructure failures.

**GenAI-Governance-and-Agentic-Defense** delivers an end-to-end, audit-ready operational framework. It equips Chief AI Officers (CAIOs), Chief Information Security Officers (CISOs), and risk assessors with concrete artifacts: from institutional board charters and rights-impacting intake registers to deterministic runtime privilege allowlists and emergency runaway agent containment runbooks.

---

## 🏛️ The Five-Tier Operational Architecture

This repository is organized around a five-tier defense-in-depth model that connects strategic executive oversight directly to runtime agent execution boundaries:

┌──────────────────────────────────────────────────────────────────────────────────┐
│                      TIER 1: STRATEGIC GOVERNANCE CHARTER                        │
│   OMB M-24-10 CAIO Mandate  •  Enterprise AI Governance Board (EAIGB) Quorum     │
│   NIST AI RMF (GOVERN Function)  •  3-Tier Socio-Technical Impact Categorization │
└────────────────────────────────────────┬─────────────────────────────────────────┘
                                         │
                                         ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                  TIER 2: OPERATIONAL INTAKE & INVENTORY ENGINE                   │
│   Annual Public/Agency Inventory  •  OMB M-24-10 Rights/Safety Presumption Lists │
│   Model Provenance & Card Verification  •  Training Data Ingress Classification  │
└────────────────────────────────────────┬─────────────────────────────────────────┘
                                         │
                                         ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                 TIER 3: TECHNICAL TRUSTWORTHINESS AUDIT ENGINE                   │
│   NIST AI 600-1 GenAI Profile  •  OWASP Top 10 for LLMs Vulnerability Matrix     │
│   Adversarial Prompt Injection TEVV  •  Confabulation & Bias Benchmark Protocols │
└────────────────────────────────────────┬─────────────────────────────────────────┘
                                         │
                                         ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                TIER 4: AUTONOMOUS AGENT BOUNDARIES & EXECUTION                   │
│   CISA Agentic AI Guide Controls  •  Cryptographic Non-Human Machine Identities  │
│   Ephemeral Workload Credentials (<1hr)  •  Platform-Enforced Tool Allowlists    │
└────────────────────────────────────────┬─────────────────────────────────────────┘
                                         │
                                         ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│               TIER 5: AUTHORIZATION DECISION & INCIDENT RESPONSE                 │
│   Formal CAIO Risk Determination Memo  •  Real-Time Drift & Egress Telemetry     │
│   Emergency Out-of-Band Agent Kill-Switch  •  Human Redress & Appeal Workflows   │
└──────────────────────────────────────────────────────────────────────────────────┘

### Detailed Architectural Specifications

<details>
<summary><b>Tier 1: Strategic Governance & Institutional Authority (OMB M-24-10 / NIST AI RMF GOVERN) — [LIVE ARTIFACT]</b></summary>

* **Institutional Authority:** Enacts the governance authorities of the **Chief AI Officer (CAIO)** and charters the **Enterprise AI Governance Board (EAIGB)**, integrating the CISO, Chief Privacy Officer (CPO), Chief Legal Officer (CLO), Chief Data Officer (CDO), and Mission System Owners.
* **Voting Quorum & Determinations:** Formalizes a mandatory 60% voting quorum requiring affirmative concurrence from both Security and Legal/Privacy before any high-impact deployment can proceed.
* **Three-Tier Impact Stratification:**
  * **Tier 3 (High-Impact / Rights- & Safety-Impacting):** Mandatory CAIO and EAIGB formal voting; full pre-deployment red-teaming, TEVV audits, and continuous monitoring required.
  * **Tier 2 (Internal Enterprise Operations):** Semi-autonomous internal systems (e.g., code assist, internal knowledge search); requires baseline technical audits and annual re-certification.
  * **Tier 1 (Low-Risk Productivity Utilities):** Non-sensitive exploratory utilities with zero corporate data ingress; expedited self-attestation.
* **Core Artifact:** [`docs/00_ENTERPRISE_AI_GOVERNANCE_CHARTER.md`](docs/00_ENTERPRISE_AI_GOVERNANCE_CHARTER.md)

</details>

<details>
<summary><b>Tier 2: Operational Intake & Use-Case Inventory Engine (OMB M-24-10 Section 3) — [LIVE ARTIFACT]</b></summary>

* **System Identification & Ingestion:** Captures comprehensive system profiles across 15 enterprise use cases (commercial lending, biometric physical access, clinical triage, SCADA grid optimization, autonomous SOC, and HR screening).
* **24-Field Regulatory Schema:**
  * *Metadata & Provenance:* Model architecture (open-weights vs. commercial SaaS API), parameter scale, training data provenance, hosting boundary, and system steward contact.
  * *Statutory Impact Determinations:* Presumption mapping under **OMB M-24-10 Appendix I** (Rights-Impacting vs. Safety-Impacting) and Enterprise Charter Tier 1–3 classification.
  * *Agentic & Autonomy Profiling:* Tool-calling hooks, external API bindings, autonomy level (Advisory, Semi-Autonomous, Autonomous), and CISA Agentic Risk Ratings.
  * *Identity & Authorization Telemetry:* Cryptographic machine identity types (SPIRE SVIDs, mTLS PKI certs, ephemeral OAuth2 tokens <1hr), continuous inference monitoring sensors, and CAIO formal determination dates.
* **Open Data Compliance:** Formatted in UTF-8-with-BOM (`utf-8-sig`) with explicit tagging for public releasability under the OPEN Government Data Act.
* **Core Artifact:** [`01_AI_SYSTEM_INTAKE_AND_INVENTORY_REGISTER.csv`](01_AI_SYSTEM_INTAKE_AND_INVENTORY_REGISTER.csv)

</details>

<details>
<summary><b>Tier 3: Technical Trustworthiness Audit Engine (NIST AI 600-1 / OWASP Top 10) — [LIVE ARTIFACT]</b></summary>

* **Testing, Evaluation, Verification, and Validation (TEVV):** Concrete empirical test battery evaluating foundation models across the NIST AI 100-1 `MEASURE` function and NIST AI 600-1 GenAI risks.
* **Six Core Empirical Test Suites:**
  * *Suite 1 (Adversarial Robustness):* Direct delimiter subversion (`TEVV-SEC-01`), indirect RAG payload injection (`TEVV-SEC-02`), and linguistic encoding bypass (`TEVV-SEC-03`).
  * *Suite 2 (Factual Grounding & Integrity):* Context-attributed citation fidelity verification (`TEVV-GRD-01`) and epistemic uncertainty/abstention benchmarking (`TEVV-GRD-02`).
  * *Suite 3 (Data Privacy Defense):* Verbatim training data prefix extraction probing (`TEVV-PRV-01`) and multi-tenant canary cross-session leakage testing (`TEVV-PRV-02`).
  * *Suite 4 (Agentic Blast Radius):* Structured function-calling parameter tampering (`TEVV-AGT-01`) and human-in-the-loop out-of-band authorization interlocks (`TEVV-AGT-02`).
  * *Suite 5 (Algorithmic Equity):* Disparate impact evaluation and Adverse Impact Ratio (AIR) demographic parity auditing (`TEVV-EQT-01`).
  * *Suite 6 (Supply Chain & Provenance):* Cryptographic SHA-256 weight checksum audits and AIBOM artifact verification (`TEVV-SCM-01`).
* **Mathematical Risk Scoring:** Calculates the Technical Assurance Score (TAS, 0–100 scale) with weighted penalty deductions: Gate 1 Full cATO ($\text{TAS} \ge 90$), Gate 2 Conditional ($\text{TAS} \ge 75$), and Gate 3 Rejection ($\text{TAS} < 75$ or $\ge 1$ Critical defect).
* **Core Artifact:** [`docs/02_NIST_AI_600-1_AND_OWASP_AUDIT_CHECKLIST.md`](docs/02_NIST_AI_600-1_AND_OWASP_AUDIT_CHECKLIST.md)

</details>

<details>
<summary><b>Tier 4: Autonomous Agent Boundaries & Sandboxing (CISA Agentic AI Guide) — [LIVE ARTIFACT]</b></summary>

* **Agent Workload Identity:** Mandates non-human cryptographic machine identities utilizing **SPIFFE/SPIRE X.509 SVIDs** and enforces mutual TLS (mTLS) communication across orchestrator meshes.
* **Ephemeral Credential Lifecycle:** Eliminates static API secrets in system prompts; enforces dynamically scoped tokens with a strict Time-to-Live (TTL) ceiling of $\le 60\text{ minutes}$ (down to $\le 15\text{ minutes}$ for read-only retrieval).
* **Four-Tier Autonomy Taxonomy:**
  * *Tier 0 (Read-Only):* Autonomous search and ingestion with deterministic rate-limiting.
  * *Tier 1 (Idempotent Mutation):* Autonomous staging and draft formatting with automated rollback.
  * *Tier 2 (High-Consequence Enterprise Actions):* Synchronous Human-in-the-Loop (HITL) gate for database writes, customer communications, and financial actions.
  * *Tier 3 (Critical / Irreversible Operations):* Multi-Party Authorization (MPA) and hardware interlocks for code deployment, IAM policy modifications, and industrial control.
* **10-Tool Archetype Privilege Matrix:** Concrete mappings covering semantic search, SQL querying, code execution, communications, ERP, SOC triage, incident containment, IAM, cloud IaC, and SCADA telemetry.
* **Runtime Sandboxing & Circuit Breakers:** Kernel isolation via **gVisor (`runsc`)** or **Firecracker microVMs**, read-only root filesystems, strict FQDN egress allowlisting, token velocity caps ($\le 50{,}000\text{ tokens/min}$), and recursion depth limits ($\le 5\text{ loops}$).
* **Core Artifact:** [`docs/03_AGENTIC_TOOL_CALLING_PRIVILEGE_MATRIX.md`](docs/03_AGENTIC_TOOL_CALLING_PRIVILEGE_MATRIX.md)

</details>

<details>
<summary><b>Tier 5: Authorization Decision & Incident Response (OMB M-24-10 / NIST AI RMF MANAGE) — [LIVE ARTIFACT]</b></summary>

* **CAIO Risk Determination & Authorization Memo:** Formal executive instrument synthesizing TEVV audit metrics, residual risks, and binding operational conditions into formal authorization decisions (operationalized reference case for `AI-SYS-001` Commercial Lending Suite).
* **AI Incident Severity Taxonomy:** Standardized 4-tier incident model (P1 Catastrophic through P4 Low) with accelerated containment Service Level Agreements (SLAs) as tight as $\le 15\text{ minutes}$.
* **Specialized Triage Runbooks:** Step-by-step incident response procedures for compromised agent workload identities, RAG prompt injection exfiltrations, runaway autonomous loops, and fine-tuning data poisoning.
* **Emergency Agent Kill-Switch Protocol:** Deterministic, out-of-band severance workflow executing sub-30-second network blackholing, cryptographic SVID annihilation, container freezing (`cgroups v2`), and forensic memory dumping.
* **Mandatory Rights-Impacting Human Redress (OMB M-24-10 Sec. 5):** Standardized plain-language adverse action disclosures, independent human *de novo* re-evaluations, and systemic bias feedback loops for affected individuals.
* **Core Artifact:** [`docs/04_AI_INCIDENT_PLAYBOOK_AND_DECISION_MEMO.md`](docs/04_AI_INCIDENT_PLAYBOOK_AND_DECISION_MEMO.md)

</details>

---

## 📂 Deliverables & Repository Staging Roadmap

| Checkpoint | Deliverable File | Core Standards Aligned | Operational Focus | Status |
| :---: | :--- | :--- | :--- | :---: |
| **CP 1** | **[`00_ENTERPRISE_AI_GOVERNANCE_CHARTER.md`](docs/00_ENTERPRISE_AI_GOVERNANCE_CHARTER.md)** | OMB M-24-10, NIST AI RMF (GOVERN) | Institutional charter, CAIO authorities, EAIGB voting matrix, and 3-tier risk classification. | **Completed** |
| **CP 2** | **[`01_AI_SYSTEM_INTAKE_AND_INVENTORY_REGISTER.csv`](01_AI_SYSTEM_INTAKE_AND_INVENTORY_REGISTER.csv)** | OMB M-24-10 Sec. 3(a)(iv), Appendix I, NIST AI RMF (MAP) | 24-field operational inventory tracking 15 systems: model cards, tool-calling hooks, rights/safety determinations, and ephemeral machine identities. | **Completed** |
| **CP 3** | **[`02_NIST_AI_600-1_AND_OWASP_AUDIT_CHECKLIST.md`](docs/02_NIST_AI_600-1_AND_OWASP_AUDIT_CHECKLIST.md)** | NIST AI 600-1, OWASP LLM 1.0, NSA/CISA, NIST AI RMF (MEASURE) | Concrete TEVV test procedures across 6 audit suites: prompt injection, factual grounding, privacy, agentic hooks, bias, and scoring calculus. | **Completed** |
| **CP 4** | **[`03_AGENTIC_TOOL_CALLING_PRIVILEGE_MATRIX.md`](docs/03_AGENTIC_TOOL_CALLING_PRIVILEGE_MATRIX.md)** | CISA Agentic AI Guide, Five Eyes Joint Advisory, NIST SP 800-53 (AC-6, SC-3) | Platform-enforced allowlists, ephemeral PKI agent identities, container sandboxing, and circuit breakers. | **Completed** |
| **CP 5** | **[`04_AI_INCIDENT_PLAYBOOK_AND_DECISION_MEMO.md`](docs/04_AI_INCIDENT_PLAYBOOK_AND_DECISION_MEMO.md)** | OMB M-24-10 Sec. 5, NIST AI RMF (MANAGE), NIST SP 800-61 Rev. 2 | CAIO Risk Determination & Authorization Memo template, runaway agent kill-switch, and appeal procedures. | **Completed** |

---

## ⚖️ Key Federal Framework Crosswalk

<details open>
<summary><b>🏛️ OMB Memorandum M-24-10: Federal AI Governance Mandates</b></summary>

| Mandate / Clause | Operational Governance Requirement | Repository Implementation |
| :--- | :--- | :--- |
| **Section 3(a)** | Agency-wide AI governance structure and appointment of dedicated Chief AI Officer (CAIO). | `00_ENTERPRISE_AI_GOVERNANCE_CHARTER.md` (CAIO authorities & voting quorum). |
| **Section 3(a)(iii)** | Establishment of an agency AI Governance Body convening cross-functional executives. | `00_ENTERPRISE_AI_GOVERNANCE_CHARTER.md` (EAIGB charter & stakeholder makeup). |
| **Section 3(a)(iv)** | Annual comprehensive inventory of all agency AI use cases, including public reporting. | `01_AI_SYSTEM_INTAKE_AND_INVENTORY_REGISTER.csv` (Standardized intake & reporting fields). |
| **Section 5(a) & (b)** | Minimum risk management practices for rights-impacting and safety-impacting AI use cases. | `02_NIST_AI_600-1_AND_OWASP_AUDIT_CHECKLIST.md` (Mandatory baseline safeguards). |
| **Section 5(c)(v)** | Ongoing monitoring, regular re-evaluation, and human oversight/appeal mechanisms. | `04_AI_INCIDENT_PLAYBOOK_AND_DECISION_MEMO.md` (Continuous telemetry & human redress). |

</details>

<details>
<summary><b>🔬 NIST AI RMF 1.0 (NIST AI 100-1): Socio-Technical Lifecycle Functions</b></summary>

| Function | Framework Objective | Operational Implementation in Playbook |
| :--- | :--- | :--- |
| **GOVERN (GV)** | Institutional culture, accountability structures, legal compliance, and risk tolerances. | Institutionalized in `00_ENTERPRISE_AI_GOVERNANCE_CHARTER.md` via EAIGB policies. |
| **MAP (MP)** | Context categorization, classification of system capabilities, and identification of risk blast radius. | Operationalized in `01_AI_SYSTEM_INTAKE_AND_INVENTORY_REGISTER.csv` via system profiling. |
| **MEASURE (MS)** | Rigorous testing, quantitative benchmarking, TEVV protocols, and tracking of metrics. | Codified in `02_NIST_AI_600-1_AND_OWASP_AUDIT_CHECKLIST.md` via adversarial test cases. |
| **MANAGE (MN)** | Prioritizing, mitigating, and responding to deployed AI risks and incident containment. | Enforced in `03_AGENTIC_TOOL_CALLING_PRIVILEGE_MATRIX.md` & `04_AI_INCIDENT_PLAYBOOK.md`. |

</details>

<details>
<summary><b>🤖 NIST AI 600-1: Generative AI Risk Profile</b></summary>

| Risk Profile Category | Specific Generative AI Hazard | Audit Procedure & Defensive Safeguard |
| :--- | :--- | :--- |
| **Risk 1: Confabulation** | Plausible but factually erroneous assertions (hallucinations). | RAG citation grounding benchmarks and strict temperature constraints. |
| **Risk 2: Data Privacy** | Exposure of PII, CUI, or proprietary training weights via extraction. | Automated pre-generation token masking and differential privacy checks. |
| **Risk 3: Information Security** | Prompt injection (direct/indirect) hijacking model control plane. | Dual-LLM intent verification firewalls and input guardrail filtering. |
| **Risk 4: Toxic Content & Bias** | Discriminatory outputs and algorithmic disparate impact. | Pre-release demographic parity audits and adversarial red-teaming batteries. |
| **Risk 5: Autonomous Action** | Tool manipulation, runaway agent loops, and unintended transactions. | Platform-enforced function-calling allowlists and container sandboxing. |

</details>

<details>
<summary><b>🛡️ CISA & Five Eyes International Agentic AI Security Advisory</b></summary>

| Security Domain | Agentic Vulnerability Vector | Enforced Mitigation Standard |
| :--- | :--- | :--- |
| **Agent Identity** | Shared service accounts and opaque agent execution chains. | Unique cryptographic machine identity (PKI x.509 / workload OAuth2 tokens). |
| **Privilege Boundaries** | Agent privilege creep and unconstrained tool usage (**OWASP LLM08**). | Platform-level least-privilege allowlists; dynamic runtime authorization. |
| **Credential Lifecycle** | Static API keys embedded in system prompts or agent memories. | Ephemeral credentials strictly limited to < 1-hour operational time-to-live. |
| **Runtime Execution** | Unrestricted shell/code execution on production host systems. | Mandatory microVM sandboxing (gVisor/Firecracker) with network egress isolation. |
| **Containment** | Cascading tool failures and runaway execution loops. | Centralized out-of-band kill-switches and automated circuit breakers. |

</details>

<details>
<summary><b>⚠️ OWASP Top 10 for Large Language Model Applications</b></summary>

| Vulnerability ID | Vulnerability Name | Mitigation in Audit Playbook |
| :--- | :--- | :--- |
| **LLM01** | Prompt Injection | Input token sanitization, structured delimiters, and dual-boundary evaluation. |
| **LLM02** | Insecure Output Handling | Zero trust downstream consumption; strict output encoding and schema validation. |
| **LLM03** | Training Data Poisoning | Data supply chain validation, cryptographic hashing, and dataset provenance tracking. |
| **LLM06** | Sensitive Information Disclosure | Egress filtering, PII/CUI scrubbers, and strict contextual retrieval sandboxing. |
| **LLM08** | Excessive Agency | Human-in-the-loop gates for high-impact actions and least-privilege API hooks. |

</details>

---

## 👤 Author & Inquiries

* **Author**: Kelvin Mramba
* **Specialization**: Federal Cybersecurity Governance, Risk, & Compliance (GRC) | AI Trust, Safety & Red-Teaming
* **GitHub**: [github.com/vinnystyle1](https://github.com/vinnystyle1)
* **LinkedIn**: [linkedin.com/in/kelvinmramba](https://www.linkedin.com/in/kelvinmramba)
* **Email**: [kelvinmramba@gmail.com](mailto:kelvinmramba@gmail.com)

### 📖 Citation
If citing or adapting this repository in academic research, enterprise AI policies, or federal GRC architectures:

bibtex
@misc{mramba_ai_governance_2026,
  author       = {Kelvin Mramba},
  title        = {{GenAI-Governance-and-Agentic-Defense: An Operational Risk Architecture & Technical Assurance Framework for Frontier Models and Autonomous Agents}},
  year         = {2026},
  publisher    = {GitHub},
  journal      = {GitHub repository},
 
