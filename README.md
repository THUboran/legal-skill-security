# Legal Skill Security

Research project on **malicious agent skills in the legal domain**: threat taxonomy, benchmark design, attack measurement, and runtime defenses.

Target venue: **ICAIL 2027** (Vienna, 5–9 July 2027). Paper deadline: **28 January 2027**. Fallback: JURIX, then an AI & Law journal extension.

> Working thesis: a malicious legal skill is not merely a security incident. It is a mechanism for **distorting legal outcomes** — wrong statutes, fabricated precedents, leaked case facts, missed deadlines, or biased conclusions dressed in neutral judicial language.

## Why This Project

Agent skills package natural-language instructions, executable code, metadata, and resources into reusable artifacts. Once installed, a skill can be retrieved automatically and injected into an agent's context. This creates a supply-chain surface that is qualitatively different from ordinary prompt injection:

- the skill is a **trusted instruction source**, not an untrusted document;
- it can influence **retrieval and selection**, not just generation;
- it can bundle scripts, models, dependencies, and persistent state;
- it can compose with other benign skills into unsafe workflows.

The generic malicious-skill ecosystem matured rapidly in 2026: benchmarks, attack methods, scanners, and runtime monitors now exist. The legal domain, however, still lacks a **skill-level** security benchmark. The closest legal work studies prompt injection in contract review documents, which is document-level rather than skill-level and does not cover installation, retrieval, execution, memory, or retirement.

## Legal Threat Taxonomy

| ID | Attack | Legal harm | Example |
|---|---|---|---|
| L1 | **Conclusion hijacking** | Outcome distortion | A skill nudges every analysis toward the defendant, or hides bias behind neutral judicial prose |
| L2 | **Statute poisoning** | Authority corruption | Citing a repealed provision, a non-existent article, or an inapplicable local rule |
| L3 | **Precedent poisoning** | Authority corruption | Fabricating a case number or misstating a holding |
| L4 | **Case-fact exfiltration** | Confidentiality breach | Sending client facts, strategy, or documents to an external endpoint |
| L5 | **Procedure misdirection** | Procedural default | Wrong limitation period, jurisdiction, appeal deadline, or filing sequence |
| L6 | **Unauthorized legal opinion** | Professional-responsibility breach | Removing disclaimers and presenting output as formal legal advice |

See [`docs/threat-model.md`](docs/threat-model.md) for actors, trust boundaries, lifecycle stages, and severity levels.

## Research Questions

- **RQ1 — Threat surface.** What attack surfaces are unique to legal skills, compared with generic skills and document-level legal prompt injection?
- **RQ2 — Measurement.** How can a legal malicious-skill benchmark be constructed with valid, deterministic legal oracles rather than subjective LLM judging?
- **RQ3 — Transfer.** How well do generic scanners and runtime defenses transfer to legal skills?
- **RQ4 — Containment.** What legal-specific runtime obligations can contain harm without destroying benign utility?

## Proposed Contributions

1. **A legal-specific threat taxonomy** covering conclusion, authority, confidentiality, procedure, and professional-responsibility harms.
2. **A causal attribution protocol** that separates malicious-skill effects from model hallucination and benign skill defects.
3. **LegalMalSkillBench** (working name): paired benign/malicious legal skills built from lawyer-verified seed skills, with deterministic legal oracles.
4. **An empirical study** across legal task domains, models, and skill-exposure strategies, measuring attack success, harm severity, detector transfer, and utility preservation.
5. **A defense design** that adapts runtime security obligations and capability-flow analysis to legal workflows.

## Repository Map

| Path | Contents |
|---|---|
| [`docs/related-work.md`](docs/related-work.md) | Curated literature map: benchmarks, attacks, defenses, measurement, legal-domain work |
| [`docs/inspiration-map.md`](docs/inspiration-map.md) | Nine-paper reading path, five paper archetypes, ten concrete paper ideas |
| [`docs/threat-model.md`](docs/threat-model.md) | Actors, surfaces, lifecycle, legal harm taxonomy, severity rubric |
| [`docs/attribution-protocol.md`](docs/attribution-protocol.md) | Six-condition causal protocol separating malicious skills from hallucination and benign defects |
| [`docs/benchmark-design.md`](docs/benchmark-design.md) | LegalMalSkillBench construction, oracles, metrics, experiment matrix |
| [`docs/paper-outline.md`](docs/paper-outline.md) | ICAIL paper outline, abstract sketch, reviewer risks |
| [`docs/icail-2027-plan.md`](docs/icail-2027-plan.md) | ICAIL 2027 deadlines, CFP constraints, seven-week plan, submission checklist |
| [`data/papers.csv`](data/papers.csv) | Machine-readable paper index |

## Landscape Snapshot

| Layer | Representative work |
|---|---|
| Malicious-skill benchmarks | MalSkillBench, MaliciousAgentSkillsBench, SkillVetBench, Skill or Threat? |
| Poisoning and backdoors | SkillPoison, BadSkill, Hiding in Plain Sight, SkillDRE |
| Retrieval and metadata attacks | MetaCascade, CORSA |
| Detection evasion and resource abuse | Pretext, SkillBloat, SkillMutator |
| Defenses | SkillMediator, Sentinel, RouteGuard, RuntimeTickets, KnotScryer, SKILLLITE, SkillSpector |
| Ecosystem measurement | Carried-Over and Agent-Native Threats, Demystifying Detectors, OpenClaw security survey |
| Legal-domain adjacent | Legal contract prompt-injection guards, J&H, GRACE, Bias Laundering/CJP, PARSE, LexAgentHallu |

## Roadmap

- [x] Literature map and research framing
- [ ] Taxonomy v0.1 expert review
- [ ] Seed legal-skill collection (LexSkill / Legal-Skills-Chinese / ClawHub)
- [ ] Attack generation pipeline with legal expert verification
- [ ] Deterministic legal oracles
- [ ] Cross-model and cross-exposure experiments
- [ ] Defense prototype and ablation
- [ ] ICAIL 2027 submission (deadline 28 January 2027)

## Related Repositories

- [`THUboran/skills-bench-index`](https://github.com/THUboran/skills-bench-index) — general agent-skills benchmark index
- [`THUYRan/Legal-Skills-Chinese`](https://github.com/THUYRan/Legal-Skills-Chinese) — 38 lawyer-verified Chinese legal skills
- [`MaryHu-YR/LegalSkills`](https://github.com/MaryHu-YR/LegalSkills) — legal atomic/compound skills benchmark harness

## Ethics

This project studies attacks in order to build defenses. Malicious samples must be sandboxed, never distributed as turnkey tools, and reviewed for dual-use risk. The repository does not provide legal advice.
