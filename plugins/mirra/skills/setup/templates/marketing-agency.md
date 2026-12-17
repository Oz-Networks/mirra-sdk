# Template: Marketing agency

An agency that runs content and campaigns for several clients. The board
speaks the agency's language (Brief, Drafting, Client review, Scheduled,
Live), each client gets its own space with its own brand voice, and a weekly
flow says what is due and what is stuck waiting on a client.

Words in angle brackets are placeholders. Replace every one with the agency's
and its clients' real names.

## Who it is for

- An agency of two to twenty: account leads, writers, designers, a social
  manager.
- Several clients, each with its own voice, channels and approvals.
- Work moves from a brief to a draft, through the client, to a live post.

## Questions to ask

1. Which clients should be set up first? (Start with one to three.)
2. Where does each client's brand material live: a Drive folder, a website, a
   PDF?
3. Which channels do you run for each client (X, a blog, a newsletter)?
4. What are the steps a piece goes through, in your words?
5. What is due for each client in the next two weeks?

## Spaces

- One **agency space** for the agency's own work and the cross-client view.
- One **space per client**, named after the client. The brand voice is per
  space, so each client's agents write in that client's voice.

Before you make a client space, call `getGroups` (resourceId
`mirra-messaging`), paging with `offset` while it says `hasMore: true`, and
reuse a space that already has the client's name. Make the missing ones with
`createGroup` (same resourceId; `name`, `description`) only after the yes,
then pin each new `groupId` for its own setup. A space made this way belongs
to the person whose key made it and is **not** filed under an organization. If the agency uses an organization in Function, ask
them to create the client spaces in the app instead, and work in those.
Adding teammates needs their user ids (`addMembers`); usually it is easier to
let the agency invite people in the app, and list that as missing.

## Board columns

Set in every client space (and the agency space, if they want it there too)
with `items updateBoardSettings` (step a of the skill), one call per space with
that space's `X-Group-Id`. Rename to the agency's own words from question 4.

Send the whole list each time, and rename the default columns rather than
replace them, so cards already in a space stay put: Todo (key `todo`) becomes
Brief, In progress (`in_progress`) becomes Drafting, Done (`done`) becomes
Live. Add In review, Client review and Scheduled (`started`) and Dropped
(`finished`) with no `key`. Blocked (`blocked`) is not in this board: leave it
out only when it holds no cards or your human agreed, since its cards move to
Drafting. Groups go over as `unstarted`, `started` and `finished`.

| Column | Group |
|---|---|
| Brief | Not started |
| Drafting | Started |
| In review | Started |
| Client review | Started |
| Scheduled | Started |
| Live | Finished |
| Dropped | Finished |

A card is one deliverable: "Write the launch post for <client>'s spring
range", "Design three carousel slides on the new price list".

## Starter epics

In each client space, one epic per live campaign:

**<Spring launch for client>**
- purpose: one line on what the campaign should do for the client.
- outline: Brief agreed with the client. Key message and three angles. Posts
  for each channel. Newsletter. Results report.
- sources: the client's brief or brand folder, if they gave a link.
- launch: `{ plan: "none", reason: "Client campaign, published on the client's channels" }`.

In the agency space:

**Win and onboard <next client>**
- outline: Proposal. Kickoff call. Brand folder received. Channels connected.
  First month planned.
- launch: `{ plan: "none", reason: "Internal" }`.

## Brand voice

This is where the template earns its keep. For **each client space**, write
that client's voice from their website and brand folder: Who reads us (the
client's customers), Names (their products, spelled their way), Words (theirs,
and the ones they avoid), Tone, Posts (their channel habits). Examples: only
posts the client really published, word for word.

For the **agency space**, write the agency's own voice from its website.

If a client has no brand material, leave Examples empty and say so in the
missing list. This is the usual gap: "I filled everything else, but I have
no brand examples for <client>. Put a few approved posts in a folder and tell
me where it is."

## Data collections

In the agency space:

**Content calendar** (`content_calendar`): one row per planned piece.

| Field | Type |
|---|---|
| client | string |
| channel | string |
| title | string |
| dueAt | date |
| publishAt | date |
| status | string (brief, drafting, client review, scheduled, live) |
| cardKey | string |
| link | string |

**Clients** (`clients`): one row per client.

| Field | Type |
|---|---|
| name | string |
| spaceId | string |
| channels | array |
| brandFolder | string |
| lead | string |

Seed `clients` from the answers. Seed `content_calendar` only from what is
really planned (question 5).

## Dashboards

In the agency space, **This week** (icon `calendar-outline`), slice `small`
with headline `waiting-on-client`:

- `waiting-on-client`: stat, pieces in client review, emphasis `warning` when
  above 0.
- `due-this-week`: list, each piece due in the next 7 days, "Client: title"
  with the channel and day as secondary text.
- `live-this-week`: stat, pieces that went live in the last 7 days.

## Report page with graphs

`pages upsertReportPage` at `/agency-pipeline`, title "Pipeline", private:

- `bar-chart` over `content_calendar`, transform
  `{ type: "groupBy", field: "client", metric: { field: "client", op: "count" } }`,
  `config: { xField: "_group", yField: "_value" }`, titled "Pieces per client".
- `pie-chart` over `content_calendar`, transform
  `{ type: "groupBy", field: "status", metric: { field: "status", op: "count" } }`,
  `config: { labelField: "_group", valueField: "_value" }`, titled "Where the
  work is".
- `table` over `content_calendar`, transform
  `{ type: "raw", sort: { field: "dueAt", direction: "asc" } }` (soonest
  first), titled "Calendar".

## Flows

**Monday plan**, Mondays at 8:00 (`0 8 * * 1`), in the agency space, with the
dashboard id in `scriptInput`. The script reads `content_calendar` with
`mirra.data.queryRecords` (due in the next 7 days, and anything in client
review), repaints the three widgets with `mirra.dashboards.updateWidgetData`,
and sends one `mirra.feedItems.createFeedItem` (`category: "update"`, with
the dashboardId) listing what is due and what is waiting on a client. On a
test run (`dryRun: true` in its input) it repaints the widgets but logs the
feed item instead of sending it.

Keep the calendar current from the board: when a card moves, its agent updates
the row (`data updateRecord`). Setup does not build a second flow for that.

## Tools to connect

- **Google Drive**: client brand folders. With it connected, find a folder by
  name with `google-drive searchFiles` and read the brand files.
- **Gmail and Google Calendar**: briefs, approvals and client calls.
- **X, blog, newsletter**: each client's channels, added in the app per space
  and checked with `channels listChannels`. Setup never posts.

## Missing list to expect

- Brand examples for clients with no approved posts on hand.
- Client spaces under the organization, if the agency uses one.
- Teammate invites to each client space.
- Channel connections for each client.
