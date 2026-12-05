> ## Documentation Index
> Fetch the complete documentation index at: https://openrouter.ai/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Management API Keys

> Manage API keys, members, budgets, guardrails, and more programmatically

Management API keys let you manage your OpenRouter account programmatically. Use them to create and rotate API keys, manage members and workspaces, set budgets and guardrails, and configure settings like BYOK and observability.

## Creating a Management API Key

To use the management API, you first need to create a Management API key:

1. Go to the [Management API Keys page](https://openrouter.ai/settings/management-keys)
2. Click "Create New Key"
3. Enter a name and choose an expiration
4. Copy the key when it is shown. You will not be able to see it again

Management keys cannot be used to make API calls to OpenRouter's completion endpoints - they are exclusively for administrative operations.

A management key's [scope](#scope) and [permissions](#permissions) are fixed when it is created. To change either, create a new key and delete the old one.

### Expiration

We recommend setting an expiration date on every management key. A leaked management key could create, edit and delete the API keys in your account other than those provisioned by a Connect client, and one with no expiration stays valid until you delete it.

* The expiration is fixed when the key is created and cannot be changed afterwards. To extend access, create a new key and delete the old one.
* Once a key's expiration passes, every request that uses it fails with `401 Unauthorized` and the message `API key expired`. Expired keys still appear on the [Management API Keys page](https://openrouter.ai/settings/management-keys) until you delete them.

> [!WARNING]
>
> Automations that call the management API with an expiring management key must be given a new key before the old one expires, or they will start receiving `401 API key expired` responses. Schedule rotation ahead of the expiration date shown next to the key.

## Scope

A management key is scoped either to the whole organization or to one workspace.

### Organization-scoped keys

Organization-scoped keys cover administrative actions across all of the account's workspaces. For organizations, only **Organization Admins** can create them, on the [Management API Keys page](https://openrouter.ai/settings/management-keys).

### Workspace-scoped keys

Workspace-scoped keys act only on their own workspace. To create one:

1. Open the workspace, go to **Keys** and select the **Management keys** tab. **Workspace Admins** of that workspace can create keys here; Organization Admins can create them in any workspace.
2. Click "New management key". The dialog shows which workspace the key is scoped to.
3. Enter a name, choose an expiration and an access level.
4. Copy the key when it is shown.

A Workspace Admin can create, list and delete management keys for their own workspace only. They cannot create organization-scoped keys or keys for another workspace.

A workspace-scoped key can call only the routes below, and only for its own workspace. When a route takes an optional `workspace_id`, it defaults to the key's own workspace. Naming another workspace, or a resource that belongs to one, is refused.

| Area | Routes | Notes |
| - | - | - |
| API keys | `GET`, `POST /api/v1/keys` `GET`, `PATCH`, `DELETE /api/v1/keys/{hash}` | Only the workspace's keys. A `creator_user_id`, when set, must be a member of the workspace. |
| Workspace | `GET`, `PATCH /api/v1/workspaces/{id}` `GET /api/v1/workspaces/{id}/members` `POST /api/v1/workspaces/{id}/members/add` `POST /api/v1/workspaces/{id}/members/remove` | |
| Budgets | `GET /api/v1/workspaces/{workspace_ref}/budgets` `GET /api/v1/workspaces/{workspace_ref}/budgets/{interval}` | Read only. Setting or deleting a workspace budget (`PUT`, `DELETE`) needs an organization-scoped key, matching the dashboard, where only Organization Admins can edit workspace budgets. |
| Guardrails | `GET`, `POST /api/v1/guardrails` `GET`, `PATCH`, `DELETE /api/v1/guardrails/{id}` `GET /api/v1/guardrails/assignments/keys` `GET /api/v1/guardrails/assignments/members` `GET`, `POST /api/v1/guardrails/{id}/assignments/keys` `POST /api/v1/guardrails/{id}/assignments/keys/remove` `GET /api/v1/guardrails/{id}/assignments/members` | Assigning or unassigning organization members needs an organization-scoped key. A key-assignment batch that names a key outside the workspace is rejected before anything changes. |
| Guardrail policies | `GET`, `POST /api/v1/guardrails/policies/{type}` `GET`, `PUT`, `DELETE /api/v1/guardrails/policies/{type}/{id}` `GET`, `PUT /api/v1/guardrails/policies/assignments/api-keys/{hash}` `GET`, `PUT /api/v1/guardrails/policies/assignments/members/{member_id}` | `{type}` is `budget`, `moderation` or `model-availability`. Account policies (`/api/v1/guardrails/policies/account`) need an organization-scoped key. |
| BYOK | `GET`, `POST /api/v1/byok` `GET`, `PATCH`, `DELETE /api/v1/byok/{id}` | `allowed_api_key_hashes` can name only keys in the workspace. |
| Observability | `GET`, `POST /api/v1/observability/destinations` `GET`, `PATCH`, `DELETE /api/v1/observability/destinations/{id}` | `api_key_hashes` can name only keys in the destination's workspace. |
| Analytics | `GET /api/v1/analytics/meta` `POST /api/v1/analytics/query` | Available to workspace keys with a read-only or read/write base. A Custom key cannot gain Analytics through its Activity grant. Workspace results exclude legacy rows with no workspace; possible-cache metrics such as `possible_cached_tokens` return `400`. |
| Activity | `GET /api/v1/activity` | The key needs `activity:view_all` on its workspace. `api_key_hash` and `user_id` match only keys and members of the workspace. Results exclude legacy rows with no workspace, including for the default workspace. |
| Presets | `POST /api/v1/presets/{slug}/chat/completions` `POST /api/v1/presets/{slug}/messages` `POST /api/v1/presets/{slug}/responses` `DELETE /api/v1/presets/{slug}` `POST /api/v1/presets/{slug}/restore` | Creates, archives and restores presets in the workspace. |
| Skills | `GET`, `POST /api/v1/skills` `GET`, `PATCH`, `DELETE /api/v1/skills/{id}` `GET /api/v1/skills/{id}/{bundle,file,skill,usage,versions}` `POST /api/v1/skills/{id}/{files,usage}` `GET /api/v1/skills/{id}/versions/{version}` `GET /api/v1/skills/{id}/versions/{version}/{bundle,file,skill}` `GET /api/v1/skills/{id}/versions/{from}/diff/{to}` `POST /api/v1/skills/{id}/versions/{version}/{files,usage}` | Lists, reads (including files, bundles, versions, and diffs), creates, updates, deletes, and records usage for skills in the workspace. |

Every other route in [Routes That Require a Management Key](#routes-that-require-a-management-key) needs an organization-scoped key and returns `403 Forbidden` to a workspace-scoped key. This includes listing, creating and deleting workspaces, setting and deleting workspace budgets, credits, organization settings and members, SCIM, private endpoints and providers, external users and datasets.

### Workspace members

* **Programmatic Management:** Endpoints for managing workspace members (`POST /api/v1/workspaces/{id}/members/add`), keys, and budgets require a Management API key. Members added via the API automatically inherit their organization role (Organization Admins become Workspace Admins; Organization Viewers on Enterprise become Workspace Viewers; Organization Members become Workspace Members).
* **Dashboard UI:** Within the OpenRouter dashboard, **Workspace Admins** can add members with their inherited organization role on the workspace Members page without requiring a Management API key. Editing an existing member's workspace role (including promoting to **Workspace Admin** or downgrading to **Workspace Member**) requires an Enterprise plan, as does assigning viewer roles. See [Roles and Permissions](roles-and-permissions.md) for details on human roles.

## Permissions

Organizations choose a management key's access level when creating it, under **Access level**:

* **Read/write** keys can call every management route their scope allows.
* **Read only** keys can call every read (`GET`, and read-only queries such as `POST /api/v1/analytics/query`) that a read/write key of the same scope can call, and nothing else. Any request that would create, change or delete something returns `403 Forbidden`. One exception: `GET /api/v1/guardrails/policies/assignments/members/{member_id}` and `GET /api/v1/guardrails/policies/assignments/api-keys/{hash}` need a read/write key, because reading an assignment creates it if it doesn't exist yet.
* **Custom** keys use `access_level: "custom"` and grant only the actions listed in `extra_permissions`. At least one action is required; unselected resources grant nothing. On the alpha site, eligible organization and workspace admins can grant access per resource. The picker shows only resources with a grant available in the selected scope. **Read & Write** includes only the supported actions for that resource, not full management access. Switching from organization scope to a workspace downgrades write-only-on-org grants (such as **Budgets → Read & Write**) to **Read Only** when a workspace read grant exists, removes organization-only grants, and lists what changed.

| Custom resource | Read Only | Additional actions with Read & Write |
| - | - | - |
| Billing | Read account credit balance and current key metadata (`GET /api/v1/credits`, `GET /api/v1/key`) with an account-level key. Poll credit purchase status (`GET /api/v1/credits/purchases/{id}`) with a dedicated account-level Custom key that has only Billing permissions and no other resource grants. | When machine payments are enabled, purchase credits (`POST /api/v1/credits/purchases`) with a dedicated account-level Custom key (personal or organization-scoped, not workspace-scoped) that has only Billing → Read & Write and no other resource grants. Full Read/write keys cannot purchase credits. |
| Broadcast destinations (Observability) | List and read observability/broadcast destinations in scope. | Create, update, and delete observability/broadcast destinations in scope. |
| BYOK provider keys | List and read BYOK provider key configurations in scope. | Create, update, and delete BYOK provider keys in scope. |
| API keys | List and read API keys in scope. | Create, update, and delete API keys in scope. Creating a key with `creator_user_id` or `external` requires a full Read/write key. |
| Budgets | Read workspace budgets in scope. | Set and delete workspace budgets with an organization-scoped key. |
| Guardrails | List and read guardrails, guardrail policies, and assignments in scope. The individual member and API-key policy-assignment `GET` endpoints require **Guardrails → Read & Write** because reading an assignment creates it if it doesn't exist yet. | Create, update, and delete guardrails, guardrail policies, key assignments, and workspace member policy assignments in scope. Legacy member assignments, account policies, and capacity (rate-limit) policies require an organization-scoped key. |
| Presets | List and read presets in scope. | Create, update, archive, and restore presets in scope. |
| Workspaces | Read workspace metadata in scope. An organization key can also list workspaces. This grant does not give access to API key identifiers, protected settings, budget limits, or usage. | Update a workspace's name, slug (except the default workspace), and description in scope; an organization key can also create and delete non-default workspaces. Updating workspace settings requires a full Read/write key in scope; deleting the default workspace requires a full organization Read/write key. |
| Workspace members | List explicit members of a non-default workspace in scope. | Add and remove members in a non-default workspace in scope. Adding inherits the member's organization role; changing workspace roles is not included. |
| Skills | Read skills in scope. | Create, update, delete, and record usage for skills in scope. |
| Activity | Read activity in scope. Filtering by API key hash also needs API key read access. Filtering by user ID requires access to the applicable member directory; a workspace-member grant does not expose the organization directory. | None. |
| Analytics | Read analytics metadata and run analytics queries with an organization-scoped key. Grouping or filtering by key ID or tag also needs API key read access; grouping or filtering by user also needs **Organization members → Read Only**. | None. |
| Datasets | Read benchmarks, rankings, and dataset endpoints with an organization-scoped key. | None. |
| External users | List and read external users with an organization-scoped key. | Create, update, and delete external users with an organization-scoped key. |
| Generations | Read generation metadata (`GET /api/v1/generation`) and poll or download organization video jobs (`GET /api/v1/videos/*`) with an organization-scoped key. Generation content (`GET /api/v1/generation/content`) also requires a key with a recorded creator; organization keys issued without a creator return `403`. | Submit generation feedback with an organization-scoped key. |
| Models | Read the personalized model and endpoint catalog, parameter metadata, and tool metadata with an organization-scoped key. Listing the workspace’s presets also requires **Presets → Read Only**. Public catalog data remains public. | None; metadata access does not run a model or tool. |
| Organization members | List organization members (and filter activity/analytics by organization member) with an organization-scoped key. | None. |
| Organization settings | Read organization settings with an organization-scoped key. | Update organization settings with an organization-scoped key. |
| Private endpoints | List and read private endpoints with an organization-scoped key. | Create drafts, update, delete, activate already-validated drafts, enable, and disable private endpoints with an organization-scoped key. Updating live retention declarations does not require revalidation and can affect zero-data-retention eligibility. Validating drafts and creating with `activate` also require **BYOK provider keys → Read & Write**. |
| Private providers | List and read private providers with an organization-scoped key. | Create, update, and delete private providers with an organization-scoped key. |
| SCIM | List SCIM groups, list and read SCIM group mappings and SCIM organization role mappings, and read SCIM sync job status with an organization-scoped key. | Create, update, and delete SCIM group mappings (including workspace `admin` mappings and `keep_members=true`), create and delete SCIM organization role mappings (`admin` or `member`), and start SCIM directory syncs with an organization-scoped key. |

Use read-only keys for monitoring, reporting and auditing: listing API keys and their usage, reading activity and analytics, checking guardrails, budgets and BYOK credentials, and listing workspaces and their members.

```bash title="cURL" theme={null}
# Works with a read-only key
curl https://openrouter.ai/api/v1/keys \
  -H "Authorization: Bearer $READ_ONLY_MANAGEMENT_KEY"

# Returns 403 Forbidden with a read-only key
curl -X POST https://openrouter.ai/api/v1/keys \
  -H "Authorization: Bearer $READ_ONLY_MANAGEMENT_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "New key"}'
```

## Errors

| Status | Message | Meaning |
| - | - | - |
| `401` | `Invalid management key` | The key or its account was deleted, or it is missing or not a management key. Some routes return `Missing Authentication header` when no key is sent, or `Invalid API key` when the key doesn't exist or was deleted. |
| `401` | `API key expired` | The key's expiration has passed. |
| `403` | `Management key does not have permission for this request` | A read-only key made a write, or the key's scope does not include this resource. |
| `403` | `Management key is scoped to a workspace; this request requires an organization-scoped management key` | A workspace-scoped key called an organization-level route. |
| `403` | `Management key is scoped to a different workspace` | A workspace-scoped key named another workspace in its organization. |

## Use Cases

Common scenarios for programmatic key management include:

* **SaaS Applications**: Automatically create unique API keys for each customer instance
* **Key Rotation**: Regularly rotate API keys for security compliance
* **Usage Monitoring**: Track key usage and automatically disable keys that exceed limits (with optional daily/weekly/monthly limit resets)

## Example Usage

All key management endpoints are under `/api/v1/keys` and require a Management API key in the Authorization header.

`include_byok_in_limit` controls whether external BYOK inference cost counts toward a key's spending limit. On create it defaults to `false`. On update, omitting it keeps the value already stored on the key, so renaming a key that has it set to `true` leaves BYOK inside the limit; pass `false` explicitly to take it back out.

```typescript title="TypeScript SDK" expandable lines theme={null}
import { OpenRouter } from '@openrouter/sdk';

const openRouter = new OpenRouter({
  apiKey: 'your-management-key', // Use your Management API key
});

// List the most recent 100 API keys
const keys = await openRouter.apiKeys.list();

// You can paginate using the offset parameter
const keysPage2 = await openRouter.apiKeys.list({ offset: 100 });

// Create a new API key
const newKey = await openRouter.apiKeys.create({
  name: 'Customer Instance Key',
  limit: 1000, // Optional credit limit
});

// Get a specific key
const keyHash = '<YOUR_KEY_HASH>';
const key = await openRouter.apiKeys.get(keyHash);

// Update a key
const updatedKey = await openRouter.apiKeys.update(keyHash, {
  name: 'Updated Key Name',
  disabled: true, // Optional: Disable the key
  includeByokInLimit: false, // Optional: control BYOK usage in limit
  limitReset: 'daily', // Optional: reset limit every day at midnight UTC
});

// Delete a key
await openRouter.apiKeys.delete(keyHash);
```

```python title="Python" expandable lines theme={null}
import requests

MANAGEMENT_API_KEY = "your-management-key"
BASE_URL = "https://openrouter.ai/api/v1/keys"

# List the most recent 100 API keys
response = requests.get(
    BASE_URL,
    headers={
        "Authorization": f"Bearer {MANAGEMENT_API_KEY}",
        "Content-Type": "application/json"
    }
)

# You can paginate using the offset parameter
response = requests.get(
    f"{BASE_URL}?offset=100",
    headers={
        "Authorization": f"Bearer {MANAGEMENT_API_KEY}",
        "Content-Type": "application/json"
    }
)

# Create a new API key
response = requests.post(
    f"{BASE_URL}/",
    headers={
        "Authorization": f"Bearer {MANAGEMENT_API_KEY}",
        "Content-Type": "application/json"
    },
    json={
        "name": "Customer Instance Key",
        "limit": 1000  # Optional credit limit
    }
)

# Get a specific key
key_hash = "<YOUR_KEY_HASH>"
response = requests.get(
    f"{BASE_URL}/{key_hash}",
    headers={
        "Authorization": f"Bearer {MANAGEMENT_API_KEY}",
        "Content-Type": "application/json"
    }
)

# Update a key
response = requests.patch(
    f"{BASE_URL}/{key_hash}",
    headers={
        "Authorization": f"Bearer {MANAGEMENT_API_KEY}",
        "Content-Type": "application/json"
    },
    json={
        "name": "Updated Key Name",
        "disabled": True,  # Optional: Disable the key
        "include_byok_in_limit": False,  # Optional: control BYOK usage in limit
        "limit_reset": "daily"  # Optional: reset limit every day at midnight UTC
    }
)

# Delete a key
response = requests.delete(
    f"{BASE_URL}/{key_hash}",
    headers={
        "Authorization": f"Bearer {MANAGEMENT_API_KEY}",
        "Content-Type": "application/json"
    }
)
```

```typescript title="TypeScript (fetch)" expandable lines theme={null}
const MANAGEMENT_API_KEY = 'your-management-key';
const BASE_URL = 'https://openrouter.ai/api/v1/keys';

// List the most recent 100 API keys
const listKeys = await fetch(BASE_URL, {
  headers: {
    Authorization: `Bearer ${MANAGEMENT_API_KEY}`,
    'Content-Type': 'application/json',
  },
});

// You can paginate using the `offset` query parameter
const listKeys = await fetch(`${BASE_URL}?offset=100`, {
  headers: {
    Authorization: `Bearer ${MANAGEMENT_API_KEY}`,
    'Content-Type': 'application/json',
  },
});

// Create a new API key
const createKey = await fetch(`${BASE_URL}`, {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${MANAGEMENT_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    name: 'Customer Instance Key',
    limit: 1000, // Optional credit limit
  }),
});

// Get a specific key
const keyHash = '<YOUR_KEY_HASH>';
const getKey = await fetch(`${BASE_URL}/${keyHash}`, {
  headers: {
    Authorization: `Bearer ${MANAGEMENT_API_KEY}`,
    'Content-Type': 'application/json',
  },
});

// Update a key
const updateKey = await fetch(`${BASE_URL}/${keyHash}`, {
  method: 'PATCH',
  headers: {
    Authorization: `Bearer ${MANAGEMENT_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    name: 'Updated Key Name',
    disabled: true, // Optional: Disable the key
    include_byok_in_limit: false, // Optional: control BYOK usage in limit
    limit_reset: 'daily', // Optional: reset limit every day at midnight UTC
  }),
});

