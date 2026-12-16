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

# Auto Exacto for providers

> How Auto Exacto routes tool-calling traffic between provider endpoints and how to improve your ranking

[Auto Exacto](../routing/auto-exacto.md) is a routing step that automatically reorders providers for all requests that include tools. It runs by default on every tool-calling request and may change how much tool-calling traffic your endpoints receive. This page explains what that means for a provider listed through the [provider integration](integration.md).

## How traffic is affected

Auto Exacto shifts tool-calling traffic toward providers that perform well on tool-use quality signals. Providers with strong metrics are moved to the front of the routing order and will receive more tool-calling requests, while providers with weaker signals are deprioritized and will see less.

Non-tool-calling traffic is **not affected** by Auto Exacto -- it continues to follow [default routing](../routing/provider-selection.md#default-routing).

## How ranking factors are determined

Auto Exacto uses three classes of signals, all derived from real traffic and evaluations on your endpoints:

* **Throughput** -- real-time tokens-per-second measured from actual requests routed through your endpoint (visible on the [Performance tab](https://openrouter.ai/models) of any model page).
* **Tool-calling success rate** -- how reliably your endpoint completes tool calls without errors (also visible on the Performance tab).
* **Benchmark data** -- results from internal evaluations we run against provider endpoints. We are actively collecting this data and will make it available in your provider dashboard soon so you can review and run the same benchmarks on your end.

These are the same metrics available in your provider dashboard. Once onboarded, our team can give you access to it.

## How deprioritization thresholds work

Auto Exacto checks each signal against its own threshold. A signal needs measurements from at least four endpoints to set a threshold. A missing score alone does not trigger a derank.

* **Benchmark accuracy** uses a historical baseline for each model and benchmark type. The cutoff is two robust standard deviations below the median endpoint score. The baseline can change as results arrive during the first 21 days of qualifying results. After that window closes, later benchmark runs can change your endpoint's weighted score but do not move the cutoff.
* **Throughput** uses a cutoff 1.5 robust standard deviations below the current median for tool-capable endpoints serving the same model variant.
* **Tool-calling success rate** uses a cutoff two robust standard deviations below the current median for tool-capable endpoints serving the same model variant.

Routing estimates the spread of scores from the median absolute deviation (MAD). The provider dashboard shows the threshold used for each comparison.

Auto Exacto sorts endpoints into three tiers, in this order:

1. **Good standing** requires at least 50 requests in the last 30 minutes, at least 50 requests that finished with `tool_calls` in the last 2 hours, and no active derank.
2. **Insufficient data** means the endpoint has no active derank and at least one traffic count is below its minimum or unavailable.
3. **Deprioritized** means at least one signal fell below its threshold. This takes precedence even at low traffic volumes.

Open the endpoint's **Tool Calling** tab to see the counts behind **Insufficient data**. Routing needs performance data for both the last 5 minutes and the last 30 minutes to report these counts. If either sample is missing, both totals appear as unavailable even when earlier traffic met the minimums.

In **Derank history**, an observed pass applies to one signal. For example, throughput can meet its threshold while the endpoint still has too few tool-call requests for good standing.

## How to improve your ranking

To maximize the tool-calling traffic routed to your endpoints:

* **Maintain high tool-call reliability** -- ensure your endpoint returns well-formed tool call responses consistently.
* **Optimize throughput** -- minimize queueing and stream tokens as soon as they are available (see [Performance Metrics](integration.md#11-performance-metrics) above).
* **Return early 429s under load** -- rather than queueing and degrading throughput, return rate limit errors so we can retry with another provider and your metrics stay healthy. If the load is one abusive account, [report it](provider-api.md#abuse-reports) rather than only rate limiting it.
