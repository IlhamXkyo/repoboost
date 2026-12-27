# repoboost

[![CI](https://github.com/IlhamXkyo/repoboost/actions/workflows/ci.yml/badge.svg)](https://github.com/IlhamXkyo/repoboost/actions/workflows/ci.yml)

Git repository diagnostic and maintenance CLI for historical blob bloat, CRLF/LF ghost diffs, tracked `.gitignore` leaks, and pre-commit size/secret guards.

Zero runtime dependencies. Requires Node.js 18+ and `git` in `PATH`.

## Install & Run

This package is not published on npm. Install from GitHub or run locally:

```bash
git clone https://github.com/IlhamXkyo/repoboost.git
cd repoboost
npm link
```

Or run directly:

```bash
node bin/repoboost.js audit
```

## Quickstart

```bash
# Run full repository telemetry and CI gate
repoboost audit --fail-under 80 --strict

# Scan historical blobs (shows active HEAD vs dead history)
repoboost bloat --top 10 --threshold 1

# Detect CRLF/LF ghost diffs and optionally apply .gitattributes
repoboost ghost
repoboost ghost --apply --renormalize

# Find or untrack ignored/sensitive files still tracked in the index
repoboost leak
repoboost leak --fix

# Run safe non-destructive git maintenance (use --dry-run first)
repoboost optimize --dry-run

# Install/remove pre-commit size and sensitive file guard
repoboost guard --install --max-size 5
repoboost guard --uninstall
```

## Commands

| Command | Description |
| :--- | :--- |
| `audit [path]` | Measure `git status`/`git log` latency, disk usage, bloat, ghost diffs, leaks, and score (0 to 100) |
| `bloat [path]` | List heaviest blobs across Git history (`ACTIVE_HEAD` vs `DEAD_HIST`) |
| `ghost [path]` | Detect pure EOL diffs and generate `.gitattributes` |
| `leak [path]` | Find tracked files matching `.gitignore` or sensitive patterns |
| `optimize [path]` | Pack refs and run garbage collection safely |
| `guard [path]` | Manage `.git/hooks/pre-commit` size and secret-filename guard |

Options: `--json`, `--fail-under <N>`, `--strict`, `--top <N>`, `--threshold <MB>`, `--apply`, `--renormalize`, `--fix`, `--dry-run`, `--install`, `--uninstall`, `--max-size <MB>`, `-v/--version`, `-h/--help`.

## Tests

```bash
npm test
```

## Limitations

- `optimize` runs safe housekeeping (`git pack-refs`, `git gc`) only; it does not rewrite Git history to purge already-committed large blobs (use `git-filter-repo` when history rewrite is truly needed).
- `leak --fix` runs `git rm --cached` on all flagged files, including `*.log`, `*.sqlite`, or test fixtures matching `.pem`; review `repoboost leak` output before running `--fix`.
- `guard --install` replaces an existing non-repoboost `pre-commit` hook after backing it up to `pre-commit.backup.<timestamp>`.
- The pre-commit hook runs under `#!/bin/sh`, so Windows users require Git Bash / Git for Windows (standard with Git).

## License

MIT. See [LICENSE](LICENSE).
