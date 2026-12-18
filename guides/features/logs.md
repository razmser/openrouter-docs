---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://openrouter.ai/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://openrouter.ai/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Logs

> Inspect individual generations, upstream requests, sessions, and async jobs from your OpenRouter dashboard

The [Logs](https://openrouter.ai/logs) page is the request-level view of OpenRouter's observability suite. Where [Activity](https://openrouter.ai/activity) aggregates usage into charts, Logs shows you each generation as it happened: which model and provider served it, how long it took, what it cost, and, if you have enabled Input & Output Logging, the exact prompt and completion.

![The Logs page showing the Generations tab with a table of recent generations](https://mintcdn.com/openrouter-d02e98a0/b-qVnKH4eKPWIhkA/assets/features/logs/generations.png?fit=max\&auto=format\&n=b-qVnKH4eKPWIhkA\&q=85\&s=ffe157fcd0e1d55e1d095bddfe6aaa60)

## Tabs

The Logs page is split into tabs by the kind of record you want to inspect.

| Tab | What it lists |
| - | - |
| **Generations** | One row per completed generation, with date, model, final provider, generation ID, status, attempts, API key, and latency. This is the default tab. |
| **Upstream Requests** | Individual routing attempts to upstream providers, including retries and fallbacks. Requests that failed before being sent upstream are not included. |
| **Sessions** | Generations grouped by session, showing the primary and supporting models, the primary provider, request count, and total cost. |
| **Videos** | Asynchronous video generation jobs and their status. |
| **Batches** | [Batch API](../../batch-quickstart.md) jobs and their status. |

Organization accounts also see an **Org Member** column so you can attribute generations to the member whose API key made the request.

## Filtering

Use the filter bar above the table to narrow the list by user, model, provider, status, region, API key, or modality, depending on the tab. You can also filter by a specific generation ID to jump straight to one record. Filters are stored in the URL, so you can bookmark or share a filtered view.

A request histogram above the table shows volume over the selected date range so you can spot spikes before drilling into individual rows.

## Generation details

Click any row to open the generation detail sheet.

![The generation detail sheet showing latency, cost, token counts, request metadata, and the provider response waterfall](https://mintcdn.com/openrouter-d02e98a0/b-qVnKH4eKPWIhkA/assets/features/logs/generation-details.png?fit=max\&auto=format\&n=b-qVnKH4eKPWIhkA\&q=85\&s=900cae343bbf65eefac55700c3f7a356)

It contains:

* **Overview**: model, provider, cost, token counts, finish reason, streaming flag, provider latency and throughput, data region, and any fallbacks that occurred.
* **Provider Responses**: a waterfall of each upstream attempt in order, with latency, moderation time, and overhead, so you can see why a request landed where it did.
* **Usage**: a cost breakdown including cache read discounts, BYOK upstream cost, web search, web fetch, and file processing charges.
* **Prompt** and **Completion**: the full request and response content when [Input & Output Logging](input-output-logging.md) is enabled.
* **Raw JSON**: the underlying generation record.

From the detail sheet you can also open the generation in the Chatroom or replay it in the Playground with a different model or configuration.

## Stored prompts and completions

By default, your logs show only metadata about each generation. To keep the prompt and completion text as well, enable [Input & Output Logging](input-output-logging.md) under **Settings > Observability**. Only generations made after you enable it will have stored content.

## Request metadata

You can attach your own key-value pairs to a request, such as a customer ID, feature name, or environment, and later filter Logs and Activity by them.

Turn on **Save request metadata** in your workspace's settings. Anyone who can change workspace settings can turn it on. It is off by default, and only requests made after you turn it on have saved metadata.

OpenRouter saves these values with each generation:

* The `metadata` field of the request body.
* Custom keys in the `trace` field, including any set with `x-openrouter-trace` headers. See [Custom Metadata](broadcast.md#custom-metadata). If a key is set in both `trace` and `metadata`, the `trace` value is saved.

```json lines theme={null}
{
  "model": "openai/gpt-4o",
  "messages": [{ "role": "user", "content": "Hello" }],
  "metadata": { "customer_id": "cust_123", "feature": "support-chat" }
}
```

Body `metadata` values must be strings. Chat completions rejects a request with other value types, and the Responses API rejects a request whose metadata is over the limits below. In `trace`, string, number, and boolean values are saved, and numbers and booleans are stored as strings. A key can be up to 64 characters and a value up to 512 characters, and a pair over either limit is not saved. A request with more than 16 pairs saves no metadata. Broadcast span keys (`trace_id`, `trace_name`, `span_name`, `generation_name`, and `parent_span_id`) are never saved. Invalid `trace` metadata never causes a request to fail.

Saved metadata is shown in the generation detail sheet. In Logs and Activity, you can filter by it with the **Metadata** filter, and [`GET /api/v1/generation`](../../api/api-reference/generations/get-request-&-usage-metadata-for-a-generation.md) returns it in the `metadata` field.

> [!NOTE]
>
> Request metadata is never saved for HIPAA-compliant workspaces.

## API access

The same data is available programmatically. Both endpoints take the generation ID returned in the `id` field of a completion response.

| Endpoint | Returns |
| - | - |
| [`GET /api/v1/generation`](../../api/api-reference/generations/get-request-&-usage-metadata-for-a-generation.md) | The request and usage metadata shown in the detail sheet: model, provider, tokens, cost, latency, and finish reason. |
| [`GET /api/v1/generation/content`](../../api/api-reference/generations/get-stored-prompt-completion-and-error-content-for-a-generation.md) | The stored prompt, completion, and error content. Requires [Input & Output Logging](input-output-logging.md) to have been enabled when the generation was made. |

## Related

* [Broadcast](broadcast.md): send traces for every generation to your own observability platform.
* [Activity Export](../../cookbook/administration/activity-export.md): download aggregated usage as CSV or PDF.
