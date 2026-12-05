# Evidence for the report card

**Recorded 2026-12-05, before writing the corresponding
[report card](report-card.md).** [evidence.json](evidence.json) holds full commit
pins, counts, CI observations, tooling observations and size subsets. This page
records what was measured and what the sources establish; grades belong in the
other file. It replaces the evidence of 2026-09-19.

## Sources and scope

This edition covers **nineteen repositories**: every entry of
[ecosystem.json](../../../scripts/ecosystem/ecosystem.json) that is neither a child
nor an outsider. Since September, telos (2026-11) and kairos (2026-11) joined
as members, hermeneia was promoted from eudaimonia on 2026-12-05, and pathos
was proposed as a candidate. Ethos-eoc and stathmos keep their separate entries.

The cutoff is **2026-12-05 21:05:44 UTC**. **Every pin is the repository's origin
default branch** after a fetch at the cutoff — what an install gets — rather
than whatever branch a local checkout had. The September edition used local
heads instead, so its logos and ethos pins (on `housekeep-0918` and
`rmDeprecated`) are not ancestors of these, and its cvc5 pin was older than
upstream. Every other previous pin is an ancestor of its new pin. Uncommitted
changes in local checkouts are excluded; pathos was cloned for this review.

Size uses epikrisis's [LOC instrument][loc-tool] at epikrisis `6f73f49`, the
same counting rules v2 as September, run over the committed trees at these
pins and replayed with `check_run`. Epikrisis's own [December 4 runs][loc-run]
cover seventeen repositories at slightly different pins and omit hermeneia and
iogos, so they are not this table. No report was written into epikrisis.

The tooling inventory, its audit and the registry are kanon's `8e6c865`.
CI results are `gh run list --commit PIN` at the cutoff: a recorded hosted run,
not a build repeated here. The reading behind each assessment was done at the
pins with `git show`, `ls-tree` and `grep`; nothing from any repository was
built or executed, except the one policy-check reproduction named below.

## Activity and size

Activity counts commits reachable from each pin with a committer date
**after the previous cutoff, 2026-09-19 15:53:09 UTC**, including merges. It is a
rough indicator of attention, not effort, usefulness or authorship. It is a
weaker one than in September: some projects are committed by agents in many
small commits (pathos 451, telos 237), others by a person in a few large ones.
A count comparison across projects says more about their habits than their
output. No AI-authorship estimate is made.

LOC uses counting rules v2: physical lines including blanks and comments,
tests, generated code and vendored source. Documentation includes docs,
prompts, licenses and recognized document filenames. JSON/JSONL, `.github/`,
metadata and unrecognized text are ignored. These are maintenance and reading
surfaces, not runtime, token or labor costs.

| repository, fixed revision | footing | commits since 09-19 | implementation LOC | documentation LOC | CI at the pin |
| --- | --- | ---: | ---: | ---: | --- |
| [aisthesis `cc7856b`][aisthesis] | member | 1 | 0 | 2,614 | policy passed |
| [anoieu `0e8414b`][anoieu] | member | 23 | 18,805 | 8,382 | passed |
| [cvc5 `2747bdb`][cvc5] | foundation | 245 | 1,038,116 | 16,601 | passed, with `cpc-logos` |
| [dokimasia `88185b3`][dokimasia] | member | 24 | 21,069 | 5,541 | passed |
| [epikrisis `6f73f49`][epikrisis] | member | 5 | 4,544 | 5,574 | passed |
| [eschaton `2ca9fb3`][eschaton] | member | 7 | 0 | 2,882 | policy passed |
| [ethos `4387d4c`][ethos] | candidate | 51 | 59,914 | 5,445 | passed |
| [eudaimonia `08ccaad`][eudaimonia] | member | 12 | 37,514 | 11,384 | passed |
| [eunoia `e45cec7`][eunoia] | member | 8 | 2,317 | 8,261 | passed |
| [hermeneia `30245e1`][hermeneia] | member | 17 | 3,843 | 3,045 | **policy failed**; no other CI |
| [iogos `9059131`][iogos] | associate | 6 | 698 **incomplete** | 931 | passed |
| [kairos `e98c461`][kairos] | member | 44 | 236,905 | 607 | passed |
| [kanon `8e6c865`][kanon] | president | 43 | 4,664 | 6,685 | passed |
| [koine `a20a578`][koine] | member | 13 | 11,852 | 2,406 | passed |
| [logos `c88e4c2`][logos] | member | 70 | 845,100 | 7,738 | passed, full proof |
| [paideia `a047b76`][paideia] | member | 6 | 1,146 | 9,177 | policy passed |
| [pathos `a152553`][pathos] | candidate | 451 | 1,240,665 | 8,270 | passed; proofs nightly |
| [tachyon `029e149`][tachyon] | member | 58 | 7,258 | 14,556 | **`checks` failed** |
| [telos `08f9a65`][telos] | member | 237 | 102,173 | 5,256 | passed, with TelosFull |

