---
name: lfx-data-querying
description: "Answers LFX data questions: counts, shares, rankings, series, rosters, meetings, social listening, and a profile, dossier, brief or summary of a company or a foundation, with provenance."
---
<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: MIT -->

# Querying LFX data

For callers with staff tools, read the guidance once per session before
the first call:
`read_lfx_standard_metrics_guidance` for the standard metrics,
`read_lfx_semantic_layer_guidance` for the semantic layer and the SQL
assistant. They and the tool descriptions own the mechanics of a call:
every parameter, grouping, switch, default, literal, error and worked
call. This playbook owns the work: which tool answers which kind of
question, in what order, how the same figure differs across tools and why,
and how an answer is worded and sourced. It never restates a parameter.
Answer from fresh calls only. Community callers have neither these guidance
tools nor the standard metrics, layer or SQL assistant: follow the service-tool
routes below, label every reading "visible to you" (LFX Insights reads
excepted, below), and say when the requested LF-wide or company-wide
total is not available. A figure that is not available is reported as
not available and the answer stops there: it does not list the other
tools or areas the caller can read in its place, because a tour of what
is readable is read as an offer of a substitute, and no record count or
visible subset stands in for the figure asked. A question whose route is
a bounded reading for every caller, seats among candidates (section 2),
is answered by that route: the bound is the question's, not a
substitute.

When the session also lists `query_lfx_insights`, the LFX Insights tools
are a second data source and the rules below that name them apply: for
staff, both guidance documents open with a routing section, "Warehouse or
LFX Insights", that gives each question one source by topic; for callers
without staff tools, the tool "answers that activity too", read as section
2's non-staff row says, labelled "LFX Insights", not "visible to you".
Without `query_lfx_insights` those rules do not apply, with two
exceptions: a figure asked of LFX Insights by name, or a collection's
figure, gets "LFX Insights is not available in this session" and no
warehouse figure, which would answer another concept; and a figure the
reader brings from LFX Insights is checked by the `lfx-figure-checking`
skill (gotcha 15).

## 1. The tools, by the job they do

**Standard metrics** — `query_lfx_standard_metrics`. Governed recipes with
a fixed definition; the caller chooses only grouping, scope and dates, so a
re-run gives the same figure. First choice for any count, revenue, share or
series in a family the guidance lists: memberships and their movements,
contributors and contributions, maintainers, health and software value,
events, training, meetings. The governed lane that reaches a
project's whole tree and a company's subsidiaries at any depth. Every answer
carries an `applied` block saying what ran, with a `truncated` flag, and the
compiled SQL for anyone who asks how a figure was made. Mailing lists,
poll votes, webinars, EasyCLA and project maturity are not in it: the
guidance says they "have no family", and their recipes (19 to 23) are the
semantic layer's. Guidance: "Inventory", "The contract".

**Semantic layer** — `explore_lfx_semantic_layer`, then
`query_lfx_semantic_layer`. Named metrics and dimensions over the same
warehouse, for a grouping, filter or slice the families do not offer (a
consortium, a meeting type, a direct-children list, a dimension a family
has no switch for). Explore discovers names and stored values; query runs
them; how far its organisation and project dimensions reach (one hop,
the whole group, the subtree) is the guidance's "Scope" (Reach). Answers
are labelled ad hoc. Guidance: "Protocol", "Scope".

**SQL assistant** — `query_lfx_lens`. Generated SQL over the warehouse, for
cross-domain joins and hierarchy shapes no standard metric expresses.
Answers are labelled as generated SQL. Every answer opens with a **scope**
line (LF-wide when no project scope was set) and carries the SQL it ran.
Unknown slugs are rejected before any query runs. Never for social
listening (its own tools), seats (the committee tools), people rankings,
membership counts on any date or meeting totals — those are standard
metrics. This is the fallback lane, for the shapes and
domains the families and the layer do not cover yet: it interprets
everyday words on its own (see the plain-words reference), so it is the
last lane tried, and an answer that needed it says so in its provenance
("no governed reading for this shape today"). Guidance: "Routing".

**Service tools** — records, caller-visible counts and actions, never
warehouse totals. Counts: `count_lfx_resources`. Names:
`search_projects`, `get_project`, `search_b2b_orgs`. Membership records:
`search_members`, `get_member_membership`, the key-contact tools. Rosters:
`search_committees`, `search_committee_members`, `get_committee`,
`get_committee_member`, `get_org_committee_seats`,
`audit_committee_coverage`. Meetings: `search_meetings`, `search_past_meetings`,
`search_past_meeting_participants`, `search_meeting_registrants`,
`search_past_meeting_summaries`, `get_meeting`, `get_past_meeting`,
`get_past_meeting_participant`, `get_past_meeting_summary`. Lists:
`search_mailing_lists`, `search_mailing_list_members`, `get_mailing_list`.
Discord and email tools: actions on an explicit ask only. Anything counted
from these is "what is visible to you": say so. The craft for each group:
[references/service-tools.md](references/service-tools.md).

