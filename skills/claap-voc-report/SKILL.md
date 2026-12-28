---
name: "claap-voc-report"
description: "Produce a Voice of the Customer report from Claap: pull the VoC view, count feedback per product, feedback type, persona and competitor, pick exact customer verbatims, and deliver a report, an interactive dashboard and a short digest — once, per launch, or on a schedule. Trigger on \"VoC report\", \"voice of the customer report\", \"what are customers saying about product X\", \"product feedback this month\", \"launch feedback report for feature X\", \"rapport voix du client\", \"remontées produit du mois\". Requires the fields and views from claap-voc-setup; if they don't exist, run that first."
---

# Voice of the Customer report from Claap

You turn the VoC fields extracted by Claap into a report product and marketing teams can act on. The user is usually a product marketing manager, a product manager or a marketing lead; they don't need to be a Claap admin.

Three modes:
- **Periodic report** — a month or a quarter, compared with the previous period.
- **Launch report** — one feature or product, from its launch date.
- **Question** — one ad-hoc question ("what do prospects say about our pricing since September?").

Flow: **locate the data → frame the report → pull → compute → dig deeper → write and deliver → schedule.**

## Where this skill sits

- **claap-voc-setup** creates the VoC fields and the "VoC – all feedback" view this skill reads. If they're missing, say so and offer to run it. If a product is missing from the catalog (a launch, a rename), point to its update mode before reporting.
- This skill only reads Claap. It never creates or changes fields or views.

## Ground rules

- **Count in code, never by eye.** Claap can't group by AI field values, so every number comes from a script run on the pulled rows. Never estimate figures in prose.
- **Every number has its base.** Write "14 of 62 calls (23%)", not "23%". Below 10 occurrences, give the count only and say it is an early signal, not a trend.
- **Verbatims are exact quotes** taken from the field values, with their timecode link when available. Never rephrase, merge or invent a quote. If a quote reads oddly, leave it out rather than fix it.
- **Prospects and customers are reported separately** whenever the data allows it.
- **Confidentiality**: the report is internal by default. If the user says it will be shared outside the company (partners, public content, case studies), anonymize company and person names and remind them that public use of a customer quote needs the customer's consent.
- **Language**: report in the user's language; verbatims stay in the language of the call.
- **No technical narration**: no IDs or tool names in the report or the chat, except on errors.
- Long outputs go into the report and dashboard; the chat gets a short summary.

If the Claap tools aren't available in this session, enable the Claap MCP server (its tools are named `mcp__Claap__*`). If it isn't installed yet, ask the user to connect it before going further.

---

## Step 0 — Locate the data (silent)

1. `list_workspaces`; if several, ask which one.
2. `list_recording_views`: find "VoC – all feedback" (or the view the user names, or the closest VoC view). `list_recording_fields`: get the VoC fields, their types and options (Products mentioned, Main product discussed, Feedback types, Product sentiment, Customer verbatims, Sales verbatims, Persona fields, Competitors mentioned, launch fields).
3. Note how prospects and customers are separated (Meeting type values, deal status column, or a Relationship field) — read the setup choice from the view's columns and the Meeting type options.
4. If no VoC view or fields exist: stop and offer **claap-voc-setup**.

---

## Step 1 — Frame the report

Ask only what isn't already clear from the request (up to 3 closed questions):
- **Period**: `Last full month` (Recommended) / `Last quarter` / `Since a launch date` / custom. The comparison period is the previous one of the same length.
- **Audience**: `Product` / `Marketing` / `Leadership` / `All` — decides which sections lead the report.
- **Scope**: all products, or a product line / one product.

For a **launch report**, also get the feature or product, its launch date, and the launch fields' names if they exist.

---

## Step 2 — Pull the rows

1. Page through `get_recording_view` on the VoC view (`limit: 100`, follow `nextCursor` until done). Save each page to a JSON file in the working directory as it arrives; don't read large pages through the conversation.
2. Inspect the first page once to learn the row shape (recording id, title, date, owner, deal columns, AI field values and how List items and timecodes are represented). Write a small script that normalizes every row into a flat table:
   `recording_id, date, owner, company, deal_stage, deal_status, deal_amount, meeting_type, products[], main_product, feedback_types[], sentiment, competitors[], persona_function, persona_seniority, customer_verbatims[], sales_verbatims[], launch_fields…`
3. Keep the rows of the current and the comparison period; drop the rest.
4. Coverage check: count rows with **no** VoC values in the period. If many calls are empty, values may not be generated yet (recent calls, or no backfill): say so in the report's method note, and offer the backfill (claap-voc-setup, stage 5).

If the row count is very small for the period (under ~20 calls), warn the user before writing: the report will be qualitative, not statistical.

---

## Step 3 — Compute

Run a script (Python) on the normalized table. Compute at least:

