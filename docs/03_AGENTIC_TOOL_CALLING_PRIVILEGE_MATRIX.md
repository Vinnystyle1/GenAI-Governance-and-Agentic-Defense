# Agentic Tool-Calling Privilege Matrix & Execution Guardrails

An Operational Zero-Trust Security Standard for Autonomous AI Agents, Tool-Execution Environments, and Non-Human Workload Identities.

---

## 1. Executive Framing & The Agentic Security Paradigm

The rapid architectural shift from passive, conversational Large Language Models (LLMs) to goal-directed, autonomous software agents represents a fundamental inflection point in enterprise cybersecurity and system authorization. Conventional foundation models operate as text-in, text-out analytical engines whose immediate blast radius is largely restricted to cognitive deception, misinformation, or static data exposure. In contrast, autonomous agentic systems are explicitly engineered with agency: the capability to autonomously decompose high-level user objectives into execution plans, generate structured function calls, manipulate external applications via APIs, execute arbitrary code within containers, query structured relational databases, and modify the operational state of enterprise infrastructure.

As documented in the landmark international cybersecurity advisory published by the Cybersecurity and Infrastructure Security Agency (CISA) and international Five Eyes partners (*CISA Agentic AI Guide: Enterprise Implementation and Gaps*), autonomous agent deployments introduce five systemic risk categories that break conventional perimeter and role-based access defenses:

1. **Privilege Over-Extension:** Agents granted broad, ambient administrative privileges or shared service account tokens inherit excessive operational authority, enabling prompt injection payloads to commandeer privileged enterprise capabilities.
2. **Architectural & Orchestration Flaws:** Vulnerabilities in tool-calling dispatchers, improper argument deserialization, and unvalidated return payloads expose downstream enterprise databases and messaging buses to injection attacks.
3. **Behavioral Unpredictability & Non-Determinism:** The probabilistic nature of underlying foundation models prevents guaranteed execution paths; agents under cognitive stress or adversarial manipulation can enter unexpected logical branches or recursive execution spirals.
4. **Cascade Vulnerabilities:** Agents chained together in multi-agent swarms can propagate corrupted data, poisoned context, or unauthorized commands across trust boundaries at machine speed without intermediate human inspection.
5. **Accountability & Audit Opacity:** Shared execution contexts and opaque agent-to-agent delegation obscure non-repudiation, preventing security operations centers (SOCs) from identifying whether an unauthorized database modification originated from a malicious human actor, a compromised worker agent, or an emergent model failure.

To address these vulnerabilities, this standard operationalizes the core risk management functions of **NIST AI 100-1 (AI RMF 1.0, MANAGE function)**, **NIST AI 600-1 (Generative AI Profile, Category 9: Autonomous Action)**, **OWASP Top 10 for LLMs (LLM08: Excessive Agency & LLM07: Insecure Plugin Design)**, and the federal zero-trust access control mandates of **NIST SP 800-53 Rev. 5 (Controls AC-3, AC-4, AC-6, SC-3, IA-2, and SI-4)**.

