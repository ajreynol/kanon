# The laws

Laws, followed voluntarily. They describe the ecosystem's
[footings][footing], the presidency and its obligations, and what we owe to projects
outside the ecosystem. Programs can check recorded facts and policy compliance;
passing those checks does not establish that these commitments have been met.

`docs/roles.md` records who holds each responsibility; project charters
define its scope. [`docs/maintenance.md`](maintenance.md) locates the current tools
and registers, and [`docs/policy.md`](policy.md) states the shared requirements.
Moving a responsibility or its files does not itself change a law.

The president maintains these laws under
[LAW 7](#law-7--maintaining-and-amending-the-laws). They are written by the people
they govern and give no authority over anyone who has not adopted them.

<a id="nobody-here-is-an-ai-agent"></a>
<a id="people-are-responsible"></a>

The human maintainer decides what a repository adopts and may withdraw that
choice. When these laws say a repository acts, they mean its maintainer acts.
The [president][president] is the maintainer of the repository holding that office.

Agents may produce work under a person's direction, but hold no office, role or
footing and make no decisions on their own behalf. A person commits, pushes,
creates repositories, sends messages to other projects, changes footings and
transfers responsibilities.

The people directing the work remain responsible for it, including errors in
agent-produced text or code. Human involvement does not guarantee safety.

<a id="the-same-owner-loophole"></a>
<a id="separate-repositories-and-independent-oversight"></a>

Moving work between repositories controlled by one person does not make its
oversight independent. For example, if one person maintains both a tool and
the repository that audits it, the audit is still under that person's control.
Separating the work can help organize it. A claim of independent oversight must
also say who can make decisions independently of the person whose work is being
reviewed.

<a id="what-these-laws-do-not-settle"></a>

These laws leave the following questions unsettled:

1. How the presidency would move, if it ever does. It rests on a person's
   decision; no election or procedure is established here.
2. Who says no. Nothing here overrules a president, and [LAW 7](#law-7--maintaining-and-amending-the-laws) gives the
   president the page it would be overruled from.
3. Whether anything outweighs a request to stop.
   [LAW 10.2](#law-102--stopping-public-reporting-and-contact-on-request) has
   no exception for a defect somebody else's users are exposed to. Until that is
   settled, the rule as written is the rule.

<a id="law-1--the-ecosystem-is-a-set-of-footings-and-member-is-only-one-of-them"></a>

## (LAW 1) — Ecosystem footings: membership and other relationships

A [footing][footing] records a project's relationship to the ecosystem.

| footing | what it means | whose act it is |
| --- | --- | --- |
| [member][member] | adopts the shared policy and verifies compliance through a method that policy accepts | theirs. They declared it |
| [associate][associate] | records on its own maintenance page what it holds itself to, and puts no declaration on its front page | theirs |
| [president][president] | a member that also holds the office | a person's. Bestowed, and theirs to take back |
| [candidate][candidate] | we would like it to join and it has not | ours. Wanting somebody to join is not their joining |
| [foundation][foundation] | the ecosystem exists to serve it and it has joined nothing | ours, and nothing is asked of it |
| [child][child-project] | reached through its parent, on its parent's footing | its parent's, and nothing of its own |
| [outsider][outsider] | an external project we list for comparison, without proposing that it join the ecosystem | ours; listing imposes no obligation on the project |

Membership and association are a repository's own acts. Candidacy, foundation
and outsider status record our position about somebody else. A child's
footing follows its parent; the presidency is granted by a person. Recording
our interest in a project does not record its consent.

Each recorded footing includes its reason. A repository may withdraw its
membership or its self-imposed association.

Listings we make about other projects impose no obligations and do not speak
for their maintainers. Attribute any statements taken from a project's authors.
[LAW 9](#law-9--external-research-release-publication-and-permitted-comparisons)
sets the limits on recording and comparing outsiders' work.

<a id="law-2--a-member-follows-these-laws-policymdpolicymd-and-visionmdvisionmd"></a>
<a id="law-2--a-member-follows-these-laws-policymd-and-visionmd"></a>

## (LAW 2) — Membership: obligations and the right to leave

A member adopts the shared repository policy in [`docs/policy.md`](policy.md).
That is the whole of what membership requires of a repository, with one
condition: a member that tracks or investigates another project's work does so
under [LAW 9](#law-9--external-research-release-publication-and-permitted-comparisons)
and [LAW 10](#law-10--investigations-declaring-conducting-and-ending-one). The
development vision in [`docs/vision.md`](vision.md) is argued and binds nobody.

Only members are bound. A candidate, a foundation and an outsider are bound
by nothing here — those footings are our opinion, not their act, and no
law binds a repository because we decided to write its name down. A child is
bound exactly as its parent is, and no further.

A president is a member and this law binds it like any other. The office
adds responsibilities; it removes no membership obligation.

The policy is what a member runs, these laws are how the office behaves, and the
vision is the argument for what the whole thing is for. Where they disagree, the
pages need correcting; until they are, the policy decides what a member owes.

### (LAW 2.1) — A member's right to leave

A member may leave the ecosystem. [`docs/policy.md`](policy.md) describes the way
out.

<a id="law-3--there-is-a-president"></a>
<a id="law-3--presidency-appointment-authority-and-succession"></a>
<a id="law-5--the-registry-says-who-the-president-is"></a>
<a id="law-5--presidency-the-ecosystem-register-identifies-the-holder"></a>

## (LAW 3) — Presidency

One repository holds the presidency: at present, kanon. The office is standing
— it has no term and does not expire. It is carried out by that repository's
human maintainer, and it was bestowed by a person, who may move it.

The ecosystem register records the holder, and other pages that disagree with
it are corrected. Its location and audit are described in
[`docs/maintenance.md`](maintenance.md).

<a id="law-33--authority-over-members"></a>
<a id="law-31--authority-over-members"></a>

### (LAW 3.1) — Limits on presidential authority

The president sets direction but has no authority over another repository,
including projects the ecosystem serves. It cannot commit to another tree or
require anything of a member beyond what
[LAW 2](#law-2--membership-obligations-and-the-right-to-leave) states. Holding the
office confers responsibilities without implying a project's merit.

<a id="law-31--transfers-with-the-office"></a>
<a id="law-32--transfers-with-the-office"></a>
<a id="what-the-office-carries"></a>
<a id="responsibilities-inherited-by-a-successor"></a>
<a id="law-32--transferring-presidential-roles-and-child-projects"></a>

### (LAW 3.2) — Transferring roles and child projects

Responsibilities and their holders are recorded in `docs/roles.md`. A role or
child project moves when a person decides it does: confirm the receiving
repository is in the ecosystem register, keep the role's id, update its holder,
and record in the same change what the previous holder retains.

<a id="law-32--policy-checking-and-status-auditing"></a>
<a id="law-33--policy-checking-and-status-auditing"></a>

### (LAW 3.3) — Separate responsibility for policy checks and status audits

Checking policy compliance and auditing ecosystem status are separate
responsibilities. The current holders are [anoieu](https://github.com/ajreynol/anoieu)
for policy checking and [stathmos](../tools/stathmos/) for
status auditing, as recorded in `docs/roles.md`.

Members remain responsible for satisfying the policy. Hosting or moving an
audit does not transfer the checking rules, change membership, or turn
mechanical observations into judgements against the vision.

<a id="law-4--the-president-writes-historymd-in-its-own-repository-and-a-letter-to-its-successor"></a>
<a id="law-4--presidential-records-historymd-and-the-successor-letter"></a>

## (LAW 4) — Presidential records

The president keeps three records: the history, the board and the role
register.

<a id="what-historymd-is-and-is-not"></a>
<a id="law-41--keeping-and-revising-the-terms-history"></a>
<a id="law-46--recommended-length-of-historymd"></a>

### (LAW 4.1) — The history

[`docs/history.md`](history.md) is a selective account of significant events,
amendments and their reasons. The president revises it as it sees fit. Aim to
keep it under 10,000 words; length never fails a build.

<a id="law-44--the-board-and-the-role-register"></a>

### (LAW 4.2) — The board and the role register

[`docs/board.md`](board.md) is **the ecosystem-wide priority list**: what is
outstanding anywhere, in one order, each item naming the next action and who
takes it. [`docs/roles.md`](roles.md) records responsibilities, one entry per
thing somebody is accountable for, under the tool that holds it. Each page
states its own format and id rules.

**The board is not a discussion file.** A
[discussion file](policy.md#the-discussion-file) belongs to one repository and
holds what it is saying to tools it names; the board is one ordered list,
addressed to nobody. Neither register delivers anything.

<a id="law-51--keeping-shared-documents-current"></a>
<a id="law-52--recommended-word-limits-for-shared-documents"></a>
<a id="law-8--the-shared-pages-are-kept-short-enough-to-read-in-one-sitting"></a>

## (LAW 5) — Keeping the shared documents current and short

The president keeps the policy in [`docs/policy.md`](policy.md), the vision in
[`docs/vision.md`](vision.md), the name register in
[`docs/glossary.md`](glossary.md) and the role register in `docs/roles.md`
current, clear and concise.

Aim for under 7,000 words each for the policy, the vision and the role
register's prose; this is guidance and never fails a build. Cut repetition, and
a change adding a rule states what it replaces or why it is worth the reading.

<a id="law-61--front-page-placement"></a>
<a id="law-62--describing-the-work"></a>
<a id="law-6--the-president-keeps-a-joke-about-its-own-name-on-its-readme"></a>

## (LAW 6) — Presidency: a README joke about the repository's name

The president keeps a prominent joke about its repository's name on its main
[`README.md`](../README.md). The joke must also describe what
the tool does. Keep humour on that front page, out of machine-readable output,
instructions, shared rules and comments about other projects. If a project's
maintainer says the joke is confusing, remove or replace it without argument.

<a id="law-7--the-president-maintains-this-page"></a>
<a id="law-71--recording-amendments"></a>
<a id="law-71--recording-amendments-to-laws-policy-and-vision"></a>

## (LAW 7) — Maintaining and amending the laws

The president maintains these laws and may add, remove or rewrite them, taking
advice from the rest of the ecosystem. No vote or amendment procedure is
required. Every substantive change to this page, to [`docs/policy.md`](policy.md)
and to [`docs/vision.md`](vision.md) is recorded with its reason in
[`docs/history.md`](history.md); editorial changes may rest on Git history
alone. These laws should stay shorter than the policy.

## (LAW 8) — Research boundaries: what Eunoia does not research

Eunoia sets limits on what it researches and how far it takes that work.
[aisthesis](https://github.com/ajreynol/aisthesis) currently maintains the
account of what the ecosystem does not intend to pursue, and why.

<a id="law-9--released-is-not-published-and-tracking-respects-the-difference"></a>

## (LAW 9) — External research: release, publication and permitted comparisons

This law governs whether we may inspect work by projects outside the ecosystem,
and how we record and compare it. What we may inspect, record or compare depends
on whether their code is released and their research is published.

<a id="what-tracking-is"></a>
<a id="comparing-our-work-with-external-projects"></a>

### (LAW 9.1) — Tracking external projects

For external projects, [tracking][tracking] records their work as context for
assessing our own. Its conclusions concern our work. Our tracking does not
necessarily establish differences in quality.

<a id="law-95--release-and-publication"></a>
<a id="law-91--release-and-publication"></a>
<a id="law-93--published-work"></a>
<a id="law-94--published-work"></a>

### (LAW 9.2) — Requirements for outsider status

An [outsider][outsider] is an external project that is both a **public tool** and
**published research**, or whose owners volunteer it under
[LAW 9.4](#law-94--owners-volunteering-external-tools). Outsiders may be tracked
by our tooling.

Unless its owners volunteer it, outsider status requires a public repository
**and** a reference to a publication. Record these in the `released` and
`published` fields of
[`scripts/ecosystem/ecosystem.json`](../scripts/ecosystem/ecosystem.json).

<a id="law-93--external-work-with-unknown-publication-status"></a>
<a id="law-96--external-work-with-unknown-publication-status"></a>

If publication is unknown, leave the project out of the register until it
qualifies, unless its owners volunteer it. On a volunteered entry, use
`unknown` when release or publication is unestablished, and `none` only when
its absence is established.

### (LAW 9.3) — Treating other research tools as private

Research tools that are not publicly available or refer to unpublished work
are **not** marked as outsiders and **cannot** be inspected or tracked, unless
their owners volunteer them under [LAW 9.4](#law-94--owners-volunteering-external-tools).
Otherwise, we treat them as private.

### (LAW 9.4) — Owners volunteering external tools

The owners of an external tool may volunteer it to be considered an
[outsider][outsider], even if it does not meet the release or publication
requirements. Record the offer in the entry's `volunteered` field with its
`date` (YYYY-MM-DD), `owner` and `evidence`. This record permits tracking under
the exception; it does not claim the work is released or published.

<a id="law-10--in-dioktes-when-we-go-looking-for-defects-in-somebody-elses-tool"></a>
<a id="law-10--external-defect-investigations-declaring-and-ending-a-pursuit"></a>

## (LAW 10) — Investigations: declaring, conducting and ending one

This law governs investigating another project's work. A repository is
[in dioktes][dioktes] when it actively searches for defects in another tool;
the term describes the pursuing repository's activity and gives its subject no
new footing or obligations. A progress or governance review is an investigation
under this law without being a defect pursuit.

Who may be investigated depends on the target.
[LAW 10.1](#law-101--declaring-an-external-defect-investigation) covers a
project outside the ecosystem, on the evidence
[LAW 9](#law-9--external-research-release-publication-and-permitted-comparisons)
requires; [LAW 10.4](#law-104--internal-public-investigations-of-members)
covers a member, where membership is the standing. Everything else here applies
to both.

**Every investigation is recorded, and so is its end.** A person decides and
declares it in
[`scripts/ecosystem/ecosystem.json`](../scripts/ecosystem/ecosystem.json), with
the pursuer, the target, the basis, the responsible maintainer, the scope,
when the work began, when it was declared, what closes it, and — separately —
its investigation state and its reporting-and-contact state. One target may
have several pursuers, and a closed investigation keeps its record. **An empty
register is not evidence that nobody is investigating anything.**

`scripts/eo_dioktes_audit` reads those records back and re-derives each basis
from the register as it stands now. **A basis lapses without the record
changing** — a member leaving under [LAW 2.1](#law-21--a-members-right-to-leave)
ends the standing LAW 10.4 supplied, and the declaration still reads as it did
the day it was written. What the command reports, a person acts on.

<a id="entering-it"></a>
<a id="starting-an-external-defect-investigation"></a>
<a id="law-101--declaring-a-pursuit"></a>

### (LAW 10.1) — Declaring an external defect investigation

An [outsider][outsider], a [foundation][foundation], a [candidate][candidate]
or an [associate][associate] may be targeted whenever
[LAW 9](#law-9--external-research-release-publication-and-permitted-comparisons)
permits [tracking][tracking] it, subject to the same conditions. **The evidence
is what permits it, not the footing**: a project we have recorded a position
about still needs its release and publication, or its owners' offer under
[LAW 9.4](#law-94--owners-volunteering-external-tools), before anybody goes
looking through its work.

Recording an investigation changes no footing and asks the target for nothing.
**Being listed is not consent.**

<a id="law-102--ending-an-investigation-on-request-or-resolution"></a>
<a id="law-103--ending-an-investigation-on-request-or-resolution"></a>

### (LAW 10.2) — Stopping public reporting and contact on request

If the target's maintainers ask us to stop, end public reporting and further
contact with them about the investigation, without appeal or argument.

<a id="law-103--a-defect-investigation-may-continue-privately"></a>

### (LAW 10.3) — Continuing an investigation privately

We reserve the right to continue investigating privately after such a request,
provided the work remains eligible under
[LAW 9](#law-9--external-research-release-publication-and-permitted-comparisons).

### (LAW 10.4) — Internal public investigations of members

Any Eunoia [member][member] is subject to internal public investigation of its
work and recorded commitments by other Eunoia members. In other words, the
ecosystem is justified in considering any Eunoia member a target of bug reports
by its other members.

Such investigation must be reconsidered if the member changes its footing in the
Eunoia ecosystem, based on the aforementioned policies.

## (LAW 11) — Productive entities

An **[ecosystem entity][entity]** is a repository recorded as
**president** or **member**, or a recorded **child project**. Candidates,
associates, foundations and outsiders are outside this definition, even when
`eo_status_audit` lists them.

Every entity should be **productive**, with at least one recorded basis for
its place in the ecosystem:

- **A deliverable:** an existing tool or artifact attributed to the entity in
  `eo_tooling_audit`.
- **A central reference:** an explicit reference to the entity and its purpose
  in these laws, [`docs/policy.md`](policy.md), or
  [`docs/vision.md`](vision.md).
- **A special role:** a current assigned responsibility, such as the
  presidency, recorded in the ecosystem register or [`docs/roles.md`](roles.md).

Apply this to each entity separately, including unadvertised children shown by
`eo_status_audit --all`. A parent's deliverable or role does not automatically
qualify its children. A charter or a proposed deliverable alone does not
satisfy the requirement.

The register's maintainer identifies an unmet requirement for human review.
Productivity is separate from footing and from judgements of quality.
[LAW 1](#law-1--ecosystem-footings-membership-and-other-relationships) and
[LAW 2](#law-2--membership-obligations-and-the-right-to-leave) still govern
membership and the obligations a child inherits from its parent.

<a id="law-12--human-maintainers-of-the-ecosystem"></a>
<a id="law-12--human-maintainers-who-is-accountable-and-where-they-are-named"></a>

## (LAW 12) — Human maintainers of the ecosystem

The people accountable for the Eunoia ecosystem as a whole are **named in a
shared document the president keeps current** under
[LAW 5](#law-5--keeping-the-shared-documents-current-and-short) — at present
[`docs/policy.md`](policy.md#human-maintainers), which carries the list itself.

**This list is kept primarily for accountability.** [People are
responsible](#people-are-responsible) puts the work, including agent-produced
text and code, on the people directing it; a reader who finds an error, a wrong
claim about their project, or an unwanted contact needs to know who that is
without reconstructing it from commit logs.

It records responsibility for the shared arrangement, not authorship or local
maintenance of each member repository or child project. Contributing to or
maintaining one of those projects does not itself make a person an ecosystem
maintainer. This law requires no separate human-maintainer roster or named
maintainer statement in a repository's or child's README.

Project author credits belong in [`AUTHORS`](policy.md#authors), with a link
from the README if useful. The README's maintenance note describes how the work
is produced and supervised without listing the people credited for it.

[entity]: glossary.md#entity
[footing]: glossary.md#footing
[member]: glossary.md#member
[associate]: glossary.md#associate
[president]: glossary.md#president
[candidate]: glossary.md#candidate
[foundation]: glossary.md#foundation
[child-project]: glossary.md#child-project
[outsider]: glossary.md#outsider
[dioktes]: glossary.md#dioktes
[tracking]: glossary.md#tracking