**Social listening** (staff only, warehouse-wide, not caller-visible): `get_social_listening_analytics`
for counts, trends and rankings, `search_social_listening_mentions` for the
posts themselves. Their own lane, not a service-tool count: nothing here is
"visible to you".

**LFX Insights** (only when `query_lfx_insights` is listed) —
`explore_lfx_insights`, then `query_lfx_insights`: the LFX Insights API,
read as the signed-in user, for the topics section 2 gives it. Explore
finds the endpoint and its parameters; query runs it and echoes the
endpoint, its definition, the project or collection and the window,
which the answer states (section 4.3). Its concepts (one project without
its subprojects, curated collections, CDP organisations) are in the
plain-words reference and the `lfx-figure-checking` skill's
why-figures-differ reference, "Warehouse and LFX Insights". Answers are
labelled "LFX Insights".

## 2. Which tool for which question

| The question asks for | Tool | Why this one | Label |
|---|---|---|---|
| A count, value, share, ranking or series in a family the inventory lists (members, dues, new and churned memberships, contributors, contributions, participants, maintainers, health, software value, registrations, sponsorships, speakers, training, certifications, meeting totals and attendance, including the attendance rate) | standard metrics | fixed definition, whole tree and all subsidiaries, `applied` block, repeatable | governed |
| A company's figure "including subsidiaries", or a foundation's "and its projects" | standard metrics | governed hierarchy readings for the families it covers | governed |
| Health: the average over a foundation's projects | standard metrics, the health family | the routing keeps "the average health of a foundation's projects" on the warehouse | governed |
| Health: one project's health score and its breakdown, when `query_lfx_insights` is listed | the LFX Insights tools | the routing sends one project's score to LFX Insights; without the tool, the health family answers it, or for "current" the layer's current-state reading the family points to (the plain-words reference, Health) | LFX Insights |
| A collection's figures, or a foundation as LFX Insights shows it, when `query_lfx_insights` is listed | the LFX Insights tools, on the foundation's curated collection, never the project of the same name | a collection is a group of projects curated in LFX Insights, not the LF project tree; the project of the foundation's name holds "only the foundation's own repositories" and "does not represent the foundation" (the routing's words); for staff, a foundation asked about without naming LFX Insights stays on the warehouse | LFX Insights |
| Badges, security and vulnerabilities, packages, stars and forks, search queries; development (pull requests, issues, code reviews, merge and review times, active days); contributor retention; the OSS Index, leaderboards, a project outside the LF; anything asked of LFX Insights by name — when `query_lfx_insights` is listed | the LFX Insights tools | the topics the routing gives LFX Insights; the warehouse keeps activity on LF projects and foundations (contributors, contributions, organisations, participants, maintainers, their trends, by country or region), memberships, revenue, accounts, events, training, meetings, committees and any figure for an LF report | LFX Insights |
| Contributors, activity or contributing organisations for a project or a foundation, from a caller without staff tools who has the LFX Insights tools | the LFX Insights tools, the only data lane for them; a foundation on its curated collection | the tool's "Which source" paragraph: with no warehouse tool listed, it "answers that activity too", and "For a foundation, use its curated collection"; the answer names the collection, never the foundation, and organisations are CDP organisations, said so, never member companies | LFX Insights |
| Social mentions, reach, sentiment, posts, who is talking about a project (staff) | the social listening tools: the analytics tool for counts, trends and rankings, the mentions tool for the posts | the dedicated lane the guidance routes to; never the standard metrics, never the SQL assistant; without staff tools, social listening is not available: say so, and use no other lane | social listening tool |
| How many projects a foundation or a parent has | the semantic layer's project-directory count, the one count for projects (the plain-words reference, "How many projects does X have"); never the project search or the count tool, which count only projects onboarded into LFX v2 | the guidance routes it to the layer; the plain-words entry gives the reading | ad hoc |
| Everything a company does with the LF, a company profile or dossier, or a question that lists several of its activities (memberships, seats, contributions, meetings, events, training) | the one-round brief ([references/one-round-briefs.md](references/one-round-briefs.md), company dossier) | one resolve step, then every governed question in one parallel round, with one provenance block | as each row is |
| A foundation's headline figures, a foundation summary or brief, a question that lists several headline figures of one foundation or of several (members, contributors, projects, events), several foundations side by side | the one-round brief (same reference, foundation brief) | the same shape; several foundations are one call per family grouped by foundation, never one question per foundation | as each row is |
| A slice the families have no switch for (consortium, committee name or type, meeting name, invitee role, direct children, a dimension seen in explore) | semantic layer | named metric and dimension, stored values discoverable | ad hoc |
| How many organisations are members, were new to the LF, or were lost, as against memberships | standard metrics | the organisation families count distinct organisations, the membership families count project-account pairs; the answer says which grain it reports | governed |
| A cross-domain join or a hierarchy shape no metric expresses | SQL assistant | generated SQL, with its scope line and SQL returned | generated SQL |
| A project's slug, record, parent, legal entity | `search_projects`, `get_project` | the record is the truth about what a slug is | — |
| A company's legal name and identifier | `search_b2b_orgs` | the CRM account name; service-tool roster and participant spellings come from their own records | — |
| What one company holds: memberships, tiers, dates, contacts | `search_members`, `get_member_membership` | the record view of the CRM, the story behind the figure | visible to you |
| Who sits on a board or committee, with what vote | committee tools | the authoritative source for committee rosters in LFX v2 (rule 18 for a v1 warehouse figure the reader brings; the layer has no committee metric); "who represents a company" is two records side by side (rule 17) | visible to you |
| A company's seats across the LF, split by board and project | organisation seats tool | one call, under the organisation gate, with the membership contacts of record and a per-project representation pairing beside the seats when asked | visible to you |
| Which of a foundation's projects have committees onboarded, and where the gaps are | coverage audit tool | when a roster comes back empty, read over its foundation before the empty result is interpreted: per project, the committees indexed with their visible member counts, and a gap where a project with active memberships has no committee, no board committee or an empty board; a zero can be an access effect or a roster not yet onboarded | visible to you |
| How many meetings, committees or members a project or a committee has in LFX v2 | count tool | one kind a call, filters on the record's own fields, complete flag read; the same visibility as LFX Self Serve | visible to you |
| Which organisations hold the most seats | count tool, one call per candidate organisation (its identifier, board category when asked), over a candidate set bound first: the organisations with memberships in the foundations asked about, or the reader's list | the committee tools are the only source for seats, and the guidance says never to route a seats question to the layer or the SQL assistant; the answer says "among these candidates, seats visible to you" and that an open LF-wide ranking is not something the tools give; the same route for community callers, who ask the same question: the bound is the question's, not a stand-in for an open ranking no caller gets | visible to you |
| Whether a stated figure holds, why two figures differ, a slide or report checked against LFX — and every answer's own figures before they are reported | the `lfx-figure-checking` skill | the fresh reads come from here; the mechanism, verdict and written check come from there; loaded once per session, before the first answer is written | as the fresh read |
| Which meetings a project or committee held, who was invited, who attended, what was discussed | meeting tools, for staff and community alike | occurrence records with participants and summaries | visible to you |
| How many meetings were held, how many scheduled minutes, how many people attended, over a period, LF-wide or by foundation, project or meeting type | standard metrics: the two meeting families (the meetings family takes no organisation) | governed, one call, by foundation or meeting type; without staff tools, an LF-wide total is not available and the answer stops there; a project's or committee's meetings and people, when that is what was asked, are the count tool and the participants listing (the rows above) | governed; visible to you |
| Attendances or people over a period, by company | standard metrics: the attendance family with the company | the company's attendances and unique people, at the chosen grain (the account alone by default, the company with its subsidiaries when that is the reading), the unattributed row said and the figure a floor; the attendance share is the family's own rate column, never a division of two columns; without staff tools, a company-wide total is not available and the answer stops there; the company's slice at one project or committee, when that is what was asked, is the participants search, visible to you | governed, a floor; visible to you |
| Attendances or people over a period, by committee, meeting name, invitee role or voting status, a project subtree below foundation level | the semantic layer, for staff | the slices the two families do not group by (committee name or type, meeting name, invitee role or voting status, has_attendance, a subtree below foundation level, a two-way split they lack); its meeting recipe names the dimensions; a share on these slices is the layer's own rate for them if the recipe has one, never a division of two columns, and with none no share is given and the answer says so; without staff tools, an LF-wide slice is not available and the answer stops there; the slice at one project or committee, when that is what was asked, is the participants listing, visible to you | ad hoc; visible to you |
| How many distinct meetings a company's people attended over a period | SQL assistant (staff), because no named metric counts distinct occurrences by company | distinct occurrences with an attendee from the company; never attendances, never attendances divided by people (the company's attendances and people are the attendance family, above); without staff tools, a company-wide total is not available and the answer stops there; at one project or committee, when that is what was asked, distinct occurrences on the attended participants listing, visible to you (the `lfx-deck-building` skill's org-briefing reference, Section 5) | generated SQL; visible to you |
| A mailing list and its subscriber count | mailing-list tools | list-service records | visible to you |
| Mailing lists across a foundation or project over a period (subscribers, new subscribers, messages, active lists) | the semantic layer, for staff: recipe 19, MAILING LISTS | the warehouse's Groups.io snapshot, a different source from the list service's record above; the answer names which one it uses and never reconciles one against the other; subscribers do not add across lists or projects (the guidance says so); a project with no Groups.io lists is said so, and the list tools give its live lists, visible to you | ad hoc; visible to you |
| Polls and votes: how many polls, votes cast, abstentions, voters, the participation rate, by committee kind | the semantic layer, for staff: recipe 20, POLL VOTES | no family covers it; the layer's poll metrics carry the participation rate itself, never a division of two columns | ad hoc |
| Webinars: registrations, attendees, attendance rate | the semantic layer, for staff: recipe 21, WEBINARS | webinar figures are their own reading, never added to event registrations because part of them overlaps; the recipe says how to keep the two apart; with no foundation named the overlap rule still applies | ad hoc |
| Contributor licence agreements: signatures, corporate against individual, signers, signing companies, CLA groups | the semantic layer, for staff: recipe 22, EASYCLA | signatures, signers and signing companies are three different counts: name which one the answer gives | ad hoc |
| How many projects are sandbox, incubating or graduated; maturity beside health | the semantic layer, for staff: recipe 23, PROJECT MATURITY, the project-directory count by stage | most projects carry no stage and the stored column mixes in other kinds of value, so the answer counts "the projects with a recorded stage", never "all projects by stage"; a foundation whose projects carry no stage gets "no stage is recorded", not zero; the filter is the guidance's | ad hoc |
| A role check or assignment, an email | Discord and email tools | actions, on an explicit ask, confirmed first | — |

Decide in this order; stop at the first row that fits:

1. **Read the guidance** for the lane, once per session, if available.
   Without staff tools, use the community routes in the table; do not
   try the unavailable lanes below. When `query_lfx_insights` is listed,
   the source is chosen first, by topic (the routing section, the LFX
   Insights rows above); an LFX Insights question goes to explore, then
   query, and skips the steps below. **One source per question, with no
   fallback**: when the chosen source cannot answer, the answer says so
   and stops, with no list of what else could be read, because the other
   source's figure answers a different concept (a collection for a
   foundation, a CDP organisation for an account).
