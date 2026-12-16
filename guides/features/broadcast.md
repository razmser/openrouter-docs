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

# Broadcast

> Send traces from your OpenRouter requests to external observability platforms

Broadcast is the part of OpenRouter's observability suite that ships your data out. It is configured under **Settings > Observability** in your dashboard, and it automatically sends traces from your OpenRouter requests to external observability and analytics platforms. This feature enables you to monitor, debug, and analyze your LLM usage across your preferred tools without any additional instrumentation in your application code.

## Enabling Broadcast

To enable broadcast for your account or organization:

1. Navigate to [Settings > Observability](https://openrouter.ai/settings/observability) in your OpenRouter dashboard
2. Toggle the "Enable Broadcast" switch to turn on the feature
3. Add one or more destinations where you want to send your traces

> [!NOTE]
>
> Each [workspace](workspaces.md) has one limit for enabled destinations across all destination types. See the [API reference](../../api/api-reference/observability/create-an-observability-destination.md) for the default; some workspaces have a higher limit. Disabled destinations do not count. A workspace above its limit keeps its enabled destinations, but it cannot add or enable more until the count drops below its limit.

Every enabled destination in a workspace can receive a trace for each request made in that workspace, subject to its [API key filtering](#api-key-filtering) and [sampling rate](#sampling-rate). A destination in another workspace only receives that workspace's requests.

> [!TIP]
>
> If you're using an organization account, you must be an organization admin to edit broadcast settings.

Once enabled, OpenRouter will automatically send trace data for all your API requests to your configured destinations.

## Supported Destinations

The following destinations are currently available:

* [Arize AX](broadcast/arize.md)
* [Braintrust](broadcast/braintrust.md)
* [ClickHouse](broadcast/clickhouse.md)
* [Comet Opik](broadcast/opik.md)
* [Datadog](broadcast/datadog.md)
* [Elastic Observability](broadcast/elastic.md)
* [Google BigQuery](broadcast/bigquery.md)
* [Grafana Cloud](broadcast/grafana.md)
* [Hugging Face Storage Buckets](broadcast/hugging-face.md)
* [Langfuse](broadcast/langfuse.md)
* [LangSmith](broadcast/langsmith.md)
* [New Relic](broadcast/newrelic.md)
* [OpenTelemetry Collector](broadcast/otel-collector.md)
* [PostHog](broadcast/posthog.md)
* [Raindrop](broadcast/raindrop.md)
* [Ramp](broadcast/ramp.md)
* [S3 / S3-Compatible](broadcast/s3.md)
* [Sentry](broadcast/sentry.md)
* [Snowflake](broadcast/snowflake.md)
* [Vantage](broadcast/vantage.md) (beta)
* [W\&B Weave](broadcast/weave.md)
* [Webhook](broadcast/webhook.md)

Each destination has its own configuration requirements, such as API keys, endpoints, or project identifiers. When adding a destination, you'll be prompted to provide the necessary credentials which are encrypted and stored securely.

For the most up-to-date list of available destinations, visit the [Broadcast settings page](https://openrouter.ai/settings/observability) in your dashboard.

## Trace Data

Each broadcast trace includes comprehensive information about your API request:

* **Request & Response Data**: The input messages and model output (with multimodal content stripped for efficiency). The output also carries `rawRequest`: the request body without the input messages. When the model called any of the request's tools, `tools` moves out of `rawRequest` to `output.tools`; otherwise it stays in `rawRequest`. It includes request settings such as the `provider` object, `models`, `plugins`, and `response_format`. [Privacy Mode](#privacy-mode) removes the input and the whole output, including `rawRequest`.
* **Token Usage**: Prompt tokens, completion tokens, and total tokens consumed
* **Cost Information**: The total cost of the request
* **Timing**: Request start time, end time, and latency metrics
* **Model Information**: The model slug and provider name used for the request
* **Model Parameters**: The sampling parameters the request set (`temperature`, `top_p`, `top_k`, `frequency_penalty`, `presence_penalty`, `repetition_penalty`, `min_p`, `top_a`, `seed`, `max_completion_tokens`, `max_tokens` or `max_output_tokens` as `max_tokens`, and `stop` as `stop_sequences`). Values the router ignores or rejects, such as `top_p: 0` or a `temperature` above 2, are left out. OpenTelemetry destinations export them as `gen_ai.request.*` attributes. Privacy Mode keeps them, including `stop`, which is text you wrote and can come from your prompt.
* **Tool Usage**: Whether tools were included in the request and if tool calls were made

### Token and cost fields

Use the root `GENERATION` observation for usage reporting. Its `promptTokens` and `completionTokens` are the token counts used by OpenRouter's accounting layer, normally derived from provider-reported usage. Provider-attempt and timing `SPAN` observations do not carry generation totals.

| Observation field | Meaning |
| - | - |
| `promptTokens`, `completionTokens`, `totalTokens` | Accounted input, output, and total tokens. These can contain fallback estimates when provider usage is missing. |
| `promptTokensDetails.cachedTokens` | Tokens read from the provider's prompt cache. |
| `promptTokensDetails.cacheWriteTokens` | Tokens written to the provider's prompt cache. Uses the provider-reported aggregate when available; otherwise the pricing layer's cache-write quantity. |
| `promptTokensDetails.cacheCreation.ephemeral_5m_input_tokens` | Cache-write tokens with a five-minute TTL, when the provider reports a complete breakdown. |
| `promptTokensDetails.cacheCreation.ephemeral_1h_input_tokens` | Cache-write tokens with a one-hour TTL, when the provider reports a complete breakdown. |
| `promptTokensDetails.audioTokens`, `promptTokensDetails.videoTokens` | Available multimodal input-token breakdowns. |
| `completionTokensDetails.reasoningTokens`, `completionTokensDetails.imageTokens` | Available reasoning and image output-token breakdowns. |
| `inputCost`, `outputCost` | Prompt and completion portions of the inference cost in USD. |
| `totalCost` | The total OpenRouter charge in USD, including applicable fees and plugin charges. |

These are the token and cost fields every trace carries. For additional billing metadata, such as provider-native tool counts, BYOK reference costs, and service tiers, turn on the [Cost](broadcast/generation-metadata.md#cost) toggle.

### Router timing

Broadcast includes router timing for Chat Completions, Responses, Messages, and Completions requests. These fields separate OpenRouter processing time, provider time, client wait time, and request-specific processing. Embeddings, rerank, image, video, audio, and batch requests do not include router timing yet.

The values are the same ones OpenRouter records for the request. On a completed request, the `_ms` fields add up to the request's end-to-end time. On a request without a completion time, such as one the client cancelled or one that failed after dispatch, they cover only the part measured. Broadcast does not send a total or a per-phase breakdown.

Router timing is sent on the root generation only. When OpenRouter retries a failed attempt on another provider without the client seeing the failure, the failed attempt's generation is sent without router timing, because the values describe the whole request; only the generation of the attempt that ends the request carries them. Destinations that receive a metadata object get each value as `openrouter_router_timing_<field>`. OTLP destinations get the same names dotted, `openrouter.router_timing.<field>`, under the destination's OpenRouter prefix. Destinations that store the raw trace, such as S3, get the values as a `routerTiming` object.

All values are whole milliseconds, except `attempt_count`.

| Field | What it measures | When it is left out |
| - | - | - |
| `router_ms` | OpenRouter's own time, before and after the first provider dispatch, including the time between provider attempts on a fallback. Time spent on guardrails, server tools, routing models, and file or media processing, provider time, and time spent waiting on the client are not counted. | Left out when OpenRouter has no dispatch window for the request, such as a successful request that reached the provider through a path that did not record the dispatch. Its router timing then carries only `attempt_count`. |
| `provider_ms` | The provider's time on the attempt that served the response, less the time spent waiting on the client. Includes time spent creating a prompt cache the request asked for. | Left out when the request never reached a provider, or when it has no completion time (the client cancelled or disconnected before the last byte, or the request failed after dispatch). In both cases it is still sent if a prompt cache was created before the dispatch, and then carries only that time. When OpenRouter cannot tell which attempt served the response, for example on a request with more than 32 provider attempts, it carries all of the request's provider time. |
| `provider_failed_ms` | The provider's time on attempts that did not serve the response, such as an attempt that returned an error before a fallback. When the last attempt failed too, all provider time is counted here. `provider_ms` + `provider_failed_ms` is the request's total provider time. | Left out when the request never reached a provider or has no completion time, and when OpenRouter cannot tell which attempt served the response. In that last case `provider_ms` carries all provider time. Sent as `0` when no attempt failed. |
| `client_wait_ms` | Time spent waiting for the client to accept data or the end of the stream. | Sent only when a wait was recorded; treat it as `0` otherwise. |
| `guardrails_ms`, `tools_ms`, `routing_models_ms`, `media_ms` | Time spent on guardrails, server tools, routing models, and file or media processing. On a request that did not complete, only the part before the first dispatch. | Left out when `router_ms` is left out, or when OpenRouter did not record the pre-dispatch breakdown these fields are cut from. A measured `0` is sent as `0`. |
| `attempt_count` | How many provider dispatches the request made, including failed attempts. `0` means it never reached a provider. | Sent whenever the request has a dispatch count, including on a request whose router timing carries no other field. |

A value OpenRouter did not measure is left out, never sent as `0`. Check whether a field is present before including it in charts. A request's time splits into four parts:

* **OpenRouter**: `router_ms`.
* **Provider**: `provider_ms` + `provider_failed_ms`.
* **Client**: `client_wait_ms`, or `0` when it is left out.
* **Request-specific processing**: `guardrails_ms` + `tools_ms` + `routing_models_ms` + `media_ms`.

The [Webhook](broadcast/webhook.md) destination sends OTLP JSON, so each value is a span attribute on the root span, under `trace.metadata.openrouter.router_timing.<field>`. The following request's first provider returned an error after 300 ms, so it fell back to a second provider. It took 2000 ms (43 + 1600 + 300 + 42 + 15 + 0 + 0 + 0):

```json theme={null}
{
  "attributes": [
    {
      "key": "trace.metadata.openrouter.router_timing.router_ms",
      "value": { "doubleValue": 43 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.provider_ms",
      "value": { "doubleValue": 1600 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.provider_failed_ms",
      "value": { "doubleValue": 300 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.client_wait_ms",
      "value": { "doubleValue": 42 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.guardrails_ms",
      "value": { "doubleValue": 15 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.tools_ms",
      "value": { "doubleValue": 0 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.routing_models_ms",
      "value": { "doubleValue": 0 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.media_ms",
      "value": { "doubleValue": 0 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.attempt_count",
      "value": { "doubleValue": 2 }
    }
  ]
}
```

The following request was blocked by a guardrail after 70 ms, before reaching a provider. The provider and client timing fields are omitted.

```json theme={null}
{
  "attributes": [
    {
      "key": "trace.metadata.openrouter.router_timing.router_ms",
      "value": { "doubleValue": 30 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.guardrails_ms",
      "value": { "doubleValue": 40 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.tools_ms",
      "value": { "doubleValue": 0 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.routing_models_ms",
      "value": { "doubleValue": 0 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.media_ms",
      "value": { "doubleValue": 0 }
    },
    {
      "key": "trace.metadata.openrouter.router_timing.attempt_count",
      "value": { "doubleValue": 0 }
    }
  ]
}
```

Broadcast waits up to 10 seconds after the response is generated for the client to finish reading it. When the client is slower than that, the trace is sent with no router timing at all, so the wait never delays delivery to your destination by more than 10 seconds.

`openrouter_router_latency_ms` (`openrouter.router_latency_ms` on OTLP destinations) is still sent, unchanged. It is an older measure: wall-clock time less the provider's time to first token, so it counts streaming time after the first token as router time, and it is sent only for successful requests. Prefer the router timing values; `openrouter_router_latency_ms` will be removed after an announcement.

### Large Trace Values

This applies to the OpenTelemetry-based destinations (Arize, Elastic, Grafana, Langfuse, LangSmith, New Relic, OTel Collector, Ramp, Sentry, and Webhook). Other destinations are not bounded this way and emit no truncation markers.

Large agent transcripts are normal, so broadcast delivery keeps the rest of the trace when an individual trace or observation value exceeds the per-attribute character limit (currently 10,000,000 characters). The oversized value is shortened rather than causing the trace to be dropped, and a boolean `<key>.truncated` attribute is added alongside it.

The shortened value carries an `openrouter_truncated` marker in one of three shapes, depending on what was cut:

```json theme={null}
{ "openrouter_truncated": { "omitted_items": 12 } }
{ "openrouter_truncated": { "omitted_keys": 3 } }
{ "openrouter_truncated": { "reason": "too_large" } }
```

Strings keep their beginning and end, with `[truncated]` in the middle. Objects keep every key when the keys and per-value markers fit: after reserving keys and punctuation, values that fit an equal share of the remaining space stay intact, and the space they leave is split evenly among the larger values, which are then kept whole when they fit that room and otherwise shortened to fit it. This split runs once: space that a larger value leaves unused after being kept whole is not offered to the other larger values. If those reservations cannot fit, the object keeps leading entries and appends `omitted_keys`. Message arrays keep the first message and newest turns, with `omitted_items` in the gap. Space for the newest message and the gap marker is reserved before deciding whether to keep the first message whole; the first message is shortened if necessary. If the limit cannot hold a shortened first message beside the newest one, the message array is treated like any other array. Other arrays keep leading elements and append `omitted_items`. When there is not enough room for these shapes, or a value cannot be serialized, it is replaced by the `reason` marker (`too_large` or `unserializable`).

The span includes an `openrouter.trace_truncated` event with the affected attribute keys, truncation reason, and character limit. The event also includes a plain-language message explaining that part of the trace was shortened. The remainder of the trace is still delivered to the destination.

### Optional Trace Data

You can enrich your traces with additional context by including these optional fields in your API requests:

* **User ID**: Associate traces with specific end-users by including the `user` field (up to 128 characters). This helps you track usage patterns and debug issues for individual users.

```json lines theme={null}
{
  "model": "openai/gpt-4o",
  "messages": [
    {
      "role": "user",
      "content": "Hello, world!"
    }
  ],
  "user": "user_12345"
}
```

* **Session ID**: Group related requests together (such as a conversation or agent workflow) by including the `session_id` field (up to 256 characters). You can also pass this via the `x-session-id` HTTP header.

```json lines theme={null}
{
  "model": "openai/gpt-4o",
  "messages": [
    {
      "role": "user",
      "content": "Hello, world!"
    }
  ],
  "session_id": "session_abc123"
}
```

### Custom Metadata

For advanced observability workflows, you can pass arbitrary metadata to your traces using the `trace` field. This field accepts any JSON object and is passed through to all your configured broadcast destinations.

```json lines theme={null}
{
  "model": "openai/gpt-4o",
  "messages": [
    {
      "role": "user",
      "content": "Summarize this document..."
    }
  ],
  "trace": {
    "trace_id": "workflow_12345",
    "trace_name": "Document Processing",
    "span_name": "Summarization Step",
    "generation_name": "Generate Summary",
    "environment": "production",
    "feature": "customer-support",
    "version": "1.2.3"
  }
}
```

> [!TIP]
>
> The `trace` field is flexible and accepts any key-value pairs. Certain keys have special meaning depending on your observability destination. See the destination-specific documentation for details on which keys each platform recognizes.

#### Metadata via Headers

Clients that can add headers but not body fields, such as Claude Code (`ANTHROPIC_CUSTOM_HEADERS`) and Codex (`http_headers`), can send the same metadata as HTTP headers. Header values are merged into `trace`.

* **One header per key**: `x-openrouter-trace-<key>: <value>`. The key is lowercased and hyphens become underscores, so `X-OpenRouter-Trace-Customer-Id: acme` sets `trace.customer_id` to `"acme"`.
* **One JSON header**: `x-openrouter-trace: {"environment":"production","team":"search"}`. The value must be a JSON object of at most 16,384 characters.

```bash theme={null}
curl https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -H "x-openrouter-trace-project: atlas" \
  -H "x-openrouter-trace-customer-id: acme" \
  -H 'x-openrouter-trace: {"environment":"production"}' \
  -d '{"model": "openai/gpt-4o", "messages": [{"role": "user", "content": "Hi"}]}'
```

```typescript title="TypeScript" lines theme={null}
const response = await fetch('https://openrouter.ai/api/v1/chat/completions', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.OPENROUTER_API_KEY}`,
    'Content-Type': 'application/json',
    'x-openrouter-trace-project': 'atlas',
    'x-openrouter-trace-customer-id': 'acme',
    'x-openrouter-trace': JSON.stringify({ environment: 'production' }),
  },
  body: JSON.stringify({
    model: 'openai/gpt-4o',
    messages: [{ role: 'user', content: 'Hi' }],
  }),
});

console.log(await response.json());

```

```python title="Python" lines theme={null}
import os
import requests

response = requests.post(
    "https://openrouter.ai/api/v1/chat/completions",
    headers={
        "Authorization": f"Bearer {os.environ['OPENROUTER_API_KEY']}",
        "Content-Type": "application/json",
        "x-openrouter-trace-project": "atlas",
        "x-openrouter-trace-customer-id": "acme",
        "x-openrouter-trace": '{"environment":"production"}',
    },
    json={
        "model": "openai/gpt-4o",
        "messages": [{"role": "user", "content": "Hi"}],
    },
)
print(response.json())

```

```go title="Go" lines theme={null}
package main

import (
	"fmt"
	"io"
	"net/http"
	"os"
	"strings"
)

func main() {
	body := `{"model": "openai/gpt-4o", "messages": [{"role": "user", "content": "Hi"}]}`
	req, err := http.NewRequest("POST", "https://openrouter.ai/api/v1/chat/completions", strings.NewReader(body))
	if err != nil {
		panic(err)
	}
	req.Header.Set("Authorization", "Bearer "+os.Getenv("OPENROUTER_API_KEY"))
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("x-openrouter-trace-project", "atlas")
	req.Header.Set("x-openrouter-trace-customer-id", "acme")
	req.Header.Set("x-openrouter-trace", `{"environment":"production"}`)

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		panic(err)
	}
	defer resp.Body.Close()
	out, _ := io.ReadAll(resp.Body)
	fmt.Println(string(out))
}

