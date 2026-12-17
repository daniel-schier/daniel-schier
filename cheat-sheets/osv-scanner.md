# OSV-Scanner: Getting Started

> Covers OSV-Scanner **v2.x** on **macOS**, using zsh. Links to other platforms are in the Install section.

## Description

OSV-Scanner finds known vulnerabilities in your project's open source dependencies. It reads lockfiles, SBOMs and container images, builds a list of packages and versions, and checks them against the [OSV.dev](https://osv.dev) vulnerability database.

Typical use: run it on a repository before a release or in CI to see which dependencies need an update.

## Install

Install [Homebrew](https://brew.sh/) first.

| Task | Command |
| --- | --- |
| Install via Homebrew | `brew install osv-scanner` |
| Verify the install | `osv-scanner --version` |

**Other install methods and platforms:** see the [official installation guide](https://google.github.io/osv-scanner/installation/).

## Getting Help

| What | Command / Link |
| --- | --- |
| General help | `osv-scanner --help` |
| Help for a subcommand | `osv-scanner scan source --help` |
| Show version | `osv-scanner --version` |
| Official documentation | <https://google.github.io/osv-scanner/> |
| Report bugs, ask questions | [GitHub Issues](https://github.com/google/osv-scanner/issues) |
| Look up a vulnerability ID | <https://osv.dev/list> |

## Common Commands

### First steps

| Task | Command |
| --- | --- |
| Scan the current directory | `osv-scanner scan source .` |
| Scan a directory including all subdirectories | `osv-scanner scan source -r .` |
| Scan a specific lockfile | `osv-scanner scan source --lockfile=package-lock.json` |
| Scan an SBOM | `osv-scanner scan source -L bom.cdx.json` |
| Scan a container image (needs Docker) | `osv-scanner scan image my-image:latest` |

`scan source` is the default subcommand, so `osv-scanner -r .` does the same as `osv-scanner scan source -r .`.

### Output

| Task | Command |
| --- | --- |
| Default table output | `osv-scanner scan source -r .` |
| JSON to a file | `osv-scanner scan source -r --format json . > results.json` |
| SARIF (for GitHub code scanning) | `osv-scanner scan source -r --format sarif . > results.sarif` |
| Markdown table | `osv-scanner scan source -r --format markdown .` |
| Interactive HTML report in the browser | `osv-scanner scan source -r --serve .` |

### Exit codes

Useful when running OSV-Scanner in scripts or CI.

| Code | Meaning |
| --- | --- |
| `0` | Packages found, no known vulnerabilities |
| `1` | Vulnerabilities found |
| `127` | General error |
| `128` | No packages found (no supported lockfile detected) |

## Next Steps

To ignore a vulnerability that does not affect you, add it to an `osv-scanner.toml` file next to the lockfile:

```toml
[[IgnoredVulns]]
id = "GHSA-xxxx-xxxx-xxxx"
reason = "Not reachable in our code, see issue #123"
```

See [Configuration](https://google.github.io/osv-scanner/configuration/) for more options.

## Links / References

| Resource | Link |
| --- | --- |
| Documentation | <https://google.github.io/osv-scanner/> |
| Source code | <https://github.com/google/osv-scanner> |
| Releases | <https://github.com/google/osv-scanner/releases> |
| Supported lockfiles and ecosystems | <https://google.github.io/osv-scanner/supported-languages-and-lockfiles/> |
| Output formats | <https://google.github.io/osv-scanner/output/> |
| GitHub Action | <https://google.github.io/osv-scanner/github-action/> |
| OSV.dev database | <https://osv.dev> |
