# Case Study: AI Quality Evaluation

**Area:** [AI Quality Assurance](../portfolio/ai-quality-assurance.md) · **Pattern:** Problem → Structuring → Automation → Scaling → AI Support

![Pattern](../assets/diagrams/pattern-flow.svg)

---

## Context

An LLM-based component was integrated into a business workflow (assisting
users with content generation and transformation). Its output went into
downstream processes, but its quality was unmeasured. Details are generalized;
no confidential information is included.

## Problem

- Quality was assessed by trying a few prompts informally — results were
  anecdotal and non-comparable.
- After every prompt or model change, nobody could say whether quality had
  improved or regressed.
- Structural requirements (output format, field constraints) were violated
  intermittently and discovered downstream.
- Edge-case behavior (unusual input, adversarial phrasing, empty or oversized
  input) was completely unmapped.

## Approach

### Structuring

Define what "good" means, explicitly:

- **Quality attributes** for the component: structural conformance, factual
  grounding, task fitness, robustness under variation.
- **Evaluation datasets**: representative cases plus systematic edge cases,
  each with reference expectations where determinism is possible.
- **Machine-readable rubrics**: scoring scales and pass/fail rules per
  attribute, so judgments are encoded, not improvised.

### Automation

- An evaluation pipeline runs the full dataset against any configuration:
  fixed inputs → captured outputs → deterministic checks (schema validation,
  constraint rules) → rubric scoring → versioned report.
- Every run produces a comparable artifact; regressions appear in diffs
  between reports rather than in subjective impressions.
- Structural checks also run inline in the production workflow as a safety net.

### Scaling

- Prompts, model versions, and parameters are swappable configuration;
  candidate variants are evaluated against the same baseline automatically.
- Newly discovered failure modes become permanent dataset entries — the
  evaluation grows with every incident instead of forgetting it.

### AI Support

- LLM-as-a-judge assists with qualitative attributes (clarity, relevance) at
  scale. Agreement between judge and sampled human ratings is measured
  continuously; the judge is only trusted within calibrated bounds.
- A second AI step clusters failed cases and drafts failure hypotheses;
  engineers confirm root causes against the raw artifacts.

## Outcome

- Model and prompt decisions became data-driven: changes ship with evaluation
  evidence instead of optimism.
- Structural violations were caught at the boundary, not downstream.
- Robustness gaps were mapped systematically for the first time, leading to
  concrete input-validation improvements upstream of the model.
- The evaluation setup survived personnel changes because criteria are
  encoded in rubrics, not in individuals' heads.

## Reusable Takeaways

1. **Rubrics over vibes.** Encode judgment once; apply it identically forever.
2. **Deterministic first.** Automate everything checkable by code before
   spending LLM-judge capacity on the remainder.
3. **Calibrate the judge.** AI-assisted assessment is only valid while its
   agreement with human judgment is measured.
4. **Every incident enriches the dataset.** Evaluation suites should be
   append-only memory, not snapshots.
