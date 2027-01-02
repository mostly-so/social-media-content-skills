---
name: viral-ugc-library
description: Search Mostly's free library of viral UGC - TikTok posts for real products and apps (beauty, supplements, fashion, home, food, pets, tech, software) that beat their account's usual views - and open any post's hook, beats and why it worked. Use when the user wants examples, references or inspiration for a product or category, asks "show me viral UGC for X", "what formats work for supplements", "examples of unboxing videos", "which brands win with UGC", or wants proof before making content. Free; no credits.
---

# Viral UGC library

A library of product posts that took off, saved daily by Mostly and free to search. Start here before paying for live searches: it is instant and costs nothing. Free accounts get 25 different posts a day; paid plans are unlimited, up to 200 new posts an hour. Seeing a post again does not count, so filter first instead of paging through everything.

**Calling Mostly:** use the Mostly MCP tools if they're connected, otherwise `mostly tools call <tool> --args '<json>'`. Setup: the `mostly` skill.

## Find posts → `search_library`

- `query`: the product or idea in plain words ("retinol serum", "air fryer", "protein powder"). Leave it empty to browse a category.
- `category`: `BEAUTY`, `SUPPLEMENTS_WELLNESS`, `FITNESS`, `FASHION`, `HOME_KITCHEN`, `FOOD_DRINK`, `PETS`, `BABY_KIDS`, `TECH_GADGETS`.
- `kind`: `APP` for apps and software, `PRODUCT` for physical products. For an app or SaaS, start with `APP`.
- `appTopic`: one type of app: `AI tool`, `Creative app`, `Learning app`, `Health app`, `Money app`, `Social app`, `Lifestyle app`, `Business tool`, `Game`.
- `brand`: a slug from `list_library_brands`, or a brand name.
- `language`: a two-letter code (`es`, `fr`, `ar`, `id`, `pt`) or `all`. English when left out (every language if no English post matches), so pass it when the user sells in another language. Accents in the query are optional: `son moi` also finds `son môi`.
- `sort`: `views`, `multiplier` (how far it beat the account's usual views), `newest`; with a query the default is best match.
- `format`, `hook`, `productShown`: set on nearly every post. Use them to narrow, not to start.
- `mediaType`, `minViews`, `postedWithinDays`, `page` (24 a page).

Each post has `id`, `postUrl`, `thumbnailUrl`, `caption`, `views`, `multiplier`, `paidReach`, `brand`, `category`, and `tags` (format and hook; the rest once broken down). `paidReach` is `Partner`, `Promoted` or `Likely boosted` when some of the views were paid for; prefer posts without it as proof of what works on its own, and say so when you use one. Searches are free (a generous daily allowance per account).

With a `query` or `brand`, the first page also has `brandPosts`: up to 12 more creator posts about the brands Mostly tracks, with `url`, `brand`, `idea`, `format` and `views` (`brandPostsTotal` is how many match). They have no `id`, so `get_library_post` can't open them: use `get_library_brand` for the rest of that brand's posts, or `import_creative` the url to remake one. They haven't been shown to beat the account's usual views, so treat them as extra examples, not proof.

## Open one → `get_library_post`

`id` from a search. Returns the breakdown: format, hook (verbatim and as a reusable pattern), beats in order, pacing, style, CTA, why it worked and how another brand could remix it, plus `transcript`, what is said word for word (null when nobody speaks). A post nobody has opened before is broken down on the spot (about 30 seconds) and counts toward a daily allowance of new breakdowns; posts already broken down are unlimited.

## Who's winning → `list_library_brands`

Brands in the library with posts, total views, views in the last 30 days and creators. `category`, `kind` (`APP` or `PRODUCT`) and `sort` (`views`, `recent_views`, `posts`). Pass a brand's `slug` to `search_library`.

## One brand in depth → `get_library_brand`

For brands with `hasReport: true`: every creator TikTok found about the brand, with total views, posts over 100K, new posts a week, views by the month posts went up, formats and how each does, who brings the views, top creators and one-line ideas from the best posts, plus the posts with filters (`format`, `language`, `creatorSize`, `paidOnly`, `sort`). Free accounts get 5 reports a day with the top 12 posts; Starter and Pro get 100 a day, every post and creators' public emails (500 a month on Starter, 2,000 on Pro; `creatorEmailsUsedUp` is true when the month ran out). Use it for "how does X do UGC", competitor comparisons and finding creators. To remake one of these posts, `import_creative` its url first.

## Output

1. **Examples table**: link, brand or account, views, multiplier, format (when tagged), the hook (first line or `hookText`).
2. **What they share**: 2-4 patterns across the strongest posts (format, hook type, how the product is shown), each backed by the posts that show it. Open the top 2-3 with `get_library_post` for real evidence.
3. **Next step**: offer to make the user's version of one: `remix_creative` or `clone_creative` with `creativeId` = the post's `id` (see `remix-winning-post`, `clone-viral-carousel`), or to go live for anything the library doesn't cover (`outlier-post-finder`, 1 credit per platform).
