# Brainstorm

**Proposals for consideration, with no assignment or commitment implied.**
Current responsibilities are in [roles.md](roles.md), active work is on
[the board](board.md), and adopted requirements are in [policy.md](policy.md)
and [laws.md](laws.md). The [maintenance instructions](#how-to-maintain-this-page)
explain the item format and when an idea leaves this page.

X1 (internal offices) and X4 (comparing research agendas) were removed on
2026-12-05 after months deferred; ynoia now compares the projects X4 named.
Their text is in Git.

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

## X5 — verify how the input is read, not the compiler

**Status:** ready for decision
**Idea:** Define in Lean how the text of a problem or a proof becomes a term:
the syntax, the scoping and Eunoia's desugaring. Keep it in an independent
project that serves tools in several languages. Do not attempt a verified
`ethos-eoc`.
**Why:** The reader is the part of a verified checker that has printed wrong
`correct` verdicts. The compiler's output is already checked downstream, except
for the semantics, where a compiler proof would not help.
**Open questions:** How often a real proof's assumptions match its problem file,
and whether kairos would import the result.
**Revisit when:** A person carries [the draft charter](noesis-charter.md) to
eudaimonia, or decides not to.

Read on 2026-12-10 at ethos `e13c7a42`, logos `7d6ace3c`, kairos `de33ec4`,
pathos `fc348d0`, hermeneia `8efacc6`, eudaimonia `98872c1` and eunoia `75fd0d0`.

### Why not the compiler

A compiler theorem needs a model of Ethos's evaluator and a model of each target.
It would say that the modelled Ethos and logos agree. Logos's soundness does not
need that, and for a single proof, running kairos or pathos gives the same
assurance. What the compiler is trusted for today:

| output | if it is wrong | what would catch it |
| --- | --- | --- |
| rules and programs, in Lean | logos and ethos differ, and logos stays sound | logos's rule proofs, for soundness; differential testing, for agreement |
| the Rust checker and kairos's code | the checker differs from logos | pathos's and kairos's generated proofs |
| the SMT-LIB model and the translation to it | logos's theorem says the wrong thing | reading about 2,200 lines of Lean; hermeneia's bridge, for the sorts it covers |
| SMT-LIB verification conditions | `unsat` may establish nothing | a syntax check only |

The third row is the serious one. A compiler proof does not reach it, because
`.eos` has no formal meaning apart from what the compiler emits. Proving the
emitted model equal to Lean's own integers, Booleans and so on does reach it, and
hermeneia's bridge does that for part of the model.

The compiler also moves quickly: from about 25,700 lines on 2026-09-01 to 36,300
on 2026-12-10, tests excluded. About 8,200 of the added lines are the Rust
backend, whose output is the part already proved. Checking output survives that
growth; a proof of the compiler would have to follow it.

A verified compiler would still be the only way to get one theorem for every
signature. That becomes worth its cost if many calculi need sound checkers, or if
people start to rely on the verification conditions.

### Why the reader

Logos, kairos, pathos and telos each list their reader as unverified. Logos
[#552](https://github.com/cvc5/logos/pull/552) fixed three ways to get `correct`
on satisfiable assumptions, all in the parser: `|x|` and `x` were different
symbols, a `define` was read in the scope of its use, and `let` captured bound
variables. Ethos had a capture bug in `define-fun`
([#279](https://github.com/cvc5/ethos/issues/279)) and one in `let`
([#313](https://github.com/cvc5/ethos/pull/313)), both when reading the problem
file itself. Logos #552 says that none of its three arises in a proof cvc5
prints.

**All four proof checkers had the `let` bug.** Comparing them with each other
could not have found it, and neither would a theorem that they agree.

### What to prove

State the theorem by meaning, not by agreement with Ethos: *the term that is read
has, in every model, the value the text has under SMT-LIB's scoping rules*. A
reader that captures a variable cannot satisfy that. Three layers:

1. **Characters to s-expressions**: symbols, quoting and string escapes. Printing
   and reading back gives the same thing.
2. **S-expressions to scoped terms**: declarations, binders, `let`, `define-fun`.
   This is where the theorem above does its work. Eunoia's own `define` is a macro
   that captures, by its manual, so the theorem is about problem files.
3. **Desugaring**: associativity attributes, nil terminators, `:binder`,
   overloads. Sapheneia's
   [formalization notes](https://github.com/ajreynol/eunoia/blob/main/tools/sapheneia/docs/semantics.md)
   already call this layer finishable and worth doing first, and anoieu has a
   desugarer tested against Ethos to compare with. Overloads are resolved by
   type, so this layer needs part of typing.

**The problem file comes first.** With `--reference`, kairos proves that the
problem's assertions are unsatisfiable, as its reader read them. Verifying that
reader extends the theorem to the text of the `.smt2` file, and the proof's own
reader can stay unverified, since each assumption must be one of the assertions.
Reading a signature matters less for soundness: a misread rule still has to be
proved sound. It matters for saying what Eunoia is.

### What stands in the way

- The reader kairos uses has 36 `partial` functions, in its own `Reference.lean`
  and logos's parser. Lean can prove nothing about a `partial` function, so they
  have to be made total first. Problem files are usually small next to their
  proofs, so a simple, slower reader may do there.
- Assumptions are matched to assertions syntactically. Where cvc5 prints an
  assumption in another form than the input's, the theorem does not apply. How
  often that happens on real proofs should be measured before the work starts.

### Where it lives

On 2026-12-10 the maintainer chose an independent project over a home in one
checker, because the definition should serve tools in several languages, and noesis
to be that project. [The draft charter](noesis-charter.md) says what it would prove,
in what order, and how each tool would use it. Lean projects would import it, and
`ethos-eoc` would read signatures that noesis has written out without sugar, which
reaches its Lean, Rust and SMT-LIB output with no change to the compiler.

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
