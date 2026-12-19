# brigade

`brigade` is a shard-aware unit-test runner for Zig with zero dependencies
outside the Zig standard library. It is designed around two goals:

- **Parallel by process, not by thread**: Each shard runs in its own process
  with its own allocator, `Io` instance, and output pipe, so nothing in your
  test suite has to become thread-safe.
- **Let the build runner schedule**: `brigade` does not build a thread pool or
  work queue. It hangs independent `Run` steps off one compiled test binary and
  lets `zig build` schedule them across cores, render progress, and cache green
  shards.

We built `brigade` because Zig's stock test runner walks
`builtin.test_functions` start to finish in one process — one core, no matter
how many your machine has. On a ~1000-test suite on a 16-core machine, that
meant ~18 minutes of wall clock (`~1060 s`) while fifteen cores sat idle. With
`brigade`, the same suite drops to `~330 s` (floored by a single `320 s` test),
`~70 s` for a quick tier that sets long poles aside, and `~0.1 s` for a single
filtered test.

| Path | Contents |
| --- | --- |
| [`brigade.zig`](brigade.zig) | The `.simple`-mode test runner: residue claiming, filtering, leak/error checks, `note`, and optional JSONL lifecycle receipts |
| [`build.zig`](build.zig) | Build-side fan-out (`init`, `runner`, `shard`, `whole`, `narrowed`) and `-Dtest-*` options, plus `brigade`'s own test graph |
| [`test/`](test/selection.zig) | Self-hosted verification: exhaustive partition algebra (`selection.zig`), 12-test partition fixtures (`fixtures.zig`), and real adverse outcomes (`outcomes.zig`) |
| [`contract/brigade.zone`](contract/brigade.zone) | Import topology contract verified by `zoning` |

## Overview

`brigade` splits the job in two: `brigade.zig` decides which tests a single
process owns, and `build.zig` fans one compiled test binary out into `n`
independent `Run` steps.

```text
zig build test
  └── 1 compiled test binary (test_runner = bg.runner())
        ├── shard 0/n  ── BRIGADE_SHARD=0/n  ── claims tests 0, n, 2n, …
        ├── shard 1/n  ── BRIGADE_SHARD=1/n  ── claims tests 1, n+1, 2n+1, …
        └── shard …    ── scheduled & cached across cores by Zig's build runner
```

Two small design choices make the split stay balanced without a coordinator:

- **Strided residues, not contiguous blocks**: Zig declares tests in module
  order, so expensive tests cluster by file. Claiming `index (mod count)`
  spreads every cluster across all shards.
- **2x over-decomposition**: By default `brigade` asks for `2x` as many shards
  as CPU cores (capped at 64). Because Zig's build runner limits in-flight
  steps to the machine's cores, a shard that finishes an easy slice immediately
  frees its core for the next shard.

Per-test semantics match Zig's stock runner: a fresh allocator (using
`SafeAllocator` with the stock canary on Zig 0.17, or the standard testing
allocator on Zig 0.16) and `Io` instance per test, leak detection attributed to
the test that leaked, `error.SkipZigTest`, error-return traces, and failing any
test that logs at `.err`.

## Highlights

### Levers & tiers

- **`-Dtest-shards=N`** — Number of shard processes to fan out across (default
  `2x` CPU count, max 64). Pass `1` for a single-process run when bisecting or
  stepping under a debugger.
- **`-Dtest-filter=<substr,...>`** — Comma-separated substring match applied
  *before* sharding, so a narrowed run still splits across shards. A test name
  copied out of a `FAIL` line is already a valid filter.
- **`-Dtest-skip=<substr,...>`** — Inverse of `-Dtest-filter`. You can also
  pass `.skip = &deep` to `bg.shard(...)` to define a `test-quick` step that
  stands aside known long poles while `test` stays the complete suite. Stale
  skip patterns that match no test are reported by name on shard 0.
- **`BRIGADE_TIMES=1`** — Prints `<ms>\t<name>` per test so you can find the
  slowest tests in your suite.
- **`BRIGADE_EVENTS=<dir>`** — Writes one exclusive JSONL lifecycle receipt per
  shard (`start`, `collected`, `deselected`, `result`, `end`) with compiler
  debug file/line locations, including anonymous tests.
- **`bg.whole(run)` & `bg.narrowed()`** — `whole` pins a wrapped test binary
  (such as `kcov`) to `0/1` while forwarding filter/skip flags; `narrowed` lets
  multi-binary builds skip folding in secondary test binaries when
  `-Dtest-filter` is set.

Because each shard's environment variables are part of its cache key, Zig's
build cache replays proven-green shards on unchanged code and records only
passing runs.

### Output channels: `note` vs. `std.debug.print`

Zig's build runner renders any step with non-empty **stderr** through its
failure printer — including a `failed command: <argv>` banner — even when the
step exits `0`. Writing routine narration to `std.debug.print` makes healthy
shards look like crashed processes.

`brigade` keeps stderr reserved for actionable failures (`FAIL`, `LEAK`, logged
`.err`, and red summaries with a copy-paste replay command). For passing-test
diagnostics (verdict counts, corpus stats), write to stdout via `note` on the
root module:

