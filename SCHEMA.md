---
schema: "0.1"
coverage: strict
---

# SCHEMA — pyramid-schema

> Distribution package for the Pyramid Schema paradigm: spec, seed template, agent protocol, linter, and schematized example repos. It validates itself.

## Conventions

- kebab-case filenames; Markdown for all documents unless a child schema overrides.
- Every commit leaves `python3 tools/schema_lint.py check .` green: schema edits ride with the change they describe.

## Structure

| entry | kind | purpose | rules |
|---|---|---|---|
| `.github/` | dir | GitHub Actions: the per-change gate, the weekly maintenance audit, the @claude handler, Dependabot | terminal |
| `.githooks/` | dir | Version-controlled git hooks (`git config core.hooksPath .githooks`) | |
| `.gitignore` | file | VCS ignores: Python bytecode, OS noise, session locks | |
| `.editorconfig` | file | Editor defaults shared with the rest of the fleet | |
| `DISTRIBUTION.yml` | file | Content-addressed manifest of the vendored surface — what adopters copy and what it must hash to | generated |
| `spec/` | dir | The Pyramid Schema specification, one file per version | required |
| `templates/` | dir | Seed templates copied into new directories | required |
| `protocol/` | dir | Agent-facing protocol text (CLAUDE.md drop-ins) | required |
| `tools/` | dir | The linter and companion tooling | required |
| `docs/` | dir | Essays, posts, and reports about the paradigm; also the constitution and its amendment log | |
| `features/` | dir | Feature catalog `features.yml` (features/v1), linked to PRD.md requirement ids | |
| `example/` | dir | Fully schematized fixture repos used in docs and tests | required |
| `tests/` | dir | Scenario test-suite for the tooling | required |
| `README.md` | file | Human-facing overview and quickstart | required |
| `PRD.md` | file | Product requirements document (goals, users, features, requirements) | |
| `AGENTS.md` | file | Canonical agent instructions: commands, repo rules, and the SCHEMA protocol | required |
| `CLAUDE.md` | file | Claude Code pointer that imports `AGENTS.md` | required |
| `LICENSE` | file | MIT license text | |
| `CHANGELOG.md` | file | Notable changes; new sections are written by release-please | |
| `release-please-config.json` | file | How release-please versions the package and groups the changelog | |
| `.release-please-manifest.json` | file | The last released package version, written by release-please | generated |

## Placement

- New spec version → `spec/`
- New tooling or script → `tools/`
- New vendored (downstream-copied) file → add it to `PAYLOAD` in `tools/schema_dist.py`, then `check . --fix`
- New fixture repo → `example/<name>/` (register it in `example/SCHEMA.md`)
- New essay, post, or report → `docs/`
- Anything unrouted → add a row to this table first, then create it.

## Forbidden

- No source code, specs, or scratch files at repo root.
- Never hand-edit `DISTRIBUTION.yml`; it is generated from the tree.
- Fixture trees under `example/` must stay lint-green; they are test data, not scratch space.
