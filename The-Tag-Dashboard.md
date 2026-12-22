*This page is **TagAnalyticsApp**.*

The tag dashboard is a report about one tag: how it grew, who uploads and approves it, who draws it, and which posts stand out.

## Opening it

Visit a wiki page (`/wiki_pages/<tag>`) or an artist page (`/artists/<id>`) and click the chart button beside the title. The first click on a tag analyzes it (`Analyze this tag`) and shows what it is doing; later it reads `View tag analytics` and opens the kept report.

| Tag size | First analysis |
|---|---|
| 1,200 posts or fewer | All its posts are fetched and everything is counted from them. A few seconds. |
| Larger | Counted from Danbooru's reports and counts. Seconds to a minute, more on a very large tag. |

A report is kept in your browser. Opening it again draws it at once and refreshes, behind it, what changes by the minute (the latest and trending posts, the last 24 hours, statuses and ratings); the header says `Updating…` meanwhile. The tag is analyzed afresh after a day, or sooner when it has gained many posts (see **Analyze again after** below).

## What it shows

| Section | What's in it |
|---|---|
| **Header** | The tag, its category, when it was created and when the report was made. The NSFW switch, ⚙ and the reset button are here. |
| **Latest**, **Trending (3d)** | The newest post and the best-scored recent one. **Trending (NSFW)** joins them while the NSFW switch is on. |
| **Distribution** | Pies by **Status**, **Rating**, **Copyright**, **Character**, **Commentary** and **Translation**. Copyright and Character start as estimates (**≈**) and are counted exactly the first time you open their tab. |
| **Post History** | A bar a month since the tag's first post, with the running total as a line over the bars and, along the top, a star over each milestone's month. Click **Cumulative** to hide the line and its axis, and again to bring them back. A month opens its posts. While the bars scroll, a strip of the whole period above them shows the part in view and moves it. |
| **User Rankings** | The top ten **Uploaders** and **Approvers**: of all time, of the last year, and of the first 100 posts. |
| **Top Artists** | On copyright and character pages: the ten artists with the most posts of the tag, with their share. Estimated first, then counted. |
| **Popular Posts** | One post at a time: **📅 Popular this month**, **🏆 Most popular of all** or **🎲 Random** (🔄 for another), SFW or NSFW. Active posts only. |
| **Milestones** | The posts that marked round numbers, in steps that fit the tag's size. |

Months and dates are those of **your Danbooru account's time zone**, as in Danbooru's own reports and date searches; the foot of the dashboard names the zone.

## Logged out

Danbooru's reports need a login. Logged out:

- the **rankings** say `Danbooru's rankings need a login. Log in to see this one.`;
- a large tag's **Post History** and **Milestones** are locked (🔒);
- ratings and statuses are counted another way and still show;
- a few slices that need a three-tag search show 🔒;
- a tag of 1,200 posts or fewer is counted from its posts and is not locked at all.

A report made while logged out is made again once you log in.

## Marks

| Mark | Meaning |
|---|---|
| **≈** | An estimate from Danbooru's sample of the tag. |
| **—** | Danbooru did not return this count. It is asked again on a later open; a count that was known before is kept rather than replaced by nothing. |
| **🔒** | Needs a login, or a search above your tag limit. |
| `…could not return this ranking. It is fetched again on the next analysis.` | That report timed out on Danbooru's side. |

## Settings (the dashboard's ⚙)

| Setting | Default | What it does |
|---|---|---|
| **Keep reports for** | 7 days | Tag reports older than this are deleted from your browser. |
| **Analyze again after** | 50 new posts, or 0.1% of the tag's posts when that is more | A tag that gained this many posts is analyzed again when opened, even within the day. Setting a number fixes it. |
| **Refresh counts after** | 10 minutes | How old a status or rating count may be before it is asked again. |
| **Dashboard theme**, **Seasonal backdrop** | Auto, on | See [Settings and Themes](Settings-and-Themes). |

The reset button (`Reset this tag's data`) deletes the tag's kept report, after asking; the next click analyzes it from the start.