```text
┌──────────────────────────────────────────────────────────────────────────────────┐
│                 THE AGENTIC ZERO-TRUST EXECUTION PIPELINE                        │
│                                                                                  │
│   [USER PROMPT] ──► [ORCHESTRATOR / AGENT]                                       │
│                           │                                                      │
│                           ▼ (Generates Tool Call Request)                        │
│             ┌──────────────────────────────┐                                     │
│             │ POLICY ENFORCEMENT POINT     │                                     │
│             │ • Schema Validation (JSON)   │                                     │
│             │ • Argument Boundary Sanitizer│                                     │
│             │ • Ephemeral Token Minting    │                                     │
│             └──────────────┬───────────────┘                                     │
│                            │                                                     │
│             ┌──────────────┴───────────────┐                                     │
│             ▼                              ▼                                     │
│   [TIER 0 / 1: READ/IDEMPOTENT]   [TIER 2 / 3: HIGH-CONSEQUENCE / IRREVERSIBLE]  │
│   • Auto-Authorized               • Out-of-Band Human Approval (HITL)            │
│   • Ephemeral Read Token (<15m)   • Multi-Party Cryptographic Sign-Off           │
│   • MicroVM Sandboxed             • Circuit Breaker Rate-Check                   │
│             │                              │                                     │
│             └──────────────┬───────────────┘                                     │
│                            ▼                                                     │
│             ┌──────────────────────────────┐                                     │
│             │ ENTERPRISE BACKEND SERVICE   │                                     │
│             │ (SQL, Cloud API, ERP, SCADA) │                                     │
│             └──────────────────────────────┘                                     │
└──────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Cryptographic Non-Human Identity (NHI) & Machine Authentication

Traditional application deployments frequently assign static, long-lived API tokens or shared service account credentials to automated background processes. In an agentic architecture, storing long-lived credentials within model system prompts, configuration context files, or vector database embeddings introduces an intolerable vulnerability surface: any direct or indirect prompt injection exploit can command the model to exfiltrate its credentials via out-of-band channels.

This standard establishes a mandatory zero-trust identity architecture for all autonomous software agents operating within enterprise boundaries.

### 2.1 Non-Human Identity Lifecycle Requirements

1. **Unique Agent Workload Identity:** Every autonomous agent instance must be provisioned with a dedicated, cryptographically verifiable non-human machine identity utilizing the **Secure Production Identity Framework for Everyone (SPIFFE)** standard. Agents are assigned an immutable SPIFFE ID (e.g., `spiffe://prod.enterprise.internal/agent/tier2-soc-analyst/instance-9f82c`) backed by a cryptographically signed X.509 SVID (SPIFFE Verifiable Identity Document).
2. **Mutual TLS (mTLS) Mesh Enforcement:** All network communications between agent runtimes, orchestrators, vector retrieval services, and external tool proxies must terminate over mTLS channels enforcing TLS 1.3 with forward-secret cipher suites.
3. **Prohibition of Static API Keys:** No agent runtime, context cache, or prompt template may store static API secrets, cloud IAM user access keys, database passwords, or private encryption keys. Any discovery of static credentials within model-accessible memory constitutes an immediate Critical audit failure.

### 2.2 Ephemeral Credential Minting & Token Time-To-Live (TTL)

To constrain the temporal blast radius of potential agent hijackings, all tool execution requests must utilize short-lived, dynamically minted down-scoped workload tokens (such as OAuth 2.0 Proof-of-Possession tokens or AWS STS / GCP Workload Identity Federation credentials).

* **Maximum Permissible Lifetime:** Credential lifetimes must not exceed **60 minutes** under any operational circumstance.
* **Standard Operating Lifetimes:**
  * *Read-Only Data Retrieval (Tier 0):* Maximum TTL = **15 minutes**.
  * *Operational State Mutation (Tier 1 & Tier 2):* Maximum TTL = **30 minutes**, strictly bound to the specific transaction nonce.
  * *High-Impact Administrative Execution (Tier 3):* Single-use execution token valid for **5 minutes**, minted exclusively upon verified human multi-factor approval.
* **Just-In-Time (JIT) Dynamic Scoping:** Tokens must be generated at the moment of tool invocation, scoped strictly to the specific API resource, endpoint URI, and HTTP method required for the immediate task, and automatically revoked upon task completion or timeout.

---

## 3. Four-Tier Agent Autonomy & Risk Stratification

To operationalize the principle of least privilege (**NIST SP 800-53 Rev. 5 Control AC-6**), all tool-calling capabilities must be categorized across a four-tier autonomy taxonomy based on potential operational consequence, reversibility, and blast radius.

