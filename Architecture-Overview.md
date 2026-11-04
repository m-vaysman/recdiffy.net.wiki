# Architecture Overview

RecDiffy.NET is a general-purpose reconciliation and diffing library for .NET. It is not tied to any one domain. You describe the records you want to compare, and the library matches the two sides and reports the differences.

Bond trade matching is one use case among many. The same engine works for any data that has to be reconciled between two sources.

## Design principles

- **General purpose.** No business domain is built into the core.
- **Dynamic definition.** Matching is defined at runtime, not hardcoded.
- **Two sides, unbalanced.** Records on the left are matched against records on the right. The two sets don't have to be the same size. Anything left unmatched is reported as a break.

## High-level architecture

```mermaid
flowchart TD
    A[Left records] --> D[Dynamic definition layer]
    B[Right records] --> D
    D --> I[Instrument matching]
    D --> C[Cache-type matching]
    I --> R[Results: matches and breaks]
    C --> R
```

### Dynamic definition layer

This is where a user defines what to match and how, for any kind of record. Every definition rolls into one of the two matching paths below, so the same library can be used for anything.

### Instrument matching

Matches records by instrument identifier.

### Cache-type matching

The second matching path that dynamic definitions roll into.

### Results

Every record ends up either matched with a record on the other side or reported as a break.

## Packaging and deployment

| Deliverable | Contents |
|---|---|
| NuGet package | The DLL only |
| REST API | Deployed separately |
| MCP server | Deployed separately, so AI tools can call the library |

The NuGet package ships only the DLL. The REST API and the MCP server are not included in it; they are separate deployments.
