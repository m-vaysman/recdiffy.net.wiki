# Library Research: Opinionated .NET Libraries

## Why this research exists

RecDiffy.NET should not reinvent the wheel where mature libraries already cover the need. This page tracks the main opinionated .NET options being weighed for the RecDiffy.NET DLL.

Figures were checked against NuGet and GitHub on November 4, 2026. NuGet does not publish monthly download counts, so only totals are shown.

## The libraries

### SuperLinq

| | |
|---|---|
| NuGet | [SuperLinq](https://www.nuget.org/packages/SuperLinq/) |
| Total downloads | ~277,000, plus ~171,000 for [SuperLinq.Async](https://www.nuget.org/packages/SuperLinq.Async/) |
| Latest version | 6.4.1 |
| Last release | October 2025 |
| Last code push | October 2026 |
| Open issues | ~25 |
| GitHub stars | ~125 |
| License | Apache-2.0 |
| Repository | [viceroypenguin/SuperLinq](https://github.com/viceroypenguin/SuperLinq) |

Extra LINQ to Objects operators for `IEnumerable<T>`, with a matching async package for `IAsyncEnumerable<T>`. More actively maintained than MoreLINQ. It may have started as an offshoot of MoreLINQ, but that is unconfirmed.

### MoreLINQ

| | |
|---|---|
| NuGet | [morelinq](https://www.nuget.org/packages/morelinq/) |
| Total downloads | ~132.6 million |
| Latest version | 4.4.0 |
| Last release | December 31, 2024 |
| Last code push | November 2025 |
| Open issues | ~109 |
| GitHub stars | ~3,800 |
| License | Apache-2.0 |
| Repository | [morelinq/MoreLINQ](https://github.com/morelinq/MoreLINQ) |

The long-established, widely used set of extra LINQ operators. The safe, well-known choice.

### CompareNETObjects (Kellerman Software)

| | |
|---|---|
| NuGet | [CompareNETObjects](https://www.nuget.org/packages/CompareNETObjects/) |
| Total downloads | ~79.8 million |
| Latest version | 4.84.0 |
| Last release | July 2025 |
| License | MS-PL (per the [GitHub repository](https://github.com/GregFinzer/Compare-Net-Objects)) |

Deep comparison of two .NET objects or whole object graphs, returning a list of every field that differs.

There is no NuGet package called "NetObjectDiffers". CompareNETObjects is the closest match. Smaller lookalikes:

| Package | Total downloads | Notes |
|---|---|---|
| [ObjectsComparer](https://www.nuget.org/packages/ObjectsComparer/) | ~12.7 million | No release since 2019 |
| [ObjectDiffer](https://www.nuget.org/packages/ObjectDiffer/) | ~19,000 | Too small to rely on |
| [NetDiff](https://www.nuget.org/packages/NetDiff/) | ~16,000 | Too small to rely on |

## How they differ in role

- **SuperLinq and MoreLINQ** join and shape sequences. Both ship a full outer join, which covers left/right matching: matched pairs, plus the leftovers on each side.
- **CompareNETObjects** compares two object graphs and reports every differing field.

They complement each other rather than compete. For RecDiffy.NET the flow would be:

```mermaid
flowchart LR
    L[Left records] --> J[Full outer join<br/>SuperLinq or MoreLINQ]
    R[Right records] --> J
    J --> M[Matched pairs]
    J --> U[Unmatched records: breaks]
    M --> C[CompareNETObjects]
    C --> F[Field-level breaks]
```

1. Match records with SuperLinq or MoreLINQ.
2. Explain field-level breaks on each matched pair with CompareNETObjects.

## AI model opinions

> **Placeholder.** Opinions from Advisor, Claude, ChatGPT and other models will be added here as part of a cross-model discussion that will be reviewed in Git.

### Advisor

_To be added._

### Claude

_To be added._

### ChatGPT

_To be added._

### Gemini

_Gemini's reply, verbatim (heading levels shifted down to fit this page)._

#### RecDiffy.NET: Architectural Evaluation of Diffing & Matching Libraries

##### 1. Library Evaluation: Pick, Skip, or Unsure

###### What to Pick
* **SuperLinq (with caveats)**:
  * If an external LINQ utility is taken as a dependency, **SuperLinq** is clearly preferable to MoreLINQ today. It is actively maintained, targets modern .NET runtimes (.NET 8/9), makes better use of modern allocation-saving primitives (spans/inlining), and provides first-class async support via `SuperLinq.Async` (critical if left/right feeds are streamed from databases or message brokers via `IAsyncEnumerable<T>`).
  * *Architectural Caveat:* Full outer join / full group join is conceptually simple (approx. 40–60 lines of optimized C# using `Dictionary<TKey, List<T>>`). Taking a third-party dependency on SuperLinq purely for `FullOuterJoin` should be weighed against shipping a zero-dependency NuGet package.

###### What to Skip
* **MoreLINQ**:
  * Skip in favor of SuperLinq. While it has 130M+ historical downloads, its maintenance cadence has slowed, its open issue backlog is large, and SuperLinq has evolved to be the faster, cleaner choice for modern .NET workloads.
* **ObjectsComparer, ObjectDiffer, NetDiff**:
  * Skip without hesitation. ObjectsComparer is unmaintained (last release 2019), and the other two are experimental/hobby packages. None are suitable foundations for a resilient production reconciliation engine.
* **General Testing Comparers (e.g., FluentAssertions object graph comparison)**:
  * While powerful, they are assertion-oriented, allocate aggressively, throw exceptions on failure, and are unsuitable for runtime reconciliation pipelines.

###### What I Am Unsure About (The Big Dilemma: CompareNETObjects)
**CompareNETObjects** is mature (~80M downloads, covers cyclic references, nested collections, and edge cases), but there are three significant technical and operational friction points:

1. **The "Symmetric Object" Assumption:**
   CompareNETObjects was built to compare two instances of the *same* class (or structurally identical classes: `T` vs `T`). In financial and general reconciliation, records on the Left almost never match the type or property names of records on the Right (e.g., Left is a Bloomberg/SWIFT feed DTO with `Cusip` and `SettlDate`, Right is an internal database record or `Dictionary<string, object>` with `SecurityId` and `ValueDate`). CompareNETObjects requires extensive, awkward configuration when comparing disparate types.
2. **Performance & Allocations under Batch Volume:**
   CompareNETObjects relies on runtime reflection, boxing of value types, and extensive string path formatting. For 500k trades or cash transactions, running CompareNETObjects over every matched pair will place immense pressure on the Garbage Collector (Gen 0/1 thrashing).
3. **Licensing (MS-PL):**
   The Microsoft Public License (MS-PL) is OSI-approved, but in enterprise contexts, some corporate compliance teams flag MS-PL for downstream distribution compared to MIT or Apache-2.0.

---

##### 2. Implementing Deep Diffing and Matching from Scratch

If designing RecDiffy.NET from first principles, the system divides into two decoupled pipelines: the **Matching Engine** (pairing records) and the **Diffing Engine** (explaining differences within a pair).

```
[Left Records]  ──┐
                  ├──> [Partitioning & Indexing] ──> [Cascading Match Rules] ──> [Matched Pairs]   ──> [Field Diff Engine] ──> Break Report
[Right Records] ──┘                                                          └──> [Unmatched Left]  ─────────────────────────> Breaks
                                                                             └──> [Unmatched Right] ─────────────────────────> Breaks
```

###### A. The Matching Engine (Beyond Simple Outer Joins)
A naive `FullOuterJoin(left, right, l => l.Key, r => r.Key)` only works for strict 1:1 exact key equality. Real reconciliation requires a **Cascading Multi-Pass Pipeline**:

1. **Partitioning / Bucketing:**
   * Group both sides into buckets by coarse partition keys (e.g., `TenantId`, `Portfolio`, `Currency`, or `AssetClass`) using `Dictionary<TPartitionKey, List<T>>` to bound candidate search spaces.
2. **Cascading Match Passes:**
   * **Pass 1 (High Confidence):** Exact match on composite unique keys (e.g., `TradeRef`, or `CUSIP + Counterparty + TradeDate + Amount`).
   * **Pass 2 (Tolerant / Fuzzy Match):** Candidates unmatched in Pass 1 are evaluated against relaxed rules (e.g., exact CUSIP, but `|Left.Cash - Right.Cash| <= 0.05` and `DateDiff <= 1 day`).
   * **Pass 3 (1-to-N or N-to-M Netting):** For cash and allocation matching (e.g., one block trade matching 10 allocation child records, or multiple dividend payments matching a single lump wire). This uses subset-sum / greedy knapsack heuristics within the bucket.
3. **Residue Extraction:**
   * Unpaired items on either side become `UnmatchedLeft` and `UnmatchedRight` breaks.

###### B. The Diffing Engine (Dynamic & High Performance)
Once two records are paired:

1. **Dynamic Mapping Layer:**
   * Support heterogeneous inputs: Dynamic objects (`IDictionary<string, object>`), JSON (`JsonElement`), or typed POCOs.
   * A mapping definition binds fields: `Map(left => left.Price, right => right.ExecPrice)`.
2. **Compiled Accessors (Zero Reflection at Runtime):**
   * Compile property getters using Expression Trees (`Expression.Lambda<Func<object, object>>`) or Source Generators. Cache them by `(Type, MemberName)`.
3. **Pluggable Field Evaluators:**
   * **Exact Equality:** Standard `IEqualityComparer<T>`.
   * **Numeric/Monetary Tolerances:** Absolute difference (`|a - b| <= eps`) or percentage difference (`|a - b| / max(a, b) <= pct`).
   * **Temporal Tolerances:** `TimeSpan` thresholds (`|t1 - t2| <= TimeSpan.FromDays(1)`).
   * **Text Normalization:** Case-insensitive, whitespace-trimmed, or Levenshtein distance thresholds.
4. **Keyed Collection Comparison:**
   * To diff child collections (e.g., fee schedules or cash flow legs), collections must be aligned by a child identity key first, then individual elements diffed.

---

##### 3. Where External Libraries Win vs. Where Custom Code Earns Its Keep

| Problem Domain | Leaning on External Libraries | Where Custom Code Earns Its Keep |
| :--- | :--- | :--- |
| **Simple 1:1 Exact Key Matching** | **Win (SuperLinq / MoreLINQ):** `FullGroupJoin` or `FullOuterJoin` handles basic hash joins cleanly. | **Minimal Win:** Writing a hash-bucket join from scratch takes under 60 lines. External dependencies add versioning and transitive risk for minimal code savings. |
| **Fuzzy, Tolerant, or N-to-M Matching** | **Fails:** LINQ outer joins cannot join on dynamic inequalities (`Abs(L - R) < 0.01`) or solve 1-to-N cash netting. | **Essential:** Custom candidate-filtering and greedy/combinatorial matching engines are required. |
| **Homogeneous POCO Comparison (T vs T)** | **Win (CompareNETObjects):** Handles deep object graphs, multidimensional arrays, cyclic references, and private backing fields out of the box. | **Low ROI:** Rebuilding graph traversal, cycle-checking, and struct/nullable reflection from scratch is tedious. |
| **Heterogeneous Comparison (Left ≠ Right)** | **Fails:** CompareNETObjects is designed for identical schemas. Mapping mismatched field names and cross-type conversions is clunky. | **Essential:** A declarative dynamic schema definition layer (`Left["Amount"]` vs `Right.TotalCash`) with custom type coercion. |
| **High-Throughput Batch Performance** | **Fails:** CompareNETObjects allocates heavily per property break, causing significant GC pressure on large data sets. | **Essential:** Compiled expression trees, cached delegates, and struct-based `ValueTask`/diff-result pools. |
| **Domain-Specific Tolerance Rules** | **Awkward:** CompareNETObjects supports custom comparers, but defining field-specific monetary or settlement date tolerances is verbose. | **Essential:** Native first-class rule configuration (e.g., `.WithTolerance(field, 0.02m)`). |

---

##### 4. Synthesis & Recommendation for RecDiffy.NET

1. **For Record Matching:**
   * **Do not take a hard dependency on SuperLinq or MoreLINQ for the core DLL.** The core matching engine needs to support dynamic predicates, tolerance-based pairing, and multi-pass residue handling that standard LINQ joins cannot perform. Implement an internal hash-partitioned joiner; it keeps the NuGet package dependency-free and tailored for reconciliation.
2. **For Object/Record Diffing:**
   * **Adopt a Dual Strategy:**
     * **Core Engine (Custom):** Build a lightweight, high-speed, dynamic field comparison engine based on compiled expression trees and explicit field mapping. This handles 95% of real-world reconciliation use cases: heterogeneous schemas, dynamic dictionaries/POCOs, and tolerance rules.
     * **Extension Adapter (Optional):** Define an abstraction (e.g., `IObjectGraphDiffer`) and provide an optional satellite package (e.g., `RecDiffy.NET.CompareNETObjects`) for users who specifically need deep arbitrary POCO object-graph traversal and cycle detection without having to build it yourself.

### Other models

_To be added._
