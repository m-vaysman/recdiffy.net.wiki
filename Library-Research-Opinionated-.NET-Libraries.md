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

### Other models

_To be added._
