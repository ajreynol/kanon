# New tools, and extensions of existing ones

**Every tool this project has proposed and nobody has built, in priority order —
most promising first.** That includes extending an existing tool where the
extension is a deliverable of its own. Seven labelled fields each, and no
argument on the page: the argument for each is in
[`why-eunoia.md`](why-eunoia.md), and this page links to it.

**What this page is not.** Priorities for existing work — what a project should
do next, whether to park it, whether it deserves its own repository — are on
[the board](../../../docs/board.md). The [glossary](../../../docs/glossary.md)
records names in use.

**This page decides nothing.** An ordering is this project's judgement, and the
whole of what it costs to disagree is moving a block.

**A tool leaves this page when it exists**, and its argument stays in the
account. Graduates so far: **euthyna**, **koine**, **kanon**, **epikrisis**,
**noesis**, **hermeneia**, **mimesis**, **iogos** (2026-09-18) and **pathos**
(2026-11-24). Two governance proposals, `euboulia` and `nomophylax`, were
dropped on 2026-09-21 for want of a deliverable that existing roles do not
already provide.

The [conventions](#how-this-page-is-maintained) — ordering, fields, naming
arguments — are at the bottom, and [`papers.md`](papers.md) follows them too.

## aphairesis — a delta-debugger for CPC proofs

**What:** a CPC proof reducer that emits a smaller reproducer preserving a
user-selected failure or checker disagreement, with the command to replay it.
**State:** `named` — requested by the maintainer on 2026-09-21; candidate names
`aphairesis` and `ddcpc`, neither adopted. Placement has not been audited.
**Settles:** reduces the cost of investigating **O6**'s differential findings;
the [scope and naming argument](why-eunoia.md#aphairesis--reducing-cpc-proofs)
distinguish reduction from explaining a failure or deciding which checker is
right.
**Costs:** preserving step references, declarations and assumption scopes while
shrinking, and keeping the intended failure rather than an unrelated error.
**Before it:** `nothing` beyond choosing the first reproduction predicate and
CPC fragment; it need not wait for elenchos.
**Today:** anoieu's `anoieu_fuzz shrink` already reduces commands and term
fragments against a finding bucket. The proposed work adds CPC structure and a
user-supplied predicate; the existing shrinker is the baseline to improve.
**Why here:** ahead of elenchos because a reducer can serve existing failures
without building a new generator or instrumentation. First delivery: reduce
real CPC cases, preserve their chosen behavior, and record size and replay cost
against the current shrinker.

## elenchos — differential fuzzing as a derived artifact

**What:** a research-quality fuzzer for the ecosystem's checkers — coverage
guidance, a generator that assembles derivations which *should* be accepted, and
the semantics itself as an oracle.
**State:** `named` — a proposed name for the work described in the account,
not a reservation or an existing project.
**Settles:** **O6**. The arrangement manufactures its own second implementation
and the claim that this is close to free has never been tested against the other
half: whether the free second implementation is *worth having*, measured in
defects it finds in the first.
**Costs:** a differential finding names a direction and never a culprit, so
every one costs a person's judgement before it can be filed — and the generated
checker is less independent than the argument wants, since it reads the same
signature through the same compiler.
**Before it:** `nothing`. It can start without a decision being made first.
**Today:** the baseline, [`anoieu_fuzz/fuzzing.md`](https://github.com/ajreynol/anoieu/blob/main/anoieu_fuzz/fuzzing.md) —
grammar-directed generation, a mutated seed corpus, three verdict-level oracles,
and no instrumentation anywhere. It is deliberately the floor, which is what
makes *research-quality* a measurable claim rather than an adjective. On
2026-12-04 it ran against ethos, logos, pathos, `pathos-eo` and kairos together,
about 31,000 cases: nothing against the three newer checkers, and one ethos
segfault, fixed in ethos #307 the next day.
**Why here:** behind the narrower CPC reducer, ahead of the new verified
checker proposals. It has a floor already built, it needs no question settled
first, and it tests the value of generation through defects found in its
outputs.

## bebaiosis — verified checking of SAT witnesses

**What:** an executable checker and a Lean correctness theorem establishing
that a supplied assignment satisfies a formula in a stated supported fragment.
**State:** `named` — requested by the maintainer on 2026-09-21; candidate names
`bebaiosis` and `sat-witness`, neither adopted. Placement has not been audited.
**Settles:** none of the account's numbered objections directly; extends the
ecosystem's checking work to SAT answers. The
[scope and naming argument](why-eunoia.md#bebaiosis--checking-sat-witnesses)
also describe its possible use as an oracle for elenchos.
**Costs:** executable model evaluation, its correctness proof, and an explicit
boundary between parsed input, supported semantics and SMT-LIB text.
**Before it:** choose a Boolean/bit-vector fragment and witness representation;
establish which parts of Logos's semantics can support that checker.
**Today:** Logos supplies model semantics and an UNSAT proof checker; no
dedicated verified SAT-witness checker was found in the local ecosystem review
of 2026-09-21. External model validation provides comparison points, not this
artifact.
**Why here:** behind the debugging tools because it needs new formalization,
but a small fragment can open a new use of the semantics without first solving
the efficient-proof-checker problem. First delivery:
accept genuine Boolean/bit-vector witnesses, reject corrupted assignments,
report unsupported input, and prove what acceptance establishes.

## eikon — a faithful port of cvc5 to Rust

**What:** a Rust SMT solver that reproduces a pinned revision of cvc5 — its
answers, models and CPC proofs — slice by slice, kept equal by differential
testing against cvc5 itself.
**State:** `named` — suggested by the maintainer on 2026-12-05; candidate names
`eikon` and `cvc5-rs`, neither adopted. Placement has not been audited, and no
vision has been written.
**Settles:** none of the account's numbered objections directly. It is the
first entry about the *producer* of proofs rather than their checking; the
[scope and naming argument](why-eunoia.md#eikon--a-faithful-port-of-cvc5-to-rust)
relates it to telos, cvc6 and the Rust-or-Lean fork between pathos and kairos.
**Costs:** about half a million lines of C++ under cvc5's `src/` (a local
checkout at `d259ad8`, counted 2026-12-05), a shared and heavily aliased
design that Rust's ownership model resists, and an upstream that keeps moving.
**Before it:** decide what *faithful* means and how it is checked — the same
verdicts, the same models, or byte-identical proofs, under which options — and
pin the cvc5 revision and the policy for following it.
**Today:** cvc5 itself; telos's Lean ports of cvc5's rewriter and
preprocessing passes; cvc6's unbuilt proposal to keep cvc5's C++ and automate
its upkeep; and `pathos-eo`, which applies the same method — a faithful Rust
port kept equal by differential testing — to ethos. Rust solvers outside the
ecosystem were not surveyed.
**Why here:** last, because its whole cost is the largest on the page by a wide
margin and it moves the account's arguments least. The two halves of the
ordering rule pull apart here: the complete port is not something anybody could
start, but a first slice is. First delivery: the term layer, a parser and one
theory's rewriter, agreeing with cvc5 on the same inputs and measured against
telos's Lean port of the same rewriter — the same component in C++, Rust and
Lean.

---

## How this page is maintained

**This footer states the conventions ynoia's registers share**;
[`papers.md`](papers.md) points here rather than repeating them.

| page | its question |
| --- | --- |
| [glossary](../../../docs/glossary.md) | what names are in use and what they mean. **The president's, and authoritative** |
| **this page** | **which new tool, or extension of an existing one, is worth building first** |
| [`papers.md`](papers.md) | which tool that *does* exist has a result worth writing up |
| [the board](../../../docs/board.md) | what existing work should happen next — **not ynoia's** |

When a tool starts, remove its entry here. If it then needs attention or a new
home, that is a board item.

### Ordering

**Position is the priority**, exactly as on
[`../../../docs/board.md`](../../../docs/board.md). The first entry is the one
most worth starting; the last is the least. Reordering is done by moving a
block, and that is the main way a person changes what a register here says.

**Most promising means what it would change, weighed against whether anybody
could start it.** Both halves are load-bearing. Ordered only by what a tool
would change, the largest goes first every time and the page is useless to
somebody with an afternoon; ordered only by cheapness, it is a list of things
not worth doing. Where the two pull apart, the entry says so in words rather
than hiding it in the position.

**The ordering is the part to argue with.** Every other field summarises
something argued elsewhere, and correcting one is bookkeeping. **Why here** is
the page's own claim and the only field worth an afternoon of disagreement.

### The fields

Nothing consumes these files yet. They are written to be *parsed later* rather
than parsed now: the same labels, in the same order, always present, and a field
with nothing in it says `nothing` rather than being left out.

| field | what it holds |
| --- | --- |
| **What** | one line: the artifact, not the case for it |
| **State** | `named`, `audited`, or `parked` — plus one clause saying by whom or since when |
| **Settles** | which arguments, objections, open questions or arrangements it moves, by their ids in [`why-eunoia.md`](why-eunoia.md) |
| **Costs** | where the difficulty actually sits. One line, and not a schedule |
| **Before it** | what has to be decided or built first, or `nothing` |
| **Today** | what stands in its place, or `nothing` |
| **Why here** | the argument for this position, which is the field that changes when the entry moves |

**Entries carry no id.** They are identified by their working name.

### Arguing about names

The president's [glossary](../../../docs/glossary.md) is the authoritative name
register: what a name means and which work it identifies. Ynoia argues how a
name fits its work, and keeps no list of taken, reserved or free names.

**A name should describe what the work does to its subject.** Explain the fit in
one sentence, then state the strongest likely misreading. **If the explanation is
strained, revisit the scope rather than searching for a more elaborate word** —
a name that needs a paragraph is telling you the scope is undecided. Greek draws
on vocabulary the ecosystem already uses, and the etymology is an argument a
reader can challenge; a descriptive name can earn its place too. Distinctive
names help a reader tell a project from its subject, which is the reason for the
convention rather than a reason to force a word onto unsuitable work.

For an **existing** name, cite its glossary entry and the project's own
explanation, and say which reading works, which misleads and why. Suggest a
correction; do not keep a competing definition here.

For **proposed** work, put the candidate name, scope, etymology, alternatives
and objections with its entry. A suggestion reserves nothing, so check the
glossary and the existing trees before treating a candidate as available.
The candidate tables for
[bebaiosis](why-eunoia.md#bebaiosis--checking-sat-witnesses),
[aphairesis](why-eunoia.md#aphairesis--reducing-cpc-proofs) and
[eikon](why-eunoia.md#eikon--a-faithful-port-of-cvc5-to-rust) show the form: what
the name claims, and the objection to it. The glossary records names in use.

When a person adopts a name and the work exists, its definition belongs in the
glossary, and when the work moves the inventory and the glossary entry move
together. **Ynoia keeps the reasoning, not a second register to synchronise.**

### What a listing arrives with

**None of this is a gate.** A request that arrives with none of it is still
listed, and the worst outcome is an entry saying `nothing` in several fields,
which is information rather than a rejection.

**The one thing worth having first is the vision** — not code, not a design, not
a schedule, but a written statement of what the tool is *for*: the artifact it
would produce, the consumer that would read it, what it refuses to answer, and
what would show the idea was wrong. The judgement is made against that, and
where there is none the audit has to invent one in order to have something to
weigh — **an audit that invents what it is judging is grading its own work.**

**How strongly it is recommended depends on who ends up holding the thing.**

- **Internal** — a child project, a tool a member would fetch, shared machinery.
  **Strongly, and it costs nothing**, because the vision is already owed
  elsewhere: the policy asks a child project to open with its question, its
  goals, its wishue and what is out of scope, and the ecosystem's vision asks
  that the consumer be named before the work starts. A request that arrives with
  those answered can be judged the day it arrives.
- **Standalone** — its own repository, its own maintainer, possibly somebody who
  has never heard of this ecosystem and owes it nothing. **Much more weakly, and
  the asymmetry is deliberate**: the vision would be theirs to write, and asking
  for it first asks them to commit to a shape before they have the artifact that
  would tell them which shape is right. Several entries here were named with no
  vision at all — a Greek word, a paragraph in an account, an argument that
  their absence distorts something — and are better for it. The honest minimum is
  one line on the artifact and one on what its existence would change.

Enough to fill the fields, or an honest gap where it cannot: a **working name**
checked against the glossary and the existing trees; **one line on the artifact**;
**what it would settle**, by the ids in [`why-eunoia.md`](why-eunoia.md) where it
touches the account; **what stands in its place today**, including `nothing`,
which is the field most often omitted and the one that most often changes the
position; and **where the vision is written down**, or `nothing`, said plainly.

**A listing with no vision is still made**, as `named`, with the missing
statement recorded. Record what is unknown rather than inventing a purpose for
the idea.
