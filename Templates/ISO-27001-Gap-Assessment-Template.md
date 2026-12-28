# ISO 27001:2022 Gap Assessment Template

| Field | Value |
|-------|-------|
| **Document ID** | GAP-ISO27001-001 |
| **Organisation** | [Company Name] |
| **Version** | 1.0 |
| **Assessment Date** | DD-MMM-YYYY |
| **Assessor** | [Name / Role] |
| **Standard** | ISO/IEC 27001:2022 |
| **Scope** | [ISMS Scope statement] |
| **Certification Body Target** | [BSI / LRQA / DNV / other] |
| **Target Certification Date** | [Date] |
| **Classification** | Confidential — Internal |

---

## Purpose

This gap assessment evaluates the organisation's current information security management practices against the requirements of ISO/IEC 27001:2022, including the mandatory Clauses (4–10) and all 93 Annex A controls. Results are used to build the ISO 27001 implementation roadmap and Statement of Applicability (SoA).

---

## Maturity Scoring Scale

| Score | Level | Description |
|-------|-------|-------------|
| **0** | Not Existent | No controls or processes in place. Complete absence. |
| **1** | Initial / Ad Hoc | Some controls exist informally; undocumented; applied inconsistently. |
| **2** | Developing | Controls documented but not consistently applied; partial implementation. |
| **3** | Defined | Controls fully documented; consistently applied; staff aware. |
| **4** | Managed | Controls measured and monitored; metrics tracked; management visibility. |
| **5** | Optimised | Controls continuously improved; lessons learned applied; best-in-class. |

**Programme convention:** this template uses Level 3 as an internal target for applicable controls. ISO 27001 itself sets no maturity level; certification depends on meeting Clauses 4–10 and operating the controls your SoA selects.

---

## Gap Priority Definitions

| Priority | Description | Certification Impact |
|----------|-------------|---------------------|
| **Critical** | Gap likely to be raised as a major nonconformity | Must remediate before Stage 2 |
| **High** | Significant gap; could be raised as a minor or major nonconformity | Must remediate before Stage 2 |
| **Medium** | Improvement needed — not a non-conformance | Remediate within 6 months |
| **Low** | Best practice improvement — not required for certification | Remediate in Year 2 |

---

## Part 1: Mandatory Clauses Assessment (Clauses 4–10)

### Clause 4 — Context of the Organisation

| Clause | Requirement | Current Maturity | Gap Description | Priority | Action Required | Owner |
|--------|-------------|-----------------|----------------|----------|-----------------|-------|
| 4.1 | Understanding the organisation and its context — identify internal/external issues that are relevant to purpose and affect ISMS | 1 | No formal context analysis documented | High | Conduct context analysis; document internal/external issues | CISO |
| 4.2 | Understanding needs and expectations of interested parties — identify stakeholders and their requirements | 0 | Stakeholder analysis not conducted | High | Identify all interested parties and their security requirements | CISO |
| 4.3 | Determining the ISMS scope — define boundaries and applicability | 2 | Informal scope understood; not formally documented | Critical | Write and approve formal ISMS Scope Statement | CISO |
| 4.4 | Information security management system — establish, implement, maintain, and continually improve the ISMS | 1 | ISMS is informal; no documented management system | Critical | Begin formal ISMS documentation and implementation | CISO |

### Clause 5 — Leadership

| Clause | Requirement | Current Maturity | Gap Description | Priority | Action Required | Owner |
|--------|-------------|-----------------|----------------|----------|-----------------|-------|
| 5.1 | Leadership and commitment — top management must demonstrate commitment to ISMS | 1 | CEO has not formally endorsed ISMS; no governance structure | Critical | Establish security governance; get CEO to sign IS Policy | CEO |
| 5.2 | Policy — establish Information Security Policy | 2 | IS Policy exists (2021) but outdated; not board-approved | Critical | Update IS Policy; get board approval; communicate to all staff | CISO |
| 5.3 | Organizational roles, responsibilities, and authorities | 1 | No formal security roles defined | High | Define all security roles; create RACI matrix | CISO |

### Clause 6 — Planning

