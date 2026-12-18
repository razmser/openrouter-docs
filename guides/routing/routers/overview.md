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

# Model Routing

> Let a router pick the model for each request, and compare routers on the Model Routing Benchmarks

A model router picks which model handles each request. You send a router slug, such as `openrouter/auto`, as the `model`, and the router chooses a model from the catalog for that request. The response's `model` field tells you which model served it.

OpenRouter offers its own routers and also provides routers and composite models built by others. You can find them all in the [model catalog](https://openrouter.ai/models).

Model routing sits on top of [provider routing](../provider-selection.md). Once a router picks a model, OpenRouter chooses among the providers that host it using your provider preferences, live uptime and latency, price, and prompt cache state, the same way it does for a direct request to that model.

> [!NOTE]
>
> Looking to classify, triage, or judge inputs with a **decision model** directly (instead of routing a chat prompt)? Use the [Decisions API](../../features/decisions.md) (`POST /api/v1/decisions`) for typed answers (`choice`, `noul`, `score`, `box`, `multi_choice`) with calibrated probabilities, and discover available decision models with `GET /api/v1/models?output_modalities=decisions`.

## Choose a router

### Auto Router

| Router | Slug | Use it when |
| - | - | - |
| [Auto Router](auto-router.md) | `openrouter/auto` | You want one general purpose slug for mixed traffic, apps, and agents. |
| [Auto Code](auto-code.md) | `openrouter/auto-code` | You run a coding agent or harness and want a router tuned for pass rate, speed, and cost per solved task. |

Auto Router and Auto Code run on the same routing engine. A fast decision model rates each request, and a routing policy weighs that rating against live prices, cache status, and benchmark results to pick a model and reasoning effort. Both work inside the model pool your [guardrails](../../features/guardrails.md), [zero data retention](../../features/zdr.md) requirements, provider restrictions, BYOK keys, and allowed and excluded model lists permit.

### Specialty routers

| Router | Slug | Use it when |
| - | - | - |
| [Free Models Router](free-router.md) | `openrouter/free` | You want zero-cost inference for experiments and low-volume use. |
| [Pareto Router](pareto-router.md) | `openrouter/pareto-code` | You want a coding model selected by benchmark score, with `min_coding_score` selecting one of three coding-score tiers. |
| [Fusion Router](fusion-router.md) | `openrouter/fusion` | You want deep research, with a panel of models deliberating on one answer. |

### Routing technologies

| Router | Slug | Use it when |
| - | - | - |
| [Switchyard](switchyard-router.md) | `nvidia/switchyard` | You want to switch between a small set of models you choose, powered by NVIDIA NeMo Switchyard. |
| [Jev Router](jev-router.md) | `typesafe/jev-router` | You want TypeSafe's Jev decision model to pick a model and reasoning effort. |

## Compare routers on the Model Routing Benchmarks

The [Model Routing Benchmarks](https://openrouter.ai/benchmarks/routers) page publishes score and cost per task for each router on OpenRouter, next to single-model baselines, across coding, agentic, and multimodal benchmarks. Runs repeat periodically.

## Inspect routing decisions

Send the `X-OpenRouter-Metadata: enabled` header to get [router metadata](router-metadata.md) on the response. The router's pipeline stage lists the models it considered, the one it picked, and why. In the [chatroom](https://openrouter.ai/chat?models=openrouter%2Fauto), a routing insights panel shows the same analysis beside each reply.

## Pricing

Routers don't add a routing fee. You pay the standard price of the model that serves the request, and the context length is that model's. Judge-backed [Switchyard](switchyard-router.md#the-judge) requests also bill a separate judge call. Because most routers have no fixed price of their own, the [Models API](../../overview/models.md) lists their `prompt` and `completion` pricing as `"-1"`. The Free Models Router is the exception and lists `"0"`.
