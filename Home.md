**Danbooru Insights** is a userscript that adds analytics to [Danbooru](https://danbooru.donmai.us/). It is three apps in one script:

| App | Where it runs | What it is |
|---|---|---|
| **GrassApp** | Profile pages | A GitHub-style **contribution graph**: uploads, approvals and notes by day. |
| **UserAnalyticsApp** | Profile pages, from the **📊** beside the user's name | A **preview popover** and a **dashboard** of a user's uploads: what they upload, when, and how it is received. |
| **TagAnalyticsApp** | Wiki and artist pages | A **dashboard of one tag**: its history, its top uploaders and artists, its milestones. |

It works at every account level; a few things need you to be logged in.

This wiki is the user manual, one part for each app and one for what they share. To **install** the script, start with the [README](https://github.com/AkaringoP/Danbooru-Insights#readme). The install link there is the only official copy.

## GrassApp

| Page | What's in it |
|---|---|
| [The Contribution Graph](The-Contribution-Graph) | The three metrics, the month card, the hourly distribution, moving and resizing, colour themes and thresholds, what is fetched. |

## UserAnalyticsApp

| Page | What's in it |
|---|---|
| [The Preview Popover](The-Preview-Popover) | The mini-report on 📊: the profile card, At a glance, recent uploads and their labels, the activity strip, Suspicious. |
| [The User Dashboard](The-User-Dashboard) | The status line, opening the report, the header, loading and failures, the report's settings. |
| [Dashboard Widgets](Dashboard-Widgets) | Each of the eleven widgets: At a glance, the pie's 13 tabs, Monthly Activity, Taste Timeline, Tag Cloud, Post Performance and the rest. |
| [Arranging the Dashboard](Arranging-the-Dashboard) | The 🧩 layout editor: switching widgets on and off, reordering, the widget cards and the map. |
| [Syncing a User's Uploads](Syncing-a-Users-Uploads) | Quick, full and resume syncs, the catch-up, the one-time update after v10, how fresh the numbers are. |

## TagAnalyticsApp

| Page | What's in it |
|---|---|
| [The Tag Dashboard](The-Tag-Dashboard) | Opening it, post history, rankings, Top Artists, Popular Posts, milestones, what is locked when logged out, its settings. |

## Common

| Page | What's in it |
|---|---|
| [Stored Data and Requests](Stored-Data-and-Requests) | Where the data is, what each app keeps and for how long, request limits, time zones, logged out, starting over. |
| [Settings and Themes](Settings-and-Themes) | Where each app's ⚙ is; the dashboards' theme, NSFW switch, seasonal backdrops and birthdays. |
| [Phones and Keyboard](Phones-and-Keyboard) | The two-tap rule, the phone layout, keyboard access, reduced motion and high contrast. |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | What each message and mark means and what to do about it, app by app; common questions. |
| [Installing and Updating](Installing-and-Updating) | Requirements, updates, the `build` and `testbuild` channels, older copies, uninstalling. |

## How it works, in one paragraph

The script asks Danbooru's public API for what it shows and keeps the answers in your browser, on `danbooru.donmai.us`. **GrassApp** fetches a year of daily counts when you open a profile. **UserAnalyticsApp** first **syncs** a user's uploads (one small row per post) and then draws almost everything from those rows, so opening the dashboard again sends few requests. **TagAnalyticsApp** builds a **report** per tag and keeps it for a day. Every request of all three goes through one limiter shared by all your Danbooru tabs, so the script stays under Danbooru's limits. Nothing is sent anywhere but Danbooru.

## Where things live

- **Install link, compatibility, credits, license:** the [README](https://github.com/AkaringoP/Danbooru-Insights#readme).
- **What changed in each version:** the [CHANGELOG](https://github.com/AkaringoP/Danbooru-Insights/blob/main/CHANGELOG.md).
- **Bugs and requests:** the repository's [Issues](https://github.com/AkaringoP/Danbooru-Insights/issues).
