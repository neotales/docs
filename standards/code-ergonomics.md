---
title: Code ergonomics
description: Cross-language rules for public API shape, error handling, guards, logging, naming, and performance.
visibility: public
tags: [standards, design, api, errors, performance]
updated: 2026-10-10
status: published
authors: [neotales]
---

Applies to public, high-level design across every language. Language-specific mechanics live in that
language's own standard — [`javascript.md`](javascript.md) for JS/TS.

This is a **generic coding standard** applying across every library, API, and package, in any language.

## Simplicity and effectiveness

Both, and the hard part is that they trade against each other. Simplest is not the same as
effective, and most of this document is about where they disagree.

When they conflict on a **public** API, effectiveness wins and the complexity is pushed inward,
where callers never see it. When they conflict on an **internal** one, simplicity wins, because
nobody is paying to keep the clever version alive.

## Option count

**A public method with a lot of options is a smell.** Callers have to read all of them to know which
matter, and most get them wrong.

Two ways out, in preference order:

1. **An options object with smart defaults.** One obvious call, options for the rest.
2. **Two or more methods.** A low-level one that takes everything, and a high-level one that takes
   what most callers want and supplies the rest.

Prefer the second when the low-level form is a genuinely different thing rather than a superset. Two
methods that do the same job differently cost more in documentation than they save in parameters.

### JavaScript

No builder needed. Merge defaults with `??`, which is fake overloading with TypeScript types over
the top:

```ts
interface Options { timeoutMs?: number; retries?: number; signal?: AbortSignal }

const DEFAULTS = { timeoutMs: 30_000, retries: 3 };

export async function connect(url: string, options: Options = {}): Promise<Client> {
  // ?? not ||: an explicit `undefined` must take the default, not silently become null.
  // And not {...DEFAULTS, ...options} — a present-but-undefined key overwrites the default.
  const timeoutMs = options.timeoutMs ?? DEFAULTS.timeoutMs;
  const retries = options.retries ?? DEFAULTS.retries;
  const opts = { timeoutMs, retries, signal: options.signal };
}
```

That last distinction is not pedantry. Options objects are usually assembled from other optional
inputs, so `{ timeoutMs: maybeTimeout }` with `maybeTimeout` undefined is the ordinary case, not the
edge one — and a spread silently erases the default exactly there. `||` is worse: it also replaces a
deliberate `0` or `''`, which for a timeout or a cache mode are meaningful values.

Pick the convention once per codebase and state it, because the two differ only where it is easiest
to miss.

<!-- markdownlint-disable MD020 -->

### C#

<!-- markdownlint-enable MD020 -->

Polymorphism. An interface hierarchy where the default implementation is the smart one and the rest
are more specific.

**Not worked out.** This is the same shape of claim as the Rust and Odin notes below, and it earns
the same TODO: an interface hierarchy is only better than a plain options struct where the default
implementation genuinely is the common case, and no example here has established that. One real
example before this section claims anything.

### Odin and Rust

**Not worked out.** Rust wants a typed builder or a struct with `Default`, and the question is which
reads better in each case. Odin has no builder sugar at all, so it is either a plain options struct
or several functions. Both need a real example before this section claims anything — TODO.

## Cognitive load

**Keep it off agents and users.** That is the whole reason for the option rules above. An agent
working in a new codebase reads signatures and examples; every unnecessary parameter is a chance to
guess wrong, and a guessed option is a silent bug rather than a compile error.

Prefer a wrong-looking call that fails loudly over an ergonomic call that fails quietly.

## Defensive coding

**Guards in the common case, with documented escape hatches.**

- Public API: validate. Assert on invariants, guard on arguments.
- Private code where the values are known safe: no guard. The check costs time and the value is not
  in doubt.
- **Hot paths where guards are measurable:** a normal method that guards, and a `fastX` variant that
  does not. The fast one is documented as skipping checks, so nobody reaches for it by accident.

## Errors and results

**Does the language have a result type?** That one question decides everything below, and asking it
first is what stops a rule written for Rust being applied to TypeScript.

**Where the language has one — Rust's `Result<T, E>`, Go's `(T, error)` — use results everywhere.**
Libraries, applications, all of it. Do not add an exception channel alongside, and do not bring in a
result library: the language already settled this, and second-guessing it charges every caller a
conversion. `Result` is not a preference here, it is the language's error type.

**Where it does not — JavaScript and TypeScript among them — the call site decides:**

