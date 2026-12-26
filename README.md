# evnx — .env Security & Validation Action

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-evnx--action-blue?logo=github)](https://github.com/marketplace/actions/evnx-env-security-validation)
[![evnx](https://img.shields.io/badge/evnx-CLI-green)](https://evnx.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Validate, scan, diff, and doctor your `.env` files in CI — catching secrets, placeholder values, misconfigs, and drift before they ship.

Built on [evnx](https://evnx.dev) — the Rust CLI for `.env` lifecycle management.

---

## Quick start

```yaml
# .github/workflows/env-check.yml
name: .env security check

on: [pull_request, push]

jobs:
  env-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Scan for secrets
        uses: urwithajit9/evnx-action@v1
        with:
          command: scan
          severity: high        # block the PR on high and critical findings
          format: github        # inline PR annotations
```

`severity` is the lowest level that is reported, counted and fails the job
(`critical` \| `high` \| `medium` \| `low`); leave it out to report everything.
It needs evnx ≥ 0.13.0, which `latest` is — see *Versioning* if you pin `version:`.

---

## Inputs

| Input | Description | Default |
|---|---|---|
| `command` | evnx command: `scan` \| `validate` \| `diff` \| `doctor` \| `convert` \| `sync` \| `spec` | `scan` |
| `path` | Directory or file to operate on | `.` |
| `format` | Output format. `scan`: `pretty` \| `json` \| `sarif` \| `github`; `validate`: `pretty` \| `json` \| `github` (`github-actions` before evnx 0.15; the action translates it); other commands ignore it | `""` (each command's own default) |
| `strict` | `validate`: exit 1 on warnings, not just errors, and report names the template lacks. Needs evnx ≥ 0.12.0 | `false` |
| `exit_zero` | Report findings but always exit 0 | `false` |
| `severity` | `scan` only. Lowest severity to report, count and exit on: `critical` \| `high` \| `medium` \| `low`. `high` is the usual CI gate. Needs evnx ≥ 0.13.0 (older CLIs filtered on confidence — the action warns) | `""` (the CLI's default, `low`) |
| `confidence` | `scan` only. Lowest confidence to report, count and exit on: `high` \| `medium` \| `low`. A finding must pass both `severity` and `confidence`. Needs evnx ≥ 0.13.0 — fails with a clear message on an older `version:` | `""` (the CLI's default, `low`) |
| `env_file` | Path to the `.env` file (`validate`, `diff`, `sync`) | `.env` |
| `example_file` | Path to the `.env.example` file (`validate`, `diff`, `sync`, `spec`) | `.env.example` |
| `convert_to` | Target format for the `convert` command | `json` |
| `convert_output` | Output file path for `convert` | `""` |
| `version` | evnx **CLI** version, e.g. `v0.16.1` or `0.16.1`. See *Versioning* below | `latest` |


## Versioning — two numbers, and they are not the same

| | |
|---|---|
| `uses: urwithajit9/evnx-action@v1` | the **action's** version |
| `with: version: v0.16.1` | the **evnx CLI** version it installs |

⚠️ **Pinning one does not pin the other.** `@v1` tracks the latest v1.x of this
action, which installs the latest CLI unless you say otherwise. To pin the tool
your CI actually runs, set `version:`.

```yaml
- uses: urwithajit9/evnx-action@v1     # action: latest v1.x  ← recommended
  with:
    command: scan
    version: v0.16.1                   # CLI: pinned
```

Other refs for the action itself:

```yaml
uses: urwithajit9/evnx-action@v1.2.0   # an exact action release
uses: urwithajit9/evnx-action@main     # unreleased — may break
```

ⓘ This repository also carries tags that mirror CLI versions (`v0.3.8` …
`v0.13.0`, and a floating `v0`), created by the evnx release pipeline until
2026-11. Two numbering schemes in one namespace meant `@v0.13.0` looked like a
CLI pin and was not. They are kept so existing workflows don't break, but
**don't use them: the action publishes `v1` / `v1.x` only.** Pin the CLI with
`version:`.

ⓘ `v0.5.0` and `v0.5.1` of the CLI have no release assets — failed release runs.
Pinning either fails the install with a 404, by design rather than silently.

### Integrity

Every install verifies the release's published `.sha256` before the binary runs.
A mismatch aborts the step.

## Outputs

| Output | Description |
|---|---|
| `findings` | Number of findings detected |
| `result` | Raw text output from the evnx command |
| `exit_code` | Exit code returned by evnx |

---

## Examples

### Secret scanning with SARIF (Security tab)

```yaml
- name: Scan for secrets → Security tab
  id: evnx
  uses: urwithajit9/evnx-action@v1
  with:
    command: scan
    format: sarif
    exit_zero: "true"       # let the upload run; the Security tab shows findings

- name: Write the SARIF file
  if: always()
  env:
    SARIF: ${{ steps.evnx.outputs.result }}
  run: printf '%s' "$SARIF" > evnx.sarif

- name: Upload SARIF
  if: always()
  uses: github/codeql-action/upload-sarif@v4
  with:
    sarif_file: evnx.sarif
    category: evnx
```

ⓘ The action does not write a file: the SARIF document is the step's `result`
output, written to disk in the second step. Step outputs are limited to 1 MB per
job, which a scan stays well under unless it reports thousands of findings.

### Scan — adopt on a repository that already has findings

`evnx scan` reads a baseline and evnx's rule packs from `.evnx/`. Commit them,
and CI uses exactly what you accepted locally, with no download:

```bash
evnx scan --update-baseline --reason fix-later   # once, locally: accept today's findings
git add .evnx/baseline.json .evnx/rules/ .evnx/rules.lock 2>/dev/null
git commit -m "evnx: scan baseline"
```

```yaml
- name: Scan for new secrets only
  uses: urwithajit9/evnx-action@v1
  with:
    command: scan
    severity: high
```

The baseline holds fingerprints only, never a value, so it is safe to commit. A
finding already in it is reported as known and does not fail the step; a new
one does. Rule packs (`evnx scan rules add …`) are checked against the sha256 in
`.evnx/rules.lock`, so CI never fetches rules on its own. The scan skips evnx's
own files in `.evnx/` (evnx 0.16.0 and later).

### Validate — strict mode (block on warnings)

```yaml
- name: Validate .env
  uses: urwithajit9/evnx-action@v1
  with:
    command: validate
    strict: "true"
    format: github             # inline annotations on the PR (github-actions before evnx 0.15)
```

### Diff — catch .env/.env.example drift

```yaml
- name: Check .env drift
  uses: urwithajit9/evnx-action@v1
  with:
    command: diff
```

It fails when a name is missing from or extra in `.env`, and lists the names, never
a value. `.env` has to exist on the runner: write it in an earlier step.

### Sync — has the template kept up with `.env`?

```yaml
- name: Check that .env.example is complete
  uses: urwithajit9/evnx-action@v1
  with:
    command: sync
```

⚠️ **Since v1.3.0 `sync` only checks.** It runs `evnx sync --check --direction forward`:
exit 1 when `.env` has names the template lacks, and nothing is written. Before, it edited
the template on the runner and always passed. If your workflow commits that edit, replace
the step with `run: evnx sync --direction forward --yes` after a step that installs evnx.

### Spec — check the contract, with no `.env`

```yaml
- name: Check .env.example against .evnx.toml
  uses: urwithajit9/evnx-action@v1
  with:
    command: spec
```

Runs `evnx spec check`: the names in the template against `[vars]` in `.evnx.toml`. A CI
checkout has no `.env`, so this is the drift check that works there. Needs evnx ≥ 0.12.0.

### Doctor — full health check

```yaml
- name: .env health check
  uses: urwithajit9/evnx-action@v1
  with:
    command: doctor
```

### Convert to Kubernetes secret

```yaml
- name: Convert to k8s Secret
  uses: urwithajit9/evnx-action@v1
  with:
    command: convert
    convert_to: kubernetes
    convert_output: k8s-secret.yaml

- name: Apply secret
  run: kubectl apply -f k8s-secret.yaml
```

### Non-blocking scan (report but don't block PR)

```yaml
- name: Scan (advisory only)
  uses: urwithajit9/evnx-action@v1
  with:
    command: scan
    exit_zero: "true"
    format: github
```

### Use outputs in later steps

```yaml
- name: Scan
  id: scan
  uses: urwithajit9/evnx-action@v1
  with:
    command: scan
    format: json

- name: Comment findings count
  if: steps.scan.outputs.findings != '0'
  run: |
    echo "::warning::evnx found ${{ steps.scan.outputs.findings }} secret(s)"
```

### Full security pipeline

```yaml
name: Full .env security pipeline
on: [pull_request]

jobs:
  env-security:
    runs-on: ubuntu-latest
    permissions:
      security-events: write   # needed for SARIF upload
      contents: read

    steps:
      - uses: actions/checkout@v4

      - name: Scan for secrets
        id: scan
        uses: urwithajit9/evnx-action@v1
        with:
          command: scan
          format: sarif
          exit_zero: "true"

      - name: Write the SARIF file
        if: always()
        env:
          SARIF: ${{ steps.scan.outputs.result }}
        run: printf '%s' "$SARIF" > evnx.sarif

      - name: Upload SARIF to Security tab
        if: always()
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: evnx.sarif
          category: evnx

      - name: Validate configuration
        uses: urwithajit9/evnx-action@v1
        with:
          command: validate
          strict: "true"

      - name: Check drift
        uses: urwithajit9/evnx-action@v1
        with:
          command: diff
```

---

## What evnx detects

**Secrets** — AWS Access Keys, Stripe live/test keys, GitHub PATs, OpenAI keys, Anthropic keys, RSA/EC private keys, high-entropy strings.

**Misconfiguration** — placeholder values (`YOUR_KEY_HERE`, `CHANGE_ME`), boolean string traps (`DEBUG="False"` is truthy in Python), weak `SECRET_KEY`, `localhost` URLs in production configs, suspicious port patterns.

**Drift** — variables present in `.env` but missing from `.env.example`, and vice versa.

---

## Links

- [evnx.dev](https://evnx.dev) — documentation and guides
- [urwithajit9/evnx](https://github.com/urwithajit9/evnx) — Rust source
- [GitHub Actions integration guide](https://evnx.dev/guides/integrations/github-actions)

## License

MIT — see [LICENSE](LICENSE).