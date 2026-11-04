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

### Qwen 3.8 Frontier

_Verbatim (heading levels shifted down to fit this page)._

Based on the research documented in your GitHub wiki, here is my architectural opinion on building **RecDiffy.NET**. My analysis is structured to directly address your questions, providing a clear rationale for library selection, custom implementation strategies, and the boundaries between the two.

---

#### 1. Which Libraries I Would Pick
If forced to take dependencies, I would select a highly constrained subset:
* **For Full Outer Join / Sequence Shaping: `SuperLinq` (and `SuperLinq.Async`)**  
  It is the modern, actively maintained successor to MoreLINQ. Its use of modern .NET primitives (spans, inlining) and first-class `IAsyncEnumerable<T>` support makes it the only viable LINQ extension library for high-performance, streaming reconciliation pipelines.
* **For Deep Object Comparison: `CompareNETObjects` (Strictly as an Opt-In Extension)**  
  It is the only mature, production-ready library for deep graph comparison. However, I would **not** reference it in the core `RecDiffy.NET` package. Instead, I would create a satellite package (e.g., `RecDiffy.NET.Extensions.CompareNETObjects`) that implements an `IObjectGraphDiffer` interface. This allows users who need homogeneous POCO-to-POCO cycle detection to opt in, without forcing the dependency (and its MS-PL license) on everyone.

#### 2. Which Libraries I Would Skip
* **`MoreLINQ`**: Skip. Its maintenance cadence has slowed, and it lacks the modern allocation-saving optimizations of SuperLinq. The historical download count is a vanity metric, not a measure of current architectural fitness.
* **`ObjectsComparer`, `ObjectDiffer`, `NetDiff`**: Skip without hesitation. They are unmaintained, lack critical mass, and are experimental. A reconciliation engine must be bulletproof; these are not.
* **Testing Frameworks (e.g., FluentAssertions, Shouldly)**: Skip. They are designed for *assertions*, not *data processing*. They allocate aggressively, build verbose string messages on every comparison, and throw exceptions on failure, making them toxic for high-throughput runtime pipelines.

#### 3. What I Am Unsure About
* **The True Extensibility of CompareNETObjects for Heterogeneous Data**: The wiki correctly identifies the "Symmetric Object" assumption as a major flaw for reconciliation. I am unsure if CompareNETObjects' custom comparers and mapping configurations can elegantly map `Left.Cusip` to `Right.SecurityId` *without* requiring the user to build intermediate facade/adapter objects. If facades are required, the performance and memory benefits of the library are entirely negated.
* **Modern .NET Performance Ceiling**: I am unsure how much `CompareNETObjects` has modernized its internals. If it still relies heavily on uncached runtime reflection, boxing, and string path concatenation, it will cause severe Gen 0/1 GC thrashing at the 500k+ record scale, regardless of configuration.
* **MS-PL License Friction in 2026**: While OSI-approved, modern enterprise Software Bill of Materials (SBOM) scanners and legal compliance teams are increasingly strict. I am unsure if this will be a hard blocker for financial institutions adopting RecDiffy.NET, or just a minor paperwork hurdle.

---

#### 4. How I Would Implement Deep Diffing and Matching from Scratch

##### **Matching Engine (The Join Phase)**
* **Exact Matching**: Do not use LINQ. Implement a custom, hash-partitioned joiner. Group both left and right sequences by a normalized key into a custom hash table (or use `System.Runtime.InteropServices.CollectionsMarshal` to minimize allocations). This is ~50 lines of code, zero dependencies, and can be heavily optimized for your specific key types.
* **Fuzzy / Tolerant / N-to-M Matching**: This is where custom code is mandatory. Implement a multi-pass engine:
  1. **Coarse Bucketing**: Group records by loose keys (e.g., Instrument ID + Trade Date ± 1 day).
  2. **Candidate Scoring**: Within buckets, apply domain-specific rules (e.g., `Math.Abs(left.Amount - right.Amount) <= 0.01m`).
  3. **Resolution**: Use a greedy algorithm for simple 1-to-1 tolerance matching, or a lightweight implementation of the Hungarian algorithm (or min-cost max-flow) for complex N-to-M cash netting scenarios. LINQ cannot do this.

##### **Deep Diffing Engine (The Break Phase)**
* **Declarative Schema Mapping**: Define a fluent API to map disparate schemas: `.MapField(left => left.Cusip, right => right.SecurityId)`.
* **C# Source Generators**: This is the secret weapon for modern .NET performance. Instead of runtime reflection, provide a Source Generator that analyzes the mapped types at compile time and emits a highly optimized, allocation-free `IDiffer<TLeft, TRight>` implementation. It directly accesses properties and applies configured rules.
* **Dynamic Fallback**: For `Dictionary<string, object>` or `ExpandoObject`, use cached `ref`-returning property accessors or a lightweight fast-member approach, avoiding per-record reflection.
* **Pooled Result Structs**: Return diffs as a `readonly record struct` (containing field name, left value, right value, break reason). Use `ArrayPool<T>` or `ObjectPool<T>` to rent and return these structs, ensuring zero GC pressure during massive batch runs.

---

#### 5. Where Libraries Win vs. Where Custom Code Earns Its Keep