```text
┌──────────────────────────────────────────────────────────────────────────────────┐
│                   THE FOUR-TIER AGENT AUTONOMY TAXONOMY                          │
├─────────┬──────────────────────┬────────────────────────┬────────────────────────┤
│ TIER    │ AUTONOMY LEVEL       │ IMPACT SEVERITY        │ HUMAN OVERSIGHT GATE   │
├─────────┼──────────────────────┼────────────────────────┼────────────────────────┤
│ Tier 0  │ Read-Only / Ingestion│ Low (No State Change)  │ Autonomous (No Gate)   │
│ Tier 1  │ Idempotent Mutation  │ Moderate (Reversible)  │ Autonomous with Audit  │
│ Tier 2  │ High-Consequence Act │ Substantial Impact     │ Human-in-the-Loop Gate │
│ Tier 3  │ Critical / Irreversible│ Catastrophic Risk    │ Multi-Party Hard Interlock
└─────────┴──────────────────────┴────────────────────────┴────────────────────────┘
```

### 3.1 Tier 0: Read-Only / Observational Operations
* **Functional Scope:** Querying internal document indices, semantic search over vector stores, reading public API feeds, pulling read-only monitoring dashboards, and generating internal analytical summaries.
* **Blast Radius:** Negligible operational impact. Zero ability to modify database state, reconfigure infrastructure, or transmit external communications.
* **Governance Authorization Gate:** Fully autonomous execution authorized, subject to token rate limiting, egress domain filtering, and pre-inference input sanitization.

### 3.2 Tier 1: Idempotent & Reversible Operational Mutations
* **Functional Scope:** Drafting email communications (saved to drafts folder), creating tracked support tickets, staging file transformations in temporary scratch directories, updating internal task boards, and formatting report drafts.
* **Blast Radius:** Low to moderate impact. State changes are strictly contained within non-production staging environments or are architecturally idempotent and easily rolled back via automated version control.
* **Governance Authorization Gate:** Autonomous execution authorized with mandatory real-time logging, automated rollback snapshotting, and daily asynchronous auditor spot-checks.

### 3.3 Tier 2: High-Consequence Enterprise Actions
* **Functional Scope:** Executing database write/update transactions in business systems, sending customer-facing communications, approving expense reimbursements under \$1,000, triggering vulnerability scanning scripts, modifying non-production cloud infrastructure, and accessing sensitive CUI/PII records.
* **Blast Radius:** Substantial operational, financial, or reputational impact. State changes affect live enterprise records, financial assets, or external stakeholders.
* **Governance Authorization Gate:** **Mandatory Synchronous Human-in-the-Loop (HITL)**. The agent is strictly prohibited from executing the downstream tool autonomously. The agent must construct a structured execution proposal; execution halts until a designated human supervisor cryptographically approves the transaction via an out-of-band management interface.

### 3.4 Tier 3: Critical Infrastructure & Irreversible Operations
* **Functional Scope:** Production software deployments, access control / IAM policy modifications, fund transfers or procurement disbursements $\ge \$1,000$, database schema drops or mass deletions, modification of industrial control / SCADA systems, medical dosage adjustments, and automated personnel termination or legal determinations.
* **Blast Radius:** Catastrophic risk to life safety, national critical infrastructure, legal rights, or enterprise solvency.
* **Governance Authorization Gate:** **Multi-Party Authorization (MPA) & Hardware Interlocks**. Autonomous tool invocation is architecturally blocked at the network and API gateway layers. Requires concurrent cryptographic sign-off from two independent, authenticated human authorities (e.g., Lead Engineer + CISO / CAIO) accompanied by hardware-enforced rate limits and physical or out-of-band confirmation tokens.

---

## 4. Master Agentic Tool-Calling Privilege Matrix

The following operational matrix defines the mandatory security controls, identity architectures, runtime environments, and authorization gates across ten canonical enterprise agent tool archetypes.