- **Applications and higher-level code: use results, even if you have to build them.** A bespoke
  `Result<T, E>` in an application earns its keep. The caller is usually your own code, written
  once, and a failure the caller cannot wave through is a failure that gets handled. "The language
  does not have one" is not a reason to skip this — it is the reason to build one.
- **Core packages and libraries: default to what the language supports.** Exceptions, in JavaScript
  and TypeScript. A caller cannot be forced to handle a failure it never asked about, and a result
  dependency becomes a type the caller learns, unwraps, and converts — paid on every call, to serve
  a taste.

**A library serving both audiences offers both flavors, and takes the dependency deliberately:**

```ts
export function parseConfig(input: string): Config;        // throws ParseError
export function tryParseConfig(input: string): Result<Config, ParseError>;
```

Two entry points, not one function with a mode flag — the flag is what forces every caller to learn
both anyway.

**The cost of two flavors is real and belongs in the decision.** Two APIs to document, test, and
keep in sync, and a caller who mixes them converts at every boundary. Offer both when the audience
genuinely is split, which is a real and common situation for a library that is both an application
dependency and embedded in others. Not as a default. One flavor is the right answer more often, and
adding the second is a decision someone has to argue for.

## Error content

**The error states the issue, and a message states the cause.** These are different things and both
are required: a code or type that identifies the failure programmatically, and text that tells a
human what happened.

**Preserve the underlying cause, and link to documentation where the language supports it.** These
are two different mechanisms and conflating them points at the wrong API:

- **Cause chain** — Go's `fmt.Errorf` with `%w`, Rust's `Error::source`. These let a caller reach
  the error that actually failed, which is what a stack of nested calls needs.
- **Documentation link** — an error type that carries a URL or a help topic, rendered through the
  language's normal formatting mechanism. Go's `errors` docs, Rust's `anyhow` help strings, and
  Node's `code` are the usual shapes.

`std::error::Error::description` is **not** one of these and must not be cited: it was deprecated in
Rust 1.42.0 and does not carry a link.

A bare string leaves the reader to search.

Codes should be stable and greppable. A caller matches on the code; they never match on the message.

## Logging

**Lower-level libraries do not log.** They return errors, assert, and expose debug hooks. A library
that logs forces a decision on its caller about output format and destination, and logs from a
library are rarely actionable to the person reading them.

- `assert` and `debug` are sometimes called traces. **They are not OpenTelemetry traces**, and a
  reviewer should not accept a library that reaches for OTel to express a local invariant.
- **Where debug or assert are compiled out of a release build**, they cost nothing and need nothing
  further.
- **Where they are not — JavaScript, mostly** — guard them with a global flag and a conditional, not
  an unconditional call:

  ```ts
  if (globalThis.DEBUG) debug('cache miss', key);
  ```

  One flag, read once. Under node that means `process.env.DEBUG`, elsewhere `globalThis.DEBUG` —
  pick per runtime, do not accept both for the same value. A diagnostic switch may be process-wide,
  but it must not change what a call returns: the rule below on mutable state is about behaviour a
  caller cannot see in either signature, and a debug flag that alters a result is that.

### Cost

**Logging has a real cost, and it is not the I/O.** It is the formatting, the allocation, and the
argument evaluation that happens before the call decides whether to discard it.

**Check the level is enabled before building the message**, especially when the statement uses
structured logging, formatted strings, or sits in a hot path:

```ts
// Wrong: the string is built and the object allocated either way.
log.debug(`retry ${attempt} for ${url}`, { attempt, url });

// Right: nothing is built unless it will be written.
if (log.isDebugEnabled()) log.debug(`retry ${attempt} for ${url}`, { attempt, url });
```

**Where the language has a built-in formatter, use it.** Go's `log/slog`, Rust's `tracing` with
`log` integration, Deno's `console` with a formatter. Not because concatenation is always slower —
it is not universally — but because the built-in path skips the level check and the argument
allocation the section above is about, and nobody has to maintain it.

## Formatting and linting

**Enforce `lint` and `fmt` in every language, and adjust the rules to the language rather than
forcing one tool's defaults onto it.** A gate that fights the codebase gets deleted.

Format before lint, so the linter reports real issues rather than whitespace.

## Performance

**On a measured hot path, performance wins over method size.** Method size by itself does not
predict inlining: the threshold, the compiler, and whether the result is even used all matter, so
"small enough to inline" is not a measurement. What justifies inlining a large method into its
caller is a profile showing the call showing up. Everywhere else readability wins, and the profile
is what decides which is which.

