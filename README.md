# First Principles Thinking — Agent Skills

A set of three chained [Agent Skills](https://agentskills.io) that guide you through a structured first-principles thinking cycle — from problem decomposition through solution reconstruction to evaluation with a persistent feedback log.

Works in **Cursor**, **Claude Code**, **Codex CLI**, and any tool that reads `.claude/skills/`.

## The Three Skills

| Skill | What It Does | Artifacts Produced |
|-------|-------------|-------------------|
| `/fpt-decompose` | Define the problem as a function, list every assumption, challenge each with Socratic Questioning or Five Whys | `01-problem-statement.md` `02-assumptions-map.md` `03-challenge-log.md` |
| `/fpt-reconstruct` | Validate surviving assumptions against six tests, reconstruct a solution with full principle traceability | `04-first-principles-foundation.md` `05-reconstructed-solution.md` `06-decision-brief.md` |
| `/fpt-evaluate` | Score each artifact against quality criteria, capture human feedback, update a running JSON eval log | `07-self-eval.md` `08-human-eval.md` + `evals/eval-log.json` |

## How It Works

```
/fpt-decompose "I want to rethink our deployment pipeline"
    → Creates projects/rethink-deploy-pipeline/
    → Walks you through Steps 1-3
    → "Run /fpt-reconstruct rethink-deploy-pipeline to continue."

/fpt-reconstruct rethink-deploy-pipeline
    → Validates principles, rebuilds solution from scratch
    → "Run /fpt-evaluate rethink-deploy-pipeline to score this cycle."

/fpt-evaluate rethink-deploy-pipeline
    → Scores artifacts (self-eval /25, human-eval /30)
    → Appends to evals/eval-log.json for cross-project pattern analysis
```

Each cycle produces a self-contained project folder with 8 linked artifacts — a full paper trail from problem definition through solution to evaluation.

## Installation

### Cursor / Claude Code (project-level)

```bash
cd your-project
mkdir -p .claude/skills
cd .claude/skills
git clone https://github.com/leowalker89/first-principles-thinking-skills.git fpt-skills
# Or copy the three skill folders directly:
cp -R fpt-skills/fpt-decompose .
cp -R fpt-skills/fpt-reconstruct .
cp -R fpt-skills/fpt-evaluate .
```

### Global (available in all projects)

```bash
cd ~/.claude/skills
# same clone/copy steps
```

### Quick install (zip)

Download the [latest release](https://github.com/leowalker89/first-principles-thinking-skills/releases), unzip into your `.claude/skills/` directory.

## Skill Structure (Anthropic Specification)

Each skill follows the standard folder layout:

```
fpt-decompose/
├── SKILL.md              ← YAML frontmatter + instruction body
├── references/           ← Deep methodology (loaded on demand)
│   └── decomposition-guide.md
└── assets/               ← Fill-in templates (loaded on demand)
    ├── problem-statement-template.md
    ├── assumptions-map-template.md
    └── challenge-log-template.md
```

Three-level progressive disclosure:
- **Level 1** — `name` + `description` in YAML frontmatter (always loaded, ~50 tokens, routing signal)
- **Level 2** — SKILL.md body (loaded when triggered, <500 lines)
- **Level 3** — `references/` + `assets/` (loaded on demand, zero tokens until accessed)

## The Methodology

Based on Aristotle's first principles, Descartes' Method of Doubt, and modern practitioners (Musk, Jobs, Dyson, Wright Brothers). The five steps:

1. **Identify & Define** — State the problem as a function, not a form
2. **List Assumptions** — Surface every belief (inherited, experiential, structural)
3. **Challenge Each** — Socratic Questioning + Five Whys until falsifiable fact or "because I said so"
4. **Decompose to Fundamentals** — Validate survivors against six rigorous tests
5. **Reconstruct** — Build a new solution from only the validated truths

## Evaluation & Feedback Loop

`/fpt-evaluate` captures both self-assessment and human feedback, storing structured JSON in `evals/eval-log.json`. Over time, this builds a dataset of what works, what doesn't, and why — specific to your context and judgment patterns.

After 3+ cycles, the skill automatically runs pattern analysis across entries.

## Repository Structure

```
first-principals-thinking/
├── fpt-decompose/          ← Skill 1: Steps 1-3
├── fpt-reconstruct/        ← Skill 2: Steps 4-5
├── fpt-evaluate/           ← Skill 3: Evaluation
├── evals/
│   └── eval-log.json       ← Running evaluation log
├── research/
│   └── First Principles Thinking  A Comprehensive Reference Guide.md
└── projects/               ← Created per-cycle (gitignored)
```

## References

- [The Complete Guide to Building Skills for Claude](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf) — Anthropic (Jan 2026)
- [SkillsBench: Benchmarking How Well Agent Skills Work](https://arxiv.org/abs/2602.12670) — arXiv (Mar 2026)
- [Agent Skills open standard](https://agentskills.io)
- Farnam Street: [What is First Principles Thinking?](https://fs.blog/first-principles/)
- James Clear: [First Principles](https://jamesclear.com/first-principles)
- Commoncog: [How First Principles Thinking Fails](https://commoncog.com/how-first-principles-thinking-fails/)

## License

MIT
