**Danbooru Insights** is a userscript that adds analytics to [Danbooru](https://danbooru.donmai.us/): a GitHub-style **contribution graph** on every profile page, a **user dashboard** of a user's uploads (what they upload, when, how it is received), and a **tag dashboard** on wiki and artist pages (a tag's history, its top uploaders and artists, its milestones). It works at every account level; a few things need you to be logged in.

This wiki is the user manual. To **install** the script, start with the [README](https://github.com/AkaringoP/Danbooru-Insights#readme). The install link there is the only official copy.

## Pages

| Page | What's in it |
|---|---|
| [The Contribution Graph](The-Contribution-Graph) | Uploads, approvals and notes by day, the month card, the hourly distribution, moving and resizing, colours and thresholds. |
| [The Preview Popover](The-Preview-Popover) | The mini-report on 📊: the profile card, At a glance, recent uploads and their labels, the activity strip, Suspicious. |
| [The User Dashboard](The-User-Dashboard) | The status line, opening the report, the first sync, the header, loading and failures. |
| [Dashboard Widgets](Dashboard-Widgets) | Each of the eleven widgets: At a glance, the pie's 13 tabs, Monthly Activity, Taste Timeline, Tag Cloud, Post Performance and the rest. |
| [Arranging the Dashboard](Arranging-the-Dashboard) | The 🧩 layout editor: switching widgets on and off, reordering, the widget cards and the map. |
| [The Tag Dashboard](The-Tag-Dashboard) | Wiki and artist pages: post history, rankings, Top Artists, Popular Posts, milestones, what is locked when logged out. |
| [Syncing and Stored Data](Syncing-and-Stored-Data) | What is fetched and when, where it is kept, what is deleted by itself, request limits, resetting. |
| [Settings and Themes](Settings-and-Themes) | The three ⚙ popovers, the dashboard theme, NSFW, seasonal backdrops and birthdays. |
| [Phones and Keyboard](Phones-and-Keyboard) | The two-tap rule, the phone layout, keyboard access, reduced motion and high contrast. |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | What each message and mark means and what to do about it; common questions. |
| [Installing and Updating](Installing-and-Updating) | Requirements, updates, the `build` and `testbuild` channels, older copies, uninstalling. |

## How it works, in one paragraph

The script asks Danbooru's public API for what it shows and keeps the answers in your browser, on `danbooru.donmai.us`. The contribution graph fetches a year of daily counts when you open a profile. The user dashboard first **syncs** a user's uploads (one row per post: date, score, rating, tags it needs) and then draws almost everything from those rows, so opening it again sends few requests. The tag dashboard builds a **report** per tag and keeps it for a day. Every request goes through one limiter shared by all your Danbooru tabs, so the script stays under Danbooru's limits. Nothing is sent anywhere but Danbooru.

## Where things live

- **Install link, compatibility, credits, license:** the [README](https://github.com/AkaringoP/Danbooru-Insights#readme).
- **What changed in each version:** the [CHANGELOG](https://github.com/AkaringoP/Danbooru-Insights/blob/main/CHANGELOG.md).
- **Bugs and requests:** the repository's [Issues](https://github.com/AkaringoP/Danbooru-Insights/issues).
