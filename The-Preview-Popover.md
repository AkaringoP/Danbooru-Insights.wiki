*Part of **UserAnalyticsApp**.*

The preview popover is a mini-report of a user that opens without syncing anything. It answers "who is this uploader?" in a second or two.

## Opening it

| Where | How |
|---|---|
| A computer | Rest the mouse on the **📊** beside the user's name. Move onto the popover to keep it open. |
| A touch screen | Tap the **📋** button beside 📊. |
| An account with 30 uploads or fewer | A click on 📊 opens the popover and keeps it, in place of the dashboard: there is too little to chart. |

It closes when the pointer leaves it, on Escape, or on a tap elsewhere. On a phone the browser's **Back** button or gesture closes it too, instead of leaving the page. Closed by you, it fades out.

## The profile card

The top of the popover is a card over one of the user's own best General-rated uploads: one of their most uploaded character alone when there is one, a `solo` one first (Danbooru's logo when there is none to show):

- the user's name and how many uploads are left to their next milestone;
- their **most uploaded character and copyright**, each a link to that search;
- a bar of their uploads by **rating**, and the share that is **deleted**;
- a small line of their **uploads a month**, from their first upload to now.

For a user whose uploads are synced in your browser, the card is counted from those and sends one request, for the picture. Otherwise it asks Danbooru. Logged out, the monthly line says it needs a login: Danbooru's reports do.

## At a glance

Two lines about the user's **newest 200 uploads**, compared with their usual record when your browser knows it: what they have been uploading lately and from which sites, how much of it was deleted, flagged or is pending, how well it is tagged, and how it has been received. Wording is coloured by tone: green, amber or red.

A copyright or character link opens a card of that tag's top uploaders; see [Dashboard Widgets](Dashboard-Widgets#at-a-glance).

## Recent uploads

A grid of the newest uploads. Each cell shows the rating, the score (▲) and the number of general tags (◫). The checkbox above it shows NSFW thumbnails (ratings Q and E), which are hidden otherwise.

The **?** beside the title explains the colours:

| Mark | Meaning |
|---|---|
| Border: **Pending**, **Appealed**, **Flagged**, **Deleted / banned** | The post's status. |
| Orange label: **Mintagged** | The uploader put 10 tags or fewer on the post when uploading it. Tags added by others later do not count. |
| Red label: **Downvoted / abandoned** | The post's score is −3 or lower, or it was mintagged and left that way: its first later edit came 15 minutes or more after the upload. An edit within 15 minutes is read as the usual tagging rush and stays orange. |

The orange labels show at once; the red ones for abandoned posts arrive a moment later, since each needs a look at the post's history.

## Activity

A strip of the user's **last 200 actions** on Danbooru, newest first, coloured by kind: Uploads, Tag edits, Notes, Wiki, Artist, Commentary, Pools, Forum, Approvals, Comments and Appeals.

- Hover a kind in the legend to pick out its cells.
- Click a kind (on a touch screen: tap it twice) to open Danbooru's list of it, with those 200 on one page and scrolled to the oldest one the strip counted.

### Suspicious

Some actions are recoloured near-black as **Suspicious**. The **?** beside it explains it in the popover; the rules are:

- an **upload** that is deleted or flagged, that scored −3 or lower, or that carries `off-topic`, `third-party_edit`, `ai-generated` or `pixel-perfect_duplicate`;
- a **comment** that scored −3 or lower.

A banned post is not counted: Danbooru bans a post at the artist's request, which says nothing about the uploader. Clicking **Suspicious** opens exactly the posts behind those cells.

It is a hint about where to look, not a verdict.

## What it asks of Danbooru

Opening the popover sends a dozen or two small requests (the 200 newest uploads, their first versions, one list per kind of activity). Some of the answers are kept for ten minutes, so opening it again on the same profile costs less. If you click 📊 while it is still loading, the dashboard's requests go first.