```zig
const brigade = @import("root"); // the runner is your test binary's root module

test "differential over the corpus" {
    // ...
    brigade.note("{d} comparisons, 0 mismatches\n", .{pairs});
}
```

The build step captures and drops stdout on green runs, keeping healthy output
silent while letting direct shard invocations print everything in full.

### Strict defaults & trade-offs

- **Fail loud on bad selection**: A malformed `BRIGADE_SHARD` is fatal rather
  than defaulted, and a `-Dtest-filter` that selects zero tests fails every
  shard — explicitly naming whether the filter matched nothing or
  `-Dtest-skip` stood everything aside.
- **Allocation-free environment lookup**: Environment keys are compile-time
  literals; on Windows, WTF-16 values from the PEB are transcoded into a fixed
  buffer without touching a heap.
- **No `std.zig.Server` protocol (and no coverage-guided fuzzing)**: Zig's
  server protocol hands out one test index at a time and cannot express
  parallel shards, so `brigade` runs in `.simple` mode judged by exit code.
  `std.testing.fuzz` still compiles and replays its declared corpus plus the
  empty input, but keep `zig build fuzz` on Zig's stock runner.
- **Shared external names**: Because shards run as concurrent processes, tests
  that touch a fixed `/tmp` path or listening port must key those names per
  test and per PID (or run with `-Dtest-shards=1` in the meantime).

## Getting Started

Requires Zig `0.16.0` or newer (also compiles and passes on Zig `0.17`).

Fetch `brigade` into `build.zig.zon`:

```sh
zig fetch --save \
  https://github.com/The-Billy-Company/brigade/archive/refs/tags/v0.2.0.tar.gz
```

Or point at a sibling checkout in `build.zig.zon`:

```zig
.dependencies = .{
    .brigade = .{ .path = "../brigade" },
},
```

Wire it into `build.zig`:

```zig
const brigade = @import("brigade");

pub fn build(b: *std.Build) void {
    const bg = brigade.init(b, .{});
    const tests = b.addTest(.{ .root_module = m, .test_runner = bg.runner() });

    bg.shard(b.step("test", "Run unit tests"), tests, .{});
    // Optional quick tier that stands aside known slow tests:
    // bg.shard(b.step("test-quick", "Quick suite"), tests, .{ .skip = &deep });
}
```

If a shared build helper attaches steps to a downstream consumer's
`b: *std.Build`, pass `.source` explicitly to `brigade.init` (see
`Options.source` in [`build.zig`](build.zig)).

## Build & Test

`brigade` tests itself through its own sharded runner:

```sh
zig build check                  # compile without running (--watch / ZLS)
zig build test                   # run the full self-hosted suite
zig build test -Dtest-shards=1   # single-process run
```

The suite verifies three layers:

- [`test/selection.zig`](test/selection.zig) proves the shard and pattern
  algebra in-process, including an exhaustive check over shard counts `1..32`
  and `256` positions that every test is owned by exactly one shard.
- [`test/fixtures.zig`](test/fixtures.zig) runs the real compiled runner over
  12 inert tests and checks stdout/stderr against hand-computed residue counts,
  filter/skip combinations, empty-filter errors, and malformed specs.
- [`test/outcomes.zig`](test/outcomes.zig) verifies real leaks, clean tests
  after a leak, returned errors, logged `.err` failures, and
  `error.SkipZigTest` across the process boundary.

Report bugs and feature requests on the
[issue tracker](https://github.com/The-Billy-Company/brigade/issues) (include
the `BRIGADE_SHARD` spec, test count, and shard summary for selection bugs).
Report security vulnerabilities privately via GitHub security advisories. If a
test fails in a downstream suite (`irregex`, `gist`, `relate`, `blast`), try
`-Dtest-shards=1` first — if it fails unsharded, file it on that suite's
tracker.

## Ideas & Prior Art

`brigade` is deliberately simple and builds on a handful of established ideas:

- **Zig's stock test runner** (`lib/compiler/test_runner.zig`, MIT): `brigade`
  deliberately mirrors its per-test semantics — fresh allocator and `Io`, leak
  attribution, `SkipZigTest`, error-return traces, and `.err` log failure —
  while stepping off `std.zig.Server` so tests can run in parallel (an open
  upstream design constraint discussed in
  [ziglang/zig#1636](https://github.com/ziglang/zig/issues/1636)).
- **Zig's build runner (`std.Build`)**: Rather than reimplementing process
  supervision, progress bars, or caching, `brigade` delegates scheduling,
  output piping, and environment-keyed caching directly to
  `std.Build.Step.Run`.
- **[cargo-nextest](https://nexte.st/)**: Like `nextest` — and unlike
  in-process thread pools such as Go's `go test -parallel` or Rust's `libtest`
  — `brigade` isolates tests across OS processes so suites do not need to be
  rewritten for thread safety. It shards at the process-per-shard granularity
  instead of process-per-test to amortize binary startup across large suites.
- **Modulo striding & over-decomposition**: Striding by `test_index % count`
  breaks up module-order cost clustering, and oversubscribing shards at `2x`
  CPU count lets the build runner's concurrency cap act as a zero-coordination
  load balancer.

See [`NOTICE`](NOTICE) for full attribution details.

## License

Licensed under the [Apache License 2.0](LICENSE). See [`NOTICE`](NOTICE) for
details.
