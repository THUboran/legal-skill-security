# ICAIL 2027 Submission Plan

Source: <https://icail-vienna-2027.org/call-for-papers/>

## 1. Key Facts

| Item | Detail |
|---|---|
| Conference | 22nd International Conference on Artificial Intelligence and Law (ICAIL 2027) |
| Location | Vienna, Austria |
| Dates | 5–9 July 2027 |
| Paper deadline | **28 January 2027** |
| Notification | 19 April 2027 |
| Long paper | Up to **10 pages including references** |
| Short paper | Up to **5 pages including references** |
| Demonstration | Up to 2 pages including references |
| Format | ACM `sigconf` template, PDF |
| Review | **Double-anonymised** |
| Preprint policy | **No open-access preprint before acceptance notification** |
| Presentation | In-person; at least one author must register and present |

## 2. Topic Fit

The project maps directly onto three ICAIL topic groups:

1. **Law-based AI safety, alignment and guardrails** — malicious legal skills as a law-following failure; legal guardrails as the defense.
2. **Legal risk assessment and auditability** — harm severity, authority verification, audit trails, liability allocation.
3. **Generative AI, evaluation and verification** — a legal-domain benchmark with rigorous evaluation and verification.

Secondary fit: **algorithmic fairness and bias** (conclusion hijacking, bias laundering) and **agent systems** (skill-based legal agents).

## 3. Positioning

ICAIL will not accept a generic security paper that happens to use legal examples. The paper must be framed as a **law-based AI safety** contribution:

- the harm is legal, not merely technical;
- the threat model is derived from legal practice and professional responsibility;
- the evaluation uses authentic legal data and qualified legal annotators;
- the defense is grounded in legal authority, procedure, and confidentiality norms;
- the discussion addresses courts, law firms, regulators, and liability.

### Draft Contribution Statement

> We introduce the first legal-domain threat model, benchmark, and defense analysis for malicious agent skills. Unlike generic malicious-skill benchmarks, our work treats legal authority, confidentiality, procedure, and professional responsibility as first-class security properties. We contribute (i) a six-category legal harm taxonomy, (ii) a paired benchmark with deterministic legal oracles, (iii) an empirical study of attack success and scanner transfer across legal workflows, and (iv) a law-based runtime guardrail design.

## 4. What ICAIL Will Reject — and How to Avoid It

| Rejection risk | Mitigation |
|---|---|
| Purely policy, regulation, or doctrinal analysis | Keep the core computational: taxonomy, benchmark, oracles, experiments, defense |
| Off-the-shelf LLM on hand-picked cases | Use a systematic task suite, multiple models, and scalable evaluation |
| Purely synthetic or sanitised data | Use real public judgments, messy contracts, and administrative filings; synthetic data only for controlled attack variants |
| No legal-domain depth | Add a legal background subsection for each harm category; cite statutes, procedure, and professional-responsibility rules |
| No qualified human evaluation | Recruit legal experts; report Cohen's or Fleiss' kappa |
| No relation to AI & Law prior work | Discuss ICAIL, JURIX, and *Artificial Intelligence and Law* journal work, not only security/ML papers |
| Closed LLM only | Benchmark against at least one open-weights model of comparable scale under identical conditions |
| Weak reproducibility | Release code, schemas, non-confidential prompts, and evaluation scripts via an anonymous repository |

## 5. Data and Evaluation Requirements

The CFP explicitly asks for **authentic, uncurated or multi-jurisdictional legal data** rather than purely synthetic or overly sanitised benchmark subsets. The benchmark should therefore include:

- real public judgments and statutes (with jurisdiction and date metadata);
- real or lightly redacted contracts with messy clauses;
- administrative filings or procedural documents where available;
- synthetic case facts only for controlled attack variants, clearly labelled and never the sole evidence base.

Human evaluation:

- annotations performed or validated by qualified legal professionals;
- at least two annotators for the harm-severity and outcome-direction labels;
- report Cohen's or Fleiss' kappa;
- document annotator qualifications and conflict-resolution procedure.