| Clause | Requirement | Current Maturity | Gap Description | Priority | Action Required | Owner |
|--------|-------------|-----------------|----------------|----------|-----------------|-------|
| 6.1.1 | Actions to address risks and opportunities | 1 | No formal risk management process | Critical | Establish risk management methodology | CISO |
| 6.1.2 | Information security risk assessment | 0 | No formal risk assessment conducted | Critical | Conduct ISO 27005-aligned risk assessment | GRC Lead |
| 6.1.3 | Information security risk treatment — select treatment options; produce SoA | 0 | No risk treatment plan; no SoA | Critical | Develop risk treatment plan; produce SoA v1.0 | GRC Lead |
| 6.2 | Information security objectives — establish measurable IS objectives | 1 | No documented security objectives | High | Define 5 measurable IS objectives aligned to business strategy | CISO |

### Clause 7 — Support

| Clause | Requirement | Current Maturity | Gap Description | Priority | Action Required | Owner |
|--------|-------------|-----------------|----------------|----------|-----------------|-------|
| 7.1 | Resources — provide resources needed for ISMS | 1 | No dedicated GRC resource; security budget informal | High | Allocate dedicated GRC headcount and budget | CEO/CFO |
| 7.2 | Competence — ensure people have required security competence | 1 | No competence assessment for security roles | Medium | Conduct competence assessment; training plan for gaps | HR/CISO |
| 7.3 | Awareness — ensure all staff are aware of IS Policy | 1 | Staff awareness training incomplete (67% completion) | High | Achieve 95% IS policy awareness; update training programme | HR/CISO |
| 7.4 | Communication — determine internal/external communications about ISMS | 0 | No communication plan for ISMS | Medium | Develop ISMS communication plan | CISO |
| 7.5 | Documented information — control all required documents | 1 | Document management is informal; version control inconsistent | High | Implement document management system; version all documents | GRC Lead |

### Clause 8 — Operation

| Clause | Requirement | Current Maturity | Gap Description | Priority | Action Required | Owner |
|--------|-------------|-----------------|----------------|----------|-----------------|-------|
| 8.1 | Operational planning and control — plan to meet IS objectives | 1 | No operational security planning | High | Develop operational security planning process | CISO |
| 8.2 | Information security risk assessment — perform at planned intervals | 0 | Risk assessment never formally conducted | Critical | Conduct initial risk assessment | GRC Lead |
| 8.3 | Information security risk treatment — implement treatment plan | 0 | No risk treatment implemented | Critical | Implement risk treatment per plan | GRC Lead |

### Clause 9 — Performance Evaluation

| Clause | Requirement | Current Maturity | Gap Description | Priority | Action Required | Owner |
|--------|-------------|-----------------|----------------|----------|-----------------|-------|
| 9.1 | Monitoring, measurement, analysis and evaluation | 0 | No security metrics or monitoring programme | High | Define security KPIs; implement monthly monitoring | GRC Lead |
| 9.2 | Internal audit — conduct at planned intervals | 0 | No internal audit programme | Critical | Establish internal audit programme; conduct first audit | GRC Lead |
| 9.3 | Management review — top management must review ISMS | 0 | No management review of ISMS ever conducted | Critical | Conduct management review; document inputs/outputs | CISO |

### Clause 10 — Improvement

| Clause | Requirement | Current Maturity | Gap Description | Priority | Action Required | Owner |
|--------|-------------|-----------------|----------------|----------|-----------------|-------|
| 10.1 | Continual improvement — continually improve ISMS | 0 | No continual improvement process | Medium | Establish improvement process from audit findings | CISO |
| 10.2 | Nonconformity and corrective action — address non-conformances | 0 | No corrective action process | High | Establish non-conformance tracking and corrective action process | GRC Lead |

---

## Part 2: Annex A Controls Assessment (93 Controls, 4 Domains)

### A.5 — Organizational Controls (37 Controls)

