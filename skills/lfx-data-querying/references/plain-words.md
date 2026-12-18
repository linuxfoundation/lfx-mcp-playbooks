<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: MIT -->

# Plain words with two readings — what the families count, and the alternative to offer

An executive asks in everyday words: "organisations", "members",
"developers", "projects", "revenue", "attendees", "last year". On the
standard metrics most of those words have a default family whose
`applied.definition` sentence says exactly what was counted, and one or
more other readings — another family, a switch or grouping on the same
family, or a semantic-layer metric — that a reader may have meant. The
discipline: **answer with the default family, repeat its definition in
the reader's words, and offer the alternative in one sentence that says
what the difference is.** Never the reading with the bigger number by
preference; never two readings as a contradiction; never a figure whose
population the reader has to guess. Each entry below was checked against
the family's own definition sentence on the production tools on the day
this file was written; the sentence in the applied block is the one to
repeat, not this file's paraphrase, when they differ. Mechanisms: the
`lfx-figure-checking` skill's why-figures-differ reference; scopes:
[axes.md](axes.md).

## Organisations, companies

- **Default family reading:** legal organisations — CRM accounts. Every
  family's organisation grouping and organisation scope work on these,
  activity families included, and each row carries the account and its
  parent. "Top contributing companies" is contributions by organisation,
  and its rows are presented as accounts as the CRM records them,
  legal names with the hierarchy's folding stated, in the sentence
  that carries the ranking; a row is never captioned "organisation" or
  "employer" alone, which reads as the enrichment vocabulary below.
- **Other readings:** the contributing-organisations family counts *the
  employer the contribution data names* — the enrichment vocabulary,
  more granular, small employers and name variants included — and gives
  a count only, never the names; the same vocabulary drives the
  employer-region grouping. Meeting and participant records carry a
  free-text organisation; committee seats carry the roster's field.
- **Offer it as:** "Counted as legal organisations known to the CRM, N
  contributed code. A broader reading — the employer the contribution
  data names for each contributor, which includes small employers and
  name variants — gives a larger count; say if you want that view."
  Never the two counts as one figure; never the enrichment count as
  "companies".
- **In LFX Insights** (when `query_lfx_insights` is listed): an
  organisation is a CDP organisation, "resolved from contributors'
  affiliations" (the routing's words), not the CRM account that holds
  memberships. An LFX Insights answer says "organisations as LFX Insights
  resolves them from contributors' affiliations", never "member
  companies" or "accounts", and a membership question stays on the
  warehouse.

## Members, membership

- **Default family reading:** distinct member organisations — "distinct
  organizations holding at least one active membership", status-based, as
  of today (a company on three programmes counts once). "How many
  members does CNCF have" is distinct member organisations in CNCF's
  programme, grain named.
- **Other readings:** memberships — project-account pairs with an active
  term (a company on three programmes counts three times), the
  memberships family, grain named; the paying-only sibling of the
  default; a past-date or
  series reading is date-based, not status-based, and says "as of
  <date>" (read on today's date it runs above today's own figure: free
  memberships with an open-ended end date whose status has lapsed); the CRM's membership *records* for one company
  (`search_members`, "visible to you"); committee *members* (people);
  mailing-list *members* (subscribers; for a total over a period across
  a foundation or project, the layer's recipe 19, see "Mailing lists");
  and in the activity data a
  "member" is a person's contributor identity.
- **Offer it as:** "N distinct member organisations" when the question is
  how many members; "N memberships, counting each organisation once per
  programme it belongs to" when it is memberships — and the other reading
  offered beside it.

## Developers, contributors, participants, people active

- **Default family reading:** "developers who took part" is the
  participants family — "distinct non-bot people with any activity in the
  window: code, issues, reviews, comments, stars, forks, meeting
  invitations and attendance, training and exams, Hacker News; the
  broadest people count". "Contributors" is the contributors family —
  distinct code contributors, bots excluded.
- **Other readings:** the layer's code-or-collaboration count (issues,
  comments and reviews beside code; no stars, forks or meetings), a
  middle figure between contributors and participants, said so; the
  maintainer roster; the metric whose name says "first-time contributors"
  on the layer, which counts any activity type and is not a subset of
  contributors.
- **Offer it as:** "N people took part, counting code and collaboration;
  M of them contributed code. Say if you want code contributors only, the
  maintainer roster, or everyone with any activity at all."

