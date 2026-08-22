# AI Quality Assurance

> Quality assessment for generative and LLM-based components: from anecdotal
> impressions to reproducible, evidence-based evaluation.

Related areas: [Quality Engineering](quality-engineering.md) ·
[Process Automation](process-automation.md) · [Quality Architecture](quality-architecture.md)

---

## Problem

Generative components behave non-deterministically. Typical symptoms when they
enter a QA scope:

- Output quality is discussed anecdotally ("it usually works") rather than measured.
- Failures are discovered by end users instead of defined test scenarios.
- There is no way to compare two model versions, prompts, or configurations.
- Structural requirements (formats, schemas, constraints) are violated silently.

## The Pattern Applied

### 1 · Problem

A generative component is part of a workflow, but nobody can answer the basic
question: *how good is it, and did the last change make it better or worse?*

### 2 · Structuring

- Define explicit quality attributes: robustness under input variation,
  structural conformance, factual grounding, tone/style constraints.
- Build curated evaluation datasets with reference expectations, including
  edge cases and adversarial variations.
- Encode evaluation criteria as machine-readable rubrics (scoring scales,
  pass/fail rules) rather than prose descriptions.

### 3 · Automation

- Run evaluations as repeatable pipelines: fixed datasets, deterministic
  scoring scripts, versioned results.
- Automate structural checks (schema validation, format contracts) on every output.
- Generate comparable reports per run so regressions become visible in diffs,
  not in opinions.

### 4 · Scaling

- The evaluation harness treats prompts, models, and parameters as swappable
  configuration — new variants are evaluated against the same baseline.
- Evaluation suites grow incrementally: every newly discovered failure mode
  becomes a permanent dataset entry.

### 5 · AI Support

- LLM-as-a-judge patterns support scaling qualitative assessments (e.g.,
  relevance or clarity ratings), but only alongside deterministic checks and
  sampled human verification to calibrate agreement.
- AI assists in clustering and summarizing failure cases; classification of
  root causes remains human-reviewed.

---

## What Remains Reusable

- A quality-attribute catalog for generative components, independent of vendor
  or model.
- An evaluation pipeline pattern: dataset + rubric + runner + report.
- The principle: **every AI-supported step needs a verification mechanism** —
  generated output stays inspectable, quality claims stay evidence-based.

## Case Studies Using This Area

- [AI Quality Evaluation](../case-studies/ai-quality-evaluation.md)
