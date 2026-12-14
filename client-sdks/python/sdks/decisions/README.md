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

# Decisions

> Decisions endpoints

## Overview

Decisions endpoints

### Available Operations

* [create](#create) - Submit a Decisions request

## create

Asks a Decisions model typed questions about the content in `state` and returns one typed answer per question. Every `/api/alpha/decisions` body works here unchanged; the [Decisions v1 guide](https://openrouter.ai/docs/client-sdks/python/docs/guides/features/decisions-v1) walks through each question type.

### Question types

| `type` | Answer |
| - | - |
| `noul` | Probability the statement is true |
| `predicate` | Same as `noul` |
| `choice` | Winning key and probabilities |
| `score` | Expected score and probabilities |
| `box` | Bounding box in an image |
| `extract_text` | String |
| `extract_number` | Number |
| `extract_date` | ISO date |
| `extract_time` | Time of day |
| `extract_datetime` | ISO date and time |
| `extract_duration` | Length of time |
| `extract_estimate` | Number or date distribution |
| `extract_forecast` | One estimate per step |
| `multi_extract_text` | List of strings |
| `multi_extract_number` | List of numbers |
| `multi_extract_date` | List of ISO dates |

`extract_*` and `multi_extract_*` questions take their settings in `criteria`. A value answer's `value` is `null` when the probability of no answer passes `criteria.null_threshold`, and `choice` and `score` answers can omit `probabilities`.

### Mixed requests

A request that mixes value questions with `noul`, `predicate`, `choice`, `score` or `box` runs as one generation on an endpoint that serves both. The answers are merged, usage is summed, and the request succeeds or fails as a whole. See [Mixed requests](https://openrouter.ai/docs/client-sdks/python/docs/guides/features/decisions-v1#mixed-requests).

### Errors

A question type, setting or asset the endpoint cannot serve fails with `400` before anything is sent upstream. A failed request is not billed. See [Capability errors](https://openrouter.ai/docs/client-sdks/python/docs/guides/features/decisions-v1#capability-errors).

### Example Usage: judgment\_and\_value

```python theme={null}
from openrouter import OpenRouter
import os


with OpenRouter(
    http_referer="<value>",
    x_open_router_title="<value>",
    x_open_router_categories="<value>",
    api_key=os.getenv("OPENROUTER_API_KEY", ""),
) as open_router:

    res = open_router.decisions.create(model="liquid/d1.2", questions={
        "invoice_number": {
            "type": "extract_text",
        },
        "is_churn_risk": {
            "type": "noul",
        },
    })

    # Handle response
    print(res)

```

### Example Usage: judgments

```python theme={null}
from openrouter import OpenRouter
import os


with OpenRouter(
    http_referer="<value>",
    x_open_router_title="<value>",
    x_open_router_categories="<value>",
    api_key=os.getenv("OPENROUTER_API_KEY", ""),
) as open_router:

    res = open_router.decisions.create(model="typesafe/jev-1.13", questions={
        "is_bug": {
            "type": "noul",
        },
        "team": {
            "criteria": {
                "account": "Login, permissions, or profile issues.",
                "frontend": "Rendering, layout, or browser compatibility issues.",
                "payments": "Checkout, billing, or payment processing issues.",
            },
            "type": "choice",
        },
        "urgency": {
            "criteria": [
                "Can wait for the next release",
                "Should be fixed this week",
                "Blocking revenue right now",
            ],
            "type": "score",
        },
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter | Type | Required | Description | Example |
| - | - | - | - | - |
| `model` | *str* | ✔️ | N/A | |
| `questions` | Dict\[str, [components.DecisionsV1RequestQuestions](https://openrouter.ai/docs/client-sdks/python/components/decisionsv1requestquestions.mdx)] | ✔️ | Questions keyed by name; each answer is returned under the same key. | |
| `http_referer` | *Optional\[str]* | ➖ | The app identifier should be your app's URL and is used as the primary identifier for rankings. This is used to track API usage per application.  | |
| `x_open_router_title` | *Optional\[str]* | ➖ | The app display name allows you to customize how your app appears in OpenRouter's dashboard.  | |
| `x_open_router_categories` | *Optional\[str]* | ➖ | Comma-separated list of app categories (e.g. "cli-agent,cloud-agent"). Used for marketplace rankings.  | |
| `assets` | Dict\[str, [components.ExtractionAsset](https://openrouter.ai/docs/client-sdks/python/components/extractionasset.mdx)] | ➖ | Assets keyed by reference string. Value questions read images and PDFs from here. Write a reference wherever the asset belongs in `state` or a question `instructions`; every asset must be referenced at least once. A value-only request with an empty or omitted `state` is the exception: its assets are read without a reference, as on `/api/alpha/extractions`. Requests with `noul`, `choice`, `score` or `box` questions follow `/api/alpha/decisions`, which takes PNG and JPEG assets only and always requires a reference. When value questions carry two or more assets, an object or array `state` cannot name an asset as a whole value (for example `{"receipt": "receipt_a"}`), because the extractor reads images by position and cannot map the key; that returns 400. Name it inside a string `state` or a question `instructions` instead. | |
| `provider` | [OptionalNullable\[components.ProviderPreferences\]](https://openrouter.ai/docs/client-sdks/python/components/providerpreferences.mdx) | ➖ | N/A | \{ "allow\_fallbacks": true } |
| `reference_date` | *Optional\[str]* | ➖ | ISO date that anchors dates written without a year in `extract_date`, `extract_datetime` and `multi_extract_date` answers, as on `/api/alpha/extractions`. Other question types do not read it. | |
| `session_id` | *Optional\[str]* | ➖ | A unique identifier for grouping related requests (e.g., a conversation or agent workflow). Used for observability grouping in Broadcast and private logging; never sent to the provider. If provided in both the request body and the x-session-id header, the body value takes precedence. Maximum of 256 characters. | session-1234 |
| `state` | [Optional\[components.DecisionsV1RequestState\]](https://openrouter.ai/docs/client-sdks/python/components/decisionsv1requeststate.mdx) | ➖ | The content to evaluate: a plain string, or a JSON object or array of related context. Required when any question is `noul`, `choice`, `score` or `box`: omitting it then returns 400. A request whose questions are all value questions may omit it when it carries assets. Value questions read an object or array `state` as its JSON serialization, so their span offsets index that string, not the original field values; inline `image_url`, `input_audio` and `video_url` parts are not read by value questions and are rejected with 400. | |
| `trace` | [Optional\[components.TraceConfig\]](https://openrouter.ai/docs/client-sdks/python/components/traceconfig.mdx) | ➖ | Metadata for observability and tracing. Known keys (trace\_id, trace\_name, span\_name, generation\_name, parent\_span\_id) have special handling. Additional keys are passed through as custom metadata to configured broadcast destinations. | \{ "trace\_id": "trace-abc123", "trace\_name": "my-app-trace" } |
| `user` | *Optional\[str]* | ➖ | N/A | |
| `retries` | [Optional\[utils.RetryConfig\]](https://openrouter.ai/docs/client-sdks/python/models/utils/retryconfig.mdx) | ➖ | Configuration to override the default retry behavior of the client. | |

### Response

**[components.DecisionsV1Response](https://openrouter.ai/docs/client-sdks/python/components/decisionsv1response.mdx)**

### Errors

| Error Type | Status Code | Content Type |
| - | - | - |
| errors.BadRequestResponseError | 400 | application/json |
| errors.UnauthorizedResponseError | 401 | application/json |
| errors.PaymentRequiredResponseError | 402 | application/json |
| errors.ForbiddenResponseError | 403 | application/json |
| errors.NotFoundResponseError | 404 | application/json |
| errors.PayloadTooLargeResponseError | 413 | application/json |
| errors.TooManyRequestsResponseError | 429 | application/json |
| errors.InternalServerResponseError | 500 | application/json |
| errors.BadGatewayResponseError | 502 | application/json |
| errors.ServiceUnavailableResponseError | 503 | application/json |
| errors.EdgeNetworkTimeoutResponseError | 524 | application/json |
| errors.ProviderOverloadedResponseError | 529 | application/json |
| errors.OpenRouterDefaultError | 4XX, 5XX | \*/\* |
