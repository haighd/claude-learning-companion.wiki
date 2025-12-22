# CI/CD Workflow

CLC includes a sophisticated CI/CD workflow with dual AI reviewers, severity-based gating, and automated approval.

## Overview

The workflow provides:
- **Dual AI reviewers**: Gemini Code Assist + GitHub Copilot
- **Severity-based gating**: Only critical/high findings block CI
- **Auto-resolve outdated threads**: Threads on modified code resolved automatically
- **Bot auto-approval**: Automatic approval when all conditions met

## Two-Phase Workflow

### Phase 1: Review

```
Push → /gemini review → Address feedback → Push → /gemini review → ...
(repeat until critical/high findings resolved)
```

1. Push changes to PR branch
2. Comment `/gemini review` to trigger AI review
3. Address **critical** and **high** severity findings (these block CI)
4. Medium/low findings are optional but recommended
5. Outdated threads auto-resolve when you push new commits

### Phase 2: CI Testing

```
Comment /run-ci → Lint → Build → Tests → Auto-approval
```

1. Comment `/run-ci` to start CI pipeline
2. CI checks run in sequence
3. On success, bot auto-approves and adds `ready-to-merge` label
4. Maintainer notified via GitHub

## Severity Levels

| Severity | Blocks CI? | Action Required |
|----------|------------|-----------------|
| Critical | Yes | Must fix before CI |
| High | Yes | Must fix before CI |
| Medium | No | Recommended to address |
| Low | No | Optional (nits, style) |

Severity is detected from review comment badges like `![critical]`, `![high]`, `**medium**`, etc.

## Workflow Files

| File | Purpose |
|------|---------|
| `.github/workflows/run-ci.yml` | Main CI workflow with severity gating |
| `.github/workflows/auto-approve.yml` | Bot auto-approval after CI passes |
| `.github/workflows/auto-resolve-outdated.yml` | Auto-resolve threads on modified code |
| `scripts/categorize-findings.py` | Categorizes review findings by severity |

## Commands

| Command | Where | Effect |
|---------|-------|--------|
| `/gemini review` | PR comment | Triggers Gemini Code Assist review |
| `/run-ci` | PR comment | Starts CI pipeline (requires write access) |

## Migration to Other Repos

Use the migration script to adopt this workflow in other repositories:

```bash
# From CLC directory
./scripts/migrate-cicd-workflow.sh /path/to/your/repo

# With bot setup
./scripts/migrate-cicd-workflow.sh --with-bot-setup /path/to/your/repo

# Dry run first
./scripts/migrate-cicd-workflow.sh --dry-run /path/to/your/repo
```

See [CI/CD Workflow Portability Guide](https://github.com/haighd/claude-learning-companion/blob/main/docs/CICD_WORKFLOW_PORTABILITY.md) for detailed instructions.

## Branch Protection Setup

After your first `/run-ci` completes, configure branch protection:

1. Go to **Settings → Rules → Rulesets** (or Branch protection rules)
2. Add `CI Pipeline` as a required status check
3. The status appears after the first CI run creates it

**Why is this needed?** The `/run-ci` workflow uses `issue_comment` trigger which doesn't automatically create status checks. The workflow explicitly reports commit status using `github.rest.repos.createCommitStatus()` to enable branch protection integration.

## Bot Account Setup

For auto-approval to work, you need a bot account:

1. Create a GitHub account (e.g., `yourorg-bot`)
2. Generate a PAT with `repo` scope
3. Add bot as repository collaborator with Write access
4. Set `BOT_PAT` repository secret

## Customization

### Severity Patterns

Edit `scripts/categorize-findings.py` to customize severity detection:

```python
SEVERITY_PATTERNS = {
    'critical': [r'!\[critical\]', r'!\[security-critical\]', ...],
    'high': [r'!\[high\]', ...],
    'medium': [r'!\[medium\]', ...],
    'low': [r'!\[low\]', r'nit:', ...],
}
```

### Blocking Labels

Edit `auto-approve.yml` to change which labels block auto-approval:

```javascript
const blockingLabels = ['do-not-merge', 'needs-discussion', 'blocked', 'wip'];
```

## Troubleshooting

### Bot approval fails with "Resource not accessible"
- Ensure `BOT_PAT` has `repo` scope
- Ensure bot account has Write access to repository

### CI not triggering on /run-ci
- Verify you have write access to the repository
- Check workflow file exists on default branch

### Severity categorization not working
- Verify Python 3.11+ available in CI
- Check script has execute permission
- Ensure `GITHUB_TOKEN` env var is set

### `CI Pipeline` status not appearing in branch protection
- Run `/run-ci` on any open PR first (status appears after first run)
- Verify workflow has `statuses: write` permission
- Check workflow logs for `Set pending commit status` step

## Related Documentation

- [CICD_WORKFLOW_PORTABILITY.md](https://github.com/haighd/claude-learning-companion/blob/main/docs/CICD_WORKFLOW_PORTABILITY.md) - Full migration guide
- [Golden Rules](Golden-Rules) - PR workflow rules enforced by CLC
