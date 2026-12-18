<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: MIT -->

# The two one-round briefs — a company dossier, a foundation brief

Two questions arrive again and again and are expensive when answered one
call at a time: "everything this company does with the Linux Foundation"
and "the headline numbers for this foundation" (or several foundations).
Their questions are fixed and independent of each other, so each is answered
in one resolve step followed by **one parallel round**: every data call goes
out in a single turn, because the reader waits for the slowest call, not for
the sum. This reference says which rows, in which lane, read how, and what
the answer prints. The guidance owns every parameter, grouping and switch of
each call; nothing here restates one.

What a brief never does: call the SQL assistant (no row needs it), loop one
tool over many candidates (the seats row is one organisation-wide call), sum
distinct counts across rows, or compute a start date by hand (the family's
default window or a stated trailing window, the dates read back from the
result).

## 1. Resolve (one step, in parallel)

Everything not yet done this session, together, before any data call:

- the guidance reads, for a caller with staff tools: for the company
  dossier, the standard-metrics guidance alone (no row uses the layer); for
  the foundation brief, both the standard-metrics and the semantic-layer
  guidance, because the project row is a layer call and the layer's guidance
  has to be read before the round, never inside it;
- the name: `search_b2b_orgs` for a company (legal name and parent), or
  `search_projects` for a foundation (its slug, never the umbrella: the
  Linux Foundation as a whole is no project). Where the organisation
  search shows nothing for this caller, take the stored name from the
  rejection of an organisation-scoped standard-metric call, which lists
  the stored names carrying data, parent alongside (the querying skill,
  section 3), and read the parent before saying the account stands alone.

Nothing else waits on anything else. A name this session already returned is
reused as is.

## 2. The fixed questions, one parallel round

One row per question. Every row is independent, so all calls go out in one
turn. The columns are the question in the reader's words, the lane and the
family or tool as the guidance names it, the reading, and what the answer
prints as its definition (the result's own definition sentence, quoted, not
paraphrased).

### Company dossier

Distinct people do not add across the by-project rows (querying skill,
section 5, item 6), so the contributors and maintainers rows each read the
company total, the headline, beside the by-project breakdown: one more call
each, in the same round. The by-project rows are never summed into it,
and each is listed with a limit and an order (the standard-metrics
guidance, "Reading results"); a truncated list is stated as cut, as the
querying skill's section 4.2 words it, and the company total is a count of
people, never the number of project rows.

The reading for every row but the seats row is the company with its
subsidiaries, over the
family's default window (trailing twelve months to today) or as of today for
a state family, unless the row says otherwise. A company that is itself a
subsidiary is read as itself and what sits under it; the dossier names the
parent and offers the parent's group as the next question.

| The question | Lane and family or tool | Reading | Printed definition |
|---|---|---|---|
| Which foundations is it a member of, and with what | standard metrics: memberships, one row per project (memberships attach at foundation level, so each row is a programme, a foundation; a consortium's series and fund are two rows) | as of today, project-account pairs | the result's definition sentence |
| In how many foundations is it a member | the same memberships reading, its rows counted as programmes (foundations; a consortium's series and fund count once), never as memberships | as of today; the answer says it counts foundations | the same sentence |
| Who contributes, how much, to which projects | standard metrics: contributors by project; contributions by project; and the contributors company total beside the by-project rows | trailing twelve months, bots excluded | each result's definition sentence |
| Who maintains what | standard metrics: maintainers by project, and the maintainers company total beside it | roster as of today, LF projects only | its definition sentence, with the family's caveats for per-project figures |
| Board and committee seats, with the membership's key contacts | `get_org_committee_seats`, asking for the contacts too: one call, never a key-contact or member search per project; the contacts are people, named only where naming individuals is appropriate (service-tools reference, "Contacts are people") | the account alone (the tool reads one organisation record; the subsidiaries' seats are a follow-up, never a loop); seats visible to you; the contact of record and the seat holder side by side, labelled, never merged | the tool's own scope; each side as recorded |
| Meeting attendance | standard metrics: the attendance family, by foundation and meeting type | trailing twelve months; people a floor, unattributed row said | its definition sentence |
| Event registrations and speakers | standard metrics: event registrations by event; speakers by event | events starting in the window | each definition sentence; speakers are people, a floor |
| Sponsorships | standard metrics: event sponsorships by event | events starting in the window | its definition sentence |
| Training and certifications | standard metrics: training enrollments; certifications | the family's window | each definition sentence |
| Which subsidiaries carry data | one separate reading of the widest family (contributions or memberships), one row per subsidiary | the same window as that family's row | its definition sentence |

About a dozen calls in all. The seats row's organisation gate and its
fallback are the service-tools reference's (a refusal is the gate, never "no
seats": read the contacts through the membership search and key-contact
tools and the seats through the roster search or the count tool, each
"visible to you"). Who works for the company by e-mail domain is not
something the tools give: the dossier says the company is the CRM account and
its subsidiaries, and that people attributed to it by e-mail domain alone are
not in it. No workaround, no SQL assistant.

