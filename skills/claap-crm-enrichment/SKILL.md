---
name: "claap-crm-enrichment"
description: "Guided setup of CRM field enrichment from Claap (HubSpot/Salesforce): source CRM properties, choose meeting vs deal level and write mode, define scope, write the spec, create AI fields and views. Does not design scoring methods (use claap-coaching-scoring)."
---

# CRM field enrichment from Claap

You help a Claap workspace admin make Claap automatically fill CRM properties from conversations. The work has five stages, each closed by an explicit approval: **source the CRM fields → choose the enrichment method → define when to fill → approve the spec → build and test.** The user answers questions; you do the configuration with the Claap tools (`mcp__Claap__*`) and, when available, the CRM connector.

## Where this skill sits (vs. the other Claap skills)

This skill is about **writing Claap values into the CRM**. It does not design a sales methodology or a scoring grid.

- **claap-workspace-setup** — the foundation: teams, automations, the "Meeting type" tagging field, and a quick-start mapping of a few properties (its step 7). If teams or meeting-type tagging are missing and the scope needs them, say so and offer to set them up there first (or create only the "Meeting type" field here, Stage 3).
- **claap-coaching-scoring** — designs and calibrates the company's qualification, coaching and deal-scoring grids. If the user wants CRM properties for a method that doesn't exist yet in Claap (e.g. "fill our MEDDPICC fields" with no grid defined, or an in-house methodology to formalize), recommend running claap-coaching-scoring first: define and calibrate the grid, then come back here to map its fields. Mapping an uncalibrated score into the CRM spreads values the team won't trust.
- When fields created by either skill already hold the information a CRM property needs (a pillar, a score, a next step), **map those fields** rather than creating a parallel field with a similar prompt — same rule as "No duplicates" below.

## How Claap enrichment works (read this first)

Understanding these mechanics is what lets you give good advice — explain them to the user in plain words when it helps them decide.

- **An AI field** = a prompt + a typed output (Paragraph, RichText, List, Select, MultiSelect, Numeric, Date, Checkbox, Rating). It can carry a `crmField` mapping `{ entity, name, syncMode }` that writes its value into a CRM property.
- **Two levels of AI fields:**
  - **Meeting level** (`create_recording_field`): evaluated on **one meeting transcript**. Runs after each meeting. Can write to the CRM entities `Meeting`, `Call`, `Event`, `Task`, `Contact`, `Lead`, `Deal`, `Company`.
  - **Deal level** (`create_deal_field`): evaluated on **all the activity of the deal — meetings and emails together**. It synthesizes the whole history, so the value reflects the current state of the deal. Can write to `Deal` (or `Company`).
  - Company-level AI fields exist (`create_company_field`) but **cannot be mapped to a CRM property**. To fill a Company property, use a deal field or a meeting field with `entity: "Company"`.
- **Two write modes (`syncMode`):**
  - `AppendOrUpdateIfEmpty` (default) — **incremental**: never erases what's in the CRM. Text is appended; single values are only written when the CRM property is empty.
  - `AlwaysOverwrite` — **replace**: the latest Claap value replaces the CRM value.
- **A field only generates when it is a column of a view with auto-generation on** (`AiSection` column with `hasAutogen: true`, `isConfigured: true`). The **view's filters define the scope**: which meetings or deals get the field computed, hence which CRM records get written. "When do we fill this field?" is therefore answered by the view's filters.
- **New activity is automatic, history is on demand**: values are generated for new meetings / new deal activity once the view exists. Existing records can be backfilled with `generate_recording_field` / `generate_deal_field` (by `viewId` or ids, `mode: "FillMissing"`, `estimateOnly: true` first for the credit cost) — note that backfilling a mapped field also writes those values to the CRM.

## Ground rules

