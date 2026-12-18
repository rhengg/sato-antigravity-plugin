# Sato Player plugin for Antigravity

Manage your [Sato Player](https://satoplayer.com) account from Google Antigravity. You can upload and publish videos, create and restyle video players, get embed codes and drop them into your project, and check your plan usage, all by asking the agent in plain language.

## Install

Install **Sato Player** from the Antigravity Marketplace (**Customizations → Marketplace**), or from the CLI straight from this repo:

```
agy plugin install https://github.com/rhengg/sato-antigravity-plugin
```

The first time the agent uses a Sato tool, your browser opens the Sato sign-in and permission page. Sign in with your Sato account and click **Allow**. You never share a password or API key with Antigravity.

To try a local checkout, run `agy plugin install /path/to/sato-antigravity-plugin`, or place the folder in `.agents/plugins/` in your workspace.

## What's included

- **MCP server `sato`**: connects to Sato's hosted MCP server at `https://api.satoplayer.com/mcp`. It shows up in Antigravity as `sato-player_sato`. It provides tools for videos (list, get, upload link, confirm upload, captions, transcoding, delete), players (list, get, create, update, sources, version, embed code, delete) and usage (current usage, bandwidth history, subscription).
- **Rule `sato-player`**: a model-decision rule that points the agent at the Sato tools and skills, and requires confirmation before deletes.
- **Skills**
  - `browse-library`: search and look up videos and players, and see which players use a video.
  - `player-sources`: add, replace, update or remove the videos in a player.
  - `player-version`: pin a player to a script version or reset it to the latest.
  - `delete-video`: safely delete a video after checking which players use it.
  - `publish-video`: upload a video and turn it into an embeddable player.
  - `player-styling`: turn requests like "brand colour #FF5A36, loop, hide volume" into player settings.
  - `usage-report`: summarise bandwidth, storage and plan limits.
  - `captions`: generate captions or transcripts and turn on adaptive (HLS) streaming.
  - `embed-player`: add a responsive player embed to HTML, React, Next.js, WordPress, Webflow and more.
  - `troubleshoot-player`: step through why a player won't play or an embed broke.
  - `delete-player`: safely delete a player after showing which embeds will break, optionally also deleting videos only it uses.
  - `library-cleanup`: find unused videos, empty or duplicate players and storage hogs, then delete only what you confirm.

## What this plugin sends and runs

- The plugin has no hooks, scripts or local servers. It holds only configuration and Markdown instructions.
- Antigravity sends requests only to `https://api.satoplayer.com`:
  - The MCP endpoint `/mcp`.
  - The OAuth endpoints `/.well-known/*`, `/oauth/register` and `/oauth/token`, used for sign-in.
- Sign-in uses OAuth 2.1 with PKCE in your browser, through `https://app.satoplayer.com`.
- Every tool acts as the signed-in user, with the same permissions as the Sato dashboard.

## Permissions

| Access | What the agent can do |
|---|---|
| Read | List and view videos, players, embed codes and usage |
| Write | Also create, change and delete videos and players |

Delete and remove tools are marked destructive, and the skills and rule tell the agent to confirm with you first. You can disconnect Antigravity at any time under **Connected apps** in the Sato dashboard.

## Requirements

- A Sato account. Video and player tools need an active subscription. Usage tools always work.
- Captions and adaptive streaming depend on your plan.

## Also available

- Claude Code plugin: [rhengg/sato-claude-plugin](https://github.com/rhengg/sato-claude-plugin)
- Cursor plugin: [rhengg/sato-cursor-plugin](https://github.com/rhengg/sato-cursor-plugin)
- Official MCP Registry: `com.satoplayer/sato` ([rhengg/sato-mcp](https://github.com/rhengg/sato-mcp))

## Maintaining

The skills are copies of the ones in the Claude Code plugin. Make skill changes there first, copy the changed skill folders here by hand, and bump `version` in `plugin.json` and `CHANGELOG.md`. Validate with `agy plugin validate --strict .` before publishing.

## Support

- Docs: https://www.satoplayer.com/documentation/connecting-sato-player-to-your-ai-assistant
- Contact: https://www.satoplayer.com/contact-us
- Privacy policy: https://satoplayer.com/privacy-policy
- Terms: https://satoplayer.com/terms-of-service

## License

MIT
