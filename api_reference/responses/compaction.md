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

# Compaction

> Server-side context compaction with the Responses API

The `context_management` parameter asks the provider to compact a long conversation on the server. When the input grows past `compact_threshold` tokens, the provider summarizes the earlier context and returns it as an encrypted `compaction` output item.

> [!WARNING]
>
> Compaction is supported for OpenAI models served by OpenAI or Azure. Providers whose requests are translated to another API format, such as Chat Completions or Anthropic Messages, drop the field and return a normal response without a `compaction` item. Other Responses-compatible providers receive the field as-is, and their behavior isn't guaranteed.

## Enable compaction

Send `context_management` with a `compaction` entry:

```typescript title="TypeScript" lines theme={null}
const conversation = [
  { role: 'user', content: 'Summarize the key ideas of the theory of relativity.' },
];

const response = await fetch('https://openrouter.ai/api/v1/responses', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${process.env.OPENROUTER_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    model: 'openai/gpt-5-mini',
    input: conversation,
    context_management: [
      { type: 'compaction', compact_threshold: 200000 },
    ],
  }),
});

const result = await response.json();
console.log(JSON.stringify(result, null, 2));

```

```python title="Python" lines theme={null}
import json
import os
import requests

conversation = [
    {'role': 'user', 'content': 'Summarize the key ideas of the theory of relativity.'},
]

response = requests.post(
    'https://openrouter.ai/api/v1/responses',
    headers={
        'Authorization': f'Bearer {os.environ["OPENROUTER_API_KEY"]}',
        'Content-Type': 'application/json',
    },
    json={
        'model': 'openai/gpt-5-mini',
        'input': conversation,
        'context_management': [
            {'type': 'compaction', 'compact_threshold': 200000},
        ],
    },
)

result = response.json()
print(json.dumps(result, indent=2))

```

```go title="Go" lines theme={null}
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"os"
)

func main() {
	conversation := []map[string]any{
		{"role": "user", "content": "Summarize the key ideas of the theory of relativity."},
	}

	body, _ := json.Marshal(map[string]any{
		"model": "openai/gpt-5-mini",
		"input": conversation,
		"context_management": []map[string]any{
			{"type": "compaction", "compact_threshold": 200000},
		},
	})

	req, _ := http.NewRequest("POST", "https://openrouter.ai/api/v1/responses", bytes.NewReader(body))
	req.Header.Set("Authorization", "Bearer "+os.Getenv("OPENROUTER_API_KEY"))
	req.Header.Set("Content-Type", "application/json")

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		log.Fatal(err)
	}
	defer resp.Body.Close()

	data, _ := io.ReadAll(resp.Body)
	var out bytes.Buffer
	if err := json.Indent(&out, data, "", "  "); err != nil {
		log.Fatal(string(data))
	}
	fmt.Println(out.String())
}

```

```bash title="cURL" lines theme={null}
curl -s https://openrouter.ai/api/v1/responses \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-5-mini",
    "input": [
      { "role": "user", "content": "Summarize the key ideas of the theory of relativity." }
    ],
    "context_management": [
      { "type": "compaction", "compact_threshold": 200000 }
    ]
  }' | jq .

```

## Response format

When compaction runs, `output` includes a `compaction` item before the model's reply:

```json title="Compaction output item" theme={null}
{
  "type": "compaction",
  "id": "cmp_abc123",
  "encrypted_content": "gAAAAABo..."
}
```

## Continue the conversation

The Responses API on OpenRouter is stateless, so send the full history on every turn. Keep the returned `compaction` item in `input` in place of the context it replaced, followed in order by the output items that came after it, then append new messages. The provider expands the encrypted summary on the next request.

```json title="Next turn input" theme={null}
[
  { "type": "compaction", "id": "cmp_abc123", "encrypted_content": "gAAAAABo..." },
  { "type": "message", "role": "assistant", "content": [{ "type": "output_text", "text": "Here are three suggestions..." }] },
  { "type": "message", "role": "user", "content": "Tell me more about your second suggestion." }
]
```

Only the provider that produced a `compaction` item can read it. Send follow-up turns to the same OpenAI or Azure endpoint, for example with [provider routing](../../guides/routing/provider-selection.md).
