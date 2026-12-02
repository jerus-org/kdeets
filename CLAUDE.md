# CLAUDE.md

Rules for Claude Code working in this repository. They supplement the
organisation's shared agent rules, which a session loads by attaching the
private agent-rules repository named in the session's environment settings. If
that repository is not attached, say so before the first commit and stop until
the user confirms.

## Non-negotiable rules

These hold whether or not the shared rules are loaded.

- Never commit to `main`. Branch from a freshly fetched `origin/main`.
- Never merge, approve or close a pull request: open it, return the URL, and
  recommend closure.
- Stop and report before any commit, amend or push, and wait for "go",
  "commit and push" or "commit and pr".
- Commits are signed as the agent's GitHub account, never as
  `noreply@anthropic.com`. Check `git var GIT_AUTHOR_IDENT` before the first
  commit.
- Report a security finding privately, never in a public issue, PR, comment, doc
  or commit message. Say nothing public about it, not even that one exists.
- Never print a token or key.

## Overview

**kdeets** is a command-line tool that queries crates.io for information about a
crate: the versions of a crate, the Rust versions its dependencies need, and a
limited local clone of the registry for testing. It ships one crate, `kdeets`
(library `kdeets_lib` and the binary), to crates.io.

## Architecture

```
crates/kdeets/
├── src/
│   ├── main.rs, lib.rs
│   ├── crate_versions.rs   # versions for a crate
│   ├── rust_versions.rs    # Rust versions for dependencies
│   ├── remote.rs           # HTTP transport for the sparse index
│   ├── combo.rs            # a remote sparse index or a local registry
│   ├── setup.rs, setup/    # the limited clone for testing
│   └── error.rs
├── tests/
│   ├── cli_tests.rs        # trycmd snapshots of the CLI
│   ├── cmd/*.trycmd
│   └── local_registry/, registry/   # registry fixtures
└── release.toml, release-hook.sh
test-reg/                   # a small crate used to build the test registry; excluded from the workspace
```

- `deny.toml` (workspace root) is the single source of truth for advisory
  ignores and license policy. `.cargo/audit.toml` is derived from it by
  `jci-audit sync`: never edit it by hand.
- `pcu.toml` holds the `verify-signatures` policy. It is read from `main`, never
  from the branch under review. Only GitHub App bot addresses go in its allow
  list; people are trusted by being collaborators with write access.
- `PRLOG.md` and the crate's `CHANGELOG.md` are generated from the Conventional
  Commit titles: do not edit them.

## Development commands

```bash
cargo fmt --all -- --check                              # rustfmt.toml: max_width 100
cargo clippy --all --tests --all-features -- -D warnings
cargo nextest run --workspace --all-features            # CI uses the `ci` profile
cargo test --doc
cargo audit -D warnings                                 # reads .cargo/audit.toml
cargo msrv verify                                       # workstation tool
```

## Repository-specific rules

- Edition 2024. `rust-version` is 1.89: keep it in step with
  `min_rust_version` in `.circleci/config.yml`.
- Tag prefix: crate `kdeets-v<VERSION>`.
- A release rewrites the version text in `README.md` and in
  `tests/cmd/version.trycmd`: do not edit those version strings by hand.
- `setup::output::tests::test_initialise_local_registry_permission_error`
  fails when run as root, as in a cloud session, on an unmodified `main`; it
  passes in CI.

## CI/CD

CircleCI, 3-file model (`.circleci/{config.yml,release.yml,update_prlog.yml}`)
on `jerus-org/circleci-toolkit` (version pinned in those files, bumped by
Renovate). Tests run with nextest and coverage is uploaded. Release calculates
versions before an approval gate, then `toolkit/release_crate` and
`toolkit/release_prlog`; `release.toml` signs the commit and tag and
consolidates the commits. A pull request runs `verify_commit_signatures`, which
reads `pcu.toml` from `main`.