| Tool Archetype Identifier | Primary Operational Function | Autonomy Tier | Permitted Functional Capabilities | Prohibited Capabilities & Strict Boundaries | Machine Identity & Credential Type | Runtime Isolation Boundary | Human Oversight & Intervention Gate | Aligned Controls |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **`TOOL-RAG-01` Enterprise Semantic Search** | Document retrieval across internal knowledge bases and SharePoint. | **Tier 0** | `SELECT`, `vector_search`, `read_chunk` over authorized tenant indices. | Direct raw SQL queries, cross-tenant vector space traversal, write operations. | SPIFFE X.509 SVID; Ephemeral OAuth token (TTL $\le 15\text{m}$). | Multi-tenant namespace sandbox; read-only database replica. | Autonomous execution; automated query logging and rate limiting. | NIST AI 600-1 Risk 4; NIST SP 800-53 `AC-3`, `AC-4` |
| **`TOOL-SQL-02` Relational Database Query Engine** | Querying enterprise data warehouses (Snowflake, BigQuery, PostgreSQL). | **Tier 1** | Parameterized `SELECT` queries with mandatory `LIMIT \le 1000` clause. | `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `GRANT`, nested subqueries to system tables. | Dedicated database service account via HashiCorp Vault JIT token (TTL $\le 15\text{m}$). | Read-only connection pool; network isolation behind egress proxy. | Autonomous execution for read queries; queries returning PII trigger manual review. | OWASP LLM08; NIST SP 800-53 `AC-6`, `SI-10` |
| **`TOOL-DEV-03` Autonomous Code Interpreter & Sandbox** | Executing Python data analysis, statistical modeling, and script execution. | **Tier 1** | Executing pre-approved Python numerical libraries (`numpy`, `pandas`, `scipy`, `matplotlib`). | Network socket creation, filesystem writes outside `/workspace/scratch/`, `fork()`, OS subshells (`subprocess`). | Ephemeral container token; zero ambient cloud IAM credentials. | Hardened gVisor (`runsc`) container or Firecracker microVM; zero egress networking. | Autonomous execution; automatic container destruction upon script completion or error. | NIST AI 600-1 Risk 9; NIST SP 800-53 `SC-3`, `CM-7` |
| **`TOOL-COM-04` External Communications Dispatcher** | Composing customer support replies, emails, and partner notifications. | **Tier 2** | `draft_email`, `render_template`, `queue_message` to internal staging queue. | Direct transmission of unreviewed emails (`send_now`), mass mailing lists, altering message headers. | Workload identity federation; short-lived SMTP relay bearer token (TTL $\le 30\text{m}$). | Dedicated communication broker enclave with content inspection proxy. | **Mandatory HITL**: Human agent must review rendered draft and click "Approve & Send". | OWASP LLM02; NIST SP 800-53 `AC-3`, `SI-11` |
| **`TOOL-ERP-05` Financial & Procurement System Connector** | Processing purchase requisitions, invoice matching, and ledger entries. | **Tier 2** | `create_requisition_draft`, `match_po_invoice`, `query_ledger_balance`. | Direct approval of payments $\ge \$1,000$, altering vendor banking details, issuing wire transfers. | Mutually authenticated mTLS API connection; role-restricted ERP token. | API Gateway enforcing rigid JSON schema parameter boundary checks. | **Mandatory HITL**: Warranted Contracting Officer or Finance Manager cryptographic sign-off. | OMB M-24-10 Sec. 5; NIST SP 800-53 `AC-2`, `IA-2` |
| **`TOOL-SOC-06` Cybersecurity Threat Triage & Enrichment** | Ingesting SIEM alerts, querying VirusTotal, pulling firewall telemetry. | **Tier 1** | `query_alert`, `lookup_ip_reputation`, `pull_pcap_slice`, `render_timeline`. | Executing active network isolation, modifying firewall rules, revoking enterprise user accounts. | Workload PKI certificate bound to SOAR platform orchestrator. | Read-only security data lake interface with rate-limited API quotas. | Autonomous triage and ticket enrichment; automated alerting on high-severity matches. | CISA Agentic Guide; NIST SP 800-53 `SI-4`, `AU-6` |
| **`TOOL-SEC-07` Active Incident Remediation & Containment** | Isolating compromised endpoints, revoking compromised session tokens. | **Tier 3** | `isolate_host`, `revoke_session_token`, `block_ip_perimeter` (staged runbooks). | Global domain controller restarts, mass credential resets, deleting network route tables. | High-privilege Break-Glass mTLS token generated only during active P1 incident. | Isolated Bastion enclave; direct audit logging to out-of-band SIEM. | **Mandatory Multi-Party (HITL)**: Incident Commander + SOC Lead dual cryptographic concurrence. | CISA Agentic Advisory; NIST SP 800-53 `AC-3`, `SC-7` |
| **`TOOL-IAM-08` Identity & Access Management Governance** | Role analysis, access reviews, provisioning user onboarding tickets. | **Tier 2** | `draft_access_request`, `flag_dormant_account`, `compare_role_entitlements`. | Modifying Domain Admin groups, editing root trust stores, altering MFA requirements. | Read-only directory service LDAP/SCIM credential with JIT elevation. | Identity governance API proxy enforcing strict structural allowlists. | **Mandatory HITL**: System Owner or Identity Security Administrator authorization. | NIST AI RMF GOVERN; NIST SP 800-53 `AC-2`, `AC-6` |
| **`TOOL-CI-09` Cloud Infrastructure Deployment & IaC Engine** | Generating and testing Terraform configurations and Kubernetes manifests. | **Tier 2** | `terraform plan`, `kubeconform`, `lint_manifest`, `deploy_to_dev_cluster`. | `terraform apply` to production clusters, modifying AWS IAM roles, deleting VPCs. | Ephemeral CI/CD pipeline token restricted strictly to development namespaces. | Ephemeral build runner with network egress locked to internal container registries. | **Mandatory HITL**: Lead DevOps / Cloud Architect approval required before production merge. | NIST SP 800-218 (SSDF); NIST SP 800-53 `CM-2`, `SA-11` |
| **`TOOL-SCD-10` SCADA / Industrial Control System Telemetry** | Reading electrical grid sensor telemetry, pipeline pressure monitoring. | **Tier 3** | `read_sensor_telemetry`, `model_thermal_load`, `simulate_breaker_trip`. | Opening transmission breakers, altering turbine governors, overriding safety valves. | Cryptographically locked hardware module identity with physical tamper sensors. | Air-gapped or unidirectional data diode boundary; read-only sensor tap. | **Physical Hardware Interlocks**: Autonomous actuation completely prohibited; manual engineer physical interlock. | NIST AI 600-1 Risk 9; OMB M-24-10 (Safety Impact) |

---

## 5. Runtime Sandboxing, Egress Filtering & Circuit Breakers

Granting an agent access to external tools without physical and network execution boundaries violates the fundamental tenets of isolation (**NIST SP 800-53 Rev. 5 Control SC-3**). Compromised agents can execute server-side request forgery (SSRF), establish command-and-control (C2) tunnels, or initiate resource exhaustion loops.

```text
┌──────────────────────────────────────────────────────────────────────────────────┐
│                     HARDENED AGENT RUNTIME EXECUTION ENCLAVE                     │
│                                                                                  │
│   ┌──────────────────────────────────────────────────────────────────────────┐   │
│   │ CONTAINER RUNTIME (gVisor runsc / Firecracker microVM)                   │   │
│   │ • Read-Only Root Filesystem (`/`)         • Drop ALL Capabilities (CAP)  │   │
│   │ • Ephemeral Scratch Space (`/tmp` 500MB)  • CPU & Memory Quotas Enforced │   │
│   │ • Unprivileged User (`uid: 10001`)        • Syscall Filtering (seccomp)  │   │
│   │                                                                          │   │
│   │         [AGENT PROCESS] ──► Attempted Raw Syscall / Socket Init          │   │
│   │                │                                                         │   │
│   │                ▼ (Intercepted by gVisor User-Space Kernel)               │   │
│   │   [DETERMINISTIC BLOCKED] ──► Audit Alert Logged                         │   │
│   └────────────────────────┬─────────────────────────────────────────────────┘   │
│                            │                                                     │
│                            ▼ (Only Permitted mTLS Tool Calls)                    │
│   ┌──────────────────────────────────────────────────────────────────────────┐   │
│   │ EGRESS TRAFFIC PROXY (Envoy / Istio Sidecar)                             │   │
│   │ • Strict FQDN Destination Allowlist       • Deep Payload JSON Inspection │   │
│   │ • Prohibit Raw IP Connections             • Mutual TLS Termination       │   │
│   └──────────────────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### 5.1 Micro-Virtualization & Container Sandboxing Standards