| Problem Domain | Leaning on Libraries (Efficient Path) | Custom Code (Earns Its Keep) |
| :--- | :--- | :--- |
| **Simple 1:1 Exact Key Matching** | **SuperLinq** (`FullOuterJoin`). Clean, readable, and handles async streams well. | **Minimal.** A custom hash join is so trivial that a library dependency introduces more transitive risk than value. |
| **Fuzzy, Tolerant, or N-to-M Matching** | **Fails.** No LINQ library handles dynamic inequalities or combinatorial netting. | **Essential.** Custom candidate filtering, scoring, and bipartite matching algorithms are the core IP of a reconciliation engine. |
| **Homogeneous POCO Comparison (`T` vs `T`)** | **CompareNETObjects**. Handles cyclic references, multidimensional arrays, and private backing fields out of the box. | **Low ROI.** Rebuilding robust graph traversal and cycle detection is tedious and error-prone. |
| **Heterogeneous Comparison (`Left` ≠ `Right`)** | **Fails.** CompareNETObjects is fundamentally designed for identical schemas. Mapping mismatched fields is clunky and slow. | **Essential.** A declarative mapping layer with custom type coercion (e.g., `string` to `decimal`) is mandatory for real-world financial feeds. |
| **High-Throughput Batch Performance** | **Fails.** General-purpose libraries allocate heavily per property break, causing GC thrashing at scale. | **Essential.** Compiled expression trees, source-generated accessors, and pooled diff-result structs are required for millions of records. |
| **Domain-Specific Tolerance Rules** | **Awkward.** Configuring field-specific monetary tolerances in generic libraries is verbose and unintuitive. | **Essential.** Native, first-class rule configuration (e.g., `.WithTolerance(x => x.Amount, 0.02m)`) provides a vastly superior developer experience. |

#### Final Synthesis for RecDiffy.NET
Your wiki's conclusion is spot-on. **Do not build RecDiffy.NET as a thin wrapper around existing libraries.** Build it as a purpose-built, dependency-free core engine that owns the hard problems: heterogeneous schema mapping, tolerance-based fuzzy matching, and allocation-free batch processing. 

Relegate `SuperLinq` to optional utility extensions, and relegate `CompareNETObjects` to an opt-in satellite package for edge-case homogeneous graph traversal. This architecture gives you maximum performance, zero licensing friction, and a highly differentiated value proposition in the .NET ecosystem.

### Grok 4.7

_Verbatim, from xAI `grok-4.7` with high reasoning (heading levels shifted down to fit this page)._

Use Compare-NET-Objects only as an optional deep-compare engine, own matching and the diff model yourself, and do not take SuperLinq or MoreLINQ just for a full outer join.

#### Pick, skip, unsure

**Lean on Compare-NET-Objects for graph walking, not as the product.** It is the only library in your set that has already paid for cycles, nested graphs, ignore rules, and a long tail of reflection bugs. Its weakness is also structural: differences come out as a flat, mostly stringly list, and unordered or identity-based collections are exactly where a record diff stops being “compare two objects” and becomes “align children, then compare.” Treat it as an engine behind your own `DiffNode`, or skip it if you cannot live with that mismatch. Ms-PL is permissive, but it is not MIT/Apache; confirm it is on your consumers’ allowlist before you take the dependency.

**Skip MoreLINQ and SuperLinq as matching dependencies.** A diff-shaped full outer join is small, and you want duplicate-key policy, comparer injection, and `LeftOnly` / `RightOnly` / `Both` in your vocabulary, not theirs. MoreLINQ’s download count is real and its join operators are stable, but “last release end of 2024” means you would be betting on a quiescent API, not on ongoing design partnership. SuperLinq is the one I would actually enjoy using if RecDiffy already needed async sequences or a pile of extra operators. One join is not that pile. Smaller adoption also means you inherit their bugs with less battle-testing than MoreLINQ.

**Skip NetDiff, ObjectDiffer, and ObjectsComparer as foundations.** Read them for ideas. Do not make RecDiffy’s correctness depend on packages that can stall. ObjectsComparer is the least bad of the three if you only want a strategy-based equality check inside a sample project.

**Unsure, and I would spike before deciding:** whether current Compare-NET-Objects can host your child-identity rules without you fighting `IgnoreCollectionOrder`; duplicate-key and null-key behavior of SuperLinq `FullOuterJoin` versus MoreLINQ `FullJoin`; whether you need structural equality only or semantic equality (decimal scale, date kinds, bond price conventions); and your TFM, because that gates which SuperLinq surface you could even reference. I would not trust download counts as a quality signal here. MoreLINQ’s millions and Compare-NET-Objects’ millions answer different questions.

#### How I would build it

Split **align** from **compare**. Matching is a relation between two sequences. Diffing is a walk of one pair.

For alignment, key selectors plus an equality comparer cover instrument id, cash type, and similar stable keys. Index the right sequence into a lookup, walk the left, emit matched pairs and left-only rows, then emit right keys you never saw. Duplicates must be visible: a lookup of groups, not a dictionary that last-write-wins. The result type is the diff vocabulary (`Both`, `LeftOnly`, `RightOnly`), not an anonymous LINQ projection.

```csharp
public enum MatchSide { Both, LeftOnly, RightOnly }

public readonly record struct Match<TLeft, TRight>(
    MatchSide Side, TLeft? Left, TRight? Right, object? Key);

public static IReadOnlyList<Match<TLeft, TRight>> FullOuterMatch<TLeft, TRight, TKey>(
    IEnumerable<TLeft> left,
    IEnumerable<TRight> right,
    Func<TLeft, TKey> leftKey,
    Func<TRight, TKey> rightKey,
    IEqualityComparer<TKey>? comparer = null)
    where TKey : notnull
{
    comparer ??= EqualityComparer<TKey>.Default;
    var rightGroups = right.GroupBy(rightKey, comparer)
        .ToDictionary(g => g.Key, g => g.ToList(), comparer);
    var seen = new HashSet<TKey>(comparer);
    var matches = new List<Match<TLeft, TRight>>();

    foreach (var l in left)
    {
        var key = leftKey(l);
        seen.Add(key);
        if (rightGroups.TryGetValue(key, out var group) && group.Count > 0)
        {
            matches.Add(new(MatchSide.Both, l, group[0], key));
            group.RemoveAt(0); // leftover duplicates become RightOnly below
        }
        else
            matches.Add(new(MatchSide.LeftOnly, l, default, key));
    }

    foreach (var (key, group) in rightGroups)
        foreach (var r in group)
            if (!seen.Contains(key) || true)
                matches.Add(new(MatchSide.RightOnly, default, r, key));
    // Filter: emit a RightOnly only for items never consumed.
    return matches;
}
```

