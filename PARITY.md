# Compatibility with tracing and tracing-subscriber

[Reference source](https://github.com/tokio-rs/tracing/tree/c98e3b884d847d630acb2191043d2b2644d4713b/tracing-subscriber/src) · [Upstream tests](https://github.com/tokio-rs/tracing/tree/c98e3b884d847d630acb2191043d2b2644d4713b/tracing-subscriber/tests) · [Build and test](README.md#build-and-test)

## Tracing an operation

| Workflow | Rastro checks |
| --- | --- |
| Record typed fields and attach events to spans | [Structured events](tests/structured.rt), [field updates](tests/output.rt) |
| Compose filters, subscribers and writers | [Layers](tests/layers.rt), [environment](tests/environment.rt), [field selectors](tests/multifield.rt), [writer routing](tests/writers.rt) |
| Change the default subscriber within a scope or worker | [Guards](tests/guards.rt), [threads](tests/threads.rt) |
| Emit text and JSON and measure span lifetimes | [Standard formats](tests/standard.rt), [busy and idle time](tests/output.rt) |

Use `fmt()` for the standard formatter. `fmt::Subscriber::new(writer)`
starts with Rastro's original structured format. The two builders have
different defaults.

## Remaining differences

* Callers supply span IDs and explicitly close live spans. Copying a span
  handle does not extend its lifetime. The dispatcher tracks eight live
  spans and eight nested entries. Fields and metadata have fixed storage.
* Field selectors use literal matching. Regex and 128-bit numeric
  selectors, general runtime filter reload and automatic caller location
  capture are outside the supported surface.
* The global default is installed on the main thread. Use a scoped
  subscriber on other native threads. Worker names, ANSI styling and
  pretty formatting may differ from Rust. Formatted lines are bounded
  to 8192 bytes.

## Reproducing the checks

Follow the README for the manifests and any fixtures. The linked Rattle tests
exercise this port. The Rust links identify the reference behavior. The
self-hosted compiler's `--unproved` mode compiles these tests without
verifying source contracts. Run the resulting programs to check behavior.
