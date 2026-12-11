<!-- Stamped by github-policy (`policy sync`) from its STANDARDS.md. Do not edit here; change github-policy. -->

# Engineering standards

The floor every repo meets, human or agent, whatever the language. Defined
here once (DESIGN.md principle 10): a repo may add to it in its own
`AGENTS.md` and `ci/check`, never lower it. Every stamped `AGENTS.md` links
here. Where a rule is checked by machine, the check is named; the rest is
for the author and the reviewer.

## The floor

1. **Tests with every change.** A behaviour change ships with a test that
   fails without it; a bug fix with the test that reproduces the bug. The
   PR template's "How tested" says what ran. Tests run in `ci/check`.
2. **No secrets or personal data, anywhere.** Not in code, tests, fixtures,
   logs, comments, commit messages, issues or PR text. Secrets live in BWS
   (`homelab-cluster`) and reach a Job by `ExternalSecret` (DESIGN.md#secrets).
   A leaked secret is rotated first, then removed; it is never ignored.
   Repos with `data_class = "financial"` use synthetic money, holdings and
   returns, and mark such lines `policy: synthetic`.
   *Checked*: `gitleaks`, `trivy` (secret scanner), `data-class`, and the
   PR template and bug form checkboxes.
3. **Errors are handled.** No bare `except:` or silently swallowed errors;
   fail loudly with a message that says what to do. Logs never print a
   secret or a token, even on error. *Checked (python)*: ruff baseline
   (bugbear `B`, bandit `S110`/`S112`).
4. **Dependencies are pinned.** Lock files for packages; images by digest;
   GitHub Actions by SHA (enforced by the repo setting); downloaded tools
   by version and checksum. Renovate moves the pins; nobody floats a tag.
   *Checked*: `trivy` (known vulnerabilities, HIGH and CRITICAL), `renovate`
   (config validity), `hadolint` (unpinned packages in Dockerfiles).
5. **No dead code.** No commented-out code, unused imports, variables or
   functions, or flags nobody sets; delete it, git remembers. *Checked
   (python)*: ruff baseline (`F`).
6. **CI is Docker-free.** `ci/check` needs no Docker and no root: tools are
   native binaries pinned by version and checksum, installed in user space
   (`$RUNNER_TEMP`, `~/.local`, `setup-*` actions, `.deb` + `dpkg -x`). Only
   image tests (`ci/test-image`, `pr_image_build`) run where Docker is.
   *Checked*: the cluster runners have neither.
7. **Workflows come from github-policy.** Only the stamped `main.yml`; repo
   behaviour lives in `ci/`. Stamped files are changed in github-policy, not
   in the repo. *Checked*: `workflows`.
8. **Clean files.** Valid YAML, JSON and TOML; no conflict markers; no file
   over 5 MB; no trailing whitespace; a final newline (`.editorconfig`
   matches). Shell scripts pass ShellCheck. *Checked*: `hygiene`,
   `shellcheck`.
9. **PR titles are `type: subject`** (`feat`, `fix`, `docs`, `style`,
   `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`, `deps`,
   `security`; optional `(scope)` and `!`). The squash commit takes the
   title. *Checked*: `pr-title` (blocks bots; advises Jonathan).

## Profiles

### python

- `policy sync` stamps an exact copy of `standards/ruff-baseline.toml` at
  `.github/ruff-baseline.toml`. Add `extend = ".github/ruff-baseline.toml"`
  to the top level of the repo's `ruff.toml` or `.ruff.toml`, or under
  `[tool.ruff]` in `pyproject.toml`. For configs in subdirectories, use a
  path relative to the config file. The gate advises when the setting is
  missing or points elsewhere. The baseline selects an exact set of rules.
  Add repo-specific rules with `lint.extend-select`. A `lint.select` in the
  repo config replaces the baseline selection and triggers a gate advisory.
- The baseline includes pycodestyle errors (`E4`, `E7`, `E9`), pyflakes
  (`F`), bugbear (`B`), and selected bandit rules (`S`). It leaves out
  `S101` (asserts in tests) and `S603`/`S607` (subprocess calls) and keeps
  `S602` (`shell=True`). Repos may enable
  more rules and ignore rules outside the baseline. An `ignore`,
  `extend-ignore`, `per-file-ignores` or `extend-per-file-ignores` entry
  covering a baseline rule fails the gate in block mode. Use `# noqa: CODE`
  with a reason for an individual exception.
- Pre-commit runs the same Ruff version as the gate. Pin the
  `astral-sh/ruff-pre-commit` revision to the gate's Ruff version and keep the
  baseline rules active in the hook arguments. Renovate groups Ruff updates
  and targets the version in each repo's pinned policy release. The gate
  advises when the hook revision differs or `--ignore` or `--extend-ignore`
  drops a baseline rule.
- **Clean on change.** The gate runs Ruff on changed Python files. In block
  mode, findings on lines a PR adds or modifies are errors. Findings on
  other lines are advisory warnings. Full-repo runs treat findings on all
  lines as errors in block mode.
- Type checking, formatting and further rules are the repo's own, in
  `ci/check`.

## Security scanning

Decided 2026-12-06: there is no CodeQL or other deep SAST. Code scanning on
private repos needs GitHub Advanced Security, which this account doesn't
have. Security scanning is:

- bandit rules through the Ruff baseline (Python): SQL built from strings,
  weak crypto and TLS, `shell=True`, hard-coded secrets and temp paths;
- `gitleaks` for secrets in every PR's commits;
- Trivy for vulnerable dependencies, misconfiguration and images (the gate,
  and each image repo's `ci/test-image` before a push).

Semgrep in the gate is the next step if this proves too shallow.

## Exceptions

Only where a check allows one, with a reason and an end date:

- Trivy: `.trivyignore.yaml`, each entry with `statement` (why it does not
  apply) and `expired_at` (when to look again). An expired entry fails.
- Lint rules: inline (`# noqa: CODE`, `# shellcheck disable=SC...`,
  `# hadolint ignore=DL...`) with a comment saying why, never repo-wide.
- Secrets: none. Rotate and remove.

Anything else is a change to this file, through a PR to github-policy.
