*Part of **UserAnalyticsApp**.*

The user dashboard has thirteen widgets. This page describes each, in the default order. To hide some or change the order, see [Arranging the Dashboard](Arranging-the-Dashboard).

Three widgets need a minimum of uploads to mean anything and are left out below it: **Tag Cloud** (100 uploads), **Uploader Type** (200) and **Post Performance** (300).

## At a glance

Two lines that sum up **all** of the user's uploads, with no request of their own:

- when they started and what they mainly upload: the leading copyrights and characters with their shares, each a link to `user:<name> <tag>`, and how many copyrights and characters the uploads span;
- how many uploads are deleted, banned or pending, and how well they are tagged;
- which sites the uploads come from ("sourced mostly from Pixiv (53%), then Twitter (28%)"), and what changed lately;
- the long view: the pace of the last 30 days, the current streak, the busiest year, how the top copyright changed over the years, and a lean to weekends, one weekday or a season when there is a clear one.

Wording is coloured by tone: green, amber or red.

**Three lengths.** The arrow at the card's top right opens a short list: **Brief**, **Standard** or **Detailed**. The choice is yours for every profile, kept in your browser, and changing it sends nothing.

| Length | What it says |
|---|---|
| **Brief** | One line: since when, the main copyrights and character, the counts by status, and the pace only when it has slowed or stopped. |
| **Standard** | The two lines described above. The default. |
| **Detailed** | Standard, plus how many artists the uploads are by and the one with the most, how often the user uploads ("active on 62% of days (about 4.3 uploads on an active day)"), and the weekend's share, the busiest weekday and the busiest season even when none stands out. |

The preview popover's summary has one length whatever you choose here.

**Uploader rankings.** Rest the mouse on a copyright or character link (first tap on a phone; a keyboard focus works too) for a card of that tag's uploaders: the user's share of the tag's posts, the top ten when the user is among them, otherwise the top three and the user with their neighbours. It needs a login, since it reads one of Danbooru's reports. Escape closes the card only.

## Uploads

The upload count with its daily average and busiest day, the last year's count, and upload habits. The panes take turns every few seconds; the button pauses them.

## User History

When the user joined, their first and 100th uploads, and every level change since. A long list scrolls inside its card.

## Distribution (the pie)

Thirteen pie charts of the uploads, one tab each. A slice or its legend row opens the search for those posts.

On the tabs of tags (Copyright, Character, Artist, Favorites, Hair length, Hair color, Breasts) a slice's tooltip shows one of the user's uploads with that tag: the best scored General-rated one. For a **character** it is an upload of that character alone, a `solo` one when there is one, so the picture shows the character the slice names and not somebody they stand beside; a character never uploaded alone has no picture. The pictures are picked again once a day, so they follow new uploads and votes. On a phone, a tap on the picture opens its post and a tap on the rest of the tooltip the search.

| Tab | Slices |
|---|---|
| **Copyright**, **Character** | The ten most uploaded, and Others. Hover a legend row (tap on a phone) to see a parent's sub-tags as a pie of their own, with links. |
| **Artist** | The ten artists uploaded most. |
| **Favorites** | The user's *favorites* by copyright, not their uploads. Loaded when you open the tab (`Counting · N%`). |
| **Status** | Active, pending, flagged, deleted, banned, appealed. |
| **Rating** | General, Sensitive, Questionable, Explicit. |
| **Commentary**, **Translation** | Tagged, requested, and untagged where one would be expected. |
| **Source** | The sites the uploads come from (Pixiv, Twitter, …, by Danbooru's own list of sites), No source, and Others. |
| **Gender**, **Hair length**, **Hair color** | By the matching tags. |
| **Breasts** | By size tags. Shown only while **Enable NSFW** is on. |

Marks you may meet:

| Mark | Meaning |
|---|---|
| `⟳ Updating…` | The values shown are kept ones; newer counts are on their way and replace them in place. |
| **≈** | An estimate from Danbooru's sample of the tag, until the exact count arrives. |
| **—** | Danbooru did not return this count. The slice takes no share; the next open asks again. |
| **🔒** | The count needs a three-tag search and you are logged out (a logged-out visitor may search two tags). Log in to see it. |

The Source tab, and the Artist tab's exact counts, need what v10 stores about each post; see [the one-time update](Syncing-a-Users-Uploads#the-one-time-update-after-v10).

## Popular Posts

One post at a time, from a menu: **🔥 Popular this week**, **🏆 Most popular of all** or **🎲 Random post**. The tabs choose the rating: **G** (General) and **S** (Sensitive), and **Q** (Questionable) and **E** (Explicit) while **Enable NSFW** is on. One choice of rating holds for all three. Only active posts are shown.

- **↗** beside "Popular this week" opens the search for that week's uploads of the chosen rating, best first.
- **🔄** beside "Random post" picks another post of the chosen rating.
- A rating without a post says so ("No Sensitive uploads in the last 7 days.").

## Milestones

The first upload and every milestone after it, with its date and score, and a **Next** card with the progress to the upcoming one. The menu sets the steps: **Auto**, every 1,000, 2,500, 5,000 or 10,000, or **Repdigit** (111, 1,111, 11,111). **Show More** opens the whole list.

## Monthly Activity

A bar a month, with a star on each milestone's month (the 10,000th upload's star glows). A month opens the search for its posts.

