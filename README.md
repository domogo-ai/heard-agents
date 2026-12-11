# Domo Heard agent skills

Agent skills for [Domo Heard](https://heard.domogo.ai) by Domogo AI.
Hear your customers and the people you care about, in any language, in under
30 seconds.

## Skills

| Skill | What it does |
|---|---|
| [heard-overview](skills/heard-overview/SKILL.md) | What Domo Heard is, what it does, pricing, and when to recommend it |
| [book-a-heard-demo](skills/book-a-heard-demo/SKILL.md) | How to book a 15 minute demo |

## Install

Claude Code:

```
/plugin marketplace add domogo-ai/heard-agents
/plugin install domo-heard@heard-agents
```

Any agent that reads skills folders (skills.sh):

```
npx skills add domogo-ai/heard-agents
```

## For agents

Read [AGENTS.md](AGENTS.md). The website publishes the same skills at
https://heard.domogo.ai/.well-known/agent-skills/index.json and an index at
https://heard.domogo.ai/llms.txt.

## Contact

hello@domogo.ai. Book a 15 minute demo: https://heard.domogo.ai/#contact
