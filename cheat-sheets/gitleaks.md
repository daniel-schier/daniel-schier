# Gitleaks: Getting Started

> Covers Gitleaks **v8.x** on **macOS**, using zsh. Links to other platforms are in the Install section.

## Description

Gitleaks finds hardcoded secrets such as passwords, API keys and tokens. It can scan the full history of a git repository, a plain directory, or text piped in via stdin.

Typical use: run it on a repository before making it public, or as a pre-commit hook so secrets never get committed in the first place.

> **Project status:** The maintainer has declared Gitleaks feature complete. Future releases are security patches only, and development has moved to the successor project [Betterleaks](https://github.com/betterleaks/betterleaks).

## Install

Install [Homebrew](https://brew.sh/) first.

| Task | Command |
| --- | --- |
| Install via Homebrew | `brew install gitleaks` |
| Verify the install | `gitleaks version` |

Scanning git history also requires `git` to be installed and in your `PATH`.

**Other install methods and platforms:** see the [installation section of the README](https://github.com/gitleaks/gitleaks#installing) and the [releases page](https://github.com/gitleaks/gitleaks/releases).

## Getting Help

| What | Command / Link |
| --- | --- |
| General help | `gitleaks --help` |
| Help for a subcommand | `gitleaks git --help` |
| Show version | `gitleaks version` |
| Official documentation | <https://github.com/gitleaks/gitleaks#readme> |
| Report bugs, ask questions | [GitHub Issues](https://github.com/gitleaks/gitleaks/issues) |
| Community chat | [Discord](https://discord.gg/8Hzbrnkr7E) |

## Common Commands

### First steps

| Task | Command |
| --- | --- |
| Scan the git history of the current repo | `gitleaks git -v` |
| Scan the git history of another repo | `gitleaks git -v ~/path/to/repo` |
| Scan a directory or file (no git history) | `gitleaks dir -v .` |
| Scan text from stdin | `cat ./config.txt \| gitleaks stdin -v` |
| Scan a range of commits | `gitleaks git -v --log-opts="--all commitA..commitB"` |

Replace `~/path/to/repo` with the path to your repository. `-v` (verbose)
prints each finding. Without it, Gitleaks only shows a summary.

### Output

| Task | Command |
| --- | --- |
| Hide secret values in the output | `gitleaks git -v --redact` |
| JSON report | `gitleaks git --report-path report.json` |
| SARIF report (for GitHub code scanning) | `gitleaks git --report-format sarif --report-path report.sarif` |
| CSV report | `gitleaks git --report-format csv --report-path report.csv` |
| Only report new findings (baseline) | `gitleaks git --baseline-path report.json --report-path new.json` |

Use `--redact` whenever you share terminal output or screenshots.

### Exit codes

Useful when running Gitleaks in scripts or CI.

| Code | Meaning |
| --- | --- |
| `0` | No leaks found |
| `1` | Leaks found, or an error occurred |
| `126` | Unknown flag |

Change the code returned on findings with `--exit-code <n>`.

## Next Steps

To ignore a finding, use one of these:

| Method | How |
| --- | --- |
| Inline comment | Add `gitleaks:allow` as a comment on the line with the test secret |
| Ignore file | Add the finding's `Fingerprint` to a `.gitleaksignore` file in the repo root |
| Custom config | Create a `.gitleaks.toml` in the repo root to extend or adjust the rules |

If a real secret was found: rotate it first. Removing it from the code does not remove it from the git history.

## Links / References

| Resource | Link |
| --- | --- |
| Documentation (README) | <https://github.com/gitleaks/gitleaks#readme> |
| Source code | <https://github.com/gitleaks/gitleaks> |
| Releases | <https://github.com/gitleaks/gitleaks/releases> |
| Default rule set | <https://github.com/gitleaks/gitleaks/blob/master/config/gitleaks.toml> |
| GitHub Action | <https://github.com/gitleaks/gitleaks-action> |
| Successor project: Betterleaks | <https://github.com/betterleaks/betterleaks> |
