# Why a proof calculus, and not just Lean

*The account of [ynoia](../README.md), a child project under
[`docs/policy.md`](../../../docs/policy.md): read-only, advertised, and not part
of what this repository ships. It decides nothing and commits nobody. anoieu is
a participant in this argument rather than a referee — it exists because one
side of it is right — and where that shows, it is meant to.*

> **Internal note.**
>
> Tracked, so that it has a history and can be argued with in review — but
> deliberately not linked from any index outside this project, because it
> is a working argument rather than a published position, and nothing in the
> tool depends on it. Its purpose is to have the case written down well enough
> to argue with — with the ethos, cvc5 and logos people, and with ourselves — so
> that the reasons for the arrangement are examined rather than inherited. Both
> columns are meant to be read: where the argument against is stronger, it says
> so. Link it from an index only if it becomes something to publish.

## Who this is for

**A researcher who intends to start a new tool initialized from this
ecosystem.** That is the audience, and naming it is most of what this page has
been missing: everything below is the argument such a person needs in order to
know *what arrangement they would be building into*, before they take a name and
write a README.

You are in the right place if you are asking whether the arrangement this
ecosystem has chosen is the right one to extend, what a new tool would sit on
top of, and which of the open questions is worth a project. You are in the wrong
place if you want to know what the existing tools do — that is each tool's own
front page — or what this ecosystem owes anybody, which is a different question
kept in a different directory.

**What to do with it**, in the order that costs least:

1. Read the case and the case against. The arrangements are laid out fairly and
   where the argument against is stronger it says so; a page that only argued
   one way would be worth nothing to somebody deciding.
2. Then [`tools.md`](tools.md) — the tools that do not exist, in priority order,
   each with the argument for its position rather than a wish list.
