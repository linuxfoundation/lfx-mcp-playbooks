---
name: lfx-figure-checking
description: "Checks a stated LFX figure against a fresh read and explains a difference by mechanism: why two numbers differ, which to quote. Use before reporting figures, or to verify or reconcile one."
---
<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: MIT -->

# Checking LFX figures

A figure on a slide, in a report or in a chat transcript came from
somewhere: a tool, a window, a population, a vocabulary, a day. Checking
it means reading it again from the right place and, when the fresh read
differs, naming the mechanism that separates the two. Two LFX tools asked
what sounds like the same question routinely return two different
numbers, and both are usually right about different things. The failure
this playbook exists to prevent is the average, the larger number, or
"sources disagree".

The fresh read itself is the querying playbook's job (`lfx-data-querying`:
which tool, discovery, the answer with its provenance). This playbook
starts when a figure already exists and the question is whether it holds
— including the figures an answer is about to report: the querying and
deck playbooks load this one once the reads are in, and the traps in
section 3 are read against those figures before they are written down.
Section 4 says when the check speaks; most of the time it does not.
For callers with staff tools, read the tool guidance once per session
before any call: `read_lfx_standard_metrics_guidance` and
`read_lfx_semantic_layer_guidance` own every parameter and switch; nothing
here restates them. Community callers use the querying skill's core-tool
routes and the tool descriptions, not unavailable guidance or warehouse
lanes. Check caller-visible figures on that basis; a warehouse figure that
cannot be freshly read stays open, never verified by a visible subset.

## 1. What a stated figure carries

Before re-reading anything, pin down what the stated figure claims to be.
Most differences are decided here, not in the tools.

- **Its source kind.** Four kinds exist and are never interchanged; a
  comparison across them names both populations and stops there: a warehouse reading (the standard metrics, the semantic
  layer, the SQL assistant: every record loaded, no per-caller
  visibility); an LFX v2 record reading (the count tool, the searches, the
  rosters: records of projects onboarded into LFX v2, filtered to what the
  caller may see, the population LFX applications show their users); and a
  published figure (an annual report, a press release, a partner's page:
  cited to its publisher, never rebuilt). A fourth kind is an **LFX
  Insights reading**, from the LFX Insights site or its API, whether or
  not this session lists its tools; its concepts are LFX Insights' own
  (the why-figures-differ reference, "Warehouse and LFX Insights"). A
  figure read with the API carries the window its result echoes; a
  figure from the site carries only what its page states, and the site
  and the API are never assumed to agree (step 5). A slide that quotes
  one kind is checked against that kind.
- **Its population.** Memberships or organisations; contributors or
  participants; occurrences, attendances or people; seats or people;
  accepted speakers or every proposal. The word on the slide is not the
  grain; the grain is what was counted as one.
- **Its scope and window.** LF-wide with no project, a foundation with its
  tree, one bucket; a calendar year, a trailing year, year to date bounded
  at the day it was read; a status as of a day. A window read weeks apart
  moves with the data, and the current period is partial on both reads.
- **Its vocabulary and grain of organisation.** CRM legal name or enriched
  spelling; account alone or parent with subsidiaries folded; conformed
  country or raw billing string.
- **Its label.** A label can be wrong while the number is right: a
  per-mention sum called "de-duplicated", a seat count called
  "maintainers", a series-person count called "meetings". Check the label
  against the mechanism, not only the number against a fresh number.

## 2. The procedure

1. **Read the stated figure's claim** in the terms above. If the slide or
   the transcript does not say, infer the likeliest reading and say that
   it was inferred. When a check is asked for and no figure is given,
   the fresh read and the candidate mechanisms come first and the
   request for the figure after, because a turn that ends with an
   intake form and no read has checked nothing. The check is delivered
   either way: the fresh read and the candidate mechanisms filled, the
   stated-figure cell left empty for the owner to fill, never guessed,
   and the verdict cell left empty with it, because every verdict word
   compares two figures and none means "awaiting the stated value"; the
   owner pins the figure to a row and the verdict is written then.
