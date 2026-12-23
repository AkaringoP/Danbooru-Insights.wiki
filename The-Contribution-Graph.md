*This page is **GrassApp**.*

The contribution graph is a calendar of a user's activity, one cell a day, darker the more they did. It appears by itself on every profile page (`/users/<id>` and your own `/profile`), beside Danbooru's Statistics table.

## What it counts

The selector in the graph's header switches between three metrics, and the year selector picks the year.

| Metric | A cell counts | A click on a cell opens |
|---|---|---|
| **Uploads** | Posts uploaded that day. | The search for that day's uploads. |
| **Approvals** | Posts approved that day. | A list of the posts approved that day; hover one for its thumbnail. |
| **Notes** | Note edits that day. | Danbooru's note history for that user and day. |

Hover a cell for its date and count. On a touch screen the first tap shows them and a second tap opens the cell.

A day is a day of **your Danbooru account's time zone**, the same days Danbooru's own date searches use. Logged out, that is US Eastern time.

## The month card

Hover a month's name (tap it on a phone) for a card about that month:

- the month's total, its active days, its busiest day and its daily average;
- the change from the month before, with that month's own count (`▲ 145% vs October (295)`), and the same for **the same month a year before** when your browser already holds that year;
- a small line of the month's days;
- the year as a row of bars, a bar a month, with the year before beside it in grey when the browser holds it.

The card sends no request: it is counted from what the graph already loaded. A year that is not stored is left out.

## Hourly distribution

The toggle beside the graph's ⚙ (**Show Details**) opens a 24-hour panel: at what time of day the user uploads, approves or edits notes, for the year and metric shown. The hours are those of your account's time zone too.

## Moving and resizing

- **Resize:** drag the handle at the graph's corner. **Snap to edge when resizing** in the settings snaps its edge into place while you drag.
- **Move:** drag the graph by its header. A line shows where it will land: **Move to below ↓** puts it under the Statistics table, **Move to side ↑** puts it back beside it.

The size and place are remembered for each profile.

## Settings (the graph's ⚙)

| Section | What it does |
|---|---|
| **Color Themes** | Twelve themes, six light (Light, Solarized Light, Sakura, Lavender, Ice, Aurora) and six dark (Midnight, Solarized Dark, Dracula, Ocean, Monokai, Ember). **Preview all** shows them side by side. |
| **Grass Color** | Four palettes for the cells in each theme. Each theme remembers its own. |
| **Set thresholds** | From how many items a cell takes the next shade, for each metric. Type them, or press the auto-tune button to set them from the user's last 180 days: a preview shows the proposed values before they apply, and **Undo** takes them back. |
| **Auto-tune every** | Offers a new auto-tune monthly, quarterly, half-yearly or yearly. It asks under the graph before it changes anything. |
| **Cache Info** | **[ Show Stats ]** lists how much is stored. **Purge Cache** deletes the graph's stored data, so the years are fetched again. |

When most of a user's active days get the same shade, a line under the graph offers to tune the thresholds for that profile. **Dismiss**, or **Undo** after applying, keeps it away for 30 days for that profile and metric.

These settings belong to the graph only. The dashboards have their own; [Settings and Themes](Settings-and-Themes) says where.

## What is fetched, and when

- The first time you open a profile, the year shown is fetched from Danbooru, 200 items a page. A year with thousands of items takes a few seconds; a spinner shows meanwhile.
- A finished year is checked against Danbooru's count once and then kept, so it is not fetched again. The current year is fetched from its last stored days on.
- If the user's uploads are already synced for the dashboard, an upload year is counted from those instead of being fetched.
- While the graph is loading, a click on 📊 waits: you get `The contribution graph is still loading. Try again in a moment`. The graph and the report share one request budget, and running both at once would slow both.
- The graph data of a profile you have not opened for 90 days is deleted; it is fetched again on your next visit.

## Other userscripts

If you use Danbooru Profile Customizer, the graph follows where that script puts it and stays on the current month.
