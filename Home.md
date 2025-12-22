# Claude Learning Companion (CLC) Wiki

Welcome to the CLC documentation. This wiki contains detailed guides for all features.

## Quick Links

| Page | Description |
|------|-------------|
| [Installation](Installation) | Prerequisites, install options, troubleshooting |
| [Configuration](Configuration) | CLAUDE.md, settings.json, hooks setup |
| [Dashboard](Dashboard) | Visual monitoring, tabs, Kanban board, themes |
| [CI/CD](CI-CD) | Dual AI reviewers, severity gating, auto-approval |
| [Swarm](Swarm) | Multi-agent coordination, personas |
| [Self-Healing](Self-Healing) | Automatic failure classification and fix spawning |
| [Experiments](Experiments) | Git worktree isolation for safe testing |
| [CLI Reference](CLI-Reference) | All query commands |
| [Golden Rules](Golden-Rules) | Customizing constitutional principles |
| [Migration](Migration) | Upgrading, team setup, rollback |
| [Architecture](Architecture) | Database schema, hooks system |
| [Token Costs](Token-Costs) | Usage breakdown, optimization tips |

## The Core Concept

Claude Code is stateless - every session starts from zero. This framework bridges that gap by giving Claude access to your project's history:

- **Before each task:** Query CLC for relevant knowledge
- **After each task:** Record outcomes automatically
- **Over time:** Patterns strengthen, mistakes don't repeat

## The Learning Loop

```bash
QUERY   ->  Check CLC for knowledge
APPLY   ->  Use heuristics during task
RECORD  ->  Capture outcome (success/failure)
PERSIST ->  Update confidence scores
            |
         (cycle repeats)
```

## What It's NOT

- **Not AI training** - Claude's model doesn't change. This is structured context injection.
- **Not magic** - It's systematic note-taking with automatic retrieval.
- **Not instant value** - It compounds over time. Day one won't feel different.
