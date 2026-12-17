# mise: Getting started

> Covers mise on macOS, using zsh. Examples target mise 2026.12.8.

## Description

mise manages development tools, project environment variables, and tasks.
Project configuration can select different tool versions automatically when you
change directories.

## Install

Install [Homebrew](https://brew.sh/) first, then install mise:

```bash
brew install mise
mise --version
```

For zsh, add this line to `~/.zshrc` if it is not already present:

```bash
eval "$(mise activate zsh)"
```

Restart the shell, then check the setup:

```bash
mise doctor
```

Activation changes the interactive shell's environment as you move between
directories. It is not required for `mise exec` or `mise run`, which makes
those commands useful in scripts and continuous integration (CI).

For other platforms, see the [installation guide](https://mise.jdx.dev/installing-mise.html).

## Getting help

| Task | Command or link |
| --- | --- |
| General help | `mise --help` |
| Help for a subcommand | `mise use --help` |
| Check the setup | `mise doctor` |
| CLI reference | <https://mise.jdx.dev/cli/> |

## Common commands

### Join an existing project

Before trusting or running a project's mise configuration, read `mise.toml`,
any included configuration, and its tasks. Configuration can execute code or
change your environment. Commands such as `mise install`, `mise exec`, and
`mise run` can trust the project as part of execution.

From the project directory:

```bash
mise install
mise ls --current
mise tasks ls
```

`mise install` installs the configured tools without adding new tool requests
to the configuration.

### Select tools

Set a personal default using the current Node.js long-term support (LTS)
release line:

```bash
mise use --global --fuzzy node@lts
```

This writes `node = "lts"` to the global configuration. It is a moving
request, not an exact version; use `mise upgrade --global node` to install a
newer matching release. A project can override the global selection.

Add a Python version request to the current project's configuration:

```bash
mise use --fuzzy python@3.13
```

`mise use` installs the tool and writes a request to a configuration file. It
normally uses the nearest project config or creates `mise.toml` in the current
directory. The example requests the Python 3.13 line, not necessarily one
exact patch release.

```bash
# See installed tools and the currently selected versions.
mise ls
mise ls --current

# See available releases and the executable mise resolves.
mise ls-remote python
mise which python

# See which configuration files apply.
mise config ls
```

Run a tool temporarily without changing the configured version:

```bash
mise exec python@3.13 -- python --version
```

mise can install the requested tool if it is missing, depending on settings.
The selection applies to this child process, not the current shell.

### Project configuration

An example `mise.toml`:

```toml
[tools]
node = "lts"
python = "3.13"

[env]
APP_ENV = "development"

[tasks.hello]
description = "Show the project environment"
run = 'echo "APP_ENV=$APP_ENV"; node --version; python --version'
```

Commit `mise.toml` so teammates and CI can use the same requests. For exact
resolved tool versions, create and commit a lockfile:

```bash
mise lock
mise install --locked
```

The lockfile can record artifact checksums where available. Commit `.mise/locks/`
too if mise creates it. The lockfile covers tools, not application
dependencies, so keep dependency lockfiles too. A locked install can still
require network access.

### Environment variables

Set and inspect a non-secret project variable:

```bash
mise set APP_ENV=development
mise set APP_ENV
mise exec -- sh -c 'echo "$APP_ENV"'
```

`mise set` writes to configuration. Do not put credentials in a committed
`mise.toml` or directly in shell history. Use a suitable secret manager or
protected local environment files. Be careful when sharing the output of
`mise env` or `mise set`: it can contain sensitive values.

### Tasks

With the example configuration above:

```bash
mise tasks ls
mise tasks info hello
mise run hello
```

Tasks run with the project's tools and environment. mise may install missing
tools before running them. Tasks can also live in executable files under
`mise-tasks/`.

Dependencies in `[tasks.<name>].depends` may run in parallel. Use sequential
run steps when one operation must finish before another starts.

### Update and remove tools

```bash
# Compare installed tools with available versions allowed by the config.
mise outdated

# Preview and apply upgrades within configured version requests.
mise upgrade --dry-run
mise upgrade

# Review upgrades beyond the current version requests.
mise outdated --bump
mise upgrade --bump --dry-run
```

`mise upgrade --bump` changes version requests in configuration. Review that
change and test it before sharing. Upgrades can also update lockfiles; old
installs may be pruned according to mise settings.

To remove a tool from the project configuration:

```bash
mise use --remove python
```

Removing a request does not necessarily uninstall the tool. Inspect
`mise uninstall --help` and `mise prune --help` before removing installed
versions.

### Troubleshooting

```bash
mise doctor
mise config ls
mise ls --current
mise which node
```

If `mise exec -- node --version` works but `node --version` selects another
binary, check shell activation and `PATH`. Editors and other programs that do
not load your shell configuration may need mise's shims.

For Node.js, mise does not read `.nvmrc` or `.node-version` by default; enable
idiomatic version files explicitly if you need them.

## Next steps

Explore the [tool registry](https://mise.jdx.dev/registry.html) and
[backends](https://mise.jdx.dev/dev-tools/backends/) to find tools to manage.
Read the documentation for an unfamiliar backend before using it.

## Links and references

- [Getting started](https://mise.jdx.dev/getting-started.html)
- [Tool management](https://mise.jdx.dev/dev-tools/)
- [Environment variables](https://mise.jdx.dev/environments/)
- [Tasks](https://mise.jdx.dev/tasks/)
- [Lockfiles](https://mise.jdx.dev/dev-tools/mise-lock.html)
- [Node.js support](https://mise.jdx.dev/lang/node.html)
- [CLI reference](https://mise.jdx.dev/cli/)
