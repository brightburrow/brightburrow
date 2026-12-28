# BrightBurrow Labs

Independent research lab working across **formal mathematics & quantum information (Lean 4)**, **translational genomics & rare-disease/oncology research**, **AI agent harnesses & verification benchmarks**, and **quantitative systems**.

🌐 [brightburrowlabs.com](https://brightburrowlabs.com) · ✉️ [research@brightburrowlabs.com](mailto:research@brightburrowlabs.com)

### Browse by Pillar

- **[Formal Proofs & Quantum Information](https://github.com/brightburrow?tab=repositories&q=topic%3Aformal-proofs)** — standalone Lean 4 proofs, LaTeX preprints, offline `./verify.sh`, Zenodo DOIs
- **[Biomedical & Translational Genomics](https://github.com/brightburrow?tab=repositories&q=topic%3Abiomedical-research)** — VUS prioritization & drug-repurposing dossiers, offline `./verify.sh`, Zenodo DOIs
- **[AI Agents, Benchmarks & Research Software](https://github.com/brightburrow?tab=repositories&q=topic%3Aagents-and-tools)** — agent workspaces, evaluation environments, verification toolkits & clinical analysis software
- **[Quantitative Systems](https://github.com/brightburrow?tab=repositories&q=topic%3Aquantitative-finance)** — reproducible backtesting & trend-following research
- **[All Original Repositories (excluding forks)](https://github.com/brightburrow?tab=repositories&type=source)**

---

## 1. Formal Proofs & Quantum Information

Each repository below ships standalone Lean 4 proofs (zero `sorry`, zero Mathlib), a LaTeX manuscript, SHA-256 manifests, and an offline `./verify.sh` pipeline archived on Zenodo. See each repository's README for its exact formalization scope and axiom audit.

| Repository | Summary | Zenodo (Concept DOI) |
| :--- | :--- | :--- |
| [**`clifford-p5-closure`**](https://github.com/brightburrow/clifford-p5-closure) | Unconditional 99% P^5 Inverse Theorem & O(1/ε)-query tolerant C^(4)_p tester for all odd primes, all-prime World-2 elimination & GSC_p closure (120 Lean 4 theorems) | [10.5281/zenodo.25639370](https://doi.org/10.5281/zenodo.25639370) |
| [**`desilva-generator-conj`**](https://github.com/brightburrow/desilva-generator-conj) | Complete qubit (n, k) dichotomy and universal all-prime refutation of De Silva's Generator-Conjugation Conjecture (45 Lean 4 theorems) | [10.5281/zenodo.25625992](https://doi.org/10.5281/zenodo.25625992) |
| [**`clifford-hierarchy-controlled-jump`**](https://github.com/brightburrow/clifford-hierarchy-controlled-jump) | Resolves Xu–Wang Open Problem 2 (linear Pauli periodicity at level 3), Ω(n) progress on Open Problem 3, and a sharp Open Problem 1 phase transition (cf. concurrent Eriksson 2026) | [10.5281/zenodo.25560102](https://doi.org/10.5281/zenodo.25560102) |
| [**`ppt-peres-diqkd`**](https://github.com/brightburrow/ppt-peres-diqkd) | Algebraic Lean 4 certificates for the Peres & Revised Peres Conjectures (I_3322, non-CHSH XOR, Vértesi–Brunner, Z-channel) | [10.5281/zenodo.25550095](https://doi.org/10.5281/zenodo.25550095) |
| [**`ppt-switch-private-capacity`**](https://github.com/brightburrow/ppt-switch-private-capacity) | Positive unassisted private capacity from a PPT entanglement-breaking quantum SWITCH (3 ≤ d_min ≤ 49, all-real D=63, rational Choi D=74) | [10.5281/zenodo.25543408](https://doi.org/10.5281/zenodo.25543408) |
| [**`werner-holevo-odd-rank`**](https://github.com/brightburrow/werner-holevo-odd-rank) | Optimal mixed-unitary decompositions of odd symmetric Werner–Holevo channels & UMEBs in infinite prime and composite dimensions | [10.5281/zenodo.25528396](https://doi.org/10.5281/zenodo.25528396) |
| [**`explicit-chsh-distillation-rate`**](https://github.com/brightburrow/explicit-chsh-distillation-rate) | Explicit dimension-free rates for CHSH one-way distillation & quantitative universal quadratic capacity criterion | [10.5281/zenodo.25514053](https://doi.org/10.5281/zenodo.25514053) |
| [**`qudit-depolarizing-c-lt-1`**](https://github.com/brightburrow/qudit-depolarizing-c-lt-1) | Lean 4-verified 3- and 4-use witnesses for q_th(d) > 1/2 - 0.99115/d for all d ≥ 2, breaking the c = 1 barrier (conditional on Goel's Dec 2026 quadratic criterion) | [10.5281/zenodo.25509514](https://doi.org/10.5281/zenodo.25509514) |

---

## 2. Biomedical & Translational Genomics Discoveries

Reproducible translational dossiers with gated statistical screens, prior-art audits (`PRIOR_ART.md`), SHA-256 manifests, and offline `./verify.sh` pipelines archived on Zenodo.

> **Computational hypotheses for research use only — not clinically validated and not medical advice.**

| Repository | Summary | Zenodo (Concept DOI) |
| :--- | :--- | :--- |
| [**`alphafold-kinome-phosphosite-vus`**](https://github.com/brightburrow/alphafold-kinome-phosphosite-vus) | Calibrated AlphaFold Kinome prioritization of 20 never-assayed germline Mendelian phosphosite-abolishing VUS across 19 non-oncology disease genes | [10.5281/zenodo.25720114](https://doi.org/10.5281/zenodo.25720114) |
| [**`pediatric-surfaceome-splice-atlas`**](https://github.com/brightburrow/pediatric-surfaceome-splice-atlas) | Pan-pediatric tumor-specific splice-isoform & surfaceome immunotherapy target atlas (CAR-T / ADC / VHH / TCR) | [10.5281/zenodo.25719591](https://doi.org/10.5281/zenodo.25719591) |
| [**`alphagenome-regulatory-vus`**](https://github.com/brightburrow/alphagenome-regulatory-vus) | Calibrated AlphaGenome 2 prioritization of 17 never-assayed non-splicing cis-regulatory ClinVar VUS across 7 dosage-sensitive clinical genes | [10.5281/zenodo.25672218](https://doi.org/10.5281/zenodo.25672218) |
| [**`mendelian-gof-repurposing`**](https://github.com/brightburrow/mendelian-gof-repurposing) | Four-gate clinical-pharmacology screen of 361 Mendelian gain-of-function targets yielding an off-patent pediatric bosutinib hypothesis (c-KIT/PDGFR-sparing) for HCK & FGR autoinflammatory Src-opathies | [10.5281/zenodo.25671828](https://doi.org/10.5281/zenodo.25671828) |
| [**`alphagenome-cryptic-splice-vus`**](https://github.com/brightburrow/alphagenome-cryptic-splice-vus) | Calibrated AlphaGenome 2 prioritization of 21 never-assayed cryptic-splice & ASO-amenable pseudoexon ClinVar VUS across 20 rare-disease & cancer genes | [10.5281/zenodo.25668296](https://doi.org/10.5281/zenodo.25668296) |
| [**`pediatric-repurposing-audit`**](https://github.com/brightburrow/pediatric-repurposing-audit) | Four-gate clinical-pharmacology audit of pediatric cancer screens (5 artifact benchmarks) & target-first DHODH/teriflunomide hypothesis in pediatric ALK+ ALCL | [10.5281/zenodo.25668922](https://doi.org/10.5281/zenodo.25668922) |

---

## 3. AI Agents, Benchmarks & Research Software

Engineering tooling, agent workspaces, evaluation environments, and research software — kept distinct from the standalone proof & discovery archives above.

| Repository | Role | Description |
| :--- | :--- | :--- |
| [**`second-look`**](https://github.com/brightburrow/second-look) | Research Software & Eval | Oncology multi-omic analysis, frontier treatment exploration & clinical verification tool *(research software — not medical advice)* |
| [**`raredx-agent`**](https://github.com/brightburrow/raredx-agent) | Agent Workspace | Token-efficient, model-switch-safe agent workspace & benchmark toolkit for OpenGoat Rare Diseases Map |
| [**`raredx-verifiers`**](https://github.com/brightburrow/raredx-verifiers) | RL / Eval Environment | Prime Intellect `verifiers.v1` taskset & deterministic verifier-guided repair evaluation environment |
| [**`agents4bio-agent`**](https://github.com/brightburrow/agents4bio-agent) | Agent Workspace | Format 0.4 compiler, headless LM Studio runner & offline benchmark suite for Agents for Biology |
| [**`lefttosolve-toolkit`**](https://github.com/brightburrow/lefttosolve-toolkit) | Certified Math & Agent CLI | Zero-dependency CLI, pure-stdlib dyadic interval & Krawczyk verification primitives, and solver playbooks for Left to Solve |
| [**`agy-gemini-handoff`**](https://github.com/brightburrow/agy-gemini-handoff) | Developer / MCP Tooling | Zero-dependency macOS Gemini Web handoff engine, CLI, and stdio MCP server for Antigravity |

---

## 4. Quantitative Systems

| Repository | Description |
| :--- | :--- |
| [**`ewma-volatility-breaker`**](https://github.com/brightburrow/ewma-volatility-breaker) | Open-source, reproducible trend-following research model combining a causal moving-average crossover with a three-condition Volatility Breaker |

---

<sub>**Note on forks:** Public forks (`open-math-agents`, `left-to-solve-biology`, `Agents4Bio`) are active PR staging forks for community research platforms and are excluded from the standalone catalog above.</sub>
