*Common to all three apps.*

Everything the script shows comes from Danbooru's public API, and everything it keeps stays in your browser.

## Where the data is

In the browser's storage for `danbooru.donmai.us` (an IndexedDB database, plus a few settings). That means:

- it is per **browser**, not per Danbooru account: another browser or device starts empty and fetches again;
- nothing is uploaded anywhere. The only requests the script sends go to Danbooru;
- clearing the site's data in the browser removes it (and signs you out of Danbooru).

## What each app keeps

| App | Keeps | For how long |
|---|---|---|
| **GrassApp** | Daily counts of uploads, approvals and notes per profile and year, their hours, the graph's size and place. | Until 90 days pass without opening that profile. |
| **UserAnalyticsApp** | A row per upload of each synced user, and the statistics counted from them. | The user on screen: until you reset it. Other users: 14 days after their last use. A profile only previewed: 14 days. |
| **TagAnalyticsApp** | A report per tag, and a large tag's monthly counts. | **Keep reports for** (7 days by default). |
| All | Settings, themes, the dashboard layout. | Until you clear the site's data. |

Details: [The Contribution Graph](The-Contribution-Graph#what-is-fetched-and-when), [Syncing a User's Uploads](Syncing-a-Users-Uploads), [The Tag Dashboard](The-Tag-Dashboard).

When the browser's storage for the site is full, the script makes room by deleting the stored uploads of the user you used longest ago, never the one on screen.

After the first finished sync the script asks the browser to keep the site's storage (`persistent storage`), so the browser does not clear it on its own. Some browsers ask you; others decide quietly.

## Request limits

Danbooru limits how fast anyone may ask. The three apps share one limiter and keep under the limits by themselves:

- all requests go through one queue of about 4.5 requests a second, shared between every Danbooru tab that is sending;
- counts, reports and related-tag lookups have Danbooru limits of their own (one a second, one every three seconds), and wait in lanes of their own so they do not hold up a sync;
- if Danbooru answers **429** ("too many requests") all the same, the script pauses, then continues more slowly and speeds up again by steps. A progress bar turns **orange** while it waits. Nothing is lost: the request that was refused is sent again.

Because the budget is shared, the apps take turns: a click on 📊 waits while the contribution graph is still loading, and the preview popover's requests step back when you open the dashboard. Opening several profiles or tags at once is safe, only slower.

## Time zones

Days and months follow **your Danbooru account's time zone** (Danbooru's default, US Eastern, when logged out), because Danbooru's own searches and reports do. This holds for the graph's days and hours, the user dashboard's months and years, and the tag dashboard's history and dates.

If you change the zone in your Danbooru settings, tag reports are made again in the new zone, and the graph's stored years keep their old days until they are fetched again (**Purge Cache**).

## Logged out

The script works logged out, with less:

| App | Logged out |
|---|---|
| **GrassApp** | Works. Days are US Eastern days. |
| **UserAnalyticsApp** | Works. Uploader rankings and the profile card's monthly line need a login; a few pie slices and the pie's thumbnails are locked (a logged-out visitor may search two tags at a time). |
| **TagAnalyticsApp** | Rankings, and a large tag's history and milestones, are locked: Danbooru's reports need a login. |

No Gold account is needed for anything.

## Starting over

| To delete | Use |
|---|---|
| The contribution graph's stored data | **Purge Cache** in the graph's ⚙. |
| One user's synced uploads and statistics | **🗑** in the user dashboard's header. |
| One tag's report | The reset button in the tag dashboard's header. |
| Everything | Clear the site's data for `danbooru.donmai.us` in the browser. This also signs you out of Danbooru. |

Your settings and dashboard layout are separate from the fetched data and survive the first three.
