---
name: claap-usage-audit
description: Audits how a user (and their agents) call Claap through Claude, to find Claap MCP calls that waste tokens and recurring requests worth automating. Use for "audit my Claap usage", "/claap-usage-audit", "how do I use Claap in Claude", "which agents over-consume on Claap", "what could I automate with Claap".
---

# Claap usage audit (per user)

Audit how the current user's Claude sessions call the Claap MCP, then return:
1. the calls and agents that **over-consume tokens** when the information already exists in Claap in a cheaper, structured form;
2. the **recurring requests** that could be fully automated by an agent, a Claap admin automation or an AI field + view.

Scope: one user, their own Claude history. Read-only everywhere: never create, edit or delete anything in Claap, and never change a scheduled task. Answer in the user's language.

## 1. Collect

- **Past sessions that used Claap.** Use the past-chats tools (recent_chats for the last 30 days, then conversation_search with queries such as "Claap", "recording", "transcript", "deal view", "get_recordings"). Open each relevant chat with read_conversation and page through it (next_page_token) until every Claap tool call is collected. Past-chat results show tool calls as `<tool name="mcp__Claap__...">` blocks with their parameters.
- **Scheduled agents.** If scheduled-task tools are available (list_triggers or equivalent), list the user's scheduled tasks and keep those whose prompt mentions Claap. Their prompt is what runs on every firing.
- **The workspace's structured data.** With the Claap MCP: list_workspaces, then for the main workspace list_recording_fields, list_deal_fields, list_company_fields, list_recording_views, list_deal_views, list_admin_automations. This is what already exists and could replace raw reads.

If the past-chats tools are not available, say so in one line and ask the user to turn on "Search and reference past chats" in Settings; still audit scheduled tasks.

Build one row per Claap tool call: chat or task, date, tool, key parameters (workspaceId, filters, viewId, recordingId, query, limit), position in the session. Count calls per session.

## 2. Detect over-consumption

Flag each case with its evidence (chat link, date, tool, parameters):
- **Transcript loops**: several `get_recording_transcript` (or `get_recording` used to read content) in one session, or the same recordingId read in several sessions. Check whether an existing AI field already holds what was being extracted (next steps, competitors, objections, budget, scores…). If yes, the fix is "query the view / field instead"; if no, propose the AI field to create (name, type, one-line prompt).
- **Wide semantic search**: `search_recording_transcripts` with type semantic paged many times or with very large limits, where a structured filter (deal, company, date, field value via a view) would answer.
- **Big listings read in full**: `get_recordings` / `list_deals` with high limits followed by many single reads, instead of one view with the right columns.
- **Long sessions**: sessions with more than ~20 Claap calls; list the chain and the step that should have been structured.
- **Scheduled agents re-reading raw data** on every run (transcripts, full listings) when a view or field would make each run cheap.

Claap only sees its own calls and Claude does not report token counts here, so estimate cost with a simple proxy and state that it is an estimate: transcript read = high, semantic search page = medium, listing = medium, field/view query = low. Rank by cost class × number of occurrences.

## 3. Detect recurring requests

Group calls by intent (same tool + similar filters / same question) and keep the groups that repeat on a rhythm (every Monday, after every demo, each morning) or 3+ times in 30 days. For each, propose the cheapest automation:
- **AI field + view** if the need is a recurring extraction from calls;
- **Claap admin automation** if it is a recurring action Claap can do itself (send summary, fill CRM, share to Slack);
- **Scheduled Claude task** if it combines Claap with other tools: give the ready-to-paste task prompt, already rewritten to use views/fields instead of raw transcripts, and the schedule.

## 4. Report

Deliver a short report (an artifact or doc if available, otherwise the reply) with:
1. **Headline**: number of sessions and Claap calls audited, period, top 3 savings.
2. **Over-consumption table**: pattern, where (links), estimated cost class, frequency, fix.
3. **Automation opportunities**: recurring request, rhythm, proposed automation, ready-to-paste prompt or field spec.
4. **What already exists in the workspace and is under-used** (fields, views, automations never queried).
5. **Limits**: one user only, estimates rather than exact token counts, chats older than the window not covered.

End with the 3 actions to do first, each concrete enough to apply in under 10 minutes.
