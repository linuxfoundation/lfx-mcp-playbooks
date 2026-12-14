<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: MIT -->

# LFX MCP Playbooks

Playbooks for agents that answer questions through the **LFX MCP server**:
which tool answers which kind of question, in what order, with what
discipline, and how the resulting figure is stated and sourced.

A playbook is not a manual for a tool. Each LFX MCP query lane ships its own
guidance document, read through a tool call
(`read_lfx_standard_metrics_guidance`, `read_lfx_semantic_layer_guidance`),
and those documents own the parameters, the groupings, the switches, the
defaults, the stored literals and the worked calls. The playbooks here sit
one level up: they say which lane to take for which job, what to resolve
before querying, what an answer must state, and how a deck's figures stay
consistent with one another — and they point to the guidance for everything
else. When a playbook and a guidance document disagree, the guidance is
current and the playbook is behind.

## Who this is for

An agent session (Claude Code, Cowork, or any MCP client) connected to the
LFX MCP server, working for people whose figures end up in board decks,
member communications and public claims. The bar is reproducibility: a
figure is quoted with the lane, scope, window and population that produced
it, so the same question re-run gives the same answer.

## The skills

| Skill | What it is for |
|---|---|
| [`lfx-data-querying`](skills/lfx-data-querying/SKILL.md) | Answering one quantitative question: the four lanes, the routing decision, name and value discovery, the reader's-words answer with its provenance block, and the traps that return a plausible wrong number instead of an error. |
| [`lfx-deck-building`](skills/lfx-deck-building/SKILL.md) | Producing a deck's worth of figures: the conventions fixed before the first query, cross-framing checks, the data-notes appendix, the final consistency pass, and what LFX cannot reproduce and how to cite it instead. |
| [`lfx-figure-checking`](skills/lfx-figure-checking/SKILL.md) | Checking a stated figure against a fresh read: what a figure claims to be, the procedure, the catalogue of mechanisms behind two numbers for one question, the traps that return a plausible wrong number, the verdict words and the written reconciliation. |
| [`lfx-engagement-packet`](skills/lfx-engagement-packet/SKILL.md) | Filling Parts B and C of an Applicant Engagement Packet: one recipe per measure (which tool, which scope in each of three circles, which window, what counts as one, which label and footnote), the pre-flight on the applicant's membership, the checks before a cell is filled, and the provenance appendix, so every applicant's packet is built the same way. |

Each skill is a `SKILL.md` entry point plus `references/` files loaded on
demand. The querying and deck skills hand a check to the checking skill;
the checking skill takes its fresh reads from the querying skill; the
packet skill builds on the querying skill's routing and the deck skill's
appendix format.

## Evidence

The traps and the disciplines here come from a triage of wrong answers
against expert reference figures, and from verification against the live
tools; nothing is folklore. The data is fluid, so the playbooks carry no
figures of their own — every number in a deliverable comes from a fresh
call.

## Installing

The repository is a Claude Code plugin (`lfx-mcp-playbooks`) and its own
marketplace (`lfx-mcp`). From Claude Code:

```text
/plugin marketplace add linuxfoundation/lfx-mcp-playbooks
/plugin install lfx-mcp-playbooks@lfx-mcp
```

Restart Claude Code; the skills then load as
`/lfx-mcp-playbooks:lfx-data-querying`,
`/lfx-mcp-playbooks:lfx-figure-checking`,
`/lfx-mcp-playbooks:lfx-deck-building` and
`/lfx-mcp-playbooks:lfx-engagement-packet`, and trigger on their own when a
question asks for LFX figures, a check of one, a deck of them or an
applicant's engagement packet.

### Claude app chat (claude.ai on the web, the Claude app on desktop and mobile)

Chat does not read the plugin marketplace: skills are uploaded to your
account as ZIP files, one ZIP per skill. Each ZIP holds the skill's
directory itself at its top level, and the directory name equals the
skill's `name` (so `lfx-data-querying.zip` contains
`lfx-data-querying/SKILL.md`). Zipping the folder's contents instead is the
common mistake. From a checkout of this repository (or from a GitHub
**Download ZIP** of `main`, unpacked), starting from its root:

