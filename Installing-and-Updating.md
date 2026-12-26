*Common to all three apps.*

## Requirements

- A userscript manager: [Tampermonkey](https://www.tampermonkey.net/) (recommended) or Violentmonkey.
- A current browser. It is tested with Tampermonkey on Chrome, Edge, Whale and Firefox.
- In Firefox, v10.5.2 or later. Some Firefox set-ups run a userscript in a sandbox, apart from Danbooru's page, and earlier versions did not work there.
- A Danbooru account is not required, but a few things need you to be logged in (rankings, a large tag's history, some pie slices).

The script runs on profile pages (`/users/…`, `/profile`), wiki pages and artist pages of `donmai.us`.

## Installing

Use the install link in the [README](https://github.com/AkaringoP/Danbooru-Insights#readme). It points at the `build` branch of the repository, which is the only official copy. Don't install a script with the same name from anywhere else: a userscript runs with your Danbooru login.

### Permissions

None. The script uses no userscript-manager API (`@grant none`): it cannot read the manager's storage or reach other sites. It loads four libraries (d3, d3-cloud, cal-heatmap, Dexie) from `cdn.jsdelivr.net`, at fixed versions.

## Checking your version

Your userscript manager's script list shows the version, and so do the foot of each dashboard and the **Version** section at the end of both dashboards' ⚙ settings. This manual says which version it describes at the foot of every page.

## Updating

Your userscript manager checks for new versions on its own schedule and installs them from the same official link. To update right away, use the manager's "check for updates" command, or open the install link again and confirm. Reload any open Danbooru tabs afterwards.

### The update notice

When a newer version is out, the **⚙** on a profile's status line and in the tag dashboard's header carries a **red dot**, and the Version section of its settings says so:

| It shows | Meaning |
|---|---|
| **Danbooru Insights 10.5.2 · Up to date** | The last check found nothing newer. |
| **Version X is available.** | **Install X** opens the official install link in a new tab, where your userscript manager asks to install it; reload the Danbooru page afterwards. **What's new** opens that release's section of the CHANGELOG on GitHub. |
| Only the version | No check has come back yet. |

How it knows: the script cannot ask GitHub (Danbooru lets a page fetch from Danbooru only), so it reads the first post of the script's [forum topic](https://danbooru.donmai.us/forum_posts/417969), whose **Latest edits** section names the newest release. That is one request to Danbooru a day. A release shows up here once it is written there, so a fix may reach you through your userscript manager before the notice does.

What changed in each version is in the [CHANGELOG](https://github.com/AkaringoP/Danbooru-Insights/blob/main/CHANGELOG.md).

### Updating from v9 to v10

- **The stored posts are updated once.** The first time you open a user's dashboard, their stored posts are fetched again to add each one's source and artists. A progress line shows; the dashboard works meanwhile. See [Syncing a User's Uploads](Syncing-a-Users-Uploads#the-one-time-update-after-v10).
- **Your data and settings are kept.** Nothing needs to be reset.
- **The dashboard can be arranged.** Everything is on, in the default order, until you open 🧩.
- **Update every tab.** A tab still running v9 beside a v10 tab can write posts without the new fields; reload old tabs.

## Channels

| Channel | What it is | For |
|---|---|---|
| **`build`** | The released version. This is what the install link and automatic updates use. | Everyone. |
| **`testbuild`** | The latest work in progress, published automatically before review. It installs as a separate script named "Danbooru Insights (dev)". | Testing a specific change on purpose. |

If you try `testbuild`, disable the released script while you do. Running both at once puts two graphs and two sets of buttons on the page. Both use the same stored data, and a test build can be ahead of the release in how it stores it.

## Older copies

Until v8 the script lived in [AkaringoP/JavaScripts](https://github.com/AkaringoP/JavaScripts), first as "Danbooru Grass". A copy installed from there (v5 to v8) does not update to this repository and keeps running beside the new one, changing the stored data under it. Remove it in your userscript manager.

Since v9.13 such a copy no longer stops the script. To check for one, open the diagnostic panel (add `#di_diag` to the address and reload): its System section shows an **Old copy trace** line while traces of one are there.

## Moving to another browser or device

Install the script there. The stored data does not travel: the graph and the dashboards fetch again, and a large account syncs again. Settings (themes, thresholds, the dashboard layout) are per browser too.

## Uninstalling

Remove the script in your userscript manager.

| What | Where it is | What happens to it |
|---|---|---|
| **The stored data and settings** | The browser's storage for `danbooru.donmai.us` | They stay, and do nothing without the script. Installing the script again finds them. |

To remove the data too, before uninstalling use **Purge Cache** in the graph's ⚙ and **🗑** in the dashboards you opened, or clear the site's data in the browser afterwards (that also signs you out of Danbooru).
