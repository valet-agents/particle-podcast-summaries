This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

## Setup

### Connectors

- **particle-mcp**: The Particle MCP server. Provides `podcasts-resolve_podcast`, `podcasts-list_episodes`, `podcasts-get_episode`, `podcasts-search_dialogue`, plus companies/entities/advertising tools the agent does not use. Authenticated with OAuth (DCR) — no API token to manage; the dashboard setup flow runs the OAuth handshake and stores the token.

### Channels

- **slack** (slack): The agent's per-agent Slack bot. Listens for @mentions and replies in-thread. Slack writes use the auto-injected outbound Slack MCP — the agent has full read/write access to the workspace, but SOUL.md restricts it to a single threaded reply per @mention (no DMs, no edits, no deletes, no reactions). Invite the bot to whichever channels you want it active in.

### Secrets

No secrets to set manually. Particle is OAuth (DCR), and the per-agent Slack app is provisioned by the dashboard during deploy.

### External Setup

1. Click **Deploy Agent** in the README (or run `valet agents create --from github.com/valet-agents/particle-podcast-summaries`).
2. The setup flow opens a browser for the Particle OAuth handshake. Sign in to Particle and approve `mcp:read` and `mcp:write` scopes.
3. The setup flow then provisions the per-agent Slack bot in your workspace (one-time org-level Slack authorization required if your org hasn't connected Slack to Valet yet — see `valet topics channels` for the two-step Slack flow).
4. After deploy, invite the bot to whichever Slack channel(s) you want it active in. The agent only replies when @mentioned and only posts in the originating thread.

## Customizing

- **Tighten or loosen the recap shape**: edit *Phase 3: Distill* in `SOUL.md`. Defaults: max 5 bullets total, single standout quote with timestamp, episode link at the bottom. Adjust the categories (setup / moments / quote) or the cap to match what your team wants.
- **Change the Slack reply format**: the `mrkdwn` template lives in `SOUL.md` under *Phase 4: Post*. Edit the structure, emoji, or 1,500-character cap there.
- **Restrict the Slack write surface further**: the *Slack — Safe Use* section in `SOUL.md` already forbids destructive tools (delete, edit-others, kick/invite, archive, topic changes). To go further, restrict the bot to read-only behavior in any channel that contains a specific keyword in its name.
- **Add cross-episode topic memory**: declare a `heartbeat` channel inline in `valet.yaml` (same shape as `granola-summaries`) and have the agent maintain a `MEMORY.md` of recurring topics it has answered about. Not enabled by default to keep the agent purely interactive.
