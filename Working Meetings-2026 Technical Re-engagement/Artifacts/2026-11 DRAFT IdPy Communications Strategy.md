# DRAFT - IdentityPython communications strategy

_Governance & Fork Review workstream  coordinated by Laura Paglione ·
Communications & Outreach sponsor: Warren Anderson · draft started 12 Nov
2026, revised Dec 2026_

> [!NOTE]
> **This is a starting, written in the shape we expect the final version to take.**
> Sections marked ✍**Needed** are where the workstream needs your input. The
> starting positions come from workstream meeting notes and Alessandro's [gap
> analysis](IdentityPython_Gap_Analysis_Against_Open_Source_Best_Practices.md).
> They are proposals, not decisions. A summary of what's needed is [at the
> end](#whats-needed-to-finish-this-draft).
>
> **What changed in this revision:** the original draft is kept (now [Part
> 2](#part-2--where-to-go-for-what)). Part 1 is new. It adds the purpose,
> audiences, key messages, ownership, and measures the plan needs so the
> Communications & Outreach portfolio has outcomes it can own and report on.

**The goal:** anyone, whether a deployer, user, contributor, maintainer, or
partner organization, can find out what's happening in IdentityPython, where
to ask, and where decisions are recorded. The people who depend on
IdentityPython hear about the things that affect them without having to go
looking. People who could benefit from Identity Python are introduced to what
it might do for them.

**Two principles:**
1. **If it was decided, it's written down on GitHub.** Chat is for quick
conversation; GitHub is the record.
2. **Anything that affects deployers is pushed to them, not just posted.**
Releases, security advisories, and project status changes go out through a
channel deployers subscribe to.

---

# Part 1 - Strategy

## Purpose and scope

The Communications & Outreach portfolio makes sure IdentityPython:
* is **findable and understandable**: people can tell what each project does,
 its status, and who maintains it
* **informs the people who depend on it**: deployers learn about releases,
 security fixes, and status changes in time to act
* **grows its community**: potential contributors and maintainers know they're
 wanted and how to start
* **shows it is sustainable**: partner and hosting organizations can see the
 project is active and well run

**In scope:** the website, community channels (Slack, mailing lists, GitHub
Discussions), announcements, the town hall, outreach at community events, and
the public "where to go" information in each repository.

**Out of scope:** technical documentation content (owned by each project's
maintainers and the documentation work), and the security incident handling
process itself (owned by the [incident response
process](https://github.com/IdentityPython/Governance/blob/master/idpy-incidentresponse.md)).
This portfolio owns how security fixes are *announced*, in coordination with
that process.

> ✍ **Needed:** confirm the scope, and how this portfolio relates to the
> Governance & Fork Review workstream (for example, whether the sponsor owns
> this document after it's adopted).

## Who we communicate with

| Audience | Who they are | What they need from us | What we hope they'll do |
|---|---|---|---|
| **Deployers** | Universities, federations, research infrastructures, and companies running SATOSA, pysaml2, pyFF, djangosaml2, and other projects in production | Releases, security advisories, supported versions, project status, migration paths | Stay on supported versions; report issues; contribute back |
| **Developers using the libraries** | People building on pysaml2, idpy-oidc, cryptojwt, and other libraries | Current docs, compatibility information, a place to ask questions | Adopt the libraries; report bugs; send fixes |
| **Contributors and potential maintainers** | Current and prospective contributors, including people at deploying organizations | Where help is needed, how to start, how to grow into a maintainer role | Contribute; take on review, release, or maintainer roles |
| **Maintainers** | The people who maintain each project | Decisions, the re-engagement work, shared processes, each other | Keep their project's status and support information current; announce releases |
| **Partner and hosting organizations** | Organizations that host, fund, or employ people working on IdentityPython | Evidence the project is active, well governed, and sustainable | Keep supporting; give staff time to contribute |
| **The wider identity community** | Standards bodies, federations, and other identity open source projects | Where IdentityPython fits and what it's working on | Refer people to us; collaborate |

> ✍ **Needed:** check this list. Are any audiences missing? Which matter most for 2027?

## Key messages

These are the main things IdentityPython needs to say over the next year. Each
one should appear consistently on the website, in READMEs, at the town hall,
and in outreach.

1. **IdentityPython is active and re-organizing.** The 2026 re-engagement is
putting the basics in place: named maintainers, clear project status, shared
processes. Here's how to follow it.
2. **Here's the status of each project.** Every project is labeled using the
[project status](2026-11%20DRAFT%20IdPy%20Roles%20and%20Maintainer%20Model.md#project-status)
categories, and the website matches the repositories.
3. **Here's how to move off legacy libraries.** Where an older library has a
replacement (for example, `pyjwkest`, and the older OIDC/JWT split projects),
the migration path is published and linked.
4. **Here's how security works.** How to report a vulnerability, how fixes are
announced, and what we support (users are expected to upgrade rather than rely
on long-term backports).
5. **We need maintainers, and here's how to step in.** Especially for projects
under capacity strain, such as SATOSA. Contributing is part of how the project
runs, not an occasional appeal for help.

> ✍ **Needed:** agree the messages, and who reviews wording before it goes out.

## Announcements: security, releases, and status changes

This is the part of the plan with the most at stake: deployers of
authentication software need to know about fixes quickly.

| Event | Source of record | Announced through | Owner | Timing |
|---|---|---|---|---|
| Security fix | GitHub Security Advisory on the affected repository | The org-wide announcement channel ??; Slack | Project maintainers, coordinated with the incident response process | When the advisory is published |
| Release | GitHub Releases on the project | The org-wide announcement channel ?? (proposed: significant releases only) | Project maintainers | With each release |
| Project status change (for example, moving to maintenance-only, legacy, or archived) | Project README and the website | The org-wide announcement channel ??; town hall | Project maintainers, with ?? [who approves status changes] | Before the change takes effect where possible |
| Governance decision affecting the comm^Munity | The Governance or Meetings repository | The org-wide announcement channel ?? | Coordinator | When adopted |

**Starting position:** have **one** low-traffic, org-wide announcement channel
that deployers are told to subscribe to, and keep it for releases, advisories,
status changes, and major decisions only. Options: an announce-only mailing
list, a GitHub Discussions "Announcements" category, or both.

**When a project changes status, it should get:** a README banner, an updated
website entry, a link to the replacement or migration guide (if any), and an
announcement.

> ✍ **Needed:** choose the announcement channel; agree what counts as a
> "significant" release; confirm how security announcements coordinate with
> the incident response process; decide who approves status changes.

## Roles and access

| Role | Responsibilities |
|---|---|
| **Communications & Outreach sponsor** | Owns the outcomes of this plan; keeps it current; reports on the measures below; approves who can speak for IdentityPython |
| **Coordinator** | Runs the re-engagement communications: meeting notes, "current asks," town hall organization |
| **Project maintainers** | Keep their project's README, status, `SUPPORT.md`, and `SECURITY.md` current; publish releases and advisories; announce them |
| **Channel admins** | Administer each channel (website, Slack, lists, any social accounts); handle spam and membership |
| ✍ **Website maintainer(s)** | Keep idpy.org matched to the repositories and project statuses |

**Rules:**
* Every channel has **at least two admins** from different organizations, so
 no channel depends on one person.
* Shared account credentials are kept in ?? [a shared password manager or
 equivalent], not by individuals.
* Only ✍[named roles] post on behalf of IdentityPython (announcements, social
 media, statements to other organizations).

> ✍**Needed:** fill in channel admins from the inventory below; agree who can
 post on behalf of IdentityPython; agree where credentials are kept.

## Measures

The sponsor reports on these ?? [at each town hall / quarterly]. Targets are
proposals.

| Outcome | Measure | Starting target |
|---|---|---|
| People can find the right place | Active repositories with a `SUPPORT.md` and `SECURITY.md` pointing to the current channels | All active repositories by ?? [date] |
| The website is accurate | Website project list matches the repositories and their statuses | Reviewed and correct by ?? [date]; rechecked every 6 months |
| Questions get answered | Median time to first response in the Q&A channel | ?? [for example, under 7 days] |
| Deployers hear about what affects them | Security advisories and status changes announced on the announcement channel | 100% |
| The community grows | New contributors, and people taking on reviewer or maintainer roles | ?? [baseline first, then target] |
| People take part | Town hall attendance; questions and feedback received | Baseline from December 2026 |
| Channels are healthy | Every channel has two admins and an active purpose; inactive channels are retired | All channels by ?? [date] |

## Outreach

Beyond the project's own channels, IdentityPython should be visible where its
audiences already gather.

* Talks, lightning talks, or posters at community events attended by deployers
 (for example, federation and research-and-education identity meetings) ??
* ✍[list events for 2027 and who might present]
* Short updates through partner organizations' channels, where they're willing
* A short "IdentityPython is re-engaging" piece to accompany the December 2026
 town hall

> ✍ **Needed:** list 2027 events and possible presenters; list partner organizations willing to share updates.

---

# Part 2 - Where to go for what

_This part is written to be published as-is, for example on idpy.org and as an
org-wide `SUPPORT.md`._

| I want to… | Go to |
|---|---|
| Learn what a project does, its status, and who maintains it | [idpy.org](https://idpy.org) and the project's README |
| Report a bug or request a feature | The project's GitHub issues |
| Report a security vulnerability | The [private security reporting process](https://github.com/IdentityPython/Governance/blob/master/idpy-incidentresponse.md). Never a public issue |
| Ask a question or get help | ?? _[proposed: GitHub Discussions]_ |
| Chat with maintainers and contributors in real time | IdentityPython Slack ?? _[how to join]_ |
| Follow the re-engagement work | The [Meetings repository](https://github.com/IdentityPython/Meetings) (notes, agendas, and [artifacts](README.md)) and the [meeting calendar](https://www.addevent.com/calendar/tt4fnvvjjnsk) |
| Hear about releases, security fixes, and project status changes | ?? _[proposed: the org-wide announcement channel; per-project GitHub Releases for detail]_ |
| Get involved as a contributor or maintainer | ?? _[link to contributing guide and "current asks"]_ |

**Starting positions for the open rows:**
* **Questions ? GitHub Discussions.** It follows the "GitHub is the record"
 principle, answers stay searchable, and it avoids the spam problems seen on
 mailing lists. Slack stays for real-time conversation, not as the place
 answers live. (If the Slack workspace is on a free plan, older message
 history isn't kept.)
* **Releases ? GitHub Releases** as the record for each project, plus one org-wide announcement channel for releases, advisories, and status changes.

### Channel inventory

> ✍ **Needed:** fill in one row per channel. Spam has been a problem on at least one list. Project docs should also point to the right channel; for example, SATOSA's contribution guide doesn't mention the SATOSA mailing list.

| Channel | Purpose | Audience | Admins | Activity | Keep / merge / retire |
|---|---|---|---|---|---|
| idpy.org | Front door | All | ?? | ?? | Keep |
| IdentityPython Slack | Real-time chat | Contributors, maintainers, some deployers | ?? | ?? | Keep |
| ✍ [each mailing list] | ?? | ?? | ?? | ?? | ?? |
| GitHub Discussions (if enabled) | ?? | ?? | ?? | ?? | ?? |
| ✍[any <97>social media accounts] | ?? | ?? | ?? | ?? | ?? |

## The website

idpy.org is the front door. For each project, it should show:
* what the project does
* its **status** (see [project status](2026-11%20DRAFT%20IdPy%20Roles%20and%20Maintainer%20Model.md#project-status))
* its **maintainers**
* links to its code and docs, eventually through a single docs portal
* for legacy or archived projects, **what to use instead** and a link to
 migration guidance

It should also show how the projects relate to each other. Alessandro's
[project map](IdentityPython_Project_Map_By_Protocol_and_Type.md) is a
starting point.

> ✍ **Needed:** someone to review the website against the current list of
> repositories and remove or relabel outdated projects. The security page, for
> example, appears to list older libraries.

## In each repository

Every active repository should have, at minimum:
* a README stating the project's purpose, **status**, and maintainers
* a `SUPPORT.md` pointing to the Q&A channel, Slack, and the announcement channel
* a `SECURITY.md` pointing to the org-level security reporting process
* a contributing guide that names the right channels

An org-wide default (in the IdentityPython `.github` repository) can provide
`SUPPORT.md` and `SECURITY.md` for repositories that don't have their own.

> ✍ **Needed:** agree on a `SUPPORT.md` template and who rolls it out.

## Regular updates

| What | When | Who |
|---|---|---|
| Meeting notes in the Meetings repo | After each workstream meeting | Coordinator |
| "Current asks" on the [artifacts page](README.md) | Weekly | Coordinator |
| Community town hall | About twice a year (June 2026; next planned for December 2026) | Coordinator, with the workstreams; sponsor reports on communications measures |
| Release announcements | Each release (significant releases to the announcement channel) | Project maintainers |
| Security advisories | When published | Project maintainers, with the incident response process |
| Website and channel review | Every 6 months | Sponsor, with website maintainer(s) |
| Review of this plan | Once a year | Sponsor |

> ✍ **Needed:** confirm this rhythm is sustainable, and who can post
> announcements on behalf of IdentityPython.

---

## First steps

| When | Step |
|---|---|
| December 2026 | Agree scope and sponsor role with the workstream. Present the key messages and this draft at the town hall and collect feedback on channels |
| January 2027 | Complete the channel inventory; choose the Q&A and announcement channels; name two admins per channel |
| February 2027 | Review the website against the repositories and project statuses; publish the "Where to go for what" page |
| March 2027 | Roll out `SUPPORT.md` and `SECURITY.md` to active repositories; run the first release or advisory through the new announcement process |
| June 2027 town hall | First report on the measures |

## What's needed to finish this draft

**Strategy (Part 1)**
- [ ] Confirm scope and the sponsor's relationship to the workstream
- [ ] Review audiences and key messages, and who reviews wording
- [ ] Choose the org-wide announcement channel and what counts as a significant release
- [ ] Confirm how security announcements coordinate with the incident response process
- [ ] Decide who approves project status changes
- [ ] Agree who can post on behalf of IdentityPython, and where shared credentials are kept
- [ ] Set dates and targets for the measures
- [ ] List 2027 outreach events and partner channels

**Where to go (Part 2)**
- [ ] Where users should ask questions
- [ ] How to join Slack, and what it's for
- [ ] The channel inventory: current mailing lists, what each is for, admins, and which to retire
- [ ] Where releases are announced
- [ ] Someone to review the website
- [ ] A `SUPPORT.md` template and who rolls it out
- [ ] Confirm the update rhythm and who can post announcements

**Where the starting positions came from:** "GitHub is the record; Slack for
real time" from the [15
Sep](../Workstream-Fork%20Review/2026-09-15_ForkReview_Agenda-Notes.md) and
[29 Sep](../Workstream-Fork%20Review/2026-09-29_ForkReview_Agenda-Notes.md)
Fork Review meetings; website contents, the SATOSA mailing list example, and
the December town hall from the [30 Sep Governance
meeting](../Workstream-Governance/2026-09-30_Governance_Agenda-Notes.md);
putting the project map on the website from the [14 Oct Governance
meeting](../Workstream-Governance/2026-10-14_Governance_Agenda-Notes.md); the
outdated security page from the [Documentation
Inventory](2026-11%20DRAFT%20IdPy%20Documentation%20Inventory.md); portfolio
status, migration guidance, the security support model,
`SUPPORT.md`/`SECURITY.md` rollout, maintainer capacity, and organization-wide
metrics from Alessandro's [gap
analysis](IdentityPython_Gap_Analysis_Against_Open_Source_Best_Practices.md)
(sections 1, 2, 7, 9, and 10, and the recommended action plan). The audiences,
key messages, announcement process, roles, and measures in Part 1 are new
proposals from the Communications & Outreach sponsor.

