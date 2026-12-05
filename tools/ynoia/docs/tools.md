# New tools, and extensions of existing ones

**Every tool this project has proposed and nobody has built, in priority order —
most promising first.** That includes extending an existing tool where the
extension is a deliverable of its own. Seven labelled fields each, then the
entry's scope, its first delivery and the argument for its name. The
higher-level questions an entry bears on are in [`why-eunoia.md`](why-eunoia.md),
cited by their ids.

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
the scope and naming argument below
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

**The artifact and its consumer.** A delta-debugger takes a CPC proof and an
interestingness command, then produces a smaller file on which that command
still confirms the selected behavior. Ethos and Logos developers, and anoieu's
triage, could consume the reproducer and its replay command. This is the
maintainer's refinement of the proof-failure-debugger idea: reduction is the
deliverable, without requiring an explanation of the cause.

**There is already a baseline.** Anoieu's
[`shrink` command](https://github.com/ajreynol/anoieu/blob/main/anoieu_fuzz/fuzzing.md#the-other-commands)
reduces a supplied case; its implementation deletes commands and simplifies
term fragments while preserving a finding bucket. The proposed increment is
CPC-aware reduction over step dependencies, declarations, shared terms and
assumption scopes, with a user-supplied reproduction predicate. ddSMT reduces
SMT-LIB solver inputs; this tool's subject is the emitted CPC proof.

First delivery: reduce several real proofs preserving a chosen crash or the
direction of a checker disagreement, and compare resulting size and replay
cost with anoieu's shrinker. A proof-level failure should keep reaching that
stage rather than shrink into an unrelated parse error; parser failures can
have their own predicates. Timeout predicates need repeated confirmation.
Keep the original input and checker/signature revisions alongside the result.
Reduction need not preserve the proof's conclusion unless the predicate
requires it, and claims neither a globally smallest case nor a diagnosis.
If CPC structure does not improve the results, extending the existing shrinker
may be enough; a separate repository remains an open question.

| candidate | fit | likely misreading or cost |
| --- | --- | --- |
| **`aphairesis`** | Greek ἀφαίρεσις, “taking away” or “removal” ([LSJ](https://atlas.perseus.tufts.edu/dictionaries/entry/urn%3Acite2%3Ascaife-viewer%3Adictionaries.v1%3Alsj-n18100/)): removes proof material while preserving the chosen behavior. Preferred Greek candidate. | Could suggest ordinary proof compression; the target is a reproducer, which may be an invalid proof. |
| **`ddcpc`** | “Delta-debugging CPC” names the operation and format directly, following ddSMT's descriptive pattern. | May imply affiliation with ddSMT, which is not proposed; less distinctive as a project name. |

## elenchos — differential fuzzing as a derived artifact

**What:** a research-quality fuzzer for the ecosystem's checkers — coverage
guidance, a generator that assembles derivations which *should* be accepted, and
the semantics itself as an oracle.
**State:** `named` — a proposed name for the work described below, not a
reservation or an existing project.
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

*ἔλεγχος is cross-examination: testing a claim by producing the case where it fails, which is what a differential fuzzer does to two checkers that claim to agree.* The observation it rests on: **this arrangement manufactures its own second implementation.** Every generated checker is an independent one for differential testing, so the more the ecosystem invests in generation, the cheaper testing gets.

**What a research-quality version has that a baseline does not.**

- *Coverage guidance.* Instrumented builds of each checker, a corpus that grows
  toward what has not been executed, and a scheduler. This is the difference
  between reaching the parser and reaching the program evaluator.
- *A generator that produces proofs which should be accepted.* Random Eunoia
  bounces off the front end; a generator that builds a derivation *from the
  calculus* — assembling steps whose premises it has already produced — makes
  "refused" the finding rather than the default, which is the only way to
  exercise a rule's side conditions at all.
- *A soundness oracle that needs no reference checker.* Take an assumption set a
  solver reports satisfiable, and no checker may accept a refutation of it. That
  is a defect claim about a single checker, and it is the one class of finding
  this ecosystem most needs a tool for and least has one.
- *The semantics as the oracle.* `.eos`, or the Lean model behind it, says what
  a rule may conclude. A fuzzer that consults it is checking a checker against
  the specification rather than against another checker, and the two answers
  differ exactly where the specification is the thing that is wrong.
- *Metamorphic relations with content.* A proof and its `eo::define`-inlined
  form; a signature and its desugared form; a rule and the Lean lemma
  `ethos-eoc` compiles it into. The last is the interesting one, because it is a
  relation between two halves of the pipeline rather than within one.

**What it would settle.** O6 says two implementations is a choice rather than a
consequence, and the reply from the generation column has always been that the
second one is close to free. Elenchos is the test of the other half of that
claim — whether the free second implementation is *worth having*, measured in
defects it finds in the first. If a generated checker turns out to be a good
oracle for a hand-written one, that is an argument for generation which has
nothing to do with soundness proofs and which nobody has made. If it turns out
that the two fail in the same places, because the compiler inherited the
checker's reading of the language, that is a much more uncomfortable result and
worth knowing.

**Where the difficulty sits.** A differential finding is unattributed by
construction: the tool says the two answers differ and cannot say which is
wrong, so every finding costs a person's judgement before it can be filed. The
generated checker is also not independent in the way the argument wants — it
comes from a compiler that reads the same signature, and a bug in the shared
reading is invisible to both. Deciding how much independence the pipeline
actually buys is part of the project rather than an assumption behind it. And
the expensive half — instrumentation, a corpus, a scheduler — pays only if the
cheap half has stopped paying, which is an empirical question about a specific
checker at a specific time.

## bebaiosis — verified checking of SAT witnesses

**What:** an executable checker and a Lean correctness theorem establishing
that a supplied assignment satisfies a formula in a stated supported fragment.
**State:** `named` — requested by the maintainer on 2026-09-21; candidate names
`bebaiosis` and `sat-witness`, neither adopted. Placement has not been audited.
**Settles:** none of the account's numbered objections directly; extends the
ecosystem's checking work to SAT answers. The
scope and naming argument below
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

**The artifact and its consumer.** A verified checker takes a formula and a
supplied assignment and establishes that the assignment satisfies it. Solver
developers and tools consuming SAT answers could use it independently of the
solver that found the assignment. Start with an explicitly enumerated
quantifier-free Boolean/bit-vector fragment, an executable evaluator and a Lean
theorem relating acceptance to satisfaction. Correct witnesses, deliberately
corrupted ones and unsupported inputs form the first demonstration.

Logos's [model semantics](https://github.com/cvc5/logos/blob/main/Cpc/SmtModel.lean)
is a starting point to investigate, not an existing executable witness checker.
The theorem must state whether it concerns parsed terms or input bytes, and
which decoding remains trusted. Missing assignments and unsupported constructs
must not become successful checks. Quantifiers, arrays and general function
models are outside the first version. This checks a supplied witness; it does
not search for one or establish UNSAT when that witness fails.

[External model validation](https://smt-comp.github.io/2024/model_validation/)
already has practical consumers. The question here is whether a small verified
checker can serve a useful fragment at acceptable cost. It could also give
elenchos evidence of satisfiability for its proposed soundness oracle, provided
the formula and semantics match those of the refutation being tested. If the
first fragment cannot serve a real SAT-producing workload, expand or reconsider
the scope before adding more formalization.

| candidate | fit | likely misreading or cost |
| --- | --- | --- |
| **`bebaiosis`** | Greek βεβαίωσις, “confirmation” ([LSJ](https://atlas.perseus.tufts.edu/dictionaries/headword/%CE%B2%CE%B5%CE%B2%CE%B1%CE%AF%CF%89%CF%83%CE%B9%CF%82/)): confirms a SAT answer by checking its witness. Preferred Greek candidate. | Could suggest unrestricted assurance; the fragment and theorem boundary must accompany the claim. |
| **`sat-witness`** | Directly names the evidence being checked; easiest to recognize at a command line. | Could be mistaken for a witness generator; describe it as a checker. |

## eikon — a faithful port of cvc5 to Rust

**What:** a Rust SMT solver that reproduces a pinned revision of cvc5 — its
answers, models and CPC proofs — slice by slice, kept equal by differential
testing against cvc5 itself.
**State:** `named` — suggested by the maintainer on 2026-12-05; candidate names
`eikon` and `cvc5-rs`, neither adopted. Placement has not been audited, and no
vision has been written.
**Settles:** none of the account's numbered objections directly. It is the
first entry about the *producer* of proofs rather than their checking; the
scope and naming argument below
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

**The artifact and its consumer.** A Rust SMT solver that reproduces a pinned
revision of cvc5: the same verdicts, the same models and the same CPC proofs on
the same inputs and options, built a slice at a time and kept equal to cvc5 by
differential testing. Its consumers would be whoever wants cvc5's behaviour in a
memory-safe implementation, and — through the Charon and Aeneas route pathos
already uses — whoever wants solver code translated into Lean to reason about.
It is the ecosystem's work and not a request of the cvc5 project, which the
ecosystem asks for nothing; like cvc6, it would not be an announced successor.

**Where it sits among its neighbours.** Three positions now exist on what to
do with cvc5's accumulated design. [cvc6](../../../docs/glossary.md#cvc6) keeps
all of it, in C++, and bets on automating its upkeep; nothing is built.
[telos](../../../docs/glossary.md#telos) re-derives selected parts in Lean with
proofs, and does not try to reproduce the rest. Eikon keeps the design and
changes the material: everything, faithfully, in Rust, proved about nothing at
first. It is the solver-scale version of `pathos-eo`, which did the same to
ethos, and it reopens at solver scale the fork pathos and kairos are testing at
checker scale — whether Rust translated to Lean or Lean written directly is
the cheaper road to verified code.

**What it does not settle.** None of the account's numbered objections: they
are about how proofs are checked, and Eikon is a producer. A faithful port
emits the proofs cvc5 emits, so it is not an independent second producer of
CPC and tests no checker that cvc5 does not already test. Memory safety is not
soundness; a port is exactly as right as the original, plus its own mistakes.

**Where the difficulty sits.** Scale — about half a million lines of C++ under
`src/` in a local checkout at `d259ad8`, counted on 2026-12-05 — and a design
built on shared, reference-counted terms, backtracking context-dependent state
and mutual references between theory solvers, none of which Rust's ownership
model accepts without restructuring that strains *faithful*. Upstream keeps
moving, so the port has cvc6's rate problem in a different form: **it dies if
porting does not outrun upstream change.** And *faithful* has to be defined
before anything can be checked against it — matching verdicts is far cheaper
than matching proofs byte for byte, and the choice decides the project.

First delivery: the term layer, a parser and one theory's rewriter, agreeing
with cvc5 on the same inputs and timed against it, plus a comparison with
telos's Lean port of the same rewriter, so that one component exists in all
three languages. If that slice cannot be made faithful at acceptable effort,
the full port cannot either, and that is the answer. Whether the work needs a
repository of its own is open, and its vision is not yet written.

| candidate | fit | likely misreading or cost |
| --- | --- | --- |
| **`eikon`** | Greek εἰκών, “likeness” or “image”: the same solver rendered in another material, as a portrait is the same face in paint. Preferred Greek candidate, as the maintainer suggested it. | Platonic usage makes an εἰκών an inferior copy, which is the risk rather than the aim; it also neighbours **mimesis**, “imitation,” already in use in eunoia for teaching signatures, and reads as *icon* in English. |
| **`cvc5-rs`** | Names the original and the language in the common Rust naming convention; unmistakable at a command line. | Reads as the cvc5 project's own Rust binding or port, which it is not — the misreading cvc6's charter already has to disclaim. |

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
[bebaiosis](#bebaiosis--verified-checking-of-sat-witnesses),
[aphairesis](#aphairesis--a-delta-debugger-for-cpc-proofs) and
[eikon](#eikon--a-faithful-port-of-cvc5-to-rust) show the form: what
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
