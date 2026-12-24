# Changelog

All notable changes to this project are documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). From the first tagged release on, release-please writes each version's section from Conventional Commit subjects.

## Before the first release

### Added

- `CHANGELOG.md`, in Keep a Changelog format.
- `--version` on `tools/schema_lint.py`, `tools/schema_dist.py` and `tools/schema_bench.py`: prints the Pyramid Schema spec version the tool implements and exits 0 ([#21](https://github.com/bamr87/SCHEMA/issues/21)).
- `schema_lint.py check` warns about unfilled `TODO` placeholders left by `init` or `check --fix` — one warning per `SCHEMA.md`, naming its relative path, the count and the first line. Under `--werror` this fails the gate, so consumers that re-vendor the linter while still carrying scaffolded TODOs will go red until they fill them in ([#24](https://github.com/bamr87/SCHEMA/issues/24)).
- `schema_dist.py verify --require-all`: fail when a payload file has no copy in the consumer ([#15](https://github.com/bamr87/SCHEMA/issues/15)).

### Fixed

- `schema_dist.py verify` now counts and reports `absent` payload files in its verdict line, and skips copies under `.git/` and `node_modules/` by path part instead of a substring of the absolute path ([#15](https://github.com/bamr87/SCHEMA/issues/15)).

## History

No versions have been tagged yet. The project started on 2026-07-15 and has 19 commits on `main`. The most recent changes:

- 2026-10-17: docs(readme): align README with the portfolio standard ([#7](https://github.com/bamr87/SCHEMA/pull/7))
- 2026-10-03: Register LICENSE in SCHEMA.md
- 2026-10-03: Add MIT license
- 2026-09-12: chore(dev): adopt the fleet .vscode run/debug convention ([#6](https://github.com/bamr87/SCHEMA/pull/6))
- 2026-09-02: feat(dist): give the package a maintenance loop and a distribution contract ([#5](https://github.com/bamr87/SCHEMA/pull/5))
- 2026-08-18: chore: untrack ephemeral session lock and gitignore .claude/*.lock
- 2026-07-17: Add federation: pyramids stack at repo boundaries, seams verified
- 2026-08-10: fix(lint): a schema registering its own SCHEMA.md row is no longer reported missing ([#4](https://github.com/bamr87/SCHEMA/pull/4))
- 2026-08-06: chore: bump GitHub Actions to latest stable versions ([#3](https://github.com/bamr87/SCHEMA/pull/3))
- 2026-08-04: feat(lint): ship check --fix; repair seeded-protocol template reference ([#1](https://github.com/bamr87/SCHEMA/pull/1))
- 2026-07-15: Add effectiveness and token-reduction report
- 2026-07-15: Add schema_bench context-cost benchmark, its tests, and CI
- …and 2 earlier changes.

The full record is in the [commit history](https://github.com/bamr87/SCHEMA/commits/main) and the [merged pull requests](https://github.com/bamr87/SCHEMA/pulls?q=is%3Apr+is%3Amerged).
