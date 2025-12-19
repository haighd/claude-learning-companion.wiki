# Self-Healing QA

CLC automatically detects, classifies, and attempts to fix errors encountered during Claude Code sessions.

## How It Works

When an error occurs:

1. **Detection** - PostToolUse hook captures failures from Bash, test runs, etc.
2. **Classification** - Analyzes error to determine if it's fixable
3. **Fix Spawning** - Launches a fix agent with appropriate model
4. **Escalation** - Moves to stronger models if initial fix fails
5. **Circuit Break** - Stops after repeated failures to prevent loops

## Classification Categories

| Category | Examples | Action |
|----------|----------|--------|
| **FIXABLE** | TypeError, SyntaxError, ImportError, lint errors | Spawn fix agent |
| **UNFIXABLE** | PermissionDenied, NetworkError, OutOfMemory | Log and escalate to CEO |
| **UNKNOWN** | Unrecognized errors | Attempt fix with caution |

## Model Escalation

Fixes start with cheaper/faster models and escalate as needed:

```
Attempt 1-2: haiku    (fast, cheap)
Attempt 3-4: sonnet   (balanced)
Attempt 5:   opus     (most capable)
```

After 5 failed attempts, the circuit breaker trips and escalates to CEO (human).

## Configuration

Edit `~/.claude/clc/config/self-healing.yaml`:

```yaml
enabled: true

classification:
  fixable_patterns:
    - "TypeError"
    - "SyntaxError"
    - "ImportError"
    - "NameError"
    - "AttributeError"
    - "IndentationError"
    - "ModuleNotFoundError"
    - "lint"
    - "eslint"
    - "tsc"
    - "mypy"
    - "pytest"
    - "test failed"

  unfixable_patterns:
    - "PermissionDenied"
    - "NetworkError"
    - "OutOfMemory"
    - "DiskFull"
    - "AuthenticationError"
    - "RateLimitExceeded"

model_escalation:
  attempts_per_tier:
    haiku: 2
    sonnet: 2
    opus: 1

circuit_breaker:
  max_attempts: 5
  cooldown_minutes: 30
```

## Fix Strategies

Each error type has a specialized fix strategy:

| Error Type | Strategy |
|------------|----------|
| Lint errors | Run linter, fix reported issues |
| Type errors | Analyze types, add annotations/casts |
| Test failures | Read test, understand assertion, fix code |
| Import errors | Check module exists, fix import path |
| Syntax errors | Parse error message, fix syntax |
| Runtime errors | Add error handling, fix logic |

## Disabling Self-Healing

Set `enabled: false` in `config/self-healing.yaml`, or remove the PostToolUse hook integration.

## Files

- `config/self-healing.yaml` - Configuration
- `query/failure_classifier.py` - Classification logic
- `query/fix_strategies.py` - Fix prompt generators
- `query/self_healer.py` - Main orchestrator
