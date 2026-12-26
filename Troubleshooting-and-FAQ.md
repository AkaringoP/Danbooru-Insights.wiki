*Common to all three apps. Each part is split by app.*

## Messages and what they mean

Messages in the corner stay 5 to 10 seconds, by their length. The time stops while the tab is in the background, and while the mouse or the keyboard is on one of them.

### GrassApp

| Message | Meaning | What to do |
|---|---|---|
| A spinner on the graph | The year shown is being fetched. | Wait; a year with thousands of items takes a few seconds. |
| `Not enough activity data for … (need ≥14 active days in last 180).` | Auto-tune of the thresholds needs more recent activity. | Set the thresholds by hand. |
| `… thresholds already match the recent activity — nothing to change.` | Auto-tune found nothing to change. | Nothing. |
| Under the graph: `This user's activity doesn't fit the current thresholds well. Tune for this profile?` | Most active days get the same shade, and other thresholds would tell them apart. | **Apply**, or **Dismiss**: it is not asked again for 30 days for that profile and metric. |
| Under the graph: `Scheduled auto-tune ready: … Apply for this profile?` | The auto-tune schedule you set came due. | **Apply**, or **Dismiss** to keep your thresholds until the next period. |
| `Unable to load contribution data` in the graph's place | The year shown could not be fetched. | **Retry**, or choose another year. If Retry brings nothing back, update to v10.0.3 or later. |

### UserAnalyticsApp

On the profile page:

| Message | Meaning | What to do |
|---|---|---|
| `Not synced yet · click 📊`, `Not fully synced` | The status line: nothing, or not everything, is stored for this user. | Click 📊. |
| `The contribution graph is still loading. Try again in a moment` | You clicked 📊 while GrassApp was fetching. The two share one request budget. | Wait for the graph's spinner to go, then click again. |
| `The report is still being prepared (N%). It opens when it is ready.` | A sync is running for this user. | Nothing. The report opens by itself. |
| `Another tab is fetching this user’s posts. Open the report again when it is done.` | Another Danbooru tab is syncing the same user. One sync runs at a time. | Wait for the other tab, then open the report. |
| `Sync incomplete — some posts could not be fetched. It will resume next time you open the report.` | Some pages failed even after retries. What was fetched is kept. | Open the report again later. |
| `Sync failed.` | The sync stopped on an error. | Try again; if it repeats, see "Nothing works" below. |

In the preview popover:

| Message | Meaning | What to do |
|---|---|---|
| `Summary unavailable.`, `Activity unavailable.` | That part's requests failed. The other parts still show. | Close the popover and open it again. |
| `No recent uploads to summarise.` | The user has no uploads. | Nothing. |

In the dashboard:

