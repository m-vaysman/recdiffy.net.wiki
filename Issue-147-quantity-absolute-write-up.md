# `quantity.absolute` (#147): what happened

*A write-up by Claude (Claude Code), 2026-11-07. It covers issue [#147](https://github.com/m-vaysman/recdiffy.net/issues/147) and the fix that was chosen.*

## Summary

- **The bug was found and proved correctly.** The trading pack's `quantity.absolute` rule writes a null quantity when the raw value is an `int` or `long`. It reports no diagnostic, so the row stays `Valid` and nothing says why it fails to match.
- **My proposed fix was in the wrong place.** I proposed editing the shipped rule class. The architecture already has a place for this kind of fix. Rules are wired by name in a registry, so a new class can take over the old one's name with a one-line registration change. The shipped class doesn't need to be edited.
- **You saw that, and I didn't.** The fix moved to the registration only after you pushed back three times.

## 1. What I got right: finding and proving the bug

- **Found it on real data.** I read fixture-v1 straight from its Excel workbook through `RecDiffy.IO` (#141), and it satisfied only 267 of 310 expected cases. Every failing left row had an empty `Quantity`, was `Valid`, and had no diagnostic.
- **Traced it to exact lines.**
  - Sylvan's Excel reader returns whole numbers as `Int32`.
  - The core passes `int` and `long` through to rules unchanged (`RecordSources.cs:191`).
  - The rule's switch handles only `decimal` and text (`QuantityAbsoluteRule.cs`, lines 10–19). An `int` falls through to `_ => (decimal?)null`, and the rule writes a null with no diagnostic.
- **Proved it with a failing test.** `QuantityAbsoluteRawTypeTests` feeds -100 as an `int` and as a `long` through `FromDataReader`. It expects 100 and gets 0 (null) both times. The test is committed with `Skip` on #141's branch.
- **Found the same failure for bad text.** `abc` gives a null with no diagnostic from `quantity.absolute`. The sibling rule `decimal.parse` reports `DecimalParse` and marks the row `Invalid`.
- **Explained why the Argon sniff (#116) missed it.** No path in the repo delivered an integer to this rule. The bug sits between two components. And it fails silently.
- **Sized the blast radius.** No API, profile format or hash change. Integers now get a value. Unreadable text becomes `Invalid`, which is a visible change to reports.

Two missteps along the way, for the record:

- I first said a fix in the core was "the root fix". I corrected that: the root defect is the rule itself.
- #141 widens Excel `Int32` values to `double` inside `RecDiffy.IO`, so the fixture passes 310 of 310. That workaround hides the bug for Excel input. I flagged the bug (🔴, plus the failing test) instead of letting the workaround cover it, but the workaround is still in #141.

## 2. What I missed: the registration

The rule is wired up here, in `TradingRulePack.cs` at line 15:

```csharp
.Register("quantity.absolute", RulePhase.Derive, ["from", "to"],
    (call, _, _) => new QuantityAbsoluteRule(call.Strings["from"], call.Strings["to"]))
```

That line is the seam. It maps a rule name to a class, and profiles refer to the name, not the class. So a working class can take over the name in one line:

- the new class goes in a new file;
- the registration points `quantity.absolute` at it;
- the old class stays as it is, apart from an `[Obsolete]` attribute and a comment;
- every existing profile gets the fix with no edits, and no profile hash changes.

What I proposed instead, in order:

1. Edit the switch in `QuantityAbsolute`, which is shipped code.
2. Make `DecimalParsing`'s private reader shared, a second edit to shipped code.
3. A functional reader (`raw.CanBeNumber().Convert(value, missing, failed)`). The design is sound, but I still planned to apply it by editing the shipped classes.

You pointed at the registration line and asked, "is it a bug if this is the architecture?" I answered the question as asked: the registration isn't the *cause* of the bug. That was true, and it missed the point. I wrote that the line "only wires `from` and `to`". That is exactly why it's the right place for the fix.

The reply posted on the issue just before mine had the same blind spot. It offered two options: keep the rule as the quantity reader by editing it, or redesign every profile.

You got there with: *"why can't we write another rule and stick it in the registration? one that works. i really don't like making changes to code that's in main."*

## 3. Why I missed it

- **I fixed the code where the bug was.** The defect is on one line of a switch, so I kept the fix on that line. I reasoned outward from the bug instead of inward from the architecture.
- **I applied one line of a rule literally.** The extend-not-edit skill says both of these:
  - "A bug in a type that is already on main is CHANGE of that type."
  - Prefer "a new implementation of an existing interface" plus a composition change.

  I acted on the first line without checking whether the second applied. It did.
- **I anchored on my first answer.** Each reply refined the original fix: a better reader, a functional shape, a blast-radius table. None asked whether the fix belonged somewhere else.
- **The intent isn't written down in the repo.** The code shows *how* the registry works. Nothing says *why* it exists, or that you'd rather swap a rule than edit it. dev has no `AGENTS.md`, `CLAUDE.md` or architecture note.

## 4. Where human involvement still matters, and why

| Step | Who did it here | Why |
|---|---|---|
| Notice the symptom (267 of 310) | AI | Mechanical: run, compare, count |
| Trace it to exact lines and prove it with a test | AI | Reading code and writing tests is an AI strength |
| Size the blast radius | AI | Same |
| Decide where the fix goes | **You** | Needs the design intent and your priorities, and neither is in the code |
| Accept the costs: dead code, two copies of the reader | **You** | A policy trade-off, not a correctness question |
| Keep pushing until the framing changed | **You** | I answered each question correctly but stayed inside my first framing |

Why those steps needed you:

- **Intent isn't in the code.** The registry shows the mechanics. "Shipped code is closed; swap implementations at the registration" is a value you hold. An AI reads the mechanics and guesses the intent, and it can guess wrong.
- **Trade-offs need an owner.** I was aiming for one shared reader with no duplication. You were aiming to leave shipped code alone. Both are reasonable. Choosing between them is your call, and you answer to users for the result.
- **More AI doesn't fix a shared blind spot.** Two replies on the same issue missed the same seam. A second AI reviewing the first can repeat the gap. Someone who holds the design in their head is what breaks it.
- **Persistence.** The answer came on your third pushback. A reviewer who accepted the first well-argued answer would have shipped an edit to `main`.

## 5. What changes now

- **Done: saved to memory.** For a bug in a shipped rule: write a new class, re-point the registration, and mark the old class `[Obsolete]`.
- **Done, waiting for your upload: the extend-not-edit skill.**
  - It has a new **REPLACE AND REPOINT** section, written for any project, not just this one.
  - The line that caused the miss now says: a bug in a shipped type is fixed by replacing it at its registration, and is a CHANGE only when no seam exists.
  - The skill lives on claude.ai, so the update takes effect once it's uploaded there.
- **In review: [#149](https://github.com/m-vaysman/recdiffy.net/pull/149).** It adds an `AGENTS.md` at the repo root, which Cursor, Copilot and Codex read. The file maps where each kind of change goes and contains both skills, extend-not-edit (with Replace and repoint) and functional C#. A one-line `CLAUDE.md` imports it, so Claude follows the same file.
- **Suggested on #147, not done:**
  - Add a CI check that fails a PR that edits a file already on `main`, unless the PR body names that file on a `CHANGE:` line. This is the only one of the three that actually forces it.
- **Not started: the #147 fix itself.** It needs:
  - a new rule class and the shared reader;
  - the one-line registration change;
  - the old class deprecated;
  - new test files.

## Evidence

- Issue: [#147](https://github.com/m-vaysman/recdiffy.net/issues/147)
- Your pushback:
  - [is it a bug if this is the architecture?](https://github.com/m-vaysman/recdiffy.net/issues/147)
  - [why can't we write another rule](https://github.com/m-vaysman/recdiffy.net/issues/147#issuecomment-6700005216)
  - [deprecate the old one; how to make AI follow the architecture](https://github.com/m-vaysman/recdiffy.net/issues/147#issuecomment-6700066587)
- My replies:
  - [both a bug and an architecture gap](https://github.com/m-vaysman/recdiffy.net/issues/147#issuecomment-6699982681)
  - [the new rule plus the registration](https://github.com/m-vaysman/recdiffy.net/issues/147#issuecomment-6700021944)
  - [deprecation, tests, enforcement](https://github.com/m-vaysman/recdiffy.net/issues/147#issuecomment-6700088827)
- Code on `dev` at `bf75514`:
  - [QuantityAbsoluteRule.cs, lines 10–19](https://github.com/m-vaysman/recdiffy.net/blob/bf75514916c6ab41f553206ca48b04477cf203a7/RecDiffy.NET/src/RecDiffy.RulePacks.Trading/QuantityAbsoluteRule.cs#L10-L19)
  - [TradingRulePack.cs, line 15](https://github.com/m-vaysman/recdiffy.net/blob/bf75514916c6ab41f553206ca48b04477cf203a7/RecDiffy.NET/src/RecDiffy.RulePacks.Trading/TradingRulePack.cs#L15)
  - [RecordSources.cs, line 191](https://github.com/m-vaysman/recdiffy.net/blob/bf75514916c6ab41f553206ca48b04477cf203a7/RecDiffy.NET/src/RecDiffy/Intake/RecordSources.cs#L191)
  - [RuleRegistry.cs, line 40](https://github.com/m-vaysman/recdiffy.net/blob/bf75514916c6ab41f553206ca48b04477cf203a7/RecDiffy.NET/src/RecDiffy/RuleRegistry.cs#L40)
