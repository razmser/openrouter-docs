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

# Tool Context

> Give callModel tools typed, persistent context with contextSchema, then provide, mutate, observe, and share it across turns.

The samples on this page use the setup below. For the `tool()` helper itself, see [Tools](tools.md). The Go tabs are fragments: `Tool`, `TurnContext`, and `callModel` stand for a tool loop that your application defines, as described in [Tool Execution](tool-execution.md). Functions such as `fetchWeather`, `fetchApiKey`, and `connect` stand in for your application's code.

Tools can declare a `contextSchema` to receive typed, persistent context data from the caller. Context is keyed by tool name and persists across turns.

```typescript title="TypeScript" theme={null}
import { OpenRouter, callModel, tool } from '@openrouter/agent';
import { z } from 'zod';

const openrouter = new OpenRouter({ apiKey: process.env.OPENROUTER_API_KEY });
```

```python title="Python" theme={null}
import os
from typing import Literal

from pydantic import BaseModel, Field
from openrouter_agent import OpenRouter, call_model, tool

client = OpenRouter(api_key=os.environ["OPENROUTER_API_KEY"])
```

## Declaring contextSchema

```typescript expandable lines theme={null}
const weatherTool = tool({
  name: 'get_weather',
  description: 'Get weather for a location',
  inputSchema: z.object({
    location: z.string(),
  }),
  outputSchema: z.object({
    temperature: z.number(),
  }),
  // Declare what context this tool needs
  contextSchema: z.object({
    apiKey: z.string(),
    units: z.enum(['celsius', 'fahrenheit']),
  }),
  execute: async (params, context) => {
    if (!context) throw new Error('get_weather needs its context');
    // Access this tool's own context via local
    const { apiKey, units } = context.local;

    const weather = await fetchWeather(
      params.location,
      apiKey,
      units,
    );
    return { temperature: weather.temp };
  },
});
```

```python title="Python" lines theme={null}
class WeatherInput(BaseModel):
    location: str


class WeatherOutput(BaseModel):
    temperature: float


# Declare what context this tool needs
class WeatherContext(BaseModel):
    api_key: str
    units: Literal["celsius", "fahrenheit"]


async def execute_weather(params, ctx):
    # Access this tool's own context via local
    local = ctx["local"]
    weather = await fetch_weather(params.location, local["api_key"], local["units"])
    return WeatherOutput(temperature=weather["temp"])


weather_tool = tool(
    name="get_weather",
    description="Get weather for a location",
    input_schema=WeatherInput,
    output_schema=WeatherOutput,
    context_schema=WeatherContext,
    execute=execute_weather,
)

```

```go title="Go" lines theme={null}
weatherTool := Tool{
	Name:        "get_weather",
	Description: "Get weather for a location",
	Parameters: map[string]any{
		"type":       "object",
		"properties": map[string]any{"location": map[string]any{"type": "string"}},
		"required":   []string{"location"},
	},
	// Declare what context this tool needs
	ContextSchema: map[string]any{
		"type": "object",
		"properties": map[string]any{
			"apiKey": map[string]any{"type": "string"},
			"units":  map[string]any{"type": "string", "enum": []string{"celsius", "fahrenheit"}},
		},
		"required": []string{"apiKey", "units"},
	},
	Execute: func(params map[string]any, context TurnContext) map[string]any {
		// Access this tool's own context via Local
		apiKey, _ := context.Local["apiKey"].(string)
		units, _ := context.Local["units"].(string)
		location, _ := params["location"].(string)

		weather := fetchWeather(location, apiKey, units)
		return map[string]any{"temperature": weather.Temp}
	},
}
```

## Providing Context in callModel

Pass context keyed by tool name. The `db_query` tool below runs one parameterized query for the signed-in customer. The query is fixed, so the model never writes SQL. Your app puts that customer's ID in context, so the model can't pick another customer. Make the connection string you pass it log in as a read-only database role:

