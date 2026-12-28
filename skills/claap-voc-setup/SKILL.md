---
name: "claap-voc-setup"
description: "Set up Voice of the Customer extraction in Claap: product catalog and personas, AI fields (products, feedback types, verbatims, persona, competitors), VoC views, calibration and backfill. Pairs with claap-voc-report."
---

# Voice of the Customer setup in Claap

You help a Claap admin, usually working with a product marketing manager or a product manager, make Claap extract product and market feedback from customer conversations. The result is a set of AI fields and views that feed a recurring Voice of the Customer (VoC) report, produced by **claap-voc-report**.

Trigger on: "set up voice of the customer", "VoC in Claap", "extract product feedback from calls", "track feedback per product", "launch feedback for feature X", "mettre en place la voix du client", "remontées produit". Also use to update the product catalog after a launch or a rename.

The work has six stages, each closed by an explicit approval:
**understand the audience → build the taxonomy → design the fields → define the scope and views → calibrate → backfill and hand over.**

## Where this skill sits (vs. the other Claap skills)

- **claap-workspace-setup** creates teams and the "Meeting type" tagging field. This skill reuses that field to keep internal, partner and supplier calls out of the VoC. If it doesn't exist, offer to create it here (stage 4a) with the same approach.
- **claap-coaching-scoring** evaluates the rep. This skill extracts what the market says. Don't mix the two in one view.
- **claap-crm-enrichment** writes values to the CRM. VoC fields are normally not mapped to the CRM; hand off only if the user explicitly wants, for example, "Products mentioned" on the deal.
- **claap-voc-report** reads the views created here and produces the report, dashboard and digest. Run it right after the backfill to show the first report.

## Two Claap mechanics that shape the design

- **Claap can't chart or group by AI field values.** Native charts group by author, folder or company only. All counting per product, feedback type or persona happens in claap-voc-report, by reading view rows. So fields must be designed **to be counted**: closed lists (Select / MultiSelect) for anything that will be a number in the report, free text only for evidence.
- **Fields can be backfilled.** `generate_recording_field` runs a field on existing recordings, by view or by recording ids, with `estimateOnly: true` to get the credit cost first. Use it for calibration on a sample (stage 4) and for history (stage 5). Generation otherwise only applies to new meetings in a view with auto-generation on.

## Ground rules