**Share utilities.** The same helper in the same package or library, twice, is a bug waiting for one
of them to be fixed and the other missed.

**Avoid unneeded allocations.** Measure before contorting code — an allocation avoided on a cold
path costs clarity and buys nothing.

**For cryptographic code in a language with SIMD, enable the SIMD implementation.** Constant-time
table lookups and bulk comparisons are the obvious cases. If a library offers a portable and a
vectorised path, the vectorised one is the default and the portable one is the fallback for
platforms without it.

## Resource cleanup

**Own every resource you acquire and release it on every path out — including the error paths.**
This applies even in garbage-collected languages, which is exactly where it gets forgotten.

A garbage collector reclaims _memory_. It does not close file handles, release locks, finish writes,
drop database connections, cancel in-flight work, or unregister an event listener. C# and JavaScript
are full of resources that are not memory, and in both the compiler will not remind you.

- **Use the language's mechanism, not a discipline.** `IDisposable` and `using` in C#,
  `AbortController` and `AbortSignal` in JavaScript, `defer` in Go, RAII in Rust. A resource type
  that the language can clean up structurally should never depend on someone remembering.
- **Async work needs cancelling, not just dropping.** A fetch, a subscription, or a worker that is
  abandoned without a cancel signal keeps a socket and a timer alive past the caller that wanted it
  gone. **Accept a caller-owned `AbortSignal`** — that is what gives the caller the authority to
  stop the work. An API that only _returns_ a signal does not: the caller can observe cancellation
  it did not initiate. Where the work is a subscription rather than a call, return an explicit
  unsubscribe handle. Uncancellable work is a leak only when nothing else bounds its lifetime; a
  handle with a documented owner is not a leak.
- **A returned resource is a contract.** If a function hands back a handle, its documentation says
  who closes it. If the answer is "the caller", say that. If it is "nobody, it self-manages", say
  that too — but pick one deliberately.
- **Streams and iterators hold resources.** An unterminated generator or an unread stream keeps a
  file descriptor open. Consume them, or close them in a `finally`.
- **Cleanup that itself fails** must not mask the original error. A `finally` that throws while
  unwinding replaces the real cause with the cleanup's, which is the worst possible outcome.

## Naming

**Public names are words, not letters.** `g`, `x`, `src` at an API boundary make a signature
unreadable in a way the type system cannot fix.

- Public: variables, fields, parameters, methods. `retries`, `timeoutMs`, `handle`, `entry`.
- Common abbreviations are fine and often better: `ctx`, `cfg`, `req`, `res`, `auth`, `buf`. The
  test is whether a reader outside the file knows what it is, not whether it is an abbreviation —
  `buf` passes, `g` does not.
- **Inside a method, short names are fine and often clearer** — `i`, `n`, `x1`/`y1`, `a1`/`b1` —
  especially in sorting and index arithmetic, where `left`/`right` adds nothing.

**Do not make names long for the sake of it.** `configuration` is not better than `config`. Length
is not clarity; the thing that carries meaning is the word, not its size.

## Signatures that carry the contract

**Make invalid interpretations hard to express.** A parameter's type and name should tell a caller
what it means without opening the implementation. Two strings or two numbers with different roles
are not interchangeable just because the language accepts them.

- **Put units in the type or the name.** Prefer a duration type where one exists; otherwise use
  `timeoutMs`, not `timeout`. Say whether a timestamp is an instant or a local wall-clock time.
- **Distinguish identifiers from values.** A user ID, an email address, and a display name are
  different inputs. Use domain types when they prevent real mix-ups, not wrappers for every value.
- **Name modes rather than passing positional booleans.** `overwrite: false` carries meaning;
  `save(path, false, true)` requires a lookup. Use an enum when the choices are mutually exclusive.
- **Define absence.** Missing, null, empty, and zero are not automatically the same. Document the
  distinction where the language or format can represent it, and do not use a valid value as an
  undocumented sentinel.
- **Keep return shapes stable.** Do not return one item or a collection depending on how many
  matches happen to exist. Give callers one shape and an explicit way to ask for one item.

```ts
// The signature leaves both the unit and the booleans to guess.
declare function load(key: string, timeout: number, cached: boolean): Promise<Entry>;

// The domain type prevents mixing an entry ID with another string.
declare function loadEntry(
  entryId: EntryId,
  options?: { timeoutMs?: number; cache?: 'use' | 'bypass' },
): Promise<Entry>;
```

