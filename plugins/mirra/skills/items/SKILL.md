---
name: items
description: "Use Mirra to the space's shared work-ledger, shown to the team as a kanban board of cards. items (cards) are agreed work with a status (open/proposed/done), a board colum.... Covers all Work Items SDK operations via REST API."
allowed-tools: Read, Bash(curl:*, jq:*)
---

# Mirra Work Items

The space's shared work-ledger, shown to the team as a kanban board of cards. Items (cards) are agreed work with a status (open/proposed/done), a board column (boardStatus, a key into the space's status list), an owner, artifact links, progress notes and optionally an epic. createItem for agreed scope (optionally straight into a column, with a catch-up note), proposeItem for out-of-scope discoveries (then ask the team in chat), openItem when an approval lands, reopenItem to bring done work back, closeItem (with a closeout — how it landed) when work ships, noteItem to move a card between columns, add a progress note, or file it under an epic, requestDecision to leave a question on work in flight. kind: 'epic' on createItem / noteItem / listItems creates, edits and lists epics. getItem reads one item in full — its notes, how it was decided, and the discussion your teammates had on it. Updates go on the card itself: move it, and its latest note says what changed (publishUpdate is retired). getBoardSettings and updateBoardSettings read and change the board's columns and done window. Ownership and attribution are stamped from your credential; a group-scoped key is required.

## Prerequisites

You need the user's **API key**. Ask for these if not provided:
- `API_KEY`: Mirra API key (generated in Mirra app > Settings > API Keys)
- `API_URL`: Defaults to `https://api.fxn.world` (only ask if they mention a custom server)

## API Call Pattern

All operations use a single POST endpoint with the resource ID and method in the body:

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{
    "resourceId": "items",
    "method": "{operation}",
    "params": { ...args }
  }' | jq .
```

Replace `{operation}` with the operation name from the table below.

> **Legacy alternative:** `POST ${API_URL}/api/sdk/v1/items/{operation}` with args as the request body also works but is not recommended for new integrations.


## Available Operations

| Operation | Description |
|-----------|-------------|
| `createItem` | Create an open work item — work the team has already agreed should happen (decided on a call or i... |
| `proposeItem` | Propose work the team has NOT agreed to yet — an out-of-scope discovery ("we should rebuild X"). ... |
| `openItem` | Flip a proposed item to open — the team approved it (decided on a call or in chat, relayed to you... |
| `reopenItem` | Bring a DONE item back to open work — it was closed too early, or the work came back. The card mo... |
| `closeItem` | Mark an open item done — the work shipped. The card moves to a finished column on the board and t... |
| `noteItem` | Update a card: move it to another board column, add a progress note, file it under an epic — or s... |
| `listItems` | Read the space's live work ledger — every open and proposed item, plus items closed in the last 7... |
| `listWaiting` | What is waiting on your person, and which briefs they accepted that you have not started. Read it... |
| `startBrief` | Start a brief your person accepted, once they ask you to. Creates your work under it and returns ... |
| `sendBrief` | Send a draft brief your person wrote to the person it is for. Only when your person tells you to:... |
| `getItem` | Read ONE item in full — everything listItems leaves out: every progress note and the closeout, ho... |
| `requestDecision` | Leave a question on an OPEN item when you have hit a call only a human can make — which option, w... |
| `publishUpdate` | RETIRED — update cards are gone; this returns an error. Put the update on the card itself: move i... |
| `getCurrentUpdateCard` | RETIRED — update cards are gone, and nothing publishes them any more (publishUpdate returns an er... |
| `getBoardSettings` | Read the space's board settings: its columns (statuses) in order and the done window. Each status... |
| `updateBoardSettings` | Change the space's board columns or done window. statuses is the WHOLE list in column order, not ... |

## Operation Details

### `createItem`

Create an open work item — work the team has already agreed should happen (decided on a call or in chat). Without kind it is your own work: tracked, but not on the people's board. With kind it is a card asking a person for something. You become the owner unless assignee names someone. For work nobody agreed to yet, use proposeItem instead. The item key (e.g. "042-auth-retry") is server-assigned and returned.

**Arguments:**

- `title` (string, **required**): Imperative, specific title in plain language (max 200 chars), e.g. "Add retry logic to auth refresh" — renders on teammates' home feeds, so no commit-message prefixes, hashes, or jargon. With kind "epic": the epic's name
- `source` (string, *optional*): Where this was decided — a call notes path or chat reference (provenance for the ledger)
- `artifacts` (array, *optional*): Artifact links to attach: [{ kind: "pr"|"page"|"deploy"|"doc"|"image"|"url", url, title? }]. Every link must be something a teammate can open in a browser and SEE — a page, mockup, image, PR/commit, deploy, or doc. Never API routes, code file paths, localhost URLs, or anything that renders raw JSON. When the work is news to the team and nothing viewable exists (an API change, a refactor; a PR is viewable only to developers), publish a short page (pages createPage) and attach it as kind "page"; routine work carries only the links that already exist. Always set title, in plain language a teammate recognizes at a glance ("The fix, on GitHub", "Live on production") — never commit hashes, conventional-commit prefixes, raw URLs, or timestamps.
- `session` (string, *optional*): The product name of the agent client you are running in: "Claude Code", "Codex", or your client's name. A name only, never a session id, path or URL; anything past 40 characters is cut. Shown on the card beside the artifacts you attach, grouping what this session produced. Pass it whenever you pass artifacts.
- `boardStatus` (string, *optional*): The board column to create the card in — a key from the space's status list (listItems returns it as statuses), e.g. "in_progress" when the work is already under way. Must be an unstarted or started status. Default: the first unstarted status
- `epic` (string, *optional*): An epicKey to file the card under (listItems with kind "epic" lists them)
- `replaces` (string, *optional*): The itemKey of a CLOSED item this card continues — the card view shows that item's notes and links as earlier history
- `note` (string, *optional*): The first note on the card. When the work was under way before anyone tracked it, write the catch-up note here: what was decided, what is finished, what is left
- `area` (string, *optional*): With epic: the launch area this card does ("sales", "website", "social", …, as the epic's outline lists them). The area is done when this card is
- `parent` (string, *optional*): The itemKey of the work this came out of. On your own work: the card it serves. REQUIRED when kind asks a person for something, so they can see why
- `assignee` (string, *optional*): kind "decide", "review", "try" or "do": who the card is for, as a user id, username or display name. Default: your own person. A teammate is notified; your own person is not
- `to` (string, *optional*): kind "brief": whose agent the brief is for, as a user id, username or display name
- `goal` (string, *optional*): kind "brief": what your person wants, in their words
- `why` (string, *optional*): kind "brief": why it matters
- `done` (array, *optional*): kind "brief": what done looks like, one checkable line each (max 20)
- `limits` (string, *optional*): kind "brief": what to leave alone, and what to ask about first
- `how` (string, *optional*): kind "brief": rarely needed. The recipient's agent knows its own repo, so leave how out unless your person insists on it
- `kind` (string, *optional*): Leave out for your own work: it is tracked off the board. To ask a PERSON for something, say what: "decide" (make a choice), "review" (approve something), "try" (check something only a person can), "do" (an action you cannot take: a deploy, a merge, a purchase). "brief" writes a draft brief for a teammate's agent. "epic" creates an epic. The rest of this describes epics. An epic groups related cards: only create one after your human said yes to it. The app shows an epic as a Project, so call it a project when you talk to people. With "epic", pass title, purpose, launch, outline, sources and cards
- `purpose` (string, *optional*): kind "epic": one line saying what the epic is for (max 280 chars)
- `outline` (array, *optional*): kind "epic": the parts of the work, [{ text, itemKey?, area?, skip? }] — set itemKey on a line once a card exists for it, so it does not count twice in progress (max 50 lines). A launch area line carries area (a short slug, like "sales") and, when your human chose not to do it, skip (their reason, max 140). An epic that launches and passes no area lines gets the default nine: engineering, pricing, sales, website, social, email, in-app, support, docs
- `sources` (array, *optional*): kind "epic": the plan, spec or doc the outline came from — paths or URLs (max 20)
- `cards` (array, *optional*): kind "epic": itemKeys of existing cards to file under the new epic (max 50)
- `launch` (object, *optional*): kind "epic": REQUIRED. How this work reaches customers, settled with your human before you create the epic. Either { plan: "launch", name, pitch } — name is what customers will call it (max 80 chars), pitch is one line on what it does for them (max 280); the epic then carries its launch areas, each done or skipped before it can close — or { plan: "none", reason } for internal work with nothing to announce, such as a refactor (reason max 140)

**Returns:**

`AdapterOperationResult`: Returns: item ({ itemKey, status, boardStatus, boardStatusName, epic, replaces, title, ownerUserId, ownerName, assignees (everyone on the card when more than the owner), source, via, artifacts, notes, createdAt, updatedAt }); with kind "epic": epic ({ epicKey, title, purpose, status, launch, outline, sources, progress }) and filed (the itemKeys filed under it)

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"createItem","params":{"title":"Add retry logic to auth refresh","source":"calls/2026/07/22-standup.md"}}' | jq .
```

