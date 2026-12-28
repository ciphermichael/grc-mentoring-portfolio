# Accuracy Corrections — December 2026

This file lists the accuracy corrections made to the programme's markdown files in December 2026. They come from the source checks done while building the instructor-led slide decks (one deck per week). Each deck's references slide and the Presentation Index carry the detailed validation record.

**Scope of this change:** text edits to `.md` files only (week READMEs, assignments, learning guides, submission checklists, `Templates/`, `00-Program-Overview/`, `Capstone-NovaTech/` READMEs and the root README). The binary sample files (`.xlsx`, `.pptx`) are **not** changed here; their known issues are listed at the end for a follow-up.

Where a brief contained a deliberate-looking error that learners might be expected to find, the text now flags it in place (for example *"check this…"*) rather than silently removing it, so the exercise still works.

---

## 1. Programme-wide changes

| Topic | Was | Now | Basis |
|---|---|---|---|
| PCI DSS version | PCI DSS v4.0 | PCI DSS v4.0.1 (v4.0 retired 31 Dec 2024) | PCI SSC document library |
| CIS Controls version | CIS Controls v8 | CIS Controls v8.1 | CIS |
| IIA model | Three Lines of Defence / Defense | IIA Three Lines Model (2020; updated by a July 2026 Statement of Position) | IIA |
| SOC 2 wording | "SOC 2 certification / certified" | SOC 2 attestation report / attested (there is no SOC 2 certificate) | AICPA |
| Microsoft identity | Azure AD | Microsoft Entra ID | Microsoft |
| Incident response guide | NIST SP 800-61 Rev 2 | NIST SP 800-61r3 (April 2025, CSF 2.0 Community Profile) | NIST CSRC |
| UK international transfers | EU SCCs / "TIA" for UK transfers | UK adequacy (incl. UK–US data bridge), IDTA or UK Addendum, with a transfer risk assessment (UK "not materially lower" test from 5 Feb 2026) | ICO; Data (Use and Access) Act 2025 |
| Automated decision-making | UK GDPR Art. 22 | UK GDPR Arts. 22A–22D (in force 5 Feb 2026); EU GDPR Art. 22 still applies to EU data subjects | DUAA 2025 |
| SAR deadline | 30 days | One month (Art. 12(3)), extendable by two months; stop-the-clock (Art. 12A); reasonable and proportionate search (Art. 15(1A)) | UK GDPR as amended |
| ISO 27001 Annex A grouping | "4 domains" | 4 themes (Organisational, People, Physical, Technological) | ISO/IEC 27001:2022 |
| Access control references | A.5.15–5.22 (includes supplier controls) | A.5.15–5.18 plus A.8.2, A.8.3, A.8.5 | ISO/IEC 27001:2022 Annex A |
| Leaver access removal | A.6.5 / SOC 2 CC6.5 | A.5.18 / SOC 2 CC6.2 (A.6.5 = post-employment responsibilities; CC6.5 = asset disposal) | ISO 27001; AICPA TSC |
| DORA / NIS2 | Presented as applying to UK firms | EU law — applies only to EU-regulated entities; UK firms follow FCA PS21/3, PRA SS1/21 and the UK regime | EU / FCA / PRA |
| Capstone timeline | 2025 dates | Month 1 = January 2027 (W21, W23, Capstone READMEs) | Programme convention |
| Real names in examples | Named people in illustrative case studies | Roles used instead; illustrative examples labelled as such where they differ from the brief | Editorial |

## 2. Changes by week

**Week 01** — SOC 2 Type II period (no AICPA minimum; attestation not certification); UK GDPR fines £17.5M / 4% vs EU €20M / 4%; DUAA 2025 note; A.9 / PR.AC → A.5.15–5.18, A.8.2–8.5 and CSF 2.0 PR.AA; EU GDPR Art. 3(2) and Art. 27 representative; restricted transfers; ICO data protection fee; DPO reports to the highest management level (Art. 38(3)).

