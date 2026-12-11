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

# Ori

> Ori is OpenRouter's family of tools for putting agents to work with any model, in your terminal, in Slack, and on your desktop

[Ori](https://openrouter.ai/ori) is OpenRouter's family of tools for putting agents to work with any model. One CLI, `ori`, signs you in with your OpenRouter account and gives every tool access to the models, credits, and org settings you already have.

## The Ori tools

| Tool | What it does | Status |
| - | - | - |
| [Ori Harness](https://openrouter.ai/ori/harness) | Runs the agent CLI you already use, such as Claude Code, Codex, OpenCode, or Hermes, on OpenRouter with one command. See the [Ori Harness guide](harness.md). | Available |
| Ori Code | OpenRouter's native terminal coding agent, built for working with many models. | Available |
| Ori Intern | Slack agents that learn skills and run on any model. | Waitlist |
| Ori Desktop | Send tasks to any OpenRouter model from the Mac menu bar. | Waitlist |

Join the waitlist for Ori Intern and Ori Desktop at [openrouter.ai/ori](https://openrouter.ai/ori).

## Install Ori

Install the CLI, then sign in with your OpenRouter account. For interactive use you don't need an API key.

> [tab] macOS, Linux, WSL
>
> ```sh theme={null}
> curl -fsSL https://openrouter.ai/labs/ori/install.sh | bash
> ```
>
> ```typescript title="TypeScript" lines theme={null}
> const script = await fetch("https://openrouter.ai/labs/ori/install.sh").then((r) => r.text());
> Bun.spawnSync(["bash", "-c", script], { stdout: "inherit", stderr: "inherit" });
> ```
>
> ```python title="Python" lines theme={null}
> import subprocess
> import requests
>
> script = requests.get("https://openrouter.ai/labs/ori/install.sh", timeout=60)
> script.raise_for_status()
> subprocess.run(["bash"], input=script.text, text=True, check=True)
>
> ```
>
> ```go title="Go" lines theme={null}
> resp, err := http.Get("https://openrouter.ai/labs/ori/install.sh")
> if err != nil {
> 	log.Fatal(err)
> }
> defer resp.Body.Close()
> if resp.StatusCode != http.StatusOK {
> 	log.Fatalf("download failed: %s", resp.Status)
> }
>
> cmd := exec.Command("bash")
> cmd.Stdin = resp.Body
> cmd.Stdout = os.Stdout
> cmd.Stderr = os.Stderr
> if err := cmd.Run(); err != nil {
> 	log.Fatal(err)
> }
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> irm https://openrouter.ai/labs/ori/install.ps1 | iex
> ```

```sh theme={null}
ori login
```

Then run the tool you want:

```sh theme={null}
ori claude          # Claude Code on OpenRouter (or codex, opencode, hermes, ...)
ori code            # Ori Code, OpenRouter's native coding agent
```

Without a model setting, Ori Code uses `openrouter/auto`. Pass `--model` with any OpenRouter model ID to choose one.

## Next steps

* [Ori Harness](harness.md): run your agent CLI on OpenRouter.
* [Configuration](configuration.md): settings, models, and defaults for every Ori tool.
* [Changelog](changelog.md): what changed in each Ori release.
