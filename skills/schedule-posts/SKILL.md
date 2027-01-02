---
name: schedule-posts
description: Turn finished Mostly carousels, videos or images into scheduled TikTok, Instagram, YouTube, X, LinkedIn, Facebook, Threads, Pinterest, Bluesky, Google Business, Discord, Mastodon, Telegram and Slack (beta) posts - native captions, connected accounts, posting times - and manage the queue (reschedule, cancel, retry failed posts). Use when the user says "post this", "schedule these for next week", "make a posting plan", "what's scheduled", "move Tuesday's post", or a post failed.
---

# Schedule posts

Agents create **drafts**. A draft goes out only when it's published: the user approves it in Mostly under **Publish**, or, when the user has told you to publish or schedule it, you call `publish_post` (step 5). Say which one happened every time, so nobody thinks a post is live when it isn't.

**Calling Mostly:** use the Mostly MCP tools if they're connected, otherwise `mostly tools call <tool> --args '<json>'`. Setup: the `mostly` skill.

## 1. Check the accounts

`list_integrations` (with `brandId`; `isBrandScoped` marks the brand's own accounts) shows the connected accounts and any that need reconnecting. Note each account's `accountId` when a platform has more than one account, or when the user names the accounts to post from. Missing a platform → `get_connect_link` with `platform` (`TIKTOK`, `INSTAGRAM`, `YOUTUBE`, `TWITTER` for X, `LINKEDIN`, `FACEBOOK`, `THREADS`, `PINTEREST`, `BLUESKY`, `GOOGLE_BUSINESS`, `DISCORD`, `MASTODON`, `TELEGRAM`) and give the user the link.

## 2. Make sure the media is ready

- Carousel: every slide rendered (`get_slide_deck`; CLI `mostly slides get <id>`).
- Video: a finished storyboard export (`get_storyboard_export` says `COMPLETED`).
- Anything else: the image or video URLs.

## 3. Write the caption

Native to each platform: hook in the first line; TikTok and Instagram 3-5 relevant hashtags; LinkedIn no hashtag wall, a clear point of view; X short; Google Business up to 1,500 characters with one photo (no video) and an optional button link; Threads 500 characters at most (emoji count as several), up to 20 images or videos; Pinterest a searchable description up to 800 characters with a title, one video or up to 5 images; Bluesky 300 characters at most, up to 4 images or one video; Mastodon 500 characters on most servers (links count as 23), up to 4 images or one video; Telegram 4,096 characters, or 1,024 with media, up to 10 photos and videos, plain text only. Check `search_brand_memory` for the brand's voice and posting rules first.

**One post per piece of media.** When the same video or carousel goes to several accounts with different captions (a founder's X and the brand's X, or TikTok + Instagram + YouTube), make one post with a caption per account, not one post per account.

## 4. Create the draft

`create_post_draft` with:
- `content`: the main caption (accounts without their own use it)
- `accounts`: the exact accounts, each `{ accountId, caption, title, tiktokPrivacyLevel }` (`null` for any you don't set). Use it whenever a platform has more than one account or the captions differ, e.g.
  ```json
  [
    { "accountId": "ca_founder_x", "caption": "Founder take…", "title": null, "tiktokPrivacyLevel": null },
    { "accountId": "ca_brand_x", "caption": "Brand version…", "title": null, "tiktokPrivacyLevel": null },
    { "accountId": "ca_linkedin", "caption": "Longer LinkedIn post…", "title": null, "tiktokPrivacyLevel": null }
  ]
  ```
- or `platforms`: e.g. `["TIKTOK", "INSTAGRAM"]`; every account of the brand on those platforms is targeted (pass `brandId` over MCP when the workspace has several brands)
- one source of media: `slideDeckId` (carousel, slides in order), `storyboardExportId` (video), or `mediaUrls`
- `scheduledFor`: ISO 8601 with the user's UTC offset (`2026-12-01T09:00:00+08:00`); null posts right after approval
- `title`: optional (TikTok photo posts show up to 90 characters; YouTube uses it as the video title, or set it per account)
- TikTok: posts go out to Everyone with comments, duet, stitch and recommended music on. Change them when the user or brand memory says so: `tiktokPrivacyLevel`, and `tiktok` (top level, or per account) with `allowComments`, `allowDuet`, `allowStitch`, `autoAddMusic` (photo posts; turn off when the slides should be silent), `aiGenerated` (AI label on videos), `disclosure` (`YOUR_BRAND` when the post promotes the brand's own product, `BRANDED_CONTENT` for a paid partnership), `sendToDrafts` (lands in the account's TikTok drafts so the user can add a sound and post from the app)
- Instagram trial reel: to test a single-video reel on non-followers before it reaches the profile, set `instagram: { trialReel: "MANUAL" }` on that account (the user checks results in the Instagram app after about a day and shares it to their profile there), or `"SS_PERFORMANCE"` to let Instagram share it if it performs well. Only accounts connected with Mostly's own Instagram login can do it (`canAutoDm` in `list_integrations`)
- Pinterest: `pinterest: { board, link }` on the account picks the board (name or id from `boards` in `list_integrations`; null = the default board) and the web page the Pin opens, such as the product page

TikTok, Instagram, YouTube and Pinterest need media; YouTube needs exactly one video.

## 5. Publish or schedule

- **The user said to publish or schedule it** ("post it", "schedule these for Thursday 9pm", or a standing rule like "schedule without asking"): call `publish_post` with the draft's `id`. It schedules when the post has a future `scheduledFor` (or pass one), and publishes right away with `scheduledFor: null`. It fails with the reason if something is missing: fix it with `update_post` or ask. Then report the scheduled time per account.
- **Otherwise:** tell the user the drafts are waiting in **Publish → Drafts** at mostly.so for them to approve.

`publish_post` is on the full Mostly MCP (`/api/mcp`) and the CLI, not on the research connector; without it, leave drafts for the user.

## 6. Plan a schedule

For a batch, spread posts out: about one a day per platform, at times the user's audience is awake, never two on one platform within a few hours. Show the plan as a table (date and time, platforms, post, caption's first line) before creating the drafts.

## Manage the queue

| Need | Call |
|---|---|
| What's drafted, scheduled, published or failed | `list_posts` (filter by status, platform or text) |
| One post's status and live links | `get_post` |
| Change caption, media, accounts (with a caption per account), platforms or time | `update_post`; `accounts` replaces the post's accounts; a new `scheduledFor` reschedules it |
| Unschedule | `cancel_post`; it goes back to drafts |
| Remove a post for good (any status) | `delete_post`; confirm first. A published post stays live on the platform |
| A post failed | `get_post` for the error, fix it (often a reconnect), then `retry_post`; it posts only to the channels that failed |

Published posts can't be edited.

## Automations (n8n, Make, Zapier, scripts)

When the user wants posting to run without a chat, such as from a spreadsheet, an n8n workflow or a cron job, point them at the REST API with an API key from **Settings → API & MCP** (`Authorization: Bearer mst_live_…`):

- `GET https://mostly.so/api/v1/accounts`: account ids to post to.
- `POST https://mostly.so/api/v1/posts`: the same fields as `create_post_draft`, and it schedules the post in one call (`draft: true` keeps it as a draft instead). Plan limits answer `402 PLAN_LIMIT`.
- `GET` / `DELETE https://mostly.so/api/v1/posts/{id}`: status and live links, or remove it.
- `POST https://mostly.so/api/v1/webhooks` with `{ "url": "…" }`: Mostly POSTs `post.published` and `post.failed` with the full post, signed in `x-mostly-signature`.

Guides: https://mostly.so/docs/api/posts, https://mostly.so/docs/api/webhooks and https://mostly.so/docs/api/n8n. Ready-made n8n workflows (Google Sheets scheduler, live links + Slack alerts) import from the n8n guide.