```bash
cd skills
zip -r lfx-data-querying.zip lfx-data-querying/
zip -r lfx-figure-checking.zip lfx-figure-checking/
zip -r lfx-deck-building.zip lfx-deck-building/
zip -r lfx-engagement-packet.zip lfx-engagement-packet/
unzip -l lfx-data-querying.zip   # the first entries start with lfx-data-querying/
```

Upload all four: the querying skill hands its checks to the checking
skill, and the deck and packet skills build on both. Per the help pages:
click **Plugins** in the sidebar (or go to claude.ai/plugins), click
**Add**, then **Upload plugin**, and upload the ZIP; where the sidebar still shows **Customize**, go to
**Customize → Skills**, click **+**, then **+ Create skill → Upload a
skill**. Menu labels differ between layouts, so follow whichever yours
shows, then make sure each uploaded skill is enabled.

Prerequisites: **Code execution and file creation** must be on (Settings →
Capabilities; **Create and edit files** in the newer layout). On an
Enterprise plan the organisation's owner turns on Code execution and
Skills (Organization settings → Plugins & skills, Policy tab); on Team
they are on by default. On either plan the **User-created skills**
setting must allow members to upload; on Enterprise with
custom roles, the member's role needs **Create skills**. An upload that
fails usually names a ZIP that is too large, a folder name that differs
from the skill name, a missing `SKILL.md` or invalid characters in the name
or description. One help page gives 200 characters as the maximum for a
skill's description, and the descriptions here are longer: if an upload is
refused over it, the description in the uploaded copy has to be shortened,
which changes when the skill triggers.

To pick up a changed playbook, rebuild the ZIPs from the current `main` and
upload them again, removing the old copy first if the page offers to.

### Claude Desktop (Cowork)

In Claude Desktop, open the Cowork tab, then **Customize → Plugins**. On the Plugins page choose
**Add → Add marketplace → Add from a repository** and enter `linuxfoundation/lfx-mcp-playbooks` (or the full GitHub URL). The
`lfx-mcp` marketplace then lists `lfx-mcp-playbooks`: install it, and use
**Update** on the marketplace to pull the current main later. Uploading the
plugin as a zip archive (with `.claude-plugin/` and `skills/` at the root
of the archive) also works, for a machine without GitHub access.

### Check that it works: one prompt

With the LFX MCP connector turned on and staff access to the LFX data
tools (the guidance and standard-metrics tools are not offered to community
callers), open a new chat (or a new Cowork task) and ask: "How many member organizations does the Linux Foundation have
today, and what exactly does that count?"

- **Pass:** the reply's trace shows the skill loaded (in Cowork, a Skill
  step naming `lfx-mcp-playbooks:lfx-data-querying`; in chat, the thinking
  says it is using the `lfx-data-querying` skill); the first LFX tool call
  is `read_lfx_standard_metrics_guidance`, then `query_lfx_standard_metrics`;
  and the answer states the scope ("LF-wide"), the date and the definition
  (distinct member organizations, not memberships).
- **Fail:** no guidance read, or a call to the SQL assistant
  (`query_lfx_lens`). Check that all four skills are uploaded and enabled,
  and that code execution is on.

The skills follow the open Agent Skills (`SKILL.md`) standard, so any other
client that reads that standard can use the `skills/` directories directly:
copy or symlink them into its skill path.

There is no versioning: the main branch is the release, and a client
re-installs to pick up changes.

## Contributing

[CLAUDE.md](CLAUDE.md) (also `AGENTS.md`) is the playbook for changing this
repository: the guidance-versus-playbook boundary, the standing rules, the
scans, the eval loop and the commit conventions.

## A note to readers

The playbooks are written to a few standing rules, and a reader should hold
them to those rules:

- **No figures.** A playbook never carries a count, a revenue, or a
  measured ratio. Where an order of magnitude helps ("several times",
  "an order of magnitude"), it is qualitative; anything measured carries
  the date it was measured and an instruction to re-run.
- **Only deployed tools.** Every tool named exists on the deployed LFX MCP
  server. Nothing is described as coming.
- **Parameters live in the guidance.** A playbook names a lane and a job;
  the guidance document names the parameter.
- **Answers in the reader's words.** Prose for the person who asked; field
  names, keys and tool names in the provenance block, not the sentence.
- **Regions are provisional.** The LF region grouping is pending
  stakeholder sign-off; every recommendation of a region grouping says so.
