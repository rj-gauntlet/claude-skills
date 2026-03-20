# Claude Code Pipeline Skills

A development pipeline of Claude Code skills that take a project from idea to production.

## The Pipeline

```
Idea → PRD → Plan → Code → Review → Test → Polish → Deploy
```

| Skill           | Stage               | Description                                                                 |
|-----------------|---------------------|-----------------------------------------------------------------------------|
| `prd-generator` | Idea → Requirements | Guided conversation to turn a rough idea into a structured PRD              |
| `presearch`     | PRD → Project Plan  | Interactive architecture, strategy, and phased implementation planning       |
| `implement`     | Plan → Code         | Phase-by-phase implementation with checkpoints, tests, and deviation logging |
| `review`        | Verify              | Systematic verification of code against the project plan                    |
| `test-qa`       | Test                | Scaled testing (smoke → integration → E2E → security → performance)        |
| `stunner`       | Polish              | Mockup-driven UI transformation with design system generation               |
| `ship`          | Deploy              | CI/CD setup, hosting config, and production deployment                      |
| `dashboard`     | Track               | Auto-generated interactive HTML dashboard showing project progress          |

## Installation

Copy the skill files into your Claude Code commands directory:

```bash
# Copy all skills
cp */SKILL.md ~/.claude/commands/

# Or copy individually
cp prd-generator/SKILL.md ~/.claude/commands/prd-generator.md
cp presearch/SKILL.md ~/.claude/commands/presearch.md
# ... etc
```

## Usage

Each skill is invoked as a slash command in Claude Code:

```
/prd-generator    # Start with an idea
/presearch        # Plan the architecture
/implement        # Build it phase by phase
/review           # Verify against the plan
/test-qa          # Test at scale
/stunner          # Make it beautiful
/ship             # Deploy to production
/dashboard        # Track progress at any time
```

## Pipeline Artifacts

The skills produce and consume a chain of markdown artifacts:

| Artifact                 | Produced By     | Consumed By                        |
|--------------------------|-----------------|-------------------------------------|
| `PRD.md`                 | prd-generator   | presearch                           |
| `PROJECT_PLAN.md`        | presearch       | implement, review, test-qa, ship    |
| `IMPLEMENTATION_LOG.md`  | implement       | review, dashboard                   |
| `BUILD_MANIFEST.md`      | implement       | review, test-qa, ship, dashboard    |
| `REVIEW_REPORT.md`       | review          | test-qa, dashboard                  |
| `TEST_REPORT.md`         | test-qa         | ship, dashboard                     |
| `DASHBOARD.html`         | dashboard       | (standalone viewer)                 |
| `RELEASE.md`             | ship            | dashboard                           |

## Related

See [cursor-skills](https://github.com/rj-gauntlet/cursor-skills) for the Cursor editor version of these skills.
