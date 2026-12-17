# Nmap: Getting Started

> Covers Nmap **7.x** on **macOS**, using zsh. Links to other platforms are in the Install section.

## Description

Nmap ("Network Mapper") discovers hosts on a network and finds out which ports are open, which services and versions are running, and often which operating system a host uses. Its scripting engine (NSE) extends it with checks for common misconfigurations and vulnerabilities.

Typical use: get an overview of what is reachable in a network, or verify that a firewall only exposes the ports you expect.

> **Only scan systems you own or are explicitly authorized to test.** Scanning third-party networks without permission may be illegal. For practice, the Nmap project allows scanning `scanme.nmap.org`.

## Install

Install [Homebrew](https://brew.sh/) first.

| Task | Command |
| --- | --- |
| Install via Homebrew | `brew install nmap` |
| Verify the install | `nmap --version` |

**Other install methods and platforms:** see the [official download page](https://nmap.org/download.html).

## Getting Help

| What | Command / Link |
| --- | --- |
| Short help (all options) | `nmap -h` |
| Help for an NSE script | `nmap --script-help http-title` |
| Show version | `nmap --version` |
| Reference guide (man page) | <https://nmap.org/book/man.html> |
| Free online book | <https://nmap.org/book/> |
| NSE script documentation | <https://nmap.org/nsedoc/> |
| Report bugs | [GitHub Issues](https://github.com/nmap/nmap/issues) |

## Common Commands

### First steps

| Task | Command |
| --- | --- |
| Scan the 1000 most common ports | `nmap scanme.nmap.org` |
| Find live hosts in a subnet (no port scan) | `nmap -sn 192.168.1.0/24` |
| Scan specific ports | `nmap -p 22,80,443 192.168.1.10` |
| Scan all 65535 TCP ports | `nmap -p- 192.168.1.10` |
| Detect service versions | `nmap -sV 192.168.1.10` |
| Detect the operating system | `sudo nmap -O 192.168.1.10` |
| Aggressive scan (OS, versions, default scripts, traceroute) | `sudo nmap -A 192.168.1.10` |
| Scan UDP ports (slow) | `sudo nmap -sU --top-ports 20 192.168.1.10` |

Some scan types, including `-O` and `-sU`, need raw packet access. On macOS,
use `sudo` for these scans. Replace the example addresses with systems you are
authorized to test.

### Example: inspect a web server

| Task | Command |
| --- | --- |
| Web ports, server software and version, OS guess, page title | `sudo nmap -sV -O --script http-server-header,http-title -p 80,443,8080 192.168.1.10` |

What each part does:

| Option | Purpose |
| --- | --- |
| `-p 80,443,8080` | Check the common web ports |
| `-sV` | Identify the web server and its version (e.g. Apache httpd 2.4.x, nginx 1.2x.x) |
| `-O` | Guess the operating system |
| `--script http-server-header` | Show the raw `Server` header the web server sends |
| `--script http-title` | Show the title of the start page |

Sample output (shortened):

```text
PORT     STATE  SERVICE  VERSION
80/tcp   open   http     Apache httpd 2.4.62 ((Debian))
|_http-server-header: Apache/2.4.62 (Debian)
|_http-title: Welcome to Example Corp
443/tcp  open   ssl/http Apache httpd 2.4.62 ((Debian))
8080/tcp closed http-proxy
OS details: Linux 5.0 - 6.2
```

If the version or OS shows up like this, an attacker can see it too. A well-hardened server reveals as little as possible, for example with `ServerTokens Prod` (Apache) or `server_tokens off;` (nginx). OS detection works best when at least one open and one closed port are found.

### Output

| Task | Command |
| --- | --- |
| Show progress and more details | `nmap -v 192.168.1.10` |
| Normal text file | `nmap -oN scan.txt 192.168.1.10` |
| XML file (for other tools) | `nmap -oX scan.xml 192.168.1.10` |
| All formats at once | `nmap -oA scan 192.168.1.10` |
| Show only open ports | `nmap --open 192.168.1.0/24` |

`-oA scan` writes `scan.nmap`, `scan.xml` and `scan.gnmap` in one run.

### Timing

| Task | Command |
| --- | --- |
| Faster scan on reliable networks | `nmap -T4 192.168.1.10` |
| Slower, less noisy scan | `nmap -T2 192.168.1.10` |

The default is `-T3`. Avoid `-T5` on production networks.

## Next Steps

The Nmap Scripting Engine (NSE) runs additional checks on discovered services:

| Task | Command |
| --- | --- |
| Run the default scripts | `nmap -sC 192.168.1.10` |
| Run a specific script | `nmap --script http-title -p 80,443 192.168.1.10` |
| Run a script category | `nmap --script vuln 192.168.1.10` |

Script categories like `vuln` or `intrusive` can affect the target. Read the [NSE documentation](https://nmap.org/nsedoc/) before using them.

## Links / References

| Resource | Link |
| --- | --- |
| Official website | <https://nmap.org> |
| Download | <https://nmap.org/download.html> |
| Reference guide | <https://nmap.org/book/man.html> |
| Nmap Network Scanning (free book) | <https://nmap.org/book/> |
| NSE script documentation | <https://nmap.org/nsedoc/> |
| Source code | <https://github.com/nmap/nmap> |
