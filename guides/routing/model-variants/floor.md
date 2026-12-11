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

# Floor Variant

> Lowest-cost model inference with :floor

The `:floor` variant optimizes for cost. When you use `:floor`, OpenRouter sorts the model's providers by price and also makes [flex service tier](../../features/service-tiers.md) endpoints eligible, so a provider's discounted flex tier can serve the request when it is the cheapest option.

## Usage

Append `:floor` to any model ID:

```json lines theme={null}
{
  "model": "openai/gpt-5.2:floor"
}
```

## How it works

`:floor` does two things:

1. **Sorts all eligible endpoints by price**, the same effect as setting [`provider.sort` to `"price"`](../provider-selection.md#provider-sorting).
2. **Admits flex service tier endpoints** into the eligible pool. Unlike the [`service_tier: "flex"` parameter](../../features/service-tiers.md), which tries flex endpoints first and only falls back to endpoints priced at or below a flex endpoint on both input and output, `:floor` gives flex endpoints no preference: they simply compete on price with the whole pool. Since flex pricing is discounted, flex endpoints tend to sort first, with regular endpoints as the next-cheapest fallback if a flex endpoint is unavailable.

Billing follows the tier the provider actually serves: a request served on the flex tier is billed at the flex rate, and if the provider serves it on the default tier instead, you're billed the default rate. See [Service Tiers](../../features/service-tiers.md) for the full comparison of tier-selection options.

If you want price sorting without flex tier eligibility, set `provider.sort` to `"price"` instead of using `:floor`.