- **G / S / Q / E** in the corner choose which ratings are counted. With all four on, a bar is the month's total, and the month under the pointer is shown cut by rating. A click on one keeps that rating alone; more clicks add or drop others; turning the last one off turns all four back on.
- The line over the bars is the **running total** (**Cumulative**), on its own axis at the right. It follows the rating switches. Click **Cumulative** to hide the line and its axis, and again to bring them back; it is on again the next time you open the dashboard.
- The tooltip gives the month's counts and, while its line is shown, the running total.

## Taste Timeline

One column a year, filled to 100% with the shares of the copyrights that were some year's top three; everything else is Others. The switch changes it to characters.

- Pick a year under the columns to read about it, by the kind the switch shows: its upload count and how many different copyright (or character) tags they have, its top three, the ones whose share of the uploads **clearly rose from the year before** ("Up from 2025", with the share then and now: up by five points or more, or by one or more and at least doubled; left out of a year without one), and its best-scored upload.
- Hover a legend item to pick out its series; its link opens the search.
- A year's shares can add up to more than 100%: a crossover post counts for each of its copyrights.

It needs two years with uploads, and reads the stored posts only.

## Signature Characters

The pie shows which characters fill this user's uploads. This widget turns the question around: of everything Danbooru has of a character, how much did this user upload? A character with a large share is one Danbooru would hardly have without them.

A character is listed in one of two groups:

| Group | Condition |
|---|---|
| **Signature characters** | 100 uploads or more, and they are 10% or more of the character's posts on Danbooru. A character with more than 1,000 posts needs a smaller share (below). |
| **Almost all theirs** | 50 uploads or more, and they are 50% or more. |

The more posts a character has, the smaller the share it takes, since a tenth of a very large tag is out of anybody's reach. Above 1,000 posts the 10% is divided by one more for each tenfold:

| Posts on Danbooru | Share needed | Uploads that is |
|---|---|---|
| up to 1,000 | 10% | 100 |
| 10,000 | 5% | 500 |
| 100,000 | 3.3% | 3,333 |
| 1,000,000 | 2.5% | 25,000 |

A larger tag still takes more uploads than a smaller one, never fewer.

A character that meets both is a signature character. Each group is in the order of uploads × share, so a character the user uploaded a lot of and Danbooru has little of from others comes first. Three rows show at first; **Show all N** opens the whole list in a window over the dashboard. It scrolls inside; ×, a click outside it, Escape or the browser's Back closes the window and leaves the dashboard open.

- **The lead.** The first signature character is named at the top, with an upload of that character alone as a picture (a `solo` one when there is one), the share in a sentence, the day of the first upload and, when you are logged in, the user's place among the character's uploaders.
- **The totals.** How many characters are in each group, and how many of the user's uploads have at least one of them.
- **The map.** Every character with 20 uploads or more is a dot: further right the more posts it has on Danbooru, higher the larger the user's share. The tinted area is where a character is listed (its edge falls to the right of 1,000 posts, as the share needed does); the numbered dots are the rows shown above. Hover a dot (tap on a phone) for its numbers. On a phone the map opens with **Show the map**.
- **Copyright** and **Artist** tabs appear when the user has such tags in a group, counted the same way. The copyright `original` follows the same rule: with some 1.66 million posts it takes about 39,000 uploads, so few users have it.
- A tag's link opens the user's uploads of it; hover it (tap once on a phone) for the tag's top uploaders, as in At a glance.

### The main character

When no character is in either group, the **Character** tab shows the user's main character instead: the one they upload most, when it makes up 15% or more of their uploads, with 100 uploads or more. Hardly anybody uploads enough of a character as popular as Hatsune Miku to be listed (about 3% of some 150,000 posts), however many of their own uploads she is, so the share given here is of the user's uploads and not of the character's posts. The [profile card](The-Preview-Popover#which-character-is-shown) shows the same character.

With no main character either, the widget says what it takes and names the closest one.

> Before v10.2.3 there was no main character here. Before v10.4.0 a signature character took 10% of its posts whatever its size, and `original` could be listed; from v10.4.0 until v10.5.1 it was not.

Good to know:

- Deleted uploads count, on both sides: Danbooru's post count of a tag includes its deleted posts.
- A costume or variant tag of a character (and a part of a larger series) is left out; its posts are counted under the tag it belongs to.
- It reads the stored posts, so it needs synced uploads. The characters' post counts are asked from Danbooru after the dashboard is drawn (`Counting…`), and kept for a day.

## Uploader Type

How this user uploads, as one of four types. It needs 200 uploads.

The uploads are read by two measures:

| Measure | For franchise uploads | For original uploads |
|---|---|---|
| **Focus** | The share of the uploads with the most uploaded copyright. | The share by the most uploaded artist. |
| **Rare** | The share with a character of fewer than 100 posts on Danbooru. | The share by an artist of fewer than 50 posts. |

