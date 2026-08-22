# Case Study: Reporting Automation

**Area:** [Process Automation](../portfolio/process-automation.md) · **Pattern:** Problem → Structuring → Automation → Scaling → AI Support

![Pattern](../assets/diagrams/pattern-flow.svg)

---

## Context

A multi-team QA setup where test results were scattered across several tools
and manual status reports were assembled by hand for regular stakeholder
meetings. Details are generalized; no confidential information is included.

## Problem

- Status reporting consumed hours per week and was still outdated on arrival.
- Numbers differed depending on who compiled them and when.
- Trends (flaky areas, recurring defect clusters) were invisible because the
  data was never in one place.
- Report recipients needed different levels of detail, so multiple report
  variants were maintained manually.

## Approach

### Structuring

Define a single result model: every test execution produces a structured,
machine-readable record (what was tested, when, with which outcome, in which
configuration). Reporting becomes a view over data instead of a writing task.

### Automation

Build a small service that collects the structured results from their sources,
normalizes them into the shared model, and generates reports on demand:
an executive summary, a detailed table view, and a trend extract — always
derived from the same dataset.

### Scaling

Parameterize the pipeline per project: new teams onboard by providing a source
connector and a configuration file, not by copying scripts. The report layout
is versioned like code, so changes are reviewable and reproducible.

### AI Support

An LLM drafts the narrative summary layer (what changed since last period,
which areas need attention) based strictly on the aggregated numbers. The
draft is checked against the underlying data before distribution — wording is
assisted, facts are not.

## Outcome

- Reporting effort dropped from hours of manual assembly to minutes of review.
- All stakeholders argue over the same numbers because there is only one source.
- Trend analysis became possible at all, since history is now queryable.
- The narrative drafting step reduced the "last-mile" writing work while
  keeping humans accountable for what gets communicated.

## Reusable Takeaways

1. **Model first, automate second.** A clean result model makes every
   downstream automation trivial; without it, each script re-solves parsing.
2. **Separate data, aggregation, and presentation.** Each layer evolves
   independently.
3. **AI writes prose, pipelines write facts.** Never let generated narrative
   bypass validation against the underlying data.