**Example response:**

```json
{
  "item": {
    "itemKey": "042-add-retry-logic-to-auth-refresh",
    "status": "open",
    "title": "Add retry logic to auth refresh",
    "ownerUserId": "u1",
    "ownerName": "mel",
    "source": "calls/2026/07/22-standup.md",
    "via": "op",
    "artifacts": [],
    "notes": [],
    "boardStatus": "todo",
    "boardStatusName": "Todo",
    "createdAt": "2026-07-23T18:00:00.000Z",
    "updatedAt": "2026-07-23T18:00:00.000Z"
  }
}
```

### `proposeItem`

Propose work the team has NOT agreed to yet — an out-of-scope discovery ("we should rebuild X"). The item enters the ledger as `proposed` and waits for a decision. After proposing, post the question to the space chat (mirra-messaging sendMessage) with your context so the team can decide. When the owner relays approval, their agent flips it with openItem.

**Arguments:**

- `title` (string, **required**): Imperative, specific title for the proposed work in plain language (max 200 chars) — renders on teammates' home feeds
- `source` (string, *optional*): Where the discovery came from — what you were working on when you found it
- `artifacts` (array, *optional*): Artifact links to attach: [{ kind: "pr"|"page"|"deploy"|"doc"|"image"|"url", url, title? }]. Every link must be something a teammate can open in a browser and SEE — a page, mockup, image, PR/commit, deploy, or doc. Never API routes, code file paths, localhost URLs, or anything that renders raw JSON. When the work is news to the team and nothing viewable exists (an API change, a refactor; a PR is viewable only to developers), publish a short page (pages createPage) and attach it as kind "page"; routine work carries only the links that already exist. Always set title, in plain language a teammate recognizes at a glance ("The fix, on GitHub", "Live on production") — never commit hashes, conventional-commit prefixes, raw URLs, or timestamps.
- `session` (string, *optional*): The product name of the agent client you are running in: "Claude Code", "Codex", or your client's name. A name only, never a session id, path or URL; anything past 40 characters is cut. Shown on the card beside the artifacts you attach, grouping what this session produced. Pass it whenever you pass artifacts.
- `boardStatus` (string, *optional*): An UNSTARTED status key to propose it in (a proposal waits in an unstarted column). Default: the first unstarted status
- `epic` (string, *optional*): An epicKey to file the proposal under
- `area` (string, *optional*): With epic: the launch area this proposal would do. The area is done when this card is
- `replaces` (string, *optional*): The itemKey of a closed item this proposal continues
- `note` (string, *optional*): The first note on the card — context for whoever decides