## Projects

- **Default family reading:** a slug resolved from the project records;
  on the activity families it covers "<slug> and every project under it
  on the project spine, folded"; on memberships it is that programme
  plus what the spine maps under it (next to nothing for the umbrella).
- **"How many projects does X have":** no family answers it; the
  semantic layer's `pcc_project_count` does — the project directory, the
  catalogue people mean by "projects". Count Active projects that are
  not internal unless the question names another status, and say so. A
  foundation's tree is the foundation dimension, with the foundation's
  own row left out by a filter on the project slug, never by taking one
  off the result; direct children are a grouping by the parent project
  slug; the project depth and path dimensions give level and path.
  Projects new in a period are counted by the project's start date in
  the directory (its formation date), filtered explicitly, never by the
  date the directory record was created, which answers "added to the
  directory"; that count is for the whole Linux Foundation, with no
  project or foundation filter, because the foundation of a recently
  created project can be missing and a scoped count would come out low.
  It is the one count for projects. The layer's other
  project count, `project_count`, is the same projects on another model
  — not a different population and not a count of segments — so no
  question goes to it. Nothing on the layer counts tracked
  segments: say that reading is not available, and never give the other
  count under that name. The project search tool and any count built
  on it cover only the projects onboarded into LFX v2 and visible to the
  caller — they can be lower, so a service-tool project count is never
  "all projects of X" and is never reconciled against the directory; the
  tools resolve names and slugs, the layer gives the number.
- **Other readings:** the project records' own tree (parents and
  children as the project service stores them — hosted foundations are
  the umbrella's children there but their own roots on the spine);
  "project communities" in the annual reports (published, definition has
  changed); health-scored projects (LF-hosted vs the wider index);
  repositories.
- **Offer it as:** "N projects in the directory under CNCF" / "CNCF and
  every project under it on the project spine" / "the umbrella's own
  programme" / "the annual report's count, cited".
- **A project's manager or PMO:** the layer's project-manager
  dimensions may carry a name inherited from an ancestor project, the
  root included, with nothing saying so; say "on record for <project> or
  an ancestor", and treat a manager returned for a direct child of the
  LF as unverified.
- **A project in LFX Insights** (when `query_lfx_insights` is listed) is
  that one project, without its subprojects; on the warehouse a project
  includes them unless asked otherwise. The answer says which it is.

## Collections

Only when `query_lfx_insights` is listed; "collection" is an LFX Insights
word with no warehouse reading. Without the tool, a collection question
is answered by saying that LFX Insights is not available in this
session, with no foundation figure in its place (the SKILL.md opening).

