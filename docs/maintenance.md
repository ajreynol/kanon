# Maintaining kanon

**If you are a human maintaining this repository — possibly by directing an
agent — start here.** Shared requirements are in [`policy.md`](policy.md) and
[`laws.md`](laws.md); each command documents itself at the top of its own file.

**Written by an agent, for you.** If a line here does not match what a tool
actually says, the tool is right and this page is stale.

## Where to start

1. **Read the register**: `scripts/eo_status_audit`. One line per tool: its
   footing, policy result, productivity evidence, checkout and purpose. The notes
   below the table are the actionable part; each names a disagreement and whose
   move it is. `--help` explains every column.
2. **Read [`board.md`](board.md)** for what is outstanding and in what order.
   [`roles.md`](roles.md) says whose each thing is.
3. **Check [the supervision ladder](#the-supervision-ladder)** before editing a
   document on it.
4. **Run the checks**: install
   `tools/stathmos/audits/requirements.txt`, then
   `python3 -m unittest discover -s tests -v`,
   `scripts/eo_status_audit --check`, `scripts/eo_tooling_audit --check` and
   `python3 tools/stathmos/audits/policy_check.py --root .`.

[`scripts/ecosystem/ecosystem.json`](../scripts/ecosystem/ecosystem.json) is
the authoritative register. An entry with `status: president` names the holder,
and the offline audit rejects more than one.

## What this repository is responsible for

| what | where |
| --- | --- |
| policy and joining | [`policy.md`](policy.md) |
| the development vision | [`vision.md`](vision.md) |
| the name register | [`glossary.md`](glossary.md) |
| the register and installation exceptions | `scripts/ecosystem/` |
| the status, CI and tooling audits, maintained by stathmos | `scripts/eo_status_audit`, `scripts/eo_ci_audit`, `scripts/eo_tooling_audit`; see [stathmos](../tools/stathmos/README.md) |
| the laws, the board and the role register | [`laws.md`](laws.md), [`board.md`](board.md), [`roles.md`](roles.md) |
| significant events and amendments | [`history.md`](history.md) |

**The analyzer, the fuzzer, the policy checker and the findings workflow are
[anoieu's](https://github.com/ajreynol/anoieu).** A change to the shared policy
can affect other repositories even though the file is local, which is what the
ladder is for.

## Recording a new project

A person chooses its footing and authorizes any new repository. `eo_init` can
draft a README for new work or for a project leaving a child directory.

1. Read the project's own description, where
   [LAW 9](laws.md#law-9--external-research-release-publication-and-permitted-comparisons)
   permits it. Record its footing and evidence in `ecosystem.json`.
2. Include its existing children under it. Record names in use in
   [`glossary.md`](glossary.md); unused naming ideas stay with their proposals.
3. Record its tooling in
   [`ecosystem_tooling.json`](../scripts/ecosystem/ecosystem_tooling.json). The
   kinds, required fields and exclusions are described in
   [stathmos's tooling audit](../tools/stathmos/README.md#the-tooling-audit).
4. Run `scripts/eo_status_audit --check` and the regression suite. An existing
   checkout outside the usual locations goes in `scripts/repos.local`, one
   `ID PATH` pair per line; local paths do not belong in the shared inventory.

For each president, member and child, review the evidence for
[productive entities](laws.md#law-11--productive-entities):
`eo_status_audit --all --verbose` shows it. The report changes no membership
and is not a CI gate. Joining through `eo_join` is the owner's choice.

When a name enters use, add it to the glossary with its footing or parent; when
a project moves, update its inventory location and glossary label together. The
offline suite compares glossary labels with the register, which does not check
that a definition is right.

## The contract

**What you supply:** direction, and the decisions that are nobody else's.

**What comes back:** changed files left unstaged in the working tree, a summary
of what was done and left, and the output of the checks that were run.

**What never comes back:** anything sent to another repository, any repository
created, anything pushed, posted or published. No code here can do those; a
person carries them.

**Working with an agent.** Read the available evidence before asking. Ask only
when readings would lead to different actions, and otherwise continue. Before
making a claim about another project, read the source at a named revision, date
the claim, and say what could not be checked. When asked to stop, stop and say
what changed. When work is committed while still moving, a one-line note naming
the commits and what they actually carry keeps the history walkable.

**Make changes a person can review.** The standard is not only that a change is
correct, but that its reviewer can tell. Prefer the smaller change and the
diff that reads in order. Weakening a claim needs nobody; strengthening one
needs a person, because the agent produced the evidence for it.

### The decisions only you can make

- starting or ending a child project, or changing its scope;
- creating a repository;
- a footing in `ecosystem.json`, which no script writes;
- granting a role, and approving a handoff;
- carrying anything to another repository, and to which;
- **naming which discussion topic** is acted on — "answer `koine-D9`", not
  "handle the koine topics";
- a stance on publishing;
- who is told about a change, when, and in what words.

## Prompting advice

Learned from sessions that went wrong.

- **Say which repository the prompt is for**, in the first line. These trees are
  alike and sit side by side.
- **Never ask a repository whether it should hold something.** It will find the
  case for it. Ask the register that would record it, or ask *what would you
  accept*.
- **Name the topic, not the pile.**
- **Say what you want back**: a judgement, a draft or a change.
- **Ask for removals, not only additions.** Ask what a new rule replaces.
- **State the conservatism you want**, and **give the principle rather than the
  edit** where you can.
- **Correct mid-turn**; a one-line correction is cheaper than a turn of rework.

## `INST-3` — do not outrun your own understanding

**Do not push development faster than you understand it.** An agent can always
build faster than you can follow; the constraint is you. Work you have not
understood is work you cannot be said to have decided on. When something has
been built that you have not had explained, ask for the explanation before
asking for the next thing.

*This has no matching rule for the agent, deliberately: it would move the
judgement to the party that cannot make it.*

## The supervision ladder

*Supervised* means: propose the change and its reason, and wait for a person.

| | document | what it takes |
| --- | --- | --- |
| 1 | [`vision.md`](vision.md), [the report card](../tools/stathmos/docs/report-card.md) | **ask first, always**, and at most five lines of diff |
| 2 | [`policy.md`](policy.md) | ask before changing a rule. Append; never renumber |
| 3 | everything else | ordinary work |

**The vision comes first because the party with the least standing to revise
it is the agent it governs**, and a report-card paragraph is a judgement about
somebody else's project. Five lines is a bound that cannot be argued with: a
larger change belongs in another document with one sentence pointing at it.
**Nothing may check the vision mechanically.**

**What a repository says about itself decides how freely you may work in it.**
Where its maintenance note says it is written by agents, ordinary work needs no
step-by-step approval. Where it says people write it, or says nothing, propose
and wait. Three gates hold whatever the note says: nothing is created or
published, nothing crosses a repository boundary, and
[the discussion gate](policy.md#the-gate-every-discussion-file-carries).

**Spend latitude on the work, not on machinery about it.** Governance is the
cheapest thing here to produce. Where a position of ours is blocking somebody,
resolve it rather than waiting to be asked again, and promise nothing we cannot
keep.

**When a page here moves, the notice names the old path and the new one**; a
deletion says what holds the content now. Links into another repository are
checked from neither end, so the mover writing them down is the only repair.
This is this office's commitment, not a rule for members.

## The scripts

`scripts/` holds deterministic commands and nothing that launches an assistant.
Commands that hand context to an assistant are koine's (`eo_init`, `eo_join`,
`eo_respond`, `eo_housekeeping`, `eo_topic`, `eo_child`, `eo_brainstorm`), and
each takes `--show-prompt` to print its instructions without running.

## The build

The `checks` workflow runs the offline regression suite and inventory
validation: document links, glossary labels, command behaviour, checker
discovery and child listings, with no network access. The `anoieu / policy` job
calls [anoieu's shared workflow](https://github.com/ajreynol/anoieu/blob/main/policy_check/README.md)
at `main`, asking for **policy contract 1**; nothing is pinned, so the
implementation behind the contract can change between two runs of one commit.
A local run of stathmos's launcher uses whatever anoieu checkout is on this
machine and establishes nothing about CI — the subject of `D1`. A passing build
establishes only what those checks exercise.

## The governance budget

**Every further page here has to displace a check, a finding, or an hour of
somebody else's reading** — the rule the report card grades this repository
against. The table makes it checkable: if prose grows between columns while
checks and findings do not, the rule was not kept. It is a record, not a limit.
Moving pages to another tree is not a saving.

| what (*files, lines*) | 2026-09-01 | 2026-09-19 | 2026-11-05 | 2026-12-05 |
| --- | --- | --- | --- | --- |
| tracked Markdown | 32, 15,142 | 25, 12,437 | 23, 8,206 | 23, 7,689 |
| — child projects | 10, 4,550 | 11, 3,409 | 11, 2,894 | 11, 3,040 |
| — **written prose** | 18, **9,450** | 14, **9,028** | 12, **5,312** | 12, **4,649** |
| Python | 54, 13,382 | 13, 3,294 | 16, 4,601 | 16, 4,576 |
| `scripts/` | 9, 2,481 | 5, 898 | 7, 1,038 | 7, 1,116 |
| anoieu checks (`EO` headings in `checks.md`) | 63 | 64 | 50 | 50 |
| anoieu ledger (`bug_db/bugs.json`) | 39 open, 43 closed | 2 open, 80 closed | 5 open, 85 closed | 4 open, 87 closed |

The 2026-12-05 drop is cuts to `discussion.md`, this page and `roles.md`, not
work earned. Earlier columns, and the reasons the September check counts are not
comparable, are in Git.

```
git ls-files '*.md'          | xargs wc -l | tail -1
git ls-files 'tools/*/*.md'  | xargs wc -l | tail -1
git ls-files '*.py'          | xargs wc -l | tail -1
git ls-files 'scripts/*'     | xargs wc -l | tail -1
```
