---
name: reelsfarm-content-ideas
description: Show ReelsFarm library videos and slideshows that fit the user's product, and save the user's own version as a draft in ReelsFarm. Use when the user asks ReelsFarm what to post, for video, reel, ad or slideshow ideas or examples, or to make a video, a reel or an ad.
---

# ReelsFarm content ideas

Show the user what already works for products like theirs, then save their own version in ReelsFarm, where they finish it. This plugin makes no video or image: making them happens in ReelsFarm.

## First call

When the user asks ReelsFarm for ideas, examples or a video, reel or ad, call `reelsfarm_get_account` first. Pass what the user promotes as `topic`, in their words, and what they asked for as `format`: `video` for a video, reel, ad or clip, `slideshow` for a slideshow or carousel, `any` for anything else.

For an account without a plan, the result shows a card with videos and slideshows from the ReelsFarm library for products like the user's. `startCard.note` says what the card shows, and `startCard.items` lists its examples in order, with `kind` and `exampleId`. Say in one short sentence what the card shows; do not list the examples again, and do not call the search tools for the same request. When the card asks what the user promotes, let them answer on the card.

## More examples

- Videos: call `reelsfarm_show_video_examples` with the user's request and what they promote as `topic` in a few English words. Its `match` says how well the library covers the request: `close` (videos for it), `near` (the closest it has; say "closest") or `formats` (the library has nothing for that business yet; say so, and that the card shows formats any business can use). Never present a `near` or `formats` video as made for the user's business.
- Slideshows: call `reelsfarm_find_slideshow_templates` with the request, `topic`, and `promotes` and `niche` when they are clear.
- For "show me more", call the same tool again with the IDs already shown as `exclude`.

Each example shows on a card; do not repeat every example in text. Both tools work on every account, without a plan or credits.

## Make my version

The card's Make my version button saves the user's version. When the user asks for it in the chat instead, such as "make my version", "make the second one" or "one like the first video for my bakery", call `reelsfarm_make_from_example` yourself:

- `kind` and `exampleId`: the example the user means. Use the one whose Make panel they opened on the card, else the one they name or number (from `startCard.items`, `videos[].postId` or `templates[].slideshowIdeaId`). When several are shown and it is unclear, ask which one with a short numbered list.
- `productContextId`: when the user names one of their products from `reelsfarm_list_product_contexts`.
- `text`: what the user said about their product or their version.

A video, or any request from an account without a plan, is saved as a draft in the user's ReelsFarm account: the result gives a link, and the card shows Open in ReelsFarm. Give the user that link and say in one sentence that they finish it in ReelsFarm; making it needs a plan, which they can choose there. A slideshow on an account with a plan is prepared instead: follow the confirmation steps of the slideshow skill.

## Typed buttons

When the user types what a card button does, do the same thing:

- Open in ReelsFarm: give the link the card shows.
- See plans: give `plansUrl` from `reelsfarm_get_account`.
- Show more: call the same search again with `exclude`.

## Result integrity

A saved draft made nothing. Never say that a video, image or slideshow was made until a ReelsFarm job reports it complete. Do not make or show your own images as previews, mockups or inspiration for something ReelsFarm will make; show only what ReelsFarm returns.
