# Nuclei: Getting Started

> Covers Nuclei **v3.x** on **macOS**, using zsh. Links to other platforms are in the Install section.

## Description

Nuclei is a template-based vulnerability scanner. It sends requests to a target based on YAML templates and reports matches. The community-maintained [nuclei-templates](https://github.com/projectdiscovery/nuclei-templates) library covers known CVEs, misconfigurations, exposed panels, default logins and more, across HTTP, DNS, TCP, SSL and other protocols.

Typical use: check web applications and services for known vulnerabilities and misconfigurations, often after Nmap has shown what is running.

> **Only scan systems you own or are explicitly authorized to test.** Nuclei sends real requests, some of which test for exploitable issues. Scanning third-party systems without permission may be illegal.

## Install

Install [Homebrew](https://brew.sh/) first.

| Task | Command |
| --- | --- |
| Install via Homebrew | `brew install nuclei` |
| Verify the install | `nuclei -version` |
| Download the templates | `nuclei -update-templates` |

Nuclei also downloads the templates automatically on its first run.

**Other install methods and platforms:** see the [official installation guide](https://docs.projectdiscovery.io/opensource/nuclei/install).

## Getting Help

| What | Command / Link |
| --- | --- |
| General help (all flags) | `nuclei -h` |
| Show version | `nuclei -version` |
| Show installed template version | `nuclei -templates-version` |
| Run a diagnostic check | `nuclei -health-check` |
| Official documentation | <https://docs.projectdiscovery.io/tools/nuclei/overview> |
| Report bugs, ask questions | [GitHub Issues](https://github.com/projectdiscovery/nuclei/issues) |
| Community chat | [Discord](https://discord.gg/projectdiscovery) |

## Common Commands

### First steps

| Task | Command |
| --- | --- |
| Scan a single target with the default templates | `nuclei -u https://target.example` |
| Scan a list of targets (one per line) | `nuclei -l targets.txt` |
| Only run templates of certain severities | `nuclei -u https://target.example -s high,critical` |
| Only run templates with certain tags | `nuclei -u https://target.example -tags cve,misconfig` |
| Run a specific template or folder | `nuclei -u https://target.example -t http/cves/` |
| Detect the tech stack and run matching templates | `nuclei -u https://target.example -as` |

Replace `https://target.example` with a target you are authorized to test.

### Output

| Task | Command |
| --- | --- |
| Show findings only | `nuclei -u https://target.example -silent` |
| Plain text file | `nuclei -u https://target.example -o results.txt` |
| JSON file | `nuclei -u https://target.example -je results.json` |
| JSONL file (one finding per line) | `nuclei -u https://target.example -jle results.jsonl` |
| SARIF file (for GitHub code scanning) | `nuclei -u https://target.example -se results.sarif` |
| Markdown report (one file per finding) | `nuclei -u https://target.example -me report/` |
| Show scan progress | `nuclei -u https://target.example -stats` |

### Rate limiting

| Task | Command |
| --- | --- |
| Limit requests per second (default 150) | `nuclei -u https://target.example -rl 20` |
| Limit parallel templates (default 25) | `nuclei -u https://target.example -c 10` |

Lower these values when scanning production systems.

### Updates

| Task | Command |
| --- | --- |
| Update the Nuclei engine via Homebrew | `brew upgrade nuclei` |
| Update the templates | `nuclei -update-templates` |

## Next Steps

| Task | Command |
| --- | --- |
| List templates matching your filters | `nuclei -tl -tags cve -s critical` |
| List all available tags | `nuclei -tgl` |
| Validate your own template | `nuclei -validate -t my-template.yaml` |
| Run your own template | `nuclei -u https://target.example -t my-template.yaml` |

See [Templates](https://docs.projectdiscovery.io/templates/introduction) to learn how to write your own.

## Links / References

| Resource | Link |
| --- | --- |
| Documentation | <https://docs.projectdiscovery.io/tools/nuclei/overview> |
| Running Nuclei (all options explained) | <https://docs.projectdiscovery.io/tools/nuclei/running> |
| Source code | <https://github.com/projectdiscovery/nuclei> |
| Releases | <https://github.com/projectdiscovery/nuclei/releases> |
| Template library | <https://github.com/projectdiscovery/nuclei-templates> |
| Template documentation | <https://docs.projectdiscovery.io/templates/introduction> |
| GitHub Action | <https://github.com/projectdiscovery/nuclei-action> |