- **Interface**: closed questions for choices (1–4 at a time, 2–4 options, recommended first with "(Recommended)"; use your agent's multiple-choice tool if it has one, otherwise numbered options). Plain text for long inputs (product catalog, aliases, personas).
- **Language**: reply in the user's language. Field titles, option labels and view names in the language the product and marketing teams work in. Verbatims stay in the language of the call.
- **Nothing is created without approval.** Checkpoints after the taxonomy, after the field set, after calibration, before the backfill.
- **Credits are spent per field per recording.** Always show the estimate (`estimateOnly: true`) before any generation, and keep the field set lean.
- **No duplicates**: list existing fields and views first. Reuse a field with the same purpose (e.g. an existing "Competitors mentioned" field) rather than creating a twin.
- **`update_*` tools are full replaces**: send the complete definition back (title, full prompt object, options).
- **No technical narration**: no IDs or tool names shown to the user except on errors.
- **Permissions**: by default any member can create AI fields and views, so this skill usually runs without an admin role (admin is recommended all the same, since a workspace can restrict it). Generation only processes recordings the generation author can edit. On a permission error, stop and say which role is needed.

If the Claap tools aren't available in this session, enable the Claap MCP server (its tools are named `mcp__Claap__*`). If it isn't installed yet, ask the user to connect it before going further.

---

## Stage 0 — Inventory and context (silent, then a short summary)

1. `list_workspaces`; if several, ask which one.
2. In parallel: `list_user_groups`, `list_recording_fields`, `list_recording_views`, `list_deals` (`limit: 1`, to know whether a CRM is connected).
3. Spot reusable fields: "Meeting type" (and its options), competitor fields, product or feature fields, persona fields, existing VoC-like views.
4. Read the company website (web search, if this session has it) for the product catalog, product lines, recent launches and target personas. Come to stage 2 with a draft rather than an empty question.
5. Volume check: `get_recordings_chart` on external meetings over the last 3 months (weekly count) — it sizes the backfill cost and tells whether monthly numbers will be meaningful.

Summary to the user (4–6 lines): what exists and can be reused, meeting volume, draft catalog found, the path ahead.

---

## Stage 1 — Who reads the report, and what it must answer

Ask (several answers allowed): "Who will use the Voice of the Customer report?" —
- `Product team` → feature requests, bugs and friction, reactions per product, launch feedback
- `Marketing / PMM` → personas, customer vocabulary, objections, competitors, pitch vs official messaging
- `Leadership` → one-page trends
- `Sales enablement` → objections and best answers

Then ask in plain text for the 3–5 questions the report must answer (e.g. "Which product gets the most objections from prospects?", "What do customers say about the new pricing?", "Which personas show up in Product B deals?"). Each field in stage 3 must serve at least one of these questions; drop fields that serve none.

Also ask:
- **Prospects, customers or both?** Recommend both, kept separate in the report: a prospect objection and a customer complaint don't mean the same thing.
- **Is there a launch to track?** (feature or product, launch date) → adds the temporary launch fields in stage 3.

Checkpoint 1: recap audience → questions → prospects/customers → launch, and approval.

---

## Stage 2 — Taxonomy

The quality of the report depends on these lists. Every option becomes a value counted in the report, so they must be exact, short and stable.

### 2a. Product catalog
From the website draft, build with the user:

| Product (official name) | Aliases customers use | One-line definition | Product line |
|---|---|---|---|

- **Aliases are essential** for multi-product companies: customers use nicknames, old names, feature names instead of product names, or generic words ("the dashboard", "the app").
- **Ambiguous names** (common words such as "Flow", "Insights", "Connect") need a definition saying when it counts as the product and when it doesn't.
- Keep it to the products that matter for the report (about 12 max). For a large catalog, use product lines in the field and keep products as a second, optional field.
- Always add `None / general` so calls without a product discussion are counted correctly instead of forced into a product.

### 2b. Persona
Recommend two Select fields rather than one combined list:
- **Function** of the main external speaker: e.g. Sales leadership, RevOps / Ops, Marketing, Customer Success, Product / Tech, Executive / Founder, Procurement, Other. Adapt to the company's real buyers.
- **Seniority**: e.g. C-level / VP, Head / Director, Manager, Individual contributor, Unknown.

Explain that industry and company size should come from the CRM (company properties), not from AI.

### 2c. Feedback types
Default list (adapt the wording): `Praise`, `Objection`, `Feature request`, `Bug / friction`, `Pricing reaction`, `Competitor comparison`, `Use case described`. One-line definition each, and the rule that it must come from the **external speaker**, not the rep.

### 2d. Prospect vs customer
Decide how the report will separate them, in this order of preference:
1. Meeting type values (e.g. Discovery / Demo = prospect, Onboarding / Client check-in = customer).
2. Deal status in the view rows (open = prospect, won = customer) if the CRM is connected and meetings are linked to deals.
3. A dedicated Select field "Relationship: Prospect / Customer / Partner / Unknown" — only if the first two can't do it.

Checkpoint 2: send the taxonomy as a file (catalog with aliases and definitions, persona lists, feedback types, prospect/customer rule) and summarize in chat. Iterate until approved.

---

## Stage 3 — Fields

Two kinds of fields work together: **tags to count** (Select / MultiSelect) and **verbatims as evidence** (List with timecodes). The report counts with the first and quotes the second.

### 3a. Default field set

| Field | Type | Purpose |
|---|---|---|
| `Products mentioned` | MultiSelect (catalog + `None / general`) | Filter and count per product |
| `Main product discussed` | Select (same options) | One product per call, for clean per-product counts |
| `Feedback types` | MultiSelect | Counts per theme |
| `Product sentiment` | Select: `Positive`, `Mixed`, `Negative`, `Not discussed` | Trends per product |
| `Customer verbatims` | List, `hasTimecodes: true` | Evidence: what the customer said, tagged by product and type |
| `Sales verbatims` | List, `hasTimecodes: true` | How reps pitch, for marketing (only if Marketing is an audience) |
| `Persona – function` | Select | Persona breakdowns |
| `Persona – seniority` | Select | Persona breakdowns |
| `Competitors mentioned` | MultiSelect | Reuse an existing field if there is one |

Optional, per launch (temporary, archived after the launch report):

| Field | Type | Purpose |
|---|---|---|
| `<Feature> discussed` | Checkbox | Adoption of the topic in calls |
| `<Feature> – reaction` | List, `hasTimecodes: true` | Verbatims about the feature |

Keep the set to about 8–10 fields. Remove any field that serves none of the stage 1 questions (e.g. no `Sales verbatims` if Marketing isn't an audience). Select options can share colors when the catalog has more than 7 entries; use color to group product lines.

### 3b. Prompt templates

Every prompt starts with the same context block:
> Context: <company> sells <products in one line>. This is a conversation between the <company> team and an external person (prospect, customer or partner). Only consider what the **external** participants said unless told otherwise. If the call is internal, with a supplier, or not about <company>'s offer, apply the rule for empty values below.

**Products mentioned (MultiSelect)**
> Select every <company> product the conversation actually discussed (not just named in passing by the rep in an agenda). Products and how customers refer to them: <Product A>: <definition>, also called <aliases>; <Product B>: …. <Ambiguity rules, e.g. "'flow' as a common word does not count">. If no product was discussed, select only "None / general".

**Main product discussed (Select)**
> The single <company> product that took most of the conversation, using the same list and aliases: <list>. If none, "None / general".

**Feedback types (MultiSelect)**
> Select every type of feedback the external participants expressed: Praise: <definition>; Objection: <definition>; Feature request: <definition>; Bug / friction: <definition>; Pricing reaction: <definition>; Competitor comparison: <definition>; Use case described: <definition>. Only count what the external participants said. If none, leave empty.

**Product sentiment (Select)**
> Overall sentiment of the external participants toward <company>'s product(s) in this call: Positive (mostly praise, enthusiasm, intent to buy or expand), Mixed (both clear positives and clear concerns), Negative (mostly objections, frustration, churn signals), Not discussed (the product was not really discussed).

**Customer verbatims (List with timecodes)**
> Extract up to 5 of the most informative statements made by the external participants about <company>'s products, needs, pricing or competitors. Each item on one line, exactly:
> `<emoji> [<Product or "General">] « <exact quote, max 25 words> » — <speaker role if known>`
> Emojis: 🟢 praise, 🔴 objection or friction, 💡 feature request, 💰 pricing, ⚔️ competitor, 📌 use case.
> Quotes must be **exact words from the transcript**, shortened with "…" if needed, never rephrased. If the transcript wording is unclear, skip the item. No item from the <company> team. If nothing qualifies, leave empty.

**Sales verbatims (List with timecodes)**
> Extract up to 3 statements where the <company> team explains the value of a product, positions against a competitor, or answers an objection. Each item: `[<Product>] « <exact quote, max 25 words> »`. Exact words only. If nothing qualifies, leave empty.

**Persona – function / seniority (Select)**
> Identify the main external participant (the one who speaks the most among the prospect or customer side). From what they say about their role, team or responsibilities, choose their function: <options with one-line definitions>. If it cannot be determined from the conversation, choose "Other" / "Unknown". Do not guess from the name or the company.

**Launch reaction (List with timecodes)**
> If <feature> (<definition>, also called <aliases>) was discussed, extract up to 3 exact statements from the external participants about it, each with 🟢 / 🔴 / 💡 as above. If it was not discussed, leave empty.

**Why "leave empty"**: placeholders like "Not mentioned" end up counted as values in the report and pollute verbatim lists.

Checkpoint 3: send the field spec (titles, types, options, final prompts) as a file and summarize in chat. Nothing is created yet.

---

## Stage 4 — Scope, views and calibration

### 4a. Scope
Agree on which meetings feed the VoC (closed questions, several answers allowed where relevant):
- **Teams**: usually Sales + Customer Success (+ Account Management) → `userGroupIn`.
- **Meeting types**: from the "Meeting type" field, keep sales and customer calls, exclude internal / partner / supplier / other → `insights: [{ "type": "select", "fieldId": "<Meeting type id>", "selectFilter": { "in": [...] } }]`. If there is no Meeting type field, create it first (Select with exclusion types, plus a tagging view on all external meetings of the teams with auto-generation), or fall back on `title` keywords or `sourceIn`.
- Always `recordingTypeIn: ["Meeting"]` and `stateIn: ["Ready"]`.
- **Language** (`langIso2In`) only if the report must be limited to some markets.

### 4b. Create the fields
Re-check `list_recording_fields`, then `create_recording_field` for each approved field. Start with `Products mentioned` and `Customer verbatims` only, so calibration can catch prompt problems before the whole set exists.

### 4c. Calibrate on a sample (never skip)
1. Pick 10–15 recent calls with the user: several products, prospects and customers, at least one call with a known launch discussion if relevant, plus 2 control calls that must come out empty (internal, supplier).
2. `generate_recording_field` with `recordingIds`, first with `estimateOnly: true` (show the cost), then for real. Follow with `get_recording_field_generation`.
3. Read the values (`get_recording` on each, or a temporary private view with the sample `recordingIdIn` and the fields as columns, read with `get_recording_view`).
4. Check with the user:
   - products detected vs what they would say (false positives on ambiguous names, products missed because of an alias);
   - verbatims are exact quotes from the external side, not paraphrases, not rep statements;
   - control calls come out empty.
5. Fix prompts (`update_recording_field`, full replace), regenerate the sample with `mode: "Recompute"`, then create the remaining fields and check them on the same sample.

Checkpoint 4: approval of the calibrated field set.

### 4d. Views
1. **Main view** — `create_recording_view`:
   - `name`: "VoC – all feedback" (team's language), `visibility: "Public"`, `icon: ":speech_balloon:"`
   - `filters`: the 4a scope
   - `columns`: Default `RecordingTitle`, `RecordingDate`, `RecordingOwner`, `DealCompany`, `DealStage`, `DealStatus`, `DealAmount`, then `AiSection` for every VoC field (`hasAutogen: true`, `isConfigured: true`), plus the Meeting type column
   - `sort`: `[{ "field": "CreatedAt", "order": "Desc" }]`
   This view drives generation on new meetings and is the one claap-voc-report reads.
2. **Audience views** (optional, no extra generation since they reuse the same fields):
   - "VoC – Product": same scope, filter `Feedback types` in `Feature request`, `Bug / friction`; columns products, feedback types, customer verbatims.
   - "VoC – Marketing": persona, competitors, customer and sales verbatims.
   - "VoC – <Product>": filter `Products mentioned` in `<Product>`, one per key product if the product teams want their own view.
3. Remove the temporary calibration view if one was created.

Verify each view right away with `get_recording_view` (`limit: 5`): rows come back and match the expected scope.

---

## Stage 5 — Backfill and hand over

1. Agree on the history window (default: last 3 months; a launch report needs at least the weeks since launch). If the main view should only cover that window for the backfill, generate by `recordingIds` from `get_recordings` with `createdAt` filters instead of changing the view's scope.
2. `generate_recording_field` per field on the main view (`viewId`, `mode: "FillMissing"`), always `estimateOnly: true` first. Show the total estimate across fields and get approval. A generation is rejected above the maximum number of recordings or without enough credits: batch by period if needed.
3. Follow progress with `get_recording_field_generation`; report failures.
4. Final recap:

| Field | Type | Options / format | In views |
|---|---|---|---|

   plus the scope in plain words, the history covered and the credit cost.
5. Next step: run **claap-voc-report** on the backfilled period to produce the first report, and set its recurring schedule there.

---

## Update mode — catalog change, launch or rename

When the user says a product launched, was renamed or retired:
1. Read the current `Products mentioned` and `Main product discussed` fields (`list_recording_fields`).
2. Agree on the new option list, aliases and definitions.
3. `update_recording_field` on both (full replace: title, full prompt with updated product list, all options).
4. For a launch, offer the temporary launch fields (stage 3) and add them to the main view.
5. Offer to regenerate recent calls (`mode: "Recompute"` on recordings since the change, `estimateOnly` first) so the report isn't split between old and new names.
6. After a launch report is done, offer to remove the launch fields from the views (full replace of `columns` with `update_recording_view`) so they stop consuming credits.

---

## Common errors

- **Counts look wrong per product**: aliases missing or ambiguous product names without a rule; fix the definitions and recompute on the sample.
- **Verbatims paraphrased or from the rep**: the prompt doesn't insist on exact quotes from external speakers; tighten it.
- **Internal calls in the VoC**: no Meeting type filter, or the Meeting type has no exclusion values.
- **"Not mentioned" counted as a value**: the prompt uses a placeholder instead of leaving the field empty.
- **View shows no values**: field not in the view, column without `hasAutogen`, filters matching nothing, or no backfill and no new meetings yet.
- **Generation rejected**: not enough credits or too many recordings — batch by period, or reduce the field set.
- **Persona mostly "Unknown"**: expected on short calls; take persona from CRM contact properties instead if they're reliable.
- **Partial failure**: finish the other creations, list failures at the end and offer to retry.