// Delete a key
const deleteKey = await fetch(`${BASE_URL}/${keyHash}`, {
  method: 'DELETE',
  headers: {
    Authorization: `Bearer ${MANAGEMENT_API_KEY}`,
    'Content-Type': 'application/json',
  },
});
```

## Response Format

API responses return JSON objects containing key information:

```json expandable lines theme={null}
{
  "data": [
    {
      "created_at": "2025-02-19T20:52:27.363244+00:00",
      "updated_at": "2025-02-19T21:24:11.708154+00:00",
      "hash": "<YOUR_KEY_HASH>",
      "label": "sk-or-v1-abc...123",
      "name": "Customer Key",
      "disabled": false,
      "limit": 10,
      "limit_remaining": 10,
      "limit_reset": null,
      "include_byok_in_limit": false,
      "usage": 0,
      "usage_daily": 0,
      "usage_weekly": 0,
      "usage_monthly": 0,
      "byok_usage": 0,
      "byok_usage_daily": 0,
      "byok_usage_weekly": 0,
      "byok_usage_monthly": 0
    }
  ]
}
```

When creating a new key, the response will include the key string itself. Read more in the [API reference](../../../api/api-reference/api-keys/create-a-new-api-key.md).

## Organization Settings

A management key created in an organization can also read and update that organization's settings at `/api/v1/organization/settings`. The organization is the one the key belongs to; it cannot be chosen per request.

Currently exposed setting:

* `is_filtered_model_catalog_enabled` (default `false`): the same switch as **Settings → Privacy → "Filter the model catalog for API keys"**. When enabled, `GET /api/v1/models` called with one of the organization's API keys returns only the models that key can use (the `/api/v1/models/user` catalog), and the signed-in dashboard shows the same list. Requests without a key still receive the public catalog. Which models remain visible is decided by the active workspace's guardrails and provider preferences; enabling the switch does not change those.

```bash title="cURL" expandable lines theme={null}
# Read the current settings
curl https://openrouter.ai/api/v1/organization/settings \
  -H "Authorization: Bearer $MANAGEMENT_API_KEY"

