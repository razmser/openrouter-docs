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

# GitHub Copilot

> Use GitHub Copilot bring-your-own-key models with OpenRouter

GitHub Copilot lets you bring your own key (BYOK) and add models from OpenRouter. You configure each model separately, and each model has an **Endpoint type** setting that decides which OpenRouter API Copilot calls.

## Choose the Responses endpoint type

> [!WARNING]
>
> Set **Endpoint type** to **Responses** for every OpenRouter chat model you add to Copilot, whatever the model family.

Both OpenRouter APIs serve every chat model. Copilot handles the two APIs differently:

| Endpoint type | OpenRouter API | Behavior in Copilot |
| - | - | - |
| Responses | `POST /api/v1/responses` | Sends one request per message, plus one follow-up request for each tool result. Recommended. |
| Chat completions API | `POST /api/v1/chat/completions` | Can send the same turn twice, so the reply appears twice and Copilot can show a `missing_finish_reason` error. |

## Configure a model

1. Create an API key on the [OpenRouter API keys page](https://openrouter.ai/keys).
2. In Copilot, add OpenRouter as a BYOK provider with your API key. In VS Code, follow the [VS Code instructions for bringing your own language model key](https://code.visualstudio.com/docs/copilot/customization/language-models#_bring-your-own-language-model-key).
3. Add each model by its [OpenRouter model ID](https://openrouter.ai/models), for example `z-ai/glm-5.3`.
4. In the model's configuration, set **Endpoint type** to **Responses**.
5. Under **Capabilities**, select the features the model supports, such as tool calling, streaming, vision, and thinking.
6. Click **Test connection**, and then click **Save**.

## Troubleshooting

* **Replies appear twice, or Copilot shows `missing_finish_reason`:** the model uses the **Chat completions API** endpoint type. Edit the model and change **Endpoint type** to **Responses**.
* **Check what Copilot sent:** open the [Logs page](https://openrouter.ai/logs). If you see two requests a few seconds apart with the same input for one message, Copilot resent the turn. A follow-up request that carries a tool result is expected and is not a duplicate.