| Message | Meaning | What to do |
|---|---|---|
| **Data Synchronization Required** | Too many of this user's uploads are still missing to show a report: a sync was cut short, or another tab is running it. | **Start Data Fetch** or **Resume Sync**. |
| `Could not load the report` | Something the dashboard needs failed to load. | **Try again**. |
| `Could not fetch this user's posts` | The quick sync failed. | **Try again**. |
| `Could not load …` inside a widget | Only that widget's data failed. | **Try again** in the widget. |
| `Updating stored posts · N%` | The one-time update of the stored posts after an update of the script. | Nothing; see [Syncing a User's Uploads](Syncing-a-Users-Uploads#the-one-time-update-after-v10). |
| The same line saying the update could not finish | The update stopped. After three failed tries it waits a day. | Open the dashboard again later. |
| **Full data refresh recommended** | The last full sync is more than 30 days old; old posts' scores and tags have drifted. | **🗑**, then sync again, when you want fresh numbers. |
| `This user’s posts are being fetched right now. Reset again when that is done.` | You pressed 🗑 during a sync. | Wait for the sync, then reset. |
| `Data cleared.` | 🗑 is done. | Nothing. |

### TagAnalyticsApp

| Message | Meaning | What to do |
|---|---|---|
| `Danbooru's rankings need a login. Log in to see this one.` | Rankings come from Danbooru's reports, which need a login. | Log in to Danbooru. |
| `…could not return this ranking. It is fetched again on the next analysis.` | That report timed out on Danbooru's side. | Open the tag again later. |
| `🔒 … Log in to see …` on the history or milestones | A large tag's history comes from the reports too. | Log in. |
| `Some months of the history could not be loaded and show as 0. This report was not saved; it will be fetched again next time.` | Danbooru failed on part of the history. | Open the tag again later. |
| `Could not load the post.` in Popular Posts | The request failed (it is not "no posts"). | 🔄 asks again. |
| `The report is still being prepared (N%). It opens when it is ready.` | You clicked the button while the tag is being analysed. | Nothing. The report opens by itself. |
| `Could not clear this tag’s saved report. Try again in a moment.` | 🗑 failed. | Try again; if it repeats, reload the page. |
| `Updating…` in the header | A kept report is shown while its fast-changing parts are refreshed. | Nothing. |

### Common: settings

| Message | Meaning |
|---|---|
| `Settings saved.` / `Settings saved. Cleaning up old data now…` | Saved. The second follows a shorter **Keep reports for**. |
| `“Open without syncing” must be 0 or more.` and the like | The number typed is out of range; nothing was saved. |

## Marks

| Mark | App | Meaning |
|---|---|---|
| **≈** | User and tag dashboards (pies, Top Artists) | An estimate, until the exact count arrives. |
| **—** | User and tag dashboards (pies) | Danbooru did not return this count. Asked again on a later open. |
| **🔒** | User and tag dashboards; the layout editor | Needs a login, or (in the editor) more uploads. |
| `⟳ Updating…` | User dashboard (the pie) | Kept values are shown while newer ones load. |
| **NEW**, a red dot on 🧩 | User dashboard (the layout editor) | A release added a widget. |
| Orange progress | All | Waiting out Danbooru's rate limit. It continues by itself. |

## Questions

### Common

**Nothing appears on the page.**
Check that your userscript manager shows the script as enabled for `danbooru.donmai.us`, then reload. The script needs four libraries, which the manager downloads from `cdn.jsdelivr.net` when it installs the script; if that download failed, install again from the official link.

**In Firefox the graph says "Unable to load contribution data" and nothing loads.**
Update to v10.5.2 or later. Some Firefox set-ups run the script in a sandbox, apart from Danbooru's page, and earlier versions did not work there. The diagnostic panel (below) says which it is, on its **Runs in** line.

**Do I need a Gold account?**
No. Everything works for a Member. Logged out, a few things are locked; [Stored Data and Requests](Stored-Data-and-Requests#logged-out) lists them by app.

**Does the script send my data anywhere?**
No. It sends requests to Danbooru only, and keeps what it fetches in your browser. It asks for no special permission from the userscript manager.

**A day or a month seems off by one.**
Days and months follow your Danbooru account's time zone, not your computer's. See [Stored Data and Requests](Stored-Data-and-Requests#time-zones).

**The dashboards are dark (or light) and I want the other.**
Set **Dashboard theme** in the report's or the tag dashboard's ⚙. Auto follows your Danbooru theme. The graph's colours are set in its own ⚙.

**How do I turn the falling petals off?**
Untick **Seasonal backdrop** in either dashboard's ⚙.

**On my PC the script shows the phone layout (things open on a tap, a second tap follows a link).**
It follows what the browser reports about hovering. Update to v9.13 or later, which fixed this for touch-capable PCs. A **📋** button on a computer is no sign of it since v10.2.1: it is there when ⚙'s **Preview** is set to it.

**The preview popover takes a moment to appear, and the status line says "Loading preview".**
Since v10.2.1 it loads before it shows, so that it opens whole. See [The Preview Popover](The-Preview-Popover#opening-it).

**I would rather click than hover to open the preview popover.**
In the status line's ⚙, set **Preview → Open the preview** to **By a 📋 button**. The popover then stays open until you close it.

**I see "the stored database is a higher version than the version requested", or the data keeps resetting.**
An old copy of the script (v5 to v8, installed from the old `AkaringoP/JavaScripts` repository) is still installed and runs beside this one. Remove it in your userscript manager. See [Installing and Updating](Installing-and-Updating#older-copies).

**Storage is full.**
The script makes room by deleting the stored uploads of the user you used longest ago, never the one on screen. To free more, see [Stored Data and Requests](Stored-Data-and-Requests#starting-over).

### GrassApp

**The graph opens on January, not on the current month.**
Update to v9.13.2 or later. It happened beside Danbooru Profile Customizer, which moves the graph.

**The Statistics table beside the graph looks squeezed.**
Update to v9.12.2 or later.

**A past year's total differs from Danbooru's.**
Use **Purge Cache** in the graph's ⚙; the years are fetched again.

### UserAnalyticsApp

**On a customised profile the 📊 and the status line are huge, or lie over the card below.**
Update to v10.0.2 or later. Danbooru Profile Customizer moves them under the user's name and enlarges them; they keep their usual size now.

**In Firefox the first sync stays at "Preparing report".**
Update to v10.5.2 or later. Earlier versions waited there until Firefox's question about storing data was answered.

**The first open takes minutes.**
A large account's first sync fetches every upload once. Later opens fetch only what is new. Other tabs running the script share the request rate.

**The numbers differ from Danbooru's.**
Most of the dashboard is counted from the stored posts, as of the last sync; shortly after it is drawn the dashboard catches up with recent changes. See [Syncing a User's Uploads](Syncing-a-Users-Uploads#how-fresh-the-numbers-are).

**Tag Cloud or Post Performance is missing.**
They need 100 and 300 uploads. The 🧩 editor shows 🔒 and the reason. Or you switched them off there.

**The Source tab says it is waiting.**
It needs the one-time update of the stored posts to end. See [Syncing a User's Uploads](Syncing-a-Users-Uploads#the-one-time-update-after-v10).

**A click on 📊 opens a small popover, not the dashboard.**
The account has 30 uploads or fewer: there is too little to chart, so the preview popover opens and stays.

### TagAnalyticsApp

**There is no chart button on the page.**
The button appears on wiki pages (`/wiki_pages/<tag>`) and artist pages (`/artists/<id>`) only, beside the title. Check that the script is enabled, then reload.

**A month shows fewer posts on Danbooru than its bar.**
The bar counts deleted posts; Danbooru's search page hides them.

**The rankings are empty or locked.**
Logged out they are locked. Logged in, Danbooru's report can time out on a very large tag; the column says so and the next analysis asks again.

## Nothing works: the diagnostic panel

Add `#di_diag` to the end of the page's address and reload. A panel at the bottom of the page shows the script's version, your set-up, what each app has stored, and its log. **Copy** reads everything again and copies it; if the button then says **Tap to copy**, press it once more. Attach that to a report in the repository's [Issues](https://github.com/AkaringoP/Danbooru-Insights/issues). Remove `#di_diag` and reload to turn it off.

The lines about your set-up, in the System section:

| Line | What it says |
|---|---|
| **Script manager** | The userscript manager and its version, when it tells the script. |
| **Runs in** | `page`, or `sandbox` when the browser runs the script apart from Danbooru's page (some Firefox set-ups). |
| **Libraries** | The four libraries the script found, with their versions. `MISSING` means one did not load: install the script again from the official link. |
| **Requests** | The result of one test request to Danbooru, and whether it went out with your login. |
| **Old copy trace** | Shown while traces of a much older copy are there. See [Installing and Updating](Installing-and-Updating#older-copies). |

The report holds the page's address, your browser's name and version, and what the script keeps for the profile on screen and for your own account. Other profiles you opened are counted, not listed.