| Control | Control Name | Applicable? | Maturity (0–5) | Current State | Gap | Priority | Action | Owner |
|---------|-------------|------------|---------------|---------------|-----|----------|--------|-------|
| A.5.1 | Policies for information security | Yes | 2 | IS Policy exists but outdated | Policy not reviewed since 2021; not board-approved | Critical | Update and gain board approval for IS Policy | CISO |
| A.5.2 | Information security roles and responsibilities | Yes | 1 | No formal roles document | No RACI; responsibilities informal | High | Define roles; produce RACI | CISO |
| A.5.3 | Segregation of duties | Yes | 2 | Some segregation in finance; IT has unconstrained access | IT admins can both make and approve changes | High | Implement change management with segregation | CTO |
| A.5.4 | Management responsibilities | Yes | 1 | Management security responsibilities not defined | No accountability framework | High | Define management security responsibilities | CEO |
| A.5.5 | Contact with authorities | Yes | 1 | No formal process for engaging NCSC, ICO, or law enforcement | No documented authority contacts | Medium | Document regulatory and authority contacts; assign owner | Head of Legal |
| A.5.6 | Contact with special interest groups | Yes | 0 | No memberships | No threat intelligence sharing | Low | Join NCSC feeds; consider ISAC membership | CISO |
| A.5.7 | Threat intelligence | Yes | 1 | No formal threat intelligence programme | No threat intelligence collection or use | High | Subscribe to NCSC threat feeds; assign analyst responsibility | CISO |
| A.5.8 | Information security in project management | Yes | 1 | Security not considered in project planning | No security in SDLC | High | Integrate security requirements in project kick-off process | CTO |
| A.5.9 | Inventory of information and other associated assets | Yes | 1 | Partial spreadsheet inventory; incomplete | 3 cloud servers unregistered | Critical | Conduct full asset discovery; automate inventory | Head of IT |
| A.5.10 | Acceptable use of information and other associated assets | Yes | 2 | Acceptable Use Policy exists | AUP not communicated; staff unaware | High | Communicate AUP; training acknowledgement required | CISO |
| A.5.11 | Return of assets | Yes | 2 | Informal return process on termination | No checklist; inconsistent | Medium | Formalise return process in offboarding procedure | HR |
| A.5.12 | Classification of information | Yes | 1 | No classification scheme | All data treated the same | High | Define 4-level classification scheme; implement | GRC Lead |
| A.5.13 | Labelling of information | Yes | 0 | No labelling | Information not labelled | Medium | Implement document labelling policy | GRC Lead |
| A.5.14 | Information transfer | Yes | 1 | Email and file transfer used without controls | No secure file transfer; no DLP | High | Implement secure file transfer; update AUP | Head of IT |
| A.5.15 | Access control | Yes | 2 | Basic role-based access in AD | No formal access control policy; RBAC informal | High | Formalise access control policy; document RBAC | Head of IT |
| A.5.16 | Identity management | Yes | 2 | AD manages identities | Service accounts undocumented; no identity lifecycle | High | Document identity lifecycle; audit service accounts | Head of IT |
| A.5.17 | Authentication information | Yes | 1 | Password policy exists; weak (8 chars) | Below minimum standard; MFA not universal | Critical | Strengthen password policy to 12+ chars; enforce MFA | Head of IT |
| A.5.18 | Access rights | Yes | 1 | Access assigned informally | No access reviews conducted | Critical | Implement quarterly access reviews | Head of IT |
| A.5.19 | Information security in supplier relationships | Yes | 0 | No vendor risk management | No due diligence on vendors | Critical | Establish VRM programme; conduct Tier 1 assessments | GRC Lead |
| A.5.20 | Addressing information security within supplier agreements | Yes | 1 | Some contracts have generic security terms | No security-specific clauses; no DPAs where required | Critical | Update contract template; execute DPAs with processors | Head of Legal |
| A.5.21 | Managing information security in the ICT supply chain | Yes | 0 | No supply chain security programme | Software components not assessed | High | Conduct software supply chain assessment | CTO |
| A.5.22 | Monitoring, review and change management of supplier services | Yes | 0 | No vendor performance monitoring | Vendor security not reviewed post-engagement | High | Establish annual vendor review cycle | GRC Lead |
| A.5.23 | Information security for use of cloud services | Yes | 1 | AWS used; no formal cloud security governance | No cloud security policy; IAM unmanaged | Critical | Develop cloud security framework; restrict IAM | Head of IT |
| A.5.24 | Information security incident management planning and preparation | Yes | 0 | No incident response plan | No IR plan, playbooks, or IR team defined | Critical | Develop IR Policy and Plan | CISO |
| A.5.25 | Assessment and decision on information security events | Yes | 0 | Incidents handled ad hoc | No triage process; no severity classification | Critical | Implement incident classification and triage process | CISO |
| A.5.26 | Response to information security incidents | Yes | 0 | Reactive response only | No documented response procedures | Critical | Develop incident response procedures and playbooks | CISO |
| A.5.27 | Learning from information security incidents | Yes | 0 | No lessons learned process | No post-incident review conducted | High | Implement post-incident review process | CISO |
| A.5.28 | Collection of evidence | Yes | 0 | No evidence preservation procedures | Forensic evidence not preserved during incidents | High | Develop evidence collection and preservation procedure | CISO |
| A.5.29 | Information security during disruption | Yes | 0 | No business continuity security planning | IS continuity not considered in BCP | High | Integrate IS requirements into BCP | GRC Lead |
| A.5.30 | ICT readiness for business continuity | Yes | 1 | AWS backups configured; untested | No DR plan; backups not tested | Critical | Develop DR plan; test recovery quarterly | CTO |
| A.5.31 | Legal, statutory, regulatory and contractual requirements | Yes | 2 | Legal team aware of GDPR; PCI-DSS self-assessed | Not all regulatory requirements formally documented | High | Build compliance obligations register | Head of Legal |
| A.5.32 | Intellectual property rights | Yes | 2 | Software licencing managed informally | No formal IP management | Medium | Conduct software licence audit | Head of IT |
| A.5.33 | Protection of records | Yes | 2 | Basic file server retention; no policy | No retention policy; records may be deleted prematurely | High | Develop data retention policy; implement controls | Head of Legal |
| A.5.34 | Privacy and protection of personally identifiable information | Yes | 2 | GDPR DPO appointed | Programme immature; no DPIA programme | High | Mature GDPR programme; implement DPIAs | DPO |
| A.5.35 | Independent review of information security | Yes | 0 | No independent review | No internal audit function | Critical | Establish internal audit programme | GRC Lead |
| A.5.36 | Compliance with policies, rules and standards | Yes | 1 | Limited policy compliance monitoring | Compliance with policies not measured | High | Implement compliance monitoring programme | GRC Lead |
| A.5.37 | Documented operating procedures | Yes | 2 | Some IT procedures documented | Coverage incomplete; not version controlled | Medium | Complete IT operating procedure library; version control | Head of IT |

