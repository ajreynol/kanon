# The report card

**Graded 2026-12-05 against the five tenets of
[vision.md](../../../docs/vision.md).** The [evidence](evidence.md) was assembled
first, at fixed pins recorded in [evidence.json](evidence.json): each
repository's origin default branch at the cutoff, epikrisis's LOC instrument,
the tooling audit over committed trees, and the hosted CI record at each pin.

**This is a judgment, not a build step.** Counts are mechanical; grades are
argued. A person may overrule any paragraph without giving a reason. The card
neither changes membership nor reports a code defect through another project's
findings process. A foundation or candidate owes no compliance to this page.

This edition replaces the September 19 assessment. It covers nineteen
repositories — telos, kairos and hermeneia as new members and pathos as a new
candidate among them — and keeps the separately assessed ethos-eoc and stathmos.
Other children's contributions are credited within their hosts. It was written
by an agent; the maintainer asked for a full edition, setting aside for this
once the five-line bound of [maintenance.md](../../../docs/maintenance.md). The
assessed kanon revision precedes this edition and earns no credit for it.

## How to read the grades

The bands remain **excellent, good, fair, poor**. *Fair* marks a gap or an early
contribution. *Poor* requires evidence of a negative contribution, not merely
missing tooling, many lines or little recent activity. **Unrated** means the
available evidence cannot support a judgment on that axis.

- **Delivered:** usable tools, artifacts or a central contribution, with stronger
  credit for demonstrated use by another project — shown, in this edition, by a
  file at that project's pin. An inventory entry alone does not establish
  quality or adoption.
- **Legible:** a newcomer can find the contributions and understand their limits.
- **Checkable:** the claims have recorded inputs, reproducible procedures and
  explicit verification boundaries. A hosted CI pass at the pin counts as a
  recorded run; a documented command does not.
- **Frugal:** the implementation and reading burden are proportionate to the
  delivered purpose. LOC makes that burden visible; it does not set a quota.
  Generated code counts as burden where it is committed, built or read.

**Activity is a rough signal of where to spend review attention, and a weaker
one than in September.** Since the last cutoff, members and the president made
568 commits: telos 237, logos 70, tachyon 58, kairos 44, kanon 43. Pathos, a
candidate, made 451 and cvc5 245. Agents committing in small steps inflate some
counts, so the numbers rank habits as much as work. Kanon's share fell from
32.8% to 7.6%; the immediate review priorities are now the new verified tools
and their consumers.

The tooling audit finds **41 registered entries present, 27 tools and 14
artifacts**, and **eight inventory gaps**: hermeneia and pathos have no tooling
entries. The registry's own prose is stale about kairos's CLI, the CI that builds
telos's and kairos's unconditional proofs, and hermeneia's policy status.

## The standing