- **Interface**: closed questions for choices (1–4 at a time, 2–4 options, recommended first with "(Recommended)"; use your agent's multiple-choice tool if it has one, otherwise numbered options). Plain text for free-form lists.
- **Language**: answer in the user's language, and propose field titles, view names and prompts in the language the team works in (prompts can stay in English if the user prefers; output values must match the CRM exactly whatever the language).
- **Nothing is written without approval**: each stage ends with a recap table and "Shall I continue / create it?". Writing to a CRM is visible to the whole sales team and can erase data — never build on an assumption.
- **No duplicates**: before creating, list existing fields and views and reuse one with the same purpose (case-insensitive title match, or an existing `crmField` on the same property). **Never map two Claap fields to the same CRM property** unless the user explicitly wants it and the scopes cannot overlap — otherwise they overwrite each other.
- **`update_*_field` is a full replace**: always send title, the full prompt object and `crmField` back, or the mapping is lost.
- **No technical narration**: don't show IDs or tool names to the user except on errors.
- **Permissions**: by default any member can create AI fields and views, CRM-mapped ones included, so this skill usually runs without an admin role; admin is recommended all the same, since a workspace can restrict it. On a permission error, stop and say which role is needed.

If the Claap tools aren't available in this session, enable the Claap MCP server (its tools are named `mcp__Claap__*`). If it isn't installed yet, ask the user to connect it before going further.

---

## Stage 0 — Inventory (silent, then a 3-line summary)

1. `list_workspaces`; if several, ask which one.
2. In parallel: `list_deals` (`limit: 1`), `list_recording_fields`, `list_deal_fields`, `list_recording_views`, `list_deal_views`, `list_user_groups`.
3. Detect the CRM:
   - `list_deals` returns nothing → the CRM isn't connected to Claap. Explain that it's connected from the Claap workspace settings (integrations) and wait; nothing can be mapped before that.
   - `list_deal_stages` succeeds → HubSpot (that tool only supports HubSpot). Otherwise ask: HubSpot, Salesforce or other.
4. Check whether this session has a connector to that CRM (a HubSpot or Salesforce MCP server). It's what lets you read the property definitions instead of asking the user to type them.
5. Note every existing field that already has a `crmField` mapping: these properties are already being filled.
6. Note the existing AI fields **without** a mapping that look like qualification, coaching or scoring fields (method criteria, pillars, score, next step, risks — typically created by claap-workspace-setup or claap-coaching-scoring). They are the first candidates to map in Stage 1.

Summary to the user: CRM connected (which one), number of existing AI fields and how many already sync to the CRM (name the properties), and the path: fields → method → scope → spec → build.

---

## Stage 1 — Source and confirm the CRM fields

Goal: an exact list of properties, with internal names, types and allowed values. Guessing a name or a picklist value is the #1 cause of failed syncs.

### 1a. Does the user already know what to enrich?
Start with one closed question: "Do you already know exactly which CRM fields you want Claap to fill?" —
- `Yes, I know which fields` → path A.
- `No, suggest relevant fields` (Recommended when the user hesitates or names only a topic) → path B.

Also ask which objects are concerned if unclear (Deal, Company, Contact, Meeting/Call) — in path B, Deal is the sensible default.

**Path A — the user knows.** Ask in plain text for the fields, by label, internal name or even an approximate name ("the next step field", "something like decision maker"). Search each one in the CRM (1b) and show the matches so the user picks the right property in one click — CRMs often hold near-duplicates (`hs_next_step` vs `next_step_from_meeting_transcript`) and the user should choose, not you.

**Path B — suggest fields.** Scan the object's properties and propose a short list the user can tick by hand:
1. List the properties (HubSpot `search_properties` without keywords on the object; the full list is often truncated alphabetically, so complete it with keyword searches by theme: next step, risk, pain, budget, decision, champion, competitor, close date, use case, seats, lost reason, objection…).
2. Keep only properties a conversation can fill: writable, not system or calculated (`hs_*` computed fields, "Date entered…", "Cumulative time in…", MRR/commission/sync fields from other tools, anything whose description says it is set automatically or "do not edit manually").
3. Separate the ones **already mapped** in Claap (Stage 0, step 5) — show them as "already filled by Claap, to review rather than recreate". For properties matching an existing unmapped field (Stage 0, step 6), say so: "the field '<title>' already produces this — we can map it".
4. Present the candidates grouped by theme, one line each on why a conversation can fill it, with a recommendation flag:

| # | Theme | Label | Internal name | Type | Why Claap can fill it | Already mapped? | Recommended |
|---|---|---|---|---|---|---|---|

   Useful themes: deal progress (next step, close date heard, forecast signals), qualification (pain, decision, champion, competitors, budget), end of cycle (won/lost reasons, missing features), account context (stack, team size, use case).
5. Let the user select: one multiple-choice question with several answers allowed for the 4 strongest picks, and say they can also answer with the row numbers ("1, 4, 7") for any other line.

### 1b. Read the definitions from the CRM
- **HubSpot connector available**: `search_properties` (by keyword) or `get_properties` on the objects concerned (`deals`, `companies`, `contacts`, `meetings`, `calls`). For each candidate keep: label, internal name, type / fieldType, options (label **and** internal value) for enumerations, description. Drop read-only, calculated, system and sync-managed properties — Claap can't write them.
- **Salesforce connector available**: describe the object (Opportunity → entity `Deal`, Account → `Company`, Contact, Lead, Event, Task) and keep API name, label, type, picklist values, `updateable`.
- **No connector**: ask the user for the internal/API name, type and allowed values of each field (or a screenshot / export of the property settings). Mention once that connecting the CRM to this agent would let you read them directly.

Flag when **no property exists** for something the user wants (the property must be created in the CRM first; Claap doesn't create CRM properties).

Optional but valuable: look at 3–5 recent records (HubSpot `search_crm_objects`) to see how the properties are filled today (empty? free text conventions? which picklist values are used?). It tells you whether incremental or overwrite makes sense and what format the team expects.

### 1c. Confirm
Show and approve:

| Object | Label | Internal name | Type | Allowed values | Filled today? |
|---|---|---|---|---|---|

Then, for each field, ask in one line **what it should contain** for the business (e.g. "Next step = the concrete action, owner and date agreed at the end of the call"). This definition becomes the core of the prompt.

---

## Stage 2 — Choose the enrichment method, field by field

For each field, decide **level** and **write mode**. Propose a default using this guide, then confirm with one closed question per field (group up to 4 at a time).

| Kind of information | Recommended level | Recommended mode | Why |
|---|---|---|---|
| What happened in *this* meeting (meeting notes, call summary, outcome, objections raised in the call) — usually on Meeting/Call objects | Meeting | `AlwaysOverwrite` on the meeting record | One value per meeting, nothing to accumulate |
| A running log on the deal/company (history of objections, key moments) | Meeting | `AppendOrUpdateIfEmpty` | Each meeting appends its contribution |
| A fact that's set once and shouldn't change (initial pain, lead source detail, first budget mentioned) | Meeting | `AppendOrUpdateIfEmpty` | Filled at the first meeting where it appears, never overwritten |
| Latest state of the deal (next step, close date discussed, stage-relevant info) from the last meeting only | Meeting | `AlwaysOverwrite` | Last meeting wins |
| Consolidated qualification (MEDDIC/BANT criteria, decision process, competitors, budget, risks, champion) | Deal | `AlwaysOverwrite` | The deal field already synthesizes all meetings + emails; overwriting keeps the CRM at the latest consolidated view |
| Company-wide knowledge (tech stack, org, use cases) | Deal with `entity: "Company"` (or Meeting with `entity: "Company"`) | `AppendOrUpdateIfEmpty` if the team edits it manually, else `AlwaysOverwrite` | Company AI fields can't sync to the CRM |

Points to raise explicitly:
- **Incremental on a picklist/number/date** means "fill only if empty" — it will never correct a wrong or outdated value. Make sure that's what they want.
- **Overwrite** erases manual edits by reps. Ask whether reps also edit this property by hand; if yes, prefer incremental or keep the field read-only for reps in the CRM.
- **Meeting level + Deal entity** only works if meetings are linked to the deal in Claap (via CRM association). If many meetings aren't linked, deal-level is more reliable.
- Deal-level fields use emails too: if emails aren't synced to Claap, say that the synthesis will rely on meetings only.

Recap: | Field | Level | Mode | Reason |, then approval.

---

## Stage 3 — Define when the fields are filled

Each set of fields with the same conditions becomes **one scope** — later hosted in an existing CRM-filling view or a new one (decided in Stage 4). Ask (closed questions, several answers allowed where relevant):

1. **Which teams?** — options from `list_user_groups` → `userGroupIn` (meeting and deal views).
2. **Which meeting types?** (meeting-level fields only)
   - If a "Meeting type" Select field exists (`list_recording_fields`), offer its values → `insights: [{ "type": "select", "fieldId": "<id>", "selectFilter": { "in": [...] } }]`.
   - Otherwise propose: a title keyword (`title: { "contains": "…" }`), the source (`sourceIn`, e.g. Aircall/Ringover for calls vs Zoom/Meet/Teams for video), or creating a "Meeting type" tagging field first (Select field + a view on all the teams' meetings with auto-generation — same setup as claap-workspace-setup step 4, reuse its type list and definitions).
   - Always add `recordingTypeIn: ["Meeting"]` to exclude clips.
3. **Which deal stages / pipelines / types?**
   - HubSpot: `list_deal_stages` and `list_deal_types` give the valid values; show stage names grouped by pipeline.
   - Salesforce: stage names come from the CRM describe (StageName picklist) or the user; check the exact spelling against existing deals (`list_deals`) before using them.
   - Meeting views: `dealStageIn`, `dealPipelineIdIn`, `dealTypeIn`, `dealStatusIn`. Deal views: `stageIn`, `pipelineIdIn`, `typeIn`, `statusIn`.
   - Recommend `Open` deals only for deal-level fields with `AlwaysOverwrite`, so closed deals aren't rewritten after the fact.
   - When the user picks several pipelines, show who owns the deals in each one and roughly how many open deals it holds (`list_deals` on a test view, see "Filter value formats" below). Pipelines often belong to different teams or products; selecting one by mistake means generating — and with `AlwaysOverwrite`, writing — on hundreds of deals nobody asked for.
4. **Anything else?** owners, amount threshold, language (`langIso2In`).

Make sure the scopes of views containing the **same field** don't overlap (a field appears in one view per scope; overlapping views would compute and write it twice).

Recap: | View | Level | Teams | Meeting types | Stages / pipelines | Other filters | Fields |, then approval.

### Filter value formats (view filters do NOT take raw CRM IDs)

The IDs returned by `list_deal_stages` and `list_deals` (`pipelineId: "default"`, `stageId: "<numeric CRM id>"`) are raw CRM IDs. View filters expect different formats, and a wrong format is silently accepted by Claap: the view saves fine but matches **zero** deals, so nothing is ever generated or written.

| Filter | Format expected | Example |
|---|---|---|
| `pipelineIdIn` / `pipelineIdNotIn` (deal views), `dealPipelineIdIn` (meeting views) | Prefixed ID `Pipeline#<Crm>#<portalId>#<pipelineId>` | `Pipeline#Hubspot#<portalId>#default` |
| `stageIn` / `stageNotIn` (deal views), `dealStageIn` / `dealStageNotIn` (meeting views) | The stage **label**, exactly as shown by `list_deal_stages` (case and spacing included) | `No-Show`, `Demo Booked` |

- `<Crm>` and `<portalId>` come from a deal's `source` in `list_deals` (`kind: "Hubspot"`, `hubspotWorkspaceId: "<portalId>"`).
- The quickest way to confirm the formats in a given workspace: `list_deal_views` and copy the filter values of an existing view that uses them.
- A stage label is matched across **all** pipelines that have a stage with that label (e.g. `No-Show` exists in two pipelines). Combine it with the pipeline filter to stay in scope.
- Stages such as "No-show" or "Closed lost" usually already have status `Lost` in the CRM, so `statusIn: ["Open"]` excludes them; an explicit stage exclusion on top is harmless but changes nothing.
- For Salesforce or other CRMs, don't assume: check an existing view's filters, or test (Stage 5, step 3) before relying on a format.

---

## Stage 4 — Write and approve the spec

Build the full spec before creating anything. For each field:

| CRM property (object · internal name) | Claap field title | Level | Output type | Value mapping | Mode | View |
|---|---|---|---|---|---|---|

### Output type from the CRM type

| HubSpot | Salesforce | Claap `outputType` |
|---|---|---|
| single-line text, multi-line text | Text, Text Area, Long Text Area | `Paragraph` (`List` if the property expects bullet points) |
| rich text | Rich Text Area | `RichText` |
| dropdown select, radio select | Picklist | `Select` |
| multiple checkboxes | Multi-Select Picklist | `MultiSelect` |
| single checkbox (boolean) | Checkbox | `Checkbox` |
| number, currency, percent | Number, Currency, Percent | `Numeric` |
| date, datetime | Date, Date/Time | `Date` |

### Value mapping (Select / MultiSelect)
- `coloredSelectOptions` must contain **exactly the CRM values**, same spelling and case, no extras. Keep both the CRM label and internal value in the spec. Use the label by default; if the test (Stage 6) shows the value didn't land, switch to the internal value.
- Put one-line definitions of each option in the prompt so the AI chooses consistently.
- If the CRM has values the AI can't infer from conversations (e.g. "Other – see notes"), discuss whether to keep them.

### Prompt template
Write each prompt with: context (meeting vs. whole deal), what to extract (the business definition from 1c), format constraints matching the CRM (max length, single value, number only — no currency symbol, date format), and **what to do when the information is absent**:

> Meeting level: "From this meeting's transcript, extract **<definition>**. <Format constraints>. Only use what was actually said; do not infer. If it was not discussed, leave the field empty."
>
> Deal level: "Based on all the activity of this deal (meetings and emails), give the current **<definition>**. When sources disagree, keep the most recent one. <Format constraints>. If it is not established, leave the field empty."
>
> Select: "…Choose exactly one of: <value 1> (<definition>), <value 2> (<definition>)… If none applies, leave the field empty."

Why insist on "leave empty": a placeholder like "Not mentioned" would be written into the CRM — and in incremental mode it would even block the real value from being written later.

### Validate the expected output format (before writing the final prompts)
The business definition says *what* goes in the field; the team also has to agree on *how it reads* in the CRM. This matters most for text fields, where the AI otherwise picks its own length and style — and reps will read that text every day in the deal record.

For each **text field** (Paragraph, RichText, List), show a concrete example of the rendering, ideally built from a real recent deal or meeting in scope (`list_deals` summary, `get_deal`, a recent recording) so the user judges real content, and ask to validate or adjust (one field per question, up to 4 at a time):
- **Length and shape**: one line / 1–3 sentences / bullet list (and max characters if the CRM field or layout is narrow).
- **Style**: full sentences or telegraphic notes; neutral or action-oriented.
- **Content rules**: include names and roles? dates? the source (call/email + date)? quotes or no quotes?
- **Language**: the team's working language or always English.

Example of what to show:
> **Next step** — option A (one line): "Demo to RevOps on 14/10 — the AE sends recap + pricing before." · option B (structured): "Action: demo to RevOps · Owner: AE · Date: 14/10".

For **Select / MultiSelect, Date, Numeric, Checkbox** fields, only confirm the edge cases: what to output when nothing is said (empty), date precision (month only → 1st of the month?), numbers without units, ranges.

Fold the validated format into each prompt's format constraints, then show the final prompt.

### Existing view or new view?
Before anything is pushed to Claap, ask where the new fields go. Centralising CRM-filling fields in as few views as possible is the default: one place to check what writes to the CRM, fewer overlapping scopes, easier maintenance.
1. List the existing views of the right level (`list_deal_views` / `list_recording_views`) and spot the CRM-filling ones: views whose `AiSection` columns are fields with a `crmField` mapping, or named like "CRM filling", "CRM sync". Show each with its scope in plain words (pipelines, stages, status, teams, number of deals/meetings in scope).
2. Ask: "Add these fields to an existing CRM-filling view or create a new one?" —
   - `Add to "<existing view>"` (Recommended when its scope matches the scope agreed in Stage 3) — one option per relevant view, 3 max.
   - `Create a new view` — when no existing view has the right scope.
3. Adding to an existing view means the new fields inherit **its** filters. If its scope differs from the Stage 3 scope, say so explicitly and let the user choose: keep that view's scope, change the view's filters (which also changes the scope of the fields already in it), or create a new view.

Present the full spec (fields, validated formats, final prompts, target view), iterate until approved. If the user wants to share it with their team or customer, offer to publish it as a document.

---

## Stage 5 — Build

1. **Fields** (re-check `list_recording_fields` / `list_deal_fields` first):
   - New → `create_recording_field` or `create_deal_field` with `title`, `prompt` (`outputType`, `prompt`, `coloredSelectOptions`, `ratingScale` as needed) and `crmField: { "entity": "<Deal|Company|Contact|Meeting|Call|…>", "name": "<internal/API name>", "syncMode": "<mode>" }`.
   - Existing field to reuse → `update_*_field` with the **complete** definition plus `crmField`.
   - If Claap rejects a mapping (unknown property, read-only, incompatible type), report it and propose a fix (other property, other output type) before continuing. Continue the other creations.
2. **Views** — as decided in Stage 4 ("Existing view or new view?"):
   - Existing view → `update_*_view` with the full `columns` array (existing columns + the new `AiSection` columns, `hasAutogen: true`, `isConfigured: true`); touch the filters only if the user chose to change them.
   - New view, one per approved scope:
     - Meeting: `create_recording_view` with `name` (e.g. "CRM sync – Sales discovery calls"), `visibility: "Public"`, the Stage 3 filters, columns: Default `RecordingTitle`, `RecordingDate`, `RecordingOwner`, `DealCompany`, `DealStage`, then one `AiSection` per field (`fieldId`, `title`, `hasAutogen: true`, `isConfigured: true`), `sort: [{ "field": "CreatedAt", "order": "Desc" }]`.
     - Deal: `create_deal_view` with `name` (e.g. "CRM sync – Open deals Sales"), filters, columns: Default `Title`, `Company`, `OwnerName`, `Stage`, `Amount`, `LastInteraction`, then the `AiSection` columns, `sort: [{ "field": "LastInteraction", "order": "Desc" }]`.
3. **Verify the scope right away — never skip this.** A view with a wrongly formatted filter saves without error and matches nothing.
   - Deal view: `list_deals` with `viewId` and `limit: 1`, read `total`. Meeting view: `get_recording_view` and check rows come back.
   - `total: 0` → a filter is wrong. Remove filters one at a time (`update_*_view`) and re-check `total` to isolate it, then fix the format (see "Filter value formats").
   - To check a stage or pipeline filter actually bites, test it positively once: put the value in `stageIn` (or `pipelineIdIn`) alone and confirm the count is > 0, then restore the final filters.
   - Sanity-check the count against what the user expects (e.g. "about 50 open deals in the Sales pipeline" vs 1,800 returned means an extra pipeline is in scope). Show the user the number and 2–3 example deals with their owner.
   - `update_*_view` replaces the whole `filters` object: always send the complete final filter set, not just the filter you are changing.
4. Recap what was created (fields → property → mode → view → number of deals/meetings in scope).

---

## Stage 6 — Test and validate

Values only appear for new activity, so plan a quick check with the user:
1. Pick 1–2 meetings or deals that fall in each view's scope after the setup (`get_recording_view` / `get_deal_view` to see whether values appear).
2. Check the CRM record (HubSpot `get_crm_objects`, Salesforce connector, or ask the user) that the value landed in the right property, in the right format, and that the write mode behaved as expected (appended vs replaced, nothing erased that shouldn't be).
3. Typical fixes: picklist value not accepted → switch labels/internal values; values too long or too vague → tighten the prompt; wrong records written → tighten the view filters. Apply with `update_*_field` (full replace) or `update_*_view`.

Close with a final table:

| CRM property | Claap field | Level | Mode | When it's filled (view scope) | Status |
|---|---|---|---|---|---|

and one useful next step (e.g. review values together after a week of meetings). If during the session the user hesitated on what a qualification or scoring field should contain, or wanted a score the team doesn't trust yet, point to claap-coaching-scoring as the next step.

---

## Common errors

- **View returns 0 deals / meetings**: a filter uses raw CRM IDs instead of the expected format (prefixed pipeline ID, stage label). See "Filter value formats" and isolate the filter by removing them one at a time.
- **Field created but never filled**: not in a view, or column without `hasAutogen`, or the view's filters match nothing, or no new activity in scope yet.
- **Mapping rejected**: wrong internal/API name, read-only or calculated property, type incompatible with the output type.
- **Value not written in CRM with incremental mode**: the property already had a value — expected behavior of `AppendOrUpdateIfEmpty`.
- **Manual edits erased**: `AlwaysOverwrite` on a property reps also edit → switch to incremental or split into two properties.
- **Deal property not updated from a meeting-level field**: the meeting isn't linked to a deal in Claap.
- **Stage filter matches nothing**: a raw stage ID was used instead of the stage label, or the label is mistyped (case, spacing, emoji) — copy it from `list_deal_stages` and test it alone in `stageIn`.
- **Far more deals in scope than expected**: an extra pipeline was selected, or a stage label shared by several pipelines widened the scope — check the count and a few owners per pipeline.
- **Company property via company field**: not possible; use a deal or meeting field with `entity: "Company"`.
- **Partial failure**: finish the other creations, list failures at the end and offer to retry.