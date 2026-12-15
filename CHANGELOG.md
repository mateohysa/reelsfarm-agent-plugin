# Changelog

## 1.0.18 - 2026-12-15

- The Claude directory refused 1.0.17: the listing did not say that other AI models write part of the answer. The Claude README now names them: DeepSeek writes slide text, and Google's Gemini models on Vertex AI read slideshows to recreate, place text and describe products. Search uses Cloudflare Workers AI and writes no text.

## 1.0.17 - 2026-12-15

- The Claude directory's automatic text check refused 1.0.16, because the new content ideas skill named a web address and address fields. The skill now says "its page in ReelsFarm" and "the plans page" instead. What the skill does does not change.

## 1.0.16 - 2026-12-14

- The Claude directory refused 1.0.15 under its media policy ("Drafts generation jobs your service renders"): Make my version of a library video saved a draft of an AI video job. In the Claude plugin, library videos now play in the card and open their page on reelsfarm.com (View in ReelsFarm), and Make my version makes slideshows only. The content ideas skill, the README and the description say so. The ReelsFarm server serves the matching Claude views and tool text.

## 1.0.15 - 2026-12-14

- Targets ReelsFarm MCP 3.22.0 and contract `2026-12-14.1`.
- The Claude plugin icon goes back to `claude/icon.png`, where the live version keeps it: the directory refused 1.0.14 because its icon had moved. The icon itself does not change.
- The Claude plugin's description and README lead with what users ask and get: library videos and slideshows that fit their product, their own version saved in ReelsFarm, slideshows, and publishing. Browsing is free; the README no longer says a plan is needed to start.
- A new Claude skill, content ideas: `reelsfarm_get_account` with `topic` and `format` first, `reelsfarm_show_video_examples` (library videos only on Claude, with an honest `match`) and `reelsfarm_find_slideshow_templates` for more, and `reelsfarm_make_from_example` for "make my version", pressed on a card or typed in the chat. Without a plan, or for a video, it saves a draft in ReelsFarm and returns a link.
- The slideshow skill calls the make tools also without a plan (they save a draft with a link instead of answering that a plan is needed), and calls the queue only when asked.
- The root skills (the ChatGPT app and the root plugin) follow MCP 3.22.0 too: without a plan the make tools save a draft in ReelsFarm and return a link, so the skills no longer stop with "making one needs a plan". The video skill shows library videos that fit the user's business with `reelsfarm_show_video_examples` (`show: styles` for the style clips) and makes the user's version of one with `reelsfarm_make_from_example`. The price and queue tools run only when the user asks about prices or waiting jobs.

## 1.0.14 - 2026-12-07

- Targets ReelsFarm MCP 3.20.0 and contract `2026-12-07.1`.
- Every skill passes what the user promotes to `reelsfarm_get_account` as `topic` when the user said it. For an account without a plan, that result shows a card with slideshows from the ReelsFarm library for products like the user's.
- Without a plan, the slideshow skill no longer calls `reelsfarm_find_slideshow_templates` again after that card: it says in one sentence that making one needs a plan.

## 1.0.13 - 2026-12-04

- The Claude plugin icon moves to `claude/.claude-plugin/icon.png`, where the Claude plugin directory looks for it. The icon itself does not change.

## 1.0.12 - 2026-12-04

- The Claude plugin connects to the new endpoint `https://mcp.reelsfarm.com/claude/mcp`. It serves the ReelsFarm MCP 3.19.0 directory tools without AI image, video, and audio generation, automations, and slideshow formats, because Anthropic's Software Directory Policy does not list such tools.
- The Claude plugin keeps the slideshow and publishing skills, without the steps for the tools it does not have. The avatar, product scene, and UGC video skills stay in the root plugin and the ChatGPT app.
- Targets ReelsFarm MCP 3.19.0 and contract `2026-12-03.1`. On the directory endpoints a prepare tool only prepares, and a card in the chat shows the cost, starts the job with one button and shows the result.
- The skills of the root plugin and the ChatGPT app do not change.

## 1.0.11 - 2026-11-29

- Make a requested slideshow at once on an account with a plan: pick the template that fits best for `reelsfarm_prepare_recreate_slideshow`, or write the slides the user describes. Without a plan, show templates and say that making one needs a plan.
- Matches the ReelsFarm MCP 3.18.0 server text of 2026-11-29: example tools are for ideas, and for make requests on accounts without a plan.

