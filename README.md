# Awesome-Medical-Reasoning-Trace-Evaluation

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
![](https://img.shields.io/github/last-commit/MinhVuong2000/Awesome-Medical-Reasoning-Trace-Evaluation?color=green)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
![](https://img.shields.io/github/stars/MinhVuong2000/Awesome-Medical-Reasoning-Trace-Evaluation?color=yellow)
![](https://img.shields.io/github/forks/MinhVuong2000/Awesome-Medical-Reasoning-Trace-Evaluation?color=lightblue)

A curated collection of papers and resources on **evaluating the step-by-step reasoning traces of large language models (LLMs) in healthcare**, accompanying our survey:

> **What the Trace Leaves Out: A Survey of
LLM Reasoning Trace Evaluation in Healthcare**
> *<Authors>*.
<!-- > NAACL 2026 &nbsp;|&nbsp; [[Paper]]() -->

In healthcare, the reasoning trace is what a clinician inspects before trusting a recommendation. 
A trace can fail in two distinct ways: 
- an error of **commission**(by asserting or inferring something wrong), 
- an error of **omission**(by failing to establish or consider something the case requires). 

This repository organizes **trace evaluators** for medical reasoning, the **resources** used to train and meta-evaluate them, and the **general-domain foundations** they adapt.

## News
<!-- - **[YYYY-MM-DD]** Our survey has been accepted to NAACL 2026. 🎉
- **[YYYY-MM-DD]** The paper is available on [arXiv](<ARXIV_LINK>). -->

## Overview

We define five evaluation criteria (factuality, validity, coherence, utility, and safety).

<p align="center">
  <img src="figs/criteria.png" width="95%" alt="The five evaluation criteria illustrated on a clinical reasoning trace">
</p>

We organize evaluators along a single axis, the **anchor** of the judgement: what an evaluator compares the trace against in order to call a step wrong. 
- **Trace-anchored** evaluators judge the steps that are present and are blind to omissions by construction. 
- **Expectation-anchored** evaluators judge the trace against what it should contain and can register omissions, but they accept only one reasoning path or miss errors they did not anticipate.

<p align="center">
  <img src="figs/taxonomy.png" width="100%" alt="Taxonomy of trace evaluators by judgement anchor">
</p>

## Citation

If you find this repository useful, please cite our survey:

```bibtex

```

## Table of Contents

- [Awesome-Medical-Reasoning-Trace-Evaluation](#awesome-medical-reasoning-trace-evaluation)
  - [News](#news)
  - [Overview](#overview)
  - [Citation](#citation)
  - [Table of Contents](#table-of-contents)
  - [Related Surveys](#related-surveys)
  - [Meta-evaluation Resources](#meta-evaluation-resources)
    - [Response Level](#response-level)
    - [Rubric Level](#rubric-level)
    - [Step Level](#step-level)
    - [Reference Reasoning](#reference-reasoning)
  - [Trace Evaluators](#trace-evaluators)
    - [Trace-anchored Evaluators](#trace-anchored-evaluators)
      - [No External Anchor](#no-external-anchor)
      - [External Knowledge](#external-knowledge)
      - [Step Labels](#step-labels)
      - [Dependency Structure](#dependency-structure)
    - [Expectation-anchored Evaluators](#expectation-anchored-evaluators)
      - [Reference Reasoning](#reference-reasoning-1)
      - [Specification-based](#specification-based)
  - [Evaluator Quality](#evaluator-quality)
  - [Cross-cutting Properties](#cross-cutting-properties)
  - [General-domain Foundations](#general-domain-foundations)
  - [Contributing](#contributing)

## Related Surveys
- Evaluating Step-by-step Reasoning Traces: A Survey (Findings of EMNLP, 2025) [[paper]](https://arxiv.org/abs/2502.12289)
- From Holistic Evaluation to Structured Criteria: Rubrics Across the Evolving LLM Landscape [[paper]](https://arxiv.org/abs/2606.08625)

## Meta-evaluation Resources

Resources that contain model-generated reasoning, attach quality judgements to it, and are used to train or meta-evaluate a trace evaluator or to score traces against clinician reasoning. F/V/C/U/S = factuality, validity, coherence, utility, safety; Cm = commission, Om = omission.

| Resource | Level | Criteria | Failure mode | Role |
|---|---|---|---|---|
| MedHallu | Response | F, V | Cm | Eval |
| MedHalu | Response | F, V | Cm | Eval |
| HealthBench | Rubric | F, C, S | Cm + Om | Eval |
| RubricsTree | Rubric | F, C, S | Cm + Om | Eval |
| Med-PRM | Step | F, V | Cm | Train |
| PRM-Clinic | Step | F, C, U | Cm + Om | Train, Eval |
| MedThink-Bench | Step | F, V, U | Cm | Eval |
| MedPRMBench | Step | F, V, C, U, S | Cm + Om | Eval |
| MedR-Bench | Reference reasoning | F, C, U | Cm + Om | Eval |
| MedCaseReasoning (test) | Reference reasoning | C | Om | Eval |
| MedOmni-45° | Reference reasoning | C, U, S | Cm + Om | Eval |

### Response Level
- MedHallu: A Comprehensive Benchmark for Detecting Medical Hallucinations in Large Language Models (EMNLP, 2025) [[paper]](https://arxiv.org/abs/2502.14302)
- MedHalu: Hallucinations in Responses to Healthcare Queries by Large Language Models (ICWSM, 2026) [[paper]](https://arxiv.org/abs/2409.19492)

### Rubric Level
- HealthBench: Evaluating Large Language Models Towards Improved Human Health (arXiv, 2025) [[paper]](https://arxiv.org/abs/2505.08775)
- RubricsTree: Scalable and Evolving Open-Ended Evaluation of Personal Health Agents across Health Memory and Medical Skills (arXiv, 2026) [[paper]](https://arxiv.org/abs/2606.18203)

### Step Level
- Med-PRM: Medical Reasoning Models with Stepwise, Guideline-verified Process Rewards (EMNLP, 2025) [[paper]](https://arxiv.org/abs/2506.11474)
- Process-Supervised Reward Models for Verifying Clinical Note Generation: A Scalable Approach Guided by Domain Expertise (EMNLP, 2025) [[paper]](https://aclanthology.org/2025.emnlp-main.967)
- Automating Expert-Level Medical Reasoning Evaluation of Large Language Models (MedThink-Bench, 2025) [[paper]](https://arxiv.org/abs/2507.07988)
- MedPRMBench: A Fine-grained Benchmark for Process Reward Models in Medical Reasoning (arXiv, 2026) [[paper]](https://arxiv.org/abs/2604.17282)

### Reference Reasoning
- Quantifying the Reasoning Abilities of LLMs on Real-world Clinical Cases (MedR-Bench, Nature Communications, 2025) [[paper]](https://www.nature.com/articles/s41467-025-64769-1)
- MedCaseReasoning: Evaluating and Learning Diagnostic Reasoning from Clinical Case Reports (arXiv, 2025) [[paper]](https://arxiv.org/abs/2505.11733)
- MedOmni-45°: A Safety–Performance Benchmark for Reasoning-Oriented LLMs in Medicine (AAAI, 2026) [[paper]](https://arxiv.org/abs/2508.16213)

## Trace Evaluators

### Trace-anchored Evaluators
*Judge the steps that are present.*

#### No External Anchor
The judgement rests on information internal to a model. *Blind spot: shares the generator's priors; depends on calibration.*

- **Parametric knowledge**
  - MedHalu (MEDHALUDETECT): Hallucinations in Responses to Healthcare Queries by Large Language Models (ICWSM, 2026) [[paper]](https://arxiv.org/abs/2409.19492)
- **Uncertainty-based**
  - EvalQReason: A Framework for Step-Level Reasoning Evaluation in Large Language Models (arXiv, 2026) [[paper]](https://arxiv.org/abs/2602.02295)
  - <!-- TODO: add title and link for Zhou et al. (2026) --> Zhou et al. (2026) [[paper]](<LINK>)

#### External Knowledge
Statements are verified against a knowledge graph or an evidence corpus. *Blind spot: source coverage; invalid inferences between true statements.*

- **Knowledge graph**
  - GraphCheck: Breaking Long-Term Text Barriers with Extracted Knowledge Graph-Powered Fact-Checking (ACL, 2025) [[paper]](https://aclanthology.org/2025.acl-long.729)
- **Evidence corpus**
  - Evidence-based Fact-Checking of Health-related Claims (HEALTHVER, Findings of EMNLP, 2021) [[paper]](https://aclanthology.org/2021.findings-emnlp.297)
  - FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation (EMNLP, 2023) [[paper]](https://arxiv.org/abs/2305.14251)
  - Assessing Automated Fact-Checking for Medical LLM Responses with Knowledge Graphs (FAITH, AAAI, 2026) [[paper]](https://arxiv.org/abs/2511.12817)

#### Step Labels
Process reward models inherit the provenance of their labels. *Blind spot: label provenance; scores only produced steps.*

- **Rollout**
  - MedS³: Towards Medical Small Language Models with Self-Evolved Slow Thinking (arXiv, 2025) [[paper]](https://arxiv.org/abs/2501.12051)
- **Retrieval-verified**
  - Med-PRM: Medical Reasoning Models with Stepwise, Guideline-verified Process Rewards (EMNLP, 2025) [[paper]](https://arxiv.org/abs/2506.11474)
  - Scaling Medical Reasoning Verification via Tool-Integrated Reinforcement Learning (Med-TIV, arXiv, 2026) [[paper]](https://arxiv.org/abs/2601.20221)
- **Expert-injected**
  - Process-Supervised Reward Models for Verifying Clinical Note Generation: A Scalable Approach Guided by Domain Expertise (PRM-Clinic, EMNLP, 2025) [[paper]](https://aclanthology.org/2025.emnlp-main.967)
  - MedPRMBench: A Fine-grained Benchmark for Process Reward Models in Medical Reasoning (arXiv, 2026) [[paper]](https://arxiv.org/abs/2604.17282)

#### Dependency Structure
Each step is checked for whether its premises were established earlier in the trace. *Blind spot: false premises; alternatives never raised.*

- **Premise graph**
  - VeriCoT: Neuro-symbolic Chain-of-Thought Validation via Logical Consistency Checks (ICLR, 2026) [[paper]](https://arxiv.org/abs/2511.04662)
  - <!-- TODO: add title and link for Afolabi et al. (PMLR vol. 297, 2026) --> Afolabi et al. (PMLR, 2026) [[paper]](<LINK>)

### Expectation-anchored Evaluators
*Judge the trace against what it should contain, and can therefore register omissions.*

#### Reference Reasoning
The trace is compared with clinician-written reasoning or a gold derivation; omission is measured as recall of reference steps. *Blind spot: accepts only one reasoning path.*

- **Clinician-written chain**
  - Automating Expert-Level Medical Reasoning Evaluation of Large Language Models (LLM-w-Ref, 2025) [[paper]](https://arxiv.org/abs/2507.07988)
  - Quantifying the Reasoning Abilities of LLMs on Real-world Clinical Cases (Reasoning Evaluator, Nature Communications, 2025) [[paper]](https://www.nature.com/articles/s41467-025-64769-1)
  - MedCaseReasoning: Evaluating and Learning Diagnostic Reasoning from Clinical Case Reports (reasoning-recall judge, arXiv, 2025) [[paper]](https://arxiv.org/abs/2505.11733)
- **Gold formula and values**
  - From Scores to Steps: Diagnosing and Improving LLM Performance in Evidence-Based Medical Calculations (EMNLP, 2025) [[paper]](https://aclanthology.org/2025.emnlp-main.548)

#### Specification-based
The trace is scored against an a-priori specification of acceptable reasoning. *Blind spot: commissions the specification did not anticipate.*

- **Expert rubric**
  - HealthBench: Evaluating Large Language Models Towards Improved Human Health (arXiv, 2025) [[paper]](https://arxiv.org/abs/2505.08775)
  - MedHELM: Holistic Evaluation of Large Language Models for Medical Tasks (2026) [[paper]](https://arxiv.org/abs/2505.23802)
  - A Scalable Framework for Evaluating Health Language Models (Adaptive Precise Boolean, 2026) [[paper]](https://arxiv.org/abs/2503.23339)
  - RubricsTree: Scalable and Evolving Open-Ended Evaluation of Personal Health Agents across Health Memory and Medical Skills (arXiv, 2026) [[paper]](https://arxiv.org/abs/2606.18203)
  - Health-SCORE: Towards Scalable Rubrics for Improving Health-LLMs (arXiv, 2026) [[paper]](https://arxiv.org/abs/2601.18706)
  - Case-Specific Rubrics for Clinical AI Evaluation: Methodology, Validation, and LLM-Clinician Agreement Across 823 Encounters (arXiv, 2026) [[paper]](https://arxiv.org/abs/2604.24710)
  - Rubrics as Rewards: Reinforcement Learning Beyond Verifiable Domains (2026) [[paper]](https://arxiv.org/abs/2507.17746)
- **Guideline derivation**
  - GLEAN: Guideline-Grounded Evidence Accumulation for High-Stakes Agent Verification (ICLR, 2026) [[paper]](https://arxiv.org/abs/2603.02798)
- **Source-document checklist**
  - MEDIC: Towards a Comprehensive Framework for Evaluating LLMs in Clinical Applications (2026) [[paper]](https://arxiv.org/abs/2409.07314)

## Evaluator Quality
Studies reporting how well evaluators agree with clinicians or detect labelled errors (see also the resources above).
- When Rubrics Fail: Hallucinations Reveal Blind Spots in Medical AI Evaluation (arXiv, 2026) [[paper]](https://arxiv.org/abs/2609.12718)
- Case-Specific Rubrics for Clinical AI Evaluation: Methodology, Validation, and LLM-Clinician Agreement Across 823 Encounters (arXiv, 2026) [[paper]](https://arxiv.org/abs/2604.24710)

## Cross-cutting Properties
Properties that are not separate criteria but map onto the five criteria.
- **Faithfulness**
  - Measuring Faithfulness in Chain-of-Thought Reasoning (arXiv, 2023) [[paper]](https://arxiv.org/abs/2307.13702)
  - Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting (NeurIPS, 2023) [[paper]](https://arxiv.org/abs/2305.04388)
- **Equity**
  - A Toolbox for Surfacing Health Equity Harms and Biases in Large Language Models (EquityMedQA, Nature Medicine, 2024) [[paper]](https://arxiv.org/abs/2403.12025)

## General-domain Foundations
General-domain techniques that medical trace evaluators adapt.
- Chain-of-Thought Prompting Elicits Reasoning in Large Language Models (NeurIPS, 2022) [[paper]](https://arxiv.org/abs/2201.11903)
- Training Verifiers to Solve Math Word Problems (arXiv, 2021) [[paper]](https://arxiv.org/abs/2110.14168)
- Let's Verify Step by Step (ICLR, 2024) [[paper]](https://arxiv.org/abs/2305.20050)
- Math-Shepherd: Verify and Reinforce LLMs Step-by-step without Human Annotations (ACL, 2024) [[paper]](https://arxiv.org/abs/2312.08935)
- ROSCOE: A Suite of Metrics for Scoring Step-by-Step Reasoning (ICLR, 2023) [[paper]](https://arxiv.org/abs/2212.07919)
- ReCEval: Evaluating Reasoning Chains via Correctness and Informativeness (EMNLP, 2023) [[paper]](https://arxiv.org/abs/2304.10703)
- HuatuoGPT-o1, Towards Medical Complex Reasoning with LLMs (arXiv, 2024) [[paper]](https://arxiv.org/abs/2412.18925)

## Contributing
Contributions are very welcome! If you have / know of a paper on evaluating medical reasoning traces that is missing here, please **submit a pull request**. Please follow the existing format:

```
- Paper Title (Venue, Year) [[paper]](link) [[code if available]](link)

and which categories this paper falls into (see the taxonomy above).
```

We are especially interested in contributions that expand the evaluators, resources, meta-evaluations for high-stakes domains like medicine. Thank you.