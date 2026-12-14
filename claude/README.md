# ReelsFarm

See which short videos and slideshows work for products like yours, then turn the one you like into your own post with ReelsFarm.

## Ask Claude things like

- "Show me video ads that work for my candle brand."
- "What should I post for my language learning app?"
- "Make my version of that slideshow for my bakery."
- "Write a five-slide slideshow about morning routines and export it."
- "Schedule it for Friday at 9 on my connected account."

## What you get

- **Ideas that already worked.** Claude searches the ReelsFarm library of short videos and slideshows and shows the ones that fit your product or niche, with their views, the angle they take and how they are made. When the library has nothing for your kind of business yet, Claude says so and shows formats that work for any business. Browsing is free on every ReelsFarm account.
- **Your own slideshow, one click away.** Press Make my version on a slideshow, or ask Claude. With a plan, Claude prepares it for your approval. Without one, ReelsFarm saves the request in your account, and the link opens it in ReelsFarm with everything filled in. Each video opens its page on reelsfarm.com.
- **Slideshows, written and exported.** Claude writes and revises slide text, recreates a library slideshow for your product, and exports the slides.
- **Posts, scheduled or published.** Claude checks a post against each platform's rules, then schedules it or publishes it on the social accounts you connected in ReelsFarm.

## Plans

Browsing videos and slideshows and saving a slideshow request are free. Making a slideshow, exporting it and publishing need a ReelsFarm plan. Claude shows the price on a card, and nothing runs or costs credits until you approve it.

## How it works

The plugin adds one remote MCP server: `https://mcp.reelsfarm.com/claude/mcp`. When you connect, Claude opens the ReelsFarm sign-in page, and you approve access with OAuth. The plugin stores no keys and runs no code on your computer.

Claude sends ReelsFarm the requests, settings and saved media you choose for each task. ReelsFarm writes slide text with its AI model providers, places your photos and photos it finds on the slides, and keeps the result in your ReelsFarm library. This plugin does not generate images, video or audio with AI. ReelsFarm posts to a social account only when you ask, using the accounts you connected in ReelsFarm.

Each paid action, schedule or publish is prepared first and runs only after you approve it. New connections start in Review mode. In your ReelsFarm account settings you can choose Creator or Autopilot mode, which let Claude make other changes, such as editing a slideshow draft, without a separate approval.

## Links

- Website and documentation: https://reelsfarm.com/mcp
- Privacy policy: https://reelsfarm.com/privacy
- Terms of service: https://reelsfarm.com/terms
- Support: https://github.com/mateohysa/reelsfarm-agent-plugin/issues

## License

MIT. See [LICENSE](LICENSE).
