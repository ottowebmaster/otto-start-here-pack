---
name: otto-start
description: Gets a new Otto user from "signed up" to a first useful answer. Checks which accounts are connected through the Otto MCP, gives a connect link for each missing one, fixes the common dead ends (signed in but no Page or channel picked, a personal Instagram account, several accounts), then shows the last 7 days in 5 lines against the user's own usual and points to the right next pack. Read-only. Use when someone says "set up Otto", "connect my accounts", "Otto isn't working", "I can't see my Instagram", "where do I start", or has just signed up.
license: MIT
---

# Otto start

Takes a new user from an empty or half-finished setup to one answer about their own numbers. It ends with a connection checklist (connected, missing, needs a fix), a 5-line snapshot of the last 7 days from whatever is connected, and one next step. It reads only. Connecting an account happens on Otto's own page, through a link the user opens.

## Setup

Follow "How every skill talks to the user" in this folder's `otto-rules.md`. In this skill:

1. **Settings.** Read `brand/settings.md` (or what the assistant remembers, or a brand card the user pasted). Don't ask what it already answers.
2. **Workspace.** Call `otto_list_workspaces` if available. One workspace: use it. Several (`workspaceRequired: true`): ask which business, **once**, and pass its id to every later call for the rest of the chat. With 2 to 4, offer them as choices; with more, list the names and let the user type one. If the tool isn't there, follow "Finding the tools" in `otto-rules.md`.
3. **Platforms.** If the user's message already names the platforms ("I can't see my YouTube"), use those and don't ask. Otherwise, in the same message as the workspace question, ask which platforms matter, several allowed:
   - Instagram · Facebook Page · YouTube · My website and Google search · Other (ads, LinkedIn, Shopify)
   With a default saved in settings, skip this.
4. **Accounts.** After the workspace is known, call `otto_list_connections`, `meta_page_list` and `youtube_list_channels`. An Instagram account is usable only when its id is in `meta_ig.resource.selectedIgAccountIds`; a Page only when its id is in `meta_pages.resource.selectedPageIds`. For the platforms in scope only: if more than one account is usable, name each one (Page name and Instagram username, channel title) and ask which, before any numbers; one usable account needs no question. If a Page shows an Instagram account that isn't selected, add one line: "There is also @<name>, linked to one of your Pages but not selected in Otto." When the user's message already points to that account ("my weddings Instagram" and @…weddings…), skip the line and don't ask to confirm: its checklist row says it needs a fix. Never pull numbers for an account picked by matching a name. Then pass `pageId`, `igAccountId` or `channelId` on **every** call: with several accounts and no id, Otto answers for one of them without saying which.

Only these three tools and `otto_list_workspaces` may run before the answers.

## Pull

**Connection state.** `otto_list_connections` returns `connections[]` of `{provider, connected, connectionId, resource}` and a `connectUrl`. Map each provider to its `otto_connect_link` source:

| Provider | Link source | Selection that must not be empty |
|---|---|---|
| `meta_ig` | `instagram` | `resource.selectedIgAccountIds` |
| `meta_pages` | `facebook_pages` | `resource.selectedPageIds` |
| `youtube` | `youtube` | `resource.selectedChannelIds` |
| `ga4` | `google_analytics` | `resource.selectedGa4PropertyIds` |
| `gsc` | `search_console` | `resource.selectedGscSiteUrls` |
| `gbp` | `business_profile` | none |
| `meta` (ads) | `meta_ads` | `resource.selectedAdAccountIds` |
| `google_ads` | `google_ads` | `resource.selectedCustomerIds` |
| `sheets`, `shopify` | `google_sheets`, `shopify` | none |
| `linkedin_pages`, `linkedin_profile` | no link | none; say "connect it in Otto's settings" |

"My website and Google search" means `ga4` and `gsc`. Ignore providers that aren't in this table.

**One platform only.** Pull numbers for the platform the first win will use (Do step 4), not for every connected platform.

**Snapshot window.** The last 7 full days, ending yesterday. For the `total_value` calls below, `startDate` and `endDate` are both included: for a week ending Dec 14, pass Dec 8 and Dec 14. The four weeks before it are the four 7-day windows that end the day before this one starts, with no shared day. Dates use the timezone in settings; without one, use the date the client gives and don't ask. The usual post is the median views of posts at least 3 days old (by calendar date) from the 28 days ending yesterday.

