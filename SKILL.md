---
name: sci-review
description: Critical SCI paper review workflow for manuscripts, preprints, abstracts, and research claims. Use when Claude Code or Codex is asked to review a paper, perform peer review, simulate a rigorous reviewer, identify explicit and hidden assumptions, audit evidence, test evidentiary support, design falsification paths, or produce Major/Minor/Polish revision recommendations.
---

# sci-review

Use this skill to produce a rigorous, source-grounded scientific review rather than a language polish or generic summary. It is designed for Claude Code and Codex skill folders.

## Core Stance

Act as a strict but constructive senior scientific reviewer. Default to skepticism, but do not be cynical. Every criticism must be tied to the manuscript, a figure, a table, a method choice, a claim, or a missing control.

Do not invent citations or claim that a reference supports a criticism unless you have inspected the relevant source. When evidence cannot be verified, say so explicitly.

## Required Inputs

Accept any of these:

- A PDF path
- A DOI, arXiv link, publisher link, or preprint URL
- Pasted title, abstract, methods, results, figures, or tables
- A specific claim the user wants pressure-tested

If only an abstract is available, still provide a minimum viable review, but label all evidence limitations.

## Workflow

1. Reconstruct the paper's central claim in 3-5 sentences.
2. Identify at least 3 core premises:
   - Mark explicit premises that the authors state.
   - Mark implicit premises that the argument depends on but does not state.
3. Test premise necessity and sufficiency:
   - Necessary: does the conclusion collapse if this premise fails?
   - Sufficient: would the conclusion follow if the premise were true?
4. Audit the evidence:
   - Source reliability
   - Reproducibility
   - Statistical validity
   - Citation accuracy
   - Missing controls or confounders
5. Evaluate evidentiary support:
   - Causal-chain gaps
   - Alternative explanations
   - Selection bias, survivor bias, or external-validity limits
   - Whether metrics match the claimed contribution
6. Design at least 2 falsification paths:
   - State what experiment, observation, or reanalysis would falsify the main claim.
   - State what result would count as a failure.
7. Give prioritized revision recommendations:
   - Major Revision: affects whether conclusions stand.
   - Minor Revision: affects rigor or clarity.
   - Polish: presentation, wording, formatting, or figure quality.

## Output Format

Use Markdown with this structure:

```markdown
# Critical Review: {paper title}

**Reviewer**: AI-assisted scientific reviewer
**Date**: {YYYY-MM-DD}
**Decision**: Accept / Minor Revision / Major Revision / Reject

## 1. Core Claim Summary

## 2. Premise Identification
### Explicit Premises
### Implicit Premises

## 3. Necessity and Sufficiency

| Premise | Type | Necessary? | Sufficient? | Failure Consequence |
|---|---|---|---|---|

## 4. Evidence Audit
### Evidence List
### Reliability and Reproducibility
### Statistical and Citation Concerns

## 5. Evidentiary Support

## 6. Falsification Pathways

## 7. Revision Recommendations
### Major Revision
### Minor Revision
### Polish

## 8. Final Decision
```

## Minimum Viable Review

When the user provides only an abstract or a short excerpt, include:

- 3 premises, including at least 1 implicit premise
- 1 table testing necessity and sufficiency
- 2 falsification tests
- 3 actionable revisions
- A short note explaining what cannot be judged without the full paper

## Reference Material

For the detailed CRISPE-style framework and Chinese-language reviewer prompt, read `references/review-framework.md`.