- **Default reading:** a group of projects curated in LFX Insights,
  "even when it carries a foundation's name" (the routing's words). It
  is never the foundation: a foundation is the LF project tree, and the
  two "need not list the same projects". A question that names a
  collection, or asks for a foundation as LFX Insights shows it, reads
  the foundation's curated collection, never the LFX Insights project of
  the same name, which holds only the foundation's own repositories.
- **Other readings:** the foundation and its projects on the warehouse
  (for staff, the default for "CNCF" asked with no mention of LFX
  Insights; callers without staff tools read the collection, named as
  one); the
  LFX Insights project of the same name (the foundation's own
  repositories, not the foundation).
- **Offer it as:** "Across the projects in the CNCF collection as LFX
  Insights curates them, N contributors in <window>." The foundation
  reading is not offered beside it as a second figure; if the reader asks
  why the warehouse's CNCF differs, the answer names the two concepts
  and stops.

## Maturity, stage, graduated

- **Default reading:** the semantic layer's project-directory count by
  stage (recipe 23, PROJECT MATURITY; staff, ad hoc): the projects with a
  recorded stage, sorted into their stages. Most projects carry no stage,
  and the stored column also holds other kinds of value, so the filter to
  the stages is the guidance's and the answer says "the projects with a
  recorded stage", never "all projects by stage".
- **Other readings:** maturity beside health, the same recipe's health
  table; a project's formation status, which is not maturity; the
  project search, which counts only projects onboarded into LFX v2 and
  is never the count (see the project-count entry above).
- **Offer it as:** "N projects with a recorded stage, by stage; projects
  with no recorded stage are not in it". A foundation whose projects
  carry no stage gets "no stage is recorded", never zero.

## New members

- **Default family reading:** new memberships — "memberships from a New
  Business opportunity, by install date", one per project, organisation
  and install day (a second programme counts again; a returning account
  counts again); as a series, the current year is partial and flagged,
  and the years add up to the span.
- **Other readings:** organisations new to the LF — the
  new-member-organisations family counts arrivals ("for the first time
  or returning after a lapse, by install date"; a lapsed account that
  rejoins counts again),
  at the LF, the foundation or the project as the applied block says;
  first-ever memberships, the layer's first-membership dimension on the
  membership rows (ad hoc; a same-day pair of installs counts twice, so
  never headed "organisations"); churned memberships (ended with no subsequent membership, non-zero
  revenue, by the day after the term ended); lost organisations, paid
  departures judged on the day.
- **Offer it as:** "N new project memberships from M organisations
  arriving at the LF, returners included; of those, roughly K were here
  for the first time ever — an ad hoc reading that counts first
  memberships, not organisations."

## Revenue, dues, value

- **Default family reading:** the memberships family's value — "revenue
  is list price, not dues billed"; never divided by the count.
- **Other readings:** invoice and discount amounts on memberships exist
  as semantic-layer metrics (ad hoc); sponsorship revenue is "the asset
  price in USD" on the sponsorships family; software value is "COCOMO
  software value summed over each LF-hosted project's own latest snapshot
  row", additive across projects, never across days.
- **Offer it as:** "worth N at list price; billed dues are a separate
  reading; sponsorship and training revenue are separate figures."

## Attendees, registrations, reach

- **Default family reading:** for events, the registrations family —
  "accepted registrations of events starting in the window; registrants
  and attendees are distinct people by email, Bevy speaker rows
  excluded": three columns, registrations (records), unique registrants
  (people), checked-in attendees (people, only where the source carries
  check-in, so zero can mean no data). For meetings, attendees are the
  attendance family's distinct-people column and attendances its records
  (one person at one occurrence); a company's figure is a floor, because
  attendance with no matched account sits in the unattributed row. An
  "attendance rate" or "share of invitees who came" is the attendance
  family's own rate column: invited records that attended over invited
  records (a share of invitations, not of people), walk-ins left out, so
  it never passes one.
- **Other readings:** distinct people across meetings; invitees; "reach"
  in the annual reports (published); social reach (the social listening
  tool's potential reach, see "Social mentions, reach"); attendances per
  invitation, a different ratio that walk-ins can push past one, never
  presented as the rate. Three "attend"
  readings exist: meeting attendances (records), meeting attendees
  (people) and event attendees (people) — name which.
- **Offer it as:** "N registrations from M people; check-in exists only
  for some sources, so attendance is a floor" / "N attendances, not N
  people" / "X% of meeting invitations were attended, walk-ins not counted".

## Mailing lists, subscribers

- **Default reading:** one list's record and subscriber count is the list
  tools, "visible to you" (the list service's own record). Subscribers,
  new subscribers, messages or active lists across a foundation or
  project over a period are the semantic layer's recipe 19 (staff, ad
  hoc), read from the warehouse's Groups.io snapshot.
- **Other readings:** the two sources are different and the answer names
  which one it uses; it never reconciles one against the other. Subscribers
  do not add across lists or projects (the guidance says so), so a sum
  across lists is never presented as people. A project with no Groups.io
  lists in the warehouse is said so, and the list tools give that
  project's live lists, visible to you.
- **Offer it as:** "N subscribers in the warehouse's Groups.io snapshot,
  as of today; the list service's own record for one list is a separate
  reading".

## Votes, polls, participation

- **Default reading:** poll votes are the semantic layer's recipe 20 (staff,
  ad hoc): polls, invitations, votes cast (abstentions included),
  abstentions, voters, and the participation rate, which the layer
  carries itself, never a division the agent makes.
- **Other readings:** "votes" can be poll votes or board votes: a seat's
  vote on a committee is the committee tools' voting status, a different
  thing. Voters are people and do not add.
- **Offer it as:** "N votes cast in polls; X% of poll invitations were
  answered with a vote, abstentions included (the participation rate)"; name
  poll votes when the word could mean a board vote.

## Webinars

- **Default reading:** webinar figures are their own reading, the semantic
  layer's recipe 21 (staff, ad hoc): registrations, attendees and the
  attendance rate the layer carries itself.
- **Other readings:** event registrations (a different family). Part of
  the webinars overlaps the events' registrations, so the two are never
  added; the guidance's recipe says how to keep them apart, and the answer
  says which source the webinar figure reads. With no foundation named
  (LF-wide) the overlap rule still applies.
- **Offer it as:** "N webinar registrations from the webinar data, kept
  apart from event registrations".

## Contributor licence agreements

- **Default reading:** the semantic layer's recipe 22, EASYCLA (staff, ad
  hoc): signatures, corporate against individual, signers, signing
  companies and CLA groups are different counts, and the answer names
  which. "How many companies signed" is signing companies, not
  signatures.