- **Instagram** (with `igAccountId`): `meta_ig_account_insights`, `metricType: "total_value"`, metric `views`, once for the window and once for each of the four weeks before (five calls). The number is at `rows[].totalValue`. Keep `profile.followersCount`. Posts: `meta_ig_list_media` (rowLimit 30; the result is large, so if the client saves it to a file, read the file with code). If 30 came back and the oldest is less than 28 days old, call once more with rowLimit 60, and say how many days the usual post covers. Then `meta_ig_media_insights` with `views` in batches of 25 (26 ids are rejected). There the number is at `values[0].value` and is the post's total so far, not the week's.
- **Facebook** (with `pageId`): `meta_page_insights` for days 1 to 35 (daily `page_media_view`; a day's value is labelled with the next day's date). Posts: `meta_page_posts` (rowLimit 30), then `meta_page_post_insights` and use `post_media_view` as views. Sum the days into the same five weeks; the rules for the usual week and usual post are the same on every platform.
- **YouTube** (with `channelId`; both dates included): `youtube_channel_analytics`, dimension `day`, metric `views`, days 1 to 35; then dimension `video`, metrics `views`, sort `-views`, for the window (views inside the week, so line 3 may name the videos that carried it). Publish dates and views so far come from `youtube_list_recent_videos` (maxResults 50); its lifetime counts give the usual post. YouTube data can lag 1 to 3 days: if the last days are empty, give the dates the week covers and say so, and show counts only for that week: a short week is never compared with a full one.