## 1.0.10 - 2026-11-25

- Match ReelsFarm MCP 3.18.0 and contract `2026-11-25.1`.
- Guide the free examples, which work on every account without a plan or credits: `reelsfarm_find_slideshow_templates` (slideshow templates from the template library), `reelsfarm_find_image_examples` (product, people and infographic images, plus community photos for slides) and `reelsfarm_show_video_examples` (the Look, Shots and camera move clips of the Videos box).
- When a tool answers that the account needs a plan, show the matching examples once, then say that making one needs a plan.
- Show more examples with `exclude`, which leaves out the ones already shown.

## 1.0.9 - 2026-11-17

- Match ReelsFarm MCP 3.17.0 and contract `2026-11-16.1`. The directory endpoint `https://mcp.reelsfarm.com/plugin/mcp` now offers the 3.17.0 tools for review.
- Guide Recreate: copy a public TikTok photo slideshow, or a Slideshow Ideas slideshow, for a saved product as a draft.
- Guide saved slideshow formats and review batches of 1 to 50 slideshows.
- Guide products with up to 6 photos, App Store links, and product updates.
- Guide saving prompts to the user's prompt library.
- Update the video models (`seedance-2.5`, `veo-3.1`, `veo-3.1-fast`, `gemini-omni-1.2-flash`), the prompt rewrite, and the Style choices.
- Update the image models and the size choices of Nano Banana Pro and FLUX 3.
- Instagram and Facebook connect natively for every account. Remove the managed account guidance and the AI Clone mentions.

## 1.0.8 - 2026-10-13

- Use the rounded ReelsFarm logo from the ChatGPT listing as the Claude plugin icon.

## 1.0.7 - 2026-10-13

- Match ReelsFarm MCP 3.8.1 and contract `2026-10-13.2` with 154 public tools.
- Confirm prepared actions with the operation-specific tool named in `confirmationTool`. MCP 3.7 removed `reelsfarm_confirm_action` from the public tools.
- Add the Claude plugin in `claude/`, for Anthropic's directory. It connects to the directory endpoint `https://mcp.reelsfarm.com/plugin/mcp`.
- Save characters from a generated avatar's `imageUrl`.

## 1.0.6 - 2026-10-11

- Match ReelsFarm MCP 3.6.0 and contract `2026-10-11.1`; the 110 public tools are unchanged.
- Guide editing a scheduled post before it publishes: time, caption, and the settings of its existing destinations through `platforms`, read from the `settings` returned by `reelsfarm_list_scheduled_posts`.

## 1.0.5 - 2026-10-08

- Match ReelsFarm MCP 3.5.0 and contract `2026-10-07.1` with 110 public tools.
- Guide Videos workbench generation and polling, including the one-video-job limit.
- Guide Product and Infographics image templates and the Nano Banana 2.1 model.
- Guide slideshow effort presets and visual reference aspect ratios.
- Use video library categories and totals, gallery image categories, and managed Instagram and Facebook accounts.

## 1.0.4 - 2026-09-27

- Match ReelsFarm MCP 3.4.0 and contract `2026-09-27.1`.
- Guide native Instagram Reel publishing with the `instagramShareToFeed` setting and Reels tab default.

## 1.0.3 - 2026-09-25

- Updated the composer and listing logo with a white outline for dark-mode visibility.

All notable changes to this public plugin package appear here.

## 1.0.2 - 2026-09-25

- Align all five workflows with Review, Creator, and Autopilot execution.
- Preserve explicit approval before confirming a prepared action.
- Use bounded job waits and recorded progress for generation and export.
- Apply account-specific publishing schemas, rules, and limits before preparation.

## 1.0.1 - 2026-09-16

- Added strict ReelsFarm result-provenance and completion rules to all five skills.
- Added the required avatar-to-Seedance handoff through a completed ReelsFarm avatar URL.
- Prohibited client-native media substitution and product upload sessions for avatar handoff.
- Added a regression test for the prepare, confirm, poll, and animate sequence.

## 1.0.0 - 2026-09-15

- Added the portable Agent Plugins manifest.
- Added Cursor, OpenAI, and xAI MCP package files.
- Added five ReelsFarm workflow skills.
- Added public listing assets and marketplace submission notes.
- Added schema, live contract, and sensitive-data validation.
