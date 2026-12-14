# Vale snap spread tests

These suites exercise the Vale snap end to end. Each suite is a directory
under `tests/` with a `task.yaml`; spread discovers them automatically.

## Suites

| Suite | What it covers |
|-------|----------------|
| `smoke/` | Basic install, `vale sync`, linting of `.adoc`/`.rst`, and `vale-ls` presence |
| `cli-flags/` | `--output` (JSON/line/CLI), `--no-wrap`, `--minAlertLevel`, `--glob`, `--ext` (stdin), `--no-exit` |
| `styles/` | Microsoft, Google, write-good and Joblint packages, plus a combined multi-package config |
| `config-variations/` | Custom vocabularies, disabling rules with `Rule = NO`, `MinAlertLevel`, inline `vale off/on` comments, Vale-only style, `VALE_CONFIG_PATH`, per-format sections |
| `exit-codes/` | Exit code 0 (clean), 1 (errors), 2 (missing path/flag/argument), and `--no-exit` |
| `commands/` | `ls-config`, `ls-dirs`, `ls-vars`, `ls-metrics`, `--version` |
| `integration/` | A multi-format documentation tree (AsciiDoc + Markdown + reStructuredText) linted as a project |
| `vale-ls/` | `vale-ls --help/--version` and a real LSP `initialize` handshake over stdio |
| `confinement/` | Strict confinement, declared plugs (`home`, `network`, `removable-media`, `dot-vale`) and access to the synced styles/config |

## Running

```sh
# Everything on Ubuntu 24.04
spread garden:ubuntu-cloud-24.04

# A single suite
spread garden:ubuntu-cloud-24.04:tests/cli-flags

# Against a locally built snap
snapcraft pack
spread garden:ubuntu-cloud-24.04 tests/cli-flags CHANNEL=local
```

Note that `spread.yaml` defines five channels (`latest/stable`, `latest/candidate`,
`latest/beta`, `latest/edge`, `local`) for two Ubuntu releases, so the full matrix
is large. Pass a suite name and/or `CHANNEL=` to keep runs short.

## Adding a suite

1. Create `tests/<name>/task.yaml` with `summary`, `prepare`, `restore` and `execute`.
2. Keep the `execute` block shell-compatible; spread's task shell runs with `set -e`,
   so guard any command that is *expected* to exit non-zero (for example
   `vale --output=JSON file > out.json || true` when the file has alerts).
3. Verify the YAML parses (`spread -list`) before pushing.
