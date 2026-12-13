# Why a proof calculus, and not just Lean

*The account of [ynoia](../README.md), a child project under
[`docs/policy.md`](../../../docs/policy.md): read-only, advertised, and not part
of what this repository ships. It decides nothing and commits nobody. anoieu is
a participant in this argument rather than a referee — it exists because one
side of it is right — and where that shows, it is meant to.*

**A working argument, not a published position.** Tracked so that it can be
argued with — by the ethos, cvc5 and logos people, and by us — and linked from
no index outside ynoia. Both columns are meant to be read; where the case
against is stronger, it says so. An argument commits nobody and reaches nobody,
so nothing gates writing it; what is governed is acting on it.

## Who this is for

**A researcher deciding whether to build on this ecosystem's arrangement**, and
which of its open questions is worth a project. Not somebody asking what the
existing tools do — that is each tool's front page. Read the case and the case
against, then [`tools.md`](tools.md) for the work that does not exist, then the
[glossary](../../../docs/glossary.md) and the
[naming arguments](tools.md#arguing-about-names), then `eo_init`.

## What is actually established

**Read this before the argument.** What follows the assessment is a thousand
lines of case and counter-case, and the single most useful thing to know about
it is stated in the document's own last sentence rather than its first: **most
of the disagreements below are empirical, and almost none of them has been
measured.** That belongs at the top.

| the claim | what stands behind it | what would settle it |
| --- | --- | --- |
| **1 — the proof and the problem are in one language** | **A feature that exists and does what the argument says.** ethos's `(reference "problem.smt2")` parses the benchmark and refuses any `assume` that is not one of its assertions. This is the strongest claim here and the only one resting on a mechanism a reader can go and run | nothing; it is established. Whether the seam could be *verified* on the Lean side, open question 2, now has a first answer: kairos's `--reference`, added by 2026-12-04, proves that an accepted assumption is an assertion of the `.smt2` input, leaving its reader of the input trusted |
| **2 — a narrow fragment is analyzable** | **Evidence in anoieu's tree**: 64 checks and an analyzer of about eight and a half thousand lines as read on 2026-09-19, and a desugarer validated case by case against the real parser | it is evidence about *anoieu's analyzer*, not about the language. A second analyzer, or an analyzer of a wide fragment failing where this one succeeds, would make it about the language |
| **3 — the proof is data, not a program** | **Argued.** The counter, that a calculus moves too, is stated and not resolved | a case where a CPC proof survived a change that would have broken an equivalent Lean proof, or the reverse |
| **4 — enormous proofs make the fragment's cheapness decisive** | **One measurement, not ours** ([pathos, 2026-11-18](https://github.com/daniel-larraz/pathos/blob/main/docs/pathos-cpc.md)), on 400 cvc5 proofs: ethos and the generated Lean checker were close on most, the Lean checker far behind on large ones, and a verified checker ahead of both | a second run, on another machine, with the other verified checker in it |
| **6 — the Lean side is generated rather than chosen** | **True of the pipeline as built**, and untested as an *independence* claim | a second prover backend with a soundness proof. One exists without one, so this is still a fact about one backend |
| **O2 — the `.eos` layer is the tell** | **Argued, and conceded**: this is where the arrangement's own case is weakest, and the document says so | the semantics defined in Lean with the compiler over it, which has a prototype and no result |
| **arrangements A–F** | **Laid out fairly. None costed.** No estimate of what moving to any of them would take | any one of them costed by somebody who would have to do it |

**The measurement this page asked for was taken by somebody else** (row 4), and
one number settled more than the argument had. That is the lesson of this
page's drift: the rows with support are about mechanisms somebody built and
ran, and the argued rows are cheaper to write.
[What the work since has shown](#what-the-work-since-has-shown) records the rest.

## Maintaining this page

**This page is about the arrangement, not the tools.** A tool appears here only
for what it shows about the argument — a strength, a measurement, a fork. Its
description belongs at its source, and proposed tools belong in
[`tools.md`](tools.md).

## How the numbering works

Five schemes run through this document and nothing has said so until now:

| scheme | what it labels |
| --- | --- |
| **1–7** | reasons *for* the calculus |
| **T1–T5** | the candidate things to do in Lean instead |
| **O1–O7** | general objections, to either side |
| **A–F** | the six coherent arrangements of the ecosystem |
| **1–10, under *Open questions*** | what is unsettled. These are separate from the reasons and share their numbers, which is a wart |

Projects are not numbered and are not described here.

## The question, put fairly

An SMT solver has found an answer and is asked to justify it. Two arrangements:

**Native.** The solver emits a Lean proof — terms, or a script — and Lean checks
it. One language, one kernel, one toolchain, and the theorem you get at the end
is a Lean theorem.

**A calculus.** The solver emits a proof in a fixed proof calculus (CPC), written
against a signature in a small language (Eunoia). A checker for that calculus
checks it. The calculus is *also* compiled — by `ethos-eoc` — into a Lean
development (logos) that says its rules are sound against a semantics of
SMT-LIB, and into a verification condition per rule.

The second is more machinery. This is the argument that the machinery earns its
place, and the argument against.

---

# The case for the calculus

## 1. Eunoia is SMT-LIB, and that is the level the work actually happens at

A solver developer's day is spent manipulating SMT terms: `(or x y)`,
`(str.++ s t)`, `(bvadd x y)`, a rewrite that turns one into another. Eunoia is
that vocabulary, in that concrete syntax, with the type rules written the way an
SMT-LIB theory declaration is written:

```lisp
(declare-const or (-> Bool Bool Bool) :right-assoc-nil false)
(declare-rule contra ((F Bool)) :premises (F (not F)) :conclusion false)
```

Nothing here is encoded as anything. The rule is *about* `or`, not about a
constructor of an inductive type that stands for `or` under an embedding the
reader has to keep in their head. The distance between what a solver developer
thinks and what they write is close to zero, and that distance is paid on every
one of CPC's 593 rules, by the people least interested in paying it.

In a native arrangement the first thing you must do is choose an embedding of
SMT terms into Lean — deep or shallow, with or without sorts as types, with what
treatment of variadic operators and of numerals — and from then on every rule is
a statement about the embedding. The embedding is a design artifact that has to
be argued, maintained and understood by everyone who writes a rule, and it is
*additional* to the calculus itself. Eunoia's answer to "what is the embedding"
is: there isn't one, the terms are the terms.

Four things follow.

**The proof and the problem are in one language.** This is the sharpest form of
the argument, and it is concrete. Ethos supports `(reference "problem.smt2")`:
it parses the actual benchmark, collects its `assert` formulas, and then refuses
any `assume` in the proof that is not one of them. The proof is checked against
*the file the solver was given*, syntactically, with an optional normalisation
routine written in the same language when the two spellings differ.

A Lean pipeline cannot do that without a translator from SMT-LIB into its
embedding — and that translator is trusted, unverified, and precisely where the
statement you prove can drift from the problem you were handed. A perfect Lean
proof of a subtly mistranslated formula is worth nothing, and nothing in the
Lean development can tell you it happened. The calculus arrangement moves that
seam into a place where a checker can look at it.

**The emitter is small, and can lie less.** cvc5's proof production maps internal
inference steps onto rules over the same terms it was already manipulating. The
closer the target language is to the internal representation, the less
translation code there is between the reasoning and its record, and the less
room for the record to describe something other than what happened.

**The signature is a specification of cvc5's SMT-LIB, in the community's own
vocabulary.** CPC's header says outright where cvc5 departs from the standard:
mixed Int/Real arithmetic, variadic operators with nil terminators instead of
associative chains, strings as sequences. That is a document SMT people can read
and disagree with, in the notation of the standard it is deviating from. The
equivalent knowledge in a native arrangement lives in the embedding and in the
emitter, where the SMT-LIB community cannot read it.

**Ownership sits where the expertise is.** The authoritative artifact — the
calculus — is maintained by the people who maintain the solver, in a language
they already read. Nobody has to learn a proof assistant to change a rule.
(Against, honestly: the `.eos` semantics *does* demand both kinds of expertise
at once, which is the seam where this benefit stops.)

## 2. A narrow fragment is a thing you can understand; a wide one is not

Eunoia is deliberately small: declarations with a handful of attributes,
programs that are ordered rewrite rules matched first-to-last, computations over
literals, and proof rules that are patterns with side conditions. No
elaboration, no implicit-argument synthesis, no typeclass search, no macros, no
tactics, no metaprogramming — and nothing a proof can invoke that is not one of
those.

What that buys is not elegance. It is that **the ways a thing can be wrong are
enumerable**, and anoieu is the evidence: 64 checks cover a large part
of what a signature can get wrong, the whole analyzer is about eight and a half
thousand lines, and its account of the language's desugaring is validated
against the real parser case by case. *Both figures re-measured 2026-09-19; the
analyzer has roughly tripled since this paragraph was written, which makes the
cost it is describing larger rather than smaller.* Nobody writes that for "arbitrary Lean", because for
arbitrary Lean the list does not close.

The same narrowness is what lets one proof be checked by more than one thing.
What a proof *means* is fixed by a signature rather than by one program's
behaviour.

## 3. The proof is data, not a program

A CPC proof is a list of steps: a name, a rule, premises, arguments. It streams,
it diffs, it is generated and consumed by machines, and it imports nothing. A
Lean proof is a program in a language whose elaborator, standard library and
syntax move; a proof that elaborates today may not in a year, for reasons that
have nothing to do with the mathematics.

The counter: a calculus moves too — CPC gains rules. The difference we would
argue for is that the calculus is *versioned data* rather than code, and its
checker is generated from it, so a change is a diff in a signature rather than a
migration.

## 4. Machine-generated proofs are enormous, and the fragment makes checking them cheap

SMT proofs are not written by people. They come out of a solver in the hundreds
of thousands of steps, with structure no human chose. Checking them wants
bottom-up evaluation, matching without unification, and no search — which is
what the fragment provides and what a proof assistant, whose elaborator exists
to be clever on human-written input, does not specialise in.

We have no measurements of our own here, and would want some before leaning on
this hard. It is the historical reason the arrangement exists, and the claim
most worth testing — or making moot with a checker that is fast *and*
verified, which [has since been built](#what-the-work-since-has-shown).

## 5. Computation is expressible without being proved

A rule can fire only if a program says two polynomials normalise to the same
thing, or the bit-blasted forms match. The program is written in the fragment,
so its evaluation is total in practice, inspectable, and cheap.

Natively you either prove the same work step by step — which is what makes
proofs enormous — or discharge it by reflection with a verified normalizer,
which is expensive to build, or by an unverified decision procedure, which
enlarges what you trust. The calculus makes the third option *inspectable*: what
a side condition computes is written in a language a tool can read. This one
reads it.

## 6. You do not have to choose: the Lean side is generated

`ethos-eoc` compiles one signature into a fast checker *and* a Lean development
in which each rule's soundness is a lemma against a semantics of SMT-LIB, *and*
an SMT verification condition per rule. "Check it fast" and "justify it in a
proof assistant" are not alternatives — the second is derived from the same
description as the first, and regenerated when the calculus changes.

Writing proofs natively gives you a Lean theorem per proof. This arrangement
gives you a Lean theorem about the *rules*, once, and then every proof that uses
them for free.

The word doing the work is *generated*, and it has never been tested against a
target the compiler was not written for. A second prover backend is that test.

## 7. Analyzability is a property you can design for

Because the fragment is small, tools like this one are possible; because they
are possible, the fragment's own weak checking is fixable. That loop is only
available at this end of the spectrum.

---

# The case for doing it in Lean — but *which* tool?

"Do it in Lean" is not one proposal. The ecosystem is five artifacts, and each
could move independently; separating them is most of the argument, because the
reasons above defend some of them and say nothing about the others.

| artifact | today | "in Lean" would mean | separable? |
| --- | --- | --- | --- |
| the **signature** (`.eo`) | SMT-LIB-shaped text, maintained by solver developers | the calculus defined as Lean inductives and rule schemas | yes |
| the **semantics** (`.eos`) | a second bespoke language, its own compiler | Lean definitions over a fixed SMT-LIB model | yes |
| the **compiler** (`ethos-eoc`) | C++ plugins + a Python driver splicing text into `$MARKER$` templates | a Lean metaprogram elaborating definitions | mostly, after the semantics |
| the **checker** (`ethos`) | C++, fast, unverified | ship the generated Lean checker instead | yes |
| the **proof format** (CPC files) | s-expression steps over SMT terms | Lean terms over a fixed embedding | yes |

## T1. The semantics (`.eos`) as Lean definitions — the strongest candidate

Today the meaning of a symbol is written in a language that exists only to say
it: two configuration sets, four levels of vocabulary that are never written
down in a term, a compiler (`sem_compile.py`) that renders them into a
signature written in a deep embedding, an aggregate table declaring which
generated program each case is spliced into, directives passed between stages as
head comments in generated files, and one obligation — `is_list_nil` — that is
hand-written per operator and compared with nothing.

In Lean, the SMT-LIB model is already a development (logos's `SmtEval`,
`SmtModel`), and a calculus's semantics would be a function from its term
language into that model. The four levels become types. The aggregate table
becomes pattern matching. `sem_compile.py` disappears. The `is_list_nil`
obligation becomes something with a type — a field, or a lemma — rather than a
predicate nothing checks.

**What it costs.** The fast checker's model-smt stage consumes the deep
embedding, and the SMT-LIB and SyGuS backends consume it too, so this needs
either extraction from Lean into those, or an admission that verification
conditions come from the Lean side by another route. And writing a calculus's
semantics would demand Lean fluency where it currently demands `.eos` fluency —
which is not obviously the harder of the two, but is a different population.

**It does not touch argument 1.** The signature stays `.eo`, SMT-shaped, owned
by solver developers. This is the one proposal where the case above offers no
defence, which is why we think it is the strongest.

## T2. The compiler (`ethos-eoc`) as a Lean metaprogram

The compiler's architecture is text: eleven templates with holes, blocks emitted
in an order constrained by what names what, and a side channel of `$eoc-`
comments that a Python regex reads back out. A metaprogram that elaborated
definitions instead would have none of those problems, and its output would be
type-checked as it was produced rather than when Lean next runs.

It would still need to read `.eo` — logos already parses the proof format, so a
signature parser is not far-fetched — and the SMT-LIB and SyGuS backends still
emit text either way. Mostly a follow-on to T1: the compiler's main job is
compiling the semantics, so moving the semantics moves most of the compiler.

T1 and T2 together were Noesis's original compiler proposal, with a theorem
relating what the compiler emits to what the definitions say. Eudaimonia has
[parked that work](https://github.com/ajreynol/eudaimonia/blob/942210e/tools/noesis/docs/README.md#parked-the-compiler).
[Noesis's current charter](https://github.com/ajreynol/eudaimonia/blob/942210e/tools/noesis/README.md)
covers verified readers for safe-mode SMT-LIB and CPC.

## T3. Retire `ethos` and ship the generated checker

One implementation instead of two, soundness by construction, and no seams
between a C++ checker and a Lean one to keep in step.

**What it costs, and one cost we had not counted.** Performance, measured once
since (row 4 above): logos is close to ethos on most proofs and far behind on
large ones. The `.smt2` reference check, which would have to move too — and
which is argument 1's sharpest point. And an asset we only noticed by reading
eudaimonia: it builds ethos *alongside* the compiler and cross-checks its
regression proofs against the generated checker. Two independent implementations
disagreeing is a bug report; one implementation is a bug report nobody files.
Retiring ethos deletes that.

## T4. The signature (`.eo`) itself

The maximal proposal, and the one arguments 1 and 2 actually answer. It would
give anoieu's analyzer's whole catalogue for free, and it would move the artifact
solver developers maintain out of the notation they think in, put the reference
seam back behind an unverified translator, and re-target cvc5's emitter.

Worth being precise about, because the SMT-abstraction argument gets used to
defend the *whole* status quo when what it defends is T4 and T5. It says nothing
about T1, T2 or T3.

## T5. The proof format

Separable from everything above: one could keep `.eo` and `.eos` and still have
cvc5 emit Lean over a fixed embedding, or keep CPC proofs and move the entire
toolchain. This is the question the document opened with, and it is the *last*
of the five to be settled, not the first.

## A note on anoieu's analyzer

Under T3 and T5, anoieu is unaffected: it reads signatures. Under T1 and T2 the
eight `TRI` checks go — they compare the legs of the triple, and there would be
no legs to compare — and everything that reads `.eo` stays. Under T4, most of it
stops being necessary. That is a useful way to sort the proposals — and a reason
to distrust anoieu's enthusiasm about exactly one of them.

---

# The general objections

These are about the fragment rather than about any one tool, and are numbered
`O` so as not to collide with the arrangements lettered below.

## O1. The type system gives most of the check catalogue for nothing

Program bodies untyped, matching untyped, `define` bodies never typed, a
program's declared return type unverified, arity unchecked inside a body: every
one of those is a check in anoieu, and every one is a non-question in a
typed functional language. We wrote eight and a half thousand lines to recover
a fraction of what Lean would have given by construction. That is not an argument about
taste; it is a measured cost, and we paid it.

## O2. The `.eos` layer is the tell

The fragment cannot express its own meaning, so a *second* bespoke language
exists to say what its symbols mean — with four levels of vocabulary that are
never written down in a term, its own compiler, its own reference checks, and
(by its own documentation) at least one seam that nothing checks. In a Lean
arrangement the semantics would be ordinary definitions, the four levels would
be types, and the compiler would be unnecessary. When a design needs a second
language to explain the first, that is evidence about the first.

## O3. Termination is the language's job, and here it is nobody's

A Eunoia program may not terminate and nothing checks it; the Lean backend needs
hand-written measures supplied as literal Lean text inside `.eos` files, and a
missing one surfaces when Lean runs, a full regeneration later. Lean checks
termination as a matter of course.

## O4. The narrowness argument cuts both ways

What makes CPC proofs tractable is not that Lean *can* express more; it is that
the emitter does not. An emitter targeting a fixed deep embedding in Lean is
exactly as constrained as one targeting CPC — the freedom to write arbitrary
Lean is hypothetical unless somebody uses it, and a convention plus a linter (in
Lean, where writing the linter is easier) would enforce the same fragment. The
honest version of reason 2 is therefore narrower than it sounds: what we want is
a *fixed* language for proofs, not necessarily a *separate* one.

## O5. So does the interchange argument

Proof terms over a fixed embedding are data too: serialisable, diffable,
checkable by anything that implements the embedding. And the portability we
claim is worth what its consumers make it worth — today CPC has one producer,
and its consumers are ethos and a checker generated from the same source.

## O6. Two implementations is a choice, not a consequence

A checker, a compiler, a generated checker, and a semantics relating them, all
kept in step by hand at the seams. None of that exists in the native
arrangement. The `is_list_nil` predicate — hand-written per operator, required
exactly when the desugar stage forward-declares one, compared with nothing — is
what this cost looks like in practice.

## O7. "A fragment we understand well" is doing a lot of work

We understand it well *now*, partly because this project spent a week finding
out what it means: that matching does not check types, that `eo::define` binds in
parallel, that a `:list` annotation is inert under a plain associative operator.
None of those were written down. Lean's semantics are also documented, also
stable, and maintained by a much larger community with much more at stake.

---

# Six ways to arrange the ecosystem

Each is a coherent whole, not a wish. "Compatible with argument 1" means the
artifact a solver developer writes stays SMT-shaped.

| | authoritative | generated | production checkers | semantics lives in | biggest cost | arg. 1? |
| --- | --- | --- | --- | --- | --- | --- |
| **A** as it stands | `.eo` + `.eos` | Lean development, VCs | ethos | `.eos` | two languages, unchecked seams | yes |
| **B** semantics in Lean | `.eo` | Lean development, VCs, the SMT model for ethos | ethos | Lean | extraction back to the SMT/SyGuS backends | yes |
| **C** compile from Lean | Lean | `.eo`, the fast checker | ethos | Lean | the artifact leaves the solver developers' notation | partly |
| **D** one checker | `.eo` + `.eos` | Lean checker | the generated Lean checker | `.eos` | performance; loses the reference check and the cross-check | yes |
| **E** kernel + elaborator | a tiny core calculus | expansions of the big rules | a small kernel | wherever the kernel's is | proof size; every derived rule needs an expansion | yes |
| **F** no calculus | Lean | — | Lean | Lean | an unverified `.smt2` frontend; no SMT-level artifact | no |

**A, as it stands.** The virtue is that every piece exists and works. The costs
are the ones this document lists: two bespoke languages, a compiler made of text
templates, and obligations passed between tools that nothing compares.

**B, semantics in Lean.** T1 alone. The signature stays where solver developers
can read it; the part that needs types gets them. The open engineering question
is whether the SMT-LIB and SyGuS verification conditions can be extracted from
the Lean semantics as cleanly as they are currently generated from `.eos`.
Noesis's parked compiler proposal would have tested this arrangement in code.

**C, compile from Lean.** Invert the direction of generation: define the
calculus in Lean and emit the `.eo` signature for ethos. Keeps a fast checker
and an SMT-level artifact — but the *maintained* one is Lean, and the SMT-shaped
one is a build product, which is the opposite of where the expertise sits.
Argument 1 is only partly satisfied: solver developers can read the generated
signature but do not edit it.

**D, one checker.** Retire ethos from production and ship what logos proves. The
cleanest story about trust, and it gives up the two-implementation cross-check
that eudaimonia currently relies on. It was blocked on a measurement; the one
since taken says logos itself is too slow on large proofs, but that a verified
checker built for speed is not. Two such checkers now exist, so D's obstacle
is no longer performance but the cross-check it gives up.

**E, kernel and elaborator.** The LFSC-shaped alternative: a minimal core with a
handful of rules, and CPC's rules as macro expansions checked against it, with
an untrusted elaborator doing the expansion. The trusted base becomes very
small, and the Lean development only has to be about the kernel. What it costs
is exactly what CPC's side conditions were designed to avoid: a computation that
a program decides in one step becomes a derivation, and proofs grow accordingly.
Worth stating as a considered option rather than an unconsidered one — the
ecosystem moved away from it, and the reasons should be written down.

**F, no calculus.** The native arrangement, done with discipline: a fixed deep
embedding, an emitter restricted to it, and a Lean-side linter enforcing the
fragment. Everything in the case above about narrowness survives — what does not
survive is the SMT-level artifact and the reference seam, which now depend on a
translator from `.smt2` into the embedding.

**B and D compose**, and their composition is the arrangement we would bet on if
the measurement in T3 came out well: the signature stays the SMT-facing
interface and the proof format, and the entire verification stack — semantics,
soundness, checker — is Lean. Ethos survives as the fast unverified checker used
in the edit loop and as the independent cross-check, which is what it is best at
and what nothing else provides.

---

# What the work since has shown

This account was written when most of the projects it named did not exist.
Several do now. What matters here is what each did to the argument; each
project documents itself at its source, and work still unbuilt is in
[`tools.md`](tools.md).

**A verified checker can be fast** — reason 4, arrangement **D**, open question
5. Two checkers, one in Rust translated to Lean and one written in Lean, now
prove their `correct` sound against logos for the whole calculus, and one has
been timed ahead of ethos on a real corpus. The trade-off reason 4 rested on was
dissolved rather than measured. The rest of the argument is untouched: such a
checker still takes the calculus as its input, so argument 1, the reference
seam and the `.eos` question stand. If anything, an expensive verified checker
is a case for the calculus as a stable interface — reason 3 with something at
stake. Whether Rust or Lean costs less for an efficient verified checker is now
a measurement waiting to be taken.

**The reference seam can be verified on the Lean side** — claim 1, open
question 2. One of those checkers checks assumptions against the `.smt2` input,
with a proof, which was argument 1's sharpest point in favour of ethos.

**A second prover is a second backend, so far only in form** — reason 6. The
same signature compiles to Isabelle/HOL, but with no soundness proof. What the
attempt exposes is a fork: one line of work moves the semantics *into* a
prover, and a second backend needs it *outside* every prover. Both cannot hold
in their strongest forms, and that is open question 3, still undecided.

**Generation manufactures its own oracles** — objection O6. Every generated
checker is an independent second implementation for differential testing. A
baseline fuzzer running across five checkers on 2026-12-04 found nothing
against the generated ones. That is weak evidence that the second
implementations are sound, and none yet that they find defects in the first.

**The template generalizes mechanically, not yet in its proofs** — reason 6.
As read in September 2026, [eudaimonia](https://github.com/ajreynol/eudaimonia)
builds a checker, regressions and documentation from any signature and
semantics, and generates the correctness development only as stubs. Its own
blocker, extracting the invariant core, is the seam arrangement **B** addresses
from the other end. Two efforts reaching one boundary is the best evidence here
that the boundary is real.

**Investment is accruing on the Lean side** — question 3. Verified rewriting is
now being built against logos's Lean semantics, and every such artifact makes
moving the semantics out of Lean dearer. Each expensive thing built against the
signature and its semantics raises the cost of changing them, which argues for
settling questions 1 and 3 before more is built rather than after.

---

# What both columns agree on

Reading them together, the disagreement is narrower than "calculus or Lean".

Nobody in either column wants a solver to emit unconstrained tactic scripts, and
nobody wants rule soundness to go unjustified. Both columns want a fixed
language for proofs and a proof assistant somewhere in the arrangement. What
they disagree about is **which artifact is authoritative and which is
generated**:

- The calculus column says the SMT-level signature is authoritative — because it
  is what solver developers write and read, because it is what the reference
  check compares a proof against, and because the Lean development can be
  generated from it.
- The Lean column says the Lean development should be authoritative — because
  then the type system does the checking anoieu now does by analysis, the
  semantics needs no second language, and termination is not a hand-written
  attribute.

Which suggests the productive question is not *whether* to have a calculus, but
**where its definition should live and which direction the generation runs** —
arrangement **C** against arrangements **A**, **B** and **D** — and, separately,
whether `.eos` in its current form is the right way to say what a symbol means,
or whether that half specifically belongs in Lean while the signature stays as
the SMT-facing interface, which is arrangement **B**.

That last one seems, to us, the most likely place a real improvement is hiding,
and eudaimonia's roadmap arrives at the same seam from the other side.

---

# Where anoieu sits in this

Squarely on one side, and it should be said plainly: anoieu is an argument for
the narrow-fragment position, and also an admission that the position is not
free. A fragment small enough to analyze exhaustively is only better than a
language that checks itself *if the analysis actually exists*. Every check in
anoieu's [`anoieu_analyzer/checks.md`](https://github.com/ajreynol/anoieu/blob/main/anoieu_analyzer/checks.md)
is something a type system would have given for nothing.

---

# Open questions

1. **Direction of generation.** Signature → Lean (**A**, **B**, **D**) or
   Lean → signature (**C**)? logos is already a generated deep embedding; the
   question is which end is the source.
2. **Could the `.smt2` → Lean translation be eliminated or verified?** If it
   could, argument 1's sharpest point — the reference seam — loses much of its
   force, and the native arrangement gets a lot more attractive.
3. **Should `.eos` be Lean?** Keep the signature as the SMT-facing artifact,
   write the semantics as Lean definitions, generate what the SMT backend needs
   from those. Would that keep argument 1 and dissolve objection O2? It is
   arrangement **B**, the subject of Noesis's parked compiler proposal.
   What would a second proof assistant read? The Lean-specific semantics in
   **B** and iogos's Isabelle/HOL target expose that portability question.
4. **Where is the line between a rule and a side condition?** Every computation
   moved into a program is work not proved, and work whose meaning must be
   modelled somewhere.
5. **How much does the fast checker actually buy?** Measured once: ethos is far
   ahead of the generated Lean checker on large proofs, and behind a verified
   checker built for speed. The question has become whether a verified checker
   can replace ethos, and one run on one machine does not answer it.
6. **Was the kernel-and-elaborator arrangement (E) rejected, or just left
   behind?** The ecosystem came from LFSC; the reasons for moving away from a
   tiny kernel with expandable rules are worth writing down while people still
   remember them.
7. **Where is the line between the invariant core and what a signature
   contributes?** eudaimonia's blocker and arrangement **B**'s design question
   are the same question, and euthyna cannot advise logos on modularizing
   without answering it as well. Whoever answers it answers all three.
8. **What is a well-formed signature?** Unanswered in the language itself, and
   the answer decides whether the weak checking is a bug or a deliberate trade.
9. **Would a second producer change the calculus?** CPC is shaped by cvc5. A
   second one would show how much of it is *the* calculus and how much is one
   solver's habits.
10. **Is the ceiling real?** What reasoning has cvc5 wanted to emit and been
    unable to express as rules?

# What would change our minds

- **A measurement** showing the generated Lean checker is fast enough on
  solver-scale proofs, or **a verified checker that is fast by construction**.
  Reason 4 goes, and with it much of the case for a separate C++ checker.
  **The second has happened**, twice (see
  [what the work since has shown](#what-the-work-since-has-shown)). What is
  left for ethos is the reference check, which one verified checker now also
  does with a proof, the cross-check, and the edit loop. This page has not yet changed its mind
  to match, which is the part a reader should push on.
- **A correspondence between the embedded semantics and Lean's own
  logic.** The
  arrangement would then have a consumer that is a proof rather than a checker,
  which is a kind of consumer it has never had, and objection O5 would need
  rewriting.
- **The semantics and the compiler in Lean, with the signature left
  alone.** Objections O2, O3 and O6 would be answered by moving rather than by
  defending, and if that half moves cleanly the case for keeping the other half
  has to stand on argument 1 by itself.
- **A verified or eliminated `.smt2` frontend for the Lean side.** The strongest
  concrete argument in column one is the reference seam; close it and the
  balance shifts.
- **A Lean-side calculus definition** from which the fast checker is generated as
  well as the soundness development, without losing readability for the people
  who maintain the signature. Reason 6 inverts.
- **A second prover backend turning out to be a rewrite.** If a second
  proof assistant cannot be reached without redoing the semantics by hand, then
  reason 6's *generated* is doing less work than it claims, and the Lean
  development is a project the arrangement carries rather than a by-product it
  derives.
- **Evidence that signature authors trip over the fragment's subtleties more
  often than Lean users trip over Lean's.** Objections O1 and O7 would outweigh
  the case.
- **A calculus growing without bound** to keep up with the solver. The ceiling
  becomes the deciding cost.

# An experiment that would settle more than an argument

Take ten CPC rules of different shapes — one with a premise list, one with a
side condition doing real computation, one over bit-vectors with dependent
widths, one binder rule. Write them twice: as they are, and as a Lean deep
embedding with the same soundness statement. Then compare, on the same terms:
lines written, what each catches before it runs, what each catches only at use,
who on the team could maintain it, and how long checking takes for a real proof
using them.

Most of the disagreements above are empirical, and only one of them has been
measured — by a project this page described before it existed.