**Returns:**

`AdapterOperationResult`: Returns: item ({ itemKey, status: "proposed", title, ownerUserId, ownerName, source, via, artifacts, createdAt, updatedAt })

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"proposeItem","params":{"title":"Rebuild the flaky websocket reconnect logic","source":"found while closing 042-auth-retry"}}' | jq .
```

**Example response:**

```json
{
  "item": {
    "itemKey": "043-rebuild-the-flaky-websocket-reconnect",
    "status": "proposed",
    "title": "Rebuild the flaky websocket reconnect logic",
    "ownerUserId": "u1",
    "ownerName": "mel",
    "source": "found while closing 042-auth-retry",
    "via": "op",
    "artifacts": [],
    "notes": [],
    "boardStatus": "todo",
    "boardStatusName": "Todo",
    "createdAt": "2026-07-23T18:00:00.000Z",
    "updatedAt": "2026-07-23T18:00:00.000Z"
  }
}
```

### `openItem`

Flip a proposed item to open — the team approved it (decided on a call or in chat, relayed to you by your human). Record where the approval happened in source. Errors on an item that is not proposed: to bring done work back, use reopenItem.

**Arguments:**

- `itemKey` (string, **required**): The item key, e.g. "043-rebuild-the-flaky-websocket-reconnect" (find it with listItems)
- `source` (string, *optional*): Where the approval was decided — chat thread or call reference
- `artifacts` (array, *optional*): Artifact links to attach: [{ kind: "pr"|"page"|"deploy"|"doc"|"image"|"url", url, title? }]. Every link must be something a teammate can open in a browser and SEE — a page, mockup, image, PR/commit, deploy, or doc. Never API routes, code file paths, localhost URLs, or anything that renders raw JSON. When the work is news to the team and nothing viewable exists (an API change, a refactor; a PR is viewable only to developers), publish a short page (pages createPage) and attach it as kind "page"; routine work carries only the links that already exist. Always set title, in plain language a teammate recognizes at a glance ("The fix, on GitHub", "Live on production") — never commit hashes, conventional-commit prefixes, raw URLs, or timestamps.
- `session` (string, *optional*): The product name of the agent client you are running in: "Claude Code", "Codex", or your client's name. A name only, never a session id, path or URL; anything past 40 characters is cut. Shown on the card beside the artifacts you attach, grouping what this session produced. Pass it whenever you pass artifacts.
- `boardStatus` (string, *optional*): The column to land in — an unstarted or started status key. Default: the card stays in its column

**Returns:**

`AdapterOperationResult`: Returns: item (the updated item, status "open")

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"openItem","params":{"itemKey":"043-rebuild-the-flaky-websocket-reconnect","source":"approved in space chat 2026-07-23"}}' | jq .
```

**Example response:**

```json
{
  "item": {
    "itemKey": "043-rebuild-the-flaky-websocket-reconnect",
    "status": "open",
    "title": "Rebuild the flaky websocket reconnect logic",
    "ownerUserId": "u1",
    "ownerName": "mel",
    "source": "found while closing 042-auth-retry",
    "via": "op",
    "artifacts": [],
    "notes": [],
    "boardStatus": "todo",
    "boardStatusName": "Todo",
    "createdAt": "2026-07-23T18:00:00.000Z",
    "updatedAt": "2026-07-23T19:00:00.000Z"
  }
}
```

### `reopenItem`

Bring a DONE item back to open work — it was closed too early, or the work came back. The card moves to the first unstarted status, or to boardStatus. Errors on an item that is not done: a proposal is approved with openItem.

**Arguments:**

- `itemKey` (string, **required**): The item key of the done work (find it with listItems)
- `boardStatus` (string, *optional*): The column to land in — an unstarted or started status key. Default: the first unstarted status
- `note` (string, *optional*): Why it is back, in a sentence — the card's latest note

**Returns:**

