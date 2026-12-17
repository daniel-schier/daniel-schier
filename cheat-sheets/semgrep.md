# Semgrep: Getting Started

> Covers Semgrep **Community Edition (CE)** on **macOS**, using zsh and without login. Links to other platforms are in the Install section.

## Description

Semgrep is a static analysis tool (SAST). It searches source code for insecure patterns and bugs using rules that look like the code they match. Semgrep CE is the open source version and runs fully locally with community rules from the [Semgrep Registry](https://semgrep.dev/r) or your own rules.

Typical use: scan a repository for security issues before a review or release, or enforce project-specific coding rules in CI.

## Install

Install [Homebrew](https://brew.sh/) first.

| Task | Command |
| --- | --- |
| Install uv (Python tool manager) | `brew install uv` |
| Install Semgrep | `uv tool install semgrep` |
| Verify the install | `semgrep --version` |

If `semgrep` is not found, run `uv tool update-shell` and open a new terminal.

**Other install methods and platforms:** see the [Semgrep CE quickstart](https://semgrep.dev/docs/getting-started/quickstart-ce).

## Getting Help

| What | Command / Link |
| --- | --- |
| General help | `semgrep --help` |
| Help for a subcommand | `semgrep scan --help` |
| Show version | `semgrep --version` |
| Official documentation | <https://semgrep.dev/docs/> |
| CLI reference | <https://semgrep.dev/docs/cli-reference> |
| Try rules in the browser | [Semgrep Playground](https://semgrep.dev/playground) |
| Report bugs | [GitHub Issues](https://github.com/semgrep/semgrep/issues) |
| Community chat | [Slack](https://go.semgrep.dev/slack) |

## Common Commands

### First steps

| Task | Command |
| --- | --- |
| Scan the current directory with the default ruleset | `semgrep scan --config p/default .` |
| Scan with OWASP Top 10 rules | `semgrep scan --config p/owasp-top-ten .` |
| Scan with language-specific rules | `semgrep scan --config p/golang .` |
| Combine several rulesets | `semgrep scan --config p/default --config p/secrets .` |
| Scan with your own rule file | `semgrep scan --config rules.yaml .` |
| Search for a pattern ad hoc | `semgrep scan -e 'eval(...)' --lang python .` |
| Only show high-severity findings | `semgrep scan --config p/default --severity ERROR .` |

Browse all rulesets in the [Registry](https://semgrep.dev/r). Semgrep only scans files tracked by git when run inside a repository.

### Privacy

| Task | Command |
| --- | --- |
| Disable usage metrics | `semgrep scan --config p/default --metrics=off .` |

`--config auto` picks rules based on your project, but requires metrics to be enabled. Use explicit rulesets with `--metrics=off` if nothing should leave your machine except the rule download.

### Output

| Task | Command |
| --- | --- |
| JSON to a file | `semgrep scan --config p/default --json --output results.json .` |
| SARIF (for GitHub code scanning) | `semgrep scan --config p/default --sarif --output results.sarif .` |
| Show how tainted data flows to a finding | `semgrep scan --config p/default --dataflow-traces .` |

### Exit codes

Useful when running Semgrep in scripts or CI.

| Code | Meaning |
| --- | --- |
| `0` | Scan completed (findings do not change the code by default) |
| `1` | Findings present, only with `--error` |
| `2` | Fatal error, scan failed |

Use `semgrep scan --config p/default --error .` to fail a CI job on findings.

## Next Steps

To ignore a finding, use one of these:

| Method | How |
| --- | --- |
| Inline comment | Add `# nosemgrep: <rule-id>` (or `// nosemgrep: <rule-id>`) to the line |
| Ignore file | List paths to skip in a `.semgrepignore` file in the repo root |

A minimal custom rule (`rules.yaml`):

```yaml
rules:
  - id: no-eval
    pattern: eval(...)
    message: Avoid eval(), it can execute arbitrary code
    languages: [python]
    severity: ERROR
```

Test and refine rules in the [Playground](https://semgrep.dev/playground) before adding them to a project. See [Rule syntax](https://semgrep.dev/docs/writing-rules/rule-syntax) for details.

## Links / References

| Resource | Link |
| --- | --- |
| Documentation | <https://semgrep.dev/docs/> |
| Semgrep CE quickstart | <https://semgrep.dev/docs/getting-started/quickstart-ce> |
| CLI reference | <https://semgrep.dev/docs/cli-reference> |
| Rule registry | <https://semgrep.dev/r> |
| Rule syntax | <https://semgrep.dev/docs/writing-rules/rule-syntax> |
| Playground | <https://semgrep.dev/playground> |
| Source code | <https://github.com/semgrep/semgrep> |
