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

### Qwen

_Qwen 3.8 27B (`qwen/qwen3.8-27b` on Groq), verbatim (heading levels shifted down to fit this page). The prompt included this page's full text, including Gemini's opinion above._

> **Note:** Qwen's structure and wording closely follow Gemini's answer, which was on this page when Qwen read it, so this is not a fully independent opinion.

Based on the research provided, here is my evaluation of the candidate libraries and my architectural recommendations for RecDiffy.NET.

##### 1. Library Evaluation: Pick, Skip, or Unsure

###### What to Pick / Adopt
*   **MoreLINQ**: **Selection: Skip as a direct dependency.**
    While it has massive download counts (132M+), the research highlights a significant maintenance risk: the last code push was November 2025, and the last release was December 2024. In a production reconciliation engine, relying on a library with a 12-month gap between releases is risky, especially given the active maintenance of alternatives.
*   **SuperLinq**: **Selection: Pick (with caveats).**
    SuperLinq is the superior choice for LINQ extensions if an external dependency is deemed necessary. It targets modern .NET runtimes, actively uses modern allocation-saving primitives (spans/inlining), and crucially, offers first-class support for `IAsyncEnumerable<T>`. Reconciliation often involves streaming large datasets from databases or message brokers, making async support a first-class requirement. A 277k download count is low, but the active maintenance and license (Apache-2.0) make it a viable, low-risk dependency for sequence manipulation.

###### What to Skip
*   **CompareNETObjects**: **Selection: Skip for the Core Engine, Use as Optional Adapter.**
    Based on the observations regarding its design assumptions, **CompareNETObjects is unsuitable for a general-purpose, high-throughput reconciliation core.**
        *   **Reason 1 (Schema Mismatch):** Reconciliation inherently deals with heterogeneous data (e.g., an external API feed on the Left vs. an internal DB model on the Right). CompareNETObjects is optimized for comparing two instances of the *same* class. While it supports custom comparers, mapping disparate field names (`Cusip` vs `SecurityId`) and types within a single library call is clunky and error-prone.
        *   **Reason 2 (Performance):** The reliance on runtime reflection and heavy string formatting for path generation creates immense Garbage Collector pressure. For a engine processing 100k+ records, this overhead is unacceptable.
        *   **Reason 3 (Licensing):** MS-PL is OSI-approved but adds unnecessary compliance friction compared to Apache-2.0 or MIT.
*   **NetDiff, ObjectDiffer, ObjectsComparer**: **Selection: Skip.**
    These are either too small, unmaintained, or experimental. They do not meet the stability standards required for a commercial-grade DLL.

###### What I Am Unsure About
*   **The "Zero-Dependency" Claim:** Is it truly better to re-implement a full outer join and basic collection comparison? The research suggests a full outer join is ~40-60 lines of code. However, a *robust* reconciliation joiner (handling nulls, duplicates, and 1:N expansions) is significantly more complex. If RecDiffy.NET positions itself as a "Drop-in Reconciler," shipping a zero-dependency core might be a marketing and security advantage. I am unsure if the complexity of matching *exactly* the behavior of LINQ's join operators (including edge cases) is worth the maintenance burden of shipping custom LINQ-like code.

---

##### 2. Implementing Deep Diffing and Matching from Scratch

If designing RecDiffy.NET from first principles, the system must be decoupled into two distinct pipelines: **Matching** (Finding Pairs) and **Diffing** (Explaining Differences).

###### A. The Matching Engine (Beyond Simple Joins)

Standard `FullOuterJoin` is insufficient for reconciliation because it assumes 1:1 exact key matches. A production reconciliation engine needs a **Cascading Matcher**:

1.  **Pre-computation & Indexing:**
    *   Convert `Left` and `Right` `IEnumerable<T>` into in-memory structures (e.g., `Dictionary<TKey, List<TLeft>>` and `Dictionary<TKey, List<TRight>>`).
    *   *Why:* O(N) lookup instead of O(N*M) nested loops.

