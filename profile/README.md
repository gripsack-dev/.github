<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gripsack-dev/.github/main/profile/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/gripsack-dev/.github/main/profile/logo-light.svg" width="96" height="96" alt="Gripsack logo: the brackets of a TOML table as a bag with a grip">
</picture>

# Gripsack

**Your tools, environments and dotfiles in one TOML file.**

[gripsack.dev](https://gripsack.dev) · [Get started](https://gripsack.dev/start.html) · [Reference](https://gripsack.dev/reference.html) · [Outside Gripsack](https://gripsack.dev/outside.html) · [Wiki](https://github.com/gripsack-dev/gripsack/wiki) · [Source](https://github.com/gripsack-dev/gripsack)

</div>

Gripsack pins tools from GitHub releases, Git and Conda, runs commands in named environments, and owns the files it places in your home directory: you read the plan, apply it, and can roll back.

```toml
# A tool from a GitHub release. gripsack.lock owns the exact version.
[packages.ripgrep]
source = "github_release"
repo = "BurntSushi/ripgrep"
asset = "ripgrep-{version}-x86_64-unknown-linux-musl.tar.gz"
archive_root = "single_directory"
commands = { rg = "rg" }

# One coherent Conda solve, locked as a whole.
[packages.python]
source = "conda_environment"
channels = ["conda-forge"]
requirements = "glibc"
layout = "prefix_materialized"
packages = { python = "3.13.*", pytest = "*", ruff = "*" }
commands = { python = "bin/python", pytest = "bin/pytest", ruff = "bin/ruff" }

# A named environment for one command or one shell.
[environments.dev]
packages = ["python"]
target = "linux"
env = { PYTHONDONTWRITEBYTECODE = "1" }

# What lands in your home directory, and how it is owned.
[profiles.home.command_links]
directory = "~/.local/bin"
packages = ["ripgrep"]

[[profiles.home.files]]
source = { kind = "repo_tree", path = "config/nvim" }
destination = "~/.config/nvim"
ownership = "symlink"

[[profiles.home.files]]
source = { kind = "repo_file", path = "shell/bashrc.sh" }
destination = "~/.bashrc"
ownership = "managed_block"
marker = "gripsack-shell"
```

```sh
grip update              # pin versions
grip plan home           # read the change
grip apply home          # a new generation
grip run dev -- pytest   # in an environment
grip rollback            # go back
```

One static Rust binary for Linux x86_64 and WSL2. No daemon, no root. Alpha, MIT.

> [!NOTE]
> **Gripsack 0.7 is in development**, and this page describes it. The current release, 0.63.0, is configured with `gripsack.ts` and does not read `gripsack.toml` yet. [Scope and progress of 0.7](https://github.com/gripsack-dev/gripsack/issues/455) · [Releases](https://github.com/gripsack-dev/gripsack/releases)