There are **1,321 commits**, of which **568** belong to members or the president:
telos 237, logos 70, tachyon 58, kairos 44, kanon 43. Kanon's share fell from
32.8% in September's four-day window to **7.6%**. Repository totals are
**3,636,583 implementation and 125,355 documentation lines**, with the iogos
omission below.

**Generated code dominates three totals.** About 97% of kairos's Lean is
generated (`Kairos/Gen/` 54,287 of 57,227; `verification/KairosVerification/Gen/`
169,291 of 173,570). Pathos's 1,055,806 Lean lines are about 1,030,800 generated
(`proofs-cpc/` 788,159, `generated/` 204,419, `proofs/` 63,228), and 149,008 of
its 166,446 Rust lines are generated; its hand-written `crates/` are 17,573.
Logos's `Cpc/Proofs/` is 755,157 lines, which its README says are AI-generated
per-rule proofs. Cvc5's count includes 317,238 lines of SMT-LIB regressions.

**Known coverage defect, still unfixed:** the classifier recognizes neither
Isabelle `.thy` nor `.ML`. Iogos's four `.thy` files total **2,277,768 bytes**
(11,207 lines) and its hand-written `.ML` (579 lines) is not counted either. Its
698 reported implementation lines cannot support a frugality grade.

## What the tooling audit establishes

At the recorded commits, **all 41 registered entries are present: 27 tools and
14 artifacts**. There are **eight inventory gaps**, all directories without an
entry: hermeneia's `Hermeneia`, `Instances`, `bench` and `probes`, and pathos's
`crates`, `generated`, `proofs` and `proofs-cpc`. Neither project has a tooling
entry yet. Five advisory layout notes remain: `ethos_eoc` (driver under
`tools/eoc/`, implementation in `plugins/`), `kairos_eoc` and
`kairos_verification` (split), `logos_verification` (sources under `Cpc/`) and
`telos_solver` (executables at the root). This is presence and inventory
coverage, not a build or a correctness result.

| repository | registered tools | registered artifacts |
| --- | --- | --- |
| aisthesis | — | — |
| anoieu | analyzer, fuzzer, policy checker | bug database |
| cvc5 | solver | proof signatures |
| dokimasia | analyzer, regression audit | bug database, rewriter report |
| epikrisis | history analyzer, LOC analyzer | report webpage |
| eschaton | — | — |
| ethos | checker, eoc compiler, plugins | — |
| eudaimonia | checker generator; euthyna's measurement tool | euthyna's webpage |
| eunoia | formatter | mimesis's tutorials |
| hermeneia | — (gap) | — |
| iogos | experimental Isabelle checker | — |
| kairos | checker, kairos-eoc | verification project |
| kanon | stathmos's audits | — |
| koine | bug database manager, ecosystem commands | — |
| logos | Cpc checker, CpcMini checker library, parser, installer | verification project |
| paideia | — | bootcamp tutorial |
| pathos | — (gap) | — |
| tachyon | job launcher, statistics profiler | heuresis's and elaphros's webpages, metagraphe's rewrite database |
| telos | solver | verification project |

**The inventory's own prose is stale in three places at kanon's pin.** The
`kairos_checker` entry says "no parser or CLI yet" and its note says CI does not
build `soundness/`; at `e98c461` both are false. The older telos note says CI does
not build `TelosFull`; at `08f9a65` it does. The registry's `why` for hermeneia
says the policy check passes; at `30245e1` the hosted run fails.