# Enable the filtered model catalog
curl -X PATCH https://openrouter.ai/api/v1/organization/settings \
  -H "Authorization: Bearer $MANAGEMENT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"is_filtered_model_catalog_enabled": true}'
```

Both calls return the persisted settings:

```json theme={null}
{
  "data": {
    "id": "org_2dHFtVWx2n56w6HkM0000000000",
    "is_filtered_model_catalog_enabled": true
  }
}
```

Management keys created in a personal account receive `404 Not Found` from these routes.

## Routes That Require a Management Key

The following documented routes reject regular API keys and must be called with a Management API key.

### Analytics

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/activity` | [Get user activity grouped by endpoint](../../../api/api-reference/analytics/get-user-activity-grouped-by-endpoint.md) |
| `GET` | `/api/v1/analytics/meta` | [Get available analytics metrics and dimensions](../../../api/api-reference/analytics/get-available-analytics-metrics-and-dimensions.md) |
| `POST` | `/api/v1/analytics/query` | [Query analytics data](../../../api/api-reference/analytics/query-analytics-data.md) |

### API Keys

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/keys` | [List API keys](../../../api/api-reference/api-keys/list-api-keys.md) |
| `POST` | `/api/v1/keys` | [Create a new API key](../../../api/api-reference/api-keys/create-a-new-api-key.md) |
| `GET` | `/api/v1/keys/{hash}` | [Get a single API key](../../../api/api-reference/api-keys/get-a-single-api-key.md) |
| `DELETE` | `/api/v1/keys/{hash}` | [Delete an API key](../../../api/api-reference/api-keys/delete-an-api-key.md) |
| `PATCH` | `/api/v1/keys/{hash}` | [Update an API key](../../../api/api-reference/api-keys/update-an-api-key.md) |

### BYOK

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/byok` | [List BYOK provider credentials](../../../api/api-reference/byok/list-byok-provider-credentials.md) |
| `POST` | `/api/v1/byok` | [Create a BYOK provider credential](../../../api/api-reference/byok/create-a-byok-provider-credential.md) |
| `GET` | `/api/v1/byok/{id}` | [Get a BYOK provider credential](../../../api/api-reference/byok/get-a-byok-provider-credential.md) |
| `DELETE` | `/api/v1/byok/{id}` | [Delete a BYOK provider credential](../../../api/api-reference/byok/delete-a-byok-provider-credential.md) |
| `PATCH` | `/api/v1/byok/{id}` | [Update a BYOK provider credential](../../../api/api-reference/byok/update-a-byok-provider-credential.md) |

