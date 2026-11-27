# n8n Slack Chatbot for Google Analytics 4: Ask GA4 Questions in Plain English with Gemini AI

> **Full write-up:** [Chat with Google Analytics 4 Data in Slack: n8n + Gemini AI Bot](https://www.scalolabs.com/blog/google-analytics/slack-bot-query-ga4-data-n8n-ai-workflow-template)

## What this does

Casual business users often find the GA4 interface overwhelming and dashboards too complex for quick questions. This n8n workflow lets anyone ask GA4 questions in plain English inside a Slack channel and get factual numbers back as a threaded reply.

Flow (8 nodes, see [`workflow.json`](workflow.json)):

1. **Slack Trigger**: fires on `app_mention` in a channel.
2. **Edit Fields**: a small JavaScript expression strips the `<@bot>` mention so only the question reaches the AI (`$json.text.replace(/<@.*?>/g, '').trim()`).
3. **AI Agent** with **Google Gemini Chat Model** (`models/gemini-2.5-pro`) and **Simple Memory** (window of 10, for follow-up questions).
4. **Get a report in Google Analytics** (GA4 tool): the agent supplies the metric, dimension and date range.
5. **Send a message** (Slack): replies **in a thread** to the original message.

Safeguards against hallucination (see [`prompts/system-prompt.md`](prompts/system-prompt.md)):

- The agent is a "Senior GA4 Analyst" prohibited from estimating or inventing data; if the tool returns nothing it must say `0` or `No data found`.
- The system prompt includes today's date from `$now`, so "last week" resolves correctly.
- A schema-lookup rule maps natural language to GA4 API names (for example Visits/Traffic to `sessions`, Views to `screenPageViews`, Total Sales to `purchaseRevenue`). The post also describes mapping "leads" to `conversions`.
- The reply must state the start and end dates used.

## Business use case for marketers

Self-serve analytics for non-analysts: stakeholders ask in Slack ("What was the engagement rate last week?") and get instant, sourced numbers without opening GA4 or a dashboard.

## Setup

1. In n8n, import [`workflow.json`](workflow.json) (Workflows > Import from file). It is also published as [n8n template 13038](https://n8n.io/workflows/13038-query-ga4-data-with-google-gemini-ai-in-a-slack-channel/).
2. Create and select credentials: **Slack API**, **Google Analytics OAuth2** (Google Cloud project with the Analytics Data API enabled), and **Google Gemini (PaLM) API** (key from Google AI Studio).
3. Set the three placeholders in the workflow:
   - Slack Trigger channel: `REPLACE_WITH_YOUR_SLACK_CHANNEL_ID`
   - GA4 tool `propertyId`: `REPLACE_WITH_YOUR_GA4_PROPERTY_ID`
   - Credential ids: `REPLACE_WITH_YOUR_CREDENTIAL_ID` (n8n re-links these when you pick your own credentials)
4. Invite the Slack app to the channel and mention it with a question.

## Required keys and credentials

| Credential | Purpose |
|---|---|
| Slack API (n8n credential) | Receive mentions and reply in thread |
| Google Analytics OAuth2 (n8n credential) | GA4 Data API reports |
| Google Gemini (PaLM) API key (n8n credential) | The AI agent's model |

Configure these inside n8n. No keys are stored in this repo.

## Files

| File | Source |
|---|---|
| `workflow.json` | The published n8n template 13038, exported from n8n.io. Sanitised: the instance id, credential ids, Slack channel id and GA4 property id were replaced with placeholders. Nodes and logic are untouched. |
| `prompts/system-prompt.md` | The AI Agent node's system message, extracted verbatim from `workflow.json` |

Note: the blog text mentions Gemini 1.5 Pro in one place; the workflow itself is configured with `models/gemini-2.5-pro`.

## Author

Built by [Adil Khan](https://www.scalolabs.com) at [Scalo Labs](https://www.scalolabs.com) · [LinkedIn](https://www.linkedin.com/in/madilkhan) · [All write-ups](https://www.scalolabs.com/blog)

Questions or improvements? Open an issue.

## License

MIT. See [LICENSE](LICENSE).
