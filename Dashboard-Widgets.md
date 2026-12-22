*Part of **UserAnalyticsApp**.*

The user dashboard has eleven widgets. This page describes each, in the default order. To hide some or change the order, see [Arranging the Dashboard](Arranging-the-Dashboard).

Two widgets need a minimum of uploads to mean anything and are left out below it: **Tag Cloud** (100 uploads) and **Post Performance** (300).

## At a glance

Two lines that sum up **all** of the user's uploads, with no request of their own:

- when they started and what they mainly upload: the leading copyrights and characters with their shares, each a link to `user:<name> <tag>`, and how many copyrights and characters the uploads span;
- how many uploads are deleted, banned or pending, and how well they are tagged;
- which sites the uploads come from ("sourced mostly from Pixiv (53%), then Twitter (28%)"), and what changed lately;
- the long view: the pace of the last 30 days, the current streak, the busiest year, how the top copyright changed over the years, and a lean to weekends, one weekday or a season when there is a clear one.

Wording is coloured by tone: green, amber or red.

**Uploader rankings.** Rest the mouse on a copyright or character link (first tap on a phone; a keyboard focus works too) for a card of that tag's uploaders: the user's share of the tag's posts, the top ten when the user is among them, otherwise the top three and the user with their neighbours. It needs a login, since it reads one of Danbooru's reports. Escape closes the card only.

## Uploads

The upload count with its daily average and busiest day, the last year's count, and upload habits. The panes take turns every few seconds; the button pauses them.

## User History

When the user joined, their first and 100th uploads, and every level change since. A long list scrolls inside its card.

## Distribution (the pie)

Thirteen pie charts of the uploads, one tab each. A slice or its legend row opens the search for those posts.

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

One post at a time, from a menu: **🔥 Popular this week**, **🏆 Most popular of all** or **🎲 Random post**. **SFW / NSFW** chooses which posts qualify (NSFW only while **Enable NSFW** is on). Only active posts are shown.

## Milestones

The first upload and every milestone after it, with its date and score, and a **Next** card with the progress to the upcoming one. The menu sets the steps: **Auto**, every 1,000, 2,500, 5,000 or 10,000, or **Repdigit** (111, 1,111, 11,111). **Show More** opens the whole list.

## Monthly Activity

A bar a month, with a star on each milestone's month (the 10,000th upload's star glows). A month opens the search for its posts.

- **G / S / Q / E** in the corner choose which ratings are counted. With all four on, a bar is the month's total, and the month under the pointer is shown cut by rating. A click on one keeps that rating alone; more clicks add or drop others; turning the last one off turns all four back on.
- The line over the bars is the **running total** (**Cumulative**), on its own axis at the right. It follows the rating switches. Click **Cumulative** to hide the line and its axis, and again to bring them back; it is on again the next time you open the dashboard.
- The tooltip gives the month's counts and, while its line is shown, the running total.

## Taste Timeline

One column a year, filled to 100% with the shares of the copyrights that were some year's top three; everything else is Others. The switch changes it to characters.

- Pick a year under the columns for its top three, its upload count and its best-scored upload.
- Hover a legend item to pick out its series; its link opens the search.
- A year's shares can add up to more than 100%: a crossover post counts for each of its copyrights.

It needs two years with uploads, and reads the stored posts only.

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
