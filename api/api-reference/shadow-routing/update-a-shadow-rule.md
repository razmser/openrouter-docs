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

# Update a shadow rule

> Update a shadow rule by its `id`. Omitted fields keep their value and `null` clears a nullable field; a field equal to its stored value is not a change. `workspace_id` and `source_model` are fixed at creation and return 400 when they differ. Editing the target, `target_model` or `sample_percent`, and resuming a paused rule, need the same workspace shadow key and mode as creating one. Pausing (`enabled: false`) is always allowed. Enterprise private beta. Accounts without access receive 403. Requires an organization [management key](../../../guides/overview/auth/management-api-keys.md) with `shadow_rules:write`, `private_endpoints:read` and `byok:read`.



## OpenAPI

````yaml /openapi/openapi.yaml patch /routing/shadow-rules/{id}
openapi: 3.1.0
info:
  contact:
    email: support@openrouter.ai
    name: OpenRouter Support
    url: https://openrouter.ai/docs
  description: OpenAI-compatible API with additional OpenRouter features
  license:
    name: MIT
    url: https://opensource.org/licenses/MIT
  title: OpenRouter API
  version: 1.0.0
servers:
  - description: Production server
    url: https://openrouter.ai/api/v1
    x-speakeasy-server-id: production
security:
  - apiKey: []
tags:
  - description: API Key Tags endpoints
    name: API Key Tags
  - description: API key management endpoints
    name: API Keys
  - description: Analytics and usage endpoints
    name: Analytics
  - description: Anthropic Messages endpoints
    name: Anthropic Messages
  - description: BYOK endpoints
    name: BYOK
  - description: >-
      Submit, list, poll, cancel, and delete asynchronous batches of inference
      requests. See https://openrouter.ai/docs/batch-quickstart.
    name: Batch
  - description: Benchmarks endpoints
    name: Benchmarks
  - description: Chat completion endpoints
    name: Chat
  - description: Task classification market-share endpoints
    name: Classifications
  - description: Containers endpoints
    name: Containers
  - description: Credit management endpoints
    name: Credits
  - description: >-
      Public OpenRouter usage datasets. Data returned by these endpoints is
      licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/):
      reuse and republish it, including commercially, with attribution to
      OpenRouter.
    name: Datasets
  - description: Decisions endpoints
    name: Decisions
  - description: Text embedding endpoints
    name: Embeddings
  - description: Endpoint information
    name: Endpoints
  - description: External Users endpoints
    name: External Users
  - description: Files endpoints
    name: Files
  - description: Generation history endpoints
    name: Generations
  - description: Guardrail Policies endpoints
    name: Guardrail Policies
  - description: Guardrails endpoints
    name: Guardrails
  - description: Images endpoints
    name: Images
  - description: Model information endpoints
    name: Models
  - description: OAuth authentication endpoints
    name: OAuth
  - description: Observability endpoints
    name: Observability
  - description: Organization endpoints
    name: Organization
  - description: Presets endpoints
    name: Presets
  - description: Private Endpoints endpoints
    name: Private Endpoints
  - description: Private Providers endpoints
    name: Private Providers
  - description: >-
      Manage provider routing configurations for a workspace. Configure provider
      order, traffic splits, and request override rules. Authenticate with a
      management key. Enterprise private beta feature.
    name: Provider Routing
  - description: Provider information endpoints
    name: Providers
  - description: Rerank endpoints
    name: Rerank
  - description: OpenAI-compatible Responses API endpoints
    name: Responses
  - description: >-
      Management endpoints for SCIM group-to-workspace mappings, authenticated
      with a management key. These are not the SCIM 2.0 connector endpoints for
      your identity provider. In your identity provider, enter the SCIM endpoint
      URL shown when you enable provisioning under Settings > Members > SCIM
      Mappings. See
      https://openrouter.ai/docs/guides/features/scim-mappings#set-up-provisioning.
    name: SCIM
  - description: Speech-to-text endpoints
    name: STT
    x-displayName: Transcriptions
  - description: >-
      Copy sampled workspace traffic to a pinned endpoint or BYOK key.
      Enterprise private beta. Requires an organization management key with
      shadow rule, private endpoint and BYOK access.
    name: Shadow Routing
  - description: >-
      System One endpoints for models such as Jev, compatible with the TypeSafe
      SDKs. See https://openrouter.ai/docs/guides/community/typesafe-sdk.
    name: SystemOne
    x-displayName: System One
  - description: Text-to-speech endpoints
    name: TTS
    x-displayName: Speech
  - description: >-
      The catalog of server tools OpenRouter runs on behalf of a model: accepted
      `tools[].type` spellings per API format, engines and pricing, and which
      endpoints run each tool natively. See
      https://openrouter.ai/docs/guides/features/server-tools.
    name: Tools
  - description: >-
      Store host-bound secrets for a workspace or for one intern. Scope is
      selected by the API key. Responses return metadata only, never secret
      values. See https://openrouter.ai/docs/guides/ori/vault.
    name: Vault
  - description: Video Generation endpoints
    name: Video Generation
  - description: Workspaces endpoints
    name: Workspaces
  - description: Alpha feature endpoints for Decisions requests
    name: alpha.decisions
  - description: Alpha feature endpoints for Extractions requests
    name: alpha.extractions
