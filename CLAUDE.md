# CLAUDE.md

Guidance for coding agents working in this repository.

## What this is

summer-rs integration for `jaeb` (sibling repo `../jaeb`, github.com/LinkeTh/jaeb). Moved out of the jaeb workspace
with jaeb 0.9, so jaeb has no summer dependency and the two release independently.

- `summer-jaeb` - `SummerJaeb` plugin (`src/lib.rs`), `[jaeb]` config (`src/config.rs`)
- `summer-jaeb-macros` - `#[event_listener]` (`src/{lib,codegen,validate}.rs`)
- `jaeb-macro-support` - shared policy attribute parsing/validation/codegen. Published `summer-jaeb-macros` (and the
  deprecated `jaeb-macros` 0.8) depend on it as `"0.x"`: do not change or remove a `pub` item within a minor line.
- `examples/summer-jaeb-demo` - runnable app

Contracts: `design/contracts.md` (keep in sync when semantics change).

## Commands

- `cargo fmt --all`
- `cargo clippy --workspace --all-targets --all-features -- -D warnings`
- `cargo test --workspace --all-features` (trybuild `.stderr` snapshots are pinned to rustc 1.96.0; `JAEB_SKIP_TRYBUILD=1` skips them)
- `cargo doc --workspace --no-deps --all-features`
- Public API snapshot: `cargo +nightly-2026-12-10 public-api -p summer-jaeb --all-features -ss > public-api-summer-jaeb.txt`
- Against an unreleased jaeb: enable `[patch.crates-io]` in `Cargo.toml` (do not commit it enabled).

## Releases

- summer-jaeb's minor version follows jaeb's minor (summer-jaeb 0.9 depends on jaeb 0.9).
- Version bumps: ask which level; bump only crates changed since their last release, with the internal requirements.
- Publish order: `jaeb-macro-support`, `summer-jaeb-macros`, `summer-jaeb` (after the jaeb release it needs).
- `Cargo.lock` started from jaeb's: a fresh resolution picks `inventory` 0.3.27, whose expansion triggers
  `unexpected_cfgs` (`target_os = "qnx"`) on rustc 1.96 with `-D warnings`.
- `Cargo.lock` was resolved with the jaeb patch active (jaeb 0.9.0 has no registry `source`). Once jaeb 0.9 is on
  crates.io, run `cargo update -p jaeb -p jaeb-persistence` with the patch disabled and commit the lock; don't push
  `main` before then (CI cannot resolve `jaeb = "0.9"`).