```typescript lines theme={null}
const RECENT_ORDERS_SQL =
  'SELECT id, total, created_at FROM orders WHERE customer_id = $1 ORDER BY created_at DESC LIMIT 10';

// runQuery stands in for your database client: it sends the SQL text and its parameters separately
const dbTool = tool({
  name: 'db_query',
  description: "Look up the signed-in customer's 10 most recent orders",
  inputSchema: z.object({}),
  contextSchema: z.object({ connectionString: z.string(), customerId: z.string().min(1) }),
  execute: async (_params, context) => {
    if (!context) throw new Error('db_query called without context'); // contextSchema is checked before execute; this narrows the type
    const { connectionString, customerId } = context.local;
    return runQuery(connectionString, RECENT_ORDERS_SQL, [customerId]);
  },
});

const result = callModel(openrouter, {
  model: 'openai/gpt-5-nano',
  input: 'What is the weather in Tokyo, and what did I order recently?',
  tools: [weatherTool, dbTool] as const,

  // Static context — keyed by tool name. customerId comes from your app's `session`, never the prompt.
  context: {
    get_weather: { apiKey: 'sk-...', units: 'celsius' },
    db_query: { connectionString: 'postgres://...', customerId: session.customerId },
  },
});

console.log(await result.getText());
```

```python title="Python" lines theme={null}
class DbQueryInput(BaseModel):
    pass


class DbContext(BaseModel):
    connection_string: str
    customer_id: str = Field(min_length=1)


RECENT_ORDERS_SQL = (
    "SELECT id, total, created_at FROM orders "
    "WHERE customer_id = %s ORDER BY created_at DESC LIMIT 10"
)


# run_query stands in for your database client: it sends the SQL text and its parameters separately
async def execute_db_query(params, ctx):
    local = ctx["local"]
    return await run_query(local["connection_string"], RECENT_ORDERS_SQL, (local["customer_id"],))


db_tool = tool(
    name="db_query",
    description="Look up the signed-in customer's 10 most recent orders",
    input_schema=DbQueryInput,
    context_schema=DbContext,
    execute=execute_db_query,
)

result = call_model(
    client,
    {
        "model": "openai/gpt-5-nano",
        "input": "What is the weather in Tokyo, and what did I order recently?",
        "tools": [weather_tool, db_tool],
        # Static context — keyed by tool name. customer_id comes from your app's `session`, never the prompt.
        "context": {
            "get_weather": {"api_key": "sk-...", "units": "celsius"},
            "db_query": {"connection_string": "postgres://...", "customer_id": session.customer_id},
        },
    },
)
```

```go title="Go" lines theme={null}
const recentOrdersSQL = "SELECT id, total, created_at FROM orders WHERE customer_id = $1 ORDER BY created_at DESC LIMIT 10"

// runQuery stands in for your database client: it sends the SQL text and its parameters separately
dbTool := Tool{
	Name:        "db_query",
	Description: "Look up the signed-in customer's 10 most recent orders",
	Parameters:  map[string]any{"type": "object", "properties": map[string]any{}},
	ContextSchema: map[string]any{
		"type": "object",
		"properties": map[string]any{
			"connectionString": map[string]any{"type": "string"},
			"customerId":       map[string]any{"type": "string", "minLength": 1},
		},
		"required": []string{"connectionString", "customerId"},
	},
	Execute: func(params map[string]any, context TurnContext) map[string]any {
		connectionString, hasConnection := context.Local["connectionString"].(string)
		customerID, hasCustomer := context.Local["customerId"].(string)
		if !hasConnection || !hasCustomer || customerID == "" {
			return map[string]any{"error": "db_query needs connectionString and customerId in its context"}
		}
		return runQuery(connectionString, recentOrdersSQL, customerID)
	},
}

result := callModel(CallModelRequest{
	Model: "openai/gpt-5-nano",
	Input: "What is the weather in Tokyo, and what did I order recently?",
	Tools: []Tool{weatherTool, dbTool},

	// Static context — keyed by tool name. customerId comes from your app's `session`, never the prompt.
	Context: map[string]map[string]any{
		"get_weather": {"apiKey": "sk-...", "units": "celsius"},
		"db_query":    {"connectionString": "postgres://...", "customerId": session.CustomerID},
	},
})
```

## Dynamic Context

Use an async function for one-time initialization that needs to fetch data:

```typescript lines theme={null}
const result = callModel(openrouter, {
  model: 'openai/gpt-5-nano',
  input: 'What is the weather?',
  tools: [weatherTool] as const,

  // Resolved once at turn 0 to seed the store
  context: async () => ({
    get_weather: {
      apiKey: await fetchApiKey(),
      units: 'celsius',
    },
  }),
});
```

