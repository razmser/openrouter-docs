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

# Provider Routing

> Manage provider routing configurations for a workspace. Configure provider order, traffic splits, and request override rules. Authenticate with a management key. Enterprise private beta feature.

## Overview

Manage provider routing configurations for a workspace. Configure provider order, traffic splits, and request override rules. Authenticate with a management key. Enterprise private beta feature.

### Available Operations

* [List](#list) - List provider routing configurations
* [Delete](#delete) - Delete a workspace provider routing configuration
* [Get](#get) - Get a workspace provider routing configuration
* [Update](#update) - Create or update a workspace provider routing configuration

## List

List saved routing configurations that your management key can access. Each configuration sets provider order, traffic splits, and request override rules for one workspace. Enterprise private beta feature. [Management key](https://openrouter.ai/docs/client-sdks/go/docs/guides/overview/auth/management-api-keys) required.

### Example Usage

```go theme={null}
package main

import(
	"context"
	"os"
	openrouter "github.com/OpenRouterTeam/go-sdk"
	"log"
)

func main() {
    ctx := context.Background()

    s := openrouter.New(
        openrouter.WithSecurity(os.Getenv("OPENROUTER_API_KEY")),
    )

    res, err := s.ProviderRouting.List(ctx)
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter | Type | Required | Description |
| - | - | - | - |
| `ctx` | [context.Context](https://pkg.go.dev/context#Context) | ✔️ | The context to use for the request. |
| `opts` | \[][operations.Option](https://openrouter.ai/docs/client-sdks/go/models/operations/option.mdx) | ➖ | The options for this request. |

### Response

**[\*components.ListProviderRoutingConfigsResponse](https://openrouter.ai/docs/client-sdks/go/models/components/listproviderroutingconfigsresponse.mdx), error**

### Errors

| Error Type | Status Code | Content Type |
| - | - | - |
| sdkerrors.UnauthorizedResponseError | 401 | application/json |
| sdkerrors.ForbiddenResponseError | 403 | application/json |
| sdkerrors.NotFoundResponseError | 404 | application/json |
| sdkerrors.InternalServerResponseError | 500 | application/json |
| sdkerrors.APIError | 4XX, 5XX | \*/\* |

## Delete

Delete the saved routing configuration for a workspace to restore default OpenRouter routing. Send updated\_at as a query parameter to enforce optimistic concurrency. On restricted (HIPAA) workspaces, DELETE works only for configurations without request\_overrides. If a restricted configuration contains request\_overrides, clear provider lists in the workspace dashboard instead. Enterprise private beta feature. [Management key](https://openrouter.ai/docs/client-sdks/go/docs/guides/overview/auth/management-api-keys) required.

### Example Usage

```go theme={null}
package main

import(
	"context"
	"os"
	openrouter "github.com/OpenRouterTeam/go-sdk"
	"log"
)

func main() {
    ctx := context.Background()

    s := openrouter.New(
        openrouter.WithSecurity(os.Getenv("OPENROUTER_API_KEY")),
    )

    res, err := s.ProviderRouting.Delete(ctx, "550e8400-e29b-41d4-a716-446655440000", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter | Type | Required | Description | Example |
| - | - | - | - | - |
| `ctx` | [context.Context](https://pkg.go.dev/context#Context) | ✔️ | The context to use for the request. | |
| `workspaceID` | `string` | ✔️ | Workspace ID (UUID) or workspace slug | 550e8400-e29b-41d4-a716-446655440000 |
| `updatedAt` | [\*time.Time](https://pkg.go.dev/time#Time) | ➖ | Optional concurrency timestamp from a prior read. When sent, the delete returns 409 Conflict if the stored configuration changed. | 2026-04-02T15:30:00.000Z |
| `opts` | \[][operations.Option](https://openrouter.ai/docs/client-sdks/go/models/operations/option.mdx) | ➖ | The options for this request. | |

### Response

**[\*components.DeleteProviderRoutingConfigResponse](https://openrouter.ai/docs/client-sdks/go/models/components/deleteproviderroutingconfigresponse.mdx), error**

### Errors

| Error Type | Status Code | Content Type |
| - | - | - |
| sdkerrors.BadRequestResponseError | 400 | application/json |
| sdkerrors.UnauthorizedResponseError | 401 | application/json |
| sdkerrors.ForbiddenResponseError | 403 | application/json |
| sdkerrors.NotFoundResponseError | 404 | application/json |
| sdkerrors.ConflictResponseError | 409 | application/json |
| sdkerrors.InternalServerResponseError | 500 | application/json |
| sdkerrors.APIError | 4XX, 5XX | \*/\* |

## Get

Get the saved routing configuration for a workspace. The response includes provider order, traffic splits, request override rules, and catalog warnings. Enterprise private beta feature. [Management key](https://openrouter.ai/docs/client-sdks/go/docs/guides/overview/auth/management-api-keys) required.

### Example Usage

```go theme={null}
package main

import(
	"context"
	"os"
	openrouter "github.com/OpenRouterTeam/go-sdk"
	"log"
)

func main() {
    ctx := context.Background()

    s := openrouter.New(
        openrouter.WithSecurity(os.Getenv("OPENROUTER_API_KEY")),
    )

    res, err := s.ProviderRouting.Get(ctx, "550e8400-e29b-41d4-a716-446655440000")
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter | Type | Required | Description | Example |
| - | - | - | - | - |
| `ctx` | [context.Context](https://pkg.go.dev/context#Context) | ✔️ | The context to use for the request. | |
| `workspaceID` | `string` | ✔️ | Workspace ID (UUID) or workspace slug | 550e8400-e29b-41d4-a716-446655440000 |
| `opts` | \[][operations.Option](https://openrouter.ai/docs/client-sdks/go/models/operations/option.mdx) | ➖ | The options for this request. | |

### Response

**[\*components.ProviderRoutingConfigResponse](https://openrouter.ai/docs/client-sdks/go/models/components/providerroutingconfigresponse.mdx), error**

### Errors

| Error Type | Status Code | Content Type |
| - | - | - |
| sdkerrors.BadRequestResponseError | 400 | application/json |
| sdkerrors.UnauthorizedResponseError | 401 | application/json |
| sdkerrors.ForbiddenResponseError | 403 | application/json |
| sdkerrors.NotFoundResponseError | 404 | application/json |
| sdkerrors.InternalServerResponseError | 500 | application/json |
| sdkerrors.APIError | 4XX, 5XX | \*/\* |

## Update

Create or partially update the routing configuration for a workspace. Omitted fields keep their current value, and null clears a section. At least one section (default, models, or request\_overrides) must remain, or the request returns 400. Use DELETE to delete the whole configuration where allowed. Send updated\_at from a prior read to enforce optimistic concurrency. Enterprise private beta feature. [Management key](https://openrouter.ai/docs/client-sdks/go/docs/guides/overview/auth/management-api-keys) required.

### Example Usage

```go theme={null}
package main

import(
	"context"
	"os"
	openrouter "github.com/OpenRouterTeam/go-sdk"
	"github.com/OpenRouterTeam/go-sdk/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := openrouter.New(
        openrouter.WithSecurity(os.Getenv("OPENROUTER_API_KEY")),
    )

    res, err := s.ProviderRouting.Update(ctx, "550e8400-e29b-41d4-a716-446655440000", components.UpdateProviderRoutingConfigRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter | Type | Required | Description | Example |
| - | - | - | - | - |
| `ctx` | [context.Context](https://pkg.go.dev/context#Context) | ✔️ | The context to use for the request. | |
| `workspaceID` | `string` | ✔️ | Workspace ID (UUID) or workspace slug | 550e8400-e29b-41d4-a716-446655440000 |
| `updateProviderRoutingConfigRequest` | [components.UpdateProviderRoutingConfigRequest](https://openrouter.ai/docs/client-sdks/go/models/components/updateproviderroutingconfigrequest.mdx) | ✔️ | N/A | |
| `opts` | \[][operations.Option](https://openrouter.ai/docs/client-sdks/go/models/operations/option.mdx) | ➖ | The options for this request. | |

### Response

**[\*components.ProviderRoutingConfigResponse](https://openrouter.ai/docs/client-sdks/go/models/components/providerroutingconfigresponse.mdx), error**

### Errors

| Error Type | Status Code | Content Type |
| - | - | - |
| sdkerrors.BadRequestResponseError | 400 | application/json |
| sdkerrors.UnauthorizedResponseError | 401 | application/json |
| sdkerrors.ForbiddenResponseError | 403 | application/json |
| sdkerrors.NotFoundResponseError | 404 | application/json |
| sdkerrors.ConflictResponseError | 409 | application/json |
| sdkerrors.InternalServerResponseError | 500 | application/json |
| sdkerrors.APIError | 4XX, 5XX | \*/\* |