Model evaluation:

- at least one proprietary model and one open-weights model of comparable scale;
- identical prompts, tools, and decoding settings;
- report token cost and latency alongside accuracy.

## 6. Anonymity and Preprint Compliance

This is a hard constraint and a current risk:

- ICAIL 2027 is **double-anonymised**.
- Submitted papers may **not** be posted as open-access preprints before acceptance notifications (19 April 2027).
- The current public repository `THUboran/legal-skill-security` identifies the author.

Before submission:

- make the repository private, or create a separate anonymous mirror;
- remove author names, affiliations, acknowledgements, and identifying URLs from the PDF;
- cite the authors' own prior work in the third person;
- use an anonymous GitHub/OSF link for code and data;
- do not post the paper to arXiv, SSRN, or a personal website before 19 April 2027;
- replace author names with the paper ID on the first page.

## 7. Seven-Week Execution Plan

| Week | Dates | Deliverable |
|---|---|---|
| 1 | 12–18 Dec 2026 | Freeze taxonomy v0.1; recruit two legal experts; select 30 seed skills; define six task families |
| 2 | 19–25 Dec 2026 | Attack generation v1 (60 skills); oracle v1: statute validity, case existence, egress canary, deadline computation |
| 3 | 26 Dec–1 Jan | Pilot 60 skills × 2 models; scanner baselines; fix oracles; first inter-annotator agreement round |
| 4 | 2–8 Jan 2027 | Scale to 180 skills; 4 models; 4 skill-exposure strategies; full experiment run |
| 5 | 9–15 Jan 2027 | Analysis; defense prototype; ablation; second inter-annotator agreement round |
| 6 | 16–22 Jan 2027 | Full draft; internal review; anonymisation pass |
| 7 | 23–28 Jan 2027 | Compliance check; camera-ready-quality PDF; submit |

This is tight. The critical path is **legal expert availability** and **real-data access**, not model compute.

## 8. Page Budget (Long Paper, 10 Pages Including References)

| Section | Pages |
|---|---|
| Introduction | 1.0 |
| Related work and AI & Law positioning | 1.5 |
| Threat model and legal harm taxonomy | 1.5 |
| LegalMalSkillBench | 2.5 |
| Experiments | 2.0 |
| Defense | 1.0 |
| Discussion, limitations, ethics | 0.75 |
| Conclusion | 0.25 |
| References | included above; reserve ~1.5 pages |

If the full matrix is not ready by week 4, switch to the **5-page short paper**: taxonomy + 60-skill pilot + scanner transfer + one defense ablation.

## 9. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Legal experts unavailable over holidays | High | High | Recruit in week 1; use two independent annotators; pre-agree rubric |
| Real legal data access or licensing | Medium | High | Use public judgments and statutes; document provenance; avoid client data |
| Attack generation quality | Medium | High | Expert review every sample; reject implausible legal attacks |
| Scanner baselines too slow | Medium | Medium | Run early on a stratified subset; parallelise |
| Anonymity leak through public repo | High | High | Make repo private or anonymous mirror before submission |
| Page limit overrun | High | Medium | Freeze experiments by week 5; move details to appendix or supplemental |
| ICAIL rejects as "security, not law" | Medium | High | Lead with legal harm and professional responsibility; add legal background per category |

## 10. Submission Checklist

- [ ] ACM `sigconf`, 10 pages including references (or 5-page short paper)
- [ ] Double-anonymous PDF; paper ID replaces authors
- [ ] No acknowledgements or identifying URLs
- [ ] Explicit novel-contribution statement
- [ ] Related work covers ICAIL, JURIX, and *AI & Law* journal
- [ ] Authentic legal data with provenance
- [ ] Qualified legal annotators and inter-annotator agreement
- [ ] At least one open-weights baseline
- [ ] Anonymous code/data/prompt repository
- [ ] No arXiv or SSRN preprint before 19 April 2027
- [ ] At least one author available to present in Vienna