```

```text title="Output" theme={null}
{
  id: "gen-1794949656-yQQBTgKs4se5vgutLDYm",
  object: "chat.completion",
  created: 1794949656,
  model: "openai/gpt-4o",
  provider: "OpenAI",
  system_fingerprint: null,
  service_tier: "default",
  choices: [
    {
      index: 0,
      logprobs: null,
      finish_reason: "stop",
      native_finish_reason: "completed",
      message: [Object ...],
    }
  ],
  usage: {
    prompt_tokens: 8,
    completion_tokens: 10,
    total_tokens: 18,
    cost: 0.00012,
    is_byok: false,
    prompt_tokens_details: {
      cached_tokens: 0,
      cache_write_tokens: 0,
      audio_tokens: 0,
      video_tokens: 0,
    },
    cost_details: {
      upstream_inference_cost: 0.00012,
      upstream_inference_prompt_cost: 0.00002,
      upstream_inference_completions_cost: 0.0001,
    },
    completion_tokens_details: {
      reasoning_tokens: 0,
      image_tokens: 0,
      audio_tokens: 0,
    },
  },
```

When the same key appears in more than one place, the request body `trace` wins, then the per-key header, then the JSON header. Each source is capped at 16 keys, and per-key header values over 1,024 characters are dropped. A malformed JSON header is ignored rather than failing the request.

Both header forms work from browser requests on another origin: CORS preflight allows the JSON `x-openrouter-trace` header and any per-key `x-openrouter-trace-<key>` header.

#### Common Metadata Keys

These metadata keys are commonly used across observability platforms:

| Key | Description |
| - | - |
| `trace_id` | Group multiple API requests into a single trace. Use the same ID across requests to track multi-step workflows. |
| `trace_name` | Custom name for the root trace in your observability platform. Defaults to the model name if not set. |
| `span_name` | Create a parent span that groups LLM operations. Creates hierarchical structure where the span contains the generation. |
| `generation_name` | Custom name for the specific LLM generation/call. Defaults to the model name if not set. |
| `parent_span_id` | Link your OpenRouter trace to an existing span from your own tracing system (e.g., OpenTelemetry). |

When using these fields, your traces will appear with a hierarchical structure in platforms like Langfuse:

```lines theme={null}
Document Processing (trace_id: workflow_12345)
└── Summarization Step (span)
    └── Generate Summary (generation)
```

#### Linking to External Traces

If you have your own tracing instrumentation (e.g., OpenTelemetry), you can use `trace_id` and `parent_span_id` to nest OpenRouter calls under your existing spans. Both are used verbatim when they are well-formed OTEL ids: 32 lowercase hexadecimal characters for `trace_id` and 16 for `parent_span_id`. Any other value, including an uppercase or shortened id and a human-readable label, is hashed with SHA-256 into the field, so it stays stable across requests but cannot match an id your tracing system minted:

```json lines theme={null}
{
  "model": "openai/gpt-4o",
  "messages": [{ "role": "user", "content": "Hello!" }],
  "trace": {
    "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
    "parent_span_id": "00f067aa0ba902b7"
  }
}
```

This will create a trace structure like:

```lines theme={null}
Your Application Trace
└── Your Application Span (parent_span_id)
    └── openai/gpt-4o (generation from OpenRouter)
```

OpenRouter reads these two fields from the request body's `trace` object, then from the `x-openrouter-trace*` headers, such as `x-openrouter-trace-trace-id` and `x-openrouter-trace-parent-span-id`. If neither sets `trace_id` or `parent_span_id`, OpenRouter reads them from a W3C `traceparent` header, so an OpenTelemetry-instrumented client nests the generation under its active span without extra code. OpenRouter accepts only version `00` with lowercase hex ids and the sampled flag set, ignores a malformed or unsampled `traceparent`, and doesn't read `tracestate`. Generations that server tools run for the request, such as Fusion panels, nest under the same caller trace. Without any `trace_id`, OpenRouter uses the generation's own id, so the request starts its own trace.

This enables you to:

* Track end-to-end workflows spanning multiple LLM calls
* Organize traces by business logic rather than individual API calls
* Build rich observability dashboards with meaningful trace names
* Integrate OpenRouter traces with your existing application traces
* Pass any custom data you need to your observability platforms

#### Destination-Specific Metadata

Each observability platform may recognize different metadata keys. See the destination-specific guides for details:

* [Langfuse](broadcast/langfuse.md#custom-metadata) - Supports trace naming, user/session IDs, and arbitrary metadata
* [LangSmith](broadcast/langsmith.md#custom-metadata) - Supports tags, session tracking, and metadata
* [Datadog](broadcast/datadog.md#custom-metadata) - Supports tags, user IDs, and session IDs
* [Braintrust](broadcast/braintrust.md#custom-metadata) - Supports tags and custom metadata fields
* [W\&B Weave](broadcast/weave.md#custom-metadata) - Supports custom attributes in trace data
* [Arize AX](broadcast/arize.md#custom-metadata) - Supports OpenInference span attributes and metadata
* [Comet Opik](broadcast/opik.md#custom-metadata) - Supports trace/span metadata and cost tracking
* [Elastic Observability](broadcast/elastic.md#custom-metadata) - Supports OTLP span attributes searchable in Discover
* [Grafana Cloud](broadcast/grafana.md#custom-metadata) - Supports TraceQL-queryable span attributes
* [New Relic](broadcast/newrelic.md#custom-metadata) - Supports NRQL-queryable span attributes
* [Sentry](broadcast/sentry.md#custom-metadata) - Supports span attributes for performance monitoring
* [OpenTelemetry Collector](broadcast/otel-collector.md#custom-metadata) - Supports OTLP span attributes for any backend
* [Webhook](broadcast/webhook.md#custom-metadata) - Custom metadata in OTLP JSON payload
* [PostHog](broadcast/posthog.md#custom-metadata) - Supports event properties for LLM analytics
* [Raindrop](broadcast/raindrop.md#custom-metadata) - Supports custom event properties for AI observability
* [Ramp](broadcast/ramp.md#custom-metadata) - Supports OTLP span attributes for AI cost tracking
* [Snowflake](broadcast/snowflake.md#custom-metadata) - Queryable via VARIANT column functions
* [Vantage](broadcast/vantage.md#custom-metadata) - Supports OTLP span attributes for LLM cost allocation
* [ClickHouse](broadcast/clickhouse.md#custom-metadata) - Queryable via JSONExtract functions
* [Google BigQuery](broadcast/bigquery.md#custom-metadata) - Queryable via JSON functions
* [S3](broadcast/s3.md#custom-metadata) - Stored in trace JSON files
* [Hugging Face Storage Buckets](broadcast/hugging-face.md#custom-metadata) - Stored in trace JSON files

### Fields Exported by Destination

OpenRouter builds one trace per request, but not every destination stores every field in it. Use the tables below to check whether a specific field (for example `sessionId`, `totalCost`, or the prompt content) will show up in a given destination. Fields are grouped by topic; open a group to see its table.

**How to read the tables**

Each row is a destination. Each column is a field from the [trace payload](#trace-data). The cell tells you whether that destination receives that field:

* &#x20;**Sent.** The destination receives this field.
* &#x20;**Sent unless Privacy Mode is on.** The destination receives this field normally, but it is stripped when [Privacy Mode](#privacy-mode) is enabled for that destination.
* — **Not sent.** The destination never receives this field, even though it is present in the trace.

Some field names appear at both the top level of the trace and inside each `observations[]` entry (the per-request span). Where that matters, the column header says `(trace)` or `(span)`.

> [accordion] Trace identity
>
> | Destination | `id` | `userId` | `sessionId` | `apiKeyName` | `name` |
> | - | - | - | - | - | - |
> | Arize AX | | | | | |
> | Braintrust | — | | | | |
> | ClickHouse | | | | | — |
> | Comet Opik | | — | — | — | |
> | Datadog | | | | | — |
> | Google BigQuery (beta) | | | | | — |
> | Grafana Cloud | | | | | |
> | Langfuse | | | | | |
> | LangSmith | | | | | |
> | New Relic | | | | | |
> | OpenTelemetry Collector | | | | | |
> | PostHog | | | | | |
> | Raindrop (beta) | | | | — | |
> | Ramp | | | | | |
> | S3 / S3-Compatible | | | | | |
> | Sentry | | | | — | — |
> | Snowflake | | | | | — |
> | Vantage (beta) | | | | | |
> | W\&B Weave | | | | | |
> | Webhook | | | | | |

> [accordion] Account identity
>
> | Destination | `entityId` | `organizationId` | `creatorUserId` |
> | - | - | - | - |
> | Arize AX | | | |
> | Braintrust | | | |
> | ClickHouse | | | |
> | Comet Opik | — | — | — |
> | Datadog | | | |
> | Google BigQuery (beta) | | | |
> | Grafana Cloud | | | |
> | Langfuse | | | |
> | LangSmith | | | |
> | New Relic | | | |
> | OpenTelemetry Collector | | | |
> | PostHog | | — | — |
> | Raindrop (beta) | — | — | — |
> | Ramp | | | |
> | S3 / S3-Compatible | | | |
> | Sentry | — | — | — |
> | Snowflake | | | |
> | Vantage (beta) | | | |
> | W\&B Weave | | | |
> | Webhook | | | |

> [accordion] Span identity
>
> | Destination | `id` | `parentObservationId` | `name` |
> | - | - | - | - |
> | Arize AX | | — | |
> | Braintrust | | — | |
> | ClickHouse | | | — |
> | Comet Opik | | — | |
> | Datadog | | | |
> | Google BigQuery (beta) | | | — |
> | Grafana Cloud | | — | |
> | Langfuse | | — | |
> | LangSmith | | — | |
> | New Relic | | — | |
> | OpenTelemetry Collector | | — | |
> | PostHog | | | |
> | Raindrop (beta) | — | — | — |
> | Ramp | | — | |
> | S3 / S3-Compatible | | | |
> | Sentry | | — | |
> | Snowflake | | | — |
> | Vantage (beta) | | — | |
> | W\&B Weave | — | — | — |
> | Webhook | | — | |

> [accordion] Timing and latency
>
> Every destination that receives `routerLatencyMs` also receives the [router timing](#router-timing) values, on the root generation, as `openrouter_router_timing_<field>` or, on OTLP destinations, `openrouter.router_timing.<field>`.
>
> | Destination | `timestamp` | `startTime` | `endTime` | `routerLatencyMs` | `timeline` (raw object) |
> | - | - | - | - | - | - |
> | Arize AX | — | — | — | — | — |
> | Braintrust | — | | | | — |
> | ClickHouse | — | — | — | | — |
> | Comet Opik | | | | — | — |
> | Datadog | — | | — | | — |
> | Google BigQuery (beta) | — | — | — | | — |
> | Grafana Cloud | — | | | | — |
> | Langfuse | — | | | | — |
> | LangSmith | — | | | | — |
> | New Relic | — | | | | — |
> | OpenTelemetry Collector | — | | | | — |
> | PostHog | — | | — | | — |
> | Raindrop (beta) | — | — | — | | — |
> | Ramp | — | | | | — |
> | S3 / S3-Compatible | | | | | |
> | Sentry | — | | | — | — |
> | Snowflake | | | | | — |
> | Vantage (beta) | — | | | | — |
> | W\&B Weave | | — | | | — |
> | Webhook | — | | | | — |

> [accordion] Derived latency metrics
>
> These two keys are computed by OpenRouter from the `timeline` milestones rather than being fields of the trace, so they are not listed in the tables above. Destinations that receive a metadata bag get them as `openrouter_provider_time_to_first_token_ms` and `openrouter_inter_token_latency_ms`; OTLP destinations get the same names dotted (`openrouter.inter_token_latency_ms`).
>
> Both are sent on the root generation only, and both are **omitted rather than zeroed** when they cannot be measured: time to first token needs `providerRequestMs` and `firstTokenMs`, and inter-token latency needs `firstTokenMs`, `providerBodyEndMs` and at least two output tokens. A non-streamed response or a `max_tokens: 1` request therefore carries the milestones but no inter-token latency.
>
> `first_token_ms` stops at the first reasoning text, reasoning summary, answer text or tool call, including reasoning hidden from the caller by `reasoning.exclude`. `first_content_token_ms` stops at the first answer text or tool call only. Both are measured from when OpenRouter received the request, not from provider dispatch. On reasoning models, `first_content_token_ms` is the time to the first answer token, and `first_content_token_ms - first_token_ms` is the time between the first reasoning and the first answer. It is omitted when no answer token arrived or the provider did not stream its response, whatever the request's `stream` setting.
>
> Inter-token latency is the mean gap between output tokens, matching vLLM's `request_time_per_output_token`: `(providerBodyEndMs - firstTokenMs) / (output_tokens - 1)`.
>
> | Destination | `provider_time_to_first_token_ms` | `inter_token_latency_ms` |
> | - | - | - |
> | Arize AX | | |
> | Braintrust | | |
> | ClickHouse | | |
> | Comet Opik | | |
> | Datadog | | |
> | Google BigQuery (beta) | | |
> | Grafana Cloud | | |
> | Langfuse | | |
> | LangSmith | | |
> | New Relic | | |
> | OpenTelemetry Collector | | |
> | PostHog | | |
> | Raindrop (beta) | | |
> | Ramp | | |
> | S3 / S3-Compatible | | |
> | Sentry | | |
> | Snowflake | | |
> | Vantage (beta) | | |
> | W\&B Weave | | |
> | Webhook | | |
>
> Every documented destination receives both.

> [accordion] Prompt and completion content
>
> | Destination | `input` (trace) | `output` (trace) | `input` (span) | `output` (span) |
> | - | - | - | - | - |
> | Arize AX | | | | |
> | Braintrust | — | — | | |
> | ClickHouse | — | — | | |
> | Comet Opik | | | | |
> | Datadog | — | — | | |
> | Google BigQuery (beta) | — | — | | |
> | Grafana Cloud | | | | |
> | Langfuse | | | | |
> | LangSmith | | | | |
> | New Relic | | | | |
> | OpenTelemetry Collector | | | | |
> | PostHog | — | — | | |
> | Raindrop (beta) | — | — | | |
> | Ramp | — | — | — | — |
> | S3 / S3-Compatible | | | | |
> | Sentry | — | — | | |
> | Snowflake | — | — | | |
> | Vantage (beta) | — | — | — | — |
> | W\&B Weave | — | — | | |
> | Webhook | | | | |

> [accordion] Model and provider
>
> | Destination | `model` | `modelParameters` | `providerName` | `providerSlug` |
> | - | - | - | - | - |
> | Arize AX | | | | |
> | Braintrust | | | | |
> | ClickHouse | | | | |
> | Comet Opik | | | | — |
> | Datadog | | — | | |
> | Google BigQuery (beta) | | | | |
> | Grafana Cloud | | | | |
> | Langfuse | | | | |
> | LangSmith | | | | |
> | New Relic | | | | |
> | OpenTelemetry Collector | | | | |
> | PostHog | | — | | — |
> | Raindrop (beta) | | — | | — |
> | Ramp | | | | |
> | S3 / S3-Compatible | | | | |
> | Sentry | | | — | — |
> | Snowflake | | | | |
> | Vantage (beta) | | | | |
> | W\&B Weave | | | | |
> | Webhook | | | | |

> [accordion] Token counts
>
> | Destination | `promptTokens` | `completionTokens` | `totalTokens` |
> | - | - | - | - |
> | Arize AX | — | — | — |
> | Braintrust | | | |
> | ClickHouse | | | |
> | Comet Opik | | | |
> | Datadog | | | |
> | Google BigQuery (beta) | | | |
> | Grafana Cloud | | | |
> | Langfuse | | | |
> | LangSmith | | | |
> | New Relic | | | |
> | OpenTelemetry Collector | | | |
> | PostHog | | | — |
> | Raindrop (beta) | | | |
> | Ramp | | | |
> | S3 / S3-Compatible | | | |
> | Sentry | | | |
> | Snowflake | | | |
> | Vantage (beta) | | | |
> | W\&B Weave | | | |
> | Webhook | | | |

> [accordion] Prompt token breakdown
>
> | Destination | `cachedTokens` | `audioTokens` | `videoTokens` |
> | - | - | - | - |
> | Arize AX | — | — | — |
> | Braintrust | | | |
> | ClickHouse | | — | — |
> | Comet Opik | | | |
> | Datadog | | | |
> | Google BigQuery (beta) | | — | — |
> | Grafana Cloud | | | |
> | Langfuse | | | |
> | LangSmith | | | |
> | New Relic | | | |
> | OpenTelemetry Collector | | | |
> | PostHog | | | |
> | Raindrop (beta) | — | — | — |
> | Ramp | | | |
> | S3 / S3-Compatible | | | |
> | Sentry | | | |
> | Snowflake | | — | — |
> | Vantage (beta) | | | |
> | W\&B Weave | | | |
> | Webhook | | | |

> [accordion] Completion token breakdown
>
> | Destination | `reasoningTokens` | `imageTokens` |
> | - | - | - |
> | Arize AX | — | — |
> | Braintrust | | |
> | ClickHouse | | — |
> | Comet Opik | | |
> | Datadog | | |
> | Google BigQuery (beta) | | — |
> | Grafana Cloud | | |
> | Langfuse | | |
> | LangSmith | | |
> | New Relic | | |
> | OpenTelemetry Collector | | |
> | PostHog | | |
> | Raindrop (beta) | — | — |
> | Ramp | | |
> | S3 / S3-Compatible | | |
> | Sentry | | |
> | Snowflake | | — |
> | Vantage (beta) | | |
> | W\&B Weave | | |
> | Webhook | | |

> [accordion] Cost totals
>
> | Destination | `inputCost` | `outputCost` | `totalCost` |
> | - | - | - | - |
> | Arize AX | — | — | — |
> | Braintrust | | | |
> | ClickHouse | | | |
> | Comet Opik | | | |
> | Datadog | | | |
> | Google BigQuery (beta) | | | |
> | Grafana Cloud | | | |
> | Langfuse | | | |
> | LangSmith | | | |
> | New Relic | | | |
> | OpenTelemetry Collector | | | |
> | PostHog | | | |
> | Raindrop (beta) | — | — | |
> | Ramp | | | |
> | S3 / S3-Compatible | | | |
> | Sentry | | | |
> | Snowflake | | | |
> | Vantage (beta) | | | |
> | W\&B Weave | | | |
> | Webhook | | | |

> [accordion] Unit prices
>
> | Destination | `inputUnitPrice` | `outputUnitPrice` |
> | - | - | - |
> | Arize AX | — | — |
> | Braintrust | | |
> | ClickHouse | | |
> | Comet Opik | — | — |
> | Datadog | | |
> | Google BigQuery (beta) | | |
> | Grafana Cloud | | |
> | Langfuse | | |
> | LangSmith | | |
> | New Relic | | |
> | OpenTelemetry Collector | | |
> | PostHog | — | — |
> | Raindrop (beta) | — | — |
> | Ramp | | |
> | S3 / S3-Compatible | | |
> | Sentry | — | — |
> | Snowflake | | |
> | Vantage (beta) | | |
> | W\&B Weave | | |
> | Webhook | | |

> [accordion] Status
>
> | Destination | `level` | `statusCode` | `statusMessage` |
> | - | - | - | - |
> | Arize AX | | — | |
> | Braintrust | | — | |
> | ClickHouse | | — | — |
> | Comet Opik | — | — | — |
> | Datadog | — | | |
> | Google BigQuery (beta) | | — | — |
> | Grafana Cloud | | — | |
> | Langfuse | | — | |
> | LangSmith | | — | |
> | New Relic | | — | |
> | OpenTelemetry Collector | | — | |
> | PostHog | — | — | |
> | Raindrop (beta) | — | — | — |
> | Ramp | | — | |
> | S3 / S3-Compatible | | | |
> | Sentry | — | — | |
> | Snowflake | | — | — |
> | Vantage (beta) | | — | |
> | W\&B Weave | — | — | — |
> | Webhook | | — | |

> [accordion] Finish reason
>
> | Destination | `finishReason` | `normalizedFinishReason` |
> | - | - | - |
> | Arize AX | | |
> | Braintrust | | |
> | ClickHouse | — | |
> | Comet Opik | | — |
> | Datadog | | |
> | Google BigQuery (beta) | — | |
> | Grafana Cloud | | |
> | Langfuse | | |
> | LangSmith | | |
> | New Relic | | |
> | OpenTelemetry Collector | | |
> | PostHog | — | — |
> | Raindrop (beta) | | — |
> | Ramp | | |
> | S3 / S3-Compatible | | |
> | Sentry | — | |
> | Snowflake | — | |
> | Vantage (beta) | | |
> | W\&B Weave | | |
> | Webhook | | |

> [accordion] Cost allocation block (beta)
>
> `openrouter_cost_allocation` is added to the trace metadata and the generation span's metadata only for destinations with the **Cost allocation** opt-in, so it reaches a destination exactly where that destination receives `metadata` in the next table. OTLP destinations flatten it to attributes such as `openrouter_cost_allocation.input_tokens`; see [Cost allocation](broadcast/generation-metadata.md#cost-allocation-beta) for the fields.
>
> | Destination | `openrouter_cost_allocation` (trace) | `openrouter_cost_allocation` (span) |
> | - | - | - |
> | Arize AX | | |
> | Braintrust | — | |
> | ClickHouse | — | |
> | Comet Opik | | |
> | Datadog | — | |
> | Google BigQuery (beta) | — | |
> | Grafana Cloud | | |
> | Langfuse | | |
> | LangSmith | | |
> | New Relic | | |
> | OpenTelemetry Collector | | |
> | PostHog | | — |
> | Raindrop (beta) | | — |
> | Ramp | | |
> | S3 / S3-Compatible | | |
> | Sentry | — | — |
> | Snowflake | — | |
> | Vantage (beta) | | |
> | W\&B Weave | | — |
> | Webhook | | |

> [accordion] Metadata and tags
>
> | Destination | `metadata` (trace) | `tags` | `metadata` (span) | `type` | `version` |
> | - | - | - | - | - | - |
> | Arize AX | | | | | — |
> | Braintrust | — | | | — | — |
> | ClickHouse | — | | | | — |
> | Comet Opik | | | | — | — |
> | Datadog | — | | | — | — |
> | Google BigQuery (beta) | — | | | | — |
> | Grafana Cloud | | | | | — |
> | Langfuse | | | | | |
> | LangSmith | | | | — | — |
> | New Relic | | | | | — |
> | OpenTelemetry Collector | | | | | — |
> | PostHog | | — | — | | — |
> | Raindrop (beta) | | — | — | | — |
> | Ramp | | | | | — |
> | S3 / S3-Compatible | | | | | |
> | Sentry | — | — | — | — | — |
> | Snowflake | — | | | | — |
> | Vantage (beta) | | | | | — |
> | W\&B Weave | | — | — | — | — |
> | Webhook | | | | | — |

## Additional generation metadata

Each destination has four **Additional generation metadata** toggles. They're off by default (a new [Vantage](broadcast/vantage.md) destination starts with **Cost** and **Cost allocation** on), and each adds a different set of fields to the trace's metadata, so turn on only what your destination needs. Set them under **Additional generation metadata** when you add or edit a destination, or with the matching field in the [destinations API](../../api/api-reference/observability/create-an-observability-destination.md).

| Toggle | API field | What it adds | Where it appears |
| - | - | - | - |
| [Cost](broadcast/generation-metadata.md#cost) | `broadcast_generation_cost` | Billing quantities, charges, BYOK, credit pool, service tier, and endpoint location | `metadata.openrouter_generation` |
| [Identity](broadcast/generation-metadata.md#identity) | `broadcast_generation_identity` | The app, API key, workspace, end user, and client SDK that made the request | `metadata.openrouter_generation` |
| [Request context](broadcast/generation-metadata.md#request-context) | `broadcast_generation_request_context` | Request IDs, lineage, routing preferences, presets, service tiers, and data region | `metadata.openrouter_generation` |
| [Cost allocation (beta)](broadcast/generation-metadata.md#cost-allocation-beta) | `broadcast_generation_cost_allocation` | Billed tokens and cost split by token kind, for cost-allocation tools | `metadata.openrouter_cost_allocation` |

Cost, Identity, and Request context all write to the same `openrouter_generation` object. A field listed under more than one toggle, such as `model` or `upstream_id`, is sent when any of those toggles is on. When none of the three is on, `openrouter_generation` is absent.

[Privacy Mode](#privacy-mode) keeps every field these toggles add, except [raw provider usage](broadcast/generation-metadata.md#raw-provider-usage). Because Privacy Mode removes `rawRequest`, these fields are how a Privacy Mode destination sees request settings such as `provider_preferences`. If your organization admin locks privacy settings, you can't turn on Identity.

How a destination stores these fields depends on its format. See the [S3 field locations](broadcast/s3.md#billing-quantities) and [OTEL attribute mappings](broadcast/otel-collector.md#billing-quantities) for examples.

[Broadcast generation metadata](broadcast/generation-metadata.md) lists every field each toggle adds:

* [Cost fields](broadcast/generation-metadata.md#cost), including:
  * [Provider request IDs and endpoint location](broadcast/generation-metadata.md#provider-request-ids-and-endpoint-location)
  * [Cancelled generations](broadcast/generation-metadata.md#cancelled-generations)
  * [Native server-tool counts](broadcast/generation-metadata.md#native-server-tool-counts)
  * [Cache TTL availability and BYOK reconciliation](broadcast/generation-metadata.md#cache-ttl-availability-and-byok-reconciliation)
  * [Raw provider usage](broadcast/generation-metadata.md#raw-provider-usage)
* [Identity fields](broadcast/generation-metadata.md#identity)
* [Request context fields](broadcast/generation-metadata.md#request-context)
* [Cost allocation (beta) fields](broadcast/generation-metadata.md#cost-allocation-beta)

## API Key Filtering

Each destination can be configured to only receive traces from specific API keys. This is useful when you want to:

* route traces from different parts of your application to different observability platforms
* isolate monitoring for specific use cases
* or send production API key traces at a lower sampling rate than development keys

When adding or editing a destination, you can select one or more API keys from your account. Only requests made with those selected API keys will have their traces sent to that destination. If no API keys are selected, the destination will receive traces from all your API keys or chatroom requests.

You can also select **excluded** API keys for a destination. Requests made with an excluded key are never sent to that destination, even if the key is also in the included list: exclusions take precedence. This is useful for keeping traces from internal or testing keys out of a production destination without having to enumerate every included key.

## Sampling Rate

Each destination can be configured with a sampling rate to control what percentage of traces are sent. This is useful for high-volume applications where you want to reduce costs or data volume while still maintaining visibility into your LLM usage. A sampling rate of 1.0 sends all traces, while 0.5 would send approximately 50% of traces.

> [!TIP]
>
> Sampling is deterministic: when you provide a `session_id`, all traces within that session will be consistently included or excluded together. This ensures you always see complete sessions in your observability platform rather than fragmented data.
>
> You’ll see full sessions per destination, but not necessarily the same sessions across all destinations.

## Privacy Mode

Each destination can optionally enable **Privacy Mode** to exclude prompt and completion content from traces. When Privacy Mode is enabled, the following data is stripped before sending traces:

* **Input messages** (prompts sent to the model)
* **Output choices** (completions returned by the model)
* **Error text** (the observation's `statusMessage`, and every field of `metadata.openrouter_error` except `code` and `shadow`, since these can repeat the provider's error message). The error level, status code, `openrouter_error.code`, and error ownership are still sent.

The output's `rawRequest` is removed with the output choices. All other trace data (including token counts, costs, timing, model information, model parameters, custom metadata, and the [additional generation metadata](#additional-generation-metadata) you turn on) is still sent normally. Model parameters include the request's `stop` sequences, which are caller-supplied text.

This is useful when you want to monitor LLM usage metrics and costs without exposing the actual content of conversations, for example to comply with data privacy regulations or internal policies.

To enable Privacy Mode, toggle the **Privacy Mode** checkbox in the **Privacy** section when configuring a destination.

> [!TIP]
>
> Privacy Mode is configured per destination. You can send full traces to one destination for debugging while sending privacy-redacted traces to another for cost monitoring.

## Member email

Turn on **Add the member's email to each trace** (`include_user_email`) in a destination's **Privacy** section to send the email of the member behind the request as `user.email` (`openrouter.user_email` and `<prefix>_user_email` in OpenRouter metadata; `trace.userEmail`, or `traces[i].userEmail` in a batch, in S3 and Hugging Face exports). It is the same member as `creator_user_id`: the API key's creator, the member a key with no creator acts for, or the signed-in user in the web app. A key an admin created, reassigned or shared shows its creator, not the sender. It is off by default, only destinations that turn it on receive it, and Privacy Mode keeps it. In an organization, only an organization admin can turn it on, and only for the receiver they reviewed; anyone who can edit the destination can turn it off. Changing a destination's type or connection settings (endpoint, headers, credentials) always turns the email off, whoever makes the change and including through the management API, until an organization admin, or the owner of a personal account, turns it on again for the new receiver. Braintrust, Langfuse, Metronome, Opik, PostHog, Raindrop and Weave destinations never carry it. In Langfuse, `public: true` metadata makes the whole trace public, and requests that share a `trace_id` add spans to one trace, so a later public request would expose the email on earlier spans. A delivery that carries it doesn't follow redirects: the destination's redirect fails that delivery.

It is available for Arize AX, ClickHouse, Datadog, Elastic, Google BigQuery, Grafana Cloud, Hugging Face, LangSmith, New Relic, OpenTelemetry Collector, Ramp, S3, Sentry, Snowflake, Vantage and Webhook destinations; the setting is hidden for Braintrust, Comet Opik, Metronome, PostHog, Raindrop and W\&B Weave, which do not receive it.

## Security

Your destination credentials are encrypted before being stored and are only decrypted when sending traces. Traces are sent asynchronously after requests complete, so enabling broadcast does not add latency to your API responses.

## Organization Support

Broadcast can be configured at both the individual user level and the organization level. Organization admins can set up shared destinations that apply to all API keys within the organization, ensuring consistent observability across your team.

## Walkthroughs

Step-by-step guides for configuring specific observability destinations:

* [Arize AX](broadcast/arize.md) - ML observability and monitoring
* [Braintrust](broadcast/braintrust.md) - LLM evaluation and monitoring
* [ClickHouse](broadcast/clickhouse.md) - Real-time analytics database
* [Comet Opik](broadcast/opik.md) - LLM evaluation and testing
* [Datadog](broadcast/datadog.md) - Full-stack monitoring and analytics
* [Elastic Observability](broadcast/elastic.md) - Search-powered observability for traces
* [Google BigQuery](broadcast/bigquery.md) - Serverless cloud data warehouse
* [Grafana Cloud](broadcast/grafana.md) - Observability and monitoring platform
* [Hugging Face Storage Buckets](broadcast/hugging-face.md) - Store traces in Hugging Face Storage Buckets
* [Langfuse](broadcast/langfuse.md) - Open-source LLM engineering platform
* [LangSmith](broadcast/langsmith.md) - LangChain observability and debugging
* [New Relic](broadcast/newrelic.md) - Full-stack observability platform
* [OpenTelemetry Collector](broadcast/otel-collector.md) - Send traces to any OTLP-compatible backend
* [PostHog](broadcast/posthog.md) - Product analytics with LLM tracking
* [Raindrop](broadcast/raindrop.md) - AI observability and monitoring
* [Ramp](broadcast/ramp.md) - AI usage tracking and cost management
* [S3 / S3-Compatible](broadcast/s3.md) - Store traces in S3, R2, or compatible storage
* [Sentry](broadcast/sentry.md) - Application monitoring and error tracking
* [Snowflake](broadcast/snowflake.md) - Cloud data warehouse for analytics
* [Vantage](broadcast/vantage.md) - LLM cost allocation (beta)
* [W\&B Weave](broadcast/weave.md) - LLM observability and tracking
* [Webhook](broadcast/webhook.md) - Send traces to any HTTP endpoint
