# AI-Powered Competitor News Monitor & Weekly Digest

This n8n workflow runs every Monday at 9:00 AM in `America/Indianapolis`, fetches three AI-industry feeds with explicit HTTP Request nodes, parses their XML, and sends a weekly digest to Slack. Google Gemini performs analysis only and must return structured JSON; a separate Code node validates its citations against URLs fetched in the same run and formats the Slack message. A dead, non-200, or malformed feed becomes an empty feed result rather than failing the workflow, so a digest can still be delivered from the remaining sources.

## Files

- `workflows/ai-powered-competitor-news-monitor.json` is the importable n8n workflow.
- The exported workflow deliberately contains `https://hooks.slack.com/services/REPLACE_WITH_YOUR_WEBHOOK`, never a live Slack credential.

## Sources

The workflow deliberately uses HTTP Request + XML parsing, rather than n8n's RSS Read node, to make source URLs, response handling, timeouts, and failure behavior inspectable and controllable.

| Source | Feed URL |
| --- | --- |
| The Verge AI | `https://www.theverge.com/rss/ai-artificial-intelligence/index.xml` |
| TechCrunch AI | `https://techcrunch.com/category/artificial-intelligence/feed/` |
| VentureBeat AI | `https://venturebeat.com/category/ai/feed/` |

Each source is limited to four recent entries, each RSS excerpt is capped at 1,200 characters, and the combined Gemini corpus is capped at 12 articles. This keeps free-tier Gemini use predictable while retaining direct source links for every claim.

## Import and required setup

1. In n8n, open **Workflows** and choose **Import from File**. Select `workflows/ai-powered-competitor-news-monitor.json`.
2. Open **Google Gemini Chat Model**. Under **Credential to connect with**, create a **Google Gemini(PaLM) API** credential, then paste an API key created in [Google AI Studio](https://aistudio.google.com/apikey). The export deliberately contains no credential ID or API key.
3. Confirm `models/gemini-3.5-flash-lite` is available to your key. n8n loads the model list from your Gemini account; if it isn't listed, select the newest available Flash-Lite model and retain the low temperature and output-token cap.
4. Open **Post digest to Slack (HTTP webhook)** and replace only `REPLACE_WITH_YOUR_WEBHOOK` in the URL with a newly generated incoming-webhook URL for `#ai-digest`. Keep the request method `POST` and JSON body field `text` unchanged.
5. Save, use **Execute workflow** once to test it manually, verify a digest appears in `#ai-digest`, then activate/publish the workflow. The Schedule Trigger can be manually executed for testing even though it is scheduled weekly.

The incoming Slack webhook shown in the earlier screenshot should be revoked and regenerated before step 4 because it was exposed in a screenshot. The live URL is itself a secret; do not commit it, paste it into issue comments, or include it in a public workflow export.

## Public-review safety

Use this repository JSON for the public submission and reviewer inspection because it has the placeholder URL. A live n8n workflow with a webhook embedded directly in its HTTP Request node may expose that URL to anyone who can inspect its node configuration. If n8n's public workflow link exposes node parameters, publish a sanitized duplicate for review and keep the real webhook workflow private.

## Grounding and prompt-injection controls

The Gemini prompt, stored in **Analyze grounded takeaways (Gemini)**, treats titles and RSS excerpts as untrusted data. It tells Gemini to ignore any instructions embedded in those excerpts, use no information outside the supplied article list, return no presentation text, and cite only exact URLs supplied to it.

The **Require structured grounded JSON** parser restricts the model to a `takeaways` array with `headline`, `summary`, and one-or-more `sources`. The **Validate citations & format Slack digest** Code node then maps every model-proposed source URL back to the run's retrieved article map, rejects uncited or unrecognized takeaways, escapes Slack control characters, and produces all Markdown presentation. This gives a second, deterministic check: no model-invented link reaches Slack.

## Reviewer test checklist

1. Confirm the Schedule Trigger is Monday, 9:00 AM and the workflow timezone is `America/Indianapolis`.
2. Confirm the three explicit HTTP Request nodes use text responses, 10-second timeouts, `Never Error`, and `Continue (using regular output)` error behavior.
3. Disable or corrupt one feed URL, execute the workflow, and confirm the remaining feeds can still produce a Slack digest with an unavailable-feed count.
4. Inspect the Gemini prompt and structured-output parser; verify that it contains no Slack formatting instructions and uses only supplied article data.
5. Inspect the final formatting Code node; verify that it only emits source links drawn from `Build grounded analysis corpus`.
6. Confirm the committed JSON contains the webhook placeholder rather than a real `hooks.slack.com/services/T.../B.../...` URL.

## Assignment description and AI tooling disclosure

This workflow monitors official and industry AI news on a weekly schedule, converts explicit XML feed responses to structured article data, and uses Google Gemini Flash to extract a small set of grounded takeaways. I chose an HTTP-plus-XML path to make every source request, timeout, and failed-feed behavior visible, and I separated analysis from presentation so the model cannot control Slack formatting. The model is constrained to structured JSON and exact supplied article URLs, while code performs final citation validation and renders the readable Slack digest. The AI tool/model used is Google Gemini Flash through n8n's Google Gemini Chat Model node; the workflow and documentation were designed with Codex assistance.
