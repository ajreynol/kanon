# The board

**Outstanding work across the Eunoia ecosystem, in priority order.** Each
item names the next action and who can take it. Stable ids survive reordering;
the maintenance notes are at the bottom.

**Evidence reviewed 2026-12-19.** The maintainer's December 13 priority
stands. The next shared milestone is a theorem about the original SMT-LIB
file checked by Kairos.

**Closed in this review**

- `B62` — [Eikon's checked solver path](https://github.com/ajreynol/eikon/blob/fed13c4/docs/porting.md#the-rule-for-unsat)
  uses Pathos in process. Its [test](https://github.com/ajreynol/eikon/blob/fed13c4/test/pathos/main.rs#L89-L113)
  accepts a refutation and rejects it after an input assertion changes.
- `B43` — [Anoieu's home-only check](https://github.com/ajreynol/anoieu/blob/b803644/policy_check/tests/cases.py#L150-L166)
  now accepts local credit links and requires no ownership statement.
- `B3` — Ethos [`ea487f3d`](https://github.com/cvc5/ethos/blob/ea487f3d/src/cmd_parser.cpp#L876-L881)
  reported `missing.cpc:3.10: Cannot include file no-such-file.eo` for
  `(include "no-such-file.eo")` on line 3. Both proof and signature inputs
  produced a source location.

## B59 — prove the Kairos reference verdict for the original SMT-LIB file

**Task:** Connect Noesis's problem reader to Kairos's reference check so that
`correct` establishes unsatisfiability of the original SMT-LIB text.
**Entities:** `noesis`, `kairos`
**Status:** in progress — 2026-12-19. [Kairos `4c5fc3d`](https://github.com/cvc5/kairos/blob/4c5fc3d/verification/KairosVerification/Soundness.lean#L165-L180)
proves the parsed assertions unsatisfiable. [Noesis `ec96b96`](https://github.com/ajreynol/noesis/blob/ec96b96/docs/spec.md#what-comes-next)
has a standalone CPC theorem and a general theorem for the problem reader.
Its [`readProblemIn`](https://github.com/ajreynol/noesis/blob/ec96b96/Noesis/Proof/Problem.lean#L263-L283)
stops at the first query. The two projects still need to relate their
declarations and assertion values in the same model.

In a local check with safe cvc5 `2a078f0` and `--proof-print-reference`,
Kairos accepted the pairs for `p` and `(not p)`, and for `(<= x 0)` and
`(>= x 1)` over integers. Each proof failed against a reference with the
second assertion changed to `true` or a second `check-sat` appended.

Noesis's December 12 diagnostic run read 76 of 506 pairs whole and matched
all assumptions on 73 of those 76. For later coverage,
[Dokimasia's December 17 replay](https://github.com/ajreynol/dokimasia/blob/6e58bf4/regression_audit/todo.md#fix-reference-checking-in-ethos)
found 46 Ethos reference opt-outs, including 23 files with unary `and` or
`or` and 17 with mixed integer and real arithmetic.
**Channel:** **upstream, by a person**.
**Next:** Instantiate `Problem.Link` for quantifier-free Booleans and integers
and require exactly one `check-sat` across the entire file.
**Prompt — `noesis`:** prove each assertion has a Boolean value under every
sorted interpretation, and apply [`unsatisfiable_of_refuted_assumptions`](https://github.com/ajreynol/noesis/blob/ec96b96/Noesis/Proof/ProblemAgrees.lean#L1384-L1395)
using Kairos's membership, translation and refutation checks.
**Prompt — `kairos`:** exercise the composed theorem on both pairs and keep
the rejection tests. With Noesis, explain the three diagnostic mismatches
before widening the fragment.
**HUMAN FEEDBACK:** Make this the next ecosystem milestone, 2026-12-13.

## B60 — recheck the two nonlinear Telos regressions

**Task:** Recover the recorded verdict and runtime on two QF_UFNRA regressions.
**Entities:** `telos`
**Status:** in progress — 2026-12-19. On the inputs from [Telos's cvc5 pin](https://github.com/ajreynol/telos/blob/9b62eb4/cvc5.toml)
`eb3d845132`, a local Telos binary (SHA-256 prefix `83dad649b8c3`) returned
`unknown` in 0.1 s on `issue10000` and timed out at 30 s on
`issue9999 --sat-solver=minisat` in two runs. Both previously returned
`sat`. The checkout changed during the review, so the binary's exact source
revision is unconfirmed.
**Channel:** **upstream, by a person**.
**Next:** Compare both cases on clean builds before the next performance sweep.
**Prompt — `telos`:** record verdicts and times. For any surviving regression,
resume the [bisect](https://github.com/ajreynol/telos/blob/9b62eb4/dev-next.md#L77-L91)
between `98763f9` (good) and `d8de6bb` (bad), checking both cases at each step.
**HUMAN FEEDBACK:**

## B61 — offer a kernel-only Kairos tactic in Hermeneia

**Task:** Let small proofs use the Kairos route with only Lean's standard axioms.
**Entities:** `hermeneia`, `kairos`
**Status:** ready — 2026-12-19. [Hermeneia `7203e3c`](https://github.com/ajreynol/hermeneia/blob/7203e3c/docs/todo.md)
lists this prototype first. Kairos and Telos now share Logos `0da292a9`.
Small proofs already check in the kernel through Logos's theorem. The tactics
still use one `native_decide` per goal.
**Channel:** **upstream, by a person**.
**Next:** Prototype the opt-in `kairos (kernel := true)` mode on the working
kernel proof path, with small examples and an axiom report.
**Prompt — `hermeneia`:** measure the first usable fragment and confirm with
`#print axioms` that representative tactic proofs use only standard axioms.
**Prompt — `kairos`:** help identify which checker interfaces the kernel mode
needs and which can already reduce.
**HUMAN FEEDBACK:**

## B47 — run real cvc5 proofs through Kairos on a schedule

**Task:** Check cvc5's generated CPC proofs regularly with its pinned checker.
**Entities:** `cvc5`, `kairos`, `logos`
**Status:** ready — 2026-12-19. [cvc5 `0be84aa5ad`](https://github.com/cvc5/cvc5/blob/0be84aa5ad/NEWS.md#L39-L43)
replaced the Logos regression tester with `cpc-kairos`. It pins Kairos
`64dec90` and Logos `84912200`. The scheduled `cpc-logos` workflow checks
Logos CI and signature synchronization. The safe CI jobs run Ethos.
The [Kairos tester](https://github.com/cvc5/cvc5/blob/0be84aa5ad/test/regress/cli/run_regression.py#L519-L596)
checks standalone proofs and has no scheduled job in this tree.
**Channel:** **upstream, by a person**. Scheduling is cvc5's decision.
**Next:** Run [`regress-cpc-kairos`](https://github.com/cvc5/cvc5/blob/0be84aa5ad/docs/proofs/output_cpc.rst#L106-L121)
on an unmodified safe build and record passes, skips, failures and wall time.
**Prompt — `cvc5`:** use that run to decide whether a nightly job fits.
**Prompt — `kairos`:** triage failures and timeouts at the pinned revision.
**Prompt — `logos`:** keep the CPC signature and Kairos's Logos pin in sync
when proposing a pin change.
**HUMAN FEEDBACK:**

## B48 — triage the parser disagreements from the 09-25 fuzz campaign

**Task:** decide which logos and ethos disagreements are defects.
**Entities:** `anoieu`, `logos`, `ethos`
**Status:** blocked on the original corpus — 2026-12-19. The local Anoieu
checkout lacks the ignored `fuzz-findings/20260925-mixed` directory
(12,000 cases, 37 buckets). The November 4 replay found 30 disagreements.
Three of the eight buckets where only Logos accepted still needed review.
`ty-bbdf0a` also occurs in the local September 28 runs, but a matching
bucket name alone cannot identify the original reproducer.
**Channel:** **findings**, through anoieu and carried by a person.
**Next:** Locate the September 25 reproducers or establish which ones survive
in other runs before attempting a replay.
**Prompt — `anoieu`:** compare recovered cases with the ledger in `B53`.
Record surviving disagreements with the reproducer and checker revisions.
**Prompt — `logos`:** decide whether step ids and declarations should be parsed
strictly, since the parser is trusted code.
**Prompt — `ethos`:** assess any bucket that survives as an ethos defect.
**HUMAN FEEDBACK:**

## B49 — measure logos beyond the regression suite

**Task:** learn what logos handles on real benchmark families.
**Entities:** `logos`, `cvc5`
**Status:** in progress — Kairos's [December 11 benchmark](https://github.com/cvc5/kairos/blob/4c5fc3d/docs/bench/2026-12-11/README.md#results)
supersedes December 6. Of 553 safe-mode proofs, Logos checked 489 and
timed out on 64. Kairos checked all 553. Logos timed out on all four sampled
proofs in each of `QF_LIRA/LCTES` and `QF_UFIDL/pete2`.
On 2026-12-19 both local checkers
(Logos `0da292a9`, Kairos checkout `4c5fc3d`) returned `correct` on a fresh
standalone proof of [`dd.binary_trees`](https://github.com/cvc5/cvc5/blob/0be84aa5ad/test/regress/cli/regress1/quantifiers/dd.binary_trees.adb_1105_16_loop_invariant_init_1.smt2)
from safe cvc5 `2a078f0`. The remaining `cpc-reference` opt-out concerns
Ethos's handling of unary `or`.
**Channel:** **upstream, by a person**.
**Next:** Rerun LCTES and pete2 with current pins and the same 60 s limit.
**Prompt — `logos`:** report coverage, timeouts and rejections per family.
**Prompt — `cvc5`:** record which inputs failed to produce a safe proof so
they stay separate from checker failures.
**HUMAN FEEDBACK:**

## B57 — time the verified checkers against ethos on one corpus

**Task:** Compare coverage and cost for verified CPC checking on the same proofs.
**Entities:** `pathos`, `kairos`, `logos`, `ethos`
**Status:** ready — 2026-12-19. [Pathos `ad2d63c`](https://github.com/daniel-larraz/pathos/blob/ad2d63c/docs/pathos-cpc.md#measurements)
reports 400 safe proofs and 41 large ones without Kairos. Kairos's
December 11 run in `B49` omits Pathos. The two tables use different
corpora and limits.
**Channel:** **upstream, by a person**.
**Next:** Add Kairos to Pathos's [`scripts/compare-logos`](https://github.com/daniel-larraz/pathos/blob/ad2d63c/scripts/compare-logos)
and run both corpora with matching signatures and limits.
**Prompt — `kairos`:** supply a pinned executable and record its Logos pin.
**Prompt — `pathos`:** report verdicts, time and peak memory on one machine
with revisions and limits. Separate standalone runs from reference checks.
**Prompt — `logos`:** compare verdicts on the proofs that finish in time.
**Prompt — `ethos`:** supply the baseline with the same CPC signature.
**HUMAN FEEDBACK:**

## B50 — write the logos and ethos-eoc paper

**Task:** publish the construction, with its theorem stated exactly.
**Entities:** `logos`, `ethos-eoc`
**Status:** waiting on the maintainers — 2026-12-19. Logos `0da292a9` documents
[how the theorem reaches the executable](https://github.com/cvc5/logos/blob/0da292a9/docs/correctness.md)
and [what the parser still assumes](https://github.com/cvc5/logos/blob/0da292a9/docs/parser.md).
[Ynoia's assessment](../tools/ynoia/docs/papers.md#logos-and-ethos-eoc--one-result-two-trees)
gives the argument. The maintainers still own the decision to write it and
where it would live.
**Channel:** **upstream, by a person**.
**Next:** decide whether to write it, and in which tree.
**Prompt — `logos`:** outline what the theorem covers, what it trusts and what
regeneration costs, using `docs/smt-model-definitions.pdf` as the starting point.
**Prompt — `ethos-eoc`:** outline the compilation it would need to describe.
**HUMAN FEEDBACK:**

## B51 — decide the licences

**Task:** give outsiders a clear right to reuse this work.
**Entities:** `kanon`, `eunoia`
**Status:** waiting on the maintainer — 2026-12-19. Logos #549 and
[Kairos `dcfa7b2`](https://github.com/cvc5/kairos/blob/dcfa7b2/COPYING)
added BSD 3-clause licences. Kanon `4181a0e` and Eunoia `06d64f3`, home
of the tutorials, still lack root licence files.
**Channel:** **internal** decision, then each repository's own.
**Next:** choose licences for the tutorials and the remaining repositories.
**Prompt — `kanon`:** decide this repository's terms. Keep the shared policy
free of a licence requirement.
**Prompt — `eunoia`:** decide the terms for reuse of the tutorials and examples.
**HUMAN FEEDBACK:**

## B53 — bring anoieu's bug database up to date

**Task:** rerun closure against current checkers.
**Entities:** `anoieu`
**Status:** in progress — 2026-12-19. [Anoieu `b803644`](https://github.com/ajreynol/anoieu/blob/b803644/bug_db/bugs.md)
lists one open analyzer finding and five open fuzzer findings.
`d88112e3`, `4bdbda42` and the `evaluateNil` row are closed as landed.
Only `584eda1d` and `59e8abdd` still await landing in the ledger.
[Ethos `8844c19d`](https://github.com/cvc5/ethos/commit/8844c19d3d56182f9c2adfbe7bab6c300a33afab)
added both declarations on September 21.
**Channel:** **findings**, carried by a person where another owner is involved.
**Next:** Mark those two rows as landed against Ethos #244.
**Prompt — `anoieu`:** run `prompts/close_bug_db` against recorded revisions.
Recheck `95c7c0c9` after [cvc5 #13265](https://github.com/cvc5/cvc5/pull/13265)
and `f24b7c37` against the shared Logos and Kairos parser.
**HUMAN FEEDBACK:**

## B54 — finish the two cvc5 candidates one step from done

**Task:** carry a measured rewrite and an unfiled crash to a decision.
**Entities:** `metagraphe`, `heuresis`, `tachyon`, `cvc5`
**Status:** ready — 2026-12-19. At Tachyon `0da5b17`,
[Metagraphe's `M-25`](https://github.com/ajreynol/tachyon/blob/0da5b17/tools/metagraphe/rewrite_db/rewrites.md#m-25)
still needs a family run. Manually replacing `(str.replace_re_all x (re.* re.allchar) "")`
with `""` took one case from a 60 s timeout to 4 ms at cvc5
`40a4bb7e`. [Heuresis's Verus report](https://github.com/ajreynol/tachyon/blob/0da5b17/tools/heuresis/verus/docs/upstream-questions.md)
still lists a crash on two benchmarks as unfiled. Its evidence dates to
September.
**Channel:** **upstream, by a person**.
**Next:** reproduce the segfault on current cvc5 main.
**Prompt — `metagraphe`:** implement `M-25` beside `str-replace-re-all-none` and
measure the `lan-rep-all` family.
**Prompt — `heuresis`:** update the Verus report with the result on each input.
**Prompt — `tachyon`:** no action beyond hosting these two.
**Prompt — `cvc5`:** assess whichever of these arrives with a reproducer.
**HUMAN FEEDBACK:**

## B58 — decide whether metagraphe and heuresis get repositories of their own

**Task:** settle the maintainer's interest in moving two of tachyon's children
out, with a boundary somebody could carry out.
**Entities:** `tachyon`, `metagraphe`, `heuresis`
**Status:** waiting on the maintainer — 2026-12-19. At Tachyon `0da5b17`,
Metagraphe's issue survey and two launch prompts still live outside the child.
[Heuresis](https://github.com/ajreynol/tachyon/blob/0da5b17/tools/heuresis/README.md)
now has Verus and quantified arithmetic tracks. Both use Tachyon's launcher.
The published site covers Verus alone. The
[December 17 search experiment](https://github.com/ajreynol/tachyon/blob/0da5b17/tools/heuresis/quant-arith/docs/ledger/2026-12-17-search.md)
gained 352 solves and lost four against default cvc5 on 2,419 quantified
real arithmetic inputs. All 348 net gains came from one family, Monniaux.
**Channel:** **internal** decision; a person creates any repository.
**Next:** decide whether to pursue metagraphe's separation first, and if so,
write down what moves, what stays shared, and who maintains each part.
**Prompt — `metagraphe`:** draft the separation plan for the database, tools
and the material outside the child, keeping candidate identities and history.
**Prompt — `heuresis`:** describe how both tracks would run on Tachyon's
shared tools and how the Verus report would be published.
**Prompt — `tachyon`:** say which shared tools you would keep and how others
would obtain and version them.
**HUMAN FEEDBACK:**

## B55 — decide which quiet projects to park

**Task:** record which quiet projects are parked, so their documents stop implying
work is under way.
**Entities:** `kanon`, `tachyon`, `eudaimonia`, `iogos`
**Status:** waiting on the maintainer — 2026-12-19. Eudaimonia `834d45c`
[already marks Apodeixis as paused](https://github.com/ajreynol/eudaimonia/blob/834d45c/tools/apodeixis/README.md#the-gate).
The remaining proposals are Elaphros (planning only at Tachyon `0da5b17`),
Workflow Launcher (an unadvertised Eudaimonia child) and Iogos (experimental
checker with a placeholder soundness proof at `0f0a93d`).
**Channel:** **internal** decision. Each parent records its own status.
**Next:** Decide which of the three, if any, to park.
**Prompt — `kanon`:** keep project activity separate from register footing.
**Prompt — `tachyon`:** clarify whether Elaphros is still in planning.
**Prompt — `eudaimonia`:** say whether Workflow Launcher has a current use.
**Prompt — `iogos`:** say whether work on soundness is planned.
**HUMAN FEEDBACK:**

## B56 — freeze governance, and settle what the freeze leaves open

**Task:** stop new governance work, and decide the leftovers an agent cannot.
**Entities:** `kanon`, `stathmos`
**Status:** waiting on the maintainer — 2026-12-19. The
[December 5 report card](../tools/stathmos/docs/report-card.md) replaced
September's grades. The volunteered-owner route was used for Logos and
Kairos on December 16. Two questions from the review remain.
- **LAW 10** covers testing another project's work for defects. Decide
  which, if any, of the report card, Epikrisis's audits and Euthyna's work
  meet that definition and need investigation records.
- **Discussion files** still require a person to name each topic acted on.
  [Kanon's five remaining topics](discussion.md) are `D1`, `D2`, `D10`,
  `D11` and `D29`.
**Channel:** **internal**.
**Next:** decide whether to record a rule that no new governance is added without
a real incident.
**Prompt — `kanon`:** make only the changes the maintainer names. This item is not
licence for another governance pass.
**Prompt — `stathmos`:** regrade only if asked.
**HUMAN FEEDBACK:**

## B33 — update the ethos user manual from sapheneia's advice

**Task:** correct the remaining supported issues in ethos's `user_manual.md`.
**Entities:** `ethos`, `sapheneia`
**Status:** ready — 2026-12-19. [Sapheneia's December recheck](https://github.com/ajreynol/eunoia/blob/06d64f3/tools/sapheneia/docs/feedback.md#the-recheck-2026-12-06)
keeps `EOM-01` and `02` fixed, marks `04` and `05` partly answered and
adds `16`–`18` on macro capture, `as` and string literals.
[Ethos `ea487f3d`](https://github.com/cvc5/ethos/blob/ea487f3d/user_manual.md#L2238-L2268)
now directs proofs to use `define` and limits `eo::define` to signatures.
The manual still calls `define` hygienic and describes substitution that
captures variables.
**Channel:** **upstream, by a person** — sapheneia is reached through eunoia.
**Next:** Reconcile `EOM-04`, `05` and `16` with the current manual and
[Noesis's binding examples](https://github.com/ajreynol/noesis/blob/ec96b96/docs/spec.md#binding-where-the-languages-differ).
**Prompt — `ethos`:** confirm the intended scope and capture rules.
**Prompt — `sapheneia`:** prepare the supported edits for `EOM-03`, `06`,
`07`, `11` and `15` separately from wording that needs a language decision.
**HUMAN FEEDBACK:**

## B44 — verify the investigation records and their evidence

**Task:** resolve the evidence gaps in the five declared investigations.
**Entities:** `kanon`, `anoieu`, `dokimasia`, `tachyon`
**Status:** in progress — 2026-12-19. The missing Ethos reference is
Andrew Reynolds et al., [*Ethos: A Fast Proof Checker for the Eunoia Logical Framework*](https://doi.org/10.1007/978-3-032-32589-1_19),
IJCAR 2026, Part I, pp. 305–314. The [register](../scripts/ecosystem/ecosystem.json)
still has a placeholder. The five investigations still need maintainer
evidence for `scope`, `started` and `closes`.
**Channel:** **internal** review. A person carries any requests for evidence.
**Next:** Replace the publication placeholder with the verified citation.
**Prompt — `kanon`:** check the records against maintainer evidence. `started`
records when work began, while `declared` records when the declaration was
written; do not reconstruct a start date without that evidence. Review whether
heuresis and elaphros need declarations on the same basis as metagraphe.
**Prompt — `anoieu`:** supply evidence for the scope, start and closing
conditions of your three recorded investigations. The December 16 LAW 9.4
offers cover Logos and Kairos. Clarify whether your testing of Kairos
needs its own declaration alongside the existing Logos record.
**Prompt — `dokimasia`:** supply that evidence for the cvc5 investigation.
**Prompt — `tachyon`:** supply that evidence for metagraphe and clarify whether
heuresis or elaphros also qualify for declaration.
**HUMAN FEEDBACK:**

## B39 — clarify whether discussion links advertise an unadvertised child

**Task:** align the written advertising rule and the checker's coverage.
**Entities:** `kanon`, `eudaimonia`, `anoieu`
**Status:** waiting on the maintainer — rechecked 2026-12-19. The
[policy](policy.md#child-projects) forbids links inward from anything a user
reads. At Anoieu `b803644`, `check_child_unadvertised` checks the parent's
README and `shared_surfaces` also observes its documentation index. Neither
settles discussion links. `D23` raised the question with eudaimonia and was
removed on 2026-12-05; this item now carries it.
**Channel:** **internal** decision, then **discussion** if implementation
needs to change in anoieu.
**Next:** decide whether the parent's discussion may link to an unadvertised
child, and state the resulting policy and checker coverage consistently.
**Prompt — `kanon`:** resolve the concrete question about discussion links
before asking for broader checking.
**Prompt — `eudaimonia`:** the question remains open; no new correspondence
format or status field is needed to decide it.
**Prompt — `anoieu`:** after the policy decision, align the check or its stated
coverage with that decision.
**HUMAN FEEDBACK:**

---

## How to maintain this page

- Order items by priority, highest first. Move whole items without changing
  their ids. Never reuse an id. **The next unused id is `B64`.**
- Keep at most 24 active items. Remove completed or abandoned work; Git and
  the relevant project records preserve the outcome. Review the cap when the
  entity count changes, recording any increase and its reason in
  [`history.md`](history.md).
- Keep items for concrete unresolved work. Optional notices and extra
  bookkeeping alone do not need an open item.
- A person may edit any field. **HUMAN FEEDBACK** takes precedence over the
  other fields; leave it empty until feedback is given.

Use these fields in order:

| field | what it holds |
| --- | --- |
| **Task** | the work in one sentence |
| **Entities** | involved ids from [`ecosystem.json`](../scripts/ecosystem/ecosystem.json) |
| **Status** | `ready`, `in progress`, `waiting on <entity>`, `blocked on <what>`, `not started`, or `parked`, with a date or reason |
| **Channel** | `internal`, `discussion`, `findings`, or `upstream, by a person` |
| **Next** | one next action |
| **Prompt — `<entity>`** | a draft request for each entity involved |
| **HUMAN FEEDBACK** | the maintainer's direction |

**Prompts are drafts.** A person carries anything outside this repository.
Use `discussion` where the recipient keeps a discussion file, `findings` for
defects through [anoieu's bug database](https://github.com/ajreynol/anoieu/blob/b8036446b6e14b274088f93dab6646589d4461da/bug_db/README.md)
and [reporting policy](https://github.com/ajreynol/anoieu/blob/b8036446b6e14b274088f93dab6646589d4461da/bug_db/reporting-policy.md),
and `upstream, by a person` for other external messages. Check the recipient's
tree; child projects are reached through their parent. `internal` work stays
here.

Close an item when its work is complete or no longer worth pursuing.
Delivery alone does not resolve the underlying work. Role handoffs follow
[`roles.md`](roles.md#how-a-role-is-handed-off); a board item is not a prerequisite.