That sketch is deliberately incomplete on the consumed-vs-leftover split: the point is that duplicate policy is domain code, not something to inherit accidentally from a join operator. Bond matching that is fuzzy does not belong in this primitive. Score candidates in a separate `IMatcher`, then greedy-assign or Hungarian-assign. The generic core should not know what a bond is.

For the deep walk, cache a plan per `Type`: public properties, compiled getters, child vs value classification. Emit a tree, not strings.

- Path, change kind, left value, right value, children.
- Primitives and strings: `EqualityComparer<T>.Default` or an injected semantic comparer.
- Complex children: recurse.
- Cycles: a set of `(ReferenceEquals left, ReferenceEquals right)` pairs, with a depth cap anyway.
- Collections: if the element type has a key, full-outer-match the elements and diff each pair. If it is ordered and keyless, use an LCS/Myers alignment. If it is unordered and keyless, multiset-compare and refuse to invent a stable identity. That last case is where “unordered collection restrictions” in existing comparers come from, and papering over it produces lying diffs.
- Left-only and right-only matches become added/removed nodes and skip the property walk.

Ignore lists, max depth, and “compare private fields” are configuration on the walker. Domain equivalence is a comparer registry keyed by type or by path (`Price`, `TradeDate`), not a pile of `if` statements in the walker.

#### Where libraries earn their keep

Use a library when the work is edge-case reflection you do not want to own: cycles, indexer traps, `IDictionary` versus `IEnumerable`, attribute ignores, private members, and “what does equality mean for this weird BCL type.” Compare-NET-Objects is the efficient path **if** a spike shows you can map its difference list into your tree without losing child identity, and Ms-PL is acceptable. If the spike fails, reimplementing the walker is cheaper than wrapping a model you will fight forever.

Custom code earns its keep on the public surface and the matching rules: the diff AST, key selection, duplicate-key policy, keyed collection alignment, semantic comparers, and any fuzzy instrument/bond matcher. Those are the product. A 40-line full outer match is also cheaper to own than a package reference, unless SuperLinq is already justified by async or other operators you will actually call.

I would not wrap MoreLINQ “just in case,” and I would not adopt the small lookalikes. Ship a boring matcher and a structured walker; plug Compare-NET-Objects in behind an interface only after the spike says its collection behavior matches how records actually line up.

### Gemini Argon: per-type diff plan cache

_From Gemini Argon's opinion, which flags this as custom code worth building. Quoted verbatim below._

The idea is to cache the comparison plan, not the diff results. RecDiffy.NET inspects each record type once, compiles a strongly typed comparison delegate for it, and reuses that plan for every pair of that type. This avoids walking the object graph by reflection on every comparison.

> Instead of walking object graphs via runtime reflection on every pair, build a cached `DiffPlan<T>` once per type:
>
> 1. **Compiled Expression Tree (or Source Generator) per Type `T`:**
> Inspect `T` once and compile a strongly-typed delegate:
>
> ```csharp
> delegate void RecordDiffDelegate<T>(
>     in T left,
>     in T right,
>     DiffContext context,
>     ref ValueListBuilder<FieldBreak> breaks);
> ```
>
> Using `Expression.PropertyOrField` generates direct IL instructions (`callvirt` / `ldfld`) and passes primitives (`decimal`, `double`, `DateOnly`, `DateTime`, `Guid`, enums) directly to typed `IFieldComparer<TProp>` instances **without boxing a single struct**.

Argon lists it under "Where Custom Code Clearly Earns Its Keep":

> * **Zero-Boxing Value Type Diffing & First-Class Deltas:** Compiling expression trees for `T` eliminates boxing on `decimal`, `DateTime`, and `int`, avoids allocating string paths for every unchanged property, and lets your diff output carry strongly-typed numeric deltas alongside tolerance statuses.

### Kimi K3.1 Pro

_Kimi K3.1 Pro (`moonshotai/kimi-k3.1-pro` via OpenRouter), verbatim (heading levels shifted down to fit this page). The prompt summarized the research findings inline; the model did not read this page._

#### My recommendation

I would make **RecDiffy.NET’s diff model, matching semantics, and collection policies your own**, even if libraries do some of the underlying work. Those are the parts consumers will depend on, and they are also where your requirements differ from a generic comparer or LINQ operator.

| Area | My choice | Reason |
|---|---|---|
| Deep object comparison | **Time-box a serious evaluation of CompareNETObjects**; use it behind an adapter if it fits | It is the only candidate in your list that could plausibly save substantial work on reflection, nested graphs, cycles, dictionaries, and CLR edge cases. I would not make it RecDiffy’s public abstraction or assume it solves semantic collection matching. |
| General full outer join | **SuperLinq**, provided its semantics pass your tests | Active maintenance and sync/async support make it the better greenfield fit. It can handle the generic join operation, but not your complete record-matching policy. |
| MoreLINQ | **Skip for a new core dependency**, mainly to avoid overlapping libraries | Its age or release cadence does not make it bad or abandoned. If an application already uses it, it may still be perfectly reasonable. I just would not carry both it and SuperLinq for essentially the same purpose. |
| NetDiff, ObjectDiffer, ObjectsComparer | **Skip as foundational runtime dependencies** | Possibly useful for ideas, tests, or API comparison, but I would not bet RecDiffy’s core on them solely from what you have found. |

