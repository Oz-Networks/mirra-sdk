---
name: setup
description: "Set up a Function space for one kind of business, from the user's own Claude. Learn the business (a few questions, their website, the folders they point at), pick the closest template (software company, crypto trading desk, marketing agency) or blend them, show the plan and get one yes, then fill the space through real SDK operations: board cards and epics with outlines, the brand voice, data collections, dashboards, report pages and flows, and the board columns. Finish with a plain list of what was set up and what the user still has to supply. Use when the user says set up Function, set up my space, use a template, or configure Function for my business."
allowed-tools: Read, Write, Bash(curl:*, jq:*), WebFetch
---

# Function setup

You are setting up a Function space for your human's business. Function ships
set up as a software company's hub. A **template** shows you what a good setup
looks like for one kind of business. You do the setup yourself, with the
operations below, and then you tell your human exactly what is still missing.

Templates live beside this file:

| Template | File | For |
|---|---|---|
| Software company | `templates/software-company.md` | A small product team shipping an app. How Function's own team works today. |
| Crypto trading desk | `templates/crypto-trading-desk.md` | A person or small desk watching tokens and tracking trades. Prototype. |
| Marketing agency | `templates/marketing-agency.md` | An agency running content and campaigns for several clients. |

Templates are prototypes. They are enough to make a space feel built for the
business and to show the idea. They are not finished products, and you say so
when something is a prototype.

## Before you start

Load `mirra:mirra` first if you have not: it has the credential and space scope rules
(`MIRRA_API_KEY`, `API_URL`, and the `X-Scope: group` plus `X-Group-Id` headers).
Every call in this skill uses that shape:

```bash
curl -s -X POST "${API_URL:-https://api.fxn.world}/api/sdk/v2/resources/call" \
  -H "Content-Type: application/json" -H "x-api-key: ${MIRRA_API_KEY}" \
  -H "X-Scope: group" -H "X-Group-Id: ${MIRRA_GROUP_ID}" \
  -d '{ "resourceId": "items", "method": "listItems", "params": {} }' | jq .
```

No space id yet: call `getGroups` (resourceId `mirra-messaging`), match the
name your human gives you, and use its `groupId`.

## The run

### 1. Learn the business

Ask at most five short questions in one message. Start with the template's own
questions once you have a guess at the template; before that, ask:

- What does the business do, and who is it for?
- Who is on the team, and what does each person own?
- What are you working on this month?
- Is there a website, a folder or a repo I should read?
- Which tools do you already use (email, calendar, drive, X, GitHub, Telegram)?

Then read what they point you at. A website: fetch it and pull out the product
names, who it is for, and how they word things. A folder or repo on this
machine: read the README, the plan or roadmap docs, and any brand or style
files. Do not read anything they did not point you at.

### 2. Read what the space already has

Never overwrite a space blind. Read all of this before you plan:

| What | Call |
|---|---|
| Columns | `items getBoardSettings` (the statuses in order, each with its key, name and group) |
| Cards | `items listItems` with `limit: 200` and `doneWithinDays: 0` (each card carries its `boardStatus`) |
| Epics | `items listItems` with `kind: "epic"` |
| Brand voice | `skills getSkill` with `name: "brand-voice"` (`builtIn: true` means nobody has edited it) |
| Other procedures | `skills listSkills` |
| Dashboards | `dashboards listDashboards` |
| Data collections | `data listCollections` |
| Flows | `flows searchFlows` with `parentSpaceId` set to the space id |
| Publishing channels | `channels listChannels` |
| Linked repo | `github getRepoStatus` |

If the space already has real cards or an edited brand voice, you add to it.
You do not replace it unless your human says so.

### 3. Pick a template and write the plan

Read the template file that fits. Blend when the business is two things (an
agency that also runs a trading desk takes the marketing agency template plus
the crypto dashboard). Then write the plan for your human, in plain words:

- the board columns in order, each with its group, and which current columns
  you rename, keep or remove (removing a column moves its cards: say where);
- each project (an epic in the API) with its outline lines, and the first
  cards under it;
- the brand voice you will write, in two or three lines;
- each data collection and dashboard, and what fills it;
- each flow, how often it runs, and what it does;
- each report page, and that saving it posts a note in the space's feed that
  the team can see;
- the tools they should connect, and anything a tool would change outside
  Function (linking a repo commits files to it; the template says what).

Use their words, their product names and their people. A template's example
names are placeholders: never leave one in the space.

Show the plan and ask for **one yes for the whole plan**. Projects, flows and the
brand voice change what the whole team sees, so you need that yes before you
write anything. Change the plan if they push back.

### 4. Apply it, in this order