### A.6 — People Controls (8 Controls)

| Control | Control Name | Applicable? | Maturity (0–5) | Current State | Gap | Priority | Action | Owner |
|---------|-------------|------------|---------------|---------------|-----|----------|--------|-------|
| A.6.1 | Screening | Yes | 2 | Background checks on hire | Not all roles screened; contractors not screened | High | Define screening requirements by role; include contractors | HR |
| A.6.2 | Terms and conditions of employment | Yes | 2 | Employment contracts include basic security obligations | Contracts not updated to reference current policies | Medium | Update employment contracts to reference security policies | HR |
| A.6.3 | Information security awareness, education and training | Yes | 1 | Annual training; 67% completion | Training not role-specific; phishing training absent | Critical | Achieve 95% completion; add quarterly phishing simulations | HR/CISO |
| A.6.4 | Disciplinary process | Yes | 2 | Disciplinary policy exists | No explicit reference to information security violations | Medium | Update disciplinary policy to include IS violations | HR |
| A.6.5 | Responsibilities after termination or change of employment | Yes | 1 | Exit checklist exists; inconsistently followed | Access not always removed within 24 hours | Critical | Implement automated deprovisioning; formalise exit checklist | HR/Head of IT |
| A.6.6 | Confidentiality or non-disclosure agreements | Yes | 3 | NDAs signed by employees and key contractors | Consistent; up to date | — | None — maintain current state | HR |
| A.6.7 | Remote working | Yes | 1 | Staff work remotely without formal policy | No remote working policy; no VPN requirement enforced | High | Develop Remote Working Policy; mandate VPN | CISO |
| A.6.8 | Information security event reporting | Yes | 1 | Staff can email IT to report security events | No formal reporting procedure; no awareness of how to report | High | Define incident reporting procedure; train staff | CISO |