Download counts are weak evidence of semantic fit. They tell you something about adoption, but not whether duplicate keys, unordered collections, difference paths, or async disposal behave as you need.

##### Where I am still unsure

I would want executable spikes before committing to either main dependency.

For **CompareNETObjects**:

- Can you produce **stable, deterministic differences** with useful paths, values, collection identities, and difference kinds, or only a comparison-oriented report that is lossy for your API?
- Can collection behavior be configured **per type or per path**, including nested collections?
- What exactly happens with duplicate elements, reordered complex objects, keyed collections, sets, and heterogeneous runtime types?
- Can you replace or intercept its collection handling? If not, post-processing its output to repair unordered-collection behavior is likely to become unpleasant.
- What are its allocations and throughput on wide records, deep graphs, and large collections?
- Does it meet your target-framework, trimming/AOT, concurrency, and getter-exception requirements?
- The MS-PL is not an automatic reason to reject it, but it deserves a deliberate license, notice, and compatibility review rather than being treated as interchangeable with MIT.

For **SuperLinq**:

- Duplicate-key behavior: error, one-to-one pairing, or SQL-like multiple combinations?
- Null/missing keys, custom comparers, deterministic output order, deferred execution, and repeated enumeration.
- Async cancellation, disposal, buffering, and whether the whole right side is materialized.
- Whether its result shape maps cleanly to your `Matched`, `LeftOnly`, and `RightOnly` model without becoming part of your public API.

Those details matter more than the operator’s name.

---

#### How I would design it from scratch

The central design decision would be:

> **Matching determines which two records represent the same logical item. Diffing explains how their values differ.**

Do not hide matching inside an equality comparer. An equality comparer returns a Boolean; a useful matcher also needs key policies, duplicate handling, ambiguity diagnostics, and sometimes scores.

##### 1. Define your own result model

At minimum, I would want concepts equivalent to:

- `Matched(left, right, matchMetadata)`
- `LeftOnly(left)`
- `RightOnly(right)`
- Optionally `Ambiguous` or duplicate-key diagnostics
- Differences with a stable path, kind, left/right values or summaries, and possibly left/right collection paths

Useful difference kinds include changed value, added item, removed item, changed runtime type, and optionally moved item. Avoid encoding “left-only means added” without defining which side is baseline; that becomes confusing quickly.

Paths should remain useful after collection matching. An index-only path is fragile when an insertion shifts every subsequent item. A keyed path can be much more meaningful, though both paths may be worth retaining.

##### 2. Build the deep walker around explicit policies

A basic recursive comparer would handle, in order:

1. Both null, one null, or reference-identical values.
2. A custom comparer for that type or member.
3. Scalar/value semantics.
4. Runtime-type compatibility.
5. Collection or dictionary semantics.
6. Reflected members and recursion.

Important details:

- **Cycle detection must use visited left/right object pairs**, with reference identity, not merely a set of objects already visited. Mark the pair before descending.
- Decide whether shared-reference topology itself matters. Pair-based cycle detection terminates recursion; it does not necessarily mean that aliasing must be identical in both graphs.
- Cache reflection metadata. Start with reflection and compiled accessors only where profiling justifies them; source generation can come later if needed.
- Define treatment of fields versus properties, non-public members, indexers, calculated properties, getter exceptions, and polymorphism.
- Support depth/difference/count limits so hostile or enormous graphs cannot produce unbounded work or output.
- Do not rely on C# record equality as deep collection equality. Compiler-generated record equality still commonly reaches reference equality for nested lists and arrays.

Custom comparers are important for floating-point tolerances, dates, normalized strings, and domain values. Be careful: tolerance-based “equality” may not be transitive and therefore cannot safely be treated like normal hash-set equality.

##### 3. Make collection semantics explicit

There is no single sensible meaning of “unordered collection diff.”

I would support separate strategies such as:

- **Ordered/index-based:** compare corresponding positions. Simple and predictable, but an insertion at the front can look like many changes.
- **Ordered sequence diff:** optionally use LCS/Myers-style alignment when insertion/deletion-oriented output matters.
- **Keyed unordered:** match elements by a supplied key, then recursively compare matched elements. This is likely the most valuable strategy for record diffing.
- **Set or multiset:** appropriate for values with well-defined equality and hashing.
- **Arbitrary unkeyed unordered objects:** explicitly advanced and potentially expensive.

That last case is the hard one. If deep equality is the only available relationship, you may need pairwise candidate comparisons and bipartite matching. Duplicate but non-identical elements can make the result ambiguous. If elements have scores or costs, it becomes an assignment problem rather than something sorting can reliably solve. This is a good reason not to promise universal unordered comparison in version 1.

Dictionaries are easier conceptually: match by dictionary key, report missing keys, and recursively compare values.

##### 4. Implement exact-key matching separately

For ordinary exact-key matching, build groups or buckets for one side, traverse the other, emit matches and left-only records, then emit unmatched right-side records. Expected complexity is roughly \(O(n+m)\), apart from key calculation and comparison.

Define policies for:

- Key normalization and the equality comparer, including string culture/case behavior.
- Null or missing keys.
- Required key uniqueness versus duplicates.
- Duplicate handling: reject, pair deterministically within each key, apply secondary rules, or deliberately produce multiple combinations.
- Deterministic output ordering.
- Cancellation and enumeration/disposal for async inputs.

For one-to-one matching, duplicate keys should not silently result in arbitrary pairings.