### Credits

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/credits` | [Get remaining credits](../../../api/api-reference/credits/get-remaining-credits.md) |

### External Users

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/external-users` | [List registered external users](../../../api/api-reference/external-users/list-registered-external-users.md) |
| `POST` | `/api/v1/external-users` | [Register an external user](../../../api/api-reference/external-users/register-an-external-user.md) |
| `GET` | `/api/v1/external-users/{user}` | [Get a registered external user](../../../api/api-reference/external-users/get-a-registered-external-user.md) |
| `DELETE` | `/api/v1/external-users/{user}` | [Deactivate a registered external user](../../../api/api-reference/external-users/deactivate-a-registered-external-user.md) |
| `PATCH` | `/api/v1/external-users/{user}` | [Update a registered external user](../../../api/api-reference/external-users/update-a-registered-external-user.md) |

### Generations

| Method | Route | Reference |
| - | - | - |
| `POST` | `/api/v1/generation/feedback` | [Submit feedback for a generation](../../../api/api-reference/generations/submit-feedback-for-a-generation.md) |

### Guardrail Policies

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/guardrails/policies/account` | [List workspace-wide policies](../../../api/api-reference/guardrail-policies/list-workspace-wide-policies.md) |
| `POST` | `/api/v1/guardrails/policies/account` | [Create a workspace-wide policy](../../../api/api-reference/guardrail-policies/create-a-workspace-wide-policy.md) |
| `PUT` | `/api/v1/guardrails/policies/account/{id}` | [Update a workspace-wide policy](../../../api/api-reference/guardrail-policies/update-a-workspace-wide-policy.md) |
| `DELETE` | `/api/v1/guardrails/policies/account/{id}` | [Delete a workspace-wide policy](../../../api/api-reference/guardrail-policies/delete-a-workspace-wide-policy.md) |
| `GET` | `/api/v1/guardrails/policies/assignments/api-keys/{hash}` | [Get an API key policy assignment](../../../api/api-reference/guardrail-policies/get-an-api-key-policy-assignment.md) |
| `PUT` | `/api/v1/guardrails/policies/assignments/api-keys/{hash}` | [Change an API key policy assignment](../../../api/api-reference/guardrail-policies/change-an-api-key-policy-assignment.md) |
| `GET` | `/api/v1/guardrails/policies/assignments/members/{member_id}` | [Get a member policy assignment](../../../api/api-reference/guardrail-policies/get-a-member-policy-assignment.md) |
| `PUT` | `/api/v1/guardrails/policies/assignments/members/{member_id}` | [Change a member policy assignment](../../../api/api-reference/guardrail-policies/change-a-member-policy-assignment.md) |
| `GET` | `/api/v1/guardrails/policies/assignments/scim-groups` | [List SCIM group policy assignments](../../../api/api-reference/guardrail-policies/list-scim-group-policy-assignments.md) |
| `GET` | `/api/v1/guardrails/policies/assignments/scim-groups/{mapping_id}` | [Get a SCIM group policy assignment](../../../api/api-reference/guardrail-policies/get-a-scim-group-policy-assignment.md) |
| `PATCH` | `/api/v1/guardrails/policies/assignments/scim-groups/{mapping_id}` | [Update a SCIM group policy assignment](../../../api/api-reference/guardrail-policies/update-a-scim-group-policy-assignment.md) |
| `GET` | `/api/v1/guardrails/policies/assignments/scim-groups/{mapping_id}/opt-outs` | [List opt-outs from a SCIM group policy assignment](../../../api/api-reference/guardrail-policies/list-opt-outs-from-a-scim-group-policy-assignment.md) |
| `DELETE` | `/api/v1/guardrails/policies/assignments/scim-groups/{mapping_id}/opt-outs` | [Restore a member to a SCIM group policy](../../../api/api-reference/guardrail-policies/restore-a-member-to-a-scim-group-policy.md) |
| `GET` | `/api/v1/guardrails/policies/budget` | [List budget policies](../../../api/api-reference/guardrail-policies/list-budget-policies.md) |
| `POST` | `/api/v1/guardrails/policies/budget` | [Create a budget policy](../../../api/api-reference/guardrail-policies/create-a-budget-policy.md) |
| `GET` | `/api/v1/guardrails/policies/budget/{id}` | [Get a budget policy](../../../api/api-reference/guardrail-policies/get-a-budget-policy.md) |
| `PUT` | `/api/v1/guardrails/policies/budget/{id}` | [Update a budget policy](../../../api/api-reference/guardrail-policies/update-a-budget-policy.md) |
| `DELETE` | `/api/v1/guardrails/policies/budget/{id}` | [Delete a budget policy](../../../api/api-reference/guardrail-policies/delete-a-budget-policy.md) |
| `GET` | `/api/v1/guardrails/policies/capacity` | [List capacity policies](../../../api/api-reference/guardrail-policies/list-capacity-policies.md) |
| `POST` | `/api/v1/guardrails/policies/capacity` | [Create a capacity policy](../../../api/api-reference/guardrail-policies/create-a-capacity-policy.md) |
| `GET` | `/api/v1/guardrails/policies/capacity/{id}` | [Get a capacity policy](../../../api/api-reference/guardrail-policies/get-a-capacity-policy.md) |
| `PUT` | `/api/v1/guardrails/policies/capacity/{id}` | [Update a capacity policy](../../../api/api-reference/guardrail-policies/update-a-capacity-policy.md) |
| `DELETE` | `/api/v1/guardrails/policies/capacity/{id}` | [Delete a capacity policy](../../../api/api-reference/guardrail-policies/delete-a-capacity-policy.md) |
| `GET` | `/api/v1/guardrails/policies/model-availability` | [List model availability policies](../../../api/api-reference/guardrail-policies/list-model-availability-policies.md) |
| `POST` | `/api/v1/guardrails/policies/model-availability` | [Create a model availability policy](../../../api/api-reference/guardrail-policies/create-a-model-availability-policy.md) |
| `GET` | `/api/v1/guardrails/policies/model-availability/{id}` | [Get a model availability policy](../../../api/api-reference/guardrail-policies/get-a-model-availability-policy.md) |
| `PUT` | `/api/v1/guardrails/policies/model-availability/{id}` | [Update a model availability policy](../../../api/api-reference/guardrail-policies/update-a-model-availability-policy.md) |
| `DELETE` | `/api/v1/guardrails/policies/model-availability/{id}` | [Delete a model availability policy](../../../api/api-reference/guardrail-policies/delete-a-model-availability-policy.md) |
| `GET` | `/api/v1/guardrails/policies/moderation` | [List moderation policies](../../../api/api-reference/guardrail-policies/list-moderation-policies.md) |
| `POST` | `/api/v1/guardrails/policies/moderation` | [Create a moderation policy](../../../api/api-reference/guardrail-policies/create-a-moderation-policy.md) |
| `GET` | `/api/v1/guardrails/policies/moderation/{id}` | [Get a moderation policy](../../../api/api-reference/guardrail-policies/get-a-moderation-policy.md) |
| `PUT` | `/api/v1/guardrails/policies/moderation/{id}` | [Update a moderation policy](../../../api/api-reference/guardrail-policies/update-a-moderation-policy.md) |
| `DELETE` | `/api/v1/guardrails/policies/moderation/{id}` | [Delete a moderation policy](../../../api/api-reference/guardrail-policies/delete-a-moderation-policy.md) |

### Guardrails

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/guardrails` | [List guardrails](../../../api/api-reference/guardrails/list-guardrails.md) |
| `POST` | `/api/v1/guardrails` | [Create a guardrail](../../../api/api-reference/guardrails/create-a-guardrail.md) |
| `GET` | `/api/v1/guardrails/{id}` | [Get a guardrail](../../../api/api-reference/guardrails/get-a-guardrail.md) |
| `DELETE` | `/api/v1/guardrails/{id}` | [Delete a guardrail](../../../api/api-reference/guardrails/delete-a-guardrail.md) |
| `PATCH` | `/api/v1/guardrails/{id}` | [Update a guardrail](../../../api/api-reference/guardrails/update-a-guardrail.md) |
| `GET` | `/api/v1/guardrails/{id}/assignments/keys` | [List key assignments for a guardrail](../../../api/api-reference/guardrails/list-key-assignments-for-a-guardrail.md) |
| `POST` | `/api/v1/guardrails/{id}/assignments/keys` | [Bulk assign keys to a guardrail](../../../api/api-reference/guardrails/bulk-assign-keys-to-a-guardrail.md) |
| `POST` | `/api/v1/guardrails/{id}/assignments/keys/remove` | [Bulk unassign keys from a guardrail](../../../api/api-reference/guardrails/bulk-unassign-keys-from-a-guardrail.md) |
| `GET` | `/api/v1/guardrails/{id}/assignments/members` | [List member assignments for a guardrail](../../../api/api-reference/guardrails/list-member-assignments-for-a-guardrail.md) |
| `POST` | `/api/v1/guardrails/{id}/assignments/members` | [Bulk assign members to a guardrail](../../../api/api-reference/guardrails/bulk-assign-members-to-a-guardrail.md) |
| `POST` | `/api/v1/guardrails/{id}/assignments/members/remove` | [Bulk unassign members from a guardrail](../../../api/api-reference/guardrails/bulk-unassign-members-from-a-guardrail.md) |
| `GET` | `/api/v1/guardrails/assignments/keys` | [List all key assignments](../../../api/api-reference/guardrails/list-all-key-assignments.md) |
| `GET` | `/api/v1/guardrails/assignments/members` | [List all member assignments](../../../api/api-reference/guardrails/list-all-member-assignments.md) |

