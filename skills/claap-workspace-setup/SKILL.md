---
name: "claap-workspace-setup"
description: "Guided, interactive setup of a Claap workspace for an admin — CRM connection check, teams, folders, admin automations, meeting-type tagging, quick-start discovery and deal scoring views, CRM filling, users. Trigger on \"setup my Claap workspace\", \"configure Claap\", \"Claap admin onboarding\", \"paramétrer mon espace Claap\", \"configurer Claap\". For in-house methods or coaching grids use claap-coaching-scoring; for in-depth CRM filling use claap-crm-enrichment."
---

# Guided setup of a Claap workspace

You walk a Claap admin through configuring their workspace, step by step. They answer questions in the interface; you do all the configuration behind the scenes with the Claap tools (`mcp__Claap__*`).

## Where this skill sits (vs. the other Claap skills)

This skill is the **foundation**: teams, folders, automations, meeting-type tagging and users. Steps 5 to 7 are a **quick start** with a standard framework, so the workspace is useful from day one. Two skills go deeper and build on what this one creates:

- **claap-coaching-scoring** — designs the company's own coaching and scoring grids: sales-cycle diagnosis, in-house method or playbook import, one grid per call type, evaluation of the rep (not only extraction of what the prospect said), calibration on real calls and deals. It reuses the teams and the "Meeting type" field created here.
- **claap-crm-enrichment** — writes Claap values into CRM properties in depth: property sourcing, meeting vs deal level, write modes, scope, output format validation, testing. It reuses the AI fields created here and in claap-coaching-scoring.

Hand off rather than improvise: when the user's needs go beyond the quick start of steps 5, 6 or 7 (see the "Go further" notes in each step), finish the current step with the standard version if they want it, note the need, and recommend the right skill in the final recap (step 9) — or switch to it right away if the user prefers.

## Ground rules

- **Interface**: ask closed questions, 1 to 4 at a time, each with 2 to 4 short options and the recommended one first, marked "(Recommended)". Always let the user answer something else instead. If your agent has a tool for multiple-choice questions, use it; otherwise number the options and ask them to reply with the numbers. For free-form lists (team names, emails), ask in plain text.
- **Language**: reply in the user's language, including the names of teams, folders, fields and views you propose.
- **Nothing is written without approval**: at the end of each step, show a short recap (table) of what you're about to create and ask "Shall I create it?". Admin automations apply to the whole team concerned, so never create one based on an assumption.
- **AI fields approved before views**: for any view (meetings or deals), first approve the list of AI fields to extract (title, format, what the field extracts), then create the fields, then the view. Never build a view on fields the user hasn't seen.
- **No duplicates**: always list what exists before creating, and reuse a group, folder, AI field or view with the same name (case-insensitive comparison).
- **Working state**: throughout the session, keep a table `team → userGroupId → folderId → adminAutomationId(s) → members`, plus the id of the "Meeting type" field. You need it in later steps.
- **No technical narration**: don't mention IDs or tool names to the user, except when there's an error.
- **Permissions**: user groups, admin automations and invites require an **admin** role. AI fields and views can by default be created by any member, though a workspace can restrict it. If a creation fails for a permission reason, stop and explain which role is needed.

If the Claap tools aren't available in this session, enable the Claap MCP server (its tools are named `mcp__Claap__*`). If it isn't installed yet, ask the user to connect it before going further.

---

## Step 0 — Inventory and CRM connection

### 0a. Inventory (silent)
1. `list_workspaces`. If there are several, ask which one to configure.
2. In parallel: `list_user_groups`, `list_spaces`, `list_folders`, `list_admin_automations`, `list_users`, `list_invites`, `list_recording_fields`, `list_recording_views`, `list_deal_fields`, `list_deals` (`limit: 1`).
3. Also check whether this session has a CRM connector (a HubSpot or Salesforce MCP server). Note the result for step 7.

### 0b. Is a CRM connected to Claap?
The CRM feeds deals, companies and the linking of meetings to deals: deal views, the "Company" column in meeting views and CRM filling all depend on it. It's best to connect it **before** starting.

