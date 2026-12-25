*Part of **UserAnalyticsApp**.*

The user dashboard is a report of everything a user has uploaded. It opens from the **📊** beside the user's name on a profile page.

## The status line

Under the user's name the script writes how much of the user is stored in your browser:

| It says | Meaning |
|---|---|
| `Synced: 4,512 / 4,520` in green, `Last sync: 2026-12-20` | The uploads are stored. The report opens at once. |
| The same in orange, `Not fully synced` | Some uploads are not stored yet. The report syncs them first, or opens without them if only a few are missing (see **Open without syncing** [below](#settings-the-reports-)). |
| `Not synced yet · click 📊` | Nothing is stored for this user. |
| Blue | A sync is running. |
| Red | The last try failed. |

Beside it, **⚙** opens the report's settings and **🧩** the [layout editor](Arranging-the-Dashboard). A red dot on 🧩 means a release added a widget you have not seen yet.

## Opening the report

What a click on 📊 does depends on the account and on what is stored:

| Situation | What happens |
|---|---|
| Everything is stored | The dashboard opens. |
| Uploads are missing (a first visit, or more new ones than **Open without syncing** allows) | They are fetched at once. The status line shows the progress, and the dashboard opens when they are stored: a few seconds for **1,200 uploads or fewer**, longer for a larger account. |
| Many are still missing after that (the sync was cut short, or another tab is running it) | **Data Synchronization Required**: press **Resume Sync** (or **Start Data Fetch**). You can close the report and the sync goes on, as long as the page stays open. |
| An account with 30 uploads or fewer | The [preview popover](The-Preview-Popover) opens and stays. |
| The contribution graph is still loading | Nothing yet; try again in a moment. |

A first sync of an account with tens of thousands of uploads takes a couple of minutes. It happens once: later visits fetch only what is new. See [Syncing a User's Uploads](Syncing-a-Users-Uploads).

## The header

- **Analytics Dashboard** and the user's name, in the colour of their level.
- **Enable NSFW**: off by default. On, the pie gets its Breasts tab and Popular Posts its **Q** and **E** tabs, and NSFW thumbnails show.
- **🗑** deletes everything stored about this user's uploads, after asking. The next open syncs from the start.
- **Full data refresh recommended** appears when the last full sync is more than 30 days old: scores and tags of old posts drift. Use 🗑 and sync again to refresh them.
- `Updating stored posts · 40%` appears while the script updates what it keeps about each post (once after an update of the script that needs more; see [Syncing a User's Uploads](Syncing-a-Users-Uploads#the-one-time-update-after-v10)).

Close the dashboard with **×**, Escape, a click outside it or the browser's Back button.

## Loading

While it opens, the dashboard says `Loading dashboard · 7/12` and names what is still loading. It loads only what the widgets you have switched on need.

Most numbers come from the stored posts, as of the last sync. Counts that are asked of Danbooru are kept for ten minutes (**Refresh counts after**): a dashboard opened again shows the kept values at once, then replaces the older ones quietly, with `⟳ Updating…` on the pie meanwhile.

After the dashboard is drawn, the script also asks Danbooru which of the user's posts changed lately and updates those rows, usually with one request.

## When something fails

A failure is shown as a failure, never as an empty chart:

| You see | Meaning |
|---|---|
| `Could not load the report` and **Try again** | Something the dashboard needs did not load. Try again; if it keeps failing, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ). |
| `Could not fetch this user's posts` and **Try again** | The quick sync failed. |
| `Could not load …` inside a widget, with **Try again** | That widget's data failed; the others are unaffected. |
| A toast: `Sync incomplete — some posts could not be fetched. It will resume next time you open the report.` | A sync ended without every page. What it has is kept, and the next open continues. |

## Settings (the report's ⚙)

The **⚙** on the status line. Nothing changes until you press **Save**; **Cancel** or Escape leaves everything as it was.

| Setting | Default | What it does |
|---|---|---|
| **Open without syncing** | 5 uploads | The report opens at once while no more than this many uploads are missing. With more missing, it syncs first. An account of 1,200 uploads or fewer always syncs first. Raise it if you would rather see a slightly old report than wait. |
| **Refresh counts after** | 10 minutes | Opening the dashboard asks Danbooru again for post counts older than this. |
| **Open the preview** (a computer only) | By resting the mouse on 📊 | How [the preview popover](The-Preview-Popover#opening-it) opens: by the mouse resting on 📊, or by a 📋 button on the status line, which a keyboard reaches and whose popover stays open until closed. A phone always has the button. |
| **Dashboard theme**, **Seasonal backdrop** | Auto, on | Shared with the tag dashboard: [Settings and Themes](Settings-and-Themes). |

## The widgets

The dashboard is a list of thirteen widgets, in this order unless you [arrange them](Arranging-the-Dashboard) otherwise:

At a glance · Uploads · User History · Distribution (the pie) · Popular Posts · Milestones · Monthly Activity · Taste Timeline · Signature Characters · Uploader Type · Created Tags · Tag Cloud · Post Performance

Each is described in [Dashboard Widgets](Dashboard-Widgets).