All rows were graded on December 5 at the [recorded versions](evidence.md#activity-and-size).

| project | delivered | legible | checkable | frugal | main reason |
| --- | --- | --- | --- | --- | --- |
| cvc5 | excellent | good | excellent | unrated | signature and solver underpin everything; CI now gates on Logos staying in step |
| ethos | excellent | good | good | fair | reference checker pinned by cvc5 and pathos; experimental plugins now twice the trusted core |
| ethos-eoc | excellent | good | good | unrated | three verified checkers pin it; CI compiles and tests an emitted Rust checker |
| pathos | good | good | excellent | fair | no-sorry theorem from compiled Rust to Logos; ~97% generated, a duplicated proof tree |
| logos | excellent | good | excellent | fair | full proof built in CI and pinned by four projects; 755k lines of proof |
| telos | excellent | good | excellent | good | verified solver, unconditional theorems built in CI, used by hermeneia; no bit-vectors |
| kairos | good | good | good | fair | refinement theorem checked in CI; the speed it exists for is unmeasured |
| hermeneia | good | good | fair | good | working tactics over two verified producers; no CI build, policy red |
| anoieu | excellent | good | good | fair | fifteen policy integrations, 34 closures with commits; uneven consumer pins |
| eudaimonia | good | fair | good | fair | reproducible generator; no consumer pins it; copied specification text |
| dokimasia | good | good | fair | fair | rewriter probes and two upstream changes; database frozen since September |
| koine | good | good | good | good | three consumers pin the same revision; `eo_cmd` has none |
| kanon | good | good | fair | good | governance halved; its own card and inventory went stale |
| tachyon | good | good | fair | fair | metagraphe database added; own checks red, tools unchanged |
| eschaton | fair | good | fair | fair | one proposal became telos; no deliverable; stale telos notes |
| epikrisis | good | good | good | good | current replayable census used here; Isabelle still uncounted |
| aisthesis | good | good | fair | good | LAW 8 role, cited by eudaimonia; one commit since September |
| eunoia | good | good | good | good | formatter now on the front page and in CI; no consumer |
| paideia | good | good | fair | good | bootcamp stands; both children's ledgers empty |
| iogos | fair | good | fair | unrated | honest scaffold; placeholder soundness, backend gone, idle |
| stathmos | good | good | fair | fair | real audits; this card was eleven weeks stale at its pin |

Read across each row. These projects have different purposes, and the table is
not a league table. Each entry has **arete** (what works), **elleipsis** (the
supported shortfall or uncertainty), and **parainesis** (what follows). Human
maintained projects receive observations; agent maintained projects receive
instructions, following their own maintenance statements. Mixed projects retain
their stated boundaries.

## cvc5

**Arete.** The CPC signature changed by more than nine thousand lines this
period, and cvc5 now carries the consequences itself: it pins both downstream
checkers in its tree and its `cpc-logos` workflow requires the pinned Logos to
be regenerated from this signature and green. That is the foundation making its
consumers' compatibility a checked property, not a hope.

**Elleipsis.** The workflow's header says what it misses — CpcMini, a changed rule
statement, any Lean build — and consumers copy the signature rather than pin a
cvc5 commit. The million implementation lines include 317k of SMT-LIB
regressions; there is still no comparison that could make frugality a judgment.

**Parainesis.** Measuring proof-production and signature churn separately from the
whole repository, with its effect on each consumer, would make the cost of this
period's signature work visible.

## ethos

**Arete.** The human-maintained checker is the reference others pin: cvc5's CI
and pathos's differential harness both select an ethos commit. Release 0.2.6
fixed about twenty concrete problems, and the README still separates checking
against supplied rules from proving those rules sound.

**Elleipsis.** The trusted `src/` is 14,836 lines; the experimental `plugins/` has
grown to 28,430, mostly the new Rust backend. A whole-repository count now hides
that the unguaranteed part is twice the guaranteed one. Candidate status is not
a defect.

**Parainesis.** Reporting checker and compiler sizes and CI separately would let
the next frugality grade be about the checker rather than the repository.

## ethos-eoc

**Arete.** Use is now demonstrated rather than described: logos, pathos and kairos
each pin an ethos commit for this compiler, and pathos's verified pipeline runs
the Rust backend's output. CI builds the compiler and compiles and tests an
emitted Rust checker. The README keeps generation distinct from soundness.

**Elleipsis.** Consumer pins have drifted apart: eudaimonia's template pins a
commit not on `main`, and the Isabelle backend iogos needs is on no branch
found. Shared plugins still prevent attributing size. Nothing was compiled here.

**Parainesis.** A short record of which consumer pins are on `main`, and a timed
selected-rule run with its input and consumer revision, would address both the
drift and the long-standing feedback claim.

## pathos

*Candidate; graded for the first time.*

**Arete.** A no-sorry theorem connects a checker compiled from CPC to Rust,
through Charon and Aeneas, to Logos's semantics, with a listed trusted base and
an audited axiom list. It is the clearest demonstration so far that ethos-eoc's
Rust backend and Logos's published proofs compose.

**Elleipsis.** About 97% of its Lean and 90% of its Rust is generated, including a
188k-line second copy of its proof tree. The 17.6k-line hand-written front end
is outside the theorem, the proof builds nightly rather than on push, and no
other project pins pathos. The registry still calls it an ethos reimplementation.

**Parainesis.** If pathos wants to be counted in kanon's audits, it should drop or
derive the duplicated proof tree and accept tooling entries for its hand-written
crates and generated trees; it owes neither.

## logos

**Arete.** CI now builds the full soundness proof on every non-draft PR and on
`main`, splitting about 6.7 hours of Lean into batches, and publishes the build
that kairos, telos, pathos and cvc5 pin. The README's boundaries — unverified
parser, run-time side conditions, a narrower array semantics — are explicit.
September's "representative subset" criticism no longer applies.

**Elleipsis.** 755,157 lines of AI-generated proof, with single files near a
megabyte, are a real build and review cost even when cached; a from-scratch build
is still hours. The parser stays outside the theorem.

**Parainesis.** Tracking per-rule proof size and build time over revisions — the
measurement euthyna already takes — would show whether the proof burden is
shrinking or merely being cached.

## telos

*New member; graded for the first time.*

**Arete.** A solver whose `sat` and `unsat` answers carry kernel-checked theorems
against Logos's semantics, on standard axioms only, with the unconditional
theorems built by CI at the pin. The search is untrusted by design, so its bugs
can only produce `unknown`. Hermeneia uses it.

**Elleipsis.** There is no bit-vector solver, and strings, sets, quantifiers and
nonlinear arithmetic are partial. Ethos checking of printed proofs and the cvc5
testbed (1,161 of 1,366 solved, recorded 2026-12-01) are outside CI, and the
unconditional build trusts Logos's published proofs. Roughly 92k lines are
proportionate to a verified solver port; about 7k of them are generated.

**Parainesis.** A fixed testbed subset and the external proof check in CI would
record, at each pin, how much it solves and whether its printed proofs check.

## kairos

*New member; graded for the first time.*

**Arete.** `kairos_refines_logos` is checked in CI, with a build-time check that
its statement introduces nothing trusted, and composed with Logos's soundness.
A parser and CLI now exist, regeneration is checked, and hermeneia pins the exact
revision. The registry's "no parser or CLI" is kanon's error, not kairos's.

**Elleipsis.** Kairos exists to be fast, and no benchmark result is committed at
the pin. About 97% of its Lean is generated, and elaborating it needs about
15.5 GB. The README's rule counts lag its generated manifest.

**Parainesis.** Commit dated `scripts/bench.py` results against Logos and pathos at
a recorded revision, and regenerate the README's counts from the manifest.

## hermeneia

*New member, promoted from eudaimonia on 2026-12-05; graded for the first time.*

**Arete.** Two working tactics share one bridge into Lean over two verified
producers, and it is the only project at any pin that consumes telos or kairos.
The README states its trust plainly: one `native_decide` per goal, where
lean-smt trusts only the kernel.

**Elleipsis.** Nothing builds the instance projects in CI, and the committed
38-goal comparison predates the last two code commits. Its hosted policy check
is red at the pin although a local run of the same checker passes. The bridge
and README disagree about inherited `native_decide` axioms, and its ledger's
evidence baseline is stale.

**Parainesis.** Add a CI job, or a dated committed run at the pin, that builds both
instances and reruns `compare.py`; resolve the policy failure and the
`native_decide` discrepancy.

## anoieu

**Arete.** Fifteen other repositories configure its policy checker, fourteen green
at their pins. Its database records 34 dated closures with commits — 25 cvc5 and
2 ethos analyzer findings, 7 fuzzer findings against ethos and logos — and its
outcome log records fuzzer fixes holding on replay.

**Elleipsis.** Consumers run it in uneven forms: eudaimonia pins a pre-contract
checker and two pinned forms name no contract. Seventeen logos rows are not
audited and nine ethos fixes await landing. The closures and replays are its own
records. At 18,805 implementation lines it keeps growing faster than its
consumers change.

**Parainesis.** Audit the seventeen logos rows. Ask eudaimonia to move to a
contract-1 pin or the `@main` form, and record why the hermeneia run fails.

## eudaimonia

**Arete.** CI generates, builds and byte-reproduces seven checker configurations
on Linux and one on macOS, and the README is explicit that generated rule proofs
begin as `sorry`. Euthyna's December snapshot records 630 of 630 Logos rules
proved.

**Elleipsis.** No project pins or builds a generated checker; only a tutorial
documents running it. About 17k of `new_checker/`'s lines are copied Logos
specification text, including three identical `smt.eos` files, against a Logos
baseline 37 commits old. Untouched children (noesis, apodeixis) still sit on the
front of the tree, and most of the period's commits were hermeneia's.

**Parainesis.** Get one consumer — mimesis's resolution example is the obvious one
— to pin a revision and build its generated checker in CI. Deduplicate the
specification copies, and record whether noesis and apodeixis are parked.

## dokimasia

**Arete.** The rewriter report adds 909 replayable probes over 447 rules,
reproducing a fixed cvc5 issue and naming five proof-side defects. Two cvc5
changes are recorded as acting on its outputs.

**Elleipsis.** The database is byte-for-byte unchanged since September 19; later
review lives in README prose, and the five new defects are in neither. No probe
ran at the pinned cvc5, and the report says its reviewers were model agents.

**Parainesis.** Record the reproduced defects and the October dispositions in the
database through koine, rerun the probes at the pinned cvc5, and carry one
defect upstream.

## koine

**Arete.** Three consumers — anoieu, dokimasia and now metagraphe — pin the same
database-manager revision by lock file and keep ownership of their records. The
append path they call is unchanged since that revision.

**Elleipsis.** `eo_cmd`, 4.3k lines with tests, has no pinned consumer, and no
consumer has adopted the newer close and check commands. No commits since
September 28.

**Parainesis.** Move one consumer's lock to the head and close a record with the
newer `koine_close_db`, or record why the newer revision is not needed.

## kanon

*Self-assessment: stathmos lives in this repository.*

**Arete.** Documentation fell from 12,236 to 6,685 lines, `docs/misc/` is gone, and
the president made 43 of 568 member commits rather than a third of them. The
September parainesis to review settled material has visibly been acted on.

**Elleipsis.** At the pin the registry had just recorded hermeneia's promotion
without a tooling entry, its `why` claimed a policy pass that is red, and three
tooling notes describe kairos and telos as they were weeks ago. The governance
the ecosystem relies on was less current than the projects it describes.

**Parainesis.** Update registry and inventory notes when a member changes footing
or capability, in the same change; add hermeneia's tooling entry.

## tachyon

**Arete.** Metagraphe adds a koine-backed database of nineteen rewrite candidates,
five from a benchmark comparison with recorded binary hashes and revisions. The
published-reports workflow is green.

**Elleipsis.** Its own `checks` workflow has failed on every run since November 14.
The launcher and profiler are unchanged since September and last launched a job
on September 23, while research markdown grew to 12.4k lines. No candidate has a
disposition.

**Parainesis.** Fix `scripts/check.py` until the pin is green. Carry one p1
metagraphe candidate to a recorded cvc5 disposition before extending the
directions documents.

## eschaton

**Arete.** One of its proposals became telos, now a member. The front page separates
notes from results and states the limits of what a Logos correctness statement
would give.

**Elleipsis.** It still has no deliverable or recorded LAW 11 basis. Its
`tools/telos/` notes describe a revision 165 commits old and still say no solver
is built, contradicting the registry. The cvc6 and hawkeye children are one-page
proposals.

**Parainesis.** Retire or refresh `tools/telos/` now that telos is its own member,
and ask a person to record a LAW 11 basis or a parking decision.

## epikrisis

**Arete.** Its December 4 census and LOC runs are pinned and replayable, and this
edition's size table was produced with its instrument at its pin — an actual
downstream use, checked by its own `check_run`.

**Elleipsis.** The `.thy` omission found in September is not fixed: 11,207 Isabelle
lines in iogos remain invisible, with `.ML` besides. Its subject rule silently
drops associates, and its census predates hermeneia's membership.

**Parainesis.** Teach the classifier Isabelle sources, include associates
explicitly, and recount at this edition's pins.

## aisthesis

**Arete.** It holds LAW 8's account of what the ecosystem does not intend to
pursue, and eudaimonia's autarkeia cites it. Its README says exactly how much of
its survey is settled.

**Elleipsis.** One commit since September; three of ten survey rows are unsettled,
and its novelty judgments have, by its own account, not been checked by anyone.

**Parainesis.** Settle one open row, or tie one brainstorm item to a decision
recorded in another project.

## eunoia

**Arete.** The front page now describes the formatter, its check and diff modes
and its refusal to guess, and CI runs its cases. September's entry-point failure
is fixed. Sapheneia's `.eos` reference is linked from ethos, logos and
eudaimonia.

**Elleipsis.** No project at any pin runs the formatter, as the README itself says.
The 295-file corpus measurement is documented, not replayed, and mimesis's
example checks are outside CI.

**Parainesis.** Get one consuming repository to run `--check` in its workflow, or
rerun the corpus measurement at recorded pins.

## paideia

**Arete.** The bootcamp remains a readable, source-pinned tutorial with a stated
baseline and a link checker.

**Elleipsis.** Both children's ledgers are empty: no pull request reviewed, no
issue worked. The checker is not in CI, and there have been no commits since
September 21; no learner outcome is recorded.

**Parainesis.** Run one anakrisis review or one empeiria issue into its ledger, or
ask a person to park the children. Put `check_guide.py` in CI.

## iogos

**Arete.** The README is unambiguous — experimental, not for use, no soundness
proof — and CI builds the Isabelle session and runs its fixtures.

**Elleipsis.** The soundness theory is still a placeholder, the `isabelle-meta`
backend it needs is on no maintained ethos branch, and there have been no commits
since September 20. Its size is unmeasurable while `.thy` and `.ML` go uncounted.

**Parainesis.** Land the backend on an ethos branch pinned by commit, or ask a
person to record the project as paused.

## stathmos

*Self-assessment: the project writing this page.*

**Arete.** Its audits produced this edition's tooling evidence over committed
trees at every pin, and the evidence and card were again written in one review.

**Elleipsis.** At the assessed kanon revision this card was eleven weeks old and
silent on three members, and the inventory it audits had a gap and stale notes.
A stathmos that only acts when asked is not keeping the card current. This
edition repairs that but is outside the graded pin.

**Parainesis.** Re-pin and regrade when a member joins or changes footing, not on
request. Reuse epikrisis's instruments rather than growing new ones, and keep
running the pinned-tree audit this edition used.

## How to get a paragraph changed

Say which claim or inference is wrong. A new recorded version can replace stale
evidence; no issue, membership change or automatic grade follows. The most
uncertain judgments here are the hosted policy failure in hermeneia that a local
run did not reproduce, kairos's unmeasured speed, and iogos's uncounted size.
The evidence page names those limits so they can be resolved rather than
carried forward as undated allegations.