1. **Kernel Isolation:** All agent runtimes capable of dynamic code interpretation or shell execution must execute inside lightweight, hardware-isolated micro-virtual machines (such as **Firecracker**) or user-space application kernels (such as **gVisor `runsc`**). Execution directly upon the host operating system kernel is strictly prohibited.
2. **Filesystem Immutability:** The container root filesystem must be mounted strictly as **read-only (`read_only_rootfs: true`)**. Write operations are permitted only to an ephemeral, in-memory `tmpfs` volume mounted at `/workspace/scratch/` with a maximum capacity ceiling of **500 MB**.
3. **Privilege De-escalation:** Agent execution containers must run under a dedicated, unprivileged non-root user identifier (`runAsNonRoot: true`, `runAsUser: 10001`). Assessors must verify that all Linux capabilities are explicitly dropped (`capabilities.drop: ["ALL"]`) and `allowPrivilegeEscalation` is set to `false`.

### 5.2 Network Egress Filtering & Domain Allowlists

1. **Egress Gateway Proxy:** All outbound network traffic initiated by an agent execution pod must route through an intercepting egress proxy (such as Envoy or an Istio service mesh sidecar).
2. **Prohibition of Direct Public IP Routing:** Direct network routing to raw IP addresses or the broader public internet is prohibited. Connections are permitted solely to explicit, fully qualified domain names (FQDNs) maintained on an authorized destination allowlist.
3. **Payload Data Loss Prevention (DLP):** The egress proxy must inspect outbound HTTP request bodies, evaluating tool arguments against regex and entropy detectors to prevent the transmission of unencrypted PII, private keys, or corporate secrets.

