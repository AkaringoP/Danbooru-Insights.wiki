*Part of **UserAnalyticsApp**.*

The preview popover is a mini-report of a user that opens without syncing anything. It answers "who is this uploader?" in a second or two.

## Opening it

| Where | How |
|---|---|
| A computer | Rest the mouse on **📊** for a moment. Or set it to a button: in the status line's **⚙**, **Preview → Open the preview → By a 📋 button** puts a **📋** beside ⚙ and 🧩, and the mouse on 📊 then opens nothing. |
| A phone or tablet | Tap the **📋** button on the status line beside 📊 (after ⚙ and 🧩). |
| An account with 30 uploads or fewer | A click on 📊 opens the popover too, in place of the dashboard: there is too little to chart. |

The popover loads before it shows: the status line says how far it is ("Loading preview · 2/4") and the popover opens once everything in it is ready. If that takes longer than 15 seconds it opens with what it has.

How it closes depends on how it opened:

- **By the mouse resting on 📊**: it stays while the mouse is on 📊 or on the popover and fades out when it leaves both. Moving away while it still loads gives it up; what was loaded is kept, so the next try is quicker.
- **By 📋, or by 📊 on a small account**: it stays until you close it with Escape or a click or tap elsewhere. On a phone the browser's **Back** button or gesture closes it too, instead of leaving the page.

> Before v10.2.1 the popover came up at once and filled in piece by piece.

## The profile card

The top of the popover is a card over a picture: one of the user's own best General-rated uploads of their signature or main character alone, a `solo` one first. A user with neither, or without such an upload of their main character, gets Danbooru's logo:

- the user's name and how many uploads are left to their next milestone;
- **their character** and the work the character is from, each a link to the user's uploads of it (see below);
- a bar of their uploads by **rating**;
- **how much the character is theirs**. For a signature character, their uploads out of all of the character's posts on Danbooru, in percent and in numbers. For a main character, the share of the user's uploads that are of the character; without either, the share that is their most uploaded copyright ("≈" when it is an estimate, for a user of more than 5,000 uploads you have not synced);
- **badges** for their signature character and for original works, when they have earned any (see below);
- a small line of their **uploads a month**, from their first upload to now.

### Which character is shown

| The line says | When |
|---|---|
| **Signature** | The first of [Signature Characters](Dashboard-Widgets#signature-characters): the character whose posts on Danbooru are in large part this user's. |
| **Main character** | The user has no signature character, but one makes up 15% or more of their uploads, with 100 uploads or more. Hardly anybody uploads enough of a character as popular as Hatsune Miku to be listed (about 3% of some 150,000 posts), however many of their own uploads she is. [Signature Characters](Dashboard-Widgets#the-main-character) shows the same one. |
| **Most uploaded** | Neither: the character and the copyright they upload most. |

The work beside a signature or main character is the copyright on most of the user's uploads of that character, and the part of a series rather than the series when both are on them ("Firefly · honkai: star rail"). It is all there before you sync the user's uploads too.

> Before v10.2.3 there was no main character, and the copyright beside a signature character was the one the user uploads most.

### Badges

A user can have up to four badges under the lines about them. Three are for their **signature** character; a main character earns none. **Original** needs neither.

| Badge | What it is for |
|---|---|
| Crown, **Major** (blue and gold) | The signature character has 10,000 posts or more on Danbooru. |
| Crown, **Self-made** (black, colours flowing through it) | The same, and half or more of those posts are the user's own uploads. It takes Major's place. |
| Pen nib, **Original** (yellowed paper) | The user has 1,000 uploads or more of original works (the copyright `original`), and they are 25% or more of all their uploads. It has no tiers. |
| Star, **500+** to **10K+** | How many uploads of the signature character the user has. |
| Two heads, **5+** to **100+** | How many candidates for signature character the user has: characters with 100 uploads or more that are 10% or more of the character's posts on Danbooru, less for a character with more than 1,000 posts ([the shares](Dashboard-Widgets#signature-characters)). |

The signature character is the one named on the card. Only that one counts for the crown and the star, however many candidates there are. The star and the heads share seven tiers, each with its own colours, and from Platinum on an effect:

| Tier | Uploads | Candidates | Effect |
|---|---|---|---|
| Bronze | 500 | 5 | |
| Silver | 1,000 | 10 | |
| Gold | 2,000 | 20 | |
| Platinum | 3,000 | 30 | A bright rim |
| Emerald | 5,000 | 50 | A rim and a glow |
| Diamond | 7,000 | 70 | A glow, and a colour that flows through it |
| Master | 10,000 | 100 | The same, the glow breathing, with embers rising |

Hover a badge, or tap it on a phone, for the exact numbers and what it or the next tier takes. With your system's "reduce motion" setting on, the badges stand still.

The heads are missing for a user of more than 5,000 uploads you have not synced: how many candidates they have is not known until you do.

> Badges are new in v10.3.0. Since v10.4.0 a signature character with more than 1,000 posts takes less than 10% of them, so the heads can count more candidates and a Major badge takes fewer uploads. Self-made is new in v10.5.0, and Major, black and gold before, is blue and gold since then. Original is new in v10.5.1.

For a user whose uploads are synced in your browser, the card is counted from those and sends one request at most, for the picture, and up to four more for the characters' post counts when the dashboard has not been opened that day. Otherwise it asks Danbooru. Logged out, the monthly line says it needs a login: Danbooru's reports do.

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
