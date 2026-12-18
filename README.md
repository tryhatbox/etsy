# Hatbox Etsy Spy

Find designs that already sell on Etsy, with their prices and reviews, so your next listing is a proven winner, not a guess.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/etsy
```

It asks for your email, connects Etsy Spy and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/etsy](https://tryhatbox.com/etsy).
Claude Code plugin: `/plugin marketplace add tryhatbox/etsy`, then `/plugin install hatbox-etsy@hatbox-etsy`, then say
`set up hatbox etsy spy`.

## What you can ask

- "I want my next Etsy listing to sell. Search Etsy for 'funny cat mom shirt' and show me the top 10 with price, reviews and shop."
- "How many people search Google for 'personalized dog mom mug' each month? Give me 10 related ideas with real search numbers."
- "What's trending on TikTok for 'Christmas sweater' this week, and what designs could I sell from it?"

## How it works

Etsy Spy is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1 credit for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:etsy:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/etsy) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
