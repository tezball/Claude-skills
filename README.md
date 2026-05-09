# Senior Developer Skills for Claude Code

A collection of opinionated [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) that nudge Claude toward the habits of an experienced engineer: separating intent from mechanism, testing first, modelling the domain, and documenting the contract.

## Skills

| Skill | Triggers when… | What it enforces |
| --- | --- | --- |
| [`what-vs-how`](.claude/skills/what-vs-how/SKILL.md) | writing or refactoring methods | Public methods read like English at one level of abstraction; private methods do the work. SLAP / Stepdown Rule. |
| [`tdd-bdd`](.claude/skills/tdd-bdd/SKILL.md) | adding a feature, fixing a bug, modifying behavior | Failing test first. Test names describe behavior in domain language. Bodies have explicit Given / When / Then sections. |
| [`clean-architecture-ddd`](.claude/skills/clean-architecture-ddd/SKILL.md) | designing a module, reviewing layering, refactoring tangled code | Domain at the center. Dependencies point inward. Aggregates, value objects, ports & adapters. No anemic models. |
| [`javadocs`](.claude/skills/javadocs/SKILL.md) | authoring or modifying public Java/Kotlin APIs | Document the contract for callers, not the code. Skip noise on private and trivial members. |

## How they compose

- `tdd-bdd` writes the spec.
- `clean-architecture-ddd` shapes the model the spec exercises.
- `what-vs-how` keeps each method readable as it grows.
- `javadocs` records the contract once the public surface stabilises.

## Installation

These skills live in `.claude/skills/` and are picked up automatically when Claude Code runs in this repository. To use them in another project, copy the skill directories you want into that project's `.claude/skills/`.

To make them available across all projects on your machine instead, copy the directories into `~/.claude/skills/`.

## Customisation

Each skill is a single `SKILL.md` with YAML frontmatter (`name`, `description`) and a markdown body. Edit the body to match house style; edit the `description` to change when Claude reaches for the skill.
