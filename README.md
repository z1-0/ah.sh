<div align="center">

# ah.sh

_Ad-hoc development shells powered by Nix_

[![CI](https://img.shields.io/github/actions/workflow/status/z1-0/ah.sh/ci.yml?style=flat-square)](https://github.com/z1-0/ah.sh/actions)
[![Release](https://img.shields.io/github/v/release/z1-0/ah.sh?style=flat-square)](https://github.com/z1-0/ah.sh/releases)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[Features](#features) • [Installation](#installation) • [Usage](#usage) • [Configuration](#configuration)

</div>

Type `ah rust go` to get a Nix dev shell with both toolchains. `ah` writes the flake for you, caches it as a session, and reuses the profile next time, so you never write a `flake.nix`.

```bash
# Need Rust and Go? Done.
ah rust go

# You're in a nix develop shell with all tools available
```

## Features

- **Several languages at once**: `ah rust go` puts both toolchains in one shell
- **Short names**: `py` for Python, `rb` for Ruby, and so on
- **Two providers**: templates from [devenv](https://devenv.sh) or [dev-templates](https://github.com/the-nix-way/dev-templates)
- **Sessions**: Nix profiles cached by provider and language set, pinned against GC
- **Completions**: Bash, Zsh, Fish, Elvish, and PowerShell, including dynamic language and session names
- **Logging**: one JSON log file per day, with optional console output

## Why ah

Most Nix dev-shell tools want a manifest in your project first. `ah` is for the times you just need a toolchain now, in whatever directory you happen to be in.

| Tool               | Needs a project file | Ad-hoc shell from args | Reuses cached builds               |
| ------------------ | -------------------- | ---------------------- | ---------------------------------- |
| `ah`               | no                   | yes                    | yes, keyed by provider + languages |
| Devbox             | `devbox.json`        | no                     | yes, per project                   |
| Flox               | manifest             | no                     | yes, per environment               |
| Hand-written flake | `flake.nix`          | no                     | yes, per project                   |

When not to use it:

- **No manifest.** `ah` does not write a project file. Use Devbox, Flox, or a checked-in `flake.nix` when the environment must be reproducible for a team.
- **One version per language.** A session is identified by `provider + language set`, so Python 3.9 and Python 3.11 cannot coexist in the same session. This is intentional.
- **Nix required.** `ah` shells out to `nix` and stops if it is missing.

## Install

[Nix](https://nixos.org) with Flakes enabled is required. The [Determinate Nix Installer](https://install.determinate.systems/) sets that up.

### Imperative (Nix Profile)

```bash
nix profile install github:z1-0/ah.sh
```

### Declarative (Nix Flake)

Add to your `flake.nix` inputs:

```nix
inputs.ah.url = "github:z1-0/ah.sh";
```

Then add it to your system or home packages:

```nix
environment.systemPackages = [
  inputs.ah.packages.${system}.default
];
```

### Run without installing

```bash
nix run github:z1-0/ah.sh -- rust go
```

### Binary Cache

Pre-built binaries come from [Cachix](https://app.cachix.org). Pick **one** option.

#### Option A: Imperative (CLI)

Requires the `cachix` CLI (`nix profile install nixpkgs#cachix`).

```bash
cachix use z1-0
```

#### Option B: Declarative (NixOS / Home Manager)

```nix
nix.settings = {
  substituters = [ "https://z1-0.cachix.org" ];
  trusted-public-keys = [ "z1-0.cachix.org-1:FS7lPgL0StRBOPrlu0RgdCL7LafUI23+U6Iivdw5QK8=" ];
};
```

## Usage

### Creating dev shells

```bash
# Shorthand: languages as positional args
ah rust go

# Explicit subcommand
ah use rust go

# Specify a provider for one shell
ah use python --provider devenv
ah -p devenv python

# List languages supported by each provider
ah provider list
ah provider show devenv
```

### Session management

```bash
# List all sessions (index, ID, age, provider, languages)
ah session list

# Restore a session by index or 8-char ID
ah session restore 1
ah session restore a3f8c2d1

# Restore from directory history (interactive)
ah restore

# Update session dependencies (re-runs nix flake update)
ah session update
ah update 1

# Remove sessions
ah session remove 1 2
ah session remove a3f8c2d1

# Clear all sessions
ah session clear
```

### Command aliases

| Alias            | Equivalent           |
| ---------------- | -------------------- |
| `ah <languages>` | `ah use <languages>` |
| `ah restore`     | `ah session restore` |
| `ah update`      | `ah session update`  |

### Shell completions

```bash
# Generate completions for your shell
ah completion bash
ah completion zsh
ah completion fish
ah completion elvish
ah completion powershell
```

If you installed through Nix, Bash, Zsh, and Fish completions come along automatically, installed by a postInstall hook. For Elvish and PowerShell, add `source <(ah completion <shell>)` to your profile. Language names and session IDs complete dynamically in all of them.

## How It Works

```mermaid
flowchart LR
    A["ah rust go"] --> B["resolve languages and provider"]
    B --> C{"session cached?"}
    C -->|yes| D["restore Nix profile"]
    C -->|no| E["generate flake.nix and build"]
    E --> D
    D --> F["nix develop shell"]
```

A session is keyed by provider and language set, not by directory. `ah` keeps the metadata around so you can list, restore, update, or remove the session later. It also records which directory you used each session in, which is how a bare `ah restore` knows to show only the sessions from the current directory.

<a id="configuration"></a>

<details>
<summary><b>Configuration reference</b></summary>

`ah` creates `~/.config/ah/config.toml` on first run:

```toml
# $schema: https://raw.githubusercontent.com/z1-0/ah.sh/main/src/assets/config.schema.json

# Provider type: devenv or dev-templates
provider = "dev-templates"

# File log level: trace, debug, info, warn, error, off
# log = "info"

# Leave empty to use the $SHELL environment variable
# shell = "zsh"
```

Override any setting with an `AH_` environment variable:

```bash
AH_PROVIDER=devenv ah rust
```

The schema lives at [`src/assets/config.schema.json`](src/assets/config.schema.json).

### Files and paths

| Path                          | Purpose                                                              |
| ----------------------------- | -------------------------------------------------------------------- |
| `~/.config/ah/config.toml`    | User configuration                                                   |
| `~/.cache/ah/sessions/<id>/`  | Generated flake, lock file, Nix profile, metadata, directory history |
| `~/.cache/ah/current_session` | Active session for `ah update`                                       |
| `~/.local/share/ah/logs/`     | Daily JSON log files                                                 |

### Supported languages

- **[devenv](src/assets/providers/devenv/supported_languages.json)** — 66 languages
- **[dev-templates](src/assets/providers/dev-templates/supported_languages.json)** — 45 languages

Each list has a `language_aliases.json` beside it. `py` and `rb` work with both providers, as do `c++`/`cpp` and `js`. `ts` works only with devenv.

</details>

## Troubleshooting

- **`Nix not found`**: install Nix with flakes enabled, then re-run. `ah` checks for `nix` before entering a shell.
- **Config parse errors**: validate `~/.config/ah/config.toml` against the schema, or delete it and let `ah` regenerate the default.
- **Debug output**: set `RUST_LOG=debug` for console logs, or `log = "debug"` in config for the JSON log files under `~/.local/share/ah/logs/`.

## License

[MIT](LICENSE)