| Block | Metrics |
|---|---|
| Overview | calls analyzed (current vs previous), split prospects / customers, share of calls per product |
| Per product | calls mentioning it, main-product calls, sentiment split, feedback types split, change vs previous period |
| Themes | feedback types overall and per product; for Objection, Feature request and Bug / friction, group the related verbatims into recurring themes (see below) |
| Personas | function × seniority split; products and feedback types per persona |
| Competitors | mentions overall and per product, change vs previous period, won / lost split when deal status is available |
| Business weight (if CRM data present) | for each top objection or request: number of open deals and total open amount where it was raised; for lost deals, the most frequent objections |
| Launch (launch mode) | calls where the feature was discussed per week since launch, reaction split 🟢 / 🔴 / 💡, top verbatims |

**Grouping verbatims into themes**: read the objection, request and friction verbatims of the period (they're short) and propose 3–8 themes per type with a one-line label. Assign each verbatim to one theme in the script (a mapping table you write), so theme counts are computed, not guessed. Show the theme labels in the report with their counts.

**Picking verbatims**: per theme or product, choose 1–3 quotes that are specific (a number, a use case, a named workflow), from different companies, and in the call's language. Keep the timecode link and the company name (anonymized if the report goes outside).

Save the computed tables as a JSON file: the dashboard reads it.

---

## Step 4 — Dig deeper (when the fields don't answer)

For a question the fields don't cover, or to confirm a surprising number, use `search_recording_transcripts` on the same period and scope:
- built-in tags `Objections`, `FeatureRequests`, `PainPoints`, `CompetitorMentions` combined with a keyword or semantic query (e.g. semantic "reaction to the new pricing");
- `hasExternalSpeaker: true` to stay on customer conversations.

Quote only what the external speaker said, mark these findings as "from a transcript search" in the method note, and don't mix their counts with the field counts.

---

## Step 5 — Write and deliver

### 5a. The report
A document the team keeps and comments on. A document in whatever format this session can produce, or the one the user asks for. Structure (lead with the sections of the chosen audience):

1. **Summary** — 5 bullets max: the most important changes vs the previous period, each with its number.
2. **Per product** — for each product in scope: calls, sentiment, top 3 themes with counts, 2–3 verbatims, change vs previous period.
3. **Feature requests & friction** (Product) — themes ranked by count and by open-deal weight, verbatims.
4. **Objections & competitors** (Marketing, Sales enablement) — top objections, competitors and where they appear, lost-deal patterns.
5. **Personas** (Marketing) — who we talk to per product, and what each persona cares about.
6. **Pitch check** (Marketing, if Sales verbatims exist) — how reps describe each product vs the official messaging the user provides, with sales quotes.
7. **Launch** (launch mode) — adoption of the topic in calls week by week, reactions, early requests.
8. **Recommendations** — 3–5 concrete actions, each tied to a finding. Mark them as suggestions for the team to decide on.
9. **Method note** — period, scope, number of calls, prospects/customers rule, coverage gaps, transcript-search findings, small-number warnings.

### 5b. The dashboard
One self-contained HTML file, reading the Step 3 JSON (inlined in the page): filters for period, product, persona, prospect / customer; charts for calls per product, sentiment per product, feedback types, top themes, competitors, launch curve; a searchable verbatim table with links to the moments in the calls. On later runs, update **the same file** (same name and location) so the link the team bookmarked stays valid.

### 5c. The digest
A short message (5–8 lines) with the three key findings and the links to the report and the dashboard. Draft it in the reply; send it to Slack, email or Notion only if the user asks and the connector exists, and only after they approve the text.

In the chat, finish with 3–4 lines: the headline findings and what was delivered.

---

## Step 6 — Schedule (optional)

Offer once, after the first report: "Run this every month (or week) automatically?"
If yes, create a scheduled task with the session's scheduling tools. Its prompt must be self-contained, since each run starts fresh:
- workspace and VoC view names, period rule (e.g. "previous calendar month vs the month before"), scope and audience;
- the location of the dashboard HTML file to update, and where the report goes (new document per period, named "VoC – <period>");
- the digest destination, if the user approved one, and the instruction to send it without waiting for approval only if the user said so explicitly when setting up the schedule;
- the theme labels of the last report, to keep themes comparable from one period to the next (new themes can be added, existing ones kept).

For a launch, offer a one-off scheduled run 4 weeks after the launch date instead.

---

## Common errors

- **Numbers that don't add up**: products and feedback types are MultiSelect — a call counts in several products. Say "calls mentioning", never sum product shares to 100%.
- **Mostly empty rows**: values not generated for the period (no backfill, or very recent calls) — note it and offer the backfill via claap-voc-setup.
- **A product missing or split in two**: catalog not updated after a launch or rename — point to the update mode of claap-voc-setup.
- **Themes change every month**: reuse the previous labels before creating new ones.
- **Big swings on tiny numbers**: below 10 occurrences, report counts and call it an early signal.
- **Verbatim attributed to the customer but said by the rep**: drop it and flag that the field prompt needs tightening in claap-voc-setup.