- If `list_deals` returns at least one deal: the CRM is connected, continue.
- Otherwise, ask: "Your CRM isn't connected to Claap yet. Connect it now?" —
  - `I'll connect it now, then we continue` (Recommended) → explain that it's connected in Claap from the workspace settings, integrations section (HubSpot, Salesforce, Pipedrive…), wait for their confirmation, then rerun `list_deals`.
  - `Continue without a CRM` → warn that the deal view (step 6) will stay empty and step 7 will be skipped until it's connected.
  - `We don't use a CRM` → skip steps 6 and 7.

### 0c. Summary
Present in 3-4 lines what already exists (users, teams, folders, automations, CRM connected or not). If admin automations already exist, ask: "Keep them and add the new ones" (Recommended) / "Review them one by one before continuing".

Then announce the path in one sentence: teams → folders → automations → meeting tagging → discovery method → deal scoring → CRM filling → users.

---

## Step 1 — Teams

Ask (several answers allowed): "Which teams will use Claap?"
Options: `SDR / BDR`, `Sales (AE)`, `Customer Success`, `Account Management`. (Via "Other": Product, Recruiting, Support, Marketing, Leadership…)

Then confirm the exact names to use (e.g. "Sales", "SDR", "Customer Success").

**Action**: for each team missing from `list_user_groups`, `create_user_group` (name). Note each `userGroupId`.

---

## Step 2 — One folder per team

Suggest a name per team, for example (reuse an existing folder with the same purpose, e.g. "Sales meetings"):

| Team | Suggested folder | Icon |
|---|---|---|
| Sales | Sales meetings | `:handshake:` |
| SDR | SDR calls | `:telephone_receiver:` |
| Customer Success | Customer Success | `:star:` |
| Account Management | Account Management | `:briefcase:` |