2.  **Cascading Match Rules (Multi-Pass):**
    *   **Pass 1: Exact Match.** Match records where Key equals and all immutable business fields (e.g., `CUSIP`, `TradeID`) match exactly.
    *   **Pass 2: Fuzzy/Tolerance Match.** For unmatched residues, apply tolerance rules.
        *   *Example:* `|Left.Amount - Right.Amount| < 0.01` AND `DateDiff(Left.SettleDate, Right.SettleDate) <= 1 day`.
        *   *Implementation:* Requires iterating through candidate buckets from Pass 1 residue.
    *   **Pass 3: 1-to-N Netting (Advanced).** For scenarios like block trades vs. multiple fills, use a greedy or subset-sum algorithm within the bucket.

3.  **Residue Extraction:**
    *   Any items not matched in Pass 1, 2, or 3 are emitted as `UnmatchedLeft` or `UnmatchedRight` breaks.

###### B. The Diffing Engine (High-Performance Deep Comparison)

When two records are paired (or when comparing details of a mismatch), the engine must compare field values without heavy reflection.

1.  **Dynamic Schema Mapping (The Core Abstraction):**
    *   Define a `FieldMapping` configuration: `map.Add(left => left.Price, right => right.ExecPrice, "Price", tolerance: 0.01)`.
    *   This layer handles heterogeneous types. It knows how to extract `decimal` from POCO and `double`/`string` from `JToken` or `IDictionary<string, object>`.

2.  **Compiled Accessors (Zero-Reflection Runtime):**
    *   **Compile Once:** On first use, use `Expression.Lambda<Func<T, object>>` to compile the getter for `left.Price` and `right.ExecPrice`.
    *   **Cache the Delegate:** Store the compiled delegate in a `ConcurrentDictionary<Type, Delegate>`.
    *   **Runtime Execution:** Execution is a simple method call, avoiding the overhead of `PropertyInfo.GetValue`.

3.  **Pluggable Comparers:**
    *   **Scalar Comparers:** Implement `IFieldComparer<T>` for exact equality, numeric tolerance (`|a-b| <= eps`), and date tolerance.
    *   **Collection Comparers:** For nested collections (e.g., `List<Fee>`), implement `ICollectionComparer`.
        *   *Strategy:* Align collections by a "Child Key" (e.g., `FeeType`) before comparing elements. If no key exists, fall back to positional comparison or multiset comparison (count-based).

---

##### 3. Where External Libraries Win vs. Custom Code

| Problem Domain | Leaning on External Libraries | Custom Code Earns Its Keep |
| :--- | :--- | :--- |
| **Sequence Operations (Joins, Grouping)** | **Win (SuperLinq):** If you need standard LINQ pipeline operations (Where, Select, GroupBy) on the results, SuperLinq provides clean, optimized implementations. | **Minimal Win:** If the matching logic is strictly "Index + Dictionary Lookup + Tolerance Filter," custom code is simpler and avoids dependency risk. |
| **Async Iterable Support** | **Win (SuperLinq):** `IAsyncEnumerable<T>` extensions are non-trivial to write correctly (buffering, cancellation, error handling). Using SuperLinq.Async saves significant dev time. | **Risk:** Writing your own async iterators for 500k items is a common source of subtle bugs (deadlocks, memory leaks). |
| **Heterogeneous Object Comparison** | **Fails:** CompareNETObjects and similar libraries assume homogeneous schemas. They are terrible at mapping `DTO_A.Field1` to `DTO_B.Field2`. | **Essential:** A custom mapping/configuration layer is required to handle real-world reconciliation data where Left and Right rarely match structurally. |
| **High-Throughput Performance** | **Fails:** Heavy reflection and string concatenation in typical object comparers cause GC thrashing. | **Essential:** Compiled Expressions and struct-based result objects are mandatory for sub-second or near-real-time reconciliation of large batches. |
| **Complex Set Logic (1-to-N)** | **Fails:** LINQ and CompareNETObjects do not inherently support "Match 1 record on Left to 5 records on Right." | **Essential:** Custom algorithms (Greedy Knapsack, DP) are needed for netting/allocations. |

##### 4. Synthesis & Recommendation for RecDiffy.NET

