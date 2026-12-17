# summer-jaeb

[summer-rs](https://github.com/summer-rs/summer-rs) integration for [jaeb](https://github.com/LinkeTh/jaeb), the
in-process event bus for Tokio.

| Crate | What it is |
|---|---|
| [`summer-jaeb`](summer-jaeb) | the `SummerJaeb` plugin: registers an `EventBus` component, auto-registers listeners, `[jaeb]` config, shutdown hook |
| [`summer-jaeb-macros`](summer-jaeb-macros) | `#[event_listener]` (re-exported by `summer-jaeb`) |
| `jaeb-macro-support` | internal: policy attribute parsing and validation for the macros |

Usage, configuration and features: [summer-jaeb/README.md](summer-jaeb/README.md). A runnable app:
`examples/summer-jaeb-demo` (`cargo run -p summer-jaeb-demo`).

This code lived in the jaeb repository up to summer-jaeb 0.8.2 and moved here with jaeb 0.9. A summer-jaeb release
targets one jaeb minor version (summer-jaeb 0.9 → jaeb 0.9); keep both on matching versions so the `EventBus`
component is the same type.

## Development

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features        # trybuild snapshots need rustc 1.96.0 (JAEB_SKIP_TRYBUILD=1 skips them)
cargo doc --workspace --no-deps --all-features
cargo +nightly-2026-12-10 public-api -p summer-jaeb --all-features -ss > public-api-summer-jaeb.txt
```

To build against an unreleased jaeb, enable the `[patch.crates-io]` section in `Cargo.toml` (a sibling jaeb
checkout).

## License

MIT