```python title="Python" lines theme={null}
async def load_context(turn_context):
    return {
        "get_weather": {
            "api_key": await fetch_api_key(),
            "units": "celsius",
        },
    }


result = call_model(
    client,
    {
        "model": "openai/gpt-5-nano",
        "input": "What is the weather?",
        "tools": [weather_tool],
        # Resolved once at turn 0 to seed the store
        "context": load_context,
    },
)
```

```go title="Go" lines theme={null}
result := callModel(CallModelRequest{
	Model: "openai/gpt-5-nano",
	Input: "What is the weather?",
	Tools: []Tool{weatherTool},

	// Resolved once at turn 0 to seed the store
	ContextFunc: func() map[string]map[string]any {
		return map[string]map[string]any{
			"get_weather": {
				"apiKey": fetchApiKey(),
				"units":  "celsius",
			},
		}
	},
})
```

> [!NOTE]
>
> `resolveContext` runs once at turn 0 to seed the context store. For per-turn mutations, use `setContext()` inside your tool's `execute` function.

## Mutating Context with setContext

Tools can update their own context using `setContext()`. Changes persist across turns via the shared store and are visible immediately. `context.local` is a live getter that always reads the latest values:

```typescript expandable lines theme={null}
const authTool = tool({
  name: 'auth',
  inputSchema: z.object({ action: z.string() }),
  contextSchema: z.object({
    token: z.string(),
    refreshCount: z.number(),
  }),
  execute: async (params, context) => {
    if (!context) throw new Error('auth needs its context');
    const { token } = context.local;

    if (isExpired(token)) {
      const newToken = await refreshToken(token);
      // Mutate own context — persists to next turn
      context.setContext({
        token: newToken,
        refreshCount:
          context.local.refreshCount + 1,
      });
    }

    return { success: true };
  },
});
```

```python title="Python" lines theme={null}
class AuthInput(BaseModel):
    action: str


class AuthContext(BaseModel):
    token: str
    refresh_count: int


async def execute_auth(params, ctx):
    token = ctx["local"]["token"]

    if is_expired(token):
        new_token = await refresh_token(token)
        # Mutate own context — persists to next turn
        ctx["set_context"]({
            "token": new_token,
            "refresh_count": ctx["local"]["refresh_count"] + 1,
        })

    return {"success": True}


auth_tool = tool(
    name="auth",
    input_schema=AuthInput,
    context_schema=AuthContext,
    execute=execute_auth,
)
```

```go title="Go" lines theme={null}
authTool := Tool{
	Name: "auth",
	Parameters: map[string]any{
		"type":       "object",
		"properties": map[string]any{"action": map[string]any{"type": "string"}},
		"required":   []string{"action"},
	},
	ContextSchema: map[string]any{
		"type": "object",
		"properties": map[string]any{
			"token":        map[string]any{"type": "string"},
			"refreshCount": map[string]any{"type": "number"},
		},
		"required": []string{"token", "refreshCount"},
	},
	Execute: func(params map[string]any, context TurnContext) map[string]any {
		token, _ := context.Local["token"].(string)

		if isExpired(token) {
			newToken := refreshToken(token)
			refreshCount, _ := context.Local["refreshCount"].(int)
			// Mutate own context — persists to next turn
			context.SetContext(map[string]any{
				"token":        newToken,
				"refreshCount": refreshCount + 1,
			})
		}

		return map[string]any{"success": true}
	},
}
```

## Observing Context Changes

Use `getContextUpdates()` on `ModelResult` to observe context mutations in real time:

```typescript lines theme={null}
const result = callModel(openrouter, {
  model: 'openai/gpt-5-nano',
  input: 'Authenticate and fetch data',
  tools: [authTool] as const,
  context: {
    auth: { token: 'initial', refreshCount: 0 },
  },
});

for await (const snapshot of result.getContextUpdates()) {
  console.log('Context changed:', snapshot);
  // { auth: { token: 'new-token', refreshCount: 1 } }
}
```