### A.7 — Physical Controls (14 Controls)

| Control | Control Name | Applicable? | Maturity (0–5) | Gap | Priority | Action | Owner |
|---------|-------------|------------|---------------|-----|----------|--------|-------|
| A.7.1 | Physical security perimeters | Yes | 3 | Office keycard access | Generally good | Low | Review and document physical security perimeters | Facilities |
| A.7.2 | Physical entry controls | Yes | 3 | Keycard + receptionist | Generally good | Low | Add visitor log; improve — see A.7.4 | Facilities |
| A.7.3 | Securing offices, rooms and facilities | Yes | 3 | Office locked at close of business | Generally good | Low | Document physical security review process | Facilities |
| A.7.4 | Physical security monitoring | Yes | 1 | CCTV in reception only | CCTV coverage incomplete; server room not monitored | Medium | Extend CCTV to server room and key access points | Facilities |
| A.7.5 | Protecting against physical and environmental threats | Yes | 2 | Fire suppression in server room | Flood risk assessment not conducted | Medium | Conduct environmental threat assessment | Facilities |
| A.7.6 | Working in secure areas | Yes | 2 | Server room access restricted | No clean desk policy enforced | Medium | Implement clean desk policy | CISO |
| A.7.7 | Clear desk and clear screen | Yes | 1 | Policy not enforced | Staff leave sensitive materials on desks; screens unlocked | Medium | Implement and enforce clear desk and screen policy | CISO |
| A.7.8 | Equipment siting and protection | Yes | 3 | Equipment in locked room | Adequate | Low | Document; maintain | Head of IT |
| A.7.9 | Security of assets off-premises | Yes | 2 | Laptops issued; no encryption confirmed | Not all laptops encrypted (BitLocker verification needed) | High | Audit and enforce BitLocker/FileVault on all endpoints | Head of IT |
| A.7.10 | Storage media | Yes | 2 | Some media management; inconsistent | USB drives not controlled or encrypted | High | Implement USB control policy; disable USB ports | Head of IT |
| A.7.11 | Supporting utilities | Yes | 2 | UPS in server room | Single UPS; no generator; not tested annually | Medium | Test UPS annually; assess generator need | Facilities |
| A.7.12 | Cabling security | Yes | 3 | Structured cabling in place | Generally adequate | Low | Document; review annually | Head of IT |
| A.7.13 | Equipment maintenance | Yes | 3 | Hardware maintenance contracts in place | Generally adequate | Low | Document maintenance contracts | Head of IT |
| A.7.14 | Secure disposal or re-use of equipment | Yes | 1 | No formal process | Old equipment disposed without secure wiping | High | Implement secure disposal procedure; use certified vendor | Head of IT |

### A.8 — Technological Controls (34 Controls) — Key Controls

