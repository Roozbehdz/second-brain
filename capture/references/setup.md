# Capture setup reference (Roozbeh, Baly)

## Accounts
- **Todoist:** Pro account roozbeh.dadashzadeh@gmail.com. Check it with `user-info`.
- **Microsoft 365 / Teams:** roozbeh.dadashzadeh@baly.iq. Read-only: never send.
- **Wispr Flow:** primary meeting recorder since 11 Nov 2026. Authenticated as "Roozbeh Dadashzadeh"; transcripts available.
- **Granola:** roozbeh.dadashzadeh@baly.iq, Free plan (no transcripts). Fallback only.
- **Google Drive:** roozbeh.dadashzadeh@baly.iq.

## Drive: "Baly Brain – Decisions & Figures" (1ejryg56yGK1EAE0ZhHqzAmuDo4XZUkWW)
| Workstream | parentId |
|---|---|
| Marketplace | 1EYX4hwJ_xhLE5XIg-iWV-kx2gEKmMVd1 |
| Marketing Revenue | 1vW3YanfNaSWso3UvFJCTO8W7b9--d6u5 |
| Conversion – Cancellations & Refunds | 1iRU9WgtK6qIYgWtXnc-BOeBs1BTMMgAE |
| Fraud | 16xGwDYAomcmdhhYVj7UQlHyJ4syFUSGH |
| Other | 1O3wt93tMeeCLtt6COO9DWJLqIdgrV_1- |

## Todoist projects and sections
Capture writes only to the Inbox. These IDs are for workstream guesses and for /organize.

| Project | ID | Sections |
|---|---|---|
| Inbox | 6Crg5QHXF9R4fFm2 | |
| Marketplace | 6gmhWpvC7VVmVV5p | Bad-prep 6hjg5VxRhQ5M24Vp · ETA 6h5H3g4mF2c2GGrp · Team & Hiring 6hjxFHgJX84rR5fG · CPO 6hxg5QvXq53cVFVG · Batching 6hxhMfxfgHmcgcgG |
| Marketing Revenue | 6gmhWqmfV785R2pf | Ad revenue 6hfff35q3j3qV33f · Leakage/keep advertisers 6hxg63RRHhRH3gWf · New ad inventory/GoWit 6hfff35VHvjX8Jq7 |
| Cancellations & Refunds | 6hm5hXm3WJ4Vj9xP | Cancellation analysis 6hxg5Qrm3xXX2P7P · CC calls 6hxg63QVW723PrXP · Door refusals 6hxg8rjV5jQP7r6w · Looks-good page 6hxgCMGjXpQp2JVw |
| Conversion | 6hm5hXm9FH639hJg | Conversion and sorting 6hxg5WWH6XpW8cw8 |
| Fraud | 6hxfcGVRXCGG6HFW | Door-refusal and biker fraud 6hxg63QWgvFfm4G4 · Fraud engine and processes 6j8CPCxq2vJ4x74W (epic from 9 Dec, replaces the refund-fix plan) |
| Yad (personal) | 6hxh5Wp7vj3MvxJW | |
| Admin | 6j2qCG9w7jQjj5g4 | |

Labels: `deep`, `quick`, `meeting`, `waiting`, and `captured` (new captures).

"Yad Daily Tasks" is a shared workspace project. Never read it for updates, write to it, or move tasks out of it: a move returns 403.

## Teams
- **Always skip:** the sender "Baly food" (the report bot) and any chat whose topic ends with "Food Business Reports".
- **Read in full:**
  - 1:1 chats
  - Cancellation Deep-dive / Cancellation Alignments
  - VMS Enahncements
  - Marketplace Alignments
  - Vendor Payment Migration
  - MoM / meeting-minutes posts in Food All-Hands
- **Big groups, filtered:** Food All-Hands, Iraq Food Product Core, Iraq Box Product Core, Demand/Supply Central Committee, CPC Academy, Food Research POCs, Business & Product design, and any other group. Take a message only if it mentions Roozbeh, he wrote in the thread, or it matches one of these topics:
  - **Delivery and dispatch:** waterfall, batching, batch, sorting, prep time, dispatch, UTR, CPO, DT, ETA, base fare, biker pricing
  - **Ads and growth:** personalization, GoWit, ads, CPC, NCR, ad revenue, banner, carousel, campaign
  - **Cancellations:** cancellation, refund, compensation, refusal, confirmation call, suspend
  - **Fraud:** fraud, abuse, UDID, Shield
  - **Hiring:** #2 hire / deputy
- **Role:** Second Brain only captures, organizes and plans. It never does the task work itself (no editing shared sheets, docs or data, no analysis). It routes work to the right chat or to Roozbeh (24 Nov).
- **Claude chats on tasks:** when replying to Roozbeh in the Second Brain chat, put a link to the related Claude chat next to each task you mention (https://claude.ai/code/<session id>). Do NOT add link comments to Todoist tasks (removed 24 Nov at his request).
- **Dates freeze (25 Nov, until further notice):** only the two Thursday Strategy tasks and their five input tasks carry dates. Do not add due dates to any other task when organizing; keep priorities.
- **Sessions:** never create chats nested under the Second Brain session (create_session from here nests them). Ask Roozbeh to open a new top-level chat, or ask the relevant parent session to create it (23 Nov).
- **Not his:** Baly Loyalty / loyalty, Dawm, BO topics (but the BO-ready pop-up IS his since 24 Nov), biker-bot AI calls, the online-payment voucher flow, vendor photography / photo agencies (23 Nov).

## Known connector behaviour
- **Teams:**
  - Sender search works with an email, not reliably with a display name.
  - Keyword and OR queries don't filter.
  - Reactions are visible but anonymous.
- **Todoist:**
  - A move takes exactly one of projectId, sectionId or parentId.
  - A duration can't be cleared through the connector, so never set one.
  - HTTP 429 or Bad Gateway: wait, then retry with a smaller batch.
- **Wispr Flow:** the connector may connect late. Load its tools with ToolSearch before you decide it's unavailable.

## Relation to the hourly scheduled capture
- The scheduled task "GTD Capture + task update – hourly" (09:00–20:00 Baghdad time) runs these same steps silently.
- /capture is the on-demand version. It only captures and updates; /organize runs separately, or with `/capture organize`. The keys used for dedupe are shared, so running both never duplicates a task.
- If you change a rule here, tell Roozbeh the hourly task's prompt should get the same change.
- **Meetings / calendar:** always create meetings in the Google Calendar of roozbeh.dadashzadeh@baly.iq (Google Meet link, attendees invited). The Microsoft 365 connector has read-only calendar access, so never use Outlook to create events (1 Dec).
- **Focus week (from 1 Dec, until Roozbeh says otherwise):** only the parent task "Refund-fix plan for Thursday's budgeting session (Martin)" and its subtasks carry dates. Everything else stays undated (priorities kept). Do not add dates to other tasks when organizing.
