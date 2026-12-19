# Rastro

Rastro records structured events in [Rattle](https://github.com/anthropics/rattle).
A task carries an explicit span across suspension points. Emitting an event
copies the current span into the event, so switching tasks cannot change
earlier records. The library has no dependency on an async runtime.

[tracing and tracing-subscriber compatibility and remaining differences](PARITY.md)

```rattle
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
The [interleaved requests](tests/main.rt) use Rokio's `task_local!` to
hold separate request spans. Each task reads its own span again after
each yield. The test checks parent IDs and confirms the key is unset
after both requests complete. This integration requires Rokio's
task-local support in the test manifest only.

## Event and span macros

Use named fields or a literal message with the current subscriber.

```rattle
fn record() -> Result<bool, rastro::subscriber::Error> {
    rastro::info!(target: "jobs", user = "kiwi", count = 3u32, active = true)
}
```

* `rastro::warn!("retrying in {} ms", delay)` formats a message. Use
  `{}` or `{:}` for Display, `{:?}` for Debug and `{{` or `}}` for literal
  braces. For dynamic text with uninterpreted braces, use
  `message = value` or `Fields::with_message`.
* `rastro::event!(name: "sent", target: "net", Level::INFO, size = 42u64)`
  sets both labels. By default the target is the calling module and the
  event name is `event <file>:<line>`. Explicit names and targets accept
  string literals or byte arrays by reference.
* `rastro::info_span!("request", code = 201u16)` allocates an ID in
  the current dispatcher. The result is `Ok(span)` on success and
  `Ok(Span::none())` when disabled. Close a live span with
  `span.try_close()` in the same dispatcher.
* `rastro::info_span!(id, "request", code = 201u16)` registers an existing
  span ID. Call `dispatcher::try_close(id)` after use.
* `rastro::fields!(ready = true, n = 4u32)` builds a reusable
  `Result<Fields, Error>`. The macro accepts identifier keys. Values can
  be numbers, booleans, strings, byte arrays by reference, `Text`, `Value`,
  or a type implementing `field::FieldValue`. Use string literals for text
  and byte string literals for binary values. An error stops evaluation
  of later fields.
* `rastro::event_enabled!(target: "jobs", Level::INFO)` checks the current
  event filter. Use `span_enabled!` for spans and `enabled!` for either
  kind. These checks return false for invalid targets. They do not
  evaluate payload-dependent filters.

A format string can follow structured fields, as in
`rastro::info!(id = job, "sent {} to {:?}", count, user)`.
The message is the first field visited. Interpolated messages use
`record_debug`. Filtered events skip argument evaluation. Once enabled,
arguments run in order until an error. The 48-byte message limit includes
escaping. An overflow returns `TextTooLong`. A missing argument returns
`Missing`. Extra arguments and unsupported format syntax can return
`Rejected`. Use explicit `target:` and `name:` labels for a target
containing an opening brace, since the two-argument format shorthand
shares syntax with `info!(target, name, fields)`.

See [compiled macro examples](tests/callsites.rt) and
[message tests](tests/modifiers.rt).

### Indexed and named message arguments

```rattle
fn summary() -> Result<bool, rastro::subscriber::Error> {
    rastro::info!(jobs = 7u32, "{name} {0:04} cost={1:.2} id={0}",
        12u32, 1.25f64, name = "worker")
}
```

This records `jobs` separately and renders the message
`worker 0012 cost=1.25 id=12`. Each argument expression runs once.
Explicit indexes start at zero and leave the next `{}` position
unchanged. Put positional arguments before named arguments. Pass each
named value explicitly. A missing argument returns `Missing`, a duplicate
name returns `Duplicate` and an unused argument returns `Rejected`.

Use `<`, `>` or `^` for alignment with an optional ASCII fill character.
For example, `{tag:*^8}` centers a label and `{:+06}` prints a number with
a sign and leading zeros. String widths and precision count Unicode
scalar values. Floating-point precision uses fixed notation with
ties rounded to the even digit. The width and precision must be literal
numbers up to 48. The entire formatted message must still fit 48 bytes.
For example, an accented letter can fit one column in a field while
requiring two bytes in the output. Source strings must also fit before
truncation. A pattern accepts up to 48 placeholders.

### Debug and display fields

Use `?` for Debug and `%` for Display. A final literal becomes the
message and is visited first. For example, the following call records
the count twice so a JSON consumer can see the difference.

```rattle
fn log_job() -> Result<bool, rastro::subscriber::Error> {
    let user = "kiwi";
    let count = 3u32;
    rastro::info!(?user, count = count, label = %count, "queued")
}
```

The corresponding JSON fields are
`{"message":"queued","user":"\"kiwi\"","count":3,"label":"3"}`.
Use `%user` for plain text without the inner quotes. Both modifiers work
on expressions and in span macros. `field::debug(value)` and
`field::display(value)` wrap a value for later recording.
`Fields::record_formatted(key, &value, debug)` borrows it instead.
Implement `FieldValue::formatted` to customize a type's rendering.

Both modifiers produce `Value::Debug(Text)` and call
`Visit::record_debug`. Update exhaustive matches on `Value` accordingly.
The default visitor forwards to `record`. A field selector compares
the rendered text, including any Debug quotes. Floats use the original
precision. Display uses fixed decimal notation. A byte array renders as
a decimal list for either modifier. Rendering must fit 48 bytes including
quotes and escapes. Overflow returns `Error::TextTooLong` and skips the
remaining fields. See [modifier tests](tests/modifiers.rt).

## Structured subscribers

Use `Dispatch::new(Registry::<16>::new()).with_max_level(LevelFilter::INFO)`
for a bounded recorder. A call such as
`rastro::info!(dispatch, b"api", b"request", fields)` records a named event.
The five level macros, from `error!` through `trace!`, and their
`error_span!` through `trace_span!` counterparts skip payload evaluation
when disabled. The general forms take a level explicitly, as in
`rastro::span!(dispatch, id, Level::INFO, b"api", b"request", fields)`.
The explicit ID argument is a `Span` value. Explicit registration and event emission return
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
  for up to eight case-sensitive target prefixes. The longest matching
  prefix wins. The implicit default is `OFF`.
  `Registry<N>` counts all notifications, including entries and exits.
  The original `Subscriber` and `Memory<N>` still accept numeric events.
- Import `Instrument` and call `future.instrument(span, &mut dispatch)`.
  Each poll enters and exits a registered span. Dropping the future between
  polls leaves no pending entry. The wrapper borrows the dispatch exclusively
  and returns `Result<F::Output, subscriber::Error>`. A failed enter prevents
  that poll. A failed exit restores the parent and discards the poll result.

The [structured tests](tests/structured.rt) exercise lazy fields, target
filters, nesting, mismatched exits, full sinks, cancellation and repeated
polls. Dynamic callsite registration, attribute macros and log exporters
remain open.

## Default subscribers

A helper can log without taking a dispatch argument. All event and span
macros accept this shorter form. An explicit dispatch still takes priority.

```rattle
use rastro::{dispatcher, Dispatch, Fields, Registry};

fn log_request() -> bool {
    match rastro::info!(b"api", b"request", Fields::new()) {
        Ok(true) => true, _ => false,
    }
}

fn main() -> u8 {
    let mut d = Dispatch::new(Registry::<2>::new());
    if !dispatcher::with_default(&mut d, log_request) { return 1; }
    if d.subscriber().len() != 1 { return 2; }
    0
}
```

- `dispatcher::with_default` borrows a dispatch for a synchronous function
  pointer call. Nesting restores the previous default on return.
  `subscriber::with_default` takes ownership of a subscriber for that call.
- `subscriber::set_default(subscriber)`, `dispatcher::set_default(dispatch)`
  and `SubscriberInitExt::set_default()` return an owned `DefaultGuard` in
  a `Result`. Keep the guard bound for the scope. Dropping it restores the
  most recent remaining default, including when guards drop out of order.
  Use `Dispatch::none()` or `subscriber::NoSubscriber::new()` for silence.
- Guarded installs require static ownership and can return `Storage` on
  allocation failure. Each guard keeps a page-rounded dispatch allocation.
  Rastro takes the dispatch by value where Rust tracing clones a shared
  dispatch. For borrowed subscribers, use `with_default`. An owned guard
  returned by a callback remains installed without retaining the borrow.
- `dispatcher::get_default(callback)` passes a temporary `&mut Current`
  to a function pointer. It supports enabled checks, events, current span
  lookup and span lifecycle operations. Recursive lookups see a disabled
  view even for a global subscriber. `get_current` skips the callback
  during recursive access and returns `None`. Dropping the active guard
  during a callback defers subscriber destruction until the callback ends.
- Keep guards out of suspended futures. Other tasks on this driver would
  see the same default until the guard drops.
  Import `rastro::WithSubscriber` and use
  `future.with_subscriber(&mut dispatch)` to select a default during each
  poll. The wrapper preserves the future's output. `Instrument` also selects
  its dispatch while polling inside a span. Pending, completion and
  cancellation between polls leave the surrounding default in place.
  Spawned tasks need their own wrapper to select a task-specific default.
- `dispatcher::current_span()` reads the active parent. Use `enter`,
  `record`, `record_follows_from`, `exit` and `try_close` from the same
  module to manage registered spans on the selected dispatch.
- `subscriber::set_global_default` takes a static, owned subscriber.
  `dispatcher::set_global_default` accepts an owned dispatch. Both share
  one fallback slot. A second installation returns `AlreadySet`. The first
  dispatch occupies a page-rounded mapping for the process lifetime.
  Allocation failure returns `Storage`.
- With no default, or when a subscriber itself tries to log recursively,
  default operations return `Ok(false)`, the parent is root and the macros
  skip field evaluation. Errors from a selected subscriber propagate.

`Span::current()` snapshots the active parent on the selected dispatch.
When no span is active it returns `Span::none()`, the all-zero disabled
handle. Use that handle when registration returns `Ok(false)`. It has no
metadata, so `is_none()` and `is_disabled()` coincide. `id()` returns the
request-local number for a nonempty handle. A handle does not keep a
registration alive. Keep the same dispatch selected until use is complete.

`span.or_current()` substitutes the active parent for a disabled span.
`span.in_scope(callback)` runs a synchronous function on the default
dispatch and reports entry or exit failures. A disabled handle runs the
callback directly and never changes the active parent. A nonempty handle
requires a live registration. With `entered` and `instrument`, disabled
handles skip span entry and exit while still forwarding events to the
selected dispatch.

Scoped subscribers, recursion checks and span stacks use native
thread-local storage from the sibling Rokio bootstrap core. Each worker
starts without a default. Use `with_default` or `set_default` on that
worker. Keep guards on the installing thread and drop them before the
worker returns. A global subscriber may hold non-shareable state, so
the fallback is available only on the main thread. Trying to install
one on a worker returns `WrongThread`. The installation flag reported by
`has_been_set` is atomic and shared across threads.

The [default tests](tests/defaults.rt)
cover nested callbacks, filter and sink failures, recursion, interleaved
futures, cancellation and one-time global installation. The
[guard tests](tests/guards.rt) cover disabled dispatch, subscriber
destruction, direct callback access and out-of-order removal.

## Layers and filter directives

A layer can implement `on_new_span`, `on_record`, `on_follows_from`, `on_enter`,
`on_event`, `on_exit` and `on_close`. After the inner subscriber accepts a
notification, the typed hook runs before `on_notification`.

```rattle
use rastro::{Dispatch, EnvFilter, Fields, Registry};
use rastro::prelude::SubscriberExt;

fn main() -> u8 {
    let filter = match EnvFilter::try_new(b"warn,api=debug,api::db=off") {
        Ok(f) => f, Err(_) => return 1,
    };
    let mut dispatch = Dispatch::new(Registry::<8>::new().with(filter));
    match rastro::debug!(dispatch, b"api::http", b"accept", Fields::new()) {
        Ok(true) => 0, _ => 2,
    }
}
```

To avoid environment lookup, pass the directive bytes explicitly. `EnvFilter::from_prefix` accepts a
checked input length. No global state or environment lookup is required.
Use a global level and comma-separated target prefixes with optional
levels. Names are case-sensitive. Levels accept off through trace or 0
through 5. The longest matching target wins. A repeated target replaces
its earlier rule. A target alone enables trace. A target-only list disables unmatched events.
Strict parsing of an empty list disables all levels. Lossy constructors
use ERROR when no valid directives remain.

Use up to 16 target or span directives. Target prefixes allow up to 48 ASCII
letters, digits, colons, dots, underscores or hyphens. For example,
`warn,api[request]=debug,[child]=trace` enables debug events from any
target while a span named `request` with a target starting with `api`
is entered. Inside a span named `child`, trace events are also enabled.
The dispatch checks all active spans, including repeated entries, and
restores the previous scope on exit even if the subscriber rejects it.
A span name is an exact match of up to 48 printable ASCII bytes excluding
brackets, braces, comma and equals. A directive can require field names, as in
`[request{user}]=info`, or literal values, as in
`api[request{user=4}]=debug` or `[{ready=true}]=trace`.

For multiple conditions use [a single directive](https://github.com/tokio-rs/tracing/blob/c98e3b8/tracing-subscriber/src/filter/env/directive.rs)
and add it to a filter. Like tracing-subscriber 0.3.24, the list parser
in `EnvFilter::try_new` splits on every comma, including those inside
braces. The same restriction applies to environment strings.

```rattle
use rastro::EnvFilter;
use rastro::filter::Directive;

let rule = match Directive::from_str(b"api[request{user=4,ready=true,tag}]=debug") {
    Ok(v) => v, Err(_) => return 1,
};
let filter = match EnvFilter::new(b"off").add_directive(rule) {
    Ok(v) => v, Err(_) => return 2,
};
```

All three fields must be declared when the span is registered. Use
`field::Empty` to reserve a name. The example requires a matching user
and readiness value, but only the presence of `tag`. Each value can
match in a different record. A match lasts until the span closes, even
if the value changes. Each entry captures the matches at that point.
Nested entries restore the previous filter on exit.

Selectors accept up to six distinct fields. A seventh yields
`ParseErrorKind::TooMany` at its byte offset. If a field is repeated,
the last value test for that field wins. Booleans and decimal integers
are typed. For example, `user=+004` matches unsigned or signed 4 and
excludes the text `"4"`. Negative values including `-0` require a signed
field. After testing integer syntax and range, Rastro tries a floating-point
literal. Thus `x=1.0` matches a floating-point field while `x=1` matches
an integer. Like tracing-subscriber, the absolute difference must be
strictly less than 2⁻⁵². A NaN literal matches any NaN. Infinities never
match because subtracting equal infinities produces NaN.

### Text patterns in field selectors

After typed parsing, remaining text is a regular expression by default.
Use anchors for an exact full-field test.

```rattle
let routes = EnvFilter::try_new(b"[work{x=^(api|db)-[0-9]+$}]=debug");
let literal = EnvFilter::builder().with_regex(false)
    .parse(b"[work{x=\"api.*\"}]=debug");
```

The first filter enables debug events inside a work span with a value
such as `api-42`. The second compares Rust-style debug output including
the quotes around the string `api.*`. Use the builder to disable regex
before parsing untrusted directives. The setting also applies to
environment input, added directives, clones and reloads. Standalone
`Directive::from_str` validates patterns before addition.

Patterns hold up to 48 printable ASCII bytes within the selector grammar.
Supported operators include `.`, `^`, `$`, ranges and negated classes,
alternation, groups including `(?:...)`, and greedy or lazy `?`, `*`
and `+`. A dot consumes one UTF-8 scalar except newline. The ordered
matcher follows tracing-subscriber 0.3.24 and matchers 0.2. It can start
inside a field and tests acceptance at end of input. For example, `abc`
matches `xabc` and fails on `abcc`. Use `.*abc.*` for a substring test.
The compiler validates expressions at parse time and rebuilds a bounded
machine on the stack for each comparison. Invalid patterns return
`ParseErrorKind::Regex` with a byte offset. Lossy parsing skips them.

A presence selector such as `[work{x}]=debug` sees 128-bit fields.
The upstream visitor receives these through its debug fallback, so
`[work{x=42}]=debug` misses a 128-bit 42 while `[work{x=^42$}]=debug`
matches its decimal text. See the [pattern tests](tests/pattern.rt)
and [multi-field tests](tests/multifield.rt).

Use `Dispatch::span_enabled` to check registration and `Dispatch::enabled`
for events in context. Calling `EnvFilter::enabled` directly checks only
static directives. Reload applies name and target filters to live spans
and clears field matches. Register new spans for field rules after reload.
See the [scope and async tests](tests/layers.rt).

Invalid input returns a typed error and byte
offset. `dispatch.subscriber_mut().layer_mut().reload(bytes)` replaces
the entire filter on success and preserves it on failure.

Implement `layer::Layer` for an additional filter or observer. Stack layers
with `with`. Every layer must allow new spans and events before payload
evaluation. After the subscriber accepts a notification, observers run
from the innermost layer out. Reloading a filter preserves exit and close
notifications for registered spans. See the [layer tests](tests/layers.rt).

### Reloading an installed layer

Wrap an individual filter or observer before installing it. Keep the
handle to change the layer without borrowing the dispatcher.

```rust
use rastro::{Dispatch, LevelFilter, Registry, reload};
use rastro::layer::SubscriberExt;

fn example() -> Result<(), reload::Error> {
    let (layer, handle) = match reload::Layer::new(LevelFilter::WARN) {
        Ok(pair) => pair, Err(e) => return Err(e),
    };
    let dispatch = Dispatch::new(Registry::<8>::new().with(layer));
    if let Err(e) = handle.reload(LevelFilter::DEBUG) { return Err(e); }
    // The next enabled check on dispatch observes DEBUG.
    Ok(())
}
```

* `Layer::new` allocates page-rounded storage. It returns a layer and
  a weak handle or `Error::Storage`. Obtain additional handles with
  `layer.handle()` or `handle.try_clone()`. Both return a result.
* `reload` replaces the layer. `modify` updates it through a function
  pointer. `modify_with` passes explicit state to the callback.
  `with_current` reads the layer and returns an owned result.
  `clone_current` supports copyable layers and the `Snapshot` trait.
  An `EnvFilter` snapshot copies directives and starts without span
  bindings, like a new filter.
* All operations stay on the installing thread. Recursive access returns
  `Error::Busy`. Checks made during an update return false and the
  wrapped observer skips callbacks during that update. Avoid dispatching
  inside update callbacks. There is no cross-thread lock to poison.
* Dropping the subscriber releases the wrapped layer after any active
  callback returns. Subsequent accesses return `Error::SubscriberGone`.
  `clone_current` returns `None` for busy or dropped layers. Outstanding
  handles keep the empty allocation until the last handle drops.

See [the reload tests](tests/reload.rt) for scoped installation,
field filters, lifecycle delivery and reentrant destruction.

## Span guards and formatted output

`span.entered(&mut dispatch)` returns an `Entered` guard after registering
an entry for an existing span. Emit with `rastro::info!(guard, ...)` or
`guard.event(...)`, update fields with `guard.record(fields)` and borrow
a nested guard with `guard.entered(child)`. Dropping a guard restores the
previous parent. Use `guard.exit()` when a sink failure must be reported.
Keep guards within synchronous scopes. Use `Instrument` across suspension.

```rattle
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

`fmt::Subscriber::new(writer)` writes compact key-value lines by default. Select
`.json()` for newline-delimited JSON, `.with_target(false)` to hide the
target and `.with_max_level(...)` for level filtering. Only events are
written by default. `FmtSpan::ACTIVE` also includes entry and exit.
`FmtSpan::FULL` includes all lifecycle notifications. Combine individual
masks with `.or(...)`.

The formatter builds each line in an 8192-byte scratch buffer and submits
it once to `fmt::Writer::write_for` with the notification metadata.
The default implementation calls `write`. Implement that method to
supply another destination. `Buffer<N>` rejects a line that cannot fit without changing
the existing output. Read the first `len()` bytes from `bytes()`. Text
preserves UTF-8 and escapes controls and malformed bytes as `\u00xx`.
[Output tests](tests/output.rt) check exact bytes, nested scope restoration,
filtering, invalid lengths and full writers.

### Routing formatted lines

Import `fmt::writer::MakeWriterExt` to route output after formatting.
For example, this sends errors and warnings to the first buffer, other
messages to the second and every message to the third.

```rattle
use rastro::fmt::{Buffer, MakeWriterExt, Subscriber};
use rastro::{Dispatch, Level};

let primary = Buffer::<512>::new().with_max_level(Level::WARN);
let split = primary.or_else(Buffer::<512>::new());
let sink = Subscriber::new(split.and(Buffer::<1024>::new()));
let dispatch = Dispatch::new(sink);
```

Levels run from ERROR through WARN, INFO, DEBUG and TRACE. Both bounds
are inclusive. `with_min_level(Level::DEBUG)` includes DEBUG and TRACE.
`with_filter` takes a function pointer of type `fn(&Metadata) -> bool`.
Span lifecycle lines use the span's original metadata, even when creation
is silent. These filters select output destinations independently of
subscriber enablement. A skipped line still counts as an accepted event.

- `a.and(b)` attempts both writes and returns the first error. A successful
  write remains visible if the other fails. Retrying can duplicate a line.
- `filtered.or_else(other)` uses the alternative only when the outer
  filter declines the line. A write error propagates to the caller.
- Direct `write` calls without metadata skip level-filtered writers and
  pass through predicate filters. Use `write_for` to supply metadata.

Rastro owns synchronous line writers instead of creating a new Rust
`io::Write` handle per event. `Subscriber::with_writer` replaces the
writer and `map_writer` transforms it with a function pointer. Both
preserve formatting settings. Finish configuration with
`with_env_filter(EnvFilter::new(b"warn,db=debug"))` to replace the
subscriber level limit and return a layered subscriber. Use
`inner().writer()` on that subscriber to inspect the destination.
See the [routing tests](tests/writers.rt) for nested filters and errors.

Use `Level::from_str(b"debug")` or `LevelFilter::from_str(b"3")` to parse
case-insensitive names and numeric levels. Filters accept `off` and zero.
An empty level string defaults to error. `Level::as_str()` returns the uppercase
name. `LevelFilter::into_level()` returns `None` for a disabled filter.

## Build and test

The integration tests use a sibling `rokio` checkout. The library itself is independent.

Use the [self-hosted Rattle compiler at 3237c1496](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle#building-from-source)
on x86-64 Linux. Put its `rattle/build` directory on `PATH` and run these
commands in Bash from the repository root.

```bash
manifest=crates
mapfile -t inputs < <(sed 's/ /=/; s/ /,/g' "$manifest")
rattle build --unproved --crate-name app --output ./test-app \
    --library-crates core,os "${inputs[@]}" && ./test-app
```

A successful test exits with zero. This build skips proofs. Use trusted
local fixtures only.

Override `Visit::record_bool`, `record_i64`, `record_u64`, `record_f64` or `record_str` to inspect typed fields in insertion order. Each defaults to `record`, so visitors can specialize just the values they need.

Use `Instrumented::span` and `span_mut` to inspect or replace the span before polling. `inner` and `inner_mut` borrow the unpinned future. `into_inner` removes the instrumentation and releases the dispatch borrow.

`dispatcher::has_been_set()` records whether a default dispatch has ever been installed. It stays true after a scoped default ends.

`EnvFilter::new` skips invalid or excess directives and defaults to ERROR if none remain. It emits no diagnostics. Use `try_new` for strict parsing with a byte offset, including when exceeding the 16-directive limit.

`Targets::with_target` returns a result because the table and names are
bounded. `set_target` updates in place. Prefix matching also applies to
existing rules, so `api` matches both `api::db` and `apix`. Use
`would_enable` to test the filter alone. The subscriber also checks the
wrapped sink. `default_level` returns `None` until a default is set.
`iter` lists explicit prefixes by descending length, then descending
lexical order, and omits the default.

### JSON event and span options

- `with_level(false)` hides the severity label in compact and JSON
  output without changing the filter.
- `flatten_event(true)` places event fields at the top level of a JSON
  line. Avoid field names that duplicate metadata keys.
- `with_current_span(true)` adds a `span` object. `with_span_list(true)`
  adds a `spans` array from the root through the event's parent. Each
  object contains the latest recorded fields followed by the span name.
  A root event omits both keys. Span records merge even when lifecycle
  output is disabled. Exceeding six distinct fields returns `Error::Full`
  and preserves the previous fields.

Rastro keeps these span objects opt-in for compatibility. It retains
`kind`, event `name` and the numeric trace and span IDs. JSON field order
follows insertion order and the formatter omits timestamps by default.

### Environment filters

`EnvFilter::from_default_env()` reads `RUST_LOG` and skips malformed
directives. `try_from_default_env()` reports a missing variable or the
first parse error. Use `from_env(b"APP_LOG")` or `try_from_env(b"APP_LOG")`
to select a different variable. Variable names occupy 1–128 bytes,
excluding NUL and equals. A selected value over 4096 bytes returns
`FromEnvError::TooLong` in strict mode. Lossy mode uses the fallback.

```rattle
let builder = EnvFilter::builder().with_env_var(b"APP_LOG")
    .with_default_directive(LevelFilter::INFO);
let filter = builder.from_env_lossy();
```

A builder starts with no enabled levels. Its default level applies
only when there are no usable directives. `parse` and `parse_lossy`
accept byte arrays. `from_env` allows a missing variable and rejects
invalid directives. `try_from_env` also rejects a missing variable.
`Directive::from_str` parses one rule. `add_directive` returns a Result
because inserting a new target can exceed capacity. `max_level_hint`
returns the highest enabled level in the static rules.

Run the optional process fixture after building the test executable.

```bash
RUST_LOG='' RASTRO_TEST_VALID_E70CB8='warn,db=debug' \
  RASTRO_TEST_INVALID_E70CB8='warn,db=bad' ./test-app
```

### Explicit event parents

Use `rastro::info!(d, parent: Parent::Span(prior), b"api", b"done", fields)`
to associate an event with another live span without entering it.
Use `Parent::Root` for a parentless event. Import `Parent` from
`rastro::subscriber`. All five level macros accept the same syntax,
including scoped defaults when the dispatch argument is omitted.
An unknown explicit parent returns `Error::InvalidSpan` after filtering.

The structured `subscriber::Event` now captures both the entered scope
and the parent selection. Construct it with `new` or `new_child_of`.
Existing struct literals need to migrate to these constructors.
The `parent` field holds the resolved parent. The `parent()` method
returns only an explicitly selected span. Use `is_root()` and
`is_contextual()` to distinguish the other two cases.

JSON follows tracing-subscriber. The optional `span` object uses an
explicit span when provided and otherwise falls back to the current
scope, even for an explicit root. The optional `spans` list always
describes the entered scope. See [output tests](tests/output.rt).

`Value::F64(value)` dispatches to `Visit::record_f64`. Use
`Value::from_f32(value)` to widen a single-precision measurement before
dispatch, as tracing does. For example, `0.1f32` logs as
`0.10000000149011612`. Text output follows Rust Debug formatting.
JSON uses numeric tokens for finite values, preserves negative zero,
and writes `null` for NaN and both infinities. The conversion uses
fixed-size integer buffers and does not require a JSON dependency.

`Value::I128`, `Value::U128` and `Value::Bytes` dispatch to
`Visit::record_i128`, `record_u128` and `record_bytes` respectively.
Byte values use the existing 48-byte Text storage without UTF-8
conversion. JSON stores wide integers as decimal strings. In
`rastro::fmt().json()`, event fields retain insertion order and byte
sequences appear as lowercase hex strings such as `"[00 01 ff]"`. Span
fields are sorted by key, followed by the span name. Their byte sequences
appear as numeric arrays such as `[0,1,255]`. The diagnostic
`Subscriber::new(writer).json()` keeps insertion order and hex strings
in both places. The [output tests](tests/output.rt) include both 128-bit
extremes and late span updates.

`Event::fields()` and `Fields::iter()` borrow recorded fields in insertion
order. They expose `len`, `next` and `next_back`. Updating a value
preserves its position. `Fields::field` finds a field by name. Unlike a
static tracing callsite, the iterator omits names without a recorded value.
Metadata exposes `target()`, `name()` and `level()` alongside its public
fields. Level directives accept unsigned numeric spellings with a plus
or leading zeros, including `api=+04`. See [the field tests](tests/structured.rt).

### Timestamp formatting

`Subscriber::with_timer` accepts a `fmt::time::Timer`. Use
`fmt::time::time(clock)` with a function returning u64 Unix nanoseconds
for UTC with six fractional digits. The supported range starts in 1970
and ends in 2554. Use `fmt::time::uptime(clock)` with a monotonic
nanosecond clock to capture an epoch and print elapsed seconds with
nine fractional digits. A backwards reading returns Error::Rejected.

Applications can supply a clock to override the standard Linux wall clock.
`Timer::Custom` accepts a function returning Result<Text, Error>.
JSON and compact records escape the result. The clock runs once per
emitted line and a failed clock writes nothing. `without_time()` removes
the timer. See [the output tests](tests/output.rt).

A presence selector without a span name also applies directly to events.
For example, `off,api[{user}]=debug` admits DEBUG and higher events from
targets starting with `api` when they include `user`. Conversely,
`debug,api[{user}]=off` suppresses those events. When added through
`add_directive`, a nameless presence rule such as `api[{user,ready}]=debug`
only filters metadata and events. Entering a matching span does not
enable unrelated targets. A selector with a value such as `[{user=4}]=debug` still needs matching span context.

Rastro builds fields at runtime. For a possible presence match,
`Dispatch::enabled` permits evaluating the payload. The
`Subscriber::event_enabled` and `Layer::event_enabled` callbacks receive
the event and current scope before recording. A rejection returns
`Ok(false)` without notifying observers.

### Automatic span IDs

Use the level macros or `rastro::span!(Level::INFO, "request")` with a
literal span name. The active span becomes the parent. An explicit
`parent: Parent::Root` starts an independent trace. Use
`parent: Parent::Span(other)` for a live parent outside the current scope.
Supply `target:` before `parent:` when setting both.

```rattle
use rastro::subscriber::Error;

fn work() -> Result<bool, Error> {
    rastro::info!(complete = true)
}

fn request() -> Result<bool, Error> {
    let span = match rastro::info_span!("request", code = 201u16) {
        Ok(s) => s, Err(e) => return Err(e),
    };
    let result = span.in_scope(work);
    if let Err(e) = span.try_close() { return Err(e); }
    match result { Ok(event) => event, Err(e) => Err(e) }
}
```

Direct dispatches offer `create_span(metadata, fields)` and
`create_span_child_of(parent, metadata, fields)`. Generated IDs start
above the manual root ID of 1. They increase within each dispatcher,
skip live trace and span IDs and never wrap. A child shares its parent's
trace ID. The ninth concurrent registration returns `Error::Full`.
Closing an active span or a span with children fails and leaves it live.
Use handles only on the dispatcher that created them. Other dispatchers
can assign the same numeric IDs. See [automatic span tests](tests/automatic.rt).

### Span methods on the default dispatch

Use `span.metadata()`, `span.record(b"key", value)`,
`span.record_all(fields)` and `span.follows_from(prior)` inside the
dispatch that registered the span. These IDs do not retain their
originating dispatch. Metadata is a copy and becomes unavailable through
the span after close. Explicit dispatches also offer `d.metadata(span)`.
Record and link operations return `Ok(false)` for disabled spans.
Recording on a closed ID returns `Error::InvalidSpan`. Rastro accepts
new field names at runtime within its field capacity.

Event and span macros capture the caller's file, line and module before
filtering. Wrapping a macro preserves the outer invocation's location.
Use `rastro::metadata!(name: "request", target: "api", Level::INFO)`
to capture metadata without emitting a record. For manually constructed
metadata, `Metadata::new` starts with no source location. Add one with
`with_file(Text)`, `with_line(u32)` and `with_module_path(Text)`.

Each text fits 48 bytes. A longer file or module path is omitted from
the corresponding optional field. An oversized generated event name
falls back to `event`. An oversized target or explicit name returns
`Error::TextTooLong`. Supply a short target when the module path is too
long. File paths follow the compiler's input paths. Use relative build
paths when location output must be portable.

Enable `with_file(true)` and `with_line_number(true)` independently on
the formatter. Missing locations are omitted from output.

`fields.declare(b"code")` and `fields.record(b"code", rastro::field::Empty)`
reserve a field for a later value. Declarations count toward the six-field
limit and appear in field iteration, `has_field` and presence filters.
Visitors and formatters omit empty values. Recording Empty again leaves
a previously recorded value intact. Exhaustive matches on `Value` must
handle the new `Empty` variant.

Combine layers before choosing a registry with
`first.and_then(second).with_subscriber(registry)`. Import
`rastro::layer::Layer` for both methods. The outermost layer checks
filters first. Accepted callbacks run from the innermost observer out,
after the subscriber accepts the record. `core::Option<L>` can serve as
a layer. None permits all records and observes nothing. These filters
apply to the entire subscriber.

`Span::field(b"name")` returns a copied `field::DeclaredField` with
`name()` and a zero-based `index()`. `Span::has_field` also recognizes
`field::Empty` declarations. The active dispatch retains only the six
initial field names for this lookup. Later records do not extend that
list. Unlike tracing's static callsite metadata, lookup requires the
span to be live in the current dispatch. The existing record API still
allows dynamic records beyond the initial declaration.

## Standard formatter and initialization

`rastro::fmt()`, `fmt::fmt()` and `fmt::Subscriber::builder()` start a
[tracing-subscriber](https://docs.rs/tracing-subscriber/latest/tracing_subscriber/fmt/)
style formatter with INFO maximum verbosity, UTC timestamps and stdout.
The compiler manifest now includes the bootstrap `os` crate for stdout
and CLOCK_REALTIME. No Rokio runtime is required. A nonempty `NO_COLOR`
disables ANSI styling. Override with `with_ansi(bool)`. Use `finish()`
to pass a configured subscriber to a scoped dispatch.

```rattle
use rastro::prelude::{SubscriberExt, SubscriberInitExt};
use rastro::{LevelFilter, Metadata};

fn database(meta: &Metadata) -> bool { meta.target().is(b"db") }

fn main() -> u8 {
    let subscriber = rastro::registry()
        .with(rastro::filter::filter_fn(database))
        .with(LevelFilter::WARN)
        .with(rastro::fmt::layer().without_time().with_ansi(false));
    match subscriber.try_init() { Ok(()) => 0, Err(_) => 1 }
}
```

`registry()` relies on Dispatch's eight live span slots without keeping a
history of every event. Use `Registry<N>` when a bounded history is useful.
`filter_fn` takes a metadata predicate. `dynamic_filter_fn` also sees the
current eight-slot scope. Both predicates are function pointers evaluated
during enablement. Subscriber-wide filters affect all attached layers.
The formatting layer accepts TRACE by default so the stack can set the
level. Direct subscribers report writer errors. Layer callbacks cannot
return errors.

`fmt::try_init()` loads `RUST_LOG` using `EnvFilter::from_default_env()`,
falling back to ERROR. Both `init()` and `try_init()` return a Result.
A second installation returns `TryInitError::AlreadySet` and preserves
the first global subscriber. Global installation is main-thread only.
No Rust log bridge is installed.

Standard output uses the `message` field as the human-readable message.
The event metadata name remains available to filters. Full, compact,
pretty and JSON formats include span context. `FmtSpan::FULL` emits
new, enter, exit and close messages. `FmtSpan::CLOSE` and `FULL` include
`time.busy` and `time.idle` on close. Busy time counts intervals with at
least one active entry, so nested entries of the same span count once.
Idle time includes the intervals before the first entry and after the last
exit. A span that was never entered reports zero busy time.

The standard formatter measures elapsed time with Linux CLOCK_MONOTONIC.
Use `with_span_clock(fn() -> u64)` for a custom monotonic nanosecond
source. This is separate from the timestamp supplied by `with_timer`.
`without_time()` disables both timestamps and span timing. Setting a
timestamp later leaves span timing disabled. If the elapsed clock fails
or goes backwards, the close event omits both duration fields.

Pretty styling, control-character escaping and explicit location
placement can differ from Rust. A formatted line is limited
to 8192 bytes. The existing `fmt::Subscriber::new(writer)` keeps the
original structured format and its original defaults.

The [standard formatter checks](tests/standard.rt) use the `crates-fmt`
manifest. Run without arguments for formatting and registry checks or
with an extra argument to exercise fresh global initialization using
the current environment.

### Thread names and IDs

`rastro::fmt().with_thread_names(true).with_thread_ids(true)` adds
the native thread to each record. Both settings default to false and
survive writer changes and environment filtering. The main thread is
`main` with ID 1. Worker IDs start at 2 and follow first use, which
can differ from Rust's thread creation order. Async tasks on the same
thread share an ID. The bootstrap runtime does not name its workers.

Full and compact text use padded IDs such as `ThreadId(02)`. Pretty
output places the thread after the optional source location. JSON uses
`threadName` and `threadId`. With names alone, an unnamed worker falls
back to its ID in full, compact and JSON output. With both settings,
JSON omits the missing name. The [worker tests](tests/threads.rt)
exercise two concurrent worker scopes, a reused pool thread and
independent main-thread dispatch.