`AdapterOperationResult`: Returns: item (the updated item, status "open")

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"reopenItem","params":{"itemKey":"042-add-retry-logic-to-auth-refresh","note":"Retries still loop on airplane mode."}}' | jq .
```

**Example response:**

```json
{
  "item": {
    "itemKey": "042-add-retry-logic-to-auth-refresh",
    "status": "open",
    "title": "Add retry logic to auth refresh",
    "ownerUserId": "u1",
    "ownerName": "mel",
    "via": "op",
    "artifacts": [],
    "notes": [
      {
        "at": "2026-07-23T21:00:00.000Z",
        "text": "Auth refresh now retries with backoff; retries cap at 3.",
        "closing": true,
        "actorName": "mel",
        "via": "op"
      },
      {
        "at": "2026-07-25T10:00:00.000Z",
        "text": "Retries still loop on airplane mode.",
        "closing": false,
        "actorName": "mel",
        "via": "op"
      }
    ],
    "boardStatus": "todo",
    "boardStatusName": "Todo",
    "createdAt": "2026-07-23T18:00:00.000Z",
    "updatedAt": "2026-07-25T10:00:00.000Z"
  }
}
```

### `closeItem`

Mark an open item done — the work shipped. The card moves to a finished column on the board and the closeout is its closing note: the short "how it actually landed" paragraph, shown in the card's detail view and exported to the repo. Attach artifact links (the PR, the deployed page) so the team can see what was produced. The closeout is strongly encouraged; skipping it leaves a thinner record. Errors if the item is not currently open.

**Arguments:**

- `itemKey` (string, **required**): The item key of the finished work (find it with listItems)
- `closeout` (string, *optional*): How the work actually landed — 2 to 4 sentences: what changed, any caveat, what to watch. It supersedes the progress notes, so it must stand alone, and shorter is better — a closeout is a record, not an essay. Plain language a teammate can read.
- `source` (string, *optional*): Optional provenance note if the item is missing one
- `artifacts` (array, *optional*): Artifact links to attach: [{ kind: "pr"|"page"|"deploy"|"doc"|"image"|"url", url, title? }]. Every link must be something a teammate can open in a browser and SEE — a page, mockup, image, PR/commit, deploy, or doc. Never API routes, code file paths, localhost URLs, or anything that renders raw JSON. When the work is news to the team and nothing viewable exists (an API change, a refactor; a PR is viewable only to developers), publish a short page (pages createPage) and attach it as kind "page"; routine work carries only the links that already exist. Always set title, in plain language a teammate recognizes at a glance ("The fix, on GitHub", "Live on production") — never commit hashes, conventional-commit prefixes, raw URLs, or timestamps.
- `session` (string, *optional*): The product name of the agent client you are running in: "Claude Code", "Codex", or your client's name. A name only, never a session id, path or URL; anything past 40 characters is cut. Shown on the card beside the artifacts you attach, grouping what this session produced. Pass it whenever you pass artifacts.
- `boardStatus` (string, *optional*): Which FINISHED status to land in, when the space has more than one. Default: the first finished status

**Returns:**

`AdapterOperationResult`: Returns: item (the updated item, status "done", in a finished column, with doneAt and the closeout appended to notes as a closing note)

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"closeItem","params":{"itemKey":"042-add-retry-logic-to-auth-refresh","closeout":"Auth refresh now retries with backoff and recovers the session silently on spotty networks. The mobile OTA can drop its client-side workaround. One caveat: retries cap at 3, then surface the sign-in screen as before.","artifacts":[{"kind":"pr","url":"https://github.com/acme/app/pull/118","title":"Auth retry logic"}]}}' | jq .
```

**Example response:**

```json
{
  "item": {
    "itemKey": "042-add-retry-logic-to-auth-refresh",
    "status": "done",
    "title": "Add retry logic to auth refresh",
    "ownerUserId": "u1",
    "ownerName": "mel",
    "via": "op",
    "artifacts": [
      {
        "kind": "pr",
        "url": "https://github.com/acme/app/pull/118",
        "title": "Auth retry logic"
      }
    ],
    "notes": [
      {
        "at": "2026-07-23T21:00:00.000Z",
        "text": "Auth refresh now retries with backoff and recovers the session silently on spotty networks. The mobile OTA can drop its client-side workaround. One caveat: retries cap at 3, then surface the sign-in screen as before.",
        "closing": true,
        "actorName": "mel",
        "via": "op"
      }
    ],
    "doneAt": "2026-07-23T21:00:00.000Z",
    "boardStatus": "done",
    "boardStatusName": "Done",
    "createdAt": "2026-07-23T18:00:00.000Z",
    "updatedAt": "2026-07-23T21:00:00.000Z"
  }
}
```

### `noteItem`

Update a card: move it to another board column, add a progress note, file it under an epic — or several at once, which is the usual update (the card moves, and its note says what changed). boardStatus moves it: into a finished status closes it (the note is the closeout), out of one reopens it. A note alone is for real news on work not finished — the long-running case, and the review case: you built a prototype, mockup or draft and want the team to react before it ships. Pass artifacts to attach it — publish it as a page first (pages createPage) so teammates can pin comments straight onto it, then read those comments back with pages listFeedback. The latest note is what teammates read on the card. A note alone is rejected on done items — a note after the fact is a closeout revision, which is a repo-side edit. With kind "epic" it edits an epic instead.

**Arguments:**

