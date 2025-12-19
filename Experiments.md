# Experiments (Worktree Isolation)

Test risky changes safely using isolated git worktrees. Each experiment gets its own branch and database, so learnings don't pollute main until you're ready to merge.

## Quick Start

```bash
/experiment start my-feature    # Create isolated worktree
# ... make changes, test, iterate ...
/experiment merge my-feature    # Success! Merge back to main
# or
/experiment discard my-feature  # Failed experiment, clean up
```

## Commands

| Command | Description |
|---------|-------------|
| `/experiment start <name>` | Create new experiment with isolated worktree and database |
| `/experiment status` | List all active experiments |
| `/experiment merge <name>` | Merge successful experiment back to main |
| `/experiment discard <name>` | Abandon experiment and clean up |
| `/experiment clean` | Remove stale worktrees from failed experiments |

## How It Works

When you start an experiment:

1. **Creates branch** - `experiment/<name>` branch from current HEAD
2. **Creates worktree** - Isolated directory at `.worktrees/<name>/`
3. **Copies database** - Fresh copy of `memory/index.db` for the experiment
4. **Tracks state** - Records experiment in `.experiments.json`

```
main branch
    │
    ├── .worktrees/
    │   └── my-feature/          <- Isolated worktree
    │       ├── (full repo clone)
    │       └── memory/
    │           └── index.db     <- Experiment's own database
    │
    └── .experiments.json        <- Tracks active experiments
```

## Use Cases

### 1. Risky Refactoring

```bash
/experiment start big-refactor
# Make sweeping changes without fear
# If it works: /experiment merge big-refactor
# If it breaks: /experiment discard big-refactor
```

### 2. Testing New Patterns

```bash
/experiment start new-pattern
# Try a new heuristic or approach
# Learnings stay isolated until you're confident
```

### 3. Parallel Exploration

```bash
/experiment start approach-a
/experiment start approach-b
# Try two different solutions simultaneously
# Merge the one that works better
```

## Experiment State

View active experiments:

```bash
/experiment status
```

Output:
```
Active Experiments:
  my-feature
    Branch: experiment/my-feature
    Worktree: .worktrees/my-feature
    Created: 2025-12-19 10:30:00
    Status: active
```

## Database Isolation

Each experiment gets its own copy of the CLC database:

- **Learnings** recorded during the experiment stay in the experiment
- **Heuristics** developed during the experiment don't affect main
- **On merge** - you can optionally merge learnings back (manual for now)
- **On discard** - experiment database is deleted

## Cleanup

Remove stale worktrees from crashed or abandoned experiments:

```bash
/experiment clean
```

This removes:
- Worktree directories for non-existent branches
- Stale entries in `.experiments.json`

## Files

- `scripts/experiment.py` - CLI implementation
- `setup/commands/experiment.md` - Slash command definition
- `.experiments.json` - Active experiment tracking (gitignored)
- `.worktrees/` - Worktree directory (gitignored)

## Limitations

- **Manual learning merge** - Learnings from experiments must be manually promoted to main (for now)
- **Single machine** - Worktrees are local, not synced across machines
- **Disk space** - Each worktree is a full repo copy
