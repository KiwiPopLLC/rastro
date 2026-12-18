# Rastro

Rastro records structured events in [Rattle](https://github.com/anthropics/rattle).
A task carries an explicit span across suspension points. Emitting an event
copies the current span into the event, so switching tasks cannot change
earlier records. The library has no dependency on an async runtime.

```rust
use rastro::{Memory, Span};

fn main() -> u8 {
    let request = Span::request(7);
    let mut log = Memory::<2>::new();
    if let Err(_) = request.emit(&mut log, 10, 200) { return 1; }
    match log.get(0) {
        Ok(event) => if event.span.trace_id == 7 && event.value == 200 { 0 } else { 2 },
        Err(_) => 3,
    }
}
```

Each request starts at span 1 with parent 0. Use `span.child(id)` to create
a child in the same trace. Assign unique child IDs within a trace. The
constructor rejects 0, 1, and the current span's ID. Event codes and values
are application-defined `u32` and `u64` fields.

Implement `Subscriber` to receive owned events with a custom error type.
`Memory<N>` stores up to N events inline. Overflow returns `Error::Full`
without overwriting earlier events. `get` borrows a recorded event or
returns `Error::OutOfBounds`. Give each task its own buffer. Canceling a task
leaves its previously recorded events in the caller's buffer.

The [integration test](tests/main.rt) interleaves two [Rokio](https://github.com/KiwiPopLLC/rokio)
tasks across two yields each. It checks the root, child and restored root
IDs, event payloads, out-of-range reads and full buffers. The expected
stdout sequence is `ABABAB`, with exit status zero.

## Structured subscribers

Use `Dispatch::new(Registry::<16>::new()).with_max_level(LevelFilter::INFO)`
for a bounded recorder. A call such as
`rastro::info!(dispatch, b"api", b"request", fields)` records a named event.
The five level macros, from `error!` through `trace!`, and their
`error_span!` through `trace_span!` counterparts skip payload evaluation
when disabled. The general forms take a level explicitly, as in
`rastro::span!(dispatch, id, Level::INFO, b"api", b"request", fields)`.
The span argument is a `Span` value. Registration and event emission return
`Ok(true)` when recorded and `Ok(false)` when filtered.

- Build `Fields::new()` and call `record(b"status", Value::U64(201))`.
  A snapshot holds six named unsigned, signed, boolean or text values.
  A repeated key updates its existing position. Use `get` or implement
  `Visit` to walk fields. Targets, names and text each hold up to 48 bytes.
- Register the root before its children. Use `enter`, `current_span` and
  `exit` to select an event's parent. Record subsequent fields with
  `record` and causal links with `record_follows_from`. Use `try_close`
  after exiting and closing children. A dispatch tracks eight live spans
  and eight nested entries. Filtered spans have no live ID.
- `subscriber::Subscriber` receives structured `Notification` values.
  Implement `enabled` as a pure filter. Wrap a sink in `filter::Targets`
  for up to eight exact target overrides with a default level of `OFF`.
  `Registry<N>` counts all notifications, including entries and exits.
  The original `Subscriber` and `Memory<N>` still accept numeric events.
- Import `Instrument` and call `future.instrument(span, &mut dispatch)`.
  Each poll enters and exits a registered span. Dropping the future between
  polls leaves no pending entry. The wrapper borrows the dispatch exclusively
  and returns `Result<F::Output, subscriber::Error>`. A failed enter prevents
  that poll. A failed exit restores the parent and discards the poll result.

The [structured tests](tests/structured.rt) exercise lazy fields, target
filters, nesting, mismatched exits, full sinks, cancellation and repeated
polls. This API uses explicit dispatch and owned snapshots. It lacks global
defaults, dynamic callsite registration, attribute macros and log exporters.

## Span guards and formatted output

`span.entered(&mut dispatch)` returns an `Entered` guard after registering
an entry for an existing span. Emit with `rastro::info!(guard, ...)` or
`guard.event(...)`, update fields with `guard.record(fields)` and borrow
a nested guard with `guard.entered(child)`. Dropping a guard restores the
previous parent. Use `guard.exit()` when a sink failure must be reported.
Keep guards within synchronous scopes. Use `Instrument` across suspension.

```rust
use rastro::{Dispatch, Fields, Value};
use rastro::fmt::{Buffer, FmtSpan, Subscriber};

fn main() -> u8 {
    let sink = Subscriber::new(Buffer::<256>::new()).json()
        .with_span_events(FmtSpan::FULL);
    let mut dispatch = Dispatch::new(sink);
    let mut fields = Fields::new();
    if let Err(_) = fields.record(b"status", Value::U64(200)) { return 1; }
    if let Err(_) = rastro::info!(dispatch, b"api", b"request", fields) { return 2; }
    let line = dispatch.into_inner().into_writer();
    if line.len() == 0 { return 3; }
    0
}
```

`fmt::Subscriber` writes compact key-value lines by default. Select
`.json()` for newline-delimited JSON, `.with_target(false)` to hide the
target and `.with_max_level(...)` for level filtering. Only events are
written by default. `FmtSpan::ACTIVE` also includes entry and exit.
`FmtSpan::FULL` includes all lifecycle notifications. Combine individual
masks with `.or(...)`.

The formatter builds each line in an 8192-byte scratch buffer and submits
it once to `fmt::Writer::write`. Implement that trait to supply another
destination. `Buffer<N>` rejects a line that cannot fit without changing
the existing output. Read the first `len()` bytes from `bytes()`. Text
preserves UTF-8 and escapes controls and malformed bytes as `\u00xx`.
[Output tests](tests/output.rt) check exact bytes, nested scope restoration,
filtering, invalid lengths and full writers.

## Reproduce the checks

Use Linux, Rustup, Git, Bash, GNU utilities, Python 3 and a C toolchain.
The integration build also needs a sibling [Rokio](https://github.com/KiwiPopLLC/rokio) checkout. On ARM Linux install x86-64 QEMU user mode.
Use paths without whitespace. From this checkout, set up the sibling
Rattle tree once, then run the checks.

```bash
git clone https://github.com/anthropics/rattle.git ../rattle
git -C ../rattle checkout --detach 3237c1496bb7566637d2bacf51c67d8c984d4e56
rustup toolchain install nightly-2026-08-15 --profile minimal
(cd ../rattle/antt && cargo +nightly-2026-08-15 build --locked --release -p antt \
  --config profile.release.lto=false --config profile.release.codegen-units=16)
python3 ../rokio/tools/build.py --rattle ../rattle --out build/app --crate rastro=src/lib.rt tests/main.rt
if [[ $(uname -m) == x86_64 ]]; then build/app; else qemu-x86_64-static -cpu max build/app; fi
```

The tests execute x86-64 Linux programs produced by Rattle Stage 0 with a
minimal bootstrap core. Stage 0 uses `--unproved` and does not verify source
contracts or borrows. Restrict this experiment to trusted local inputs.
