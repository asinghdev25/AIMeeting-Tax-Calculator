# AI Meeting Tax Calculator 💀

An Agentforce AI agent on Slack that taxes useless meetings.

Every meeting has a real dollar cost. This app makes it visible — calculates it, invoices it, drops the receipt in Slack. The money builds a team fun fund. The worst offenders go on a Hall of Shame leaderboard. Nobody logs into Salesforce. Ever.

Because nothing changes meeting culture faster than a $120 invoice for a standup that could've been a voice note.

---

## How it works

DM the bot in plain English:

> *"Tax the 45 min roadmap review with Rachel, Nathan and James. Rachel hosted. It went nowhere."*

The agent then:

1. Looks up attendees and their role tiers from Salesforce
2. Calculates the exact cost of everyone's time
3. Generates an AI verdict — a roast written like a disappointed accountant who moonlights as a comedian
4. Classifies the meeting — *Could've Been an Email*, *Criminal Waste*, *The Weekly That Ate the Quarter*, and more
5. Posts a tax invoice to #rip-productivity
6. Adds the cost to the team fun fund
7. Updates the Hall of Shame leaderboard on a live Slack Canvas

The host gets billed. The team gets entertained. The calendar gets a little fear.

---

## Powered by Salesforce Headless 360

Headless 360 exposes the entire Salesforce platform — data, logic, AI — as APIs, MCP tools, and CLI commands. No browser required. This project uses it end to end:

- **Agentforce via MCP** — Slack routes natural language directly to the agent. No middleware, no Node.js, no custom API layer
- **Agent Actions as Flow invocations** — business logic runs inside an Autolaunched Flow. SOQL lookups, cost calculation, DML writes, fun fund updates — all native Salesforce
- **GenAiPromptTemplate** — two prompt templates handle the AI layer. One writes the invoice roast. One formats the Hall of Shame card. Both run on Agentforce Flex Credits
- **Slack Canvas as Experience Layer** — the leaderboard lives in a persistent Canvas, updated live. No dashboard, no report, no login
- **CLI-first build** — built and versioned with `sf` CLI and `@salesforce/mcp` using GenAiPlannerBundle, GenAiPlugin, GenAiFunction metadata types

---

## Built with

- Salesforce Agentforce + Developer Edition — agent, flows, prompt templates, data. Free forever
- Slack free tier — the only surface your team ever touches
- Native Agentforce ↔ Slack connection — zero middleware

**Cost to run: $0**

---

## The fun part

This isn't a productivity tracker. No manager dashboard, no performance angle. It's a game.

The leaderboard is public. The verdicts are merciless. The host who called their fourth nodecision standup this month gets roasted in front of the whole team — affectionately, but thoroughly.

The goal isn't to eliminate meetings. It's to make people think twice before booking a 90-minute alignment call with eight people and no agenda.

---

> *No meetings were harmed. Time was.*