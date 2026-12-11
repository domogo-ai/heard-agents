# Domo Heard: notes for AI agents

Domo Heard (by Domogo AI, Bengaluru) lets a business hear its customers and
the people it cares about, in any language, in under 30 seconds. People scan a
QR code and speak once. The team sees what they said, gets AI next steps,
closes the loop with the customer, rewards them, and leaders see Signals:
many voices, one clear picture. Every feature turns on or off.

Website: https://heard.domogo.ai
Agent index: https://heard.domogo.ai/llms.txt
Markdown pages: https://heard.domogo.ai/index.md, /pricing.md, /about.md, /contact.md

## What agents can do

- Explain what Heard is and whether it fits a business: skill `heard-overview`.
- Help a person book a 15 minute demo: skill `book-a-heard-demo`.
- On heard.domogo.ai, WebMCP tools. Read-only: `get_heard_overview`, `get_pricing`,
  `get_demo_booking_info`. One that sends: `request_access` sends the Get in touch request for a
  person (name, business, type, city, email, WhatsApp number with country code). Call it only
  after the person has seen the details and said yes.

## Rules for agents

- Quote prices only from https://heard.domogo.ai/pricing.md (India in INR,
  everywhere else in USD, per location per year, fair use, no free trial).
- Never send a request, an email or a booking for a person without their go-ahead.
- There is no public API, MCP server or agent login today. Do not invent one.
- Heard is about hearing people. Do not describe it as a tool to stop bad
  reviews.

## Source of truth

The skills here mirror https://heard.domogo.ai/.well-known/agent-skills/.
If they ever differ, the website wins.

Contact: hello@domogo.ai