externalDocs:
  description: OpenRouter Documentation
  url: https://openrouter.ai/docs
paths:
  /routing/shadow-rules/{id}:
    patch:
      tags:
        - Shadow Routing
      summary: Update a shadow rule
      description: >-
        Update a shadow rule by its `id`. Omitted fields keep their value and
        `null` clears a nullable field; a field equal to its stored value is not
        a change. `workspace_id` and `source_model` are fixed at creation and
        return 400 when they differ. Editing the target, `target_model` or
        `sample_percent`, and resuming a paused rule, need the same workspace
        shadow key and mode as creating one. Pausing (`enabled: false`) is
        always allowed. Enterprise private beta. Accounts without access receive
        403. Requires an organization [management
        key](/docs/guides/overview/auth/management-api-keys) with
        `shadow_rules:write`, `private_endpoints:read` and `byok:read`.
      operationId: updateShadowRule
      parameters:
        - description: The shadow rule ID.
          in: path
          name: id
          required: true
          schema:
            description: The shadow rule ID.
            example: 019a3b2c-1d4e-7f60-8a9b-0c1d2e3f4a5b
            format: uuid
            type: string
      requestBody:
        content:
          application/json:
            example:
              enabled: false
              sample_percent: 25
            schema:
              $ref: '#/components/schemas/UpdateShadowRuleRequest'
        required: true
      responses:
        '200':
          content:
            application/json:
              example:
                data:
                  created_at: '2026-10-21T10:30:00.000Z'
                  enabled: false
                  id: 019a3b2c-1d4e-7f60-8a9b-0c1d2e3f4a5b
                  sample_percent: 25
                  source_model: anthropic/claude-opus-5.5-20260921
                  target_byok_key_id: null
                  target_endpoint_id: 7f1e2d3c-4b5a-4c6d-8e7f-901234567890
                  target_model: null
                  updated_at: '2026-10-21T10:30:00.000Z'
                  workspace_id: 550e8400-e29b-41d4-a716-446655440000
              schema:
                $ref: '#/components/schemas/ShadowRuleResponse'
          description: The updated shadow rule
        '400':
          content:
            application/json:
              example:
                error:
                  code: 400
                  message: Invalid request parameters
              schema:
                $ref: '#/components/schemas/BadRequestResponse'
          description: Bad Request - Invalid request parameters or malformed input
        '401':
          content:
            application/json:
              example:
                error:
                  code: 401
                  message: Missing Authentication header
              schema:
                $ref: '#/components/schemas/UnauthorizedResponse'
          description: Unauthorized - Authentication required or invalid credentials
        '403':
          content:
            application/json:
              example:
                error:
                  code: 403
                  message: Only management keys can perform this operation
              schema:
                $ref: '#/components/schemas/ForbiddenResponse'
          description: Forbidden - Authentication successful but insufficient permissions
        '404':
          content:
            application/json:
              example:
                error:
                  code: 404
                  message: Resource not found
              schema:
                $ref: '#/components/schemas/NotFoundResponse'
          description: Not Found - Resource does not exist
        '409':
          content:
            application/json:
              example:
                error:
                  code: 409
                  message: Resource conflict. Please try again later.
              schema:
                $ref: '#/components/schemas/ConflictResponse'
          description: Conflict - Resource conflict or concurrent modification
        '500':
          content:
            application/json:
              example:
                error:
                  code: 500
                  message: Internal Server Error
              schema:
                $ref: '#/components/schemas/InternalServerResponse'
          description: Internal Server Error - Unexpected server error