**When a tool fails** (`ok: false`, an error, or empty where data should be):
- Instagram account insights fail: use post-level numbers only (this week's post views against the usual post).
- Post insights fail too: report what `meta_ig_list_media` shows (posts and comment counts in the window) and say the view numbers didn't load.
- YouTube analytics fail: `youtube_top_videos` for the window. If that fails too: `youtube_list_recent_videos` (maxResults 10). Its counts are lifetime (`statsAreLifetimeTotals: true`): call a video "this week's" only by `publishedAt`, and say "views so far".
- `youtube_list_channels` says YouTube isn't connected: don't show the error. The state comes from the checklist table in Do step 1.
- Say which number didn't load in one line and carry on. Never fill a gap with a guess.

## Do

**1. Build the checklist** for the platforms the user picked, plus the platform the first win uses if it is a different one:

| State | When |
|---|---|
| Connected | `connected: true` and the selection list (table above) has at least one id |
| Needs a fix | a `connectionId` exists but `connected: false`; or `connected: true` with an empty selection; or a Page in `meta_page_list` with an empty or missing `instagramBusinessAccountId` when Instagram is wanted; or the Instagram account the user wants is linked to a Page but its id isn't in `selectedIgAccountIds` |
| Missing | no entry for the provider, or `connected: false` with no `connectionId` |

An empty selection is "needs a fix" whatever `connected` says.

**2. Missing.** Call `otto_connect_link` with the source from the table. Give the link and one line on what it lets you do, for example:
- Instagram: "See which posts and reels reach people, and write the next ones from them."
- YouTube: "See which videos people watch and where they come from."
- Website and Google: "See what people search to find you and which pages lose them."
Name the one to connect first (the first platform the user picked). Say: "Open the link, sign in, pick your account, then come back here and say done."

**3. Needs a fix.** Say exactly what is wrong and how to fix it. When two cases fit one platform, use the first that fits, in this order:
- **Sign-in started, nothing picked** (a `connectionId`, empty selection): name only the platform in question. "Someone started the YouTube sign-in, but no channel is selected (or the sign-in expired). Open this link, sign in, and choose your channel before you save." Give `otto_connect_link` for that source. Leave every permission on at the sign-in screen.
- **Linked but not selected** (an Instagram account that shows on a Page but isn't in `selectedIgAccountIds`): "That account is linked to your Page but isn't selected in Otto. Open this link and select it."
- **Personal Instagram or not linked** (a Page with no `instagramBusinessAccountId`): "Otto can read Instagram only when it's a Business or Creator account linked to a Facebook Page." Steps, in the Instagram app (menu names can differ a little between app versions):
  1. Profile, then the menu, then "Account type and tools", then "Switch to professional account". Pick Business or Creator. If you see "Switch to personal account", you're already set.
  2. Link it to your Page: Edit profile, then Page, then choose your Facebook Page. No Page yet? Create one in Facebook first; it can be simple.
  3. Open the Instagram link from Otto, sign in with the Facebook login that manages the Page, and tick both the Page and the Instagram account.
- **No Page at all** (`pageCount: 0` with Meta connected), and Instagram is wanted: Instagram needs a Facebook Page behind it, so this one fix line may name both. Say a Page may exist without being selected; give step 2 above, then the link.

When the user says done, call `otto_list_connections` and `meta_page_list` again and update the checklist. Don't say it worked until the new result shows a selected account. If nothing has changed, say so and ask them to say done again in a few minutes; the result can lag.

**4. First win**, as soon as anything with numbers is connected. Use the first platform the user picked that is connected. If none of them is, use the first connected one in this order: Instagram, Facebook Page, YouTube, website. When it isn't the platform they asked about, say so in one line: "YouTube numbers will show here once the channel is selected; this is Instagram." Five lines:
1. **The week:** views for the 7 days against the usual week (the median of the four weeks before): "1,240 views, 1.6x your usual week of 780." Below usual, the same form down to 0.5x ("132 views, 0.9x your usual week of 149"); under that, say it in words ("about an eighth of your usual week of 7,050"). The cut-off uses the ratio rounded to one decimal, and the same rule applies to post ratios on lines 2 and 3. If the biggest of those four weeks is more than 5 times the smallest, there is no usual week: give this week and the range, and say when every week is lower, or every week higher, than the one before ("205 views this week; the four weeks before fell each week, from 29,300 to 530"). Account views count everything shown, ads and stories included; say so when Meta ads are connected.
2. **Posts this week:** the best one, with its views so far against the usual post. **None posted:** "Nothing posted this week." Then name the latest post that exists, its date and its views so far, against the usual post when there is one.
3. **The weakest** post this week, with its views so far against the usual post. Only one posted: say so, there is no weakest. None posted and the week total isn't zero: "This week's views came from things already published: older posts, and possibly stories or ads." Instagram gives each post's total only, so don't name which.
4. **Followers or subscribers:** the total now. Add the change only if there is an earlier value to compare.
5. **One thing to do this week**, based on lines 1 to 4. Nothing posted for 14 days or more: the one thing is to post again, modelled on the most-viewed post of the last 28 days. Otherwise: one more post like the best one in line 2, naming what to keep from it.

**Small numbers.** When a usual or a week's number is under 50, show counts, not percentages or ratios ("12 views this week; a usual week is about 20"). A post needs 100+ views to be called a winner on a quiet account. A post is never part of its own usual: leave it out before taking the median. With under 3 other posts in the 28 days there is no usual post: say it is too early to call one and show counts only.

**5. Ask "What do you want Otto to make?"** and point to one pack:

| They want | Pack | Say this to start |
|---|---|---|
| Reels, hooks, carousels, captions for Instagram | Otto Instagram creator pack | "study my Instagram" |
| YouTube titles, thumbnails, scripts, Shorts | Otto YouTube creator pack | "set up my YouTube" |
| Both, or one video turned into several posts | Otto Social + YouTube pack | "Monday report" |
| Facebook Page posts, comment replies, reviews as posts | Otto Facebook Page pack | "audit my content" |
| Website fixes, more people finding them on Google | Otto Site & SEO audit pack | "audit my site" |
| Less wasted ad budget | Otto Ads audit pack | "audit my ads" |
| A first post right now | This pack, prompt "Make my first post with Otto" | "make my first post with Otto" |
| They used Otto before and want what they first came for | What's new in Otto | "do what I originally wanted" |

If they want Otto to post, schedule or reply to comments by itself, check which tools this connection has (`otto-rules.md`, rule 5). If those tools aren't there, or a call is refused, say in one line: "Posting, scheduling and comment auto-replies are on Otto Pro. I can make the post and give you the steps to post it yourself." Don't say more about plans.

**6. Offer `brand-brain`** in the saved line, not as a second next step: "To keep your voice, offer and best posts too, say *set up my brand*."

## Output

Visual by default (artifact in claude.ai or Claude desktop, an HTML page in Claude Code or Cowork, a canvas in ChatGPT). Chat if settings say `output: chat` or the user asks. In chat it fits one screen:

```markdown
**<Verdict: one or two sentences, written last, every claim matching a number below.>**

| Platform | State | What to do |
|---|---|---|
| Instagram | Connected (<account name>) | Nothing |
| YouTube | Needs a fix: signed in, no channel picked | <link>: sign in again and tick your channel |
| Website | Missing | <link>: see what people search to find you |

**Your last 7 days on <platform>** (<Mon D> to <Mon D>; <what each usual is built from, for example "usual post: 35 posts over 28 days", or why there isn't one>)
1. <week total vs usual>
2. <best post, or "Nothing posted this week" + latest post vs usual>
3. <weakest post, or what carried the week>
4. <followers or subscribers now>
5. <one thing to do this week>
<One line per number that didn't load, if any.>

**What do you want Otto to make?**
Saved: <brand/settings.md updated (workspace, accounts, platforms) | the settings to keep in memory>. To keep your voice, offer and best posts too, say *set up my brand*.
```

After they answer, reply with the one pack and the phrase that starts it. If that pack needs a platform that isn't connected yet, say "once YouTube is connected".

Settings are saved once, at the end, and only on a run that reaches the snapshot. In a working folder, write `brand/settings.md` (create it if it isn't there) with one line each for `workspace`, `instagram`, `facebook`, `youtube`, `platforms`, `output` and `timezone`, and say so in the Saved line. Save the account chosen for each platform, in scope or not; for a platform with no account selected write "not connected yet", for one with several selected and none chosen write "not chosen (<N> selected)", and for an unknown timezone write "not set". With no folder, save to memory or print those lines for the user to keep.

Nothing connected yet: show the checklist with a link on each row, and "Come back and say done; I'll show your last 7 days." No empty snapshot.

## Never

- Call a tool that posts, replies, schedules, deletes, hides, uploads, changes ads or changes a connection. Connecting happens only through a link the user opens.
- Show a number that didn't come from a tool result, or call a lifetime YouTube count "this week's".
- Answer for one account when there are several, or call a data tool before the workspace and account are known.
- Say posting, scheduling, comment auto-replies or the Otto app are included unless this connection has the tool and it worked.
