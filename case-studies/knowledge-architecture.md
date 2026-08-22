# Case Study: Knowledge Architecture

**Area:** [Quality Engineering](../portfolio/quality-engineering.md) · [Quality Architecture](../portfolio/quality-architecture.md) · **Pattern:** Problem → Structuring → Automation → Scaling → AI Support

![Pattern](../assets/diagrams/pattern-flow.svg)

---

## Context

A QA organization where critical testing knowledge — risk assessments, domain
rules, test design rationales — lived in documents, spreadsheets, and the
minds of a few experienced people. Details are generalized; no confidential
information is included.

## Problem

- The same domain questions were answered differently by different people.
- Test rationale ("why do we test this?") was undocumented, so coverage
  decisions could not be reviewed or challenged.
- Onboarding required weeks of shadowing because knowledge was not queryable.
- Nothing about the knowledge was machine-readable, so consistency checks
  and automation were impossible.

## Approach

### Structuring

Design a schema-driven knowledge model:

- Domain concepts and their relationships (entities, rules, constraints).
- Risks linked to the features they concern.
- Test cases linked to the risks they mitigate and the requirements they verify.
- Every entry carries provenance: who defined it, when, based on what.

The schema is versioned and validated — knowledge becomes data with
contracts, not prose with opinions.

### Automation

- Validation scripts check structural consistency automatically: orphaned
  tests without risk linkage, rules that contradict each other, references
  to retired features.
- Artifacts are generated from the model: test-design skeletons, coverage
  matrices, review checklists — always consistent with the current state.

### Scaling

- The schema generalizes across domains: adapting it to a new project means
  filling instances, not redesigning structures.
- Because entries are machine-readable, other tooling (reporting, test
  management integration) consumes them directly without manual transfer.

### AI Support

- An LLM answers questions grounded in the structured knowledge base
  (retrieval over validated content), giving new team members an on-demand
  explainer instead of interrupting senior staff.
- AI drafts proposed updates (new rule candidates, changed relationships)
  as diffs against the schema; humans approve or reject every change.
- Generated artifacts inherit validation: nothing enters the knowledge base
  without passing the same automated checks as human-written entries.

## Outcome

- Knowledge became queryable and reviewable; coverage discussions now cite
  explicit links instead of memory.
- Onboarding shifted from shadowing to guided self-service with verifiable
  answers.
- Consistency errors surface automatically instead of in production incidents.
- The combination of structure + AI assistance made the knowledge base
  actively used rather than passively maintained.

## Reusable Takeaways

1. **Schema before storage.** A validated, versioned schema turns knowledge
   into infrastructure.
2. **Provenance builds trust.** Entries without origin cannot be maintained.
3. **AI on top of structure, not instead of it.** Grounded retrieval and
   drafted diffs amplify a clean model; ungrounded generation would erode it.