```python title="Python" lines theme={null}
import asyncio


async def main():
    result = call_model(
        client,
        {
            "model": "openai/gpt-5-nano",
            "input": "Authenticate and fetch data",
            "tools": [auth_tool],
            "context": {
                "auth": {"token": "initial", "refresh_count": 0},
            },
        },
    )

    async for snapshot in result.get_context_updates():
        print("Context changed:", snapshot)
        # {'auth': {'token': 'new-token', 'refresh_count': 1}}


asyncio.run(main())

```

```go title="Go" lines theme={null}
result := callModel(CallModelRequest{
	Model: "openai/gpt-5-nano",
	Input: "Authenticate and fetch data",
	Tools: []Tool{authTool},
	Context: map[string]map[string]any{
		"auth": {"token": "initial", "refreshCount": 0},
	},
})

for snapshot := range result.GetContextUpdates() {
	fmt.Println("Context changed:", snapshot)
	// map[auth:map[refreshCount:1 token:new-token]]
}
```

## Shared Context

Use `sharedSchema` on `tool()` and `sharedContextSchema` on `callModel` to share typed state across tools:

```typescript expandable lines theme={null}
const SharedContextSchema = z.object({
  _sessionId: z.string().optional(),
});

const execTool = tool({
  name: 'sandbox_exec',
  inputSchema: z.object({ command: z.string() }),
  sharedSchema: SharedContextSchema,
  execute: async (input, ctx) => {
    // Read shared state set by any tool
    const sid = ctx.shared._sessionId;
    const session = await connect(sid);
    // Write shared state for other tools
    ctx.setSharedContext({ _sessionId: session.id });
    return await session.exec(input.command);
  },
});

const result = callModel(openrouter, {
  model: 'openai/gpt-5-nano',
  input: 'Run a command',
  tools: [execTool] as const,
  sharedContextSchema: SharedContextSchema,
  context: {
    shared: { _sessionId: 'existing-session' },
    sandbox_exec: {},
  },
});
```

```python title="Python" lines theme={null}
class SharedContext(BaseModel):
    session_id: str | None = None


class ExecInput(BaseModel):
    command: str


async def execute_sandbox(params, ctx):
    # Read shared state set by any tool (validated against SharedContext)
    shared = SharedContext.model_validate(ctx["shared"] or {})
    session = await connect(shared.session_id)
    # Write shared state for other tools
    ctx["set_shared_context"]({"session_id": session.id})
    return await session.exec(params.command)


exec_tool = tool(
    name="sandbox_exec",
    description="Run a shell command in the sandbox",
    input_schema=ExecInput,
    execute=execute_sandbox,
)

result = call_model(
    client,
    {
        "model": "openai/gpt-5-nano",
        "input": "Use the sandbox_exec tool to run the command `echo hello`.",
        "tools": [exec_tool],
        "context": {
            "shared": {"session_id": "existing-session"},
            "sandbox_exec": {},
        },
    },
)

```

```go title="Go" lines theme={null}
sharedContextSchema := map[string]any{
	"type": "object",
	"properties": map[string]any{
		"_sessionId": map[string]any{"type": "string"},
	},
}

execTool := Tool{
	Name:        "sandbox_exec",
	Description: "Run a shell command in the sandbox session",
	Parameters: map[string]any{
		"type":       "object",
		"properties": map[string]any{"command": map[string]any{"type": "string"}},
		"required":   []string{"command"},
	},
	SharedSchema: sharedContextSchema,
	Execute: func(input map[string]any, ctx TurnContext) map[string]any {
		// Read shared state set by any tool
		sid, _ := ctx.Shared["_sessionId"].(string)
		session := connect(sid)
		// Write shared state for other tools
		ctx.SetSharedContext(map[string]any{"_sessionId": session.ID})
		command, _ := input["command"].(string)
		return session.Exec(command)
	},
}

result := callModel(CallModelRequest{
	Model:               "openai/gpt-5-nano",
	Input:               "Run the command `echo hello` in the sandbox",
	Tools:               []Tool{execTool},
	SharedContextSchema: sharedContextSchema,
	Context: map[string]map[string]any{
		"shared":       {"_sessionId": "existing-session"},
		"sandbox_exec": {},
	},
})
```

> [!NOTE]
>
> `context.local` is scoped to one tool. `context.shared` is visible to all tools and persists across turns. Pass the same `sharedSchema` to each tool for typed access, and `sharedContextSchema` to `callModel` for runtime validation.