### Observability

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/observability/destinations` | [List observability destinations](../../../api/api-reference/observability/list-observability-destinations.md) |
| `POST` | `/api/v1/observability/destinations` | [Create an observability destination](../../../api/api-reference/observability/create-an-observability-destination.md) |
| `GET` | `/api/v1/observability/destinations/{id}` | [Get an observability destination](../../../api/api-reference/observability/get-an-observability-destination.md) |
| `DELETE` | `/api/v1/observability/destinations/{id}` | [Delete an observability destination](../../../api/api-reference/observability/delete-an-observability-destination.md) |
| `PATCH` | `/api/v1/observability/destinations/{id}` | [Update an observability destination](../../../api/api-reference/observability/update-an-observability-destination.md) |

### Organization

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/organization/members` | [List organization members](../../../api/api-reference/organization/list-organization-members.md) |
| `GET` | `/api/v1/organization/settings` | [Get organization settings](../../../api/api-reference/organization/get-organization-settings.md) |
| `PATCH` | `/api/v1/organization/settings` | [Update organization settings](../../../api/api-reference/organization/update-organization-settings.md) |

### Presets

| Method | Route | Reference |
| - | - | - |
| `DELETE` | `/api/v1/presets/{slug}` | [Delete a preset](../../../api/api-reference/presets/delete-a-preset.md) |
| `POST` | `/api/v1/presets/{slug}/chat/completions` | [Create a preset from a chat-completions request body](../../../api/api-reference/presets/create-a-preset-from-a-chat-completions-request-body.md) |
| `POST` | `/api/v1/presets/{slug}/messages` | [Create a preset from a messages request body](../../../api/api-reference/presets/create-a-preset-from-a-messages-request-body.md) |
| `POST` | `/api/v1/presets/{slug}/responses` | [Create a preset from a responses request body](../../../api/api-reference/presets/create-a-preset-from-a-responses-request-body.md) |
| `POST` | `/api/v1/presets/{slug}/restore` | [Restore a preset](../../../api/api-reference/presets/restore-a-preset.md) |

