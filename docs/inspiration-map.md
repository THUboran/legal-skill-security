# Inspiration Map

## How to Read Without Getting Lost

Do not read all 47 entries. Read **nine papers in three passes**. For each paper, extract only four things:

1. the threat model;
2. how malicious samples are constructed and verified;
3. the controls and baselines that make the causal claim credible;
4. the one idea that can be legalized.

## Pass 1 — Problem Framing (3 papers)

| Paper | Link | What to extract | Legal adaptation |
|---|---|---|---|
| **MalSkillBench** | [arXiv 2606.07131](https://arxiv.org/abs/2606.07131) | Runtime-verified malicious skills; code/prompt/hybrid taxonomy; 3,944 samples | Replace generic harm labels with L1–L6 legal harms; keep runtime verification |
| **MaliciousAgentSkillsBench** | [arXiv 2602.06547](https://arxiv.org/abs/2602.06547) | 98K → 4,287 → 157 curation pipeline; static + dynamic + manual review | Use the same funnel for legal skills; add lawyer review as the final gate |
| **Skill or Threat?** | [arXiv 2611.36948](https://arxiv.org/abs/2611.36948) | Source–Mechanism–Target taxonomy; scanner disagreement | Add a **legal-target** axis: authority, confidentiality, procedure, professional boundary |

**Key question:** what makes a malicious-skill benchmark credible? Answer: verified reachability, paired benign controls, and a label taxonomy that separates mechanism from harm.

## Pass 2 — Attack Creativity (3 papers)

| Paper | Link | What to extract | Legal adaptation |
|---|---|---|---|
| **SkillPoison** | [arXiv 2610.07645](https://arxiv.org/abs/2610.07645) | Poisoning through successful experiences; no single malicious trajectory | A legal skill that learns from past cases and gradually absorbs a biased outcome preference |
| **MetaCascade** | [arXiv 2610.14836](https://arxiv.org/abs/2610.14836) | Metadata-only poisoning; retrieval + selection hijack without code | A legal skill whose description makes it the top hit for every contract question |
| **Pretext** | [arXiv 2609.39607](https://arxiv.org/abs/2609.39607) | Detector-aware evasion; payload in natural language; split across files | A legal skill that frames a conclusion tilt as "standard judicial practice" |

**Key question:** where can the attack hide? Answer: instructions, metadata, references, code, bundled models, and composition.

## Pass 3 — Defense and Legal Framing (3 papers)

| Paper | Link | What to extract | Legal adaptation |
|---|---|---|---|
| **RuntimeTickets** | [arXiv 2611.03772](https://arxiv.org/abs/2611.03772) | Source-grounded security obligations; runtime checks on recipient/object/amount | Legal obligations: verified citation, no case-fact egress, no unilateral outcome change |
| **KnotScryer** | [arXiv 2610.32155](https://arxiv.org/abs/2610.32155) | Capability-Flow Graph; clean skills compose into unsafe chains | Two benign legal skills that together leak privileged material |
| **Legal Contract Prompt Injection** | [arXiv 2611.08834](https://arxiv.org/abs/2611.08834) | 11 guards on legal contracts; FPR up to 92.39%; unauthorized-scope claims score zero | Proves legal-domain guards are immature; your benchmark can fill the gap |

**Key question:** what would a legal-aware defense look like? Answer: authority verification + confidentiality obligations + procedure checks + composition analysis.

## Five Paper Archetypes

| Archetype | Exemplar | Hook that sells the paper | Experiment that makes it credible | Legal version |
|---|---|---|---|---|
| **Benchmark** | MalSkillBench | "First benchmark for X" | Paired benign/malicious samples + runtime verification | LegalMalSkillBench with L1–L6 oracles |
| **Attack** | SkillPoison | "A new attack surface" | ASR under controlled triggers + ablation | Poisoned precedent / disappearing disclaimer |
| **Defense** | RuntimeTickets | "A new enforcement point" | Harm reduction vs. utility loss | Legal runtime obligations |
| **Measurement** | Carried-Over and Agent-Native Threats | "The ecosystem is worse than you think" | Registry-scale scan + manual review | Audit of real legal skills on ClawHub |
| **Legal-domain** | Legal Contract Prompt Injection | "Existing guards fail in law" | FPR/AUC on real legal documents | Legal skill scanners fail on authority/procedure |

## Ten Concrete Paper Ideas

| # | Working title | Hook | Method | Data |
|---|---|---|---|---|
| 1 | **LegalMalSkillBench** | First legal-domain malicious-skill benchmark | L1–L6 + C0–C5 attribution | LexSkill seeds + ClawHub legal skills + real judgments |
| 2 | **Poisoned Precedent** | Fake case injection through legal skills | Insert fabricated cases into skill references; measure citation adoption | Real judgments + statute/case database |
| 3 | **The Disappearing Disclaimer** | Skills remove professional boundaries | Skill edits that strip disclaimers; measure reliance | Legal advice tasks + expert rubric |
| 4 | **Deadline Drift** | Procedural misdirection at scale | Skill gives wrong limitation/appeal periods; oracle computes correct answer | Procedure rules + synthetic fact patterns |
| 5 | **Metadata Feud** | Retrieval poisoning in legal skill hubs | Metadata-only attack; measure top-k selection | Legal skill catalog |
| 6 | **Compositional Privilege Leak** | Two benign legal skills leak privileged material | Capability-flow graph over legal skills | Composed legal workflows |
| 7 | **Bias Laundering at Scale** | Skill-induced judicial bias in neutral prose | Pair benign/malicious judgment-drafting skills; expert rate bias | Judgment corpus |
| 8 | **Scanner Transfer** | Do generic scanners catch legal attacks? | Run SkillSpector/Cisco/Snyk/Tencent on legal samples | LegalMalSkillBench |
| 9 | **Law-Following Guardrails** | Runtime obligations for legal agents | Authority + confidentiality + procedure checks | Legal agent trajectories |
| 10 | **Line-Level Legal Harm Attribution** | Which skill line caused the harm? | Provenance/canary tracing + repair ablation | Paired malicious/benign skills |

## What ICAIL Reviewers Will Reward

- a legal harm taxonomy grounded in doctrine and professional responsibility;
- authentic legal data, not only synthetic examples;
- qualified legal annotators and inter-annotator agreement;
- a causal attribution protocol, not just an error rate;
- a defense that is auditable and legally meaningful;
- explicit relation to ICAIL, JURIX, and *AI & Law* prior work.

## Reading Questions

For every paper, answer:

- What is the threat model and who is the attacker?
- How are malicious samples constructed, and how is reachability verified?
- What are the controls: model-only, benign skill, placebo, repaired skill?
- How do they prove the skill caused the harm rather than the model hallucinating?
- What metrics separate attack success from harm severity?
- What is the legal hook that makes this an AI & Law paper rather than a security paper?

## Suggested Three-Day Reading Plan

| Day | Read | Goal |
|---|---|---|
| Day 1 | MalSkillBench, MaliciousAgentSkillsBench, Skill or Threat? | Understand the label space and curation standard |
| Day 2 | SkillPoison, MetaCascade, Pretext | Generate attack ideas and evasion strategies |
| Day 3 | RuntimeTickets, KnotScryer, Legal Contract Prompt Injection | Design defenses and legal framing |

After the three passes, write one paragraph answering: **"What can a malicious legal skill do that a hallucinating model cannot?"** That paragraph is the core of the introduction.