2. **Take the fresh read from the matching place**, through the querying
   playbook: the governed family where one covers it, the layer for a
   slice, the record tools for a caller-visible count, the SQL assistant
   only where nothing else expresses it. Read the population, scope and
   window back from the `applied` block, the scope line or the record
   fields, never from the request you meant to send. A stated LFX
   Insights figure is re-read with the LFX Insights tools, on the same
   project or collection and window, its window read back from the
   result. A reading with no period (one project's health score) has no
   window to match: it is re-read as of the check's day, and a stated
   figure that carried an earlier read day is two readings of a live
   score, the verdict giving the score as of the check's day with both
   days named, never a gap between the two. A site figure whose page
   does not state its definition, or its window where the reading has
   a period, or any LFX Insights figure when this session does not
   list `query_lfx_insights`, cannot be re-read: its verdict is
   **open**, naming what would close it (the page's window or
   definition, or an identity with the LFX Insights tools). A
   warehouse figure is re-read
   on the warehouse, never on LFX Insights, and the other way round: a
   read from the other source never closes a stated figure, even where
   the two share a concept; step 6 says when the two reads are set side
   by side as a question instead.
3. **Compare, and name the mechanism.** Walk
   [references/why-figures-differ.md](references/why-figures-differ.md)
   by domain; most differences are one mechanism, and a large one is
   usually scope. The mechanism is stated in the reader's words: what
   each side counted and why that yields a different number.
4. **Give the verdict** in one of five words, and mean it:
   - **ours** — the stated figure is mis-keyed, mis-scoped or mislabelled;
     the fresh read is the one to quote, and the trap is named;
   - **both** — two defensible readings of a stated choice (population,
     field, grain, source kind); the slide must declare which, and the
     check says what each is;
   - **same** — the fresh read equals the stated figure (a fixed window,
     or a read as of the same date), or agrees once the movement of the
     window between the two reads is shown (the same read at the stated
     figure's date, or the period since it accounted for); a small
     difference is never assumed to be drift; a closed window has no
     moving edge, so a gap between two reads of it is either a different
     read (scope, key, default — compare the echoed lines; verdict ours)
     or a change in the records between the reads (backfill: late-loaded
     rows, re-attribution, a rebuilt roster, a rebuild that re-orders
     same-day terms), named as such with both read dates; never "drift";
   - **open** — not checkable under this identity (a gated tool, a
     private scope, an LFX Insights figure without the LFX Insights
     tools); say what identity could check it; or a gap between the
     warehouse and LFX Insights on one concept that survived step 5,
     a parity question for the LFX Insights team (step 6); or a site
     figure that an API read of its stated window does not match
     (step 5);
   - **unverifiable** — a published figure with no LFX population behind
     it; cite it to its publisher and stop.
5. **A difference no mechanism explains is not a finding.** It is a
   discovery failure on one side: a wrong literal, a wrong slug, a shell
   account, an unbounded window, a partial period. Fix the read and check
   again. "Sources differ" never goes in a check. The one gap that can
   survive the fixed read is between the warehouse and LFX Insights on a
   shared concept, and step 6 says what happens to it. A gap between an
   LFX Insights site figure and an API read of the window its page
   states survives too, because nothing establishes that the two agree:
   its verdict is open, named as the site against the API.
6. **Other dashboards and pages are not a reconciliation surface.** They
   differ by registration, cleaning and curation; say what the LFX figure
   covers and stop. LFX Insights is not one of them: it is a source kind
   of LFX (section 1). A warehouse figure set against an LFX Insights
   figure — a deck's foundation figure beside the LFX Insights
   collection of the same name, say — is verdict **both**: each figure is
   re-read from its own source and labelled with it, the two concepts are
   named (the why-figures-differ reference, "Warehouse and LFX
   Insights"), and no gap between them is computed. The concepts differ
   whether or not the LFX Insights figure can be re-read, so the pair is
   "both" even when its LFX Insights row is open (step 2). The routing
   allows the two figures side by side "only when the reader asks for
   both", each with its source and window (a reading with no period,
   its read day, step 2), and a check the reader asked
   for is that case; "whatever was asked", no gap between them is worked
   out. A gap where the two share the
   concept goes through step 5 first, then the why-figures-differ entry
   "Same concept, still a gap".

## 3. The mechanisms, by domain

The catalogue lives in
[references/why-figures-differ.md](references/why-figures-differ.md), one
entry per mechanism, grouped so a check reads one section:

- **Memberships and organisations** — status-based versus date-based
  counts; pairs versus organisations; tier rows above the total; account
  alone versus the group; list price versus dues billed; new memberships,
  arrivals, churn and departures; the roll-forward residues; billing
  country versus conformed country.
- **Projects and scope** — a foundation's slug versus its own bucket;
  whole tree, one level, one hop; the umbrella versus LF-wide; a
  consortium and its fund; twin slugs; attachment level.
- **People and activity** — contributors, participants, contributions;
  bots; unattributed and placeholder rows; headcount versus volume;
  maintainers as people versus seats; the maintainer roster as of a build.
- **Events and training** — accepted speakers versus proposals;
  registrations, registrants, checked-in; sponsorship assets versus
  sponsors; platform training versus the published figure.
- **Health and value** — score versions; LF-hosted versus the index
  population; scored versus unscored rows.
- **Meetings and rosters** — attendances, attendees, invitees,
  occurrences; potential reach versus an audience; indexed
  in LFX v2 versus the warehouse; roster versus inference.
- **Warehouse and LFX Insights** — a project with or without its
  subprojects; a foundation versus a collection; a CRM account versus a
  CDP organisation; Monday versus Sunday weeks; today in or out of the
  default window. Concepts to name, never gaps to explain.
- **Time** — trailing versus calendar; UTC days versus the session clock;
  all time versus the sum of windows; partial periods and future-dated
  installs; run date, not refresh date.

The traps that produce a plausible wrong number instead of an error, each
with its symptom, cause and check:
[references/gotchas.md](references/gotchas.md). A check that finds one of
them names it as the cause.

## 4. When the check runs, and when it speaks

The check runs on three occasions. When a check is asked for: a figure
handed over, a comparison, a deck before it goes out — and a check asked
for without a figure still starts with the read (section 2, step 1),
not with a request for the figure. When the agent has
a doubt: a figure that looks wrong for its scope, two reads that
disagree, a cross-frame that fails, a total that is too round, a people
figure near an attendance figure, an answer that came out too easily.
And as a matter of course after the reads for an answer are in, when
the figures are walked through section 3's traps before they are
written down.

What the check says depends on who needs it, not on how much it found.

- **It changes the answer silently.** A trap it catches corrects the
  figure or its wording; a mechanism it finds decides which reading is
  quoted. The reader sees a right figure with the one clause that names
  its basis and the provenance block. No paragraph on data issues, no
  list of caveats, no "figures may differ", no hedge on a figure the
  check confirmed. The reader came for the number.
- **It speaks unprompted only when the reader would otherwise read the
  figure wrongly.** A grain the everyday word hides (seats called
  maintainers, records called people); a floor the reader will take for
  a census; a reading the reader must choose between because the
  question is ambiguous and the two answers differ materially; a label
  known to be in circulation that the check found wrong. One sentence,
  in the reader's words, next to the figure it qualifies. The test is
  whether the sentence helps the reader understand the data; a
  sentence that only shows the check was done fails it.
- **It writes the full check only when a check was asked for**, in the
  shape below, verdicts and all.

A doubt the check cannot settle is said as a doubt, once, with what
would settle it; it is not buried and not dressed up as a caveat.

## 5. Writing the check

A check is written for the person who owns the figure, in their words.
Tool names, field names and SQL stay in the provenance. The shape that
survives review:

- **One row per figure**, in a table: the figure as stated (with its
  label; empty when the owner has not supplied it), the fresh read, the
  mechanism in a sentence, the verdict word (empty while the stated
  figure is).
  Group rows by domain; put "ours" rows before "both" rows so the reader
  sees what must change before what must be declared.
- **Every fresh read carries its provenance** exactly as the querying
  playbook writes it: tool, scope, window, population, run date, and the
  label where the figure is not governed. A verifier must be able to
  re-run each row.
- **Drift is stated once**, at the top: the stated figure's date and the
  fresh read's date, and the note that a live figure moves between them.
  A closed window has no drift to state: a gap on one is a different
  read or a change in the records, named as such (section 2, the "same"
  verdict).
- **Nothing is averaged or reconciled to a third number.** Where the
  slide must choose, the check says the two choices and which the
  playbooks recommend for a headline: the governed reading, the warehouse
  for an LF-wide total, the record tools for "in LFX v2 today, visible to
  you"; for a warehouse and LFX Insights pair, the source the routing
  gives the slide's topic (the querying playbook, section 2).
- **A label correction is its own finding**, even when the number stands.
- **No figure is verified from memory.** Every number in a check came
  from this session's reads; a number remembered from an earlier session
  is re-read.

## 6. Before delivering a check

- Each row names its mechanism or says the difference is drift, or, for
  a same-concept gap between the warehouse and LFX Insights, says it is
  a parity question left open, or, for a site figure against an API
  read, says so and leaves it open; no row says "sources differ".
- Each fresh read was taken from the source kind the stated figure claims,
  and the `applied` block, scope line or record fields were read back.
- The current period is bounded at today on both sides of every series
  comparison.
- Gated or private reads are marked open with the identity that could
  close them, not silently dropped.
- Published figures are cited, not rebuilt.
- An LFX Insights figure was re-read with the LFX Insights tools, or
  marked open where they are not listed; a pair that sets it against a
  warehouse figure is "both", names the two concepts, and computes no
  gap; a same-concept gap was re-read before it went to the LFX Insights
  team.
- The semantic layer and the SQL assistant read the same warehouse
  tables, so a figure read from both is one source read twice, never a
  cross-frame and never "independent", "solid" or "confirmed" against
  each other (the `lfx-deck-building` skill's section 2, Cross-framing
  checks).
- The verdict words are used as defined; a "both" row says what each
  reading is; an "ours" row names the trap.
- For an answer rather than a check: nothing about data quality, tools
  or caveats reached the reader beyond the basis clause, the provenance
  block, and any sentence that changes how a figure is read.