**a. Columns.** `items getBoardSettings` first, then `items updateBoardSettings`
with `statuses` set to the WHOLE list in column order: it replaces the list, it
does not patch it. Each status is `{ key?, name, group }`, where `group` is
`unstarted`, `started` or `finished`. Keep the `key` of every current column you
keep or rename (renaming changes the name only), and leave `key` out on a new
column so the server mints one. A space allows up to 20 columns, names up to 40
characters, and needs at least one `unstarted` and one `finished` column.
Pass the `revision` that `getBoardSettings` returned. If someone changed the
board after you read it, the call is refused with "The board changed since you
read it" and nothing moves: read it again, fold your plan into what is there
now, and resend with the new `revision`.

Removing a column moves its cards to another column in the same group. So keep
every current column that holds cards (the cards you read in step 2 show which)
unless the plan says to replace it and your human agreed to that. When a
column you remove did hold cards, the answer's `moved` says where they went
(`fromName`, `toName`, `count`): put that in your report. Use the keys in the
answer's `settings.statuses` for the cards in step h. If the call fails, keep
the current columns, put the cards in them, and list the columns under what is
missing with the error.

**b. Brand voice.** `skills getSkill` (`brand-voice`), then fill its sections
from what you learned and the template's notes: Who reads us, Names, Words,
Tone, Posts, Examples. Keep the headings. Remove the "starting voice" note.
Send the whole body back with `skills updateSkill`. Only put an example post
under Examples when the business has really published it.

**c. Data collections.** `data listCollections` first: `defineCollection`
throws on a slug that already exists, so reuse a collection whose slug is
taken (and add a missing field only if the template needs it). Then
`data defineCollection` for each new one, with real field types. Seed rows with `data insertRecords` only from real data you read or
fetched. Never invent numbers, clients or trades.

**d. Dashboards.** `dashboards createDashboard` with its widgets and a `slice`,
so it shows on Home. Widgets with no real data yet get an honest empty state:
a list with one row "Nothing yet, the flow fills this", or a stat with the
value 0 and a label that says what it counts.

**e. Report pages with charts.** When a template asks for graphs over a
collection, `pages upsertReportPage` with chart widgets bound to the
collection slug. It is safe to run again: it updates the page at that path.
Saving it also posts a feed item in the space that the team sees, which is why
the plan names each page. A `groupBy` transform outputs `_group` and `_value`:
bind a bar chart with `config: { xField: "_group", yField: "_value" }` and a
pie chart with `config: { labelField: "_group", valueField: "_value" }`. A
count is `metric: { field: <any field>, op: "count" }`, and sorting by it is
`sort: { field: "_value", direction: "desc" }`.

