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

# Nanocode

> Use Nanocode with OpenRouter

## What is Nanocode?

[Nanocode](https://nanocode.xyz) is an open-source durable agent harness that ships as a single binary (`nanocode`). It runs native Codex, Claude, Antigravity, and Pi harnesses on one durable runtime, so you can run each model the way its lab designed it to run.

With OpenRouter, Nanocode runs OpenRouter models that support tool calling through a single API key, using the `openrouter/<model>` model route.

## Prerequisites

* An OpenRouter API key. Create one on the [API Keys page](https://openrouter.ai/settings/keys). Keys start with `sk-or-v1-`.
* macOS or Linux. For Windows, see the PowerShell installer in the [Nanocode docs](https://nanocode.xyz/docs/introduction/getting-started).

## Step 1: Install Nanocode

```bash lines theme={null}
curl -fsSL https://nanocode.xyz/install | sh
```

For other installation options, see the [Nanocode docs](https://nanocode.xyz/docs/introduction/getting-started).

## Step 2: Set your OpenRouter API key

Export your key in the shell that runs Nanocode:

```bash lines theme={null}
export OPENROUTER_API_KEY="sk-or-v1-..."
```

When `OPENROUTER_API_KEY` is set, Nanocode saves it to the Nanocode home directory and uses it for that session. Later sessions without the variable use the saved key.

## Step 3: Pick a model

List the OpenRouter models Nanocode can run, and the harness each one uses:

```bash lines theme={null}
nanocode models
```

OpenRouter models appear with an `openrouter/` prefix. Nanocode fetches the list at startup and only shows it after you set your key in Step 2.

## Step 4: Start a session

Pass an `openrouter/` model with `--model`:

```bash lines theme={null}
nanocode --model openrouter/z-ai/glm-5.3
```

In the terminal UI, use `/model` to switch models. To make an OpenRouter model the default for every new session, save it with `nanocode default`:

```bash lines theme={null}
nanocode default model openrouter/z-ai/glm-5.3
```

## How Nanocode routes OpenRouter models

Nanocode picks the harness and the OpenRouter endpoint for each model:

| Model | Harness | OpenRouter endpoint |
| - | - | - |
| `anthropic/*` models served on `/api/v1/messages` | Claude | [Anthropic Messages](../../api/api-reference/anthropic-messages/create-a-message.md) (`/api/v1/messages`) |
| Other models served on `/api/v1/responses` | Codex | [Responses](../../api_reference/responses/overview.md) (`/api/v1/responses`) |

Nanocode only lists models that support tool calling and are served on one of these endpoints.

When the slug names a model Nanocode already knows, Nanocode uses that model's built-in thinking levels, speed tiers, and context window. Both spellings resolve to the same model, for example `openrouter/anthropic/claude-sonnet-5.5` and `openrouter/claude-sonnet-5-5`. Other models run with the context window that OpenRouter's model list reports.

Requests from Nanocode carry OpenRouter [app attribution](../../app-attribution.md) headers that identify Nanocode as the app.

> [!NOTE]
>
> The Antigravity and Pi harnesses don't run on OpenRouter. To use Google models through OpenRouter, run them on the `openrouter/` route, which uses the Codex harness.

## Troubleshooting

* **The model isn't found:** Run `nanocode models` and copy the exact `openrouter/` ID. Nanocode only lists models that support `tools` and are served on `/api/v1/responses`, or, for `anthropic/*` models, on `/api/v1/messages`. If no `openrouter/` models appear, check that you set your key in Step 2.
* **401 errors:** Check that `OPENROUTER_API_KEY` holds a valid key. If you rotated your key, export the new one so Nanocode saves it.
* **Nanocode refuses the request before sending it:** Nanocode checks for a missing key, an empty model, or an unknown model before it sends a request. Set the key and use an ID from `nanocode models`.