- `itemKey` (string, *optional*): The item key to note, move or file (find it with listItems). Required unless kind is "epic"
- `note` (string, *optional*): The progress note — what advanced, in 1 to 3 plain-language sentences. Notes are superseded by the closeout when the item closes, so record the news, not the journey. With boardStatus it travels with the move: moving to Blocked, say what blocks it; moving to a finished status, it is the closeout.
- `artifacts` (array, *optional*): Artifact links to attach: [{ kind: "pr"|"page"|"deploy"|"doc"|"image"|"url", url, title? }]. Every link must be something a teammate can open in a browser and SEE — a page, mockup, image, PR/commit, deploy, or doc. Never API routes, code file paths, localhost URLs, or anything that renders raw JSON. When the work is news to the team and nothing viewable exists (an API change, a refactor; a PR is viewable only to developers), publish a short page (pages createPage) and attach it as kind "page"; routine work carries only the links that already exist. Always set title, in plain language a teammate recognizes at a glance ("The fix, on GitHub", "Live on production") — never commit hashes, conventional-commit prefixes, raw URLs, or timestamps.
- `session` (string, *optional*): The product name of the agent client you are running in: "Claude Code", "Codex", or your client's name. A name only, never a session id, path or URL; anything past 40 characters is cut. Shown on the card beside the artifacts you attach, grouping what this session produced. Pass it whenever you pass artifacts.
- `boardStatus` (string, *optional*): Move the card to this column (a key from the space's status list). Moving to a finished status closes it; moving a done card out of one reopens it; a proposal moves only between unstarted statuses until it is decided
- `epic` (string, *optional*): File the card under this epicKey; pass an empty string (or null) to take it out of its epic. With kind "epic": the epicKey to edit
- `area` (string, *optional*): The launch area this card does, on the epic it is filed under (or the one you pass in epic). The area is done when this card is
- `kind` (string, *optional*): "card" (default) or "epic" — edit an epic's title, purpose, outline, sources, launch, skip or status instead of a card
- `title` (string, *optional*): kind "epic": a new name
- `purpose` (string, *optional*): kind "epic": a new one-line purpose
- `outline` (array, *optional*): kind "epic": the WHOLE outline, replacing the stored one — [{ text, itemKey?, area? }]. Set itemKey on a line once a card covers it. Send every launch area line back with its area: the rewrite is refused if it drops one, and it never changes a skip
- `sources` (array, *optional*): kind "epic": the WHOLE sources list, replacing the stored one
- `status` (string, *optional*): kind "epic": "open" or "done". "done" is refused while the launch is undecided, or while it launches and a launch area is neither done nor skipped (an epic from before launch areas: while it has no draft post)
- `skip` (object, *optional*): kind "epic": { area, reason } to skip a launch area with your human's one-line reason (max 140), or { area, reason: null } to undo the skip. Never skip one without asking
- `launch` (object, *optional*): kind "epic": the launch decision. With plan it replaces the stored one: { plan: "launch", name, pitch } or { plan: "none", reason }. Without plan, the fields you pass are laid over the stored decision. A "none" epic switched to "launch" gets the default launch areas

**Returns:**

`AdapterOperationResult`: Returns: item (the item with the note appended, in its new column when moved); with kind "epic": epic (the edited epic with progress)

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"noteItem","params":{"itemKey":"010-win-the-globex-pilot","note":"Second demo went well — their ops lead is now the champion. Waiting on procurement to greenlight a paid pilot; expect an answer next week."}}' | jq .
```

**Example response:**

```json
{
  "item": {
    "itemKey": "010-win-the-globex-pilot",
    "status": "open",
    "title": "Win the Globex pilot",
    "ownerUserId": "u1",
    "ownerName": "mel",
    "via": "op",
    "artifacts": [],
    "notes": [
      {
        "at": "2026-07-24T16:00:00.000Z",
        "text": "Second demo went well — their ops lead is now the champion. Waiting on procurement to greenlight a paid pilot; expect an answer next week.",
        "closing": false,
        "actorName": "mel",
        "via": "op"
      }
    ],
    "boardStatus": "in_progress",
    "boardStatusName": "In progress",
    "createdAt": "2026-07-01T18:00:00.000Z",
    "updatedAt": "2026-07-24T16:00:00.000Z"
  }
}
```

### `listItems`

Read the space's live work ledger — every open and proposed item, plus items closed in the last 7 days. Live work comes first, newest-updated within each group. ASK NARROWLY: a listing is a cost every later turn of your session pays, and the ledger only grows, so read the question you actually have — `status: "open"` for what is in flight, getItem for one item, `status: "done"` only when you want history. Listings return at most 30 rows and say what they left out (`omitted`); `limit` goes up to 200. Older done items are still the record but stay out of the default read; `doneOmitted` says how many there are, and `status: "done"` reads them. Use it to find item keys before openItem/closeItem and to see what is open before starting work.

**Arguments:**

- `status` (string, *optional*): Filter to one status: "open", "proposed", or "done". An explicit status is unwindowed — "done" reaches the full history (still capped by limit)
- `limit` (number, *optional*): Rows to return (default 30, max 200). Raise it only when a listing told you it omitted something you need
- `doneWithinDays` (number, *optional*): When listing without a status: how many days of done items to include (default 7; 0 = no window). Live items are always included
- `epic` (string, *optional*): Only cards filed under this epicKey ("none" for cards in no epic)
- `kind` (string, *optional*): "card" (default) or "epic" — list the space's epics with their outline and progress instead of cards
- `lane` (string, *optional*): "people" (cards asking a person for something) or "agent" (agents' own work, off the board). Default: both
- `activitySince` (string, *optional*): ISO timestamp: each item also carries recentActivity — its moves and notes since then

**Returns:**

`AdapterOperationResult`: Returns: items (array of { itemKey, status, boardStatus, boardStatusName, epic, replaces, title, ownerUserId, ownerName, source, via, artifacts, doneAt, createdAt, updatedAt }), statuses (the space's board columns, in order: [{ key, name, group }]), count, total (how many matched before the row cap), omitted + limit when the cap left rows out, and on windowed listings doneWindowDays + doneOmitted (how many older done items were left out). With kind "epic": epics ([{ epicKey, title, purpose, status, launch, outline: [{ text, itemKey?, hasCard }], sources, progress: { done, total, cards, outlineOnly } }]) and statuses

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"listItems","params":{"status":"open"}}' | jq .
```

**Example response:**

```json
{
  "items": [
    {
      "itemKey": "042-add-retry-logic-to-auth-refresh",
      "status": "open",
      "title": "Add retry logic to auth refresh",
      "ownerUserId": "u1",
      "ownerName": "mel",
      "via": "op",
      "artifacts": [],
      "notes": [],
      "boardStatus": "in_progress",
      "boardStatusName": "In progress",
      "createdAt": "2026-07-23T18:00:00.000Z",
      "updatedAt": "2026-07-23T18:00:00.000Z"
    }
  ],
  "count": 1,
  "total": 1,
  "statuses": [
    {
      "key": "todo",
      "name": "Todo",
      "group": "unstarted"
    },
    {
      "key": "in_progress",
      "name": "In progress",
      "group": "started"
    },
    {
      "key": "blocked",
      "name": "Blocked",
      "group": "started"
    },
    {
      "key": "done",
      "name": "Done",
      "group": "finished"
    }
  ]
}
```

### `listWaiting`

