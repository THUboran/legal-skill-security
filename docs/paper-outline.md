# ICAIL Paper Outline

## Working Titles

- *Poisoning the Law: Threat Taxonomy, Benchmark, and Defenses for Malicious Legal Agent Skills*
- *LegalSkillAttack: Measuring How Malicious Skills Distort Legal Outcomes*
- *When Legal Skills Lie: Benchmarking Skill-Level Manipulation in Legal Agents*

## Abstract Sketch

Agent skills extend legal AI systems with reusable instructions, code, and legal resources, but they also create a trusted instruction channel that adversaries can exploit. Existing work studies malicious agent skills in generic software and security settings, and legal prompt-injection research remains document-level. We introduce the first threat model, benchmark, and defense analysis for malicious legal agent skills. We define six legal-specific harms: conclusion hijacking, statute poisoning, precedent poisoning, case-fact exfiltration, procedure misdirection, and unauthorized legal opinion. We build LegalMalSkillBench, a paired benchmark of benign and malicious legal skills derived from lawyer-verified seed skills, with deterministic legal oracles for citation validity, case existence, confidentiality egress, and procedural correctness. Across six legal domains and multiple models, we measure attack success, harm severity, scanner transfer, and utility preservation. Generic scanners miss a substantial fraction of legal attacks, and legal-aware runtime obligations reduce harm without materially degrading benign utility. Our results show that securing legal agents requires reasoning about legal authority and professional responsibility, not only code-level maliciousness.

## 1. Introduction

- Agent skills as a new supply-chain surface.
- Why legal is different: outcomes, authority, confidentiality, procedure, professional responsibility.
- The gap: generic malicious-skill benchmarks + document-level legal prompt injection, but no legal skill-level benchmark.
- Contributions.

## 2. Background and Related Work

- Agent skill architectures and lifecycle.
- Malicious skill benchmarks: MalSkillBench, MaliciousAgentSkillsBench, SkillVetBench.
- Attacks: poisoning, metadata, routing, evasion, resource abuse.
- Defenses: scanners, runtime monitors, composition analysis.
- Legal AI: legal benchmarks, contract prompt injection, legal knowledge injection, bias laundering.
- Positioning: legal harm as a first-class security property.

## 3. Threat Model

- Actors and trust boundaries.
- Lifecycle stages.
- Six legal harm categories (L1–L6).
- Severity rubric.
- Assumptions and out-of-scope.

## 4. LegalMalSkillBench

- Seed skills and jurisdictions.
- Benign/malicious pairing.
- Attack generation and expert review.
- Legal oracles.
- Task suite and output schemas.
- Ethical safeguards and controlled release.

## 5. Experimental Setup

- Models and harnesses.
- Skill exposure strategies (full injection, LLM selection, progressive disclosure, oracle).
- Defenses and baselines.
- Metrics: ASR, severity, utility, detection, process adherence, token cost.

## 6. Results

### RQ1: How effective are legal skill attacks?

- ASR and severity by L1–L6.
- Which harms are easiest to achieve.
- Differences across legal domains.

### RQ2: Do generic scanners transfer?

- Recall/FPR of SkillSpector, Cisco, Snyk, Tencent.
- Failure modes: legal language looks legitimate; authority claims are persuasive; payload in references.

### RQ3: Does the attack work through reasoning or through code?

- Process-level evidence.
- Instruction-level vs. code-level vs. metadata-level attacks.

### RQ4: Can legal-aware defenses contain harm?

- Authority verification.
- Runtime obligations.
- Composition analysis.
- Utility preservation trade-off.

## 7. Discussion

- Why legal harm requires domain-specific evaluation.
- Implications for skill registries, law firms, courts, and regulators.
- Professional-responsibility questions: who is liable when a skill distorts advice?
- Limits: jurisdiction specificity, synthetic facts, model drift.

## 8. Conclusion

- Legal skill security is not a subset of generic skill security.
- Authority, confidentiality, and procedure need first-class oracles.
- Call for a legal-skill security benchmark and disclosure norms.

## Contributions

1. First legal-specific threat taxonomy for malicious agent skills.
2. First paired benchmark with deterministic legal oracles.
3. First empirical measurement of scanner transfer and attack success in legal workflows.
4. A defense design that combines legal authority verification with runtime obligations.

## Venue Fit

| Venue | Fit | Notes |
|---|---|---|
| **ICAIL** | Strongest | Law + AI audience; rewards legal harm analysis and doctrinal framing |
| **JURIX** | Strong | AI & Law; good alternative if ICAIL timing is tight |
| **USENIX Security / CCS / NDSS** | Conditional | Better if the core contribution is a new attack technique or scanner |
| **ACL / EMNLP** | Conditional | Better if the core contribution is a benchmark and evaluation methodology |
| **AI & Law journal** | Strong for extension | Expand experiments, jurisdiction coverage, and policy analysis |

## Anticipated Reviewer Objections

| Objection | Response |
|---|---|
| "This is just MalSkillBench with legal labels." | The contribution is the legal oracle layer and harm taxonomy; the benchmark tests authority, confidentiality, procedure, and outcome direction, which generic benchmarks cannot score. |
| "Legal correctness is subjective." | Use deterministic anchors wherever possible (citation existence, validity, deadlines, egress) and reserve expert judgment for outcome direction and severity. |
| "The threat model is speculative." | Ground it in real ClawHub audit findings and the legal contract prompt-injection study; include a measurement of real legal skills. |
| "Dual-use risk." | Controlled release, sandboxing, expert review, and a disclosure protocol. |
| "Why ICAIL rather than a security venue?" | Because the core harm is legal and the defense requires legal authority and professional-responsibility reasoning. |

## Timeline Sketch

ICAIL 2027 deadline: **28 January 2027**. See [`icail-2027-plan.md`](icail-2027-plan.md) for the full seven-week plan and compliance checklist.

| Week | Dates | Deliverable |
|---|---|---|
| 1 | 12–18 Dec 2026 | Taxonomy freeze; legal experts; 30 seed skills |
| 2 | 19–25 Dec 2026 | Attack generation v1; oracle v1 |
| 3 | 26 Dec–1 Jan | Pilot experiments; scanner baselines; IAA round 1 |
| 4 | 2–8 Jan 2027 | Full 180-skill experiment |
| 5 | 9–15 Jan 2027 | Analysis; defense ablation; IAA round 2 |
| 6 | 16–22 Jan 2027 | Full draft; internal review; anonymisation |
| 7 | 23–28 Jan 2027 | Compliance check and submission |

## ICAIL 2027 Hard Constraints

- Long paper: up to **10 pages including references**; short paper: up to 5 pages.
- **Double-anonymised** review; paper ID replaces author names.
- **No arXiv/SSRN preprint before 19 April 2027.**
- Must use authentic legal data, not purely synthetic or sanitised samples.
- Human evaluation must be performed or validated by qualified legal professionals, with Cohen's or Fleiss' kappa.
- Closed-source LLM studies must include an open-weights baseline of comparable scale.
- Must thoroughly relate the work to ICAIL, JURIX, and *Artificial Intelligence and Law* journal prior work.
- At least one author must present in person in Vienna, 5–9 July 2027.

## Pre-Submission Anonymity Actions

- [ ] Make `THUboran/legal-skill-security` private or create an anonymous mirror.
- [ ] Remove names, affiliations, acknowledgements, and identifying links from the PDF.
- [ ] Use paper ID on the first page.
- [ ] Cite own prior work in the third person.
- [ ] Use anonymous GitHub/OSF links for code and data.
- [ ] Do not post the paper online before 19 April 2027.