### Private Endpoints

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/private-endpoints` | [List private endpoints](../../../api/api-reference/private-endpoints/list-private-endpoints.md) |
| `POST` | `/api/v1/private-endpoints` | [Create a private endpoint](../../../api/api-reference/private-endpoints/create-a-private-endpoint.md) |
| `GET` | `/api/v1/private-endpoints/{id}` | [Get a private endpoint](../../../api/api-reference/private-endpoints/get-a-private-endpoint.md) |
| `DELETE` | `/api/v1/private-endpoints/{id}` | [Delete a private endpoint](../../../api/api-reference/private-endpoints/delete-a-private-endpoint.md) |
| `PATCH` | `/api/v1/private-endpoints/{id}` | [Update a private endpoint](../../../api/api-reference/private-endpoints/update-a-private-endpoint.md) |
| `POST` | `/api/v1/private-endpoints/{id}/activate` | [Activate a validated private endpoint](../../../api/api-reference/private-endpoints/activate-a-validated-private-endpoint.md) |
| `POST` | `/api/v1/private-endpoints/{id}/disable` | [Disable a private endpoint](../../../api/api-reference/private-endpoints/disable-a-private-endpoint.md) |
| `POST` | `/api/v1/private-endpoints/{id}/enable` | [Enable a private endpoint](../../../api/api-reference/private-endpoints/enable-a-private-endpoint.md) |
| `POST` | `/api/v1/private-endpoints/{id}/validate` | [Validate a draft private endpoint](../../../api/api-reference/private-endpoints/validate-a-draft-private-endpoint.md) |

### Private Providers

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/private-providers` | [List private providers](../../../api/api-reference/private-providers/list-private-providers.md) |
| `POST` | `/api/v1/private-providers` | [Create a private provider](../../../api/api-reference/private-providers/create-a-private-provider.md) |
| `GET` | `/api/v1/private-providers/{slug}` | [Get a private provider](../../../api/api-reference/private-providers/get-a-private-provider.md) |
| `DELETE` | `/api/v1/private-providers/{slug}` | [Delete a private provider](../../../api/api-reference/private-providers/delete-a-private-provider.md) |
| `PATCH` | `/api/v1/private-providers/{slug}` | [Update a private provider](../../../api/api-reference/private-providers/update-a-private-provider.md) |