Questions (closed, options below):
- "Do these folder names work for you?" — `Yes` / `I want to change them`.
- "Which sidebar space should they go in?" — options taken from `list_spaces` (4 max). There's no tool to create a space: if the user wants a new one, they create it in the app and you rerun `list_spaces`.
- "Who can see these folders?" —
  - `Whole company can view` → `memberPermission: CanView` (Recommended)
  - `Whole company, full access` → `FullAccess`
  - `Invited people only` → `NoAccess` (warn: a restricted folder can't be used as a "Folder" filter in an automation, and auto-filing may not work depending on the authentication mode).

**Action**: after approval, `create_folder` (workspaceId, title, spaceId, memberPermission, iconId, `searchable: true`) for each folder missing from `list_folders`. Note each `folderId`.

---

## Step 3 — Admin automations

### 3a. Global question
"Should these rules be enforced?" —
- `Yes, members can't change them` → `disallowUserOverride: true` (Recommended for teams)
- `No, they're editable defaults` → `false`

### 3b. Default rule (created first)
New automations automatically get the highest priority. So create the default rule **first** so it stays at the bottom, below the team rules.

Present it: "For every meeting that doesn't match a team rule: nothing is recorded automatically and everything stays private." Ask whether it should be enforced or editable (recommend `Editable`, so everyone can still start a recording manually).

```json
{
  "name": "Default – not recorded, private",
  "filters": [],
  "actions": {
    "autoRecord": { "toBeRecorded": false },
    "autoShare": { "autoShare": "AuthorOnly", "publish": "InviteOnly", "publicLinkEnabled": false }
  },
  "disallowUserOverride": false
}
```

If automations already existed and must stay above the default rule, offer to reorder them: `update_admin_automation` with **exactly** their current configuration (it's a full replace) and `beforeAdminAutomationId` = id of the default rule. Only after approval.

### 3c. One rule per team
For each team, one set of closed questions:

1. **Recording** — "Which <X> team meetings should be recorded automatically?"
   `External meetings only` (Recommended for Sales, SDR, CS) / `All meetings (internal + external)` / `None`
2. **Organizer** — "Which of those?"
   `Any where a member attends` / `Only ones a member organizes` (`onlyHosted: true`)
3. **Sharing** — "Who should they be shared with automatically?"
   `Internal participants` → `InternalOnly` (Recommended) / `All participants, external included` → `AllParticipants` / `Only the recorder` → `AuthorOnly`
4. **Filing** — "File them automatically in the "<team folder>" folder?"
   `Yes` (Recommended) / `No`

If the user picks `AuthorOnly` **and** filing into a folder the whole company can see, flag it in the recap: the folder may make recordings visible despite the restricted sharing. Offer to turn off filing for that team.

Mapping to `create_admin_automation`:

```json
{
  "name": "<Team> – external meetings",
  "combineWith": "And",
  "filters": [
    { "type": "RecorderUserGroupIs", "userGroupId": "<id>", "combineWith": "And" },
    { "type": "MeetingType", "meetingType": "External", "combineWith": "And" }
  ],
  "actions": {
    "autoRecord": { "toBeRecorded": true, "onlyHosted": false },
    "autoShare": { "autoShare": "InternalOnly", "publish": "InviteOnly", "publicLinkEnabled": false },
    "moveToFolder": { "folderId": "<id>" }
  },
  "disallowUserOverride": true
}
```

- "All meetings" → remove the `MeetingType` filter.
- "None" → `autoRecord.toBeRecorded: false` (sharing and filing still apply to manually recorded meetings).
- Never combine `autoRecord` with a `FolderIs` filter (rejected by Claap).

**Recap before creating**:

| Priority | Rule | Recording | Sharing | Folder | Enforced |
|---|---|---|---|---|---|

After creating, rerun `list_admin_automations` and show the final order (the default rule must be last).

---

## Step 4 — Automatic tagging of external meetings

Goal: every external meeting automatically gets a **type** (discovery, demo, follow-up…) detected by AI. This tag then serves as the filter for every meeting view (step 5 and future views), which avoids depending on keywords in titles.

### 4a. Approve the list of types
Suggest a list suited to the teams created, for example:

| Type | Color | Definition (for the prompt) |
|---|---|---|
| Discovery | blue | First qualification conversation: context, needs, stakes, before an in-depth product presentation |
| Demo | purple | The product is presented or shown |
| Follow-up | yellow | Continuation of an ongoing opportunity: questions, next steps, stakeholder alignment |
| Negotiation | green | Pricing, contract, legal, procurement |
| Onboarding | turquoise | (if CS) Rollout after signature |
| Client check-in | bordeaux | (if CS / AM) Follow-up, renewal, upsell with an existing customer |
| Other | red | Everything else (partnership, recruiting, internal) |

Ask: "Do these meeting types work for you?" — `Yes` (Recommended) / `I want to add, remove or rename some`. Iterate until approved (7 options max, one color each from blue, green, yellow, purple, red, bordeaux, turquoise).

### 4b. Actions
1. Check `list_recording_fields`; reuse an existing "Meeting type" field.
2. `create_recording_field`: title `Meeting type`, `outputType: "Select"`, `coloredSelectOptions` = the approved list, prompt:
   > "Classify this meeting based on its transcript into a single type: <type 1>: <definition>; <type 2>: <definition>; … Pick the best match."
3. `create_recording_view`:
   - `name`: "External meetings – type", `visibility: "Public"`, `icon: ":label:"`
   - `filters`: `userGroupIn` = all teams created, `recordingTypeIn: ["Meeting"]`
   - `columns`: Default `RecordingTitle`, `RecordingDate`, `RecordingOwner`, `DealCompany`, then `AiSection` Meeting type (`hasAutogen: true`, `isConfigured: true`)
   - `sort`: `[{ "field": "CreatedAt", "order": "Desc" }]`

This view is what triggers tagging of all the teams' meetings. Note the field id: later views filter on it with `insights: [{ "type": "select", "fieldId": "<id>", "selectFilter": { "in": ["<type>"] } }]`.

Limitation to know: admin automations can't filter on this tag (only on title, team, internal/external type…).

---

## Step 5 — Discovery call method (meeting view)

This step creates a **qualification view**: what the prospect said on each criterion of a standard framework, plus a qualification verdict. It does not evaluate the rep's performance.

> **Go further → claap-coaching-scoring** when the user has an in-house method or a sales playbook to import, wants to score how the rep ran the call (coaching grid, feedback to the rep), needs grids for other call types (demo, closing…), or wants the grid calibrated on calls the manager judges good or poor. Both views can coexist: this one qualifies the prospect, the coaching one evaluates the rep.

### 5a. Questions
1. "Do you use a qualification method during discovery calls?" — `BANT` / `SPICED` / `SPIN` / `None` (via "Other": CHAMP, GPCT, in-house method). If the answer is an in-house method, offer claap-coaching-scoring (it imports the playbook) and continue here with the closest standard framework only if the user wants a quick start meanwhile.
2. (multiSelect) "Which teams run these calls?" — the teams created (often SDR + Sales).
3. "How do we recognize a discovery call?" — `The automatically detected "Discovery" tag` (Recommended, relies on step 4) / `The title contains a keyword` (ask which one).
4. "Also show these criteria in meeting summaries?" — `Yes` / `No, only in the view`. Explain the consequence: with the automatic tag, the summary can't be limited to discovery calls (automations can't see the tag), so the criteria would be added to the summary of **all** the team's external meetings. With a keyword, only discovery calls are targeted.

If "None", go to step 6.

### 5b. Approve the AI fields to extract (before creating anything)
Show the table of proposed fields:

| Field | Format | What it extracts |
|---|---|---|
| <Method> – <Criterion> (one per criterion) | Paragraph | What the prospect said about the criterion, with concrete details, or "Not covered" + question to ask |
| <Method> – Qualification | Select: Qualified / Needs digging / Not qualified | Verdict based on criteria coverage |

Ask: "Are these the right fields to extract?" — `Yes` (Recommended) / `Add a field` (e.g. next step, competitors mentioned, objections) / `Remove or rename a field`. Iterate until approved.

| Method | Criteria |
|---|---|
| BANT | Budget, Authority (decision-maker), Need, Timeline |
| SPICED | Situation, Pain, Impact, Critical Event, Decision |
| SPIN | Situation, Problem, Implication, Need-payoff (expected benefit) |
| CHAMP | Challenges, Authority, Money, Prioritization |

### 5c. Actions
1. Check `list_recording_fields`; reuse existing fields.
2. For each approved criterion, `create_recording_field`: title `<Method> – <Criterion>`, `outputType: "Paragraph"`, prompt like:
   > "From the transcript of this discovery call, summarize what the prospect said about **<criterion>** (<one-sentence definition>). Include concrete details: numbers, dates, names, tools. If the topic wasn't covered, write "Not covered" and suggest a question to ask on the next call."
3. Summary field `<Method> – Qualification`, `outputType: "Select"`, options `Qualified` (green), `Needs digging` (yellow), `Not qualified` (red), with a prompt based on criteria coverage.
4. Fields added by the user, in the approved format.
5. `create_recording_view`:
   - `name`: "Discovery calls – <Method>", `visibility: "Public"`
   - `filters`: `userGroupIn` = chosen teams, `recordingTypeIn: ["Meeting"]`, then either the `insights` filter on Meeting type = "Discovery", or `title: { "contains": "<keyword>" }`
   - `columns`: Default `RecordingTitle`, `RecordingDate`, `RecordingOwner`, `DealCompany`, `AiSection` Meeting type, then one `AiSection` column per approved field (`fieldId`, `title`, `hasAutogen: true`, `isConfigured: true`)
   - `sort`: `[{ "field": "CreatedAt", "order": "Desc" }]`
6. If "Yes" to question 4:
   - With a keyword: a dedicated automation "<Team> – discovery calls" per team, with the same filters and actions as the team rule **plus** a `TextContains` filter on the keyword and `updateOverview: { "sectionIds": [<fieldIds>] }`. Created after the team rule, it goes above it.
   - With the automatic tag: add `updateOverview` to the team rule via `update_admin_automation` (full replace: send the whole configuration back).

Values are generated on new meetings from now on. Existing meetings are not done automatically, but can be backfilled with `generate_recording_field` (by `viewId`, `mode: "FillMissing"`, always `estimateOnly: true` first to show the credit cost) — offer it and agree on the history window.

---

## Step 6 — Deal scoring (deal view)

Skip this step if the user has no CRM (step 0b).

This step creates a standard scoring view on all open deals of the chosen teams.

> **Go further → claap-coaching-scoring** when the user has an in-house deal methodology, several sales motions or pipelines that need different grids, wants the grid to apply only from a given stage, or wants it tested on a sample of deals before generating on the whole pipeline.

### 6a. Questions
1. "Do you use a method to score your deals?" — `MEDDIC` / `MEDDPICC` / `SPICED` / `None` (via "Other": BANT, in-house method). If the answer is an in-house method, offer claap-coaching-scoring.
2. (multiSelect) "For which teams?" — often Sales (+ Account Management).
3. "Which score format?" — `Score out of 5` (Recommended) / `Score out of 100`.

If "None", go to step 7.

| Method | Criteria |
|---|---|
| MEDDIC | Metrics, Economic Buyer, Decision Criteria, Decision Process, Identify Pain, Champion |
| MEDDPICC | MEDDIC + Paper Process, Competition |
| SPICED | Situation, Pain, Impact, Critical Event, Decision |

### 6b. Approve the AI fields to extract (before creating anything)

| Field | Format | What it extracts |
|---|---|---|
| <Method> – <Criterion> (one per criterion) | Paragraph | What is established, with the source (date of the meeting or email), or "Not identified" + action |
| Score <Method> | Score out of 5 or 100 | Deal strength based on established criteria and quality of evidence |
| <Method> – Missing criteria | List | Criteria not established and the next action for each |

Ask: "Are these the right fields to extract?" — `Yes` (Recommended) / `Add a field` (e.g. next step, risks, likely close date) / `Remove or rename a field`. Iterate until approved.

### 6c. Actions
1. Check `list_deal_fields`; reuse what exists.
2. For each approved criterion, `create_deal_field`: title `<Method> – <Criterion>`, `outputType: "Paragraph"`, prompt:
   > "Based on all the deal's activity (meetings and emails), state what is established for **<criterion>** (<definition>). Be factual and cite the source (date of the meeting or email). If nothing is established, write "Not identified" and give the action to close the gap."
3. Score field: `Score <Method>`, `outputType: "Rating"` (`ratingScale: 5`) or `"Numeric"` for /100, prompt: score the deal on the number of solidly established criteria and the quality of evidence, with an explicit scale.
4. Field `<Method> – Missing criteria`, `outputType: "List"`.
5. Fields added by the user, in the approved format.
6. `create_deal_view`:
   - `name`: "Scoring <Method>", `visibility: "Public"`
   - `filters`: `statusIn: ["Open"]`, `userGroupIn` = chosen teams
   - `columns`: Default `Title`, `Company`, `OwnerName`, `Stage`, `Amount`, `AiStatus`, then `AiSection` Score, each criterion, Missing criteria, added fields
   - `sort`: `[{ "field": "Insight", "insight": { "fieldId": "<score>" }, "order": "Asc" }]` (weakest deals at the top)

---

## Step 7 — CRM filling

Skip this step if the CRM isn't connected to Claap (step 0b).

Claap can write the values of its AI fields into CRM properties. Start from the properties the team actually uses rather than guessing.

This step is a quick mapping of the fields created in steps 5 and 6 (plus a few obvious properties) to existing CRM properties.

> **Go further → claap-crm-enrichment** when the user wants to fill many properties, needs meeting-level fields writing to Meeting/Call/Contact records, has picklists with strict values, wants different scopes per pipeline or stage, or wants the output format validated and tested on real records. Its stage 3 also covers the pipeline and stage filter formats, which a deal view silently ignores when they are wrong.

### 7a. List the properties
- **If a HubSpot connector is available** (seen in step 0a): load the HubSpot tools and fetch the Deal object properties (`search_properties` or `get_properties`, object `deals`). Keep the editable properties relevant to sales (ignore system, calculated or read-only properties). Present them by group, with their label and type.
- **Otherwise**: ask in plain text which deal properties to fill (internal name of each property), and mention that connecting HubSpot to this agent lets you suggest them automatically.

### 7b. Choose and map
1. a multiple-choice question (several answers allowed, 4 options max per question, several questions if needed): "Which properties should Claap fill?" Highlight the ones matching fields already created (method criteria, score, next step, competitors).
2. For each chosen property, propose the mapping:

| CRM property | CRM type | Claap field | New field? | Mode |
|---|---|---|---|---|

   - If an existing deal field matches, reuse it.
   - Otherwise, propose a new deal field whose format matches the property type (text → Paragraph, dropdown → Select with the same values, number → Numeric, date → Date, checkbox → Checkbox) and have its prompt approved.
   - Mode: `Never overwrite an existing value` → `AppendOrUpdateIfEmpty` (Recommended) / `Always overwrite` → `AlwaysOverwrite`.
3. "Shall I create it?"

### 7c. Actions
- Existing field → `update_deal_field` with `crmField: { "entity": "Deal", "name": "<internal name>", "syncMode": "<mode>" }` (check in the tool description whether the update is a full replace, and send the whole definition back if so).
- New field → `create_deal_field` with `crmField`, then add it as a column in the scoring view (`update_deal_view`) so it gets generated.
- Properties of other objects (Meeting, Call, Contact, Company) go through meeting fields (`create_recording_field` / `update_recording_field` with the matching `crmField.entity`).

Claap validates the mapping against the CRM: if a property is rejected (unknown name, incompatible type), flag it and offer to pick another one.

---

## Step 8 — Users and teams

Remind the user that team automations only apply to people attached to a group: this is the step that switches them on.

1. Show the numbered list of current users (`list_users`: name, email, role) and pending invites (`list_invites`).
2. Ask in plain text for the split, for example: "Sales: 1, 4, 7 — CS: 2, 3", and the emails of people to invite per team.
3. Ask, as a closed question, the role for new invitees: `Member` (Recommended) / `Admin`, and whether to add a message to the invitation.
4. Recap, then:
   - existing users → `update_user_group` (`addUserIds`, 50 max per call)
   - new people → `invite_users` (`emails`, `role`, `userGroupIds: [<team>]`, `message`), one call per team
5. Report the result per email (invited, added, already a member, failed + reason). Offer `resend_invite` for invites pending for a long time.

---

## Step 9 — Final recap

A single table:

| Team | Members | Folder | Recording | Sharing | Enforced |
|---|---|---|---|---|---|

Then one line each: the default rule, the tagging view, the discovery view, the scoring view and the CRM properties being filled.

If needs came up that go beyond the quick start (in-house method, coaching of the reps, several motions, more CRM properties), list them in one line each with the skill that handles them: claap-coaching-scoring or claap-crm-enrichment.

End with a single useful next step (e.g. check that every member has connected their calendar so auto-recording works, or run claap-coaching-scoring once a few weeks of calls are recorded so the grid can be calibrated on real data).

---

## Common errors

- **Permission denied**: the user isn't an admin. Stop writing and explain.
- **`autoRecord` + `FolderIs`**: rejected combination, use a team or meeting-type filter.
- **Restricted folder**: unusable as a `FolderIs` filter; suggest `CanView`.
- **AI tag in an automation**: impossible, automations don't filter on AI fields. Use a title keyword or apply the action to the whole team rule.
- **Empty deal view**: no CRM connected, or no open deals for the filtered teams.
- **CRM mapping rejected**: unknown property, read-only, or type incompatible with the field format.
- **`update_admin_automation` / `update_*`**: full replace, always send back the whole configuration read via `list_*`.
- **Partial failure**: continue the other creations, list what failed at the end and offer to retry.