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

# Frameworks and Integrations Overview

> Using OpenRouter with Popular Frameworks and Integrations

OpenRouter integrates seamlessly with popular AI frameworks and SDKs. Choose your preferred framework below for detailed integration guides:

## Available Framework Integrations

* **[Effect AI SDK](effect-ai-sdk.md)** - Integration with TypeScript Effect applications using the Effect AI SDK
* **[LangChain](langchain.md)** - Integration with LangChain for Python and JavaScript applications
* **[LlamaIndex](https://developers.llamaindex.ai/python/framework-api-reference/llms/openrouter/)** - Integration with LlamaIndex for Python and TypeScript RAG applications
* **[Mastra](mastra.md)** - Unified interface for AI model access through Mastra framework
* **[OpenAI SDK](openai-sdk.md)** - Direct integration using the official OpenAI SDK for Python and TypeScript
* **[PydanticAI](pydantic-ai.md)** - High-level interface for Python applications using PydanticAI
* **[TanStack AI](tanstack-ai.md)** - Integration with TanStack AI for React, Solid, and Preact applications
* **[Vercel AI SDK](vercel-ai-sdk.md)** - Integration with Next.js applications using the Vercel AI SDK

## Other Integrations:

* **[Aider](https://aider.chat/docs/llms/openrouter.html)** - Integration with Aider coding assistant
* **[Claude Code](../../cookbook/coding-agents/claude-code-integration.md)** - Connect Claude Code directly to OpenRouter's Anthropic-compatible API (`https://openrouter.ai/api`)
* **[Cline](https://docs.cline.bot/provider-config/openrouter)** - Integration with Cline coding assistant
* **[Codex CLI](../../cookbook/coding-agents/codex-cli.md)** - Run OpenAI Codex CLI on OpenRouter models
* **[Deep Agents CLI](https://docs.langchain.com/oss/python/deepagents/cli/providers)** - Integration with Deep Agents terminal coding agent
* **[Junie CLI](../../cookbook/coding-agents/junie.md)** - Integration with JetBrains Junie agentic coding tool
* **[Kilo Code](https://kilocode.ai/docs/providers/openrouter)** - Integration with KiloCode coding assistant
* **[Langfuse](langfuse.md)** - Integration with Langfuse Observability and Tracing
* **[Roo Code](https://docs.roocode.com/providers/openrouter?_highlight=openrouter)** - Integration with Roo Code coding assistant
* **[VSCode Copilot](https://code.visualstudio.com/docs/copilot/customization/language-models#_bring-your-own-language-model-key)** - Integration with VSCode Copilot
* **[Xcode](xcode.md)** - Integration with Xcode coding assistant

You can also find additional examples in our [GitHub repository](https://github.com/OpenRouterTeam/openrouter-examples).
