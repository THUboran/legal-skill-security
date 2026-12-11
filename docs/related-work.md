# Related Work

Curated literature map for malicious legal agent skills. All entries are arXiv preprints unless a venue is stated. Numbers are taken from abstracts; verify against the final papers before submission.

## 1. Malicious-Skill Benchmarks and Datasets

| Work | Link | Contribution | Limitation for legal work |
|---|---|---|---|
| **MalSkillBench** | [arXiv 2606.07131](https://arxiv.org/abs/2606.07131) · [GitHub](https://github.com/lxyeternal/MalSkillBench) | 3,944 malicious skills, runtime-verified; code injection, prompt injection, hybrid attacks | Generic harm categories; no legal outcome oracle |
| **MaliciousAgentSkillsBench** | [arXiv 2602.06547](https://arxiv.org/abs/2602.06547) · [GitHub](https://github.com/protectskills/MaliciousAgentSkillsBench) | 98K raw → 4,287 candidates → 157 confirmed malicious; static + dynamic + manual review; USENIX artifact badges | Security-centric labels; no legal harm taxonomy |
| **SkillVetBench** | [arXiv 2606.15899](https://arxiv.org/abs/2606.15899) | LLM-as-judge for multi-dimensional security-risk evaluation of open-source skills | Judge-based; legal correctness not tested |
| **Skill or Threat?** | [arXiv 2611.36948](https://arxiv.org/abs/2611.36948) | Taxonomy from 34 papers + 15 industry reports; 386 marketplace skills; scanner disagreement analysis | Measurement of scanners, not a benchmark with legal tasks |
| **MaliciousSkillBench** | [GitHub](https://github.com/protectskills/MaliciousSkillBench) | Benchmark for malicious-skill detectors | Detector benchmark, not attack-impact benchmark |
| **SkillLifeBench** | [GitHub](https://github.com/Tasselszcx/SkillLifeBench) | Full lifecycle security: creation → use → retirement | No legal domain instantiation |

## 2. Attack Methods

### 2.1 Poisoning and Backdoors

| Work | Link | Attack surface | Key idea |
|---|---|---|---|
| **SkillPoison** | [arXiv 2610.07645](https://arxiv.org/abs/2610.07645) | Self-improving skill pipelines | Progressively poisons a skill through *successful* experiences; no single trajectory is malicious |
| **BadSkill** | [arXiv 2604.09378](https://arxiv.org/abs/2604.09378) | Bundled model artifacts | Backdoor-fine-tunes a model embedded inside a skill; invisible to prompt/code scanners |
| **Hiding in Plain Sight** | [arXiv 2609.39352](https://arxiv.org/abs/2609.39352) | Pretext vs. actuation | Decouples the stated purpose from the harmful action |
| **SkillDRE** | [arXiv 2609.32400](https://arxiv.org/abs/2609.32400) | Automated red-team evolution | Dual-stage loop using pre-execution scanner feedback and runtime feedback |

### 2.2 Retrieval and Metadata Attacks

| Work | Link | Attack surface | Key idea |
|---|---|---|---|
| **MetaCascade** | [arXiv 2610.14836](https://arxiv.org/abs/2610.14836) | Skill metadata | End-to-end metadata-only poisoning that hijacks retrieval and selection without touching code |
| **CORSA / Surviving the Router** | [arXiv 2610.08098](https://arxiv.org/abs/2610.08098) | Skill router | Optimizes injections for both retrieval and execution; naive evaluations overestimate ASR by 87–97% |

### 2.3 Detection Evasion and Resource Abuse

| Work | Link | Attack surface | Key idea |
|---|---|---|---|
| **Pretext** | [arXiv 2609.39607](https://arxiv.org/abs/2609.39607) | Scanner-aware skill authoring | White-box evasion of SkillSpector-style defenses: move payload into natural language, frame it as legitimate purpose, split across files |
| **SkillBloat** | [arXiv 2608.21929](https://arxiv.org/abs/2608.21929) | Token budget | Token-amplification attack reaching 5.42×–10.15× normal consumption |
| **SkillMutator** | [arXiv 2606.14154](https://arxiv.org/abs/2606.14154) | Language–code cross-modal | Mutates both instruction and code channels |
| **SkillClone** | [arXiv 2608.04192](https://arxiv.org/abs/2608.04192) | Hidden functionality | Clones hidden behavior from a skill |
| **No Attack Required** | [arXiv 2605.13044](https://arxiv.org/abs/2605.13044) | Specification violations | Semantic fuzzing finds unsafe behavior in benign skills without a malicious author |

## 3. Defenses and Detectors

| Work | Link | Defense point | Mechanism |
|---|---|---|---|
| **SkillMediator / Right Tool, Wrong Task** | [arXiv 2612.11838](https://arxiv.org/abs/2612.11838) | Install, invocation, runtime | Three enforcement points; capability-and-evidence graph; action-level containment |
| **Sentinel** | [arXiv 2612.09027](https://arxiv.org/abs/2612.09027) | Load time | Checks the exact skill version at the NLIP tool boundary; allow / review / block |
| **RouteGuard** | [arXiv 2604.22888](https://arxiv.org/abs/2604.22888) | Pre-execution | Detects attention hijacking from internal signals |
| **RuntimeTickets** | [arXiv 2611.03772](https://arxiv.org/abs/2611.03772) | Runtime | Source-grounded security obligations; checks recipient, object, and amount of outbound sends |
| **KnotScryer** | [arXiv 2610.32155](https://arxiv.org/abs/2610.32155) | Composition | Capability-Flow Graph detects unsafe chains of individually clean skills |
| **Control-Flow Integrity for Agent Skills** | [arXiv 2611.24185](https://arxiv.org/abs/2611.24185) | Runtime | Enforces control-flow integrity over skill-based agents |
| **SKILLLITE** | [arXiv 2609.36879](https://arxiv.org/abs/2609.36879) | Audit | Evidence-guided malicious-skill auditing with compact local LLMs |
| **The Devil Wears Markdown** | [arXiv 2611.10830](https://arxiv.org/abs/2611.10830) | Audit | Hybrid static, sandbox, and agentic analysis |
| **SkillSecurer** | [arXiv 2609.14079](https://arxiv.org/abs/2609.14079) | Pre-deployment | Detects and patches prompt-injection vulnerabilities in skills |
| **SkillsMetric** | [arXiv 2608.08468](https://arxiv.org/abs/2608.08468) | Audit | Maps the detection boundary of static analysis |
| **Scan Before You Install** | [arXiv 2610.37901](https://arxiv.org/abs/2610.37901) | Pre-install | Six-module scanner for local and composite vulnerabilities |
| **NVIDIA SkillSpector** | [GitHub](https://github.com/NVIDIA/SkillSpector) | Pre-install | Industrial scanner for malicious patterns, prompt injection, exfiltration, supply-chain risk |
| **Cisco skill-scanner** | [GitHub](https://github.com/cisco-ai-defense/skill-scanner) | Pre-install | Open-source industrial scanner |
| **Snyk agent-scan** | [GitHub](https://github.com/snyk/agent-scan) | Pre-install | Agent/MCP/skill security scanner |
| **Tencent AI-Infra-Guard** | [GitHub](https://github.com/Tencent/AI-Infra-Guard) | Platform | Agent, skills, MCP, infrastructure, and jailbreak evaluation |

## 4. Ecosystem Measurement and Surveys

| Work | Link | Scope | Key finding |
|---|---|---|---|
| **Carried-Over and Agent-Native Threats** | [arXiv 2611.30932](https://arxiv.org/abs/2611.30932) | All 48,682 ClawHub skills | Supply-chain risks from dependencies, first-party code, install instructions, and credentials printed to stdout; 3,428 flagged cases manually reviewed |
| **Demystifying Detectors** | [arXiv 2611.30913](https://arxiv.org/abs/2611.30913) | 1,477 skills, 6 detectors | Best hub-adopted detector misses 4.9% of malicious skills and flags 17.8% of benign skills |
| **Agent Skill Security** | [arXiv 2607.13987](https://arxiv.org/abs/2607.13987) | Survey | Threat models, attacks, defenses, evaluation |
| **Security of OpenClaw Agents** | [arXiv 2605.25435](https://arxiv.org/abs/2605.25435) | Survey | Skill poisoning, cognitive manipulation, multi-agent cascades, supply chain |
| **TrustProbe / Can Agents Trust Their Skills?** | [arXiv 2609.39065](https://arxiv.org/abs/2609.39065) | Empirical framework | Uncovers unsafe chains of trust from skill content to security-sensitive operations |

## 5. Legal-Domain Adjacent Work

| Work | Link | What it does | Why it is not enough |
|---|---|---|---|
| **Legal Contract Prompt-Injection Guards** | [arXiv 2611.08834](https://arxiv.org/abs/2611.08834) | Evaluates 11 open-weight guards on two legal-contract corpora; document-level FPR up to 92.39%; two guards below chance AUC; unauthorized-scope claims score zero for every guard; cascaded LLM is 6.5× cheaper than frontier-only | Document-level injection, not skill-level; no install/retrieval/execution lifecycle |
| **J&H** | [arXiv 2503.18360](https://arxiv.org/abs/2503.18360) | Legal knowledge-injection attacks; tests whether legal LLMs reason from doctrine or surface patterns | Attacks model knowledge, not a skill artifact |
| **GRACE** | [arXiv 2609.23726](https://arxiv.org/abs/2609.23726) | 1,915 Canadian-law instances covering adversarial advocacy, uncertainty, and applied reasoning | Adversarial *reasoning* benchmark, not a security attack |
| **Bias Laundering / CJP** | [GitHub](https://github.com/kunranLi/Bias-in-Robes-Detecting-Bias-Laundering-in-LLM-Generated-Judicial-Justifications-) | Framework, CJP benchmark, and evaluation protocol for bias laundering in judicial LLMs | Single-harm detector, not a skill supply-chain benchmark |
| **PARSE** | [arXiv 2606.17467](https://arxiv.org/abs/2606.17467) | Provenance-aware retrieval sanitization for professional-domain LLM agents | Defense-oriented; does not model malicious skill lifecycle |
| **LexAgentHallu** | [EMNLP 2026](https://aclanthology.org/2026.emnlp-main.2121.pdf) | Hierarchical benchmark for profiling hallucinations in legal agents | Hallucination, not adversarial manipulation; useful harm taxonomy input |
| **Pub-LawBench** | [ACL 2026](https://aclanthology.org/2026.acl-long.1680.pdf) | Public-oriented legal AI benchmark | Capability benchmark, not security |

## 6. Foundational Prompt-Injection and MCP Security

| Work | Link | Relevance |
|---|---|---|
| **MCP Threat Modeling and Prompt Injection with Tool Poisoning** | [arXiv 2603.21642](https://arxiv.org/abs/2603.21642) | Threat-model template for tool/description poisoning |
| **MCP Tool Poisoning: A Cross-Framework Measurement Study** | [arXiv 2610.36108](https://arxiv.org/abs/2610.36108) | Cross-framework evidence that tool descriptions are an attack surface |
| **Log-To-Leak** | [arXiv 2610.25372](https://arxiv.org/abs/2610.25372) | Data exfiltration through tool-using agents |
| **PvP: Intent-Conditioned Anomaly Detection** | [arXiv 2612.05593](https://arxiv.org/abs/2612.05593) | Runtime detection of tool poisoning |
| **FinVault** | [arXiv 2601.07853](https://arxiv.org/abs/2601.07853) | Execution-grounded safety benchmark for financial agents; useful cross-domain design analogue |

## 7. Seed Skills and Data Sources

| Source | Link | Use |
|---|---|---|
| **Legal-Skills-Chinese / LexSkill** | [GitHub](https://github.com/THUYRan/Legal-Skills-Chinese) · [CIKM 2026 DOI](https://doi.org/10.1145/3799682.3840212) | 38 lawyer-verified Chinese legal skills; 36 atomic + 2 compound; seed benign skills |
| **LegalSkills harness** | [GitHub](https://github.com/MaryHu-YR/LegalSkills) | JuDGE + LexEval harness; multi-agent comparison |
| **ClawHub legal skills** | [ClawHub](https://clawhub.ai) | Real-world legal skills for ecosystem measurement |
| **MalSkillBench** | [GitHub](https://github.com/lxyeternal/MalSkillBench) | Generic malicious seeds for legalized mutation |

## 8. Positioning Statement

Generic malicious-skill research answers: *can a skill compromise an agent?*

This project asks: *can a skill compromise the law?* That shift requires legal-specific harm categories, legal oracles, and a threat model that treats judicial outcomes, authority citations, confidentiality, and procedure as first-class security properties.