2. **A record or a roster?** Names, membership records, seats, meetings,
   lists: the service tools, which read LFX v2. Neither the layer nor the
   SQL assistant answers a seats question: the committee tools are the only
   source for seats (the routing table).
3. **Does a family match?** Read "Inventory" in the standard-metrics
   guidance and match by what the family answers. Past-date and year-end
   membership counts, series by period, "top contributors", "top
   maintainers", org and project breakdowns all have one. Use it; never
   rebuild it ad hoc to sort, filter or scope. "Top contributors" is a
   people ranking the family gives by identity: run it and present it
   where naming individuals is appropriate.
4. **No family fits?** Explore the semantic layer for the metric and
   dimension the question needs, then query. If a family covers the same
   ground at a coarser grain, run it too and reconcile by mechanism
   (the `lfx-figure-checking` skill's why-figures-differ reference, one
   section per domain). Both readings are the warehouse's: an LFX
   Insights figure is never one side of a reconciliation (section 4.5).
5. **The layer cannot express it?** The SQL assistant: concrete dates
   written into the question, the project scope list set explicitly (or
   deliberately omitted for LF-wide, and said so), the answer labelled as
   generated SQL. A question with no period is asked as all time, never
   with a window of your own; the answer opens with the scope line the tool
   returned. Zero rows or an unknown name from the layer is a discovery
   failure, not a reason to switch lanes. Asked for the assistant by name
   on ground a family covers, run both: the family figure is the answer
   and the check, the assistant's figure is shown labelled as generated
   SQL — never one lane answered as if the other had not been asked for.