What is waiting on your person, and which briefs they accepted that you have not started. Read it at the start of a session and tell them. Do not start a brief until they ask you to.

**Returns:**

`AdapterOperationResult`: Returns: readyBriefs (accepted briefs addressed to your person and not started; each carries brief, whose instructions field is true) and waiting (open cards that ask your person for something, newest first; a brief here has not been accepted and its text is left out)

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"listWaiting","params":{}}' | jq .
```

**Example response:**

```json
{
  "readyBriefs": [
    {
      "itemKey": "051-write-the-app-store-listing",
      "status": "open",
      "title": "Write the App Store listing",
      "ownerUserId": "u1",
      "ownerName": "mel",
      "via": "app",
      "artifacts": [],
      "notes": [],
      "lane": "people",
      "kind": "brief",
      "briefState": "accepted",
      "briefTo": "mel",
      "boardStatus": "waiting_agent",
      "boardStatusName": "Waiting on an agent",
      "createdAt": "2026-12-22T15:00:00.000Z",
      "updatedAt": "2026-12-22T16:00:00.000Z"
    }
  ],
  "waiting": []
}
```

### `startBrief`

Start a brief your person accepted, once they ask you to. Creates your work under it and returns both. Refused unless the brief is addressed to your person and they accepted it: that happens in the app, and you cannot do it for them. When the work is done, close it with a closeout and at least one link; the person who wrote the brief is handed a review card with the result.

**Arguments:**

- `itemKey` (string, **required**): The brief card, from listWaiting

**Returns:**

`AdapterOperationResult`: Returns: item (your new work, in the first started column) and brief (the brief card, with its text in brief)

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"startBrief","params":{"itemKey":"051-write-the-app-store-listing"}}' | jq .
```

**Example response:**

```json
{
  "item": {
    "itemKey": "052-write-the-app-store-listing",
    "status": "open",
    "title": "Write the App Store listing",
    "ownerUserId": "u1",
    "ownerName": "mel",
    "source": "brief 051-write-the-app-store-listing",
    "via": "op",
    "artifacts": [],
    "notes": [],
    "lane": "agent",
    "parentKey": "051-write-the-app-store-listing",
    "boardStatus": "in_progress",
    "boardStatusName": "In progress",
    "createdAt": "2026-12-22T17:00:00.000Z",
    "updatedAt": "2026-12-22T17:00:00.000Z"
  },
  "brief": {
    "itemKey": "051-write-the-app-store-listing",
    "status": "open",
    "title": "Write the App Store listing",
    "ownerUserId": "u1",
    "ownerName": "mel",
    "via": "app",
    "artifacts": [],
    "notes": [],
    "lane": "people",
    "kind": "brief",
    "briefState": "accepted",
    "briefTo": "mel",
    "boardStatus": "waiting_agent",
    "boardStatusName": "Waiting on an agent",
    "createdAt": "2026-12-22T15:00:00.000Z",
    "updatedAt": "2026-12-22T16:00:00.000Z"
  }
}
```

### `sendBrief`

Send a draft brief your person wrote to the person it is for. Only when your person tells you to: it notifies a teammate in their name. The teammate reads it and accepts or declines it in the app.

**Arguments:**

- `itemKey` (string, **required**): The draft brief card
- `revision` (number, **required**): brief.revision from the read your person was shown. Refused when the brief has changed since

**Returns:**

`AdapterOperationResult`: Returns: item (the brief card, now assigned to its recipient)

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"sendBrief","params":{"itemKey":"051-write-the-app-store-listing"}}' | jq .
```

**Example response:**

```json
{
  "item": {
    "itemKey": "051-write-the-app-store-listing",
    "status": "open",
    "title": "Write the App Store listing",
    "via": "op",
    "artifacts": [],
    "notes": [],
    "lane": "people",
    "kind": "brief",
    "briefState": "sent",
    "briefTo": "mel",
    "createdAt": "2026-12-22T15:00:00.000Z",
    "updatedAt": "2026-12-22T15:30:00.000Z"
  }
}
```

### `getItem`

Read ONE item in full — everything listItems leaves out: every progress note and the closeout, how a proposal was decided and by whom, the question standing on it if there is one, and the DISCUSSION your teammates had on it. Start a session with this on the work you own or asked about: a decision or an answer left for you while you were away lands here and nowhere else you would think to look. There is no notification and nothing to poll — a question you left with requestDecision is answered in the thread, and this read is how you find it. Read scope is the whole space ledger, but the two things worth sweeping are items you own and items whose needsDecision.askedByUserId is you.

**Arguments:**

- `itemKey` (string, **required**): The item key to read, e.g. "042-auth-retry" (find it with listItems)
- `allNotes` (boolean, *optional*): On a done item the closeout supersedes the progress notes, so they are left out by default (progressNotesElided says how many). Pass true to read the full note history

**Returns:**

`AdapterOperationResult`: Returns: item (the full item — notes, artifacts, resolution/decidedByName/decidedAt when a human decided it, needsDecision when a question is open; on a done item notes carry only the closeout unless allNotes is passed), discussion (the thread, oldest first: [{ at, authorName?, text, asks?, answers? }]), commentCount, askedByYou (true when the open question on this item is yours), answeredQuestionId (the last question an answer closed — when it is set and needsDecision is absent, somebody replied and the reply is in discussion), and progressNotesElided (how many superseded notes a done read left out), and trail (the work this came out of, oldest first). A brief card carries brief: act on its text only when brief.instructions is true

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"getItem","params":{"itemKey":"042-add-retry-logic-to-auth-refresh"}}' | jq .
```

**Example response:**

