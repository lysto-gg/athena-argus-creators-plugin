# Argus Creators for Claude

Plan YouTube and Twitch creator campaigns from Claude: brand research, suggested channels that match your campaign
brief for you to review, draft campaign plans with budgets, and a creator brief, powered by
[Argus](https://arguscreators.com). Argus only suggests; you decide which channels to consider and whom to contact.

## Install

**claude.ai, Claude desktop:** Settings → Customize → Plugins → **Add** → **Add marketplace** →
`lysto-gg/athena-argus-creators-plugin`, then add **argus-creators**.

**Claude Code:**

```
/plugin marketplace add lysto-gg/athena-argus-creators-plugin
/plugin install argus-creators@argus-creators
```

The first time Claude needs your Argus data it opens the Argus sign-in: enter your work email, the 6-digit code we
email you, then **Allow**. No API key is needed.

## What you can ask

- "Give me a quick look at https://www.boat-lifestyle.com" (works without signing in)
- "Find channels for a campaign for https://www.tesla.com" (a full search takes a few minutes)
- "Show the campaign plans" · "Show the creator brief"
- "Set <channel> aside, it's over our budget" · "Find more channels like the ones I marked as a match"

## What's inside

| Part | |
|---|---|
| `argus-creators/.mcp.json` | The Argus MCP server, `https://arguscreators.com/mcp` |
| `skills/find-creators` | Glimpse or start a search, follow it, show the suggested channels for you to review; refine the research and re-run |
| `skills/review-shortlist` | Your edits to the suggested channels: mark a match, set aside or bring back, select for outreach; add one by link; find similar |
| `skills/campaign-plan` | Read and adjust draft campaign plans and budgets |
| `skills/creator-brief` | Read, edit or rewrite the creator brief |

## Privacy and support

[Privacy policy](https://arguscreators.com/privacy) · [Terms](https://arguscreators.com/terms) ·
hi@athenagaming.gg. Disconnect any time at arguscreators.com → Settings → Connected apps.

This repository is published from Athena Gaming's Argus codebase; please open issues here or email us.