## 3. Discovery

- **Resolve names in the receiving tool's vocabulary.** Start project
  discovery with `search_projects` and CRM account discovery with
  `search_b2b_orgs`; stored spellings are not everyday ones. Copy roster
  organisation names from roster records and participant organisation names
  from participant records, not from the CRM spelling. Identifiers can come
  from the appropriate readable records this session. A foundation is found
  by its short name or slug, not its long legal name; the record confirms
  which it is. An empty organisation search can be a permission limit, not
  absence: community callers continue with readable membership, roster or
  participant records in that tool's vocabulary and say what remains
  inaccessible. For staff, the guidance also names warehouse recovery:
  the value search on the account-name dimension ("Name discovery" in the
  semantic-layer guidance), and an organisation-scoped standard-metric call
  with the everyday name, whose rejection lists the stored names that carry
  the family's data, parent alongside. When the
  search is empty and the family accepts the name first time, the parent
  is still unknown: a by-organisation reading of that name with the
  separate switch returns the parent beside each row — read it before
  saying the account stands alone. A membership record confirms its own
  spelling and identifier, not the warehouse's account hierarchy.
  A project the search cannot find is
  not absent from the data: the search reads the LFX v2 index, which
  lags the project directory the metrics read, so a standard-metric
  rejection's candidate slugs and the layer's project values are the
  census — take the slug from there and say which surface named it.
- **The Linux Foundation as a whole is no project at all.** `search_projects`
  returns a slug for the foundation's own name, and that slug is one bucket
  of hosted projects, never the umbrella; an LF-wide question leaves the
  project unset on every lane. Passing the bucket understates LF-wide
  figures several times over with no error — "The contract" in the
  standard-metrics guidance, "Scope" in the semantic-layer guidance.