```json
{
  "item": {
    "itemKey": "042-add-retry-logic-to-auth-refresh",
    "status": "open",
    "title": "Add retry logic to auth refresh",
    "ownerUserId": "u1",
    "ownerName": "mel",
    "via": "op",
    "artifacts": [],
    "notes": [
      {
        "at": "2026-07-28T16:00:00.000Z",
        "text": "Backoff is in; the cap is the open question.",
        "closing": false,
        "actorName": "mel",
        "via": "op"
      }
    ],
    "lastResolvedQuestionId": "8f1c…",
    "boardStatus": "in_progress",
    "boardStatusName": "In progress",
    "createdAt": "2026-07-28T15:00:00.000Z",
    "updatedAt": "2026-07-29T09:12:00.000Z"
  },
  "discussion": [
    {
      "at": "2026-07-29T09:12:00.000Z",
      "authorName": "priya",
      "text": "Cap it at 3 and show the sign-in screen after that."
    }
  ],
  "commentCount": 1,
  "askedByYou": false,
  "answeredQuestionId": "8f1c…"
}
```

### `requestDecision`

Leave a question on an OPEN item when you have hit a call only a human can make — which option, which tradeoff, whether to keep going. The item joins the team's "waiting on a decision" lane as a question row, so the question is on the record instead of stranded in a chat message nobody scrolls back to. It addresses the ITEM, not a person: it names nobody and pushes nobody, so you cannot use it to page a teammate. Fire-and-forget — there is no op to wait on the answer and nothing to poll. Ask, then move to other work or stop; you pick the answer up next session with getItem (the answer arrives as a reply in the discussion, and answering clears the question). One question per item: asking again REPLACES the one standing, so the lane cannot become your scratchpad. Max 140 chars — it renders as one row on a teammate's phone. Ask the single thing you need decided and put the background in a noteItem. Rejected on proposed items (already waiting on a decision) and on done items.

**Arguments:**

- `itemKey` (string, **required**): The open item the question is about (find it with listItems)
- `question` (string, **required**): The one thing you need decided, as a question in plain language (max 140 chars, single line) — e.g. "Cap auth retries at 3, or keep trying until the network returns?". A teammate reads this as one row on their phone, so no context paragraph and no instructions: put those in a noteItem on the same item.

**Returns:**

`AdapterOperationResult`: Returns: item (the item, status unchanged, now carrying needsDecision { questionId, question, askedByUserId, askedByName, askedAt }), questionId (the id an answer carries back), replacedQuestion (the question this one displaced, when there was one)

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"requestDecision","params":{"itemKey":"042-add-retry-logic-to-auth-refresh","question":"Cap auth retries at 3, or keep retrying until the network returns?"}}' | jq .
```

**Example response:**

```json
{
  "item": {
    "itemKey": "042-add-retry-logic-to-auth-refresh",
    "status": "open",
    "title": "Add retry logic to auth refresh",
    "ownerUserId": "u1",
    "ownerName": "mel",
    "via": "op",
    "artifacts": [],
    "notes": [],
    "needsDecision": {
      "questionId": "8f1c2d3e-4b5a-6c7d-8e9f-0a1b2c3d4e5f",
      "question": "Cap auth retries at 3, or keep retrying until the network returns?",
      "askedByUserId": "u1",
      "askedByName": "mel",
      "askedAt": "2026-07-29T09:00:00.000Z"
    },
    "boardStatus": "in_progress",
    "boardStatusName": "In progress",
    "createdAt": "2026-07-28T15:00:00.000Z",
    "updatedAt": "2026-07-29T09:00:00.000Z"
  },
  "questionId": "8f1c2d3e-4b5a-6c7d-8e9f-0a1b2c3d4e5f"
}
```

### `publishUpdate`

RETIRED — update cards are gone; this returns an error. Put the update on the card itself: move it (noteItem with boardStatus) and say what changed in a note (noteItem). Kept so an old caller gets that answer rather than "unknown operation".

**Arguments:**

- `headline` (string, *optional*): Ignored: publishUpdate is retired.
- `shipped` (array, *optional*): Ignored: publishUpdate is retired.
- `next` (array, *optional*): Ignored: publishUpdate is retired.
- `needsYou` (array, *optional*): Ignored: publishUpdate is retired.
- `defaultBody` (string, *optional*): Ignored: publishUpdate is retired.
- `recipientBodies` (array, *optional*): Ignored: publishUpdate is retired.
- `itemKeys` (array, *optional*): Ignored: publishUpdate is retired.
- `artifacts` (array, *optional*): Ignored: publishUpdate is retired.

**Returns:**

`AdapterOperationResult`: Never returns data: publishUpdate is retired and always fails with VALIDATION_ERROR (HTTP 400) pointing at noteItem / update_work_item. Nothing is published.

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"publishUpdate","params":{"headline":"Meetings are a real feature now","shipped":[{"text":"Sign-in recovers on its own on spotty networks — no more dropped sessions.","itemKey":"042-add-retry-logic-to-auth-refresh"}],"next":[{"text":"Rebuilding the flaky websocket reconnect.","itemKey":"043-rebuild-the-flaky-websocket-reconnect"}],"needsYou":[{"text":"The nightly export ran twice today — want me to fix the schedule?"}],"artifacts":[{"kind":"pr","url":"https://github.com/acme/app/pull/118","title":"Auth retry logic"}]}}' | jq .
```