1.  **For Record Matching (The "Join" Layer):**
    *   **Recommendation:** **Custom Code.**
    *   Do *not* rely on SuperLinq/MoreLINQ for the core matching logic. Reconciliation matching is not a standard SQL-style join; it is a **Cascading Filter**.
    *   Build a lightweight internal matcher:
        1.  Index Left/Right into Dictionaries.
        2.  Apply configured match rules (Exact -> Fuzzy -> Netting).
        3.  Output a stream of `MatchResult` (Either `MatchedPair<TL, TR>` or `Residue<T>`).
    *   *Why:* It removes the licensing/performance/risk overhead of a third-party LINQ library for the most computationally intensive part of the engine. Standard LINQ joins are too rigid for tolerance-based matching.

2.  **For Object/Record Diffing (The "Compare" Layer):**
    *   **Recommendation:** **Custom Core + Optional Adapter.**
    *   **Core Engine:** Build a high-performance reflector/comparer using **Compiled Expression Trees** and **Custom Field Mappings**. This handles the 95% case: comparing POCOs, Dictionaries, or JSONs with named field mappings and tolerance rules.
    *   **Why Not CompareNETObjects?** It's too slow and rigid for heterogeneous sources.
    *   **Optional Satellite Package:** Create `RecDiffy.NET.Adapters.CompareNetObjects` for users who specifically want to diff two identical complex POCOs where deep graph traversal (circular references, deep nesting) is needed. This isolates the older library as an optional feature, not a core dependency.

3.  **Dependency Strategy:**
    *   **Core DLL:** **Zero External Dependencies.** This maximizes security, performance, and ease of adoption. The internal LINQ-like iteration and expression compilation are robust enough.
    *   **Async Support:** Implement minimal `IAsyncEnumerable<T>` support internally for streaming, or accept that the core operates on in-memory `IEnumerable<T>` (most reconciliation engines load batches into memory/LINQ-to-Objects anyway). If heavy async streaming is critical, *then* consider SuperLinq.Async as an optional dependency, but test thoroughly.

4.  **Final Verdict on Libraries:**
    *   **Pick:** **SuperLinq** (only if you decide to expose LINQ-style operators on the result sets for user convenience, e.g., allowing users to `.Where(x => x.Breaks.Any(...))` after the core engine runs).
    *   **Skip:** **CompareNETObjects, MoreLINQ** (for core logic).
    *   **Implement From Scratch:** The matching engine, the dynamic field mapper, and the high-speed comparer.

This approach ensures RecDiffy.NET is a specialized, high-performance tool rather than a generic, slow orchestrator of other libraries. It aligns with the "Opinionated" nature of the project: it makes hard choices (Dictionary-based indexing, Compiled Expressions) that are hard to do well manually but standard libraries do poorly.

### ChatGPT 6 Astra

I read the research page (https://github.com/m-vaysman/recdiffy.net/wiki/Library-Research-Opinionated-.NET-Libraries), including Gemini's opinion. My starting choice would be CompareNETObjects for deep comparison and SuperLinq for exact-key grouping, with RecDiffy.NET owning the matching policies and result format. I would build a working implementation around those before committing to a replacement engine.

That recommendation treats RecDiffy.NET as a general-purpose library. Bond, instrument, and cash matching should supply policies and examples, rather than define its architecture.

| Candidate | My choice | Reason |
| :--- | :--- | :--- |
| CompareNETObjects | Adopt behind an internal adapter | Arbitrary object-graph comparison has enough edge cases to make reuse valuable. |
| SuperLinq | Preferred starting point for exact-key matching | FullGroupJoin gives a useful boundary between finding related records and deciding how to pair them. |
| MoreLINQ | Valid alternative; don't include both | I see insufficient evidence to reject it on quality or performance. Existing dependency use could settle the choice. |
| ObjectsComparer, ObjectDiffer, NetDiff | Skip for the initial implementation | The research establishes no compelling advantage over the leading candidate. Small download counts alone do not prove poor quality. |
| Assertion libraries | Keep in tests | RecDiffy.NET needs structured differences and explicit policies as its runtime contract. |

### Other models

_To be added._