Child ownership remains distinct: euthyna, mimesis, stathmos, heuresis, elaphros
and metagraphe own their contributions, and their hosts get credit for making
them available, not a second count. No new child is separately graded.
[LAW 11](../../../docs/laws.md#law-11--productive-entities) observations: aisthesis
keeps its LAW 8 reference and kanon the presidency; eschaton still has no
registered deliverable or qualifying reference at its pin.

## Policy integration and databases

**Fifteen other repositories configure anoieu's policy check at their pins.**
Eleven call the shared workflow at `main` with contract `1`: epikrisis,
eschaton, eunoia, hermeneia, kairos, kanon, koine, logos, paideia, tachyon and
telos. Four pin a checker commit: aisthesis (`154228a`, contract 1), dokimasia
(`cde5672`), iogos (`662c79f`) and eudaimonia (`dc2c613`, dated 2026-08-31, before
the contract-1 commit). Fourteen are green at their pins; hermeneia is red.
Running anoieu `0e8414b`'s `policy_check.py --policy-version 1` locally on a
`git archive` of hermeneia's pin reports **0 failures**, so the hosted failure's
cause is undetermined; its log was not retrievable. A green run against `@main`
records anoieu's `main` at run time, not today's.

| database, at its pin | records | closed with a date | of those, with a commit |
| --- | ---: | ---: | ---: |
| [anoieu `bug_db/bugs.json`][anoieu-db] | 91 | 44 | 34 |
| [dokimasia `bug_db/bugs.json`][dokimasia-db] | 197 | 1 | 1 |
| [metagraphe `rewrite_db/rewrites.json`][metagraphe-db] | 19 | 0 | 0 |

Anoieu's 34 dated closures with commits are 25 cvc5 and 2 ethos analyzer rows,
and 7 fuzzer rows against ethos and logos. Dokimasia's database is byte-for-byte
unchanged since 2026-09-19; its later review lives in README prose. Metagraphe's
19 rows are all `candidate`. All three write through koine `e4e4e2e`, 12 commits
behind koine's pin. These are owner-recorded outcomes; no upstream fix was
reverified here.

## Reading behind the assessment

The measurements table links to each fixed front README. These observations add
specific evidence, without presuming that a documented command passed.

- **cvc5:** the CPC signature `proofs/eo/cpc/` (55 files, 15,881 lines) changed by
  +6,539/−3,203 lines since September. Cvc5 now pins both downstream checkers
  in its own tree (`contrib/get-logos-checker`, logos `926cb3a`;
  `contrib/get-ethos-checker`, ethos `c75bebd`), and its `cpc-logos` workflow
  requires that the pinned logos was regenerated from this signature and passed
  its own CI. That workflow's header states what it does not check: CpcMini, a
  changed rule statement, or any Lean build. Consumers copy the signature rather
  than pin a cvc5 commit (logos `install/defs/Cpc.cached.eo`, pathos
  `generated/cpc-checker/Cpc.cached.eo`). No solver build was run.
- **ethos:** the README still separates checking against supplied rules from
  establishing their soundness, and states "The core of Ethos, the checker in
  `src/`, is maintained by human developers". `NEWS.md` 0.2.6 lists about twenty
  fixes, including a term-table deletion bug and control characters in string
  literals. `src/` is 14,836 physical lines; the experimental `plugins/` is
  28,430, of which the new `rust_meta/` is 9,086. Cvc5's CI and pathos's
  differential harness both pin an ethos commit.
- **ethos-eoc:** `tools/eoc/README.md` documents Lean, per-rule SMT-LIB VC, SyGuS
  and a new Rust target from one `.eos` semantics set, and says it does not prove
  generated obligations or establish equivalence with the checker. CI builds the
  compiler, runs its tests and compiles and tests an emitted Rust checker.
  Three verified-checker projects pin an ethos commit for it: logos
  (`604726b`, `install/get-eo-compiler.sh`), pathos (`604726b`, `GENERATED.md`)
  and kairos (`d0302c1`, forked as kairos-eoc in `eoc/FORK_BASE`). Eudaimonia's
  template pins `947c5cd`, which is not on ethos `main`; iogos's `isabelle-meta`
  backend is on no branch found. `tools/eoc/` is 9,033 implementation and 1,679
  documentation lines; `plugins/` is shared and not attributable.
- **anoieu:** the analyzer (8,660 lines), fuzzer (3,427) and policy checker
  (2,425) are present, and the README says a clean run "does not establish
  soundness". `docs/experience.md` E10–E12 record ethos and logos fixes for fuzzer
  findings that "hold on replay": owner-recorded, not repeated here. Its
  generated tally lists 17 logos rows as not audited and 9 ethos fixes as
  awaiting landing. Growth since September is 2,955 lines, mostly fuzzer,
  analyzer, policy checker and tests.
- **logos:** the README states the theorem `correct___logos_check_proof` over
  parsed input, and names its boundaries: unverified parser and `Sexp`, ignored
  `include` and `reference`, run-time side conditions that fall back to
  `incomplete`, and an array semantics narrower than SMT-LIB. **CI now builds
  the full proof** on every non-draft PR and on `main`, split into a base job and
  six rule batches — about 6.7 hours of Lean from scratch — and publishes the
  build, which kairos, telos and pathos (`0fddfb6`, `926cb3a`) and cvc5 pin.
  `Cpc/Proofs/` is 755,157 lines (`Rules/` 291,930, `RuleSupport/` 357,886, single
  files near 1 MB); the README says these per-rule proofs and the parser are
  the only AI-generated parts, and "Logos is written and maintained by people."
- **telos:** an SMT solver: a Lean 4 port of cvc5's rewriter, preprocessor and
  theory engine with its SAT solver. `verification/TelosFull/Main.lean` states
  `solve_unsat_correct` and `solve_sat_correct` against Logos's satisfiability
  of the parsed input assertions, and `rewrite_correct` and `preprocess_correct`;
  `#assert_axioms` restricts them to the three standard axioms. **CI built the
  unconditional `TelosFull` theorems at the pin**, against Logos's published
  proof build, which it therefore trusts. Parsing, printing and the term
  translation are trusted (`TRUSTED.md`); there is no bit-vector solver, and
  strings, sets, quantifiers and nonlinear arithmetic are partial. Ethos checking
  of printed proofs and the cvc5-regression testbed are not in CI; the testbed
  record (`test/testbed/results.tsv`, 2026-12-01) solves 1,161 of 1,366 at 20 s
  with no wrong answer recorded. `Telos/` is 66,541 lines (Solver 32,130) and
  `verification/` 25,672, each about 7k generated.
- **kairos:** `kairos_refines_logos` states that Kairos accepting a refutation
  implies Logos accepting it, and the build checks that the statement uses no
  verification-only definition; `soundness/` composes it with Logos's soundness.
  A parser and CLI now exist (`lake exe kairos [--reference=…]`). CI checks
  regeneration, agreement with Logos on Logos's regressions, 25 test files, the
  verification and soundness builds, and standard axioms only. The speed claim
  rests on prototype figures in `docs/design.md`; no benchmark result is
  committed. Elaborating the generated programs peaks near 15.5 GB (CI comment).
  The README's rule and program counts lag the generated manifest.
- **hermeneia:** two Lean tactics, `telos` and `kairos`, share one bridge that
  turns a producer's refutation into `False` for the goal. Goals are
  quantifier-free `Int`, `Nat` and `Bool` with uninterpreted functions. Each
  proof uses one `native_decide`, so the Lean compiler is trusted, and the
  README says so; `Bridge.lean` and the README disagree about whether Logos
  contributes two more. The committed comparison (`bench/compare-2026-12-05*`)
  records 38/38 for both tactics against lean-smt's 27/38 on goals written here,
  but predates the last two code commits. The instance projects pin telos
  `11f2d74` and kairos `e98c461` and are not built by any CI; the README says
  "There is no CI". It is the only project at any pin that consumes telos or
  kairos.
- **eudaimonia:** `new_checker/` holds no generated checker output: about 16.8k
  of its 29,448 lines are Logos specification snapshots, including three
  byte-identical 2,381-line `smt.eos` copies, and about 12.4k are templates. The
  README says generated rule proofs "still begin as `sorry`". CI generates,
  builds and byte-reproduces seven configurations on Linux and one on macOS.
  Euthyna's December 4 snapshot records Logos `760d46c` with 630/630 rules
  proved, but with build measures off. Only eunoia's mimesis tutorial documents
  running the generator, with no pinned revision. Eight of the twelve commits
  were hermeneia's, now gone; noesis and apodeixis are untouched since
  2026-09-20.
- **dokimasia:** the new `rewriter_report/` is 909 SMT-LIB probes (8,681 lines)
  and 437 lines of Python over 447 rules, reproducing cvc5#13039 and listing
  five proof-side defects; its README says the reviewers were model agents and
  the probes ran on binaries 193 and 478 commits before the pin. Two cvc5 changes
  are recorded as acting on its outputs (#12959, #12973; owner-recorded). The five
  defects are not in its database.
- **koine:** `bug_db_manager/` (1,780 lines) and `eo_cmd/` (4,320) are present.
  Three consumers pin `e4e4e2e` by lock file — anoieu, dokimasia and, new,
  metagraphe — and since that revision the append path they call is unchanged.
  `eo_cmd` has no pinned consumer. No commits since 2026-09-28.
- **epikrisis:** its December 4 history and LOC runs cover seventeen repositories
  and this review reused its LOC instrument at its pin. The `.thy` omission the
  September edition found is not fixed, and its subject rule drops associates.
  Five commits, two of them report refreshes; 2,260 of its documentation lines
  are the research children martyria and zetesis.
- **tachyon:** the launcher (1,063) and profiler (1,306) are unchanged in code
  since September; the last recorded launch is 2026-09-23. `tools/` holds 12,408
  documentation lines, all the three children's research markdown, including
  two directions files of 2,688 and 1,008 lines. Raw results stay host-only by
  design. Its own `checks` workflow has failed on every run since 2026-11-14.
- **eunoia:** the README now describes `eo_format` ("the one program in this
  tree") with its `--check` and `--diff` modes, and CI runs its 14 cases. The
  README also says it "has no consumer outside this tree", which `git grep` at
  the other pins confirms. Sapheneia's `.eos` reference (1,370 lines, copied
  from ethos on 2026-09-19) is linked from ethos, logos and eudaimonia.
- **paideia:** `bootcamp/` (7,902 documentation lines) is the tutorial, with a
  stated cvc5 baseline and a link checker that CI does not run. The children's
  ledgers both read "Empty": no pull request reviewed, no issue worked. No
  commits since 2026-09-21.
- **iogos:** "EXPERIMENTAL … NOT FOR USE … no soundness proof"; `Soundness.thy`
  is still a 39-line placeholder. No commits since 2026-09-20. The
  `isabelle-meta` backend it needs is on neither ethos `main` nor `ethosEoc3`.
- **pathos:** `check_proof_correct_64` proves, without `sorry`, that `Correct` on
  64-bit implies the assumptions are unsatisfiable in Logos's semantics, for a
  checker compiled from CPC to Rust by ethos-eoc and translated to Lean by
  Charon and Aeneas. The trusted base is listed: parser, elaborator, adapter,
  33 allowed axioms, the translators and Logos's definitions. The proof runs
  nightly, not on push. `generated/cpc-checker/proofs/` (188,441 lines) duplicates
  `proofs-cpc/CpcProofs/`. The registry's "ethos reimplementation" lags the README,
  which says pathos "no longer aims to replace Ethos". No other pin depends on it.
- **aisthesis:** documents only; one commit since September, which added a
  brainstorm and removed its recommendations. Its LAW 8 role is unchanged, and
  eudaimonia's `docs/autarkeia.md` cites it. Three of its ten survey rows are
  unsettled by its own account.
- **eschaton:** research notes; "No solver is built here." Its `tools/telos/`
  notes describe telos at `5661141`, 165 commits before the graded pin, still
  saying "No solver is built", while the registry describes a solver. The
  children cvc6 and hawkeye are one-page proposals.
- **kanon and stathmos:** kanon's documentation fell from 12,236 to 6,685 lines
  and `docs/misc/` is gone; implementation rose from 3,322 to 4,664, of which
  stathmos is 4,458 (with tests) and 980 documentation lines. Ynoia, a kanon
  child, is 1,497 documentation lines. At kanon's pin the report card and its
  evidence are dated 2026-09-19 — consistent with each other, eleven weeks old,
  and silent on three members — and the inventory has the hermeneia gap and the
  stale notes above. Both entries are self-assessments.

## Reproducing the measurements

Use the full pins in `evidence.json`. For each repository:

```sh
git -C CHECKOUT rev-list --count \
  --since-as-filter=2026-09-19T15:53:09+00:00 \
  --until=2026-12-05T21:05:44+00:00 COMMIT
```

For LOC, export `loc_analyzer/bin/loc` with `git show` at the recorded epikrisis
commit and import it with `SourceFileLoader`. Pass each source record to
`count_tree(source, checkouts, [])`, where `checkouts/ID` is its Git checkout,
in the JSON's source order; `write_run` then `check_run(run_dir, checkouts)`
replays them. The per-file SHA-256 must equal `method.loc_files_digest_sha256`.
Subsets are sums by repository, path prefix and category.

For tooling, load both inventories and the audit at kanon's pin, build `Tree`
objects from `git ls-tree -r` at each pin with `root=None`, and pass them to
`inspect` in place of `local_tree`. A normal `eo_tooling_audit --check --local`
reads working trees and may differ.

This round did not build any project, rerun benchmarks, execute tutorials,
check deployed webpages or verify upstream outcomes. A CI pass is a hosted
record; a documented command, a file's presence and a passed execution remain
distinct evidence.

[loc-tool]: https://github.com/ajreynol/epikrisis/blob/6f73f49f1208dfa51d68f0bcf17337c90cb64ee1/loc_analyzer/bin/loc
[loc-run]: https://github.com/ajreynol/epikrisis/tree/6f73f49f1208dfa51d68f0bcf17337c90cb64ee1/loc_analyzer/runs/eunoia-ecosystem/2026-12-04
[aisthesis]: https://github.com/ajreynol/aisthesis/blob/cc7856b8cefab59dcbc8e8ee9167e4ddf1227b94/README.md
[anoieu]: https://github.com/ajreynol/anoieu/blob/0e8414b5ed496a7a58dd4942cdb7a508a21ca963/README.md
[cvc5]: https://github.com/cvc5/cvc5/blob/2747bdb2be1195a6d45199884d8dfe140c1e6311/README.md
[dokimasia]: https://github.com/ajreynol/dokimasia/blob/88185b327fc540f7ebbf4de1d0a8dcfd803a6b97/README.md
[epikrisis]: https://github.com/ajreynol/epikrisis/blob/6f73f49f1208dfa51d68f0bcf17337c90cb64ee1/README.md
[eschaton]: https://github.com/ajreynol/eschaton/blob/2ca9fb382198328083773c2a6bd242c9b6e97c17/README.md
[ethos]: https://github.com/cvc5/ethos/blob/4387d4c6a757cb43ca465959bccd4c4b4a04d84a/README.md
[eudaimonia]: https://github.com/ajreynol/eudaimonia/blob/08ccaad86bc855b59ae3de59cb7e2ba194b4a0d8/README.md
[eunoia]: https://github.com/ajreynol/eunoia/blob/e45cec743637ef5bb272d7b7a12bbd6e3d442bb0/README.md
[hermeneia]: https://github.com/ajreynol/hermeneia/blob/30245e1a2d5dd858921610767820c96497e39413/README.md
[iogos]: https://github.com/ajreynol/iogos/blob/9059131dd0ce5840fc860bfacd468d1b1078c337/README.md
[kairos]: https://github.com/ajreynol/kairos/blob/e98c461a77e70c17565c6d4e1727e72ad931522e/README.md
[kanon]: https://github.com/ajreynol/kanon/blob/8e6c865ef33ca250af7cf73125f580d6b98307f3/README.md
[koine]: https://github.com/ajreynol/koine/blob/a20a5784818b726d5f83d53ecb158f4558b33868/README.md
[logos]: https://github.com/cvc5/logos/blob/c88e4c2d16e9e5da9c5a234552a259092a669219/README.md
[paideia]: https://github.com/ajreynol/paideia/blob/a047b764b3b521cd8c5ca0e83cc302feb20a7ff7/README.md
[pathos]: https://github.com/daniel-larraz/pathos/blob/a152553d351836e53d3eb0c2f56a891d81b4ef3d/README.md
[tachyon]: https://github.com/ajreynol/tachyon/blob/029e1492ea622d2604cfef42950c57433295bdbf/README.md
[telos]: https://github.com/ajreynol/telos/blob/08f9a65d349b6a8c61779d90f66a7ffd6f30f55e/README.md
[anoieu-db]: https://github.com/ajreynol/anoieu/blob/0e8414b5ed496a7a58dd4942cdb7a508a21ca963/bug_db/bugs.json
[dokimasia-db]: https://github.com/ajreynol/dokimasia/blob/88185b327fc540f7ebbf4de1d0a8dcfd803a6b97/bug_db/bugs.json
[metagraphe-db]: https://github.com/ajreynol/tachyon/blob/029e1492ea622d2604cfef42950c57433295bdbf/tools/metagraphe/rewrite_db/rewrites.json