**Use the same word for the same operation throughout a package.** If `find` returns absence and
`get` fails when missing, keep that distinction everywhere. Do not let another module's `find`
create a record. Agents extrapolate from the first method they see; inconsistent vocabulary makes
that otherwise useful shortcut wrong.

## Documentation at the point of use

**Put the usage contract on the public symbol.** A human can read a guide; an agent may only see the
signature, its doc comment, and a nearby example. Do not make correctness depend on a warning buried
in a tutorial, a changelog, or an implementation comment.

The doc comment states what the signature cannot:

- Meaning, units, ranges, defaults, and absence semantics of inputs.
- What the result guarantees, including ordering and whether it is a snapshot or a live view.
- Side effects, mutation, resource ownership, and whether the operation is safe to repeat.
- Expected failures and their stable codes or types; whether failure can leave partial changes.
- Cancellation and concurrency constraints when the operation has them.

Do not repeat the type in prose. "Takes a string" adds nothing; "relative to the supplied root,
never the process working directory" prevents a bug. Omit clauses that genuinely do not apply.

```ts
/**
 * Creates an entry; does not replace an existing one.
 * `path` is relative to `store.root`. Does not mutate `entry`.
 * Returns a snapshot. Fails with ENTRY_EXISTS if the path is occupied.
 * Validation failure writes nothing. An I/O failure may leave a temporary file.
 */
declare function createEntry(store: Store, path: string, entry: EntryInput): Promise<Entry>;
```

**Give the common call one complete, executable example.** Include imports and required setup; show
the relevant failure or cleanup path rather than only the happy path. Keep examples checked against
the released API where tooling allows it. An example that no longer compiles is worse than no
example because both humans and agents copy it with confidence.

Keep reference material as searchable text with stable symbol names and links. Diagrams and prose
guides can explain the model, but must not be the only place a required precondition appears.

## Public surface and extension points

**Export what callers should depend on, not everything that happens to exist.** Give each public
capability a canonical import path. Deep imports into implementation modules turn a file move into a
caller's breaking change and encourage agents to bypass the guarded API.

Keep internal helpers internal using the package's export mechanism. Mark intentional public escape
hatches explicitly and document their contract; a name beginning with an underscore is not an access
boundary. Avoid exposing a third-party type merely because the implementation uses it: that couples
the caller to your dependency's lifecycle. Expose it when that interoperability is the point, and
accept the compatibility obligation deliberately.

**An interface is a contract, not just a list of methods.** State ownership, ordering, concurrency,
and failure behaviour for implementations too. A custom implementation that satisfies the types but
violates those rules is not substitutable.

Use generics when they preserve a meaningful relationship between inputs and outputs. Use an
interface or protocol when callers genuinely need another implementation. Do not require a framework
of factories and base classes to supply one callback. In structurally typed or dynamic languages,
document the accepted shape; do not silently switch behaviour by probing for unrelated method names
on an arbitrary object.

## State and mutation

**Do not mutate caller-owned inputs by default.** Make mutation explicit in the operation's name or
contract. Sorting a caller's list while answering a query is a side effect they did not ask for, and
a caller that reuses the input now gets a different answer.

Prefer immutable values and snapshots at public boundaries. Say when a returned value is instead a
borrowed view, how long it remains valid, and whose changes it observes. A read-only reference is
not necessarily an immutable object; in TypeScript, `readonly` alone neither freezes a value at
runtime nor removes aliases that can mutate it.

**Keep mutable state scoped to an explicit instance.** Avoid hidden process-global configuration,
current users, and shared scratch buffers. Agents commonly compose calls independently; a call that
changes the meaning of the next call creates a dependency absent from both signatures. Make required
state transitions visible rather than requiring an undocumented order of setters.

Internal mutation is fine where it buys performance and remains contained. This is an ownership
rule, not a requirement to copy every buffer or rebuild every object.

## Repetition and partial failure

**State what happens when the caller repeats the operation.** Agents rerun commands, retry failed
calls, and resume interrupted work. A timeout tells the caller that the result is unknown, not that
nothing happened.

Separate operations with different repeat semantics: `create` fails if present, `ensure` accepts the
desired existing state, and `replace` overwrites it. If the package chooses different words, define
them once and use them consistently. Do not hide destructive replacement behind a helper that sounds
like a check.

