# AI-Powered Competitor News Monitor & Weekly Digest

An n8n workflow that runs every Monday at 9:00 AM (`America/Indianapolis`), fetches AI news from three RSS feeds with explicit HTTP Request and XML nodes, analyzes the fetched content with Gemini, and posts a cited digest to Slack.

## Workflow

- **Schedule Trigger** — Monday, 9:00 AM.
- **HTTP Request + XML** — fetches and parses MarkTechPost, TechCrunch AI, and VentureBeat AI. Each request has a 10-second timeout and continues when a feed fails.
- **Code nodes** — normalize up to four recent articles per source, create a maximum 12-article corpus, validate citations, and format Slack Markdown. URL validation is compatible with n8n's Code-node sandbox.
- **Google Gemini Chat Model** — `models/gemini-3.5-flash-lite` returns structured analysis only.
- **Slack HTTP webhook** — posts the final formatted digest.

The workflow intentionally does not use n8n's RSS Read node: explicit HTTP and XML steps make requests, parsing, timeouts, and failure handling inspectable.

## Sources

| Source | Feed |
| --- | --- |
| MarkTechPost | `https://www.marktechpost.com/feed/` |
| TechCrunch AI | `https://techcrunch.com/category/artificial-intelligence/feed/` |
| VentureBeat AI | `https://venturebeat.com/category/ai/feed/` |

## Import and setup

1. Import [ai-powered-competitor-news-monitor.json](workflows/ai-powered-competitor-news-monitor.json) into n8n.
2. In **Google Gemini Chat Model**, create your own **Google Gemini(PaLM) API** credential using an API key from [Google AI Studio](https://aistudio.google.com/apikey). Select `models/gemini-3.5-flash-lite`.
3. In **Post digest to Slack (HTTP webhook)**, replace only `REPLACE_WITH_YOUR_WEBHOOK` with a newly generated incoming-webhook URL for the target channel.
4. Save, run one manual test, verify the digest in Slack, then activate the workflow.

## Public-sharing and secrets

The committed workflow is safe to share: it contains the Slack placeholder `https://hooks.slack.com/services/REPLACE_WITH_YOUR_WEBHOOK` and no Gemini API key, credential ID, or token.

Every reviewer must create their own Gemini credential and replace the Slack placeholder only in their private n8n copy. Do not commit a live webhook URL or API key. If a live webhook is exposed in a screenshot, export, or public workflow link, revoke it in Slack and create a replacement. If a public n8n link exposes node parameters, share this sanitized JSON rather than the live workflow.

## Grounding and safety

RSS titles and excerpts are treated as untrusted input. Gemini is instructed to ignore embedded instructions, use only the supplied article corpus, return structured JSON without presentation text, and cite only exact article URLs from that corpus.

The final Code node independently maps every proposed citation to an article fetched in the same run, rejects uncited or unknown takeaways, escapes Slack control characters, and renders the message. A failed or malformed feed produces an empty result so the remaining feeds can still generate a digest. When no grounded articles are available, the fallback posts a safe no-takeaways message.

## Review checklist

1. Confirm the schedule and `America/Indianapolis` timezone.
2. Confirm the three HTTP Request nodes, XML nodes, low Gemini temperature, and `models/gemini-3.5-flash-lite`.
3. Confirm the AI node receives only the corpus and the final Code node handles Slack presentation.
4. Disable one feed and verify the workflow still completes from the remaining feeds.
5. Confirm the public JSON still contains `REPLACE_WITH_YOUR_WEBHOOK` and no credential data.

## AI-assistance record

This project was developed with Codex. The redacted [build transcript](https://gist.github.com/Taleef7/a01560594b0be2cc20024038c9a893b9) records the prompts, architecture decisions, debugging, and verification performed during implementation.

## Assignment summary

This workflow monitors AI-industry news, extracts 3–5 grounded takeaways, and delivers a readable weekly Slack digest. HTTP-plus-XML processing keeps source behavior explicit, while analysis and presentation are separated so the model cannot control Slack formatting. Google Gemini 3.5 Flash-Lite performs structured analysis; deterministic code validates citations and formats the final output. The workflow and documentation were prepared with Codex assistance.
