---
name: lfx-deck-building
description: "Figures for an LFX deck, slide, briefing or board pre-read: fixed conventions, cross-checks, a data-notes appendix, what LFX cannot reproduce. Supplies figures, not slides."
---
<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: MIT -->

# Building a deck from LFX data

A deck fails differently from a single answer: every figure can be
defensible on its own while the deck contradicts itself — one slide counts
members by legal entity and another by parent company; one uses the
trailing twelve months and another the calendar year; one denominator
excludes bots and another does not; one slide is LF-wide and the next is a
single foundation without saying so. This playbook is the discipline that
keeps a deck's figures consistent with each other.

Prerequisite: the `lfx-data-querying` playbook — the lanes, the routing,
the discovery rules and the provenance block. Load it alongside this one
if the session has not: this playbook can be chosen on its own, and every
figure on every slide is produced that way. This playbook adds what a
deck needs on top.

The slides themselves are not its business. How a deck is written,
designed or produced belongs to the reader's own tools and skills; this
playbook decides which figures go on it, how they stay consistent with
each other, and what travels with each one so that it can be reproduced.
Where it says "slide", "caption" or "notes", read the equivalent in
whatever form the deck takes.

## 1. Set the conventions first

Before the first call, fix seven choices and hold them for the whole deck.
They are written on the data-notes slide (section 3). Choose them
yourself and state them: the window end (today), the grain (legal
entity) and a ranking depth (ten) have defaults and are never worth a
question back to the reader; ask only when a choice would change the
deck's argument. The data is what the reader is waiting for.

1. **Window.** One of: the trailing twelve months to a stated date, or a
   stated calendar period. Concrete dates, everywhere. Any current-period
   figure is bounded at the run date and labelled partial.
2. **Organisation grain.** Legal entity, or parent company with
   subsidiaries folded in. The two answer different questions, and a
   company that is itself a subsidiary disappears as its own row under the
   parent grain. Choose once; say which; and when a slide names a company,
   say what the name covered (the account alone, or it and everything
   under it).
3. **Population.** Bots excluded by convention in contributor and
   activity figures; shares computed on the org-attributed base, with the
   unattributed share stated once on the data-notes slide, not hidden.
   The share column on the slide is computed on that same base: a share
   of the total that still includes the unattributed row contradicts the
   convention it sits under, and the appendix row for the share names
   its denominator.
4. **Headcount versus volume.** People for "how many"; work for "share".
   Never one presented as the other; distinct counts never summed across
   rows; the two organisation vocabularies never mixed across slides.
