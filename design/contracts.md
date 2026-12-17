# Plugin and Macro Contracts

Guarantees of `summer-jaeb` and `summer-jaeb-macros`.

## summer-jaeb Plugin Contracts

- Reads config under `[jaeb]` (see `summer-jaeb/src/config.rs`); every duration key is in milliseconds (`*_ms`).
- Builds `EventBus` through `EventBus::builder()` and registers it as a summer component.
- Discovers listeners through `inventory` and calls registrar `register()` during plugin build. The registrar trait
  (`TypedListenerRegistrar`) lives in the `#[doc(hidden)] _private` module with the `inventory` re-export; macro codegen
  names `::summer_jaeb::_private::TypedListenerRegistrar`.
- `JaebConfig` (`config::Config`) is `#[non_exhaustive]`: users get it from summer's config (serde `Default`), never by struct literal.
- Listener auto-registration is expected to work without manual wiring.
- Registration order is `inventory` (link) order, so equal `order` values have no defined relative order (as in Spring); docs tell users to give distinct values when order matters.
- Registers a summer shutdown hook that calls `EventBus::shutdown()`; a shutdown error is logged, not propagated.
- An invalid `[jaeb]` section (wrong types, unknown keys via `deny_unknown_fields`) panics at startup; a missing section means defaults.
- The `sqlx` feature only forwards `jaeb/sqlx` and re-exports `CommitError` / `DbTransaction`; no DB code lives in summer-jaeb.
- The `testing` feature only forwards `jaeb/testing` (`EventBus::record()`), so users who depend on jaeb through summer-jaeb can find it.

## `#[event_listener]` Macro Contracts

The macro in `summer-jaeb-macros` must keep these guarantees:

- Target must be a free function (not a method).
- First parameter must be `&EventType`.
- Return type must be explicit (`-> HandlerResult`).
- Additional parameters must use `Component(name): Component<Type>` syntax. The kept function's `Component<T>` params are rewritten
  to `Component<&T>`; the listener holds each component (cloned once at registration) and lends it per event (no per-event clone).
- Async functions map to `EventHandler`; sync functions map to `SyncEventHandler`.
- Dead-letter listeners (`DeadLetter`) may be sync or async; they register through `subscribe_with_policy::<DeadLetter, ..>` like
  every listener (the bus forces their `dead_letter` off).
- Policy attributes (parsed and validated by `jaeb-macro-support`) mirror `SubscriptionPolicy`: `retries`, `retry_strategy`, `retry_base_ms`, `retry_max_ms`, `retry_if`, `condition`, `name`, `order`, `dead_letter`, `timeout_ms`, `max_concurrent`, `when_full`.
- Dead-letter listeners accept only `name`, `order` and `condition`; failure policy attrs are rejected.
- `dead_letter`, `timeout_ms`, `max_concurrent` and `when_full` are rejected on sync (non-DeadLetter) listeners.
- Generated code must use absolute paths (`::jaeb`, `::summer`, `::summer_jaeb`) to avoid import fragility. Generated locals and method parameters use `__jaeb_*` names (`__jaeb_bus`, `__jaeb_deps`, `__jaeb_handler`, `__jaeb_app`)
  so spliced user paths such as `retry_if` cannot resolve to them.