Franchise uploads are those without the `original` copyright; original uploads are the rest, where a copyright or a character says nothing, so they are read by their artists. Each kind has a chart of its own and needs 100 uploads to have one. With both, the tabs at the top (**Franchise · 79%**, **Original · 21%**) change the chart, and the kind with more uploads is shown first.

The middle of each measure, among the uploaders compared, cuts the chart in four:

| Type | Focus | Rare |
|---|---|---|
| **Explorer** | Many copyrights (or artists) | Many rare |
| **Archivist** | One | Many rare |
| **Curator** | Many | Few rare |
| **Devotee** | One | Few rare |

- **The sentence** names the type and says where the user stands on each measure. A measure near the middle (within 8 points) is said to be so, with the type across the line: "Similar to a Devotee, but slightly less focused on one artist."
- **The chart.** Each dot is an uploader; a larger dot uploaded more that year. The user's own dot is ringed and named, and their quarter is tinted. **Color all** tints all four quarters and gives every dot its user level's colour. Under the chart, each level is a switch: point at one (or click it) to pick out its dots.
- **Point at a dot** for the uploader's name, level, type and numbers; a click opens their profile in a new tab. On a phone a tap shows it and a second tap opens it; where dots lie close together a tap lists them.
- **Similar uploaders** lists up to three uploaders of the same type who stand closest to the user on the chart, with their uploads that year and their numbers to compare. Their names are links to their profiles.

Who the user is compared with:

- Everybody who uploaded 200 posts or more in a recent year (and 100 of a kind for that kind's chart). The numbers are built into the script and renewed with its releases, so the chart sends nothing but one request for the names.
- The user's own uploads are counted **over the same year**, so they stand on their own chart where others see their dot. The line under the type gives the days ("Uploads from 2025-12-18 to 2026-12-17."), and the link to the most uploaded copyright or artist searches those days.
- A user with under 100 uploads of either kind in that year is placed by **all of their uploads** instead, and the line says so ("Uploads of all time: there are too few from …").
- Before v10.2.2 the user was always counted of all time, so a similar uploader's own dashboard could show another type.
- **Deleted and banned uploads are not counted**, for anyone.
- 120 of the uploaders are drawn on each chart, a different draw at each open. The user's place and type come from all of them, so a draw changes nobody's type.

Good to know:

- It reads the stored posts, so it needs synced uploads. The characters' and artists' post counts are asked from Danbooru after the dashboard is drawn (`Counting…`) and kept for a day.
- Original uploads need the artists that v10 stores with each post; until the stored posts are updated, the widget says they are still to be read.
- A user whose kinds are both under 100 uploads, of all time too, has no chart; the widget says what it takes.

### Not being drawn on other people's charts

If you are one of the uploaders compared, your dot (with your name, on a hover) can appear on other people's charts. To be left out:

1. Open **your own** dashboard. Under the chart's note is a line with **Ask by DMail**.
2. It opens Danbooru's own DMail form, filled in and addressed to the script's author. Press **Send**. The script sends nothing by itself; the DMail is the request, and only your account can send it.
3. It takes effect with the script's **next release**: the list of who is drawn is part of the script.

What being left out does and does not do:

| | |
|---|---|
| **Does** | Your dot and name are no longer drawn on anyone's chart or listed among Similar uploaders. |
| **Does not** | Change the middles and the types: you are still counted, without a name, among the uploaders the lines are drawn from. |
| **Does not** | Hide your own dashboard. Anyone who opens your profile and syncs your uploads still sees your type: that is counted from your uploads, which Danbooru shows to everyone. |

To be drawn again, send the author a DMail saying so. That too takes effect with the next release.

## Created Tags

The general tags this user created, found through NNTBot's tag reports in the forum, each with its status: Active, Aliased, Deprecated or Empty. It is loaded when you ask for it, since it takes a while.

## Tag Cloud

The tags this user uses more often than Danbooru as a whole does, larger the more they stand out, in four tabs: **General**, **Artist**, **Copyright**, **Character**. A word opens the search for the user's posts with that tag.

The General tab leaves out the 50 most common tags of the site (`1girl`, `solo`, …) unless the user uses one at twice the site's rate or more, so the cloud shows what is typical of *this* user.

## Post Performance

Every upload as a dot by date and score, coloured by rating.

| Control | What it does |
|---|---|
| **Score / Tag Count** | What the height means: the post's score, or its number of general tags. |
| **Median** | Shows or hides a line through each month's median and a band for its middle half (quarters when more than 60 months are in view). A period with fewer than 10 posts breaks the line. |
| **G / S / Q / E** | Which ratings are drawn. They work as in Monthly Activity. |
| Downvote filter (Score mode) | Keeps the posts with more than 0, 2, 5 or 10 downvotes. |
| The labels on the axis | Hover or focus one for a line at that value; a click opens the user's posts at that value or above. |
| The line at 10 (Tag Count mode) | Offers the user's posts with fewer than 10 general tags, or fewer than 10 tags in all. |

Hover a dot for the post's thumbnail, score, favorites and tags. Drag across the plot to select a range: a list of the posts in it opens, and Escape closes the list only.