- **Other readings:** a project's agreements are scoped as the recipe
  defines (by CLA group or by project); the answer names the scope it
  used, because a CLA group can cover several projects, so a group's count
  is not one project's, and signing companies do not add across groups.
- **Offer it as:** "N companies have signed a corporate agreement under
  <the CLA group or project>"; signatures are a separate count.

## Events, meetings

- **Default family reading:** events are conferences and similar with
  registrations, sponsorships and speakers — the event families, windowed
  by event start date. Meetings are the LF platform's occurrences: the
  two meeting families for how many, how many scheduled minutes and who
  came over a period, by foundation, project, meeting type or (attendance
  only) company (staff, governed); the semantic layer for the slices they
  do not group by; the meeting tools for lists and caller-visible counts.
  Without staff tools, use the count tool for past
  meetings and the participants listing for people per project or committee,
  "visible to you"; an LF-wide or company-wide period total is unavailable.
- **Other readings:** an "event" that is really a meeting or a webinar (a
  third thing, recipe 21 of the layer, never added to event registrations);
  sponsorship "events" (the same events from the sponsorship side; one
  event can carry several sponsorship assets).
- **Offer it as:** name which — "LF events with registrations" or
  "meetings run through the LF platform".

## Speakers

- **Default family reading:** "accepted speakers of events starting in
  the window: distinct people whose speaker status is Accepted"; by
  organisation is the speaker's account as resolved from the proposal,
  with a large unresolved row.
- **Other readings:** every proposal status (a semantic-layer or
  generated-SQL reading; reads higher).
- **Offer it as:** "N accepted speakers; proposals in review or rejected
  are not counted."

## Maintainers

- **Default family reading:** "today's roster: active maintainers (no end
  date) on LF projects", distinct people. Per-project maintainer counts
  include people the roster inherits from vendored Linux kernel trees on
  kernel-fork projects, and MAINTAINERS-file reviewers count as
  maintainers; a person maintaining two projects counts once in each.
