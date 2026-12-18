# Open-source tools to help you prepare

A curated list of open-source tools that help teams **investigate and prepare for**
AI-regulation readiness — evaluation, red-teaming, guardrails, PII detection,
fairness testing, and documentation. Using any of these does **not** make a system
compliant; they're building blocks for doing the work. Not legal advice.

Status as of 2026-08-04. Verify a project is still maintained before you rely on it.

## Behavioral evaluation & red-teaming
*Probe how a system actually behaves against your requirements.*

- **[ASSERT](https://github.com/responsibleai/ASSERT)** — Microsoft Responsible AI · MIT. Requirement-driven harness that generates behavior-specific test cases and runs them against models or traced agents. *Helps with: requirement-to-test traceability, high-risk testing evidence.*
- **[Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai)** — UK AI Safety Institute · MIT. Framework for building and running structured safety/capability evaluations. *Helps with: GPAI/systemic-risk model evaluation, NIST AI RMF Measure.*
- **[Petri](https://github.com/safety-research/petri)** — Anthropic alignment team / Meridian Labs · MIT. Automated alignment-auditing agent that probes a model across many scenarios. *Helps with: automated red-teaming evidence.*
- **[Bloom](https://github.com/safety-research/bloom)** — Anthropic alignment team · MIT. Auto-generates behavioral evals and quantifies how often a target behavior occurs. *Helps with: quantified behavioral measurement.*
- **[PyRIT](https://github.com/Azure/PyRIT)** — Microsoft AI Red Team · MIT. Toolkit for automating adversarial probing of generative AI. *Helps with: robustness/red-team testing.*
- **[garak](https://github.com/NVIDIA/garak)** — NVIDIA · Apache-2.0. LLM vulnerability scanner (jailbreaks, prompt injection, toxicity, leakage). *Helps with: security red-teaming.*
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — promptfoo, Inc. · MIT. Evaluate, compare, and red-team prompts/apps with reproducible suites. *Helps with: CI safety-regression evidence.*
- **[Giskard](https://github.com/Giskard-AI/giskard)** — Giskard AI · Apache-2.0. Scans ML/LLM systems for vulnerabilities, bias, and quality issues. *Helps with: bias detection, high-risk testing.*
- **[DeepEval](https://github.com/confident-ai/deepeval)** — Confident AI · Apache-2.0. Unit-testing for LLM outputs (hallucination, bias, toxicity, safety). *Helps with: pre-deployment evaluation.*

## Guardrails & runtime safety
*Add controls around a system in production.*

- **[NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails)** — NVIDIA · Apache-2.0. Programmable topical/safety/security guardrails for LLM apps. *Helps with: runtime risk controls.*
- **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** — Guardrails AI · Apache-2.0. Composable input/output validators. *Helps with: output validation, PII/toxicity filtering.*
- **[Llama Guard (Purple Llama)](https://github.com/meta-llama/PurpleLlama)** — Meta · Llama Community License (source-available, *not* OSI-approved; has use restrictions). Safety classifier to filter unsafe prompts/responses. *Helps with: runtime content safety.*
- **[LLM Guard](https://github.com/protectai/llm-guard)** — Protect AI · MIT. Scanners for prompt injection, PII, toxicity, secrets. *(Maintenance uncertain — check activity.)*

## PII & sensitive-data detection
- **[Microsoft Presidio](https://github.com/microsoft/presidio)** — Microsoft · MIT. Detect, redact, and anonymize PII across text, images, and structured data. *Helps with: data minimization, de-identification.*

## Bias & fairness assessment
*Test for disparate impact across groups.*

- **[Fairlearn](https://github.com/fairlearn/fairlearn)** — Fairlearn project (from Microsoft) · MIT. Assess and mitigate fairness-related harms. *Helps with: algorithmic-discrimination testing.*
- **[AI Fairness 360](https://github.com/Trusted-AI/AIF360)** — LF AI & Data (from IBM) · Apache-2.0. Fairness metrics and bias-mitigation algorithms. *Helps with: bias audits.*
- **[Aequitas](https://github.com/dssg/aequitas)** — U. Chicago DSSG · MIT. Group-level disparity/bias audit reports. *Helps with: disparate-impact reporting.*

## Transparency & documentation
*Document data and models — the paperwork side of readiness.*

- **[Croissant](https://github.com/mlcommons/croissant)** — MLCommons · Apache-2.0. Machine-readable dataset metadata (structure, provenance, licensing). *Helps with: dataset documentation, training-data provenance.*
- **[Hugging Face model & dataset cards](https://github.com/huggingface/huggingface_hub)** — Hugging Face · Apache-2.0. Programmatically create standardized model/dataset cards. *Helps with: model documentation (the maintained successor to the archived Model Card Toolkit).*
- **[NeoMundi Evidence Verify](https://github.com/neomundi-io/neomundi-evidence-gateway)** — NeoMundi · Apache-2.0. Checks the integrity and supported signatures of exported AI measurement evidence, with a public reference package. *Helps with: verifying technical evidence referenced in documentation.*

## Explainability
- **[SHAP](https://github.com/shap/shap)** — community · MIT. Feature-level explanations for any model. *Helps with: interpretability for high-risk decisions.*
- **[InterpretML](https://github.com/interpretml/interpret)** — Microsoft Research origin · MIT. Glass-box models + black-box explanations. *Helps with: interpretability/transparency.*

## Content provenance & detection
*Verify whether content is AI-generated and carries a provenance signal — the right lens for the marking / labeling checks. (ASSERT is for behavioral evals, not provenance detection.)*

- **[C2PA / Content Credentials](https://github.com/contentauth/c2pa-rs)** — Coalition for Content Provenance and Authenticity · Apache-2.0 / MIT. Open standard + libraries to attach and verify tamper-evident provenance metadata on media. *Helps with: EU AI Act Art. 50 marking, CA latent disclosure.*
- **Platform-native validators** (not open source, but worth knowing): [Microsoft Foundry content provenance validation](https://ai.azure.com/nextgen/validate) — check whether content carries provenance from a platform's models ([learn more](https://aka.ms/FoundryProvenanceLearn)). Always start by reading your model / platform / AI system's own provenance documentation.

---
*Missing a tool? See [CONTRIBUTING.md](CONTRIBUTING.md). Inclusion here is not an endorsement or a compliance claim.*