3. Then the [glossary](../../../docs/glossary.md), the authoritative name register,
   and the [naming arguments](tools.md#arguing-about-names). **Check the trees as
   well as the glossary**: a missing entry does not mean a name is unused.
4. Then `eo_init`, which
   writes a new repository's README from the register and complies with nothing
   else on purpose.

## Research here is not slowed by ethics

**Deliberate, and worth stating because the two are easy to confuse.** How this
ecosystem conducts itself is governed **higher up** — by the kernel that says
what the work is for, and by the two child projects that ask what standard we
are held to and what we do about one situation at a time. **None of that gates
this page.**

The reason is not that research is exempt from scrutiny. It is that **an
argument commits nobody and reaches nobody**: there is no conduct inside an
account for a rule about conduct to govern. Every brake this ecosystem has
applies at the point where something is *done* — published, sent, adopted, asked
of somebody who did not ask us. Nothing on this page does any of those.

So the account runs at whatever speed it runs at, and it is meant to be
argumentative, wrong in places, and revised. **What is governed is acting on
it**, which is a separate question, answered in a separate directory, by people
who are not this page.

## What is actually established

**Read this before the argument.** What follows the assessment is eleven hundred
lines of case and counter-case, and the single most useful thing to know about
it is stated in the document's own last sentence rather than its first: **most
of the disagreements below are empirical, and almost none of them has been
measured.** That belongs at the top.

| the claim | what stands behind it | what would settle it |
| --- | --- | --- |
| **1 — the proof and the problem are in one language** | **A feature that exists and does what the argument says.** ethos's `(reference "problem.smt2")` parses the benchmark and refuses any `assume` that is not one of its assertions. This is the strongest claim here and the only one resting on a mechanism a reader can go and run | nothing; it is established. Whether the seam could be *verified* on the Lean side, open question 2, now has a first answer: kairos's `--reference`, added by 2026-12-04, proves that an accepted assumption is an assertion of the `.smt2` input, leaving its reader of the input trusted |
| **2 — a narrow fragment is analyzable** | **Evidence in anoieu's tree**: 64 checks and an analyzer of about eight and a half thousand lines as read on 2026-09-19, and a desugarer validated case by case against the real parser | it is evidence about *this analyzer*, not about the language. A second analyzer, or an analyzer of a wide fragment failing where this one succeeds, would make it about the language |
| **3 — the proof is data, not a program** | **Argued.** The counter, that a calculus moves too, is stated and not resolved | a case where a CPC proof survived a change that would have broken an equivalent Lean proof, or the reverse |
| **4 — enormous proofs make the fragment's cheapness decisive** | **One measurement, not ours.** [pathos's documents](https://github.com/daniel-larraz/pathos/blob/main/docs/pathos-cpc.md) record a run on 2026-11-18, one machine, one run each, on 400 cvc5 proofs: ethos 31.6 s in all, logos's generated Lean checker 880.9 s with 6 timeouts, and the verified `pathos` 10.8 s. On the 376 every checker decided, ethos and logos were close (28.7 s and 26.8 s); the gap is in the tail, where logos recomputes shared subterms | a second run by somebody else, and kairos's row in it. Below |
| **6 — the Lean side is generated rather than chosen** | **True of the pipeline as built**, and untested as an *independence* claim | `iogos` — a second prover — which **now exists** as an associate repository, vetted 2026-09-17: an Isabelle/HOL checker compiled from the same CPC signature, whose own front page warns it is a research scaffold with no soundness proof. So the independence claim is being tested rather than untestable, and until that development says something, "generated rather than chosen" is still a fact about one backend |
| **O2 — the `.eos` layer is the tell** | **Argued, and conceded**: this is where the arrangement's own case is weakest, and the document says so | `noesis`, now a child project in eudaimonia and not yet landed |
| **arrangements A–F** | **Laid out fairly. None costed.** No estimate of what moving to any of them would take | any one of them costed by somebody who would have to do it |
| **the named projects** | **One does not exist** — elenchos. Two that ynoia did not name now bear on them: **kairos**, recorded as a member on 2026-11-22, makes pathos's bet in Lean, and **telos**, recorded as a member on 2026-11-14, builds verified rewriting against logos's semantics. **Six have been started**, all documented at their sources: `pathos`, a candidate in a repository of its own, `euthyna`, `noesis` and `hermeneia` in eudaimonia, `mimesis` in eunoia, and `iogos` as a repository of its own on an associate footing. The register of the rest, in priority order, is [`tools.md`](tools.md) | another one being started |

### The one measurement that is runnable today

**Since taken, by somebody else — see the table's row 4.** Pathos's harness,
`scripts/compare-logos`, timed ethos, logos and pathos on the same proofs on
2026-11-18. What follows was written before that, and is kept because its point
stands: one number settled more than this page's argument had. The number says
reason 4 is right about the generated Lean checker on large proofs and wrong
that a fast checker has to be unverified. Kairos plans to add its row with the
same harness; it is not in the table yet.

**Reason 4 is the load-bearing argument for keeping a separate fast checker in
production, and it is the one with nothing behind it.** Open question 5 names
exactly what is missing: ethos against the generated Lean checker, on the same
proofs.

**Every piece of that is already on the machine this was written on.** ethos
builds and runs. logos builds and produces `logos` and `logos-native`. Real CPC
proofs are committed in logos's own regression tree, and anoieu has a script
for harvesting more. Nothing has to be written, funded or waited for —
what is missing is somebody spending an afternoon and reporting a number,
including the number that would embarrass the argument.

**The smallest honest version**: a handful of committed proofs, both checkers,
wall-clock and peak memory, reported with the machine and the build flags,
stated as a first measurement rather than a benchmark. A crude number honestly
described settles more than a careful argument, and this document currently has
eleven hundred lines of the second and none of the first.

### On the balance this document has struck

**It has drifted abstract, and the shape of the drift is visible in the table
above.** The rows with real support are the ones about mechanisms somebody
built and ran; the rows that are argued are the ones about what would happen if
things were arranged differently. The second kind is cheaper to produce and
reads as more impressive, which is the same asymmetry this ecosystem has been
told about from outside in a different context.

**The correction is not less argument. It is one number.** Reason 4 is where the
argument is loudest and the evidence thinnest, so it is where a measurement buys
the most, and it is the one that is free.

## Maintaining this page

**A project that launches stops being documented here.** Its description is
deleted — not marked stale — and it documents itself at its source; what is left
behind is one line saying where it went. Whatever argument this page was making
*with* it stays, because the argument is what this page is for.

## How the numbering works

Five schemes run through this document and nothing has said so until now:

| scheme | what it labels |
| --- | --- |
| **1–7** | reasons *for* the calculus |
| **T1–T5** | the candidate things to do in Lean instead |
| **O1–O7** | general objections, to either side |
| **A–F** | the six coherent arrangements of the ecosystem |
| **1–10, under *Open questions*** | what is unsettled. These are separate from the reasons and share their numbers, which is a wart |

Named projects are not numbered. Elenchos, which does not exist, is registered
in [`tools.md`](tools.md). The ones that have since been started are not on that
page and document themselves at their sources; `pathos` and `iogos` are two of
them, and their sections below are kept because the arguments they carry are
still open.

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
most worth testing — and Pathos, below, is an attempt to make it moot by
building a checker that is fast *and* verified.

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
target the compiler was not written for. Iogos, below, is that test.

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

T1 and T2 together, with a theorem relating what the compiler emits to what the
definitions say, is Noesis, now a child project in eudaimonia.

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
give this analyzer's whole catalogue for free, and it would move the artifact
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

## A note on this analyzer

Under T3 and T5, anoieu is unaffected: it reads signatures. Under T1 and T2 the
eight `TRI` checks go — they compare the legs of the triple, and there would be
no legs to compare — and everything that reads `.eo` stays. Under T4, most of it
stops being necessary. That is a useful way to sort the proposals — and a reason
to distrust our enthusiasm about exactly one of them.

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
Noesis is the project that would build it, and settle the question by answering
it in code.

**C, compile from Lean.** Invert the direction of generation: define the
calculus in Lean and emit the `.eo` signature for ethos. Keeps a fast checker
and an SMT-level artifact — but the *maintained* one is Lean, and the SMT-shaped
one is a build product, which is the opposite of where the expertise sits.
Argument 1 is only partly satisfied: solver developers can read the generated
signature but do not edit it.

**D, one checker.** Retire ethos from production and ship what logos proves. The
cleanest story about trust, and it gives up the two-implementation cross-check
that eudaimonia currently relies on. It was blocked on a measurement; the one
since taken says logos itself is too slow on large proofs, and that pathos is
not. Pathos and kairos remove the trade-off rather than measure it, and both
now exist: pathos in Rust, and kairos, D's own candidate, generated from CPC
in Lean and proved to accept only what logos accepts.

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

# Three projects that change the picture, one of which does not exist

**Elenchos** is a code name with no repository and no line of code. **Pathos is
a repository**, recorded as a candidate, and left [`tools.md`](tools.md) on
2026-11-24. **Iogos is a repository**, on an associate footing since 2026-09-17, and
it left [`tools.md`](tools.md) the next day under the rule that a tool leaves
that page when it exists. Five others named here have also **been started** and
document themselves at their sources: **euthyna**, **noesis** and **hermeneia**
in eudaimonia's tree, **mimesis** in eunoia's. **Kairos**, which this page never
named, joined as a member on 2026-11-22 and is discussed under Pathos, whose
bet it repeats in Lean.

**The argument stays, the specification goes.** The started projects'
descriptions have been deleted from this page and they are referred to below
wherever they carry an argument. Pathos and Iogos keep sections rather than
descriptions for that reason: what Pathos carries is the trade-off it has now
dissolved, with kairos beside it, and what Iogos carries is the fork with noesis, which no repository
existing has settled.

The three are named here because the costs and open questions above are stated
relative to what exists today, and each of these would move a different one. Writing down what they *would* change is also the cheapest way
to notice which of today's arguments are about the arrangement and which are
merely about its current state.

## Pathos — an efficient verified proof checker

*Built, for the full CPC.* [The repository](https://github.com/daniel-larraz/pathos)
holds `pathos`, a checker for CPC alone compiled by ethos's `rust-meta` stage.
Its README, read at `4b480a3` on 2026-12-05, states a theorem proved with no
`sorry`: when the compiled checker answers `correct`, the assumptions are
unsatisfiable as logos defines it, with every one of the checker's 1,134
programs proved. On 2026-11-24 the theorem covered only CpcMini, logos's
five-rule calculus. Partial correctness only: `incorrect`, `incomplete` and
non-termination carry no guarantee. The same repository has `pathos-eo`, a
Rust replacement for ethos, which is not what is verified. What follows was
written about what finishing would settle, and is now about what it has.
It continues the line the ecosystem names itself along — ethos and logos are two
of Aristotle's three modes of persuasion, and pathos is the third.

The ecosystem currently offers a choice between two half-answers: ethos is fast
and unverified, and the generated Lean checker is verified and unmeasured. A
checker that is both would not be a compromise between them; it would remove the
question.

**What it settles.** Reason 4 — machine-generated proofs are enormous, and the
fragment is what makes checking them cheap — is the load-bearing argument for
keeping a separate C++ checker in production, and open question 5 admitted that
nobody had measured it. Pathos is an attempt to *dissolve* that trade-off rather
than to measure it. It has landed, so:

- arrangement **D** becomes viable, since its only stated blocker is the
  measurement;
- T3's cost list shrinks to the reference check and the cross-check, both of
  which are addressable on their own;
- the trusted base becomes the Lean kernel, the front end, the translation from
  Rust to Lean (Charon and Aeneas), the stated assumptions about the number
  library, the Rust toolchain and the statement, rather than a C++ program about
  which nothing is proved.

**What it does not settle.** A verified checker still checks *a calculus*, so the
signature and its semantics remain its inputs, and argument 1, the reference
seam and the `.eos` question are all untouched. Pathos is orthogonal to
arrangements **B** and **C** — which is worth saying, because "we are building a
verified checker" is easily heard as "the rest is settled", and it is not.

**Where the difficulty sits.** Efficiency in a verified setting comes from the
data structures whose invariants are the hard part of the proof: hash consing,
term sharing, mutable state, and the tricks that make matching cheap. That is
the reason "efficient" and "verified" have historically been alternatives, and
it is where the work would go.

**Kairos takes the same bet in Lean.** [Its repository](https://github.com/ajreynol/kairos),
as the [glossary](../../../docs/glossary.md#kairos) records it on 2026-11-22,
holds a CPC checker generated from CPC by its own `ethos-eoc` stage, with
hash-consed terms and cached side conditions, and a machine-checked proof that
it accepts only what logos accepts, for all 616 of CPC's rules with Lean's
standard axioms only. By 2026-12-04, its README says, it also has an
executable, `lake exe kairos`, reading proofs with logos's parser. Its trusted
base leaves out pathos's Rust-to-Lean translation and Rust toolchain, at the
cost of whatever speed compiled Lean gives up. It also does what logos does
not: `--reference` checks the assumptions against the `.smt2` input, with a
proof that an accepted assumption is an assertion — the seam of argument 1,
verified on the Lean side. **Two attempts at the same artifact are the
comparison this section lacked.** Kairos plans to run pathos's harness. Once
both checkers are timed on the same proofs, the question of whether Rust or
Lean costs less for an efficient verified checker becomes a measurement. On
2026-12-04 anoieu fuzzed both, with `pathos-eo`, beside ethos and logos (about
31,000 cases). It found nothing against the three, and kairos said `correct`
only where logos did.

**And a consequence for this argument.** A verified checker is an expensive
artifact, and expensive artifacts want a stable interface to be built against.
That is a point *for* the calculus as a fixed input — reason 3, restated with
something concrete at stake.

## Iogos — logos in a second proof assistant

*The name is `logos` with its initial swapped: the **L** of Lean for the **I** of
Isabelle. It is the one joke in the register and it earns its place, because the
whole of the project's scope is in the substitution — everything else stays the
same, and that is exactly the claim being tested.*

*Started, and a long way from done.* An Isabelle/HOL backend for `ethos-eoc`,
and the logos development redone against it: the same calculus, the same
semantics and the same soundness argument, carried by a second kernel. The
repository exists and holds a generated checker; its own front page says there
is **no soundness proof** and that nothing in it should be relied on. So what
follows is still about what the project would establish, not about what it
has.

**What it tests.** Reason 6 — the Lean side is generated rather than chosen — is
what lets the arrangement claim a proof-assistant justification as a derived
artifact rather than as a second project. Iogos is the falsification test for
that claim, and it is eudaimonia's test on the other axis: eudaimonia asks
whether a second calculus is a second pair of files, iogos asks whether a second
prover is a second backend. The two answers are independent, and neither is
known.

**What it buys if it works.**

- *Two kernels.* A calculus sound in Lean and in Isabelle rests on neither
  prover's kernel, library conventions or embedding in particular. For an
  ecosystem whose whole pitch is trust, a second independently elaborated
  development is a larger increment than any one proof in either.
- *It makes the semantics prover-neutral by force.* Today `.eos` leaks its
  target: a termination measure is carried as literal Lean text inside a
  semantics file, and this analyzer has a check for one that names a program no
  longer there ([TRI0007](https://github.com/ajreynol/anoieu/blob/main/anoieu_analyzer/checks.md#tri0007)) because nothing else compares
  them. A second backend cannot be built without separating what the semantics
  says from how Lean says it — the boundary noesis has to draw, arrived at from
  a third direction.
- *A second consumer of the semantics.* Not the second *producer* objection O5
  asks for, but the first consumer that is not downstream of Lean, which is the
  half of the interchange claim that has never been exercised.
- *A route to arrangement D with precedent.* Extracting a checker from an
  Isabelle development into SML is a well-travelled path — CeTA, the certified
  termination-proof checker, is the closest analogue in another community —
  which puts iogos adjacent to Pathos rather than orthogonal to it.

**Where it pulls against noesis, which is the part worth writing down.** Noesis
moves the authoritative semantics *into* a prover. Iogos needs it *outside*
every prover. Both cannot hold in their strongest forms. If `.eos` becomes Lean
definitions, a second prover reads either a translation of them — trusted and
unverified, which is the kind of seam this document exists to complain about —
or nothing, and iogos becomes a rewrite rather than a backend. If the semantics
stays a prover-neutral description, objection O2 stands and noesis is not
available. That is a sharper form of open question 3 than the way it is asked
there, and it wants deciding before either project is started rather than after.

**Where the difficulty sits.** Eunoia's types are dependent where SMT-LIB's are
— `concat : (-> (BitVec n) (BitVec m) (BitVec (eo::add n m)))` is an ordinary
declaration in CPC — and a Lean embedding can follow that shape directly.
Isabelle/HOL cannot: widths would become fields with well-formedness side
conditions carried through every operation, which is not a translation of logos
but a redesign of the part of it that is hardest to get right. The rest is more
tractable than it looks — 591 near-identical per-rule obligations are the
workload Isabelle's automation was built for, and if they go through easily that
is itself a measurement about how much of the development is boilerplate.

## Elenchos — differential fuzzing as a derived artifact

*A code name, for work not yet started.* ἔλεγχος is cross-examination: the
Socratic move of testing a claim by producing the case where it fails, which is
what a differential fuzzer does to two checkers that claim to agree.

Elenchos would be a research-quality fuzzer for the ecosystem's checkers, and
the reason it belongs in this document rather than in a tool's issue tracker is
the observation it rests on: **this arrangement manufactures its own second
implementation.** Reason 6 says the Lean side is generated. A generated checker
is also an *independent* checker — different language, different author,
different bugs — so every calculus the pipeline compiles arrives with an oracle
attached, and differential testing gets cheaper the more the ecosystem invests
in generation rather than more expensive. Nothing in either column has tested
that.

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

**What exists today.** The baseline: [`fuzzing.md`](https://github.com/ajreynol/anoieu/blob/main/anoieu_fuzz/fuzzing.md), in this
repository, which has none of the above and is deliberately the floor —
grammar-directed generation, mutation of a seed corpus, three verdict-level
oracles, and no instrumentation anywhere. It is worth having partly for what it
finds and partly because a floor is what makes "research-quality" a measurable
claim rather than an adjective.

## What the six mean for the argument above

*Six were named and three are described above; `euthyna`, `noesis` and
`hermeneia` are documented at their sources now. They stay in this section
because the argument still turns on them.*


Two of the cost columns are dated rather than wrong. Arrangement **D** was
blocked on a measurement that Pathos has since replaced with an artifact, and a
measurement besides, and reason 4's folklore status matters much less now that
the trade-off it rests on has been dissolved twice.

They do not point the same way, which is worth being explicit about. Pathos
improves the *checker* and touches nothing else. Elenchos improves nothing and
takes the arrangement's own by-product — a generated second checker — as an
instrument for testing the first, which is the only one of the six that would
pay for the generation column in a currency other than trust. Hermeneia makes
the semantics question more consequential — and is easier the more of the
semantics lives in Lean. Euthyna changes nothing about the arrangement at all:
it takes the largest artifact in it as a subject, and would be the first attempt
to say what the generated half would have to look like for a person to maintain
it. And noesis and iogos both move where the semantics is *defined*, in opposite
directions: into a prover, or out of every prover. A team with effort for one
project is choosing between making the arrangement's weakest artifact strong,
turning its by-product into an instrument, making its strongest artifact reach
further, making its largest one tractable, and settling where the semantics
lives — and only the last of those is a fork rather than an increment.

What all six share — the three above and the three that have launched — is that
they are expensive things built *against* the signature and the proof format, and each one that gets built raises the cost of
moving those. That is an argument for settling questions 1 and 3 — where the
calculus is defined, and whether `.eos` should be Lean — before rather than
after. Noesis and iogos are the two that would settle question 3 instead of
accruing against it, which is the argument for doing one of them first, and for
deciding which one before either is started. Noesis started without that
decision having been made.

**Telos, which none of the six anticipated, has added to that cost on one
side.** Recorded as a member with its own repository on 2026-11-14, it began
as a research child of eschaton and now holds Lean ports of cvc5's rewriter and preprocessing passes, each step a CPC rule checked by
logos or a method proved equivalent to one under logos's semantics. That is a
second expensive artifact built against the semantics *as Lean defines it*,
which strengthens arrangement **B** in practice before anybody has decided it in
principle, and makes question 3 dearer to answer the other way.

---

# Three proposals for concrete deliverables

The first two were recorded at the maintainer's request on **2026-09-21**, the
third on **2026-12-05**. These are proposed tools, with candidate names and a
first deliverable; none has been started or assigned a home. Their priority is in [the tool register](tools.md).
The names were checked against the glossary and available neighboring trees;
the suggestions reserve nothing.

## Bebaiosis — checking SAT witnesses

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

## Aphairesis — reducing CPC proofs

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

## Eikon — a faithful port of cvc5 to Rust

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

# What eudaimonia says about all this

[eudaimonia](https://github.com/ajreynol/eudaimonia) is the arrangement with the
calculus taken out: bring a signature and a semantics, get a Lake project with a
checker, its proofs, its regression suite and its documentation. It is the
falsification test for the claim `ethos-eoc` makes about itself — *a second
calculus is a second pair of files, not a change to the tool* — and its status
is the most informative thing in this document, because it says which half of
that claim is currently earned.

**What is done** (per its `TODO.md`, which is more current than its README's
status paragraph): fetching and building the compiler, driving it over a
signature and installing what it publishes, preserving hand-written per-rule
proofs across a regeneration, a `--check` mode that installs into a throwaway
copy and diffs, signature caching, a signature-independent parser library
vendored into each generated project and wired to the correctness statement, a
calculus profile, and ethos built alongside as a reference checker whose verdicts
are cross-checked against the generated one.

**What is not**: the correctness development itself. The core checker proof
(~3,000 lines in Logos), the side conditions (~257), the soundness theorem
(~1,063), the per-rule proofs (591 files), and the shared rule-support lemmas
are all generated as *stubs describing what belongs in them*. So the mechanical
pipeline generalizes and the proofs do not — yet.

**Three things it buys the argument.**

*It makes the signature a reusable input format.* The artifact that gets reused
across calculi is the SMT-level description, not the Lean. That is the
structural case for keeping the `.eo` layer, and it is stronger than any
aesthetic argument about notation: something already depends on it in a way that
a second calculus exercises.

*It gives the format a second consumer* — partially. Not a second producer, but a
second thing that reads a signature and does something non-trivial with it,
which is the weaker half of the interchange claim in reason 3.

*It preserves two implementations on purpose.* Its section 4d builds ethos next
to the compiler and cross-checks the regression proofs, and records the one
asymmetry (ethos has no SMT-LIB semantics, so there are questions it cannot
answer). This is the concrete asset arrangement D would delete.

**And two things it reveals about the cost.**

*The signature contract is checked late, and against the artifact.* Its README
specifies what a calculus must provide: a binary `and`, `and` translated to
`SmtTerm.and` by the semantics, and the Bool literals — plus, *only for calculi
whose rules gather `:list` premises with `and`*, that `and` be declared
`:right-assoc-nil true`. That last one is explicitly not a core requirement, and
a calculus without such rules needs no nil at all; `examples/hello` is one. (An
earlier draft of this document quoted it as universal. It is not, and the
correction is the point: a requirement stated in prose is a requirement that
drifts.)

`install/install-<calc>.sh` does check all of it — against **what the compiler
emitted**, because "the name an operator compiles to need not be its spelling,
and the attribute is only visible in what it generates". So the gap is not that
nothing checks it; it is that the check runs after a checker has been generated,
reads the output rather than the input, and can therefore only report what a
signature *became*. Answering the same questions from the signature and its
semantics — before anything is generated, in terms the author wrote — is
[eud-1](https://github.com/ajreynol/anoieu/blob/256939e1fb03/docs/reports/reports.md#eudaimonia--the-template-for-other-calculi),
pinned because that ledger was retired on 2026-09-19.

*Its calculus profile has answers that are declared rather than verified.* Seven
questions; five checked against what the compiler emitted, two recorded on
trust — and its own note that `value-ordering` is declared "and that is a
finding", because `SmtValueOrder.lean` is identical between `Cpc` and `CpcMini`,
so the compiler emits the same ordering whatever the signature says. A related
measurement: `examples/hello` declares three constants and one rule, and 370 of
its 2,395 generated lines — 15% — are datatype and literal machinery it cannot
use. Both are the same underlying fact: pieces of the "template" are fixed where
the claim says they are derived. Both were also measured by hand, on one
example, once, and dead weight of that kind is what euthyna would be pointed
at.

**What it points at.** Its own blocker for generalizing the proofs is to
*"stabilize the SMT-LIB model as a fixed base that signatures extend"* and to
*"extract the invariant core"* — separating what is calculus-independent from
what a signature contributes. That is the same seam arrangement **B** addresses,
approached from the other end. Two independent efforts arriving at one boundary
is the best evidence in this document that the boundary is real and currently in
the wrong place.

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

Squarely on one side, and it should be said plainly: this tool is an argument for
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
   arrangement **B**, and Noesis is the project that would answer it by
   building it. And if it should: what does a *second* proof assistant then
   read? Noesis and iogos pull opposite ways on that, and the fork is the
   sharper question.
4. **Where is the line between a rule and a side condition?** Every computation
   moved into a program is work not proved, and work whose meaning must be
   modelled somewhere.
5. **How much does the fast checker actually buy?** Measured once, in pathos's
   documents on 2026-11-18: ethos is far ahead of logos on large proofs and
   behind the verified `pathos`. With pathos and kairos both proved, the
   question has become the one this item predicted: not "which of the two do
   we keep" but whether a verified checker can replace ethos. One run on one
   machine is not yet an answer to that.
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
  solver-scale proofs, or **a verified checker that is fast by construction**
  (Pathos). Reason 4 goes, and with it much of the case for a separate C++
  checker. **The second has happened**, twice: pathos is proved and timed
  ahead of ethos on one corpus, and kairos is proved and runs. What is left
  for ethos is the reference check, which kairos now also does with a proof,
  the cross-check, and the edit loop. This page has not yet changed its mind
  to match, which is the part a reader should push on.
- **Hermeneia: a correspondence between the embedded semantics and Lean's own
  logic.** The
  arrangement would then have a consumer that is a proof rather than a checker,
  which is a kind of consumer it has never had, and objection O5 would need
  rewriting.
- **Noesis: the semantics and the compiler in Lean, with the signature left
  alone.** Objections O2, O3 and O6 would be answered by moving rather than by
  defending, and if that half moves cleanly the case for keeping the other half
  has to stand on argument 1 by itself.
- **A verified or eliminated `.smt2` frontend for the Lean side.** The strongest
  concrete argument in column one is the reference seam; close it and the
  balance shifts.
- **A Lean-side calculus definition** from which the fast checker is generated as
  well as the soundness development, without losing readability for the people
  who maintain the signature. Reason 6 inverts.
- **Iogos turning out to be a rewrite rather than a backend.** If a second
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