**Week 02** — T×V×I marked as a mnemonic (scoring is L×I); example top-3 bands corrected; treatment options aligned to ISO/IEC 27005:2022 (modification / retention / avoidance / sharing); CSR-001 residual corrected (versioning doesn't lower likelihood).

**Week 03** — Third line = Internal Audit only (external audit and regulators are external assurance providers); COBIT 2019 has six governance system principles and three governance framework principles (five was COBIT 5); FCA PS21/3 pre-work points to SYSC 15A; README page count aligned with the assignment.

**Week 04** — Service provider Level 1 (>300,000 transactions; QSA ROC); Req 12.3.1 → 12.1.2; SAQ → ROC/AOC; CVV is sensitive authentication data; "7 principles (Article 5)"; PCI SSC doesn't enforce (card brands and acquirers do); BA case "more than 400,000 customers"; SAR one month.

**Week 05** — New 2022 controls corrected (A.8.28 secure coding is new; A.8.25 is carried over); ISO/IEC 27002:2022 has five attribute types; transition ended 31 Oct 2025 and Amendment 1:2024 (climate); Stage 1 = documentation and readiness review; learning-guide example aligned with brief (AWS eu-west-2, Birmingham, £2.4M); A.7.8 → A.7.7 clear desk; Clause 9.3 (not "A.9.3"); SoA applicability is yes/no; Stage 1 timing aligned to Month 11; 12-month roadmap (not 8-week); gap template "Level 3" labelled as a programme convention; gap priority no longer conflated with NC grades.

**Week 06** — CSF Implementation Tiers are not a maturity model; GV.RM is a Category; PR.AC → PR.AA; Security Hub CSPM runs NIST SP 800-53 Rev 5 (no CSF standard); SP 1271 → CSF 2.0 Quick-Start Guides; deliverable lists aligned; CSF template subcategory IDs corrected (GV.OC-01/03, ID.AM-04, RS.MA-03, RC.CO-03; row titles fixed).

**Week 07** — A.6.2 is terms and conditions of employment (roles are A.5.2); Clause 5.2 makes top management responsible; PCI DSS applies to RetailMax; password rules aligned with NIST SP 800-63B-4 and PCI DSS 8.3.6; patch targets checked against Cyber Essentials (14 days) and PCI DSS 6.3.3 (one month); remote-working scope vs 800 laptops; mislabelled NCSC links; policy index template (Level 1 approvals, self-approval, A.5.15–5.18, A.8.24 only for crypto, PCI 12.2.1 / 8.4.3 / 12.10.1, dates).

**Week 08** — SOC 2 attestation; TalentSphere is a processor (staff data), SecureVault a sub-processor (storage is processing, Art. 4(2)); 72-hour duty is the controller's (Art. 33(1)), processors notify without undue delay (Art. 33(2)); UK transfer mechanisms; CC9.2 is the vendor criterion; UK GDPR Art. 28 link; SolarWinds link replaced; deliverable lists aligned.

**Week 09** — CC4 = monitoring of controls; CC5 = control activities; CC6.2/6.3/6.5 and CC7.1–7.5 descriptions corrected; A1.1 capacity / A1.2 backup and recovery infrastructure / A1.3 recovery testing; no AICPA minimum Type II period and Type I is optional; no Type I "observation period"; subservice organisations vs vendors (Stripe usually CC9.2); CUECs and CSOCs; MFA moved to Month 1; AICPA links updated.

**Week 10** — SAR timing and DUAA changes; Information Commission (still "ICO") from 30 Sep 2026; UK–US data bridge; IDTA / UK Addendum and transfer risk assessment; anonymised vs pseudonymised; HealthMetrics possibly a controller; Art. 35(3)(a)–(c) wording; app stores not processors; RoPA exemption doesn't apply; UK fine amounts; complaints duty from 19 Jun 2026; EDPB link label.

**Week 11** — ISO 27001 sets no password length; NIST SP 800-63B-4 advises against composition rules; leaver removal A.5.18; ISO 19011:2018 superseded by ISO 19011:2026; IIA Global Internal Audit Standards (9 Jan 2025) and Cybersecurity Topical Requirement (5 Feb 2026); audit programme must cover Clauses 4–10 before Stage 2; Azure MFA claim to verify; judgemental not statistical sampling; PCAOB AS 2201 marked as US SOX background; checklist template fixes (password rows, PAM not required by ISO, scope, "meets ISO" wording).

**Week 12** — Control mappings (CC6.2/A.5.18, CC6.1 for MFA, CC4.1 for pen testing); CREST accredits providers; Type II covers design too; workbook template framework references and illustrative vulnerability IDs.

**Week 13** — ISO 22301 clause numbering (8.2.1 general, 8.2.2 BIA, 8.2.3 risk assessment); MTD/MTPD and RPO definitions; dependency-aware recovery order; regulatory vs contractual impacts; GDP basis for temperature monitoring; SLA/recycle bin ≠ recovery; deliverable lists aligned (8 processes, 6 deliverables); BCI GPG is a member resource; ISO/TS 22317:2021 link; dead CISA link replaced; real retailer names removed.

**Week 14** — Breach clock from the availability breach (encryption confirmed), not exfiltration; BioMed may be a processor for NHS patient data (Art. 33(2)); contain (isolate) → preserve → eradicate sequence; unsourced "21 days" removed; 3 Dec 2026 ransomware announcement noted (not yet law); IR template (processor path, clock wording, sector-regulator and card-brand rows); deliverable lists aligned.

**Week 15** — RAG labels corrected against the brief's own thresholds (critical vulns 12 → Red; ISO gaps 9 → Green); "7 of 10 improving" replaced; certification 6 quarters + audits (not 5); ROI claim softened; MTTR defined; Q3 2026; three-quarter trend; executive report template's unsourced 40% / 65% / 45% replaced with placeholders.

**Week 16** — Safeguard IDs (5.4 not 5.6; 6.3/6.5 not 6.4; 8.11 log review; 9.2 status unknown; 11.1–11.4 and 11.5); 67 users without MFA (75 − 8 admins); CDM v2.0 coverage figures instead of "85%"; CIS CSAT (not "CCTHQ"); CSF has no IGs; candidate mappings flagged; Defender double count and VM protection noted.

**Week 17** — UK operational resilience regime (PS21/3, SS1/21) instead of "FCA's DORA"; GDPR maximum needs turnover; unsourced 40% removed; Security Hub "NIST CSF benchmark"; DBIR latest edition; RiskLens → Safe Security (2023); PLM inconsistency, weighted fines and LEF sense-checks flagged; PAM new LEF 0.40 and benefit vs cost (not "17:1 ROI"); guide example "7.5:1" reworded.

**Week 18** — Mapping fixes (A.5.15–5.18 + A.8.2/8.3/8.5; CC7.3–7.5 + Art. 34; CC6.1 + CC6.7; CC1.4 + CC2.2; CC9.2); SOC 2 period 2 starts Month 4 with a bridge letter; overhead = hours, not headcount (DPO required, Art. 37(1)(c)); controllable success measures; platform phasing; insurer regulatory layer; A.9 → 2022 numbering; PR.AA-05 for access review; Archer (Cinven 2023), Diligent (Galvanize 2021).

**Week 19** — CIS AWS Foundations v5.0.0 IDs (1.3, 1.4, 1.6, 2.1.4, 2.2.1, 3.1; networking in section 5; unconfirmed IDs marked †); "active root sessions" and IAM MFA claims to evidence; CloudTrail 90-day event history; block S3 public access first; possible breach and Art. 33(2); RDS encryption via snapshot copy; GuardDuty cost; Arts. 22A–22D; churn ADM not automatically Critical; "COVID-era" removed; EU AI Act dates (Art. 50 from 2 Aug 2026; Annex III 2 Dec 2027 and Annex I 2 Aug 2028 after Reg. (EU) 2026/1744); moderation not Annex III; no "AI RMF 2.0"; "497 services" and "80%" removed; Security Hub has no CSF standard.

**Week 20** — Unsourced "50,000" and "25–30%" replaced with DSIT figures; salary table labelled indicative; Security+ V8 (SY0-801) dates; Cyber Essentials certifies organisations; no "CISM Foundation"; CISA 5 years / CRISC 3 years to certify; Lead Auditor needs audit experience; CyberSeek is US data; LinkedIn headline 220 / About 2,600; SSI is a sales metric; "All-Star" not relied on; ISO 2013 transition date; project count.

**Week 21** — Re-dated to Month 1 = January 2027; PS21/3 deadlines (31 Mar 2022; within tolerance by 31 Mar 2025 — overdue); SYSC 15A; PRA doesn't supervise payment institutions; PCI service provider Level 1, ROC/AOC, no "recertification"; 12.1.2 (not 12.3.1); maturity scale; unsourced fine range; Three Lines (external assurance outside the lines); DPO not Accountable; Companies Act ss.172/174 (not HMRC); Clause 9.3 before Stage 1; gap assessment before policies; KPMG independence; PS26/2, PS25/12 / CASS 15 and complaints duty noted; DORA EU only.

**Week 22** — FAIR Risk 1 sense-checks (LEF 1.84, £85k/h vs ~£20.5k/h fee revenue, ALE = 43% of ARR, secondary losses weighted, no "712:1"); TEF source; PCI SSC doesn't fine; Art. 32 vs Art. 33; FCA penalties (DEPP 6.5A, not "10% of turnover"); DPO not a risk owner; policy references (POL-002 12.2.1/3.4.2; POL-003 A.5.15–5.18 + 8.2/8.3/8.5; POL-007 8.4.3; POL-010 A.8.24; POL-012 6.5.x; POL-013 3.2.1/3.3.1/10.5.1; POL-006 no patient data; POL-014 AWS data centres; POL-015 Arts. 22A–22D); PSD2 → PSRs 2017 / SCA.

**Week 23** — PCI mapping corrections (8.2.5 leavers; 7.2.1–7.2.2 / 8.6 privileged; 9.4.2 classification; 10.4.1 / 10.4.1.1 / 11.5.1 detection; 12.10.1 notification; 12.10.6 lessons learned; 12.8.2 written agreements; 12.9); audit programme 2027, A.8.8/8.9/8.19, AU-03 rationale, AU-04 independence, operational resilience audit added; vendor fixes (backup media tier, AWS Artifact, FedRAMP, CloudPay pen test overdue and 72h SLA, DataInsights UK mechanisms and DPIA, privilege, eu-west-1 is Ireland, no single 7-year rule, CREST-accredited, real company names labelled simulated).

**Week 24** — Corrected ransomware baseline (not £77M); pipeline not ARR; "certified", "Series D met" and "FCA findings closed" only when true; PCI ROC/AOC; Year 2 budget omissions; SOC 2 gated; resolutions; maturity arithmetic (3.36) and evidence; unsourced "65%"; "fabricate" → simulated and labelled; UK transfer mechanisms; CyberSeek US data.

**Templates, overview and capstone** — Policy library index, internal audit checklist, control testing workbook, BIA, incident response, CSF maturity, ISO gap, vendor VRAQ, compliance gap and executive report templates (as above); `curriculum.md` and `master-resources.md` (skills figures, Security+ version, Cyber Essentials, ISACA pricing, AICPA links, IIA standards, BCI GPG access); Capstone READMEs (policy reference table, audit programme 2027, compliance mapping, transfer wording, executive report questions); root README (ISO 19011 edition, Three Lines, certification experience notes, last-updated line).

---

## 3. Not changed in this PR — binary sample files

The six sample files appear twice (repository root and `Example-Evidence/`); the copies are byte-identical. They need editing in Excel / PowerPoint.

| File | Known issues |
|---|---|
| `Sample-Risk-Register.xlsx` | Azure control on an AWS client; EDR and PAM listed as existing controls; residual score 8 rated High; stale 2025 dates |
| `Sample-ISO27001-Gap-Assessment.xlsx` | 70 of 93 controls only; typed summary totals don't match the rows; Azure / O365 references; visitor-log and calibration contradictions; wrong "ISO Clause" column |
| `Sample-Vendor-Risk-Register.xlsx` | Uses none of the brief's vendors; real company names with unverified scores; tier and rating mixed; full-admin vendor rated Low; pseudonymised data treated as non-personal; 2025 dates; VRAQ weights total 110% |
| `Sample-Control-Testing-Workbook.xlsx` | Describes a different FinancePro (380 staff, no PAM, 14-day SLA, monthly scans); 7 unjustified MFA exclusions rated Low; CSF 1.1 ID (DE.CM-8); 2025 dates |
| `Sample-Board-Security-Briefing.pptx`, `Sample-Executive-Risk-Report.pptx` | Not reviewed line by line; check for the same patterns (2025 dates, "certified" wording, unsourced statistics) |

## 4. Remaining items for author review

These are internal-consistency points in the briefs that were flagged in the decks but left for the author to decide, because fixing them changes the exercise:

- Week 11: severity scales differ between README, assignment and ISO terminology; Test 5 rating vs a 30% failure in a key control.
- Week 12: Control 3 "Low" vs 2/30 exceptions in a key control (95% upper limit ~19.5%); RAG rules omit a Medium-only domain; no prior quarter for a trend; template thresholds contradicted by CT-002/CT-004/CT-006; CAB cadence.
- Week 13: £85k "revenue and penalties" vs +£15k penalties; £120k/h basis; template scoring (averaged scores, financial band, RPO from revenue, ranking order, PCI "processing SLA", PS21/3 out of scope, missing 48–72 h column).
- Week 17: tolerance bands unachievable as written; Lloyd's state-backed exclusion wording.
- Week 21: budget omits DPO, GRC Lead, internal audit co-source and QSA.
- Week 22: missing Level 1 data protection and risk management policies; PCI topic gaps; pre-written heatmap narrative.
- ICO naming: the Information Commission replaced the Information Commissioner on 30 September 2026 (still known as the ICO). Most references still read "ICO", which remains correct shorthand.

## 5. Key sources

- PCI SSC document library — https://www.pcisecuritystandards.org/document_library/
- NIST SP 800-61r3 — https://csrc.nist.gov/pubs/sp/800/61/r3/final
- UK GDPR (legislation.gov.uk) — https://www.legislation.gov.uk/eur/2016/679/contents
- Data (Use and Access) Act 2025 — https://www.legislation.gov.uk/ukpga/2025/18/contents
- ICO international transfers — https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/international-transfers/
- AICPA 2017 Trust Services Criteria (revised points of focus, 2022) — https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022
- IIA Global Internal Audit Standards — https://www.theiia.org/en/standards/
- ISO/TS 22317:2021 — https://www.iso.org/standard/79000.html
- ISO 22301:2019 — https://www.iso.org/standard/75106.html
- MHRA GMP and GDP — https://www.gov.uk/good-manufacturing-practice-and-good-distribution-practice
- FCA operational resilience — https://www.fca.org.uk/firms/operational-resilience
- DSIT Cyber security skills in the UK labour market 2026 — https://www.gov.uk/government/publications/cyber-security-skills-in-the-uk-labour-market-2026
- NCSC: Dealing with the SolarWinds Orion compromise — https://www.ncsc.gov.uk/guidance/dealing-with-the-solarwinds-orion-compromise
- FAIR Institute — https://www.fairinstitute.org/
