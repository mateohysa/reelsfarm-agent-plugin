# ReelsFarm

ReelsFarm creates short-form social content. Use this plugin to write, design, and export slideshows with ReelsFarm, then schedule or publish approved posts to the social accounts you connected in ReelsFarm.

## What the plugin includes

Two skills guide Claude through each workflow:

- **Slideshows**: find slideshow templates, write and revise slide text, recreate a public photo slideshow for your product, and render and export the slideshow.
- **Publishing**: check a post against each platform's rules, then schedule it or publish it now.

Claude can also manage your products, your media library and collections, and your Trash.

## How it works

The plugin adds one remote MCP server: `https://mcp.reelsfarm.com/claude/mcp`. When you connect, Claude opens the ReelsFarm sign-in page, and you approve access with OAuth. The plugin stores no keys and runs no code on your computer.

Claude sends ReelsFarm the prompts, settings, and saved media you choose for each task. ReelsFarm writes slide text with its AI model providers, places your photos and the photos it finds on the slides, and keeps the result in your ReelsFarm library. This plugin does not generate images, video, or audio with AI. ReelsFarm posts to a social account only when you ask, using the accounts you connected in ReelsFarm.

Each paid action, schedule, or publish is prepared first and runs only after you approve it, in every connection mode. New connections start in Review mode. In your ReelsFarm account settings you can choose Creator or Autopilot mode, which let Claude make other changes, such as editing a slideshow draft, without a separate approval.

## Requirements

- A ReelsFarm account with an active plan.
- A connected social account for scheduling and publishing.

## Links

- Website and documentation: https://reelsfarm.com/mcp
- Privacy policy: https://reelsfarm.com/privacy
- Terms of service: https://reelsfarm.com/terms
- Support: https://github.com/mateohysa/reelsfarm-agent-plugin/issues

## License

MIT. See [LICENSE](LICENSE).