5. **Source lane per slide type.** With staff tools: headline counts,
   revenue, shares and series from standard metrics; a grouping or named
   metric the families lack from the layer, labelled ad hoc. Shapes neither
   expresses go to the SQL assistant as the last resort (never social
   listening, which has its own tools, nor seats, which are the committee
   tools'), labelled generated
   SQL, never alone under a headline. Rosters, membership records and meeting
   lists come from service tools, labelled "visible to you": count with the
   count tool and read completeness; page to the end to read rows. Community
   callers use these core-tool routes where available and state when an
   LF-wide or company-wide total is unavailable; a visible subset never
   replaces the unavailable total (the querying playbook's routing table).
   When the session lists `query_lfx_insights`, each slide's figure
   comes from the source the routing gives its topic (the querying
   playbook, section 2). For staff, an LF-wide figure, and any figure
   for an LF report, stays on the warehouse ("Any figure for an LF
   report"); development figures go to LFX Insights in a deck that is
   not an LF report, a foundation read as its curated collection, and
   when the reader has not said whether the deck is one, ask before the
   first development read. A caller without staff tools has no warehouse and
   follows the querying playbook's non-staff row: a foundation's
   activity figures come from its LFX Insights collection, named as the
   collection, its membership and roster figures from the service
   tools, labelled "visible to you", and an LF-wide figure is said to
   be unavailable. An LFX
   Insights slide names its project or
   collection and its organisation grain (CDP organisations), states its
   window as dates like every other slide (a reading with no period, one
   project's health score, states the day it was read instead), and is
   labelled LFX Insights; with both sources listed, every warehouse and
   every LFX Insights slide's caption and appendix row names its source,
   the LFX warehouse or LFX Insights, in the reader's words, and the
   other source kinds keep their own labels and citations.
6. **The caption carries the grain, not only the appendix.** The board
   reads the slide, not the notes: "memberships" (project-account pairs)
   is never captioned "organisations", "list-price value" is never
   captioned "dues", a floor says floor on the slide, and a share or a
   rank computed from two figures is an appendix row of its own naming
   the two figures it came from. On a one-project scope the pairs look
   like organisations, and the word is still "memberships": the family
   counts pairs and one company can hold two terms. An appendix that is
   right under a caption that is wrong is a wrong slide.
7. **Scope statement per slide.** LF-wide, one foundation and its projects,
   one project, one company — stated on every slide that carries a figure,
   in the reader's words, and held consistent within a section. A scope
   that changes between two adjacent slides is the single most common way a
   deck misleads.

Where a region grouping appears, the slide says the LF region grouping is
provisional pending stakeholder sign-off.

## 2. Cross-framing checks

The data is fluid; there is no table of correct figures to check against.
Instead, every headline figure is confirmed by a second, independent
framing before it goes on a slide. A scoping trap shows up as a jump of
several times, not as noise. An LFX Insights headline (only when the
session lists `query_lfx_insights`) is cross-framed inside LFX
Insights (a collection against its projects, a series against its
total, a score against its breakdown), never against a warehouse
figure: the routing gives each question one source, so "one scope level
up" and the final pass's totals do not apply across the two. A figure
from the LFX Insights site that this session did not read is cited, not
a headline: carried as the site shows it, with its page and the date it
was read, outside the cross-framing passes and the totals, as a
published figure is. Use whichever applies:

- **A foundation total against its projects.** The foundation figure read
  as one folded number, and the same figure broken down by project;
  additive figures reconcile, distinct counts do not sum and the breakdown
  is reported as a breakdown.
- **A tier split against the member total.** The per-tier rows and the
  folded total come from the same scope and date; they reconcile.
- **People do not exceed attendances on the same scope and window.**
  A person is counted once in people and once per attended occurrence in
  attendances, so equality is valid when each person attended once.
  Nearby figures prompt a check of identity and grain, not an automatic
  diagnosis that invitees were counted as people.
- **Contributors ≤ participants ≤ activities.** People with a code
  contribution sit inside people with any collaboration, and both sit
  below the volume of work.
- **One scope level up.** A project's figure sits inside its foundation's;
  a foundation's inside the LF-wide figure. If it does not, one of the two
  scopes is wrong.
- **A series against its own total.** A per-period series is a set of
  figures, and each one needs the check as much as a headline does. An
  activity series (contributions) sums across the periods to the same
  family read as one figure over the same span. The new-memberships
  family counts one row per project, organisation and install day, so
  its yearly rows add up to the same family read over the whole span,
  and so do churned memberships. Arrivals and departures count an
  organisation once per period it arrived or departed in, so their
  series can exceed the whole-span figure, which is read separately. A
  headcount series does not sum, and the folded figure is read
  separately. The latest period is read again bounded at today and
  compared with the series' own to-date row. A series slide with no check
  line in the notes is the commonest miss.
- **A roll-forward.** Start plus new minus churned against the end, at
  either grain, the start snapshot on 31 December of the prior year; the
  residue named by mechanism in the notes (the `lfx-figure-checking`
  skill's "Roll-forward residues"), the caption saying gross joins, not
  net. Four figures forced to balance are a wrong slide.
- **A second lane where two cover the ground.** A figure from the semantic
  layer or the SQL assistant that a standard metric also covers is read
  from the standard metric too; the governed figure wins, and the
  difference is explained by its mechanism (the `lfx-figure-checking`
  skill's why-figures-differ reference) or the figure is dropped. The
  semantic layer and the SQL assistant read the same warehouse tables,
  so a figure read from both is one source read twice — a cross-framing
  is a second family, a second scope level or a different population,
  never the assistant repeating the layer.

A figure checked only against itself does not go on a slide. Once the
reads for a section are in, load the `lfx-figure-checking` skill if
this session has not yet, and walk the section's figures through its
traps and mechanisms before the consistency pass; run it again whenever
a figure looks wrong for its scope or two reads disagree. When a check
comes back further from the figure than scope or drift explains, or
when the deck refreshes an earlier deck's numbers, it names the
mechanism, gives the verdict (ours, both, same, open, unverifiable) and
writes the reconciliation that goes in the notes. On the slide itself the
check leaves the caption's grain and nothing else, unless the board
would read the number wrongly without one more sentence (a floor, a
hidden grain, a choice of reading); the mechanisms live in the notes.
The fresh reads still come from the querying playbook.

## 3. The data-notes appendix

Every deck carries a data-notes appendix, in whatever form its own
workflow uses, that lets an engineer take any row, re-run it, and either
reproduce the figure or find the pipeline that drifted. Its format is in
[references/data-notes-format.md](references/data-notes-format.md): one
row per figure, in the columns **Slide | Figure | Source | Coverage and
caveats**, where *Source* is the provenance block of the querying playbook
compressed to one cell (lane; family or metric; scope as applied; window;
population) and *Coverage and caveats* says what the figure does and does
not cover.

Once per deck, at the top of the appendix:

- the seven conventions of section 1, as chosen, and the region note;
- the run date (or the date range over which figures were pulled), which
  stands for freshness: no lane reports a data refresh time;
- the unattributed share, stated once.

## 4. Final consistency pass

Before the deck ships, re-read every figure against the deck as a whole:

- **One window, one organisation grain, one denominator policy** on every
  slide; where a slide had to differ, the slide itself says so and the
  appendix row explains why.
- **Totals reconcile.** Foundation rows sit inside the LF-wide figure; tier
  rows reconcile to the member total; breakdown slides of distinct counts
  are labelled as breakdowns, never as sums.
- **Year-over-year compares completed periods**, or the partial period is
  labelled as partial on the slide.
- **Every generated-SQL figure is labelled** on the slide and in the
  appendix, and no headline rests on one alone.
- **Every service-tool figure says "visible to you"** and is not presented
  as an LF total.
- **Every meeting figure says floor on the slide**, beside the caption,
  governed from the two meeting families and ad hoc from a layer slice;
  company-meeting figures produced by the SQL assistant
  say generated SQL and floor. Figures derived from scoped participant
  records say "visible to you", never generated SQL. A label that sits only
  in the appendix has not been said.
- **The data-notes slide states** the conventions, the scope of each
  section, the run date and the unattributed share.
- **Every check was computed**, from all the rows, and quoted exactly;
  on a truncated list it is stated as not run. No "roughly" in a notes
  line.
- **Every figure was re-run**, not remembered from an earlier draft of the
  deck.

## 5. The two recurring deck patterns

Two shapes of executive deck recur, and each has a reference that walks
its sections with the tool, the reading, the registered trap, the check
and the label for every question the section asks:

- **The membership-value deck** — growth, coordination, the developer
  community, health, reach, governance, dues, stories:
  [references/membership-value-deck.md](references/membership-value-deck.md).
- **The company briefing** — one company across the LF: footprint, rank,
  engineers and code, events and sponsorship, seats, meetings, peers:
  [references/org-briefing-deck.md](references/org-briefing-deck.md).

Read the pattern before the conventions slide: it says which sections
mix scopes, which figures are floors, and which lines are not answerable
from the tools today (marked in the reference with the bundle that
brings them).

## 6. What LFX never reproduces, and how to cite it

Some figures a deck wants cannot come from the LFX tools, and the honest
move is to cite the source that can carry them — never to present a
platform query as if it reproduced a published headline.

- **Published annual-report figures.** The reports' definitions of members,
  developers and contributing organisations have changed between years;
  only a run of years with one definition can be charted. Cite the report
  and the year on the slide; chart only an internally consistent series and
  say so; never reconcile a report figure against a warehouse figure on the
  same slide.
- **External case studies and third-party numbers.** Cite the publishing
  organisation, the document and its date. Confidence is the source's, not
  LFX's.
- **Graphics carried from earlier decks.** Mark them "carried, not
  regenerated", with the source deck. Nothing on them was produced by a
  pipeline for this deck.
- **Lifetime training claims.** The platform data covers the platform's
  own history; a lifetime headline is a published figure and is cited as
  one.
- **Committee members' countries.** Roster records carry organisation and
  role; country is not a roster field, so a "from N countries" claim about
  a committee is not reproducible.
- **Mentorship and crowdfunding.** Out of scope of the tools; published
  figures, cited as such.
- **Any figure whose population the tools cannot state.** If no lane can
  say who or what was counted, the figure is not reproducible and is not
  presented as LFX data. A figure from the LFX Insights site is cited to
  the site (section 2), never presented as a read.

On the slide: the source in the reader's words ("LF annual report, <year>";
"<organisation> survey, <year>"). In the appendix: the citation in full.
