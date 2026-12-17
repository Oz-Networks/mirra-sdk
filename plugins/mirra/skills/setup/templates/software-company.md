# Template: Software company

A small team that builds and ships an app. This is how Function's own team runs
on Function today: one space, a board of agreed work, epics for the big pieces,
a linked repo, and every member's Claude keeping its human's cards current.

Words in angle brackets are placeholders. Replace every one with the team's own
names before you write anything.

## Who it is for

- Two to fifteen people: founders, developers, a designer, someone on growth.
- Most of them run their own Claude. Some never open a terminal.
- They ship to an app store, the web, or both, and they talk on calls.

## Questions to ask

1. What is the product called, and who uses it?
2. Who is on the team, and what does each person own?
3. What are the two or three big things you are building this month?
4. Is there a repo? Which one should be linked to the space?
5. Where do you announce releases (X, a blog, a newsletter, nowhere yet)?

## Spaces

One space for the team, named after the product. Do not split it by role: the
point is that everyone sees the same board. A separate space only for a
separate product or a client.

## Board columns

The default columns already fit. Keep them unless the team asks otherwise.

| Column | Group |
|---|---|
| Todo | Not started |
| In progress | Started |
| Blocked | Started |
| Done | Finished |

Teams with a review step add **In review** (Started) between In progress and
Blocked. Set that with `items updateBoardSettings` (step a of the skill): send
all five, keeping the keys `todo`, `in_progress`, `blocked` and `done` and
leaving `key` out on In review, with groups `unstarted`, `started` and
`finished`. With no change to the columns, skip the call.

## Starter epics

Make two or three, from what the team said they are building. Shape each like
these, then make cards only for the outline lines that are agreed and starting.

**<Launch the next big feature>**
- purpose: one line on what customers get.
- outline: Spec the feature and agree the scope. Build it on desktop. Build it
  on mobile. Test it on two devices. Write the release notes. Ship it.
- launch: `{ plan: "launch", name, pitch }` only once the team agreed the
  public name; until then `{ plan: "none", reason: "Name not agreed yet" }`.

**<Get the app ready for the store>**
- outline: Screenshots for every size. Store listing copy. Privacy answers.
  Submit for review.
- launch: `{ plan: "none", reason: "Release work, announced with the feature" }`.

**<Pay down what slows us down>**
- outline: one line per real pain the team names (slow tests, a flaky deploy).
- launch: `{ plan: "none", reason: "Internal work" }`.

Cards are plain sentences, the way a teammate would say them: "Add offline
mode to the mobile app", not "FEAT-212 offline".

## Brand voice

- Who reads us: the people the product is for, in the team's own words.
- Names: the product name and each feature's public name, spelled exactly.
- Words: the customer's word for each thing. Avoid engineering words in public
  (endpoint, refactor, migration).
- Posts: say what someone can now do, where, then stop. One feature per post.
- Examples: only posts the team really published. Read them off their X
  account or blog if they point you there.

## Data collections

**Releases** (`releases`): one row per shipped version.

| Field | Type |
|---|---|
| version | string |
| platform | string (desktop, mobile, web, server) |
| shippedAt | date |
| notes | string |
| link | string |

Seed it only from real release history (store listing, changelog, git tags).

**Board counts** (`board_counts`): one row per run of the Shipping numbers
flow, so it can tell whether Blocked went up.

| Field | Type |
|---|---|
| blocked | number |
| inProgress | number |
| doneThisWeek | number |
| takenAt | date |

The flow fills it. Do not seed it.

## Dashboards

**Shipping** (icon `rocket-outline`), slice `small` with headline `blocked`:

- `blocked`: stat, cards in Blocked right now, emphasis `warning` when above 0.
- `in-progress`: stat, cards in progress.
- `done-this-week`: stat, cards finished in the last 7 days.
- `latest-releases`: list, the last five rows of Releases.

## Flows

**Shipping numbers**, every weekday at 9:00 (`0 9 * * 1-5`), with the
dashboard id in `scriptInput`. The script calls
`mirra.items.listItems({ limit: 200 })` (the default window includes 7 days of
done cards; without `limit` a listing stops at 30), counts cards by
`boardStatus`, reads the last five `releases` rows with
`mirra.data.queryRecords` (`sort: { shippedAt: -1 }`, newest first,
`limit: 5`), and repaints the four widgets with
`mirra.dashboards.updateWidgetData`. Before it inserts anything, it reads the
newest `board_counts` row (`mirra.data.queryRecords` with
`sort: { takenAt: -1 }`, newest first, and `limit: 1`), then inserts this
run's counts. When there was no
earlier row, that first row is the baseline: it notifies nothing. When the
Blocked count went up since that row, and the input has no `dryRun: true`, it
sends one `mirra.feedItems.createFeedItem` (`category: "update"`) with the
dashboardId; on a test run it logs that instead.

## Tools to connect

- **GitHub**: call `github getRepoStatus`. When it says `linked: true`, use
  that repo: calls and decisions land in `.mirra/` in it, and `CONTEXT.md`
  reaches every teammate's Claude. When it does not, list GitHub under
  Missing as "Linking a new repository is turned off for now". Do not call
  `github linkRepo`: new links are closed on the server and it always fails.
  (For when links reopen: linking commits a `.mirra/` scaffold to the
  default branch and appends a section to the repo's root `CLAUDE.md`, so it
  needs its own yes, and the plan must say so.)
- **Google Calendar**: so meetings and reminders show up.
- **X, blog or newsletter**: added as publishing channels in the app; check
  with `channels listChannels`. Setup never posts.

## Missing list to expect

- Public feature names, until the team agrees them.
- Past release history, if there is no changelog.
- A linked repo, if none is linked yet: linking a new repository is turned off
  for now.
- Brand examples, if they have not posted anywhere yet.