For externally visible effects, provide an idempotency key or another deduplication mechanism when
safe retries are part of the API. Define its scope, retention period, and what happens when the same
key is reused with different input. The caller must reuse the same key for a retry; generating a new
one defeats the mechanism.

**Make partial success observable.** Say whether failure rolls back, leaves completed work, or needs
reconciliation. For batches, identify which items succeeded and which can be retried. Never promise
exactly-once execution merely because there is a retry loop or an idempotency key.

## Determinism and external inputs

**Keep the decision separate from the effect.** Put calculations and transformations in functions
whose inputs contain what they need; put file access, network access, and other effects at the edge.
This gives humans a small unit to reason about and agents a call they can test without
reconstructing the machine around it.

Make time, randomness, environment, locale, and working directory explicit dependencies where they
affect behaviour. High-level entry points can supply normal defaults; the lower-level logic must
allow controlled inputs. Prefer a clock or a random source over a large dependency container when
those are the only things the operation needs.

Promise stable ordering when callers need it; otherwise document that ordering is unspecified. Do
not let directory enumeration or hash-map iteration accidentally become a public guarantee. If
output is intended for hashing or comparison, define its canonical representation explicitly.

**Test control must not weaken production security.** Seeded randomness is useful for simulation;
cryptographic operations need a cryptographically secure source. Do not expose a convenient seed
option on a production key-generation API as though the two were interchangeable.

## Concurrency and cancellation contracts

**An async return type does not describe the lifecycle.** Say when work starts, what completion
means, and whether overlapping calls on the same instance are supported. "Thread-safe" is not a
promise that operations finish in call order or that a read-modify-write sequence is atomic.

Accept the caller's cancellation mechanism for work that can outlive the caller, and propagate it to
child work. Do not replace it with an unrelated internal token. Combine cancellation with an
internal deadline when needed, and document whether the deadline covers the whole operation or each
attempt. Retries must respect the same overall budget.

**Cancellation is a request, not a rollback.** Describe which effects can already have happened and
how completion or failure is reported. Do not swallow cancellation and return a plausible success
value. Do not leave detached work running after the returned operation has settled unless background
execution is an explicit part of the API.

For streams, queues, and parallel work, bound buffering and concurrency or expose an explicit limit.
A convenient API that accepts unlimited work pushes its failure into the caller's memory.

## Defaults and configuration resolution

**Resolve configuration once, in a documented order.** Defaults, config files, environment, and
explicit arguments should not each decide precedence independently. Provide one resolution path and
pass the resolved configuration inward; do not reread the environment halfway through a call.

Explicit caller choices should beat implicit sources. Treat omitted values separately from explicit
`false`, zero, or empty values when those are valid choices. Define whether nested options are
replaced or merged; a shallow merge is not a deep-merge contract.

Reject unknown keys at a user-facing configuration boundary where a typo would otherwise be silently
ignored. Expose resolved values for diagnosis when useful, with secrets redacted. Do not silently
fall back to a different host, credential, or destructive mode when resolution fails.

Defaults are behaviour. Changing a timeout, retry policy, ordering, or cache policy can break a
caller without changing a signature; review defaults with the same care as other public contracts.

## Trust boundaries and wire formats

**Validate when data crosses a trust boundary, not just when it enters a public function.** A typed
value reconstructed from JSON is still untrusted. Parse it into a validated representation before
passing it to code that relies on the invariant. Revalidate if that invariant can change across a
boundary; do not repeatedly check a value merely because it passed through another private helper.

Keep validation distinct from authorization. A well-formed path, identifier, or request does not
prove the caller may use it. Make normalization deliberate too: trimming, case folding, resolving
paths, and coercing strings to numbers can change what the caller asked for.

**Define a wire format independently of the in-memory type.** Do not serialize an implementation
object and call its current fields a protocol. State:

- Required fields, missing versus null semantics, and how unknown fields are handled.
- Numeric ranges and encodings, especially for integers beyond a consumer's exact numeric range.
- Timestamp units, time zones, text encoding, and binary encoding.
- Schema evolution rules, including what older readers do with new fields or enum values.

For example, JSON consumers using JavaScript numbers cannot exactly represent every 64-bit integer.
Use a documented string encoding or another agreed representation when that range matters. A
successful parse is not evidence that the value survived the round trip.