### SCIM

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/scim/group-mappings` | [List SCIM group mappings](../../../api/api-reference/scim/list-scim-group-mappings.md) |
| `POST` | `/api/v1/scim/group-mappings` | [Create a SCIM group mapping](../../../api/api-reference/scim/create-a-scim-group-mapping.md) |
| `GET` | `/api/v1/scim/group-mappings/{id}` | [Get a SCIM group mapping](../../../api/api-reference/scim/get-a-scim-group-mapping.md) |
| `DELETE` | `/api/v1/scim/group-mappings/{id}` | [Delete a SCIM group mapping](../../../api/api-reference/scim/delete-a-scim-group-mapping.md) |
| `PATCH` | `/api/v1/scim/group-mappings/{id}` | [Update a SCIM group mapping](../../../api/api-reference/scim/update-a-scim-group-mapping.md) |
| `GET` | `/api/v1/scim/groups` | [List SCIM groups](../../../api/api-reference/scim/list-scim-groups.md) |
| `GET` | `/api/v1/scim/organization-role-mappings` | [List SCIM organization role mappings](../../../api/api-reference/scim/list-scim-organization-role-mappings.md) |
| `POST` | `/api/v1/scim/organization-role-mappings` | [Create a SCIM organization role mapping](../../../api/api-reference/scim/create-a-scim-organization-role-mapping.md) |
| `DELETE` | `/api/v1/scim/organization-role-mappings/{id}` | [Delete a SCIM organization role mapping](../../../api/api-reference/scim/delete-a-scim-organization-role-mapping.md) |
| `POST` | `/api/v1/scim/sync-jobs` | [Start a SCIM directory sync](../../../api/api-reference/scim/start-a-scim-directory-sync.md) |
| `GET` | `/api/v1/scim/sync-jobs/{id}` | [Get SCIM directory sync status](../../../api/api-reference/scim/get-scim-directory-sync-status.md) |

### Workspaces

| Method | Route | Reference |
| - | - | - |
| `GET` | `/api/v1/workspaces` | [List workspaces](../../../api/api-reference/workspaces/list-workspaces.md) |
| `POST` | `/api/v1/workspaces` | [Create a workspace](../../../api/api-reference/workspaces/create-a-workspace.md) |
| `GET` | `/api/v1/workspaces/{id}` | [Get a workspace](../../../api/api-reference/workspaces/get-a-workspace.md) |
| `DELETE` | `/api/v1/workspaces/{id}` | [Delete a workspace](../../../api/api-reference/workspaces/delete-a-workspace.md) |
| `PATCH` | `/api/v1/workspaces/{id}` | [Update a workspace](../../../api/api-reference/workspaces/update-a-workspace.md) |
| `GET` | `/api/v1/workspaces/{id}/members` | [List workspace members](../../../api/api-reference/workspaces/list-workspace-members.md) |
| `POST` | `/api/v1/workspaces/{id}/members/add` | [Bulk add members to a workspace](../../../api/api-reference/workspaces/bulk-add-members-to-a-workspace.md) |
| `POST` | `/api/v1/workspaces/{id}/members/remove` | [Bulk remove members from a workspace](../../../api/api-reference/workspaces/bulk-remove-members-from-a-workspace.md) |
| `GET` | `/api/v1/workspaces/{workspace_ref}/budgets` | [List workspace budgets](../../../api/api-reference/workspaces/list-workspace-budgets.md) |
| `GET` | `/api/v1/workspaces/{workspace_ref}/budgets/{interval}` | [Get a workspace budget](../../../api/api-reference/workspaces/get-a-workspace-budget.md) |
| `PUT` | `/api/v1/workspaces/{workspace_ref}/budgets/{interval}` | [Create or update a workspace budget](../../../api/api-reference/workspaces/create-or-update-a-workspace-budget.md) |
| `DELETE` | `/api/v1/workspaces/{workspace_ref}/budgets/{interval}` | [Delete a workspace budget](../../../api/api-reference/workspaces/delete-a-workspace-budget.md) |