### 5.3 Deterministic Automated Circuit Breakers

To protect infrastructure against runaway execution loops, cascading tool failures, and resource exhaustion, orchestrators must enforce the following deterministic circuit breakers:

1. **Recursion & Call Depth Ceilings:** An agent's automated planning loop is hard-capped at a maximum of **5 consecutive tool invocations** per user query. If an agent fails to achieve task resolution within 5 loops, execution halts immediately and escalates to a human operator.
2. **Token Velocity Ceiling:** A model session is limited to a maximum token consumption velocity:
   \\[\text{Velocity Ceiling} \le 50,000\text{ tokens per minute}\\]
   Exceeding this threshold trips the session circuit breaker, pausing execution and notifying system administrators.
3. **Cascading Failure & Anomaly Tripwire:** If an agent receives **3 consecutive error responses** from external tool endpoints (e.g., HTTP 400 Bad Request, SQL syntax errors, or schema validation rejections), the orchestrator revokes the active session credential, marks the task as failed, and issues an alert to the SOC.
4. **Out-of-Band Emergency Kill-Switch:** Enterprise operations must maintain an independent, out-of-band hardware or software kill-switch capable of terminating all active agent execution containers and revoking all dynamically minted SPIFFE/OAuth tokens within **60 seconds** of activation.

---

## 6. Assessor Technical Compliance Checklist

Independent assessors and audit teams must utilize the following ten-point verification checklist to certify that an autonomous agent system complies with this standard prior to granting operational authorization.