Tolerating unknown fields can help forward compatibility in exchanged data; rejecting them can catch
mistakes in hand-written configuration. Pick by boundary rather than enforcing one policy on every
format. Bound lengths, nesting, and collection sizes when accepting untrusted data so a valid shape
cannot request unbounded work.

## Compatibility and deprecation

**Version the contract, not just the signature.** Public behaviour includes import paths, defaults,
failure codes, side effects, ordering guarantees, wire formats, and supported runtimes. A change can
break callers while leaving every type unchanged.

State the package's versioning policy. If it follows semantic versioning, classify changes against
that public contract; do not call a behaviour change non-breaking merely because the build passes.
Adding an enum member can break an exhaustive match. Fixing a bug can still require migration if
callers depended on the old behaviour. Explain the correction rather than concealing the impact.

**Deprecation is a migration process.** Mark the old symbol in the language's documentation or
compiler mechanism where available, name its replacement, show the equivalent call, and state the
planned removal version or the removal policy. Keep the supported old path working until then. Avoid
runtime logging from a library as a substitute for deprecation metadata.

Update shipped examples to the replacement while leaving a searchable migration entry for the old
name. Agents can find an old snippet long after humans have moved on; an explicit replacement gives
them something better than inventing an adapter. Keep focused contract tests for behaviour callers
rely on, including failures, so an internal refactor does not silently revise the API.

## Testing: integration first

**Write integration and end-to-end tests by default. Unit tests are the exception, not the
foundation.**

A large unit suite is brittle in a specific and expensive way: it fails when the implementation
changes shape even though the behaviour did not. Every refactor becomes a red suite, and the result
is that people stop running the tests or start rewriting them to match whatever the code now looks
like. A suite that is rewritten to match the implementation tests nothing.

An integration or e2e test asserts on the behaviour a caller actually depends on, so it survives
refactoring and fails only when the thing it was written to catch is broken.

**Use a unit test when:**

- the logic is not reachable through a public path — a private helper with real branching
- covering it through the public API would require constructing an unreasonable fixture
- it is a critical hot path where the assertion needs to be exact: a parser, a codec, a checksum, a
  bounds check, a constant-time comparison

**That is the whole list.** If a unit test is easy to write and does not fall into one of those, it
belongs in the integration suite instead.

**Name which case it is.** A unit test states in its name or a comment above it which of the three
it is, because "it felt more direct" is not a category and is how the list stops constraining
anything. A reviewer rejects a unit test that names none.

**The test's scope is not the same as its coupling.** An isolated test of an exported, pure function
is testing the public contract and is not coupled to anything — call it what it is, do not
manufacture an integration fixture to relabel it. And an integration test that reaches into
internals is coupled regardless of what it is called. Brittleness is defined by _what the test
asserts_, never by its label: the rule against asserting that a private function was called is the
stronger one and it holds for any kind of test.

See `standards/javascript.md` `§ Testing` and `§ Runtimes` for the rules that decide the
framework and the runtimes. `standards/testing.md` is a different document: it covers
testing against a shared daemon, not framework choice.

## Review checklist

For a public API change:

- [ ] Option count is defensible, or there are two methods
- [ ] Errors carry a stable code and a message that states the cause
- [ ] No logging in a library; errors, asserts, or debug hooks instead
- [ ] Expensive log statements are level-guarded
- [ ] Guards present at the boundary, absent where the value is known safe
- [ ] `lint` and `fmt` pass, in the language's own tools
- [ ] No duplicated utility in the same package
- [ ] Public names are words; internal short names are fine
- [ ] Units, absence, modes, and return shapes are unambiguous; vocabulary is consistent
- [ ] Public doc comments state non-obvious guarantees, failures, and side effects
- [ ] Examples use supported imports and the current API
- [ ] Public exports and extension contracts are intentional
- [ ] Input mutation, returned views, and shared state have explicit ownership
- [ ] Repeat calls, retries, and partial failure have documented semantics
- [ ] Nondeterministic dependencies are controllable without weakening production security
- [ ] Concurrency, cancellation, deadlines, and buffering limits are defined where applicable
- [ ] Configuration precedence, merge behaviour, and explicit empty values are defined
- [ ] Trust boundaries validate data and authorization separately; wire formats preserve meaning
- [ ] Compatibility impact and any deprecation migration are recorded
- [ ] Every unit test names which of the three cases in `§ Testing: integration first` it is
- [ ] The error channel matches `§ Errors and results`: native results where the language has them,
      results in applications, exceptions in libraries, and both flavors argued for