### Foundation brief

The reading is the foundation and its projects, trailing twelve months to
today, or as of today for a state family.

| The question | Lane and family or tool | Reading | Printed definition |
|---|---|---|---|
| Member organisations now and a year ago | standard metrics: member organisations, two at-date reads in the round, today and the same day one year earlier (the reader named that date, so it is not a hand-computed window; the deck skill's org-briefing reference, Section 0, "Window", says the same-point-last-year rule) | distinct organisations, not memberships; both dates stated | each read's own definition sentence (a past date is date-based, today's is status-based), so the change is not presented as like-for-like |
| New and lost member organisations over the year | standard metrics: new member organisations; lost member organisations, each as a yearly series | the whole series, every row reported, the current year flagged as to date | each definition sentence, with what an arrival or a loss means there |
| Membership value today | standard metrics: memberships, total | list price, not dues billed | its definition sentence |
| Contributors, contributing organisations, contributions | three families: contributors; contributing organisations; contributions | trailing twelve months, bots excluded | each definition sentence; distinct counts never summed |
| Maintainers today | standard metrics: maintainers, total | roster as of today, LF projects only | its definition sentence and the family's per-project caveats |
| How many projects | the semantic layer's `pcc_project_count`, the project-directory count the plain-words entry "How many projects does X have" names, scoped to the foundation's own projects, its default status filter said | as of today | the guidance's wording of what it counts (Active projects that are not internal) |
| Project health | standard metrics: project health | latest snapshot on or before today | its definition sentence and its coverage |
| Event registrations over the year | standard metrics: event registrations | events starting in the trailing twelve months | its definition sentence |
| Meetings held | standard metrics: the meetings family | trailing twelve months | its definition sentence |
| Meeting attendance | standard metrics: the attendance family | trailing twelve months | its definition sentence; people a floor |

About a dozen calls in all. A foundation that is a consortium (a joint
development series and its fund) is read the way the guidance's consortium
paragraph says; the brief names the consortium's members.

The project row is the only row in the semantic layer. The guidance names its
metric and how a foundation's own projects are scoped, so the call goes out
in the same round as the others; the layer's guidance is read in the resolve
step for that reason. It is never the count of projects the service tools
return, which covers only projects onboarded into LFX v2.

### Several foundations

The costliest shape is the brief repeated per foundation. It is not run that
way. The same rows are read LF-wide, grouped by foundation in **one call per
family** wherever the family offers that grouping (member, new and lost
organisations, project health, meetings and meeting attendance).
Memberships attach at foundation level, so one call with no project named
already returns a row per programme. The families with no foundation
grouping (contributors, contributing organisations, contributions,
maintainers, event registrations) are read once per foundation, all in the
same parallel round: no cheaper route exists, and the distinct counts among
them do not sum across foundations. Never one SQL-assistant question per
foundation.

## 3. What the answer prints

One line per figure, in the reader's words, with its scope, its window and
its population (querying skill, section 4.2): "member organisations of the
foundation today, distinct organisations", never a column name. Then **one
provenance block for the whole brief**: a table with one row per figure
holding the scope sentence the result returned, the window as dates, the
definition sentence, the label where the figure is not governed ("visible to
you" for the seats row), and the unattributed or floor caveat where the
result's `applied` block carries one. The definitions are printed, not
summarised away: the reader of a dossier asks "what does this count" more
than any other follow-up.

For a community caller (no staff tools) the brief is the service-tool rows
only, each labelled "visible to you": the membership records, the seats and
contacts, the roster counts, the meeting counts. The brief says the governed
rows need staff access, and gives no company-wide or LF-wide total. When
the session lists `query_lfx_insights`, a community foundation brief
also carries the activity rows (contributors, contributing
organisations) from the LFX Insights tools, on the foundation's curated
collection, named as the collection and labelled LFX Insights. An
organisation row the tool refuses for want of an LFX membership is
reported as that access gate, with no figure in its place. Those
calls run one at a time, outside the parallel round, because the tool
asks callers to "Make calls one at a time"; the membership and roster
rows stay the service tools'.

## 4. When a row fails

- **A rejection with candidates** is resolved once: pick the candidate that
  carries data (querying skill, section 4.4), and re-run that one row alone.
- **An empty row** is reported as what it means (a wrong literal, an
  attachment level, genuine absence), never re-asked in another lane.
- **The seats row's gate refusal** takes the documented fallback.

No row is re-asked twice. The brief is delivered with the rows that ran, and
says which did not and why.