**f. Flows.** `flows createFlow` with `title`, `description`, `schedule` (cron,
the user's timezone) and inline `code`. Scripts run on Node 18, so a script can
`fetch()` a public HTTP API, and its `mirra` argument calls any operation here
(`mirra.data.insertRecords`, `mirra.dashboards.updateWidgetData`,
`mirra.items.proposeItem`, `mirra.feedItems.createFeedItem`). Before you
create one, `flows searchFlows` for a flow with the same title in this space
and reuse it instead of making a second.

Every script honours a test run: when its input has `dryRun: true` (it
arrives merged into `event.data`, beside the `scriptInput` fields), it fetches
and writes its own collections and widgets as usual, but sends no
`createFeedItem`, no `proposeItem` and no push. It logs what it would have sent
instead. A script that compares with its last run (a count, a top three) seeds
that baseline on its first run: with nothing stored yet, it records the
current value and proposes or notifies nothing.

Run each new flow once with `flows executeFlow`, passing `flowId` and
`input: { dryRun: true }`, and check the collection or dashboard changed. If
it fails, `flows pauseFlow` it and report it as missing. Load `mirra:flows`
for the script shape before you write one. Any feed item setup itself sends,
outside a flow, passes `notify: false`: nobody needs a push for setup work.

**g. Epics.** `items createItem` with `kind: "epic"`, `title`, `purpose`,
`outline` (`[{ text }]`), `sources` when a doc or site backs it, and `launch`.
`launch` is required: `{ plan: "none", reason }` for internal work, or
`{ plan: "launch", name, pitch }` only when your human has agreed the public
name. Keep the returned `epicKey`.

**h. Cards.** First `items listItems` with `epic` set to the epicKey,
`limit: 200` and `doneWithinDays: 0`, and skip any card whose title is already
filed there. Then `items createItem` with
`title`, `epic` (the epicKey) and `boardStatus` (a column key from step a).
Make only the first few cards per epic, for work that is agreed now. Then set
`itemKey` on the outline line each card covers with `items noteItem`, passing
`kind: "epic"`, `epic: <epicKey>` and the whole `outline`. Ideas nobody agreed
to are `items proposeItem`, not cards.

**i. Shared context.** If a repo is linked (`github getRepoStatus` says
`linked: true`) and your human says yes, write a short `CONTEXT.md` with
`github writeFile`: what the business is, current goals, the rules every agent
should know.

### 5. Report back

End with two plain lists. Nothing else in the message matters as much.

**Set up:** one line per thing, with its name as it appears in the app:
"Board columns: Watching, Thesis, In trade, Closed, Passed", "Project: Launch the
spring menu, 4 outline lines, 2 cards", "Dashboard: Today's market, on Home",
"Flow: Trending tokens, every 30 minutes".

**Missing, and what you need from them:** one line per gap, each saying what
to do and where. For example:

- "I filled everything else, but I have no brand examples for <client>. Put
  two or three posts you liked in a folder and tell me where it is."
- "Connect Gmail in the app so the inbox flow can run."
- "The pump.fun feed is a prototype: it uses an unofficial endpoint that can
  stop working without notice."

Then offer to fill each gap as soon as they hand you the file or the answer.

## Rules

- **Only the operations in this skill and its templates.** If a template idea
  needs something no operation does, leave it out and put it under Missing.
  Never claim a step happened that has no operation behind it.
- **One yes before writing, then no more questions** unless something fails or
  is ambiguous. A space someone has to babysit is not set up.
- **Run it twice safely.** Read before you create, and reuse what is there:
  - a collection with the same slug (`data listCollections`; defining it again
    throws);
  - a dashboard with the same title (`dashboards listDashboards`);
  - an epic with the same name (`items listItems` with `kind: "epic"`);
  - a card with the same title under the same epic (`items listItems` with
    `epic`);
  - a flow with the same title in the space (`flows searchFlows`);
  - a space with the same name (`getGroups`) before any `createGroup`.
  Report pages are already safe: `upsertReportPage` updates the page at its
  path.
- **Read the whole list when you check for a duplicate.** The defaults stop
  early, and a check that misses the old copy makes a second one:
  - `items listItems`: pass `limit: 200` and `doneWithinDays: 0`, so finished
    cards and epics count too (by default it returns 30 rows and only a
    week of done ones);
  - `flows searchFlows`: pass `parentSpaceId` and `limit: 200` (the default
    is 20);
  - `getGroups`: page through with `offset` (50 a page by default) while the
    answer says `hasMore: true`.
- **Nothing goes public.** Setup never posts to X, sends email, messages
  teammates or publishes a page publicly. Pages stay `private`.
- **Real data only.** Seed from what you read or fetched. An empty widget that
  says it is empty beats a made-up number.
- **Name things for humans.** Card and project titles are plain sentences a
  teammate would say out loud. No ticket keys, no jargon, no dashes as
  punctuation.
- **Call an epic a project when you talk to people.** The app shows epics as
  Projects, so say "project" in the plan, in questions and in your report. The
  API keeps the name: `kind: "epic"`, `epic`, `epicKey`. Board columns can be
  renamed; the Project name is fixed.

## Operations this skill uses

Every one exists in the skill named beside it. Read that skill for the full
arguments.

| Operation | resourceId | Skill |
|---|---|---|
| `getGroups`, `createGroup`, `addMembers` | `mirra-messaging` | `mirra:messaging` |
| `listItems`, `createItem`, `proposeItem`, `noteItem`, `getBoardSettings`, `updateBoardSettings` | `items` | `mirra:items`, `mirra:ledger` |
| `getSkill`, `listSkills`, `updateSkill` | `skills` | `mirra:skills` |
| `defineCollection`, `listCollections`, `insertRecords`, `queryRecords`, `updateRecord`, `deleteWhere` | `data` | `mirra:data` |
| `createDashboard`, `listDashboards`, `upsertWidget`, `updateWidgetData`, `updateSlice` | `dashboards` | `mirra:dashboards` |
| `upsertReportPage` | `pages` | `mirra:pages` |
| `createFlow`, `searchFlows`, `executeFlow`, `pauseFlow` | `flows` | `mirra:flows` |
| `createFeedItem` | `feed-items` | `mirra:feed-items` |
| `listChannels` | `channels` | `mirra:channels` |
| `getRepoStatus`, `writeFile` (never `linkRepo`: new links are turned off) | `github` | `mirra:github` |
| `searchFiles` | `google-drive` | `mirra:google-drive` |
| `advancedSearch` (named as a next step only) | `twitter` | `mirra:twitter` |
| `getPrice`, `monitorPrice` | `crypto` | `mirra:crypto` (the server's crypto features must be on; see the crypto template) |
