*Part of **UserAnalyticsApp**.*

The user dashboard is drawn from a copy of the user's uploads kept in your browser. This page is about how that copy is made and kept current. For where data is stored and how requests are paced in general, see [Stored Data and Requests](Stored-Data-and-Requests).

## What is kept

For each upload, a small row: the post's id and dates, score, rating, status flags, tag counts, its character, copyright and artist tags, which of a short list of general tags it has (for the Gender, Hair, Commentary and Translation pies), and the site of its source. No images are stored.

## Kinds of sync

| Kind | When | What it does |
|---|---|---|
| **Quick sync** | An account of 1,200 uploads or fewer, whenever uploads are missing | Fetches all of the user's posts again. A few seconds. |
| **Full sync** | A larger account, the first time | Fetches every upload, 200 a page, several pages at a time. About a minute per 20,000 to 30,000 uploads, depending on how busy Danbooru is. |
| **Resume** | A larger account, later | Fetches what is new, and the last month again for its scores. |
| **Catch-up** | After the dashboard is drawn | Asks which posts changed lately (tags, status) and updates those rows. Usually one request. |

A sync continues while the page stays open, even with the report closed. If it is cut short (a closed tab, a lost connection), what it fetched is kept and the next open continues; a sync that left a gap is repeated from the start by itself.

How many missing uploads the report tolerates before it syncs first is the **Open without syncing** setting: [The User Dashboard](The-User-Dashboard#settings-the-reports-).

## One sync per user at a time

If another tab is already syncing the same user, this one says `Another tab is fetching this user’s posts. Open the report again when it is done.` Syncs of different users can run side by side; they share the request rate.

## The one-time update after v10

v10 keeps two more things about each post: its source's site and its artist tags. The first time you open the dashboard of a user synced with an earlier version, the stored posts are fetched once more to add them. A line under the dashboard's header (or on the Post Performance widget) shows the progress.

- The dashboard is usable meanwhile; the **Source** tab says it is waiting and fills in when the update ends, and Taste Timeline and the Artist tab are drawn again with it.
- If it is interrupted it continues where it stopped on the next open.
- If it could not finish, the line says so; open the dashboard again later. After three failed tries it waits a day.

## How fresh the numbers are

- What is counted from the stored posts (most of the dashboard) is as of the last sync or catch-up.
- Scores of posts older than a month are refreshed only by a full sync. After 30 days the header suggests one (**Full data refresh recommended**).
- Counts asked of Danbooru are kept for **Refresh counts after** (10 minutes).

## What is deleted by itself

- The synced uploads of **other** users are deleted when they have not been used for 14 days, after a sync of some user. The user you are looking at is never touched.
- Statistics of a profile you only previewed are deleted after 14 days.

## Starting over

**🗑** in the dashboard's header deletes everything stored about this user's uploads, after asking. The next open syncs from the start. It cannot run during a sync.
