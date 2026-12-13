# Brainstorm

**Proposals for consideration, with no assignment or commitment implied.**
Current responsibilities are in [roles.md](roles.md), active work is on
[the board](board.md), and adopted requirements are in [policy.md](policy.md)
and [laws.md](laws.md). The [maintenance instructions](#how-to-maintain-this-page)
explain the item format and when an idea leaves this page.

X1 (internal offices) and X4 (comparing research agendas) were removed on
2026-12-05 after months deferred; ynoia now compares the projects X4 named.
Their text is in Git.

X5, the verified-reader proposal, was adopted as Noesis’s current charter.
The integration work is tracked in [B59](board.md#b59--prove-the-kairos-reference-verdict-for-the-original-smt-lib-file).

## X2 — make prompt intent and scope easier to establish

**Status:** exploring
**Idea:** Use clear repository names and a short statement of intent to reduce
mistakes when a maintainer works across similar checkouts and multiple sessions.
**Why:** A prompt can address another tree, and an agent can have the facts
right while misunderstanding what the tool is for. Conversation, the written
record and later recollection can diverge.
**Open questions:** Which signals reliably identify the intended scope, and
what evidence would show that an extra instruction helps?
**Revisit when:** A concrete routing or scope mistake reveals a gap in the
existing [prompting advice](maintenance.md#prompting-advice).

Possible signals include paths absent from the checkout, a role held elsewhere,
and a request concerning another project's register. Naming the target in the
first line may help; the useful question is what lets the maintainer resolve a
conflict, not how many instructions can be added.

A related concern is asking a project to argue for its own promotion, role or
publication. Asking what it could accept, with another party assessing the
proposal, may produce a more useful account. Connecting a small tool to a wider
ecosystem need not expand its responsibilities. These are working-practice
ideas, not a shared prompt banner or a new permission gate.

## X3 — resolve procedural deadlocks

**Status:** exploring
**Idea:** Examine interacting procedures for conditions that prevent any
participant from making progress, and describe possible ways to resolve them.
**Why:** An unavailable reviewer, an unverified observation and a rejected
proposal are different situations. Treating them as the same refusal can hide
a dependency cycle or leave no useful next step.
**Open questions:** Who has authority over each blocking condition, what
information is missing, and would an override or a revised procedure help?
**Revisit when:** A specific blocked workflow supplies a case to trace.

An override mechanism is one possibility to examine. A proposal would need to
say which decisions it covers, who may make them, what is recorded, and how
repeated overrides lead to revising the procedure. This page grants no general
power to bypass another repository's requirements.

## How to maintain this page

Use one `## X<N> — <proposal>` heading per idea. Keep the fields in the template
below and add supporting reasoning only where it helps someone assess the
proposal. **The next unused id is `X6`.**

- Allocate ids above the highest ever used, including removed items in Git
  history. Reorder whole items as useful; never renumber or reuse an id.
- Use `exploring` for an idea being examined, `deferred` when its revisit
  condition is not met, and `ready for decision` when the proposal and its
  tradeoffs are concrete enough for a maintainer to assess. A status assigns
  no work and authorizes no action.
- Keep the open questions and revisit condition current. Date claims about
  other projects and distinguish observations from hypotheses.
- When an idea is accepted, record the decision in the document it governs
  and put any active work on the board. Remove settled, abandoned or superseded
  items; Git history preserves the discussion. Record policy amendments in
  [history.md](history.md).

### Item template

```markdown
## X<N> — <proposal>

**Status:** exploring | deferred | ready for decision
**Idea:** <the proposed change or inquiry>
**Why:** <the problem or opportunity, and who would benefit>
**Open questions:** <uncertainty, alternatives and tradeoffs>
**Revisit when:** <evidence or a condition that would make a decision useful>

<Only the supporting reasoning or references needed to assess the idea.>
```