- **Other readings:** the family's own split, read beside the total,
  never alone: by role (maintainer, reviewer) and by source (the
  project's own repository, an inherited kernel tree, a seeded roster),
  one row per value; and the three split columns the total, organisation
  and project readings carry beside the total — maintainers excluding
  reviewers and reviewers, which partition the total within one
  project, and maintainers excluding inherited, which drops people whose
  roster came only with a vendored kernel tree or another seeded roster.
  A split queried alone on the layer omits every group with nothing in
  it, and a person can sit in two role rows or two source rows, so the
  split is a reading of the total, not a second total. Then the whole
  maintainers index (includes non-LF projects; higher); maintainers as
  of a past period (the family's period reading); maintainers by company
  including subsidiaries at any depth — the family's subsidiaries
  switch, or ad hoc through the layer's top-parent dimension on
  maintainers (two roots can share a name, so the identifier is the
  exact key); maintainer contributions — "code contributions by people
  on the maintainer roster of the activity's project", maintainership as
  of the build (the applied definition says which roster the call read),
  with a distinct contributing-maintainers count beside the volume. A
  roster matched against
  a published maintainers file is matched on the GitHub identity, never
  on display names (the `lfx-figure-checking` skill's gotchas reference,
  Maintainer rosters).
- **Offer it as:** "N maintainers on LF projects as of today; M of them
  are reviewers on at least one project and K came only with an
  inherited kernel tree or another seeded roster" — the split named,
  the total beside it; a
  per-project figure on a kernel-fork project keeps the inherited-tree
  caveat and, from the excluding-inherited column beside that project's
  total, says how much of its roster came only with an inherited kernel
  tree or another seeded roster.

## Health, healthy projects

- **Default family reading:** "projects with a v2 health score on the
  latest daily snapshot on or before end_date, and their mean health
  score; LF-hosted projects; the average … normalized to a hundred-point
  scale"; bands are the stored names (Excellent, Healthy, Fair,
  Concerning, Critical), and the applied coverage says how many LF-hosted
  projects carry a score that day.
- **Other readings:** the wider index population (by population); any
  home-made threshold on the raw score over every project in the index —
  an order of magnitude away from the family's Healthy band; an average
  across days (a snapshot error). An ad hoc reading on the daily health
  fact is bounded to the rows carrying a v2 score — the layer exposes
  that population as a dimension on the daily health metrics — because
  the unscored rows are a population of their own and
  carry no score; the current-state metrics are already anchored on it
  and read each project's own latest day over the whole index unless
  filtered to LF-hosted projects — a different population from the pinned
  day, never "LF project health" without the filter; the family points
  there for "current" and has no unpinned reading of its own. An unscored
  project is reported as unscored with the coverage the result gives,
  never with a reason of your own. When `query_lfx_insights` is listed,
  one project's health score and its breakdown are LFX Insights' reading,
  labelled so; the family keeps the average over a foundation's
  projects.
- **Offer it as:** "N LF-hosted projects scored, M in the Healthy band as
  the score defines it; the wider index is a separate population."

## Country, region

- **Default family reading:** for memberships, the member account's
  billing country, conformed, with an unresolved row ("accounts with no
  billing country or a spelling the lens does not resolve"); for
  contributors, the person's own country and region, known for a
  minority; for contributions, the employer's headquarters region only
  (no country); for organisation region, the employer's headquarters.
  The LF region grouping is provisional.
- **Other readings:** the raw billing field (more rows, unconformed);
  where the work happens; for contributors, the employer-headquarters
  lens (organisation region), which can invert the ranking the person
  lens gives and covers a different share of the work — offer it beside;
  "APAC" in the everyday sense, which is several stored rows.
- **Offer it as:** "countries of the billing address, N resolved plus an
  unresolved group" / "the person's own country where known".

## Last twelve months, this year, last year

- **Default family reading:** window families read the trailing twelve
  months to today as UTC dates on the activity, event, training and
  meeting families, and all history on the membership movement families
  (new, churned); state families read "as of today", status-based.
- **Other readings:** a calendar year (dates); year-to-date bounded at
  today; "same point last year"; a past-date membership reading
  (date-based, says so); "since tracking began" is the first month with
  data, read at month grain — a year bucket is not a start date.
- **Offer it as:** "the twelve months to <date>; say if you want calendar
  <year> or year-to-date."

## The Linux Foundation

- **Default family reading:** LF-wide — no project set, every programme
  and project.
- **Other readings:** the umbrella's own slug — its own membership
  programme and its own activity bucket, not the LF as a whole; the LF as
  a legal entity.
- **Offer it as:** "across the LF as a whole, N; the Linux Foundation's
  own membership programme alone, M" — both figures, the LF-wide one
  first, each with its scope named, when the question names the Linux
  Foundation as the membership without naming a foundation, because the
  name is also one programme's name; a question that says "the LF
  itself" or "the LF's own programme" gets that one, with the LF-wide
  offered in a sentence; never a question back about which was meant.

## Top contributors

- **Default family reading:** contributions by contributor — people
  ranked by volume by identity (handle; two identities can share a
  display name), shown only where naming individuals suits the audience;
  otherwise contributions by organisation.
- **Other readings:** organisations by headcount (contributors by
  organisation), which ranks differently from volume.
- **Offer it as:** "ranked by volume of code contributions; by number of
  people the order differs."

## Training, learners, certified

- **Default family reading:** enrollments — "distinct enrollments (TI +
  edX platform data) by enrollment time; the edX branch carries no
  account" — with enrolled users (people) beside them; certifications —
  "enrollments that resulted in a completed certification, by enrollment
  time". Placeholder accounts for unaffiliated learners are unattributed.
- **Other readings:** the official lifetime "trained" headline
  (published); a product-type filter on the layer (a nearby but different
  population).
- **Offer it as:** "N enrollments from M people on the platform; the
  lifetime figure is the published one, cited."

## Sponsors

- **Default family reading:** "sponsorship assets of events starting in
  the window, all tier types; revenue is the asset price in USD", by
  organisation (one event can carry several assets for one company; a
  subsidiary's row is separate).
- **Other readings:** distinct sponsoring organisations (count the rows'
  organisations, say so); a tier name (stored per event).
- **Offer it as:** "N sponsorships worth X, from M organisations."

## Social mentions, reach

- **Default reading:** the social listening tools, staff only. Counts,
  distinct authors, sentiment splits, trends and rankings come from the
  analytics tool; the posts themselves, with full text where asked, from
  the mentions tool. The tools read a bounded window: the answer states
  the dates it passed, as chosen. The
  standard metrics carry no social family and the SQL assistant is not the
  lane for these. Without staff tools there is no social listening reading:
  say so.
- **Other readings:** "reach" read as the tool's potential reach, never as
  an audience; the mentions tool says follower counts are reliable for
  Twitter/X only, so reach is read with that limit.
- **Offer it as:** "N mentions from M authors from <date> to <date>, with
  the sentiment split the tool returned; reach is potential reach, not
  people reached."

## Committees, boards

- **Default reading (record tools):** the roster of the named committee
  (board category for governing boards), active seats, with voting
  status; "visible to you".
- **Other readings:** every committee of a project including election
  committees ("Other"); technical bodies; a ranking of organisations by
  seats: the count tool per candidate organisation, "visible to you", over
  a candidate set bound first (the organisations with memberships in the
  foundations asked about, or the reader's list), said as "among these
  candidates". An open LF-wide ranking is not something the tools give,
  and no warehouse lane stands in for it: the committee tools are the only
  source for seats, the layer has no committee metric, and the guidance
  routes a seats question to neither it nor the SQL assistant. Without
  staff tools the route is the same, the bounded ranking or a foundation
  roster, because no caller gets the open ranking.
- **Offer it as:** "the governing board's roster as visible to you, N
  active seats".

## Subsidiaries, "the company"

- **Default family reading:** the named legal account alone (the
  organisation switch defaults to excluded).
- **Other readings:** the company including subsidiaries at any depth
  (combined), or broken down (separate).
- **Offer it as:** "the IBM account alone; including Red Hat and the
  other subsidiaries the figure is Y — say which view you want on every
  slide." When the legal name reads zero and an everyday-name account
  carries the data: "on the combined reading of <legal name> the figure is
  Y, most of it on the account stored as <everyday name>; the legal
  account alone carries none" — the split disclosed, the everyday-name
  account never presented as the company.

## Current, currently

- **Default reading:** never on a contact or a seat, because the two
  records carry different dates or none — a contact of record carries
  the date its record was last updated, a seat row carries a term date
  only where the roster records one (the organisation seats tool's rows
  carry none), never a tenure date from its record stamps; a contact
  flagged active is not proof the
  term is active: the flag is the contact record's, the term's status
  is the membership records' (the service-tools reference,
  Organisations).
- **Other readings:** "still in post", which neither record states;
  "the active membership", which is the membership records' to say, not
  the contact's flag.
- **Offer it as:** "contact of record on the <status> term, record last
  updated <date>"; "on the seat as the roster records it at this read
  (term recorded as <start>–<end>, or no term date recorded)" — never
  "current" or "currently", never "member since", and never the read date
  or a record stamp as a tenure date. Empty placeholder terms are not dates.

## The sentence pattern

"<figure>, counting <the family's definition in plain words>. <One
sentence: the alternative reading, what it counts instead, and whether it
is governed, ad hoc, or not yet available.>" Once per figure; the
provenance block carries the tool's words.

## The SQL assistant as the fallback lane

The generated-SQL lane covers the shapes and domains the families and
the layer do not, and it interprets everyday words on its own. Observed
on the production tools on the day this file was written: asked for a *count* of organisations it
took the inferred-employer vocabulary and dropped the unaffiliated group,
asked for a *ranking* it took CRM accounts; "developers who took part"
became everyone with any activity row; "countries" the raw billing field;
"speakers" every proposal status; "healthy projects" a home-made
threshold over the whole index; "contributors" it refused and routed to
the governed lane; "members", "new members", "membership revenue" and
"maintainers" matched the families. So it is never the first lane for an
everyday word; where it is the lane that covers the shape (distinct meetings
a company's people attended and those meetings' scheduled minutes,
cross-domain joins, a hierarchy walk no family expresses), its population line
and its SQL are read before the figure
is repeated, and the provenance says "no governed reading for this shape
today".