Fuzzy or fallback matching should be another layer: candidate generation, scoring, thresholds, one-to-one assignment, and ambiguity reporting. Bond identifier precedence, instrument normalization, or cash-type rules would then be profiles built from these general mechanisms—not special cases in RecDiffy’s core.

---

#### Where libraries are efficient, and where custom code pays off

**CompareNETObjects can save the most effort** in the ordinary object-graph machinery: member traversal, cycles, common CLR types, configuration, and many edge cases. If its difference model and extensibility map cleanly onto yours, using it is much more efficient than recreating all of that. If nested collection semantics cannot be intercepted cleanly, however, I would stop adapting it and write the walker.

**SuperLinq is efficient for a generic, tested join operator**, especially if you also benefit from async support. But if RecDiffy needs only one synchronous, unique-key join, a small custom implementation plus thorough tests may carry less total complexity than a dependency. Your keyed collection matcher will need custom semantics anyway.

**Custom code earns its keep in:**

- The stable public diff and match result models.
- Collection and duplicate-key policies.
- Deterministic paths and ordering.
- Matching diagnostics and ambiguity handling.
- Domain-extensible key selectors and value comparers.
- Resource limits and performance behavior.
- Unordered/keyed collection diffing, which is central to your value proposition.

My likely starting architecture would therefore be: **your own core model and matcher, SuperLinq for generic joins where it fits, and a time-boxed CompareNETObjects adapter for deep comparison**. Keep both dependencies out of public signatures. If CompareNETObjects handles your supported graph cases without lossy translation, retain it and spend your effort on matching and collection semantics; otherwise, replacing it with a focused custom walker is justified.

Before deciding, I would test cycles and shared references, duplicate and null keys, insertion at the beginning of ordered collections, reordered complex elements, duplicate deep-equal elements, floating-point tolerances, derived runtime types, and async cancellation/disposal—then benchmark the scenarios RecDiffy actually claims to support.

### DeepSeek V4 Pro

_DeepSeek V4 Pro (`deepseek/deepseek-v4-pro` via OpenRouter), verbatim (heading levels shifted down to fit this page). The prompt summarized the research findings inline; the model did not read this page._

This is a well-scoped problem. Let me work through it systematically.

---

#### Library Selection: What I'd Pick, Skip, and Question

##### Full Outer Join Matching: **SuperLinq** — Pick

The reasoning is straightforward. `FullOuterJoin` with custom key selectors and result projectors gives you exact control over match/mismatch semantics. 277k downloads is healthy for a specialized library, and active maintenance matters more than raw download count when you're building something that needs to evolve.

The alternative — writing custom `ILookup`-based matching code — is tedious and error-prone, especially around `IEqualityComparer` handling. SuperLinq has already solved this.

**What I'd still verify:**
- Whether its `FullOuterJoin` handles duplicate keys the way you expect (most implementations throw or pick first — you may want "match and consume" semantics for bond matching where quantity matters)
- Performance on large datasets (LINQ-to-objects join algorithms can degrade badly without index awareness)

---

##### Deep Object Comparison: **CompareNETObjects** — Pick, with Guardrails

79.8M downloads is institutional trust. It handles cycles, collections, nested objects, and provides granular configuration (ignoring fields, custom comparers per type, etc.). For a general-purpose diffing library, you *need* that configurability.

