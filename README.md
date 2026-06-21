# sci-review-skill

`sci-review` is a Claude Code / Codex skill for structured SCI paper review. It helps an AI reviewer move beyond summary or language polishing and instead examine a paper's assumptions, evidence, causal logic, falsifiability, and revision path.

Repository link to use in forms:

```text
https://github.com/rollinli-academic/sci-review-skill
```

## What It Does

- Identifies explicit and hidden assumptions in a manuscript.
- Tests whether premises are necessary and sufficient for the conclusion.
- Audits evidence, metrics, controls, statistics, and citation support.
- Designs falsification experiments or observations.
- Produces prioritized Major Revision, Minor Revision, and Polish recommendations.

## Use Cases

- Pre-submission self-review for research papers.
- Peer-review style critique of manuscripts and preprints.
- Critical review of abstracts, methods, results, figures, or tables.
- Claim-level pressure testing for scientific writing.

## Repository Structure

```text
sci-review-skill/
├── SKILL.md
├── README.md
├── LICENSE
├── agents/
│   └── openai.yaml
├── examples/
│   └── example-review-template.md
└── references/
    └── review-framework.md
```

## Install Locally

For Claude Code:

```bash
git clone https://github.com/rollinli-academic/sci-review-skill ~/.claude/skills/sci-review
```

For Codex:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/rollinli-academic/sci-review-skill ~/.codex/skills/sci-review
```

Then ask Claude Code or Codex to use `$sci-review` for a paper review.

## Example Prompt

```text
Use $sci-review to review this manuscript. Focus on hidden assumptions, whether the evidence actually supports the core claim, and what experiments would falsify the conclusion.
```

## Notes

This skill is for research critique and revision planning. It should not fabricate citations, pretend to verify unread sources, or turn uncertainty into confident claims.