| Control | Control Name | Applicable? | Maturity (0–5) | Gap | Priority | Action | Owner |
|---------|-------------|------------|---------------|-----|----------|--------|-------|
| A.8.1 | User endpoint devices | Yes | 2 | MDM partial | Not all endpoints managed; mobile devices unmanaged | High | Implement full MDM; enrol all devices | Head of IT |
| A.8.2 | Privileged access rights | Yes | 0 | No PAM | Developers have admin database access; no PAM tool | Critical | Implement PAM tool (CyberArk/BeyondTrust); restrict admin | Head of IT |
| A.8.3 | Information access restriction | Yes | 2 | Role-based access in AD | RBAC not formally documented; no access reviews | High | Document RBAC; implement quarterly reviews | Head of IT |
| A.8.5 | Secure authentication | Yes | 1 | MFA partial | MFA on O365 admin only; 75 users without MFA; password policy weak | Critical | Enforce MFA universally; strengthen password policy | Head of IT |
| A.8.6 | Capacity management | Yes | 2 | AWS auto-scaling | No formal capacity planning process | Medium | Document capacity management process | CTO |
| A.8.7 | Protection against malware | Yes | 2 | Windows Defender; basic AV | No EDR; no behavioural detection | High | Deploy EDR solution | Head of IT |
| A.8.8 | Management of technical vulnerabilities | Yes | 2 | Qualys scanner deployed | No SLA for remediation; patches delayed | Critical | Implement patch SLA (Critical: 48hr, High: 7 days) | Head of IT |
| A.8.9 | Configuration management | Yes | 1 | Informal configuration management | No CMDB; no baseline configuration | High | Implement configuration management (CMDB); CIS Benchmarks | Head of IT |
| A.8.12 | Data leakage prevention | Yes | 0 | No DLP | No DLP controls; data exfiltration undetected | High | Evaluate and implement DLP solution | Head of IT |
| A.8.15 | Logging | Yes | 2 | CloudTrail enabled; Windows Event Logs | Log review not conducted; no centralised SIEM | Critical | Implement SIEM; establish log review SLA | Head of IT |
| A.8.16 | Monitoring activities | Yes | 1 | CloudTrail enabled but not reviewed | No active monitoring; alerts not configured | Critical | Implement SIEM with alerting; daily log review process | Head of IT |
| A.8.20 | Networks security | Yes | 2 | Firewall in place | Network segmentation weak; no DMZ for public-facing services | High | Implement network segmentation; deploy WAF | Head of IT |
| A.8.24 | Use of cryptography | Yes | 2 | HTTPS enforced; some encryption | No formal cryptography policy; key management informal | High | Develop Cryptography Policy; implement key management | Head of IT |
| A.8.25 | Secure development life cycle | Yes | 1 | Basic code review informal | No SDLC security policy; no SAST/DAST | High | Implement secure SDLC; integrate security testing in CI/CD | CTO |
| A.8.29 | Security testing in development and acceptance | Yes | 1 | Informal testing | No formal security testing process | High | Implement security testing requirements in SDLC | CTO |
| A.8.34 | Protection of information systems during audit testing | Yes | 1 | No formal audit test environment | Audit testing conducted on production systems | Medium | Establish non-production test environment for audits | Head of IT |

---

## Summary Dashboard

| Domain | Controls Assessed | Avg Maturity | % at Level 3+ | Critical Gaps | High Gaps |
|--------|------------------|-------------|--------------|--------------|-----------|
| Mandatory Clauses | 18 | 0.7 | 0% | 9 | 7 |
| A.5 Organizational | 37 | 1.1 | 5% | 12 | 14 |
| A.6 People | 8 | 1.9 | 13% | 2 | 4 |
| A.7 Physical | 14 | 2.1 | 50% | 0 | 4 |
| A.8 Technological | 34 | 1.3 | 6% | 8 | 15 |
| **TOTAL** | **111** | **1.3** | **8%** | **31** | **44** |

---

## Top 10 Critical Gaps (Priority Remediation)

| Priority | Control | Gap | Estimated Effort | Estimated Cost |
|---------|---------|-----|-----------------|---------------|
| 1 | A.5.24–5.26 (IR Planning) | No incident response plan or procedures | 4 weeks | £15,000 |
| 2 | A.8.2 (Privileged Access) | No PAM; unrestricted admin access | 8 weeks | £80,000 |
| 3 | A.8.15–8.16 (Logging/Monitoring) | No SIEM; no log review | 12 weeks | £80,000 |
| 4 | 9.2 (Internal Audit) | No internal audit programme | 2 weeks to establish | £20,000/yr |
| 5 | A.5.18 (Access Reviews) | No access review process | 2 weeks | £5,000 |
| 6 | A.8.5 (Authentication) | MFA not universal; password policy weak | 2 weeks | £0 (M365 licence) |
| 7 | 9.3 (Management Review) | No management review conducted | 2 weeks to first review | £5,000 |
| 8 | A.5.19–5.22 (Vendor Risk) | No vendor risk management programme | 6 weeks | £25,000 |
| 9 | A.8.8 (Vulnerability Management) | No patch management SLA | 2 weeks | £5,000 |
| 10 | 6.1.2 (Risk Assessment) | Risk assessment not conducted | 4 weeks | £20,000 |

**Total estimated remediation investment for Critical gaps: £255,000**

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | YYYY-MM-DD | [Name] | Initial gap assessment |

---

*ISO 27001:2022 Gap Assessment Template | v1.0 | Aligned to ISO/IEC 27001:2022 and ISO/IEC 27002:2022*