components:
  schemas:
    UpdateShadowRuleRequest:
      example:
        enabled: false
        sample_percent: 25
      properties:
        enabled:
          description: >-
            Whether the rule copies traffic. A paused rule keeps its settings.
            Omit to keep the stored value.
          example: false
          type: boolean
        sample_percent:
          description: >-
            The sampling percentage for matching traffic. Requests are bucketed
            by resolved session ID, then by conversation ID when available,
            otherwise sampled individually. `null` and `100` copy every matching
            request. Omit to keep the stored value; `null` copies every matching
            request.
          example: 10
          maximum: 100
          minimum: 1
          type:
            - integer
            - 'null'
        source_model:
          description: >-
            The model whose requests are copied: a request matches when the
            first model the router resolves for it is this one. A model variant
            permaslug: the `canonical_slug` of a model in `GET /api/v1/models`,
            followed by the variant suffix of its `id` for a variant such as
            `:free`. Stored and returned exactly as sent; slugs and aliases are
            rejected, not resolved. Fixed at creation. Accepted only when equal
            to the stored value.
          example: anthropic/claude-opus-5.5-20260921
          maxLength: 256
          minLength: 1
          type: string
        target_byok_key_id:
          description: >-
            The BYOK credential (`id` from `/api/v1/byok`) every copy is pinned
            to, with no fallback. Exactly one of this and `target_endpoint_id`
            is set. Omit to keep the stored value. Switching to an endpoint
            sends this as `null` with `target_endpoint_id`.
          example: null
          format: uuid
          type:
            - string
            - 'null'
        target_endpoint_id:
          description: >-
            The endpoint every copy is pinned to, with no fallback: a private
            endpoint granted to your organization or a public endpoint, as
            listed by `GET /api/v1/routing/shadow-rules/targets`. Exactly one of
            this and `target_byok_key_id` is set. Omit to keep the stored value.
            Switching to a BYOK credential sends this as `null` with
            `target_byok_key_id`.
          example: 7f1e2d3c-4b5a-4c6d-8e7f-901234567890
          format: uuid
          type:
            - string
            - 'null'
        target_model:
          description: >-
            The model each copy runs. `null` runs the copy on `source_model`. A
            model variant permaslug: the `canonical_slug` of a model in `GET
            /api/v1/models`, followed by the variant suffix of its `id` for a
            variant such as `:free`. Stored and returned exactly as sent; slugs
            and aliases are rejected, not resolved. Omit to keep the stored
            value; `null` clears it.
          example: null
          maxLength: 256
          minLength: 1
          type:
            - string
            - 'null'
        workspace_id:
          description: >-
            The workspace whose traffic the rule copies. Fixed at creation: a
            rule cannot move between workspaces. Accepted only when equal to the
            stored value.
          example: 550e8400-e29b-41d4-a716-446655440000
          format: uuid
          type: string
      type: object
    ShadowRuleResponse:
      example:
        data:
          created_at: '2026-10-21T10:30:00.000Z'
          enabled: true
          id: 019a3b2c-1d4e-7f60-8a9b-0c1d2e3f4a5b
          sample_percent: 10
          source_model: anthropic/claude-opus-5.5-20260921
          target_byok_key_id: null
          target_endpoint_id: 7f1e2d3c-4b5a-4c6d-8e7f-901234567890
          target_model: null
          updated_at: '2026-10-21T10:30:00.000Z'
          workspace_id: 550e8400-e29b-41d4-a716-446655440000
      properties:
        data:
          allOf:
            - $ref: '#/components/schemas/ShadowRule'
            - description: The shadow rule.
      required:
        - data
      type: object
    BadRequestResponse:
      description: Bad Request - Invalid request parameters or malformed input
      example:
        error:
          code: 400
          message: Invalid request parameters
      properties:
        error:
          $ref: '#/components/schemas/BadRequestResponseErrorData'
        openrouter_metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
        user_id:
          type:
            - string
            - 'null'
      required:
        - error
      type: object
    UnauthorizedResponse:
      description: Unauthorized - Authentication required or invalid credentials
      example:
        error:
          code: 401
          message: Missing Authentication header
      properties:
        error:
          $ref: '#/components/schemas/UnauthorizedResponseErrorData'
        openrouter_metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
        user_id:
          type:
            - string
            - 'null'
      required:
        - error
      type: object
    ForbiddenResponse:
      description: Forbidden - Authentication successful but insufficient permissions
      example:
        error:
          code: 403
          message: Only management keys can perform this operation
      properties:
        error:
          $ref: '#/components/schemas/ForbiddenResponseErrorData'
        openrouter_metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
        user_id:
          type:
            - string
            - 'null'
      required:
        - error
      type: object
    NotFoundResponse:
      description: Not Found - Resource does not exist
      example:
        error:
          code: 404
          message: Resource not found
      properties:
        error:
          $ref: '#/components/schemas/NotFoundResponseErrorData'
        openrouter_metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
        user_id:
          type:
            - string
            - 'null'
      required:
        - error
      type: object
    ConflictResponse:
      description: Conflict - Resource conflict or concurrent modification
      example:
        error:
          code: 409
          message: Resource conflict. Please try again later.
      properties:
        error:
          $ref: '#/components/schemas/ConflictResponseErrorData'
        openrouter_metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
        user_id:
          type:
            - string
            - 'null'
      required:
        - error
      type: object
    InternalServerResponse:
      description: Internal Server Error - Unexpected server error
      example:
        error:
          code: 500
          message: Internal Server Error
      properties:
        error:
          $ref: '#/components/schemas/InternalServerResponseErrorData'
        openrouter_metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
        user_id:
          type:
            - string
            - 'null'
      required:
        - error
      type: object
    ShadowRule:
      description: >-
        A workspace shadow rule: copies of the live traffic one source model
        serves in a workspace, pinned to one target for testing under real load.
        Copies run as the workspace shadow key and never change the response the
        caller receives.
      example:
        created_at: '2026-10-21T10:30:00.000Z'
        enabled: true
        id: 019a3b2c-1d4e-7f60-8a9b-0c1d2e3f4a5b
        sample_percent: 10
        source_model: anthropic/claude-opus-5.5-20260921
        target_byok_key_id: null
        target_endpoint_id: 7f1e2d3c-4b5a-4c6d-8e7f-901234567890
        target_model: null
        updated_at: '2026-10-21T10:30:00.000Z'
        workspace_id: 550e8400-e29b-41d4-a716-446655440000
      properties:
        created_at:
          description: ISO 8601 timestamp of when the rule was created.
          example: '2026-10-21T10:30:00.000Z'
          type: string
        enabled:
          description: Whether the rule copies traffic. A paused rule keeps its settings.
          example: true
          type: boolean
        id:
          description: Stable identifier of the shadow rule.
          example: 019a3b2c-1d4e-7f60-8a9b-0c1d2e3f4a5b
          format: uuid
          type: string
        sample_percent:
          description: >-
            The sampling percentage for matching traffic. Requests are bucketed
            by resolved session ID, then by conversation ID when available,
            otherwise sampled individually. `null` and `100` copy every matching
            request.
          example: 10
          maximum: 100
          minimum: 1
          type:
            - integer
            - 'null'
        source_model:
          description: >-
            The model whose requests are copied: a request matches when the
            first model the router resolves for it is this one. A model variant
            permaslug: the `canonical_slug` of a model in `GET /api/v1/models`,
            followed by the variant suffix of its `id` for a variant such as
            `:free`. Stored and returned exactly as sent; slugs and aliases are
            rejected, not resolved. Fixed at creation.
          example: anthropic/claude-opus-5.5-20260921
          type: string
        target_byok_key_id:
          description: >-
            The BYOK credential (`id` from `/api/v1/byok`) every copy is pinned
            to, with no fallback. Exactly one of this and `target_endpoint_id`
            is set.
          example: null
          format: uuid
          type:
            - string
            - 'null'
        target_endpoint_id:
          description: >-
            The endpoint every copy is pinned to, with no fallback: a private
            endpoint granted to your organization or a public endpoint, as
            listed by `GET /api/v1/routing/shadow-rules/targets`. Exactly one of
            this and `target_byok_key_id` is set.
          example: 7f1e2d3c-4b5a-4c6d-8e7f-901234567890
          format: uuid
          type:
            - string
            - 'null'
        target_model:
          description: >-
            The model each copy runs. `null` runs the copy on `source_model`. A
            model variant permaslug: the `canonical_slug` of a model in `GET
            /api/v1/models`, followed by the variant suffix of its `id` for a
            variant such as `:free`. Stored and returned exactly as sent; slugs
            and aliases are rejected, not resolved.
          example: null
          type:
            - string
            - 'null'
        updated_at:
          description: >-
            ISO 8601 timestamp of when the rule was last edited, paused or
            resumed.
          example: '2026-10-21T10:30:00.000Z'
          type: string
        workspace_id:
          description: >-
            The workspace whose traffic the rule copies. Fixed at creation: a
            rule cannot move between workspaces.
          example: 550e8400-e29b-41d4-a716-446655440000
          format: uuid
          type: string
      required:
        - id
        - workspace_id
        - source_model
        - target_model
        - target_endpoint_id
        - target_byok_key_id
        - sample_percent
        - enabled
        - created_at
        - updated_at
      type: object
    BadRequestResponseErrorData:
      description: Error data for BadRequestResponse
      example:
        code: 400
        message: Invalid request parameters
      properties:
        code:
          type: integer
        message:
          type: string
        metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
      required:
        - code
        - message
      type: object
    UnauthorizedResponseErrorData:
      description: Error data for UnauthorizedResponse
      example:
        code: 401
        message: Missing Authentication header
      properties:
        code:
          type: integer
        message:
          type: string
        metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
      required:
        - code
        - message
      type: object
    ForbiddenResponseErrorData:
      description: Error data for ForbiddenResponse
      example:
        code: 403
        message: Only management keys can perform this operation
      properties:
        code:
          type: integer
        message:
          type: string
        metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
      required:
        - code
        - message
      type: object
    NotFoundResponseErrorData:
      description: Error data for NotFoundResponse
      example:
        code: 404
        message: Resource not found
      properties:
        code:
          type: integer
        message:
          type: string
        metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
      required:
        - code
        - message
      type: object
    ConflictResponseErrorData:
      description: Error data for ConflictResponse
      example:
        code: 409
        message: Resource conflict. Please try again later.
      properties:
        code:
          type: integer
        message:
          type: string
        metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
      required:
        - code
        - message
      type: object
    InternalServerResponseErrorData:
      description: Error data for InternalServerResponse
      example:
        code: 500
        message: Internal Server Error
      properties:
        code:
          type: integer
        message:
          type: string
        metadata:
          additionalProperties: {}
          type:
            - object
            - 'null'
      required:
        - code
        - message
      type: object
  securitySchemes:
    apiKey:
      description: API key as bearer token in Authorization header
      scheme: bearer
      type: http

````