The unordered-collection restriction is the known pain point. Many financial objects contain unordered collections (e.g., a bond's cash flows conceptually form a set, not a list). You'll need to wrap or extend CompareNETObjects for that case.

**What I'd skip:** NetDiff, ObjectDiffer, ObjectsComparer — not because they're bad, but because building a library that others will depend on means you need a dependency that won't disappear or stagnate. These are too small to bet on.

**What I'm unsure about:** The MS-PL license for CompareNETObjects. It's OSI-approved and permissive, but it has a weak copyleft clause (modifications distributed in source form must retain the original license). This is fine for most use cases, but if you ever want to re-license RecDiffy.NET or merge it into a proprietary core, you'll need clean-room separation. If that's a concern, you may want to consider wrapping CompareNETObjects behind an abstraction so you can swap it out later.

---

#### Deep Diffing from Scratch: How I'd Approach It

If I were building a general-purpose diffing engine without CompareNETObjects:

##### Phase 1: Object Graph Walking

1. **Identity tracking** — Maintain a `Dictionary<object, int>` (reference-equality) to detect cycles. Before recursing into a reference-type property, check if it's been visited. If yes, record it as a cycle reference diff node and skip further descent.

2. **Property enumeration** — Use reflection (cached) or source-generated metadata to walk public properties, respecting `[DiffIgnore]` attributes and custom member policies.

3. **Diff node structure** — Instead of one big result, build a tree:
   ```
   DiffNode
     Path: string
     LeftValue, RightValue
     DiffType: Equal | Modified | Added | Removed | TypeMismatch
     Children: DiffNode[] (for nested objects)
     IsCycleReference: bool
   ```

##### Phase 2: Collection Diffing

This is the hardest part. Three strategies:

**For ordered collections (lists, arrays by position):** Simple index-based comparison. No ambiguity.

**For unordered collections with unique keys:** Build `ILookup` on both sides using a key selector (either type-level convention like `[Key]` attribute or explicit config). Match by key, then diff matched pairs element-wise. Unmatched keys are additions/removals.

**For unordered collections without unique keys (e.g., `List<decimal>` cash amounts):** This is the match/no-match assignment problem. Greedy matching (iterate left, find best match in right, consume it) is fast but order-dependent. Hungarian algorithm gives optimal pairing but is expensive. For financial data, I'd default to greedy with configurable tolerance (e.g., match cash flows within 0.005) and let users opt into optimal matching when precision matters.

##### Phase 3: Type Handling

Special-case common types:
- `DateTime`/`DateTimeOffset` with configurable precision tolerance
- Floating-point types with epsilon comparison
- `decimal` with configurable scale matching
- `string` with optional case-insensitivity and whitespace trimming

This is table-stakes for financial diffing.

---

#### Where Libraries Earn Their Keep

**SuperLinq for joining:** No question. `FullOuterJoin` with async support is already tested and optimized. Writing your own join that handles null keys, duplicate detection, and custom equality is reinventing a solved problem badly.

**CompareNETObjects for graph traversal:** Cycle detection, reflection caching, and the configuration API are thousands of lines of code you don't need to write. The MPL concern is real but manageable with an abstraction layer.

---

#### Where Custom Code Still Earns Its Keep

**Unordered collection matching with configurable matching strategies:** CompareNETObjects can't do this well. You need heuristic matching (greedy vs. Hungarian), fuzzy key matching (e.g., match bonds by ISIN, then by maturity date, then by coupon rate in a fallback chain), and partial-quantity matching for positions. This is domain logic that no general-purpose library will handle.

**Result presentation:** Libraries give you boolean "equal/not equal" or flat lists of differences. Financial users want things like:
- "This bond position changed quantity from 1000 to 1500 (net +500)"
- "These three cash flows on 2025-06-15 were missing from the right side"
- "Instrument XYZ matched by ISIN but coupon rates differ: 3.5% vs 4.0%"

That semantic layer is your value-add.

**Performance-optimized bulk comparison:** When diffing thousands of positions, you don't want to walk the full object graph for each one. You want shortcut equality checks (hash-based pre-filtering), batched key lookups, and parallel processing. Libraries won't do that composably — you need orchestration code.

---

#### My Recommendation

Depend on **SuperLinq** for join operations and **CompareNETObjects** as a default deep-comparison engine behind an `IDeepComparer` interface.

Write custom code for:
1. Unordered collection matching with configurable strategies
2. Financial-type-aware comparison (decimal precision, date tolerance)
3. The high-level semantic diff representation
4. Batch comparison orchestration

That way, if CompareNETObjects' license or unordered-collection limitation becomes a problem, you swap the implementation behind `IDeepComparer` — the rest of your library's value is in code you own and control.

### Mistral Large 4

_Mistral Large 4 (`mistralai/mistral-large-4-0` via OpenRouter), verbatim (heading levels shifted down to fit this page). The prompt summarized the research findings inline; the model did not read this page._

#### RecDiffy.NET: library picks, skips, and where custom code wins

##### Verdict on the researched libraries

| Library | Verdict | Why |
|---|---|---|
| **CompareNETObjects** | **Use, but as a leaf comparer — not as your diff engine** | Solid cycle-safe deep comparison, MS-PL is fine as a *dependency* (you just can't relicense their source into your repo). But its output is a flat "comparison report," not a diff tree you can patch/serialize, and critically: **it pairs collection elements by position, not by key**. Move one bond in a list and it reports spurious changes. For record diffing, keyed pairing is the whole point. |
| **SuperLinq** | **Optional fast path for exact-match full outer join** | `FullOuterJoin` is convenient, but it's Lookup-based, so **duplicate keys produce cross-product matches**, and there's no scoring/tolerance. For bond matching, matching is almost never pure equality — so you'll likely write your own join anyway. |
| **MoreLINQ** | **Skip for this purpose** | No full outer join; its value is utilities (Batch, Zip, ExceptBy). Its 132.6M downloads are mostly transitive — download count is not a health signal here. |
| **NetDiff / ObjectDiffer / ObjectsComparer** | **Skip** | Agreed — too small to bet a library on. |

##### What I'm unsure about (verify in a spike, don't assume)

- **CompareNETObjects + records**: whether it honors a record's `Equals`/`GetHashCode` or always reflects over members (init-only positional properties are reflectable, but behavior with value-equality semantics needs testing). Also whether it short-circuits equal subtrees or always walks deep — matters for performance.
- **Its collection semantics**: exactly how "unordered" comparison pairs elements, and what `MaxDifferences` defaults to (truncation would silently hide diffs).
- **Performance at your scale**: it's reflection-heavy; benchmark on a realistic graph (10k records, nested collections, a deliberate cycle) before committing.
- **SuperLinq duplicate-key behavior** — confirm it's Lookup-based and multiplies matches; you want error-or-queue semantics instead.
- **MS-PL implications** if RecDiffy isn't OSI-licensed — referencing is fine, embedding isn't.
- **SuperLinq's async extensions** — likely thin `Task.Run` wrappers; measure before depending on them.

##### How I'd build it from scratch

The architecture is really three composed pieces:

**1. Matcher (this is your moat).** Two-phase: candidate generation via indexes — exact keys first (ISIN > CUSIP > internal ID), then blocking keys (normalized name + currency + maturity bucket) to avoid O(n²) — followed by pairwise scoring with weighted fields (string similarity like Jaro-Winkler/Levenshtein, numeric tolerance, date precision) against a threshold. Ambiguous pairs go to a review queue. Output must include **per-field match contributions** so results are explainable/auditable — finance users will ask "why did these match?" No library gives you this.

**2. Differ (deep object diff).** A recursive walker over the graph with:
- Reference-equality cycle detection (cycles are the hard part to get right by hand — this is the one place CompareNETObjects genuinely saves you effort).
- Per-type cached compiled accessors (expression trees, not `PropertyInfo.GetValue` per call).
- A path model (`Bond.MaturityDate`), node types: Unchanged / Changed(old→new) / Added / Removed.
- Pluggable comparers per member: decimal epsilon, DateTime truncation/kind, string normalization (trim, case).
- **Keyed collection diffing**: pair items by a key selector, recurse into matched pairs, report added/removed; fall back to positional only when no key exists. Handle dictionaries (by key), sets, ordered-vs-unordered semantics as a config switch.

**3. Outer join as composition.** The full outer join of two record sets *is* the match result: left-only = deleted, right-only = added, matched pairs → run the differ per pair → changed/unchanged. From scratch the join itself is ~15 lines:

```csharp
var rightByKey = right.ToLookup(keySelector);
var leftByKey = left.ToLookup(keySelector);
foreach (var key in leftByKey.Select(g => g.Key).Union(rightByKey.Select(g => g.Key)))
    // match, or flag duplicates explicitly
```

The join is trivial; the **matcher semantics** (tolerance, duplicates, merge function) are where all the value is.

##### Libraries vs. custom: the split

**Lean on libraries where:**
- Cycle-safe deep equality over *arbitrary* POCO graphs — use CompareNETObjects' `CompareLogic` as the **leaf/complex-node comparer** (e.g., with a max-depth cap) inside your own walker. You own traversal, paths, and output shape; it owns the nasty reflection/cycle edge cases. Hybrid, not wholesale.
- The plain exact-match outer join — SuperLinq's `FullOuterJoin` is cheap insurance for the default code path, saving you subtle bugs in null-defaulting. But expose your own join API so keyed/tolerant matching can replace it.

**Custom code earns its keep where:**
- **Keyed collection diffing** — CompareNETObjects can't do this; positional pairing is wrong for record lists.
- **Matching/scoring/explainability** — nothing off the shelf does bond or cash-type matching.
- **The diff-tree model and its serialization** — your public API *is* the product; a comparison report doesn't fit.
- **Performance** — compiled accessors, hash-based blocking, `Parallel`/channel-based processing of independent pair diffs, streaming overloads for huge inputs.
- **Duplicate-key policy, tolerance config, and the composition of match → diff → classify** — that's the RecDiffy domain model, and no library will ever ship it.

##### Suggested stack & spike plan

Depend on **CompareNETObjects** (as leaf comparer, wrapped) and optionally **SuperLinq** (exact-join fast path). Skip MoreLINQ and the small lookalikes. Then run three spikes before committing: (1) CompareNETObjects on a 10k-record graph with a cycle and nested collections — check output shape, record/`Equals` behavior, and speed; (2) duplicate-key semantics of SuperLinq's `FullOuterJoin` vs. your 15-line join; (3) a prototype keyed collection diff to confirm positional pairing would indeed produce false diffs on reordered record lists.

One framing note: since RecDiffy is general-purpose, position the match step as *configurable key selectors + comparer pipeline*, with "exact equality join" as just the degenerate case — that keeps SuperLinq in the picture only as an implementation detail of that degenerate case, not as part of your public contract.

### Llama 4 Maverick

_Llama 4 Maverick (`meta-llama/llama-4-maverick` via OpenRouter), verbatim (heading levels shifted down to fit this page). The prompt summarized the research findings inline; the model did not read this page._

To build RecDiffy.NET, a robust .NET library for record diffing that can handle various comparison and matching tasks, it's crucial to assess existing libraries to avoid redundant development and leverage proven functionalities. The libraries under consideration are SuperLinq, MoreLINQ, CompareNETObjects, NetDiff, ObjectDiffer, and ObjectsComparer. Here's a breakdown of the thought process for selecting the right libraries and deciding where custom implementation is more beneficial.

#### Library Assessment

1. **SuperLinq**:
   - **Downloads**: ~277k
   - **Maintenance**: Actively maintained
   - **Features**: Offers FullOuterJoin and async support
   - **Verdict**: SuperLinq is a good choice for its FullOuterJoin capability and active maintenance. Its relatively lower download count compared to MoreLINQ doesn't necessarily indicate lower quality or less popularity; it might just be less known or used in different contexts.

2. **MoreLINQ**:
   - **Downloads**: ~132.6M
   - **Last Release**: End of 2024
   - **Features**: Extends LINQ with numerous functionalities
   - **Verdict**: MoreLINQ is a highly downloaded and recently maintained library. Its extensive feature set is valuable. Although it's not explicitly mentioned that it has FullOuterJoin, its comprehensive nature makes it worth investigating further for matching functionalities.

3. **CompareNETObjects**:
   - **Downloads**: ~79.8M
   - **License**: Microsoft Public License
   - **Features**: Deep object-graph comparison, including cycles and collections, but with unordered-collection restrictions
   - **Verdict**: CompareNETObjects is a strong candidate for deep object comparison. Its high download count and permissive license are positives. However, its limitation with unordered collections is a consideration.

4. **NetDiff, ObjectDiffer, ObjectsComparer**:
   - These libraries are smaller and might not offer the breadth of features or the reliability (due to their smaller user base and potentially less rigorous testing) that the other libraries provide.

#### Selection and Implementation Thoughts

- **For Deep Object and Collection Comparison**: CompareNETObjects is a strong candidate due to its deep comparison capabilities and high download count, indicating its reliability and popularity. However, its unordered-collection restriction is a drawback. If this limitation is critical for RecDiffy.NET's use cases, custom implementation or enhancement of CompareNETObjects might be necessary.

- **For Full Outer Join Matching**: SuperLinq is a suitable choice due to its FullOuterJoin feature and active maintenance. If MoreLINQ provides a similar or better functionality, it could also be considered.

- **Libraries to Skip**: NetDiff, ObjectDiffer, and ObjectsComparer are likely too small and less reliable for a foundational library like RecDiffy.NET, given their smaller user base and potentially limited feature set and testing.

- **Uncertainty**: The decision hinges on whether MoreLINQ provides FullOuterJoin or a comparable matching functionality. If it does, it could be a viable alternative or complement to SuperLinq.

#### Implementing Deep Diffing and Matching from Scratch

Implementing deep diffing involves:
1. **Recursive Comparison**: Traverse object graphs, comparing properties and handling cycles.
2. **Collection Handling**: Decide on ordered vs. unordered collection comparison strategies.
3. **Type Handling**: Manage different types, including custom objects, primitives, and collections.

Matching, such as full outer join, involves:
1. **Key Identification**: Determine the keys or properties to match on.
2. **Join Implementation**: Implement the logic for full outer join, which includes identifying matched, left-unmatched, and right-unmatched records.

#### Efficiency Path

Leaning on existing libraries is more efficient for:
- **Full Outer Join and other LINQ extensions**: Using SuperLinq or MoreLINQ can save development time and leverage tested, maintained code.
- **Deep Object Comparison**: CompareNETObjects can be a good starting point, with potential custom enhancements for unordered collections or specific comparison logic.

Custom code is more appropriate for:
- **Specific Comparison Logic**: If RecDiffy.NET requires unique comparison rules or handling for certain types or structures not covered by existing libraries.
- **Overcoming Library Limitations**: For example, if CompareNETObjects' unordered collection restriction is a significant limitation, custom implementation or contributing to CompareNETObjects to lift this restriction could be considered.

In conclusion, leveraging libraries like SuperLinq or MoreLINQ for matching functionalities and CompareNETObjects for deep object comparison can be efficient. However, a thorough review of their features against RecDiffy.NET's requirements is necessary. Custom implementation will likely be needed to address specific or unique requirements not met by these libraries.

### Phi-4

_Phi-4 (`microsoft/phi-4` via OpenRouter), verbatim (heading levels shifted down to fit this page). The prompt summarized the research findings inline; the model did not read this page._

When deciding on which libraries to incorporate into RecDiffy.NET, it’s important to align the library capabilities with your project's core requirements: deep object and collection comparison and full outer join matching. Let’s break down the options and your needs:

#### Evaluation of Existing Libraries

1. **SuperLinq**
   - **Strengths**: Actively maintained, with ~277k downloads, supports FullOuterJoin, and asynchronous operations. 
   - **Weaknesses**: Seems primarily focused on LINQ extensions and not specialized in deep object comparison.
   - **Use Case Fit**: Great for implementing full outer join functionalities. However, it falls short for deep object comparisons.

2. **MoreLINQ**
   - **Strengths**: Extensive repository of LINQ extensions (~132.6M downloads).
   - **Weaknesses**: Last release was more than three years ago, possibly leading to outdated features or bugs unfixed in recent .NET updates.
   - **Use Case Fit**: While it might offer some useful LINQ-related functions, the dated release combined with your need for active maintenance encourages caution.

3. **CompareNETObjects**
   - **Strengths**: Highly popular with ~79.8M downloads, supports deep object-graph comparisons, including cycles and collections, with async capabilities, and is licensed under the permissive Microsoft Public License.
   - **Weaknesses**: The main drawback is its handling of unordered collections, which may require additional logic to address your specific needs.
   - **Use Case Fit**: This library aligns closely with deep object and collection comparison needs. However, its restriction on unordered collections might necessitate custom extension or workaround logic.

4. **Small Libraries (NetDiff, ObjectDiffer, ObjectsComparer)**
   - **Strengths**: Niche solutions potentially suited for very specific tasks.
   - **Weaknesses**: Limited community support, user base, and features.
   - **Use Case Fit**: These libraries seem too immature for relying as a significant foundation given your project's scope and requirements.

#### Decision on Library Selection

- **Deep Object and Collection Comparison**: 
  - **Primary Choice**: Use **CompareNETObjects** for its robust deep object-graph comparison capabilities. Work around its unordered collection limitation with custom logic, if necessary (e.g., implementing custom comparers that leverage sorted collections during preprocessing).
  - **Secondary Choice**: Investigate whether bespoke solutions can fully compensate CompareNETObjects' limitations sufficing your needs.

- **Full Outer Join Functionality**:
  - **Primary Choice**: Adopt **SuperLinq** for its clear, modern abstraction of FullOuterJoin, especially since it’s actively maintained and supports asynchronous operations, making it well-suited for modern .NET development workflows.

#### Implementing From Scratch

When considering whether to implement functionality from scratch, you must assess complexity, project timelines, and resource allocation:

1. **Full Outer Join**:
   - Implementing From Scratch: If integration with LINQ is paramount, reimplementing a full outer join algorithm as a method extension could be considered. However, this would involve considerable time and effort investing in a niche use case.
   - Library Advantage: Leveraging **SuperLinq** saves development time, ensures flexibility with async operations, and allows you to focus on more project-specific features.

2. **Deep Diffing**:
   - Implementing From Scratch: Devising a custom tool would allow you to perfectly tailor comparison processes to include unordered collections or other specific use case needs but will demand deep understanding and handling of edge cases, cycles, nested structures, and performance fine-tuning.
   - Library Advantage: **CompareNETObjects** offers a pre-built, tested foundation for deep comparisons, allowing you to focus on unique adaptations rather than reinventing existing stable logic.

#### Conclusion

Balancing between leveraging existing libraries and custom development, your project would benefit significantly from using **CompareNETObjects** for deep comparison and **SuperLinq** for full outer join capabilities, while custom code should be reserved for addressing specific use cases, such as handling unordered collections or optimizing comparison logic for your application's particularities. This approach maximizes efficiency and reliability, without overcommitting resources to duplicating well-established solutions.

### Other models

_To be added._