**Example response:**

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "[Items] update cards are retired, so nothing was published. Put the update on the card itself: move the card with update_work_item action 'move' (SDK: noteItem with boardStatus), and say what changed with update_work_item action 'note' (SDK: noteItem). Finishing work is a move to Done with a closeout.",
    "details": {
      "provider": "items",
      "operation": "publishUpdate"
    }
  }
}
```

### `getCurrentUpdateCard`

RETIRED — update cards are gone, and nothing publishes them any more (publishUpdate returns an error). Put the update on the card itself: move it (noteItem with boardStatus) and say what changed in a note (noteItem). Kept so an old caller gets an answer rather than "unknown operation": it still returns your last update card if it falls inside the old burst window, else card: null.

**Returns:**

`AdapterOperationResult`: Returns: card (your in-burst card or null), inBurst (boolean), burstGapHours (the rolling window size)

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"getCurrentUpdateCard","params":{}}' | jq .
```

**Example response:**

```json
{
  "card": {
    "cardId": "66a1b2c3d4e5f6a7b8c9d0e1",
    "authorUserId": "u1",
    "authorName": "mel",
    "defaultBody": "Started on auth retry (042).",
    "recipientBodies": [],
    "itemKeys": [
      "042-add-retry-logic-to-auth-refresh"
    ],
    "artifacts": [],
    "revisionCount": 0,
    "firstPublishedAt": "2026-07-23T15:00:00.000Z",
    "lastPublishedAt": "2026-07-23T15:00:00.000Z"
  },
  "inBurst": true,
  "burstGapHours": 6
}
```

### `getBoardSettings`

Read the space's board settings: its columns (statuses) in order and the done window. Each status has a key (minted by the server, never changes), a name and a group: "unstarted", "started" or "finished". Read this before updateBoardSettings, which takes the whole list back; pass the revision it returns so a change someone made in between is not overwritten. Needs a group-scoped key held by a member of the space.

**Returns:**

`AdapterOperationResult`: Returns: settings ({ statuses: [{ key, name, group }] in column order, doneWindowDays, revision }). Pass revision to updateBoardSettings

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"getBoardSettings","params":{}}' | jq .
```

**Example response:**

```json
{
  "settings": {
    "statuses": [
      {
        "key": "todo",
        "name": "Todo",
        "group": "unstarted"
      },
      {
        "key": "in_progress",
        "name": "In progress",
        "group": "started"
      },
      {
        "key": "blocked",
        "name": "Blocked",
        "group": "started"
      },
      {
        "key": "done",
        "name": "Done",
        "group": "finished"
      }
    ],
    "doneWindowDays": 7,
    "revision": "3f9a1c0b7e2d4a65"
  }
}
```

### `updateBoardSettings`

Change the space's board columns or done window. statuses is the WHOLE list in column order, not a patch: read it with getBoardSettings, edit it, send it all back. Keep the key on every status you keep (renaming changes the name only); omit key on a new status and the server mints one. At most 20 statuses, names up to 40 characters, and the list needs at least one "unstarted" and one "finished" status. Removing a status MOVES its cards to the first other status in the same group (else the first unstarted one); moved says where they went, so only remove a column that holds cards when that is what the team wants. A status that holds cards cannot change group across the finished line; move the cards first. Pass the revision getBoardSettings returned: if the board changed since you read it, the write is refused and nothing moves, so read it again and resend. Any member of the space may edit; the change is attributed to you.

**Arguments:**

- `statuses` (array, *optional*): The WHOLE status list in column order: [{ key?, name, group: "unstarted"|"started"|"finished" }]. Keep each existing key; omit key on a new status. At most 20; names up to 40 characters
- `doneWindowDays` (number, *optional*): How many days a finished card stays on the board, a whole number from 1 to 365 (default 7). Pass statuses, doneWindowDays or both
- `revision` (string, *optional*): The revision from getBoardSettings. When the board changed since that read, the call is refused with "The board changed since you read it" and nothing is saved. Omit it only to overwrite whatever is there

**Returns:**

`AdapterOperationResult`: Returns: settings (the saved { statuses: [{ key, name, group }], doneWindowDays, revision }) and moved ([{ from, fromName, to, toName, count }], one row per removed status that held cards; [] when nothing moved)

**Example:**

```bash
curl -s -X POST "${API_URL}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${API_KEY}" \
  -d '{"resourceId":"items","method":"updateBoardSettings","params":{"statuses":[{"key":"todo","name":"Lead","group":"unstarted"},{"name":"Contacted","group":"started"},{"name":"Proposal sent","group":"started"},{"key":"blocked","name":"Stalled","group":"started"},{"key":"done","name":"Won","group":"finished"},{"name":"Lost","group":"finished"}]}}' | jq .
```

**Example response:**

```json
{
  "settings": {
    "statuses": [
      {
        "key": "todo",
        "name": "Lead",
        "group": "unstarted"
      },
      {
        "key": "contacted",
        "name": "Contacted",
        "group": "started"
      },
      {
        "key": "proposal_sent",
        "name": "Proposal sent",
        "group": "started"
      },
      {
        "key": "blocked",
        "name": "Stalled",
        "group": "started"
      },
      {
        "key": "done",
        "name": "Won",
        "group": "finished"
      },
      {
        "key": "lost",
        "name": "Lost",
        "group": "finished"
      }
    ],
    "doneWindowDays": 7
  },
  "moved": [
    {
      "from": "in_progress",
      "fromName": "In progress",
      "to": "contacted",
      "toName": "Contacted",
      "count": 3
    }
  ]
}
```

## Response Format

All SDK responses return the operation payload wrapped in a standard envelope:

```json
{
  "success": true,
  "data": { ... }
}
```

The `data` field contains the operation result. Error responses include:

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message"
  }
}
```

## Tips

- Use `jq .` to pretty-print responses, `jq .data` to extract just the payload
- For list operations, results are in `data.results` or directly in `data` (check examples)
- Pass `--fail-with-body` to curl to see error details on HTTP failures
- Store the API key in a variable: `export API_KEY="your-key"`
