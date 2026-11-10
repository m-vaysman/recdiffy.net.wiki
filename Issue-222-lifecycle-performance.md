# Lifecycle performance (#222): before and after

*A write-up by Claude (Claude Code), 2026-11-09. It covers issue [#222](https://github.com/m-vaysman/recdiffy.net/issues/222), the fix in PR [#232](https://github.com/m-vaysman/recdiffy.net/pull/232), and the benchmark run before and after it.*

## Summary

- **Marking rows as lifecycle events no longer slows a run down.** At 160,000 rows per side with every right row a `NEW` event, a full run took 396.6 s. It now takes 9.1 s, 43× faster. The same rows with no events take 8.2 s, so the events now add about 0.9 s where they used to add 388 s.
- **The lifecycle step on its own is 593× faster** at 160,000 events: 385,057 ms down to 649 ms.
- **A long correction chain no longer kills the process.** On `dev`, a chain of 4,000 corrections ended the process with a stack overflow, which no caller can catch. In the Excel add-in that process is Excel. A chain of 50,000 corrections now returns in about a second.
- **The growth shape changed, not just the constant.** Before, each doubling of the event count multiplied the time by close to 4, which is quadratic. After, each doubling roughly doubles it, which is linear.

## What was wrong

Lifecycle consolidation (`Consolidation/Lifecycle.cs`) groups each side's events into chains: a `NEW`, then the `CANC` and `CORR` events that name it. Two things in that code made it unsafe at scale:

1. **A scan of every event, once per event.** To find the events that name a given event, `Links` filtered *all* events with `index.Values.Where(...)`, and it did so for every event it visited. That makes the work grow with the square of the event count, even when each event is a chain of one with nothing to consolidate.
2. **Recursion once per link.** `Reachable`, which collects a chain, and `Walk`, the cycle check, called themselves once per link of the chain. A chain of a few thousand links ran out of call stack. A stack overflow can't be caught in .NET, so the caller got no exception, and the host process ended.

## What PR #232 changed

All the changes are in `Consolidation/Lifecycle.cs`, a CHANGE ticket. The pipeline calls `Consolidation.Run` directly, and lifecycle has no rule name or registry entry, so replace-and-repoint wasn't possible.

- **Targets are looked up once.** One pass builds a lookup from each `(scope, target)` to the events that name it. Finding a key's inbound links is now one lookup, not a scan.
- **Chains are walked with a loop.** `Components` walks each chain with an explicit stack and one `seen` set, so a chain of any length uses no call stack. The outer loop reads the events list by index (a review change). The sets and the stack are local to the call.
- **The cycle check needs no walk.** By the time `Decide` checks for a cycle, each key of the chain has one event and every named target exists; the earlier checks quarantine anything else. Each event names at most one target, so a linked chain of n events has n − 1 links unless its links close a loop. So it has a cycle exactly when every event names a target, which takes one pass.

Nothing else changed: survivors, suppression reasons, diagnostic codes and the order of `Decide`'s checks are the same. The control rows, with no lifecycle actions, run in the same time before and after.

## How it was measured

- **Harness.** A small console program, outside the repository (source below), built twice:
  - **Before:** against an export of `dev` at `158d79d`. Its engine is byte-identical to `e1bfe42`, the base of the lifecycle fixes #214–#216.
  - **After:** against PR #232's head, `155a12d`.

  It is named `RecDiffy.Benchmarks`, so it can call the internal `Consolidation.Run` through the engine's existing `InternalsVisibleTo`.
- **Isolation.** Each measurement runs in a fresh child process after a small warm-up run, so a stack overflow ends only that child, and no measurement inherits another's JIT or GC state.
- **Repeats.** Sizes under 40,000 show the median of 3 runs. Larger sizes ran once, because the old code needed minutes per run.
- **Correctness.** Every run checks its own result: every row matched, every event survived, or the chain's last correction matched with every earlier version superseded.
- **Machine.** Intel Core i9-12900K (24 logical cores), Windows 10, .NET 10.0.14, Release build, default (workstation) GC. Nothing else ran during the measurements.
- **Noise.** Repeated runs of the no-event control varied by about 5% (8,097 to 8,258 ms at 160,000 rows across sessions), so differences of that size are noise.

## Results

### Full run, every right row a `NEW` event with no target

`Reconciler.Run` from rows to result; sizes are rows per side.

| Size | Before | After | Faster by |
|---:|---:|---:|---:|
| 10,000 | 2,388 ms | 947 ms | 2.5× |
| 20,000 | 7,283 ms | 1,695 ms | 4.3× |
| 40,000 | 25,218 ms | 2,578 ms | 9.8× |
| 80,000 | 96,261 ms | 4,836 ms | 19.9× |
| 160,000 | 396,618 ms | 9,138 ms | 43.4× |

### Full run, the same rows with no lifecycle action (control)

| Size | Before | After | Faster by |
|---:|---:|---:|---:|
| 10,000 | 907 ms | 867 ms | 1.0× |
| 20,000 | 1,551 ms | 1,531 ms | 1.0× |
| 40,000 | 2,289 ms | 2,377 ms | 1.0× |
| 80,000 | 4,438 ms | 4,468 ms | 1.0× |
| 160,000 | 8,258 ms | 8,243 ms | 1.0× |

### Lifecycle step alone (`Consolidation.Run`), standalone `NEW` events

| Size | Before | After | Faster by |
|---:|---:|---:|---:|
| 10,000 | 1,671 ms | 88 ms | 19.0× |
| 20,000 | 5,986 ms | 168 ms | 35.6× |
| 40,000 | 23,913 ms | 230 ms | 104.0× |
| 80,000 | 95,158 ms | 374 ms | 254.4× |
| 160,000 | 385,057 ms | 649 ms | 593.3× |

### One chain: `E0` is `NEW`, then N corrections, each naming the one before

`Reconciler.Run`; the chain's last correction must match our side's trade.

| Size | Before | After | Faster by |
|---:|---:|---:|---:|
| 1,000 | 460 ms | 19 ms | 24.2× |
| 2,000 | 1,446 ms | 30 ms | 48.2× |
| 3,000 | 2,906 ms | 64 ms | 45.4× |
| 4,000 | **crash** (stack overflow) | 81 ms | runs instead of crashing |
| 10,000 | **crash** (stack overflow) | 282 ms | runs instead of crashing |
| 50,000 | **crash** (stack overflow) | 1,058 ms | runs instead of crashing |

### Growth per doubling

How much each doubling of the size multiplies the time. Close to 2 is linear, and close to 4 is quadratic.

| Measurement | Before | After |
|---|---|---|
| Full run with events | ×3.0 → ×3.5 → ×3.8 → ×4.1 | ×1.8 → ×1.5 → ×1.9 → ×1.9 |
| Lifecycle step alone | ×3.6 → ×4.0 → ×4.0 → ×4.0 | ×1.9 → ×1.4 → ×1.6 → ×1.7 |

## Reading the numbers

- **The win is algorithmic.** The speed-up grows with the size, from 2.5× at 10,000 rows to 43× at 160,000. That is the signature of a quadratic step replaced by a linear one. A constant-factor change, such as how a loop is written, would give the same ratio at every size.
- **With events, the full run now costs about what the control costs.** At every size, the event run is 8–11% above the no-event run, where it used to be up to 48 times slower. The rest of that time is intake, matching and result building, which this fix didn't touch.
- **Chain length is no longer a limit.** Time grows roughly linearly with chain length, and nothing is recursive any more.
- **Why `dev` was slower than the issue reported.** The issue measured 243 s at 160,000 rows on `ac2de1f`. This `dev` took 397 s, because #214's fix (keeping every copy of an event) made each per-event scan walk every copy. The scan was still quadratic, just with a higher constant. #232 removes the scan, so the constant no longer matters.

## Tests that guard it

New file `RecDiffy.Tests/LifecycleScaleTests.cs`:

| Test | Before the fix | After |
|---|---|---|
| A chain of 10,000 corrections returns with its last correction matched | test host crashed: stack overflow | passes, about 0.3 s |
| 100,000 standalone events consolidate within 30 s | fails: 154.4 s | passes in about 0.5 s, about 60× inside the limit |
| Corrections that close a loop are quarantined `LifecycleCycle` (self-loop, two-event loop, loop with a tail) | passes | passes |
| Links that branch without a loop are not a cycle | passes | passes |

The growth test has a clock, but its limit sits far from both outcomes. The fixed code is about 60 times inside the limit, and the old code fails it by 5 times. That is unlike the slope test that was replaced in #201, which failed once over a 9% margin. The cycle tests are new: no test covered `LifecycleCycle` before. They pass on the old code and the new, which shows that the faster cycle check finds the same cycles.

## Caveats

- One machine and one runtime (.NET 10). The test suite runs on .NET 8 and .NET 10, but the benchmark ran only on .NET 10.
- Sizes from 40,000 up are single runs.
- The harness isn't in the repository. `RecDiffy.Benchmarks` has no lifecycle benchmark yet; adding one belongs to issue [#111](https://github.com/m-vaysman/recdiffy.net/issues/111), the performance discussion.

<details>
<summary>Benchmark harness (Program.cs)</summary>

```csharp
using System.Diagnostics;
using System.Globalization;
using RecDiffy;
using RecDiffy.Results;
using RecDiffy.Rules;

// Lifecycle scaling bench for #222. "one <kind> <size>" times one measurement in this process and prints it.
// Any other call is the driver: it starts one child process per measurement, so a stack overflow ends that child only,
// and every measurement starts from a fresh process.
var invariant = CultureInfo.InvariantCulture;
if (args is ["one", var oneKind, var sizeText])
{
    var size = int.Parse(sizeText, invariant);
    Bench.Warm();
    var (elapsed, check) = oneKind switch
    {
        "plain" => Bench.Full(size, events: false),
        "events" => Bench.Full(size, events: true),
        "life" => Bench.Life(size),
        "chain" => Bench.Chain(size),
        _ => throw new ArgumentException($"Unknown kind {oneKind}."),
    };
    Console.WriteLine(string.Create(invariant, $"RESULT {elapsed.TotalMilliseconds:F0} {check}"));
    return 0;
}

var label = args.Length > 0 ? args[0] : "engine";
(string Kind, string Meaning, int[] Sizes)[] plan =
[
    ("plain", "Reconciler.Run, rows per side, no lifecycle actions", [10_000, 20_000, 40_000, 80_000, 160_000]),
    ("events", "Reconciler.Run, rows per side, every right row a NEW event", [10_000, 20_000, 40_000, 80_000, 160_000]),
    ("life", "Consolidation.Run alone, standalone NEW events", [10_000, 20_000, 40_000, 80_000, 160_000]),
    ("chain", "Reconciler.Run, one chain of N corrections", [1_000, 2_000, 3_000, 4_000, 10_000, 50_000]),
];
Console.WriteLine(string.Create(invariant, $"# {label}: {Environment.GetEnvironmentVariable("PROCESSOR_IDENTIFIER")}, {Environment.ProcessorCount} logical cores, .NET {Environment.Version}, {DateTime.Now:yyyy-MM-dd HH:mm}"));
Console.WriteLine("| Engine | Kind | Size | Median ms | Each run, ms | Check |");
Console.WriteLine("|---|---|---|---|---|---|");
foreach (var (kind, _, sizes) in plan)
{
    foreach (var size in sizes)
    {
        var reps = size >= 40_000 ? 1 : 3;
        var runs = Enumerable.Range(0, reps).Select(_ => Child(kind, size)).ToArray();
        var crash = runs.Select(run => run.Crash).FirstOrDefault(text => text is not null);
        var each = string.Join(" / ", runs.Select(run => run.Crash is null ? run.Ms.ToString("F0", invariant) : "crash"));
        var line = crash is not null
            ? string.Create(invariant, $"| {label} | {kind} | {size} | n/a | {each} | {crash} |")
            : string.Create(invariant, $"| {label} | {kind} | {size} | {Median([.. runs.Select(run => run.Ms)]):F0} | {each} | {string.Join(" ", runs.Select(run => run.Check).Distinct())} |");
        Console.WriteLine(line);
    }
}

return 0;

static double Median(double[] values)
{
    var sorted = values.Order().ToArray();
    return sorted[sorted.Length / 2];
}

static (double Ms, string Check, string? Crash) Child(string kind, int size)
{
    var start = new ProcessStartInfo(Environment.ProcessPath!, ["one", kind, size.ToString(CultureInfo.InvariantCulture)])
    {
        RedirectStandardOutput = true,
        RedirectStandardError = true,
    };
    using var process = Process.Start(start)!;
    var output = process.StandardOutput.ReadToEndAsync();
    var error = process.StandardError.ReadToEndAsync();
    process.WaitForExit();
    var text = output.Result + error.Result;
    var result = text.Split('\n').FirstOrDefault(line => line.StartsWith("RESULT ", StringComparison.Ordinal));
    return result switch
    {
        { } line when process.ExitCode == 0 => (double.Parse(line.Split(' ')[1], CultureInfo.InvariantCulture), line.Split(' ')[2].Trim(), null),
        _ when text.Contains("Stack overflow", StringComparison.OrdinalIgnoreCase) => (0, "", "process ended: stack overflow"),
        _ => (0, "", string.Create(CultureInfo.InvariantCulture, $"process ended: exit code {process.ExitCode}")),
    };
}

internal static class Bench
{
    private const string Profile = """
        {
          "formatVersion": 1,
          "profileId": "bench-lifecycle-scale",
          "version": "1.0.0",
          "culture": "",
          "sources": { "left": { "rowKey": "Id" }, "right": { "rowKey": "Id" } },
          "fields": [
            { "name": "Counterparty", "type": "Symbol", "role": "Key" },
            { "name": "Ref", "type": "Identifier", "role": "Key" },
            { "name": "EventAction", "type": "Symbol", "role": "Lifecycle" },
            { "name": "EventTarget", "type": "Text", "role": "Lifecycle" },
            { "name": "Quantity", "type": "Decimal", "scale": 2, "role": "Economic" }
          ],
          "normalization": {
            "left": {
              "identify": [ { "rule": "symbol.map", "from": "Cpty", "to": "Counterparty" }, { "rule": "identifier.map", "from": "Ref", "to": "Ref", "scheme": "ref" } ],
              "parse": [ { "rule": "decimal.parse", "from": "Qty", "to": "Quantity" } ]
            },
            "right": {
              "identify": [
                { "rule": "symbol.map", "from": "Cpty", "to": "Counterparty" },
                { "rule": "identifier.map", "from": "Ref", "to": "Ref", "scheme": "ref" },
                { "rule": "symbol.map", "from": "Action", "to": "EventAction" },
                { "rule": "text.copy", "from": "Target", "to": "EventTarget" }
              ],
              "parse": [ { "rule": "decimal.parse", "from": "Qty", "to": "Quantity" } ]
            }
          },
          "consolidation": { "right": { "lifecycle": { "action": "EventAction", "target": "EventTarget", "scope": "Counterparty", "corrTarget": "CANC" } } },
          "paths": [ { "id": "p", "route": { "rule": "route.all" }, "passes": [ { "id": "P1", "pass": "match.naturalKey", "key": ["Ref"] } ] } ]
        }
        """;

    private static readonly SourceMap<Row> Map = new SourceMap<Row>()
        .Text("Id", row => row.Id).Text("Cpty", row => "ACME").Text("Ref", row => row.Ref)
        .Text("Action", row => row.Action).Text("Target", row => row.Target).Text("Qty", row => row.Qty);

    private static readonly LifecyclePlan Plan = new("EventAction", "EventTarget", "Counterparty", "CANC");

    public static void Warm()
    {
        Full(1_000, events: true);
        Life(1_000);
        Chain(100);
    }

    public static (TimeSpan Elapsed, string Check) Full(int size, bool events)
    {
        Row[] left = [.. Enumerable.Range(0, size).Select(index => new Row("L" + Text(index), "T" + Text(index), "", "", "100"))];
        Row[] right = [.. Enumerable.Range(0, size).Select(index => new Row("R" + Text(index), "T" + Text(index), events ? "NEW" : "", "", "100"))];
        var (result, elapsed) = Run(left, right);
        var matched = result.Rows.Count(row => row.Disposition == Disposition.Matched);
        return (elapsed, matched == 2 * size ? "all-matched" : "BAD:matched=" + Text(matched));
    }

    public static (TimeSpan Elapsed, string Check) Chain(int depth)
    {
        Row[] chain =
        [
            new("E0", "T1", "NEW", "", "100"),
            .. Enumerable.Range(1, depth).Select(index => new Row("E" + Text(index), "T1", "CORR", "E" + Text(index - 1), "100")),
        ];
        var (result, elapsed) = Run([new Row("L1", "T1", "", "", "100")], chain);
        var matched = result.Rows.Count(row => row.Disposition == Disposition.Matched);
        var superseded = result.Rows.Count(row => row.Suppression == SuppressionReason.Superseded);
        return (elapsed, matched == 2 && superseded == depth ? "last-correction-matched" : "BAD:matched=" + Text(matched) + ",superseded=" + Text(superseded));
    }

    public static (TimeSpan Elapsed, string Check) Life(int size)
    {
        IntakeRow[] events = [.. Enumerable.Range(0, size).Select(Event)];
        var watch = Stopwatch.StartNew();
        var consolidated = Consolidation.Run(events, Plan, null);
        var elapsed = watch.Elapsed;
        var survivors = consolidated.Count(row => row is { Quarantined: false, Suppression: null });
        return (elapsed, survivors == size ? "all-survive" : "BAD:survivors=" + Text(survivors));
    }

    private static (ReconciliationResult Result, TimeSpan Elapsed) Run(Row[] left, Row[] right)
    {
        var profile = Reconciler.Compile(ProfileDocument.Parse(Profile), RuleRegistry.CreateCore());
        var watch = Stopwatch.StartNew();
        var result = Reconciler.Run(profile, RecordSources.FromObjects("left", left, Map), RecordSources.FromObjects("right", right, Map), ReferenceDataSet.Empty);
        return (result, watch.Elapsed);
    }

    private static IntakeRow Event(int index)
    {
        var row = RowContext.Create("E" + Text(index), Side.Right, new Dictionary<string, object?>(StringComparer.Ordinal));
        var (actionPool, action) = row.Pool.InternSymbol("NEW");
        var (scopePool, scope) = actionPool.InternSymbol("ACME");
        var context = row.WithPool(scopePool)
            .Write("EventAction", CanonicalCell.FromInterned(FieldType.Symbol, action), "bench", null, "NEW")
            .Write("Counterparty", CanonicalCell.FromInterned(FieldType.Symbol, scope), "bench", null, "ACME");
        return new IntakeRow([new SourceRef("right", "E" + Text(index), index)], context, false);
    }

    private static string Text(int value) => value.ToString(CultureInfo.InvariantCulture);

    internal sealed record Row(string Id, string Ref, string Action, string Target, string Qty);
}
```

</details>