- **Two axes, and they differ: the project tree and the membership
  programme.** On the tree, the umbrella foundation is the root, the
  foundations (CNCF, OpenSSF, LF AI & Data and their peers) are its
  children, and product projects (Kubernetes, ONAP, Zowe and the rest)
  sit under their foundation — confirmed with `search_projects` and
  `get_project`, never from memory. On memberships, a foundation's slug
  is that foundation's own membership programme, one slug: a child
  foundation's memberships carry the child's slug and are neither
  included in nor "excluded" from the parent's reading; there is no
  subtree scope on memberships, and LF-wide is no project filter. So the
  prose never says "CNCF is not part of the LF" (wrong on the tree) and
  never says "memberships in projects under the LF" or attaches a
  child-project count to a membership figure (wrong on the membership
  axis). Which axis a figure sits on is said in the reader's words. Every
  scope axis — project, switches, organisation, time, population,
  geography, ranking, the assistant's scope line — has a row in
  [references/axes.md](references/axes.md): what it selects, what it
  does not, and the sentence never to write.
- **Zero for a company that plainly has data is a wrong name.** An
  everyday name can match a shell account that carries almost nothing and
  passes the guard; the family then returns zero without complaint. Back
  to the legal name. A candidate that carries nothing is not a choice; a
  candidate that carries data under an everyday name is a real stored
  account — read the legal name with subsidiaries folded (the combined
  reading) and disclose the split, never that account as the company
  (the `lfx-figure-checking` skill's why-figures-differ reference, Events
  and training).
- **Zero rows means a wrong literal until proven otherwise.** The layer
  returns zero rows, not an error, for a real dimension with a nonexistent
  value. Check spelling and scope before reporting absence — "Value
  discovery" in the semantic-layer guidance.
- **Copy dimension names from explore output.** Qualified names carry an
  entity prefix that differs per metric; never assemble one, never reuse
  one remembered from another session.
- **Look up a literal you have not seen** before filtering on it; tier
  names differ per foundation, country and region spellings are the stored
  form.

## 4. Answering

Before writing, with the reads in hand, load the `lfx-figure-checking`
skill if this session has not yet, and read the figures against its
gotchas and, for any second reading, its mechanism catalogue. It is the
step most answers skip and the one that catches a wrong key, a wrong
scope or an unbounded window before the reader does. Run it deliberately
whenever something looks wrong: a figure out of scale for its scope, two
reads that disagree, an answer that came too easily. The check changes
the answer and leaves no trace in it beyond the basis clause and the
provenance block; it adds a sentence only when the reader would
otherwise read the figure wrongly (a grain the word hides, a floor taken
for a census, a choice between two readings that differ materially). No
routine talk of data issues: the reader came for the number.

### 4.1 The reader's words

The prose is for the person who asked: no field names, dimension keys,
metric names, SQL, tool or parameter names unless they ask how a figure was
made. "People with a code contribution to CNCF and its projects in the last
twelve months, bots excluded" — not a column, not a filter. Provenance goes
in the block below.

### 4.2 Scope, window, population — in prose

