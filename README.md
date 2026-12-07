# Somix

Cursor plugin that connects agents to [Somix](https://somix.ai) through Somix's official remote [Model Context Protocol](https://modelcontextprotocol.io/) server at `https://api.somix.ai/mcp`. Somix is a product of Mixture LLC.

Create and publish on-brand social media content for your business. Draft posts from your own photos or with AI, and publish only what you approve.

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **Somix**.
3. Click **Install**, then complete the Somix sign-in prompt and approve access.

Or run `/add-plugin somix` in chat.

In Grok Bot, open **Settings → Plugins**, install **Somix**, and complete the same Somix sign-in.

## MCP

```json
{
  "mcpServers": {
    "somix": {
      "type": "http",
      "url": "https://api.somix.ai/mcp",
      "placement": "server"
    }
  }
}
```

The server uses the Streamable HTTP transport. Auth is OAuth 2.0 (authorization code with PKCE S256) with Dynamic Client Registration, so there is no API key or client ID to configure. Cursor or Grok Bot prompts for Somix sign-in when the plugin connects. Each user signs in with their own Somix account, and the approval page shows which app is asking and what it will be able to do before you allow it.

`"placement": "server"` makes Grok Bot dial the server through the hosted MCP path.

## Before you connect

You need a Somix account ([sign up](https://somix.ai)) with at least one brand. AI-generated content uses credits from your Somix balance; posts made from your own uploaded media use no credits. To publish, the brand needs a connected social account in Somix, and you must grant publishing on the Somix approval page.

## Tools

The connector has nine tools.

| Tool | What it does |
| --- | --- |
| `get_account` | Reads your current Somix team, your role, the plan and the available credits. |
| `list_brands` | Lists the brands in your current team. |
| `get_brand` | Reads one brand's profile: voice, audience, content pillars and connected social accounts. |
| `get_generation_capabilities` | Reads which content formats can be generated right now and which platforms accept each format. |
| `create_content` | Creates AI-generated content for a brand (still post, carousel, video, email or blog) using the team's credits. Creates a draft only; it does not publish. |
| `get_content_status` | Reads the status and result of content created with `create_content`. |
| `upload_media` | Stores your own photo or video (JPEG, PNG, WebP or MP4) in the brand media library, from a public URL or an uploaded file. GIF is not supported. Does not create or publish a post. |
| `create_post_from_media` | Creates a social draft from your own uploaded media, with the caption exactly as written and no AI image. One image becomes a still post, several images a carousel, and one MP4 a video. Nothing is posted. |
| `publish_content` | Publishes or schedules a finished social post to the brand's connected accounts, in two steps (see below). |

The hosted server is the source of truth for tool names and schemas.

## Publishing: two-step confirmation

Publishing always takes two steps. `publish_content` first returns a full preview: the exact caption for each platform, the accounts, the time, and every image or video. Somix only publishes now, or schedules for later, after you explicitly confirm. Emails and blog posts are not published from assistants.

Somix cannot change brand settings, delete content, connect social accounts, buy credits or manage your team from an assistant.

## Example prompts

1. "Show me my Somix account and which brands I can use."
2. "Draft an Instagram post for my brand about our weekend hours."
3. "Upload this photo to my Somix brand library, then create a post with the caption 'Weekend hours start at 10.' Show me the preview, don't publish yet."
4. "Upload these product photos and make an Instagram carousel. Preview only."
5. "Publish the post we just previewed." (Somix shows the preview again and waits for your explicit confirmation.)

## Disconnecting

Remove Somix from the plugin or connector settings in Cursor or Grok Bot at any time. Posts that are already scheduled stay scheduled; cancel them in Somix if you no longer want them to go out.

## Links

- Website: https://somix.ai
- Support: https://somix.ai/support
- Privacy Policy: https://somix.ai/privacy
- Terms of Service: https://somix.ai/terms
- Contact: hi@somix.ai

## License

MIT. See [LICENSE](LICENSE). The license covers this plugin package (the manifest, MCP configuration and documentation in this repository). The Somix service itself is governed by the Somix Terms of Service.
