# Glossary

The dictionary of Eunoia’s project names, footings, and distinctive concepts,
and **the authoritative name register for the ecosystem**. This page records
names in use, what they mean, and which work they identify.
Each entry gives its kind and part of speech; project names give their footing
or parent. Statuses and assessment terms describe conditions, activities, or
judgements, not tools or projects.

**Maintained by the president of Eunoia**, who keeps the definitions current under
[LAW 5](laws.md#law-5--keeping-the-shared-documents-current-and-short).

Ynoia [argues about names](../tools/ynoia/docs/tools.md#arguing-about-names)
and proposes alternatives; it keeps no separate register and reserves no names
by proposing them. When a name enters use, the president records it here with
its meaning and source.
Absence from this page is not proof that a name is free: check the project
trees as well. The [inventory](../scripts/ecosystem/ecosystem.json) remains the
authority for membership and checkout locations; keep project labels here in
step with it.

Keep entries alphabetized without regard to case, spaces, or punctuation.
Include every existing child project, advertised or unadvertised, checking
the parent trees as well as the [inventory](../scripts/ecosystem/ecosystem.json).
Omit unused or merely reserved names, command and configuration identifiers,
operational protocols, AI and session-management terminology, and ordinary
English used in its usual sense. Locally named procedures belong in their
working documents, not this dictionary. Give a short definition and a source,
and distinguish an existing research project from an implemented tool.

Project descriptions and labels reflect the inventory and available project
READMEs read on **2026-09-17**. Including an unadvertised child here does not
change its listing preference. The linked sources govern their subjects;
outside projects listed for comparison did not ask to be measured and owe the
ecosystem nothing.

The eunoia repository and its children mimesis and sapheneia were rechecked on
**2026-09-19** at eunoia `302af2c`. ethos-eoc was rechecked on **2026-11-05**: the
compiler has been on ethos's default branch since #229.

## A

<a id="anoieu"></a>
**anoieu** (Eunoia member; *proper noun*): The static analyzer, fuzzer, findings
system, and policy checker. Its name is [Eunoia](#eunoia) read backwards.
[Repository](https://github.com/ajreynol/anoieu).

<a id="apodeixis"></a>
**apodeixis** (Eunoia child project of [eudaimonia](#eudaimonia); *proper noun*):
The project testing whether [eudaimonia](#eudaimonia) can support a calculus
designed elsewhere, with Alethe as its proposed target. Paused
pending collaboration and permission from Alethe’s maintainers.
[Charter](https://github.com/ajreynol/eudaimonia/blob/main/tools/apodeixis/README.md).

<a id="associate"></a>
**associate** ([footing](#footing); *noun*): A repository carrying no
front-page membership declaration, which **owes this ecosystem nothing** and
may record on its own `docs/maintenance.md` what it holds itself to. Its tree
is checked and the result printed as `N tracked` rather than `N failing`:
**a measurement, not a shortfall, with nobody at fault and nobody asked to
fix it.** `unadvertised-child` is the counterpart for a child its parent's
front page does not name. See [the footings](laws.md#law-1--ecosystem-footings-membership-and-other-relationships).

<a id="autarkeia"></a>
**autarkeia** (status; *noun*): The proposed state in which an ecosystem can
develop a verified SMT proof checker from one prompt naming the calculus and its
purpose, without further human intervention, with its proof obligations
discharged and trusted base stated. From Greek αὐτάρκεια, “self-sufficiency.”
See
[eudaimonia’s definition](https://github.com/ajreynol/eudaimonia/blob/main/docs/autarkeia.md).

## C

<a id="candidate"></a>
**candidate** (footing; *noun*): The [footing](#footing) for a repository the
ecosystem would like to join, but which has not joined and owes nothing. It
records our interest, not their consent. See
[the footings](laws.md#law-1--ecosystem-footings-membership-and-other-relationships).

<a id="carcara"></a>
**carcara** (Eunoia outsider; *proper noun*): An outside proof checker and
elaborator for Alethe, tracked for comparison.
[Repository](https://github.com/ufmg-smite/carcara).

<a id="child-project"></a>
**child project** (project type; *noun*): Also
**research project**: a project housed within a parent repository, with its own
purpose and charter. It may explore a potential tool or maintain work useful
across the ecosystem, and inherits its parent’s
[footing](#footing). See [child projects](policy.md#child-projects).

<a id="cpc"></a>
**CPC** (proof calculus; *proper noun*): The **Cooperating Proof Calculus**,
maintained as a [Eunoia](#eunoia) signature in [cvc5](#cvc5). Its signature,
semantics, and verification development have different owners. See
[the calculus role](roles.md#r8--cpc-the-calculus).

<a id="cvc5"></a>
**cvc5** (Eunoia foundation; *proper noun*): The SMT solver that produces the
proofs and owns [CPC](#cpc). The ecosystem exists to serve it and asks it for
nothing. [Repository](https://github.com/cvc5/cvc5).

## D

<a id="ddsmt"></a>
**ddSMT** (Eunoia outsider; *proper noun*): An outside tool for reducing
[SMT-LIB](#smt-lib) benchmarks to smaller cases that preserve the behaviour
under investigation. [Repository](https://github.com/ddsmt/ddSMT).

<a id="dioktes"></a>
**dioktes** (status; *noun*): A repository testing another tool for
defects — by static analysis, fuzzing or differential testing — and reporting
what it finds, used in the phrase “in dioktes.” The tool tested may be a
project outside the ecosystem under
[LAW 10.1](laws.md#law-101--declaring-an-external-defect-investigation), on the
evidence [LAW 9](laws.md#law-9--external-research-release-publication-and-permitted-comparisons)
requires, or a [member](#member) under
[LAW 10.4](laws.md#law-104--testing-between-members).
Declared by a person with a closing condition and recorded in the
[register](../scripts/ecosystem/ecosystem.json), where
`scripts/eo_dioktes_audit` reads it back. Findings go to the tested project's
maintainers first, and all of it stops on their request under
[LAW 10.2](laws.md#law-102--stopping-on-request).
It describes the testing repository’s activity, and says nothing about the
quality of the tool tested. From Greek διώκτης, “one who follows after.”

<a id="dokimasia"></a>
**dokimasia** (Eunoia member; *proper noun*): The analyzer of [cvc5](#cvc5)’s
proof-production code for work with no proof step behind it. From Greek
δοκιμασία, “scrutiny before office.”
[Repository](https://github.com/ajreynol/dokimasia).

## E

<a id="eikon"></a>
**eikon** (Eunoia member; *proper noun*): A port of [cvc5](#cvc5)’s safe build
to Rust at one pinned revision, keeping cvc5’s architecture, file layout and
names, held to cvc5 by differential testing: the same verdicts and models on the
same input and options. It answers `unsat` only when [pathos](#pathos)’s
verified checker accepts its CPC proof. As of 2026-12-13 the port has term
rewriting, proof-producing equality and preprocessing infrastructure. Its
first solver verdict is still ahead. From Greek εἰκών, “likeness” or “image”: the same
solver in another material, as a portrait is the same face in paint. Its name
and scope were argued in [ynoia](#ynoia)’s register of tools.
[Repository](https://github.com/ajreynol/eikon).

<a id="elaphros"></a>
**elaphros** (Eunoia child project of [tachyon](#tachyon); *proper noun*): The
project measuring what producing a proof costs [cvc5](#cvc5) in time and memory
against solving the same problems without one, and testing optimizations that
reduce it. From Greek ἐλαφρός, “light in weight.”
[Charter](https://github.com/ajreynol/tachyon/blob/main/tools/elaphros/README.md).

<a id="entity"></a>
**entity** (ecosystem term; *noun*): A repository recorded as
[president](#president) or [member](#member), or a recorded
[child project](#child-project). Candidates, associates, foundations and
outsiders are outside this definition. The productivity requirement applies
to these entities under [Productive entities](laws.md#law-11--productive-entities).

<a id="epikrisis"></a>
**epikrisis** (Eunoia member; *proper noun*): The auditor of how repositories
change over time, using evidence another reader can re-derive.
[Repository](https://github.com/ajreynol/epikrisis).

<a id="ethos"></a>
**ethos** (Eunoia foundation; *proper noun*): The fast C++ proof checker and home
of the authoritative [Eunoia](#eunoia) manual. Recorded as a
[foundation](#foundation) on 2026-12-16; it was never a [member](#member), so
this was not a [promotion](#promotion).
[Repository](https://github.com/cvc5/ethos).

<a id="ethos-eoc"></a>
**ethos-eoc** (Eunoia child project of [ethos](#ethos); *proper noun*): The
[Eunoia](#eunoia) compiler: turns a calculus and its semantics into a proof
checker and the obligations needed to establish its soundness.
[Charter](https://github.com/cvc5/ethos/blob/main/tools/eoc/README.md).

<a id="eudaimonia"></a>
**eudaimonia** (Eunoia member; *proper noun*): The calculus template that takes
a signature and supplies a checker and its proof development.
[Repository](https://github.com/ajreynol/eudaimonia).

<a id="eunoia"></a>
**Eunoia** (*proper noun*; abbreviated **eo**): From Greek εὔνοια, “good thinking.” The name has
three related uses:

- **The ecosystem:** The collection of projects built around the Eunoia
  language and [cvc5](#cvc5), including proof checkers, compilers, analysis
  tools and research. The [inventory](../scripts/ecosystem/ecosystem.json)
  records the projects and their footings.
- **The language:** The language for defining calculi and checking solver
  proofs. [Ethos](#ethos)'s manual is authoritative; see also
  [sapheneia's language account](https://github.com/ajreynol/eunoia/blob/main/tools/sapheneia/docs/manual.md#1-what-eunoia-is).
- **The repository:** <a id="eunoia-repository"></a>
  **eunoia** (Eunoia member; *proper noun*): The repository for studying the
  language and teaching signature authoring. It houses [sapheneia](#sapheneia)'s
  language account and [mimesis](#mimesis)'s tutorials and case studies. Its
  documents are optional readings. [Repository](https://github.com/ajreynol/eunoia).

<a id="euthyna"></a>
**euthyna** (Eunoia child project of [eudaimonia](#eudaimonia); *proper noun*):
The study of what [logos](#logos)’s proof development is made of and where its
weight sits. From Greek εὔθυνα, “the audit at end of term.”
[Charter](https://github.com/ajreynol/eudaimonia/blob/main/tools/euthyna/README.md).

## F

<a id="footing"></a>
**footing** (ecosystem relationship; *noun*): A tool's recorded relationship to
the ecosystem: [member](#member), [associate](#associate),
[president](#president), [candidate](#candidate), [foundation](#foundation),
child, or [outsider](#outsider). These describe different obligations and
claims, not ranks; the one directed move between them is
[promotion](#promotion), from member to foundation. See
[the footings table (LAW 1)](laws.md#law-1--ecosystem-footings-membership-and-other-relationships).

<a id="foundation"></a>
**foundation** (footing; *noun*): The [footing](#footing) for a project the
ecosystem exists to serve. It joins nothing, owes nothing, and is subject to no
constraint imposed by this arrangement. A member becomes one only by
[promotion](#promotion). See
[the footings](laws.md#law-1--ecosystem-footings-membership-and-other-relationships).

## H

<a id="hermeneia"></a>
**hermeneia** (Eunoia member; *proper noun*): Lean tactics that prove goals
with an SMT solver whose answer is checked against [logos](#logos)’s verified
semantics of [SMT-LIB](#smt-lib), by two routes sharing one bridge into
Lean: running [telos](#telos) inside Lean, or checking [cvc5](#cvc5)’s
CPC proof with [kairos](#kairos). Each proof trusts the Lean compiler through
one `native_decide`, and coverage is quantifier-free integer and Boolean goals
with uninterpreted functions; a research prototype. It began as a research
child project of [eudaimonia](#eudaimonia). From Greek ἑρμηνεία,
“interpretation.”
[Repository](https://github.com/ajreynol/hermeneia).

<a id="heuresis"></a>
**heuresis** (Eunoia child project of [tachyon](#tachyon); *proper noun*): The
investigation of quantified benchmarks where z3 is much faster than
[cvc5](#cvc5), recording shortcomings worth a human’s attention.
[Charter](https://github.com/ajreynol/tachyon/blob/main/tools/heuresis/README.md).

## I

<a id="iogos"></a>
**iogos** (Eunoia associate; *proper noun*): The Isabelle/HOL counterpart of
[logos](#logos) — an executable checker for [CPC](#cpc) and the soundness
scaffolding a proof development about it starts from. Holds the
[associate](#associate) footing by its own marker: held to the shared policy by
its own choice, owing this ecosystem nothing. **Its own README warns it is a
research scaffold and not for use**, with no soundness proof and a generated,
unverified checker. From [logos](#logos), with the Greek article.
[Repository](https://github.com/ajreynol/iogos).

<a id="isarare"></a>
**IsaRARE** (Eunoia outsider; *proper noun*): An outside tool that generates
Isabelle lemmas from RARE rewrite rules, tracked for comparison.
[Repository](https://github.com/cvc5/IsaRARE).

## K

<a id="kairos"></a>
**kairos** (Eunoia foundation; *proper noun*): A fast CPC proof checker written in
Lean 4 and generated from CPC, with a machine-checked proof that it accepts only
what [logos](#logos) accepts — so it inherits logos’s soundness theorem and adds
nothing to what must be trusted. It covers all of CPC’s rules, and its
executable reads proofs with logos’s parser and can check them against an
SMT-LIB input with `--reference`. An experiment in the same bet as [pathos](#pathos), made in
Lean rather than Rust. From Greek καιρός, “the right moment,” the rhetorical
mode beside ethos, pathos and logos; its README reads it as the one about time,
for the checker built for speed. [Promoted](#promotion) on 2026-12-16.
[Repository](https://github.com/cvc5/kairos).

<a id="kanon"></a>
**kanon** (Eunoia president; *proper noun*): The keeper of the ecosystem’s
governance, policy, vision, laws and registers, including what joining costs.
From Greek κανών, “the measuring rod.”
[Repository](https://github.com/ajreynol/kanon).

<a id="koine"></a>
**koine** (Eunoia member; *proper noun*): The keeper of the tooling no other
tool wants to maintain: the ecosystem’s bug database tooling
and the commands that start and join a repository. From Greek κοινή, “the common
tongue.” [Repository](https://github.com/ajreynol/koine).

## L

<a id="lean-smt"></a>
**lean-smt** (Eunoia outsider; *proper noun*): An outside tool for discharging
Lean proof goals through SMT solvers, tracked for comparison.
[Repository](https://github.com/ufmg-smite/lean-smt).

<a id="lfsc"></a>
**LFSC** (Eunoia outsider; *proper noun*): An outside proof checker tracked for
comparison. The register records its authors’ statement that it is deprecated.
[Repository](https://github.com/cvc5/LFSC).

<a id="logos"></a>
**logos** (Eunoia foundation; *proper noun*): The Lean development
containing the verified [CPC](#cpc) checker and its semantics. The L in the name
denotes Lean. [Promoted](#promotion) on 2026-12-16.
[Repository](https://github.com/cvc5/logos).

## M

<a id="member"></a>
**member** (footing; *noun*): A repository that has chosen to adopt the ecosystem’s
shared policy. Membership carries obligations and may be left. See
[the footings](laws.md#law-1--ecosystem-footings-membership-and-other-relationships).

<a id="metagraphe"></a>
**metagraphe** (Eunoia child project of [tachyon](#tachyon); *proper noun*): The
search for missing [cvc5](#cvc5) rewrites and simplifications for strings and
bit-vectors, with small reproducible examples.
[Charter](https://github.com/ajreynol/tachyon/blob/main/tools/metagraphe/README.md).

<a id="mimesis"></a>
**mimesis** (Eunoia child project of [eunoia](#eunoia-repository); *proper noun*):
Case studies and tutorials teaching how to write [Eunoia](#eunoia) signatures
and bring them into [logos](#logos). From Greek μίμησις, “imitation.”
[Charter](https://github.com/ajreynol/eunoia/blob/main/tools/mimesis/README.md).

<a id="murxla"></a>
**murxla** (Eunoia outsider; *proper noun*): An outside fuzzer that exercises
SMT solvers through their APIs, tracked for comparison.
[Repository](https://github.com/murxla/murxla).

## N

<a id="noesis"></a>
**noesis** (Eunoia member; *proper noun*): Verified readers in Lean for the
SMT-LIB problem files and CPC proof files of [cvc5](#cvc5)'s safe mode. Its first
checker target is [Kairos](#kairos)'s reference-file path. It began as a child of
[Eudaimonia](#eudaimonia). From Greek νόησις, “the act of understanding.”
[Repository](https://github.com/ajreynol/noesis).

## O

<a id="outsider"></a>
**outsider** (footing; *noun*): A tool outside the ecosystem that is tracked for
[comparison](laws.md#law-91--tracking-external-projects) and is not proposed for
membership. Eligibility follows
[LAW 9.2](laws.md#law-92--requirements-for-outsider-status), with an exception
for tools volunteered by their owners under
[LAW 9.4](laws.md#law-94--owners-volunteering-external-tools).
Listing imposes no obligations on the project.

## P

<a id="pathos"></a>
**pathos** (Eunoia candidate; *proper noun*): A verified proof checker for
[CPC](#cpc), in Rust. The `pathos` executable runs a checker that ethos’s
`rust-meta` stage compiles from CPC, and answers `correct`, `incorrect` or
`incomplete` as [logos](#logos) does. That checker is translated to Lean and
proved against logos: the theorem holds, with no `sorry`, for the full CPC that
`pathos` runs, and covers its `correct` only. The front end is tested rather
than verified. **`pathos-eo`**, the executable called `pathos` until
2026-11-16, interprets any Eunoia signature as [ethos](#ethos) does, kept equal
to it by differential testing; it is a secondary tool outside those proofs, and
pathos no longer aims to replace ethos with it. Proposed as an [associate](#associate); it has not
joined as a [member](#member). From Greek πάθος, “experience” or “feeling,” the
third mode of persuasion beside ethos and logos.
[Repository](https://github.com/daniel-larraz/pathos).

<a id="president"></a>
**president** (office; *noun*): The human maintainer of the repository recorded
as holding the presidency, a standing office held by [kanon](#kanon). It sets
direction, maintains shared governance including this glossary, and confers
[no control over another tree](laws.md#law-31--limits-on-presidential-authority).
See [LAW 3](laws.md#law-3--presidency).

<a id="productive"></a>
**productive** (ecosystem term; *adjective*): An [entity](#entity) with a
deliverable in the tooling audit, an explicit reference explaining its purpose
in the laws, policy or vision, or a current assigned special role.
This is separate from its footing and from an assessment of quality. See
[Productive entities](laws.md#law-11--productive-entities).

<a id="promotion"></a>
**promotion** (ecosystem term; *noun*): A [member](#member) leaving the
ecosystem by becoming part of the [foundation](#foundation), as its repository
moves into the [cvc5](#cvc5) organization. It rests on cvc5 accepting the
repository. It differs from a child project's *graduation* into a repository
of its own. See
[Promotion into the foundation](laws.md#law-22--promotion-into-the-foundation).

## S

<a id="sapheneia"></a>
**sapheneia** (Eunoia child project of [eunoia](#eunoia-repository); *proper noun*): An
account of [Eunoia](#eunoia) as a language independent of one checker’s manual;
[ethos](#ethos)’s manual remains authoritative. From Greek σαφήνεια, “clarity of
an account.” [Charter](https://github.com/ajreynol/eunoia/blob/main/tools/sapheneia/README.md).

<a id="smt-lib"></a>
**SMT-LIB** (language; *proper noun*): The shared language and theory vocabulary
used for solver inputs and the semantics modeled by [logos](#logos).
[Eunoia](#eunoia) uses its syntax to express the formulas appearing in solver
proofs. See
[the language account](https://github.com/ajreynol/eunoia/blob/main/tools/sapheneia/docs/manual.md#1-what-eunoia-is) and
[the Lean model role](roles.md#r18--the-model-of-smt-lib-semantics-in-lean).

<a id="stathmos"></a>
**stathmos** (Eunoia child project of [kanon](#kanon); *proper noun*): The
maintainer of ecosystem status auditing, author of the report card and keeper
of its evidence. Mechanical checks and human grades remain separate. From
Greek σταθμός, “a standard weight.” [Charter](../tools/stathmos/README.md).

<a id="stretch"></a>
**stretch** (period; *noun*): A period of ecosystem work that activity is
measured over, begun and ended by a person's decision. Stretch two ran from
2026-09-15, when kanon took the [presidency](#president), to 2026-12-04. Stretch
three ran from 2026-12-04 to 2026-12-16, when logos and kairos were the first
members [promoted](#promotion) into the foundation. Stretch four began on
2026-12-16 and has no set end. A stretch is not a term of office.

## T

<a id="tachyon"></a>
**tachyon** (Eunoia member; *proper noun*): The search for improvements to
[cvc5](#cvc5)’s performance through reproducible benchmark experiments.
[Repository](https://github.com/ajreynol/tachyon).

<a id="telos"></a>
**telos** (Eunoia member; *proper noun*): A verified SMT solver written in
Lean 4: a port of [cvc5](#cvc5)’s rewriter, preprocessing passes and theory
engine with its SAT solver. It runs SMT-LIB scripts as cvc5 does, answering
`sat` with a model or `unsat` with a full CPC proof. Machine-checked theorems
against [logos](#logos)’s semantics state that every `sat` and `unsat` it gives
is correct and that rewriting and preprocessing preserve meaning; the search is
untrusted, so a bug in it can only make telos answer `unknown`. Theories include
uninterpreted functions, linear arithmetic, datatypes and arrays, and in part
bit-vectors, nonlinear arithmetic, strings, sets and quantifiers; the
bit-vector solver bit-blasts most word operations and treats the rest as
opaque inputs. Agreement with cvc5’s choices is tested by differential fuzzing, not proved.
It began as a research child project of eschaton. From Greek
τέλος, “end” or “goal” — a verified SMT solver being the goal of the
verification and Eunoia efforts it builds on.
[Repository](https://github.com/ajreynol/telos).

## V

<a id="vaporware"></a>
**vaporware** (status; *noun*): The vision's default status for a tool until a
human chooses to take responsibility for it. Existing code and a passing build
do not make that decision. See
[the tenet](vision.md#4-until-a-human-decides-otherwise-the-tool-is-vaporware).

## W

<a id="workflow-launcher"></a>
**workflow-launcher** (Eunoia child project of [eudaimonia](#eudaimonia); *proper noun*):
The study of the first hour of a new tool’s life: the decisions needed before a
repository exists and how to turn them into a useful starting point.
[Charter](https://github.com/ajreynol/eudaimonia/blob/main/tools/workflow-launcher/README.md).

## Y

<a id="ydoki"></a>
**ydoki** (Eunoia child project of [dokimasia](#dokimasia); *proper noun*): The
argument about which of the theories and options [cvc5](#cvc5)’s safe mode switches
off are worth making proof-supported, and in what order — a ranking a maintainer can
disagree with, never a measurement. It is not a Greek word, taken by the maintainer
for continuity with this ecosystem’s other derived names (e.g. [ynoia](#ynoia)).
[Charter](https://github.com/ajreynol/dokimasia/blob/main/tools/ydoki/README.md).

<a id="ynoia"></a>
**ynoia** (Eunoia child project of [kanon](#kanon); *proper noun*): The inquiry
into whether the ecosystem’s arrangement earns its machinery and what it lacks.
Its name contracts “why [Eunoia](#eunoia).” [Charter](../tools/ynoia/README.md).