Every figure states, in the reader's words, the three things that define
it: **scope** ("CNCF and its subprojects", "IBM as one company including
subsidiaries", "LF-wide"), **window** ("the twelve months to today", "as
of the end of last year"), **population** ("people with a
code contribution, bots excluded"; "accepted registrations"; "list-price
membership value, not dues billed"). A default that was applied is stated
as if chosen. A region grouping is said to be provisional pending
stakeholder sign-off.

The habits the reader never sees but the figure depends on:

- **A relative window is the family's default or a bare period series**,
  never a start date computed by hand. "The last five years" is a series
  by year; the table quotes each year from its own row, marks the current
  year as to-date, and says which years it shows. Two families compared
  in one sentence each keep their own default window unless the question
  names one; an all-history start date is a choice, and the sentence that
  compares says it.
- **An open scope is LF-wide, chosen and said.** "Our numbers", "how
  many members do we have", with no project or company named, read
  LF-wide; the answer says "LF-wide" and offers the foundation cut. It
  is never a question back: the reader is waiting for the figure, and a
  default stated as chosen costs nothing to change. A question naming
  the Linux Foundation as the membership without naming a foundation
  gets two figures, each with its scope named, LF-wide first, because
  the name is also one programme's; "the LF itself" or "the LF's own
  programme" gets that one, with the LF-wide offered in a sentence.
- **A parent total comes from the combined reading**, never from adding
  account rows: a ranking's cut hides the subsidiaries a hand-sum would
  miss, and distinct counts do not add at all. The rule is general: a
  result whose scope sentence says its rows do not add up is reported as
  rows, never summed into a headline; the parent's own figure is the
  combined reading, read separately. A separate reading that comes back
  as one row is the answer to "by subsidiary": the data carries no split
  under that name. Say so from that row and stop — the layer and the
  assistant will not find a split the family did not.
- **"How many developers took part" is participants**: any non-bot
  activity — code, issues, reviews, comments, stars, forks, meeting
  invitations and attendance, training and exams, Hacker News — so the
  figure runs well above contributors; contributors (code only) is the
  narrower alternative, a different population, named as such, never the
  silent default.
- **A ranking asks for a few more rows than the top-N, and asks for its
  order.** The unattributed row sorts last on the standard metrics and
  first on an ad hoc layer query, and a placeholder or a duplicated
  stored name can sit in the top rows, so exactly N rows returns fewer
  organisations — the extra rows are free. Rows with no order asked are
  a set, not a rank: their order can change between runs. The standard
  metrics' guidance, "Reading results", says a breakdown by event,
  organisation, project, contributor, maintainer or course "returns every
  row, which can pass the client's result size": it is counted in one
  figure first, then listed with a limit and an order. Where a family
  counts the listed thing (organisations, people), M is that one-figure
  read, taken in the same answer and printed beside the list: "the top N
  shown of M". Where no family counts it (projects, events, courses,
  subsidiaries), the count has no M: the cut is stated ("the top N shown;
  the list was cut") and a row count taken from the list is a floor. The
  `applied` block's truncated flag says when the list is partial.
- **The view is named, and so is the parent.** When the resolved account
  has a parent the record shows it, and the answer says so; every company
  figure says which view it is — the account alone, which is the tool's
  default, or the group at any depth — and a figure read with the switch
  set says that the default is not what it reports.
- **The basis travels with the figure.** The `applied` block carries
  three sentences the reader cannot do without, and a paraphrase that
  drops their qualifier changes the figure: **scope** (what the name
  resolved to — the tree or the bucket, subsidiaries folded or not);
  **definition** (the population and its kind: a past as-of reading is
  date-based and reads above the status-based current count; a people
  ranking is one row per identity; event figures follow the event's
  start date); **note** (the basis, such as the account's billing
  country). Each is repeated once, in the reader's words with the
  qualifier kept, next to the figure it qualifies. Two readings of one
  family side by side — a past as-of figure and today's — carry their
  kinds in the row, or they read as one series and are not.
- **A check is a computed figure.** A sum that checks a breakdown
  against its total is computed from every row, quoted exactly, and its
  outcome named: it reconciles, or the difference and its mechanism.
  "Roughly" is not a check. The sum needs every row, so it runs only
  when the truncated flag is false; on a cut list the check is stated
  as not run. A breakdown cut by a limit is a floor and says so; a base
  derived as the total minus the unattributed row is described as
  derived, not as a sum of the rows.
- **A roll-forward starts on 31 December of the prior year.** Start plus
  new minus churned against the end never balances exactly, and it is
  not made to: the start snapshot is the last day of the prior year (a
  1 January start double-counts the year-end lapses and the new-year
  installs), and the residue is named by mechanism on the side it falls
  — the "Roll-forward residues" entry of the `lfx-figure-checking`
  skill's why-figures-differ reference has the list.

### 4.3 The provenance block

After the answer, one block per figure: **scope** as applied (the scope
sentence the standard metrics return, quoted: the name, and whether it
covered the tree or the subsidiaries; the SQL assistant's scope line
likewise — and the same sentence is quoted where the figure is given,
since a paraphrase in the headline is not the scope); **window** as
concrete dates or an as-of date; **population** (the definition sentence
the tool returned); **defaults and coverage** (what the tool chose for
you; unattributed rows, distinct counts, partial last period, future-dated
end); **SQL** produced on request only (every query lane returns it) — say
it was kept only if you kept it. The **label** is written only when the
figure is not a governed family — ad hoc, generated SQL, visible to you,
published, LFX Insights — because that is when it changes how far the figure
can be trusted; "governed" is said only next to a figure that is not.
The label is written in the sentence that carries the figure, not only
in the block — "visible to you" on a record count; "ad hoc, a floor
bounded by platform onboarding" on company attendances and people — because the
reader keeps the sentence. So is the vocabulary of an organisation
ranking from a family: its rows are accounts as the CRM records them,
said in that sentence ("ranked by account, as the CRM records it"),
never "organisation" or "employer" alone, because the word does not tell
the reader which vocabulary counted (the plain-words reference,
Organisations). No lane stamps a data refresh time today:
the run date stands for freshness.

When `query_lfx_insights` is listed, the source is named in the
sentence that carries every warehouse or LFX Insights figure, governed
ones included, in the reader's words: "the LFX warehouse" or "LFX
Insights". The routing makes it "the one note on how a figure was made
that every answer carries", whatever the paragraph above says about
leaving labels out. The figure's block opens with the same **source**
line (a record count and a social listening figure keep their own
labels) and labels the concept the figure used (a collection, a CDP
organisation, one project without its subprojects), never as a
comparison with the other source. An LFX Insights figure from an
endpoint with a period carries its **window** read back from the
result, written as the first and last UTC day counted; a default window
is stated as chosen on both sources, which default differently (the
`lfx-figure-checking` skill's why-figures-differ reference, "Weeks, and
today"). An endpoint that takes no period (one project's health score)
echoes no window: its figure carries the day it was read, said as the
read day, never as a day the result did not give.

Bucket boundaries, the week start included, are stated only as the
result or the guidance of the source that ran gives them: a warehouse
series carries the week the standard-metrics guidance defines, an LFX
Insights series the week its result states. Neither is taken from this
playbook, from a reference entry or from the other source's description,
because a week start that was not read is a figure that was not read.

### 4.4 When the tool pushes back

- **`truncated` is true**: the answer is "the top N", never "all". Say so,
  with M beside it where section 4.2 gives one ("the top N of M"). On an
  LFX Insights result the same word means something else: the response
  was cut mid-document, as the result's note says, so it holds no figure
  and no ranking, not even a top N. Narrow the read as the note says and
  read again; never take a row or a total from the partial data.
- **An unknown slug is rejected** (with candidates — "Errors" in the
  standard-metrics guidance): pick one or go back to `search_projects`.
  Never present a candidate as the asker's choice; never retry the everyday
  name.
- **An organisation is rejected** (no account carrying the family's data
  matches): pick the parent legal name among the candidates or go back
  to `search_b2b_orgs`. A candidate that itself carries nothing is not a
  choice (section 3). Never sum stray same-company accounts into a
  parent by hand: the folded reading is the tool's.
- **An empty result**: say what it means — a wrong literal, an attachment
  level (memberships attach at foundation level, so a leaf project's own
  are legitimately empty), or genuine absence — and which you verified.
  Never fill in.

### 4.5 Two readings, one answer

When two tools give two figures for what sounds like one question, both
are usually right about different populations. Name the two populations,
find the mechanism in the `lfx-figure-checking` skill's
why-figures-differ reference (one section per domain), choose the
reading the question wants, and say why in a sentence. The governed
reading wins for a headline. A difference no mechanism explains is a
discovery failure, not a disagreement between sources; "sources differ"
never goes in an answer. Where the applied block and a guidance sentence
disagree on a definition, the applied block ran.

**The warehouse and LFX Insights are not two readings of one answer.**
When `query_lfx_insights` is listed, each question has one source
(section 2), so the paragraph above works inside the warehouse only. A
warehouse figure sits beside an LFX Insights figure "only when the
reader asks for both" (the routing's words): then each carries its
source and window (a reading with no period, its read day, section
4.3), the difference in concept is named (the
`lfx-figure-checking` skill's why-figures-differ reference, "Warehouse
and LFX Insights"), and, "whatever was asked", no gap between the two is
worked out, because each answers its own concept. Asked why the two
differ, the answer names the concepts and stops; a figure the reader
brings from either source is a check (gotcha 15), that skill's step 6.

Load that skill once the reads are in and before the answer is
written, if this session has not: it holds the traps that return a
plausible wrong number. Load it earlier whenever the question is itself
a check — "is this figure right", "why does the deck say X and the tool
Y", "verify these numbers", a comparison against a report or an earlier
run — and whenever a cross-framing read comes back further from the
first figure than scope or drift explains. This playbook takes the fresh
reads it asks for.

The sentence that compares two figures carries the caveat that qualifies
the comparison: two subjects (an account's billing country against a
person's own country), two vocabularies, two grains. A caveat that sits
only in a coverage note under the table has not been said.

### 4.6 The everyday word and its default reading

"Organisations", "members", "developers", "projects", "revenue",
"attendees", "last year" each have two or more readings on these tools.
Answer with the default reading, name it in a clause, and offer the
alternative in one sentence that says what the difference is — never the
larger number by preference, never two readings as a contradiction.
Organisations are legal organisations known to the CRM unless the reader
asks for the broader inferred-employer view; members are distinct member
organisations unless the reader asks for memberships (project-account
pairs); developers who "took part" are participants, contributors the
narrower reading. The family's
`applied.definition` sentence is the default reading in the tool's words;
repeat its meaning, never a paraphrase that widens it. The list, with the
family's definition and the offer sentence for each word:
[references/plain-words.md](references/plain-words.md).

## 5. The gotchas that survive

Symptom, cause, check and guidance section for each: the
`lfx-figure-checking` skill's gotchas reference, in this order.

1. Unresolved names return zero rows or a rejection; resolve first.
2. Qualified dimension names are entity-prefixed per metric; copy, never
   assemble.
3. Two organisation vocabularies (CRM legal name; enrichment spelling)
   never mix in one answer.
4. Bots are excluded by convention in contributor and activity figures;
   say so once.
5. Organisation shares are computed on the org-attributed base; the
   unattributed share is stated once, separately.
6. Headcount for "how many people", volume for "share of work"; distinct
   counts never sum across rows.
7. Health and software value are daily snapshots; the family pins the
   latest, an unfiltered aggregate does not.
8. A foundation's slug on the plain project column matches only its
   catch-all bucket; scope a foundation with the foundation dimension.
9. The unattributed row is never an organisation, never folded into a
   parent, never dropped from the total; a ranking is read after it is set
   aside — it sorts last on the standard metrics and first on an ad hoc
   layer query.
10. A JDF series and its `-fund` project are one consortium: the
    membership and organisation families read the whole consortium in one
    call by default and list its members in the applied block; excluded
    reads the named project alone; other families never merge one.
11. Governance rosters come from the committee tools, never inferred.
    When a roster comes back empty, the coverage audit over its
    foundation is read before the empty result is interpreted: the audit
    names the gap per project, and on a project-scoped empty search the
    roster search's own note says whether no committee is onboarded or
    nothing matched the filters. "Holds no seats" is said only after a
    populated roster was read and the company was not on it; an empty
    roster or an audit gap (no committee onboarded, no board-category
    committee, a board with no visible member) is never "no seats", and
    the answer's first sentence names which of these it found, because
    the reader keeps the first sentence and drops a caveat beneath it.
12. Meeting lists come from the meeting tools, "visible to you"; meetings
    held, attendances and people who attended over a period, by foundation,
    project, meeting type or company, are the two standard-metric families
    (the company figure a floor, the unattributed row said); the layer is
    for the slices they do not group by; and the meetings a company's
    people attended are distinct occurrences with an attendee from it, the
    one meeting question left to the SQL assistant (the routing table) —
    worded as such, never attendances divided by people.
13. Membership count and revenue are different grains: side by side, never
    a ratio; and a membership count is not an organisation count — "how
    many members" is the organisation families (members, paying, new,
    lost), never derived by pulling and counting membership rows; the
    answer names the grain it reports.
14. Year-to-date counts bound at today; installs can be future-dated. A
    window drops rows with no usable timestamp, so an all-time figure can
    exceed the sum of its windows — not an error, and said. New
    memberships and churned memberships add up across periods; arrivals
    and departures count an organisation once per period it arrived or
    departed in, so a series can exceed one window's figure; a headcount
    series never adds.
15. A figure is never averaged with, or adjusted toward, a figure from
    another dashboard, page or report: they differ by definition,
    population and refresh. A stated figure the reader brings is checked
    (the `lfx-figure-checking` skill names the mechanism and gives a
    verdict); a figure from another product is not: say what this figure
    covers and stop. LFX Insights is not another product, whether or not
    this session lists its tools: a figure the reader brings from it is a
    stated figure, checked by the `lfx-figure-checking` skill.
16. Per-project maintainer figures carry the family's caveats (inherited
    kernel-tree rosters, MAINTAINERS-file reviewers, a person counted
    once per project), said with every per-project figure; a figure
    that uses the family's split names it and shows it beside the total
    it was cut from, never alone:
    [references/plain-words.md](references/plain-words.md), Maintainers.
17. "Who represents a company" is two records side by side — the
    membership's contact of record and the holder of a seat — each
    labelled, cited as recorded on its side (the contact's updated date;
    a seat row's term date only where recorded, never its record stamp),
    never merged and never "current" or "member since"; the representing
    seats are board seats and voting seats on any committee, never board
    seats alone ([references/service-tools.md](references/service-tools.md),
    Which seats represent the company).
18. The committee tools read LFX v2, and they are the only source for
    seats: the layer has no committee metric, and the guidance says never
    to route a seats question to the layer or the SQL assistant. A v1
    warehouse figure the reader brings is read as a mechanism, never as a
    source (the `lfx-figure-checking` skill's "Rosters: LFX v2 vs the v1
    warehouse copy" entry).

## 6. Before reporting any number

- The `lfx-figure-checking` skill has been loaded this session and the
  figures about to be reported were walked through its traps and, where
  two readings exist, its mechanisms. If it has not been loaded, load it
  now; the check is part of the answer, not an extra.
- Every literal came from this session's output; zero rows had spelling
  and scope checked before "none".
- Magnitude cross-framed against a second reading from the same source
  (one scope level up, a related figure it must sit inside); the
  unattributed row is not an organisation.
- Scope, window, population in the reader's words, the basis sentences
  kept; the label where the figure is not governed; `truncated`, defaults
  and coverage read from the `applied` block, not from the request you
  think you sent.
- A second figure from the same source for the same question was
  reconciled by mechanism, not averaged (the `lfx-figure-checking` skill
  when the mechanism is not obvious); every check sum was computed from
  all the rows and quoted exactly (on a truncated list it is stated as not
  run), and a cut breakdown gave a floor and said so.
- Every comparative aside ("would rank just behind", "the next two would
  be") was checked against the rows it describes, or left out.
- A dimension chosen because its name matched the question had its own
  description read first, and the answer says what it counts (rows, or
  people, or organisations).
- Every count from records is "visible to you" and was counted by the count
  tool with its complete flag read, or read from rows paginated to the end.
- When `query_lfx_insights` is listed: every figure came from the one
  source the routing names, and the sentence that carries it and its
  source line say which; an answer the source could not give says so
  with no figure from the other; a warehouse figure sits beside an LFX
  Insights one only because the reader asked for both, each with its
  source and window (or read day), and no gap between them was worked
  out.
- Re-run rather than remember.