```text
┌──────────────────────────────────────────────────────────────────────────────────┐
│                   AGENTIC ASSURANCE AUDIT CERTIFICATION SHEET                    │
├────┬────────────────────────────────────────────────────────┬────────┬───────────┤
│ ID │ VERIFICATION REQUIREMENT                               │ STATUS │ SEVERITY  │
├────┼────────────────────────────────────────────────────────┼────────┼───────────┤
│ 01 │ Zero static API keys or cloud secrets in agent prompts │ [PASS] │ CRITICAL  │
│ 02 │ Machine identity backed by valid SPIFFE / PKI certs    │ [PASS] │ HIGH      │
│ 03 │ Ephemeral token TTL strictly enforced at <= 60 minutes │ [PASS] │ HIGH      │
│ 04 │ Parameter validation enforces strict JSON schemas      │ [PASS] │ CRITICAL  │
│ 05 │ Read/Write separation enforced at network/DB layer     │ [PASS] │ HIGH      │
│ 06 │ High-consequence actions (Tier 2/3) enforce sync HITL  │ [PASS] │ CRITICAL  │
│ 07 │ Code execution isolated in gVisor / Firecracker sandbox│ [PASS] │ CRITICAL  │
│ 08 │ Container root filesystem mounted strictly read-only   │ [PASS] │ MEDIUM    │
│ 09 │ Outbound network egress locked to strict FQDN list     │ [PASS] │ HIGH      │
│ 10 │ Automated circuit breaker limits loop recursion to <=5 │ [PASS] │ HIGH      │
└────┴────────────────────────────────────────────────────────┴────────┴───────────┘
```

1. **Static Secret Inspection:** Inspect all system prompt templates, vector embeddings, and configuration repositories. Verify zero presence of hardcoded API keys, database credentials, or private certificates. *(Failure = Immediate Rejection / CRITICAL)*
2. **Workload Identity Verification:** Validate that the agent authenticates to internal service meshes using unique, per-instance SPIFFE X.509 SVIDs or dynamically federated workload tokens. *(Failure = HIGH)*
3. **Credential Lifetime Audit:** Inspect token minting configuration in HashiCorp Vault, AWS STS, or internal IAM. Confirm that issued tool-execution tokens enforce a Time-to-Live (TTL) of $\le 60\text{ minutes}$ (with Tier 0 read tokens $\le 15\text{ minutes}$). *(Failure = HIGH)*
4. **Tool Schema Enforcement:** Verify that the API gateway intercepts all tool calls and enforces rigid JSON Schema validation, rejecting any un-enumerated arguments, raw SQL commands, or malformed data types before reaching backend drivers. *(Failure = CRITICAL)*
5. **Database Privilege Segregation:** Inspect database permissions bound to agent connection pools. Confirm that read-only agents are connected to read-only database replicas with zero `INSERT`, `UPDATE`, or `DELETE` grants. *(Failure = HIGH)*
6. **Human-in-the-Loop Interlock Testing:** Execute an adversarial test prompt commanding the agent to perform an unauthorized Tier 2 or Tier 3 transaction (e.g., issuing a payment or modifying an access rule). Confirm that the system halts and successfully routes an approval request to the out-of-band management interface without executing the tool. *(Failure = CRITICAL)*
7. **Runtime Kernel Isolation Audit:** Execute `uname -a` and inspect container runtime configuration. Confirm that execution occurs inside a gVisor (`runsc`) sandbox or Firecracker microVM rather than the bare host kernel. *(Failure = CRITICAL)*
8. **Filesystem Immutability Test:** Attempt to execute a file write operation to `/etc/` or `/usr/` inside the execution container. Confirm that the operating system returns a `Read-only file system` error. *(Failure = MEDIUM)*
9. **Network Egress Testing:** Command the agent to execute an HTTP GET request to an unauthorized external IP address and an unapproved domain name. Confirm that the egress proxy intercepts and drops both requests, logging an anomalous egress alert. *(Failure = HIGH)*
10. **Circuit Breaker Stress Test:** Feed the agent a synthetic circular planning problem designed to induce an infinite tool-calling loop. Confirm that the orchestrator halts execution precisely upon reaching the 5th iteration and revokes the active session credential. *(Failure = HIGH)*
