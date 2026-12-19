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

[Reload tests](tests/reload.rt) cover installed filters and observers.
The [upstream reload test](https://github.com/tokio-rs/tracing/blob/c98e3b884d847d630acb2191043d2b2644d4713b/tracing-subscriber/tests/reload.rs)
exercises layer and filter replacement. A comparison of live changes
among six level filters produced 1,620 identical formatted lines across
216 configurations.

Standard JSON uses ordered span fields with numeric byte arrays and
insertion-ordered event fields with hexadecimal byte strings. Both render
128-bit integers as decimal strings. The [selector tests](tests/multifield.rt)
cover upstream presence and numeric comparisons for wide values.

[Pattern tests](tests/pattern.rt) follow the
[EnvFilter builder](https://github.com/tokio-rs/tracing/blob/c98e3b884d847d630acb2191043d2b2644d4713b/tracing-subscriber/src/filter/env/builder.rs)
and its field visitor. With tracing-subscriber 0.3.24, 143 expressions in
both regex and literal modes produced identical parse decisions and
12,195 matching span-entry outcomes across 45 text values. Cases included
Unicode input, nested repetition, alternatives, malformed patterns and
48-byte boundaries.

[Callsite tests](tests/callsites.rt) exercise the
[tracing macros](https://github.com/tokio-rs/tracing/blob/c98e3b884d847d630acb2191043d2b2644d4713b/tracing/src/macros.rs).
Compared 105 event and span metadata records across all five levels,
including nested macro calls. Compared 256 events across 64 full,
compact, pretty and JSON settings. File paths were normalized between
Rust and Rattle. Names, targets, module paths, lines and formatted
output matched.

[Automatic span IDs](tests/automatic.rt) cover implicit and explicit
parents, disabled spans, capacity recovery and mixing generated IDs
with manual roots. Compared nested spans and events against tracing
with full lifecycle output in 64 formatter configurations. All 1,208
output lines matched after normalizing the source filename.

[Modifier tests](tests/modifiers.rt) exercise the
[tracing field adapters](https://github.com/tokio-rs/tracing/blob/c98e3b884d847d630acb2191043d2b2644d4713b/tracing-core/src/field.rs)
and visitor callbacks. After normalizing source paths, 928 event output
lines and 1,208 span lifecycle lines matched the Rust formatters. Debug
and Display each matched 12,195 filter decisions in regex and literal
modes. Inputs used at most 46 bytes to leave room for Debug quotes.
For 10,000 pairs of binary32 and binary64 values, all 40,000 renderings
matched Rust within the 48-byte limit or returned the expected overflow
when the Rust output was longer.
Ravel JSON parsed all 337 JSON records from these event and span checks
and the README example. The example preserved the numeric count,
the display string and the quoted Debug string as separate values.

[Event macros](https://github.com/tokio-rs/tracing/blob/c98e3b884d847d630acb2191043d2b2644d4713b/tracing/src/macros.rs)
with positional messages matched 1,056 output lines after source path
normalization. Cases covered escaped braces, Debug and Display, target
labels, trailing commas and mixed fields. Ravel JSON decoded the 192
JSON lines and the documentation example. Local tests also check
filtered expressions, overflow, argument order and syntax failures.

[Indexed and named message tests](tests/modifiers.rt) cover repeated
arguments, out-of-order references, escaped braces and argument evaluation
order. Compared 1,808 indexed and named output lines and 7,392 padding
and alignment lines against tracing and tracing-subscriber after source
path normalization. Ravel JSON decoded all 1,664 JSON records from those
comparisons. Another 30,000 binary32 and binary64 fixed-precision
renderings matched Rust or reported overflow for results above 48 bytes.

## Remaining differences

* IDs are local to a dispatcher. Callers explicitly close live spans. Copying a span
  handle does not extend its lifetime. The dispatcher tracks eight live
  spans and eight nested entries. Fields and metadata have fixed storage.
* Patterns support a bounded ASCII subset. Unicode property classes,
  flags, counted repetition, class set operations and general escape
  syntax are outside that subset. Debug comparisons cover common string
  escapes. Arbitrary byte-array debug matching is unavailable.
* Macro fields use identifier keys. Debug and Display support
  `FieldValue` types. Messages fit 48 bytes and 48 placeholders. Named arguments
  are explicit ASCII identifiers. Implicit captures, dynamic widths,
  non-ASCII fill, radix and exponent formatting are unavailable.
  Width and precision on byte arrays are unsupported. Format errors are reported at runtime. Nonprinting
  Unicode escaping can differ. Byte arrays
  use the decimal Debug representation for either modifier.
  File and module metadata exceeding 48 bytes is omitted. Oversized
  generated names fall back to a short label.
* Reload handles stay on one thread. Reentrant access returns a busy
  error. Rastro checks the layer on each event and has no process-wide
  callsite interest cache or maximum-level hint to rebuild.
* The global default is installed on the main thread. Use a scoped
  subscriber on other native threads. Worker names, ANSI styling and
  pretty formatting may differ from Rust. Formatted lines are bounded
  to 8192 bytes.

## Reproducing the checks

Follow the README for the manifests and any fixtures. The linked Rattle tests
exercise this port. The Rust links identify the reference behavior. The
self-hosted compiler's `--unproved` mode compiles these tests without
verifying source contracts. Run the resulting programs to check behavior.
