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

# Create or update a workspace provider routing configuration

> Create or partially update the routing configuration for a workspace. Omitted fields keep their current value, and null clears a section. At least one section (default, models, or request_overrides) must remain, or the request returns 400. Use DELETE to delete the whole configuration where allowed. Send updated_at from a prior read to enforce optimistic concurrency. Enterprise private beta feature. [Management key](../../../guides/overview/auth/management-api-keys.md) required.



## OpenAPI

````yaml /openapi/openapi.yaml patch /routing/provider-configs/{workspace_id}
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
  /routing/provider-configs/{workspace_id}:
    patch:
      tags:
        - Provider Routing
      summary: Create or update a workspace provider routing configuration
      description: >-
        Create or partially update the routing configuration for a workspace.
        Omitted fields keep their current value, and null clears a section. At
        least one section (default, models, or request_overrides) must remain,
        or the request returns 400. Use DELETE to delete the whole configuration
        where allowed. Send updated_at from a prior read to enforce optimistic
        concurrency. Enterprise private beta feature. [Management
        key](/docs/guides/overview/auth/management-api-keys) required.
      operationId: updateProviderRoutingConfig
      parameters:
        - description: Workspace ID (UUID) or workspace slug
          in: path
          name: workspace_id
          required: true
          schema:
            description: Workspace ID (UUID) or workspace slug
            example: 550e8400-e29b-41d4-a716-446655440000
            minLength: 1
            type: string
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateProviderRoutingConfigRequest'
        required: true
      responses:
        '200':
          content:
            application/json:
              example:
                data:
                  created_at: '2026-04-01T12:00:00.000Z'
                  default:
                    - split:
                        - provider: anthropic
                          share: 70
                          type: byok
                        - provider: amazon-bedrock
                          share: 30
                          type: byok
                    - provider: anthropic
                      type: public
                  id: 7f1d9c6a-8c34-4a5b-9e8e-1f6d0b4e2a11
                  models:
                    openai/gpt-4o-2024-08-06:
                      - provider: openai
                        type: byok
                  problems: []
                  problems_truncated: false
                  request_overrides:
                    default_action: ignore
                    fields:
                      provider.order: reject
                  updated_at: '2026-04-02T15:30:00.000Z'
                  workspace_id: 550e8400-e29b-41d4-a716-446655440000
              schema:
                $ref: '#/components/schemas/ProviderRoutingConfigResponse'
          description: Updated routing configuration for the workspace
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
    UpdateProviderRoutingConfigRequest:
      additionalProperties: false
      properties:
        default:
          description: >-
            Ordered default provider list and optional traffic splits. Each list
            holds at most 8 routes (counting every split member), and split
            shares must total 100. Omit to keep the current value. Send null to
            clear.
          items:
            anyOf:
              - additionalProperties: false
                properties:
                  provider:
                    maxLength: 128
                    pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                    type: string
                  type:
                    enum:
                      - public
                      - byok
                      - onprem
                    type: string
                required:
                  - provider
                  - type
                type: object
              - additionalProperties: false
                properties:
                  split:
                    items:
                      additionalProperties: false
                      properties:
                        provider:
                          maxLength: 128
                          pattern: >-
                            ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                          type: string
                        share:
                          maximum: 99
                          minimum: 1
                          type: integer
                        type:
                          enum:
                            - public
                            - byok
                            - onprem
                          type: string
                      required:
                        - provider
                        - type
                        - share
                      type: object
                    maxItems: 8
                    minItems: 2
                    type: array
                required:
                  - split
                type: object
          maxItems: 8
          minItems: 1
          type:
            - array
            - 'null'
        models:
          additionalProperties:
            items:
              anyOf:
                - additionalProperties: false
                  properties:
                    provider:
                      maxLength: 128
                      pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                      type: string
                    type:
                      enum:
                        - public
                        - byok
                        - onprem
                      type: string
                  required:
                    - provider
                    - type
                  type: object
                - additionalProperties: false
                  properties:
                    split:
                      items:
                        additionalProperties: false
                        properties:
                          provider:
                            maxLength: 128
                            pattern: >-
                              ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                            type: string
                          share:
                            maximum: 99
                            minimum: 1
                            type: integer
                          type:
                            enum:
                              - public
                              - byok
                              - onprem
                            type: string
                        required:
                          - provider
                          - type
                          - share
                        type: object
                      maxItems: 8
                      minItems: 2
                      type: array
                  required:
                    - split
                  type: object
            maxItems: 8
            minItems: 1
            type: array
          description: >-
            Per-model provider lists keyed by model permaslug. Each list holds
            at most 8 routes (counting every split member), and split shares
            must total 100. Replaces the entire models map when sent. Omit to
            keep the current value. Send null to clear all per-model lists.
          type:
            - object
            - 'null'
        request_overrides:
          additionalProperties: false
          description: >-
            Rules for client routing overrides. Replaces the entire
            request_overrides object when sent. Omit to keep the current value.
            Send null to clear.
          properties:
            default_action:
              enum:
                - ignore
                - reject
              type: string
            fields:
              properties:
                provider.allow_fallbacks:
                  enum:
                    - allow
                    - ignore
                    - reject
                  type: string
                provider.ignore:
                  enum:
                    - allow
                    - ignore
                    - reject
                  type: string
                provider.only:
                  enum:
                    - allow
                    - ignore
                    - reject
                  type: string
                provider.order:
                  enum:
                    - allow
                    - ignore
                    - reject
                  type: string
                provider.sort:
                  enum:
                    - allow
                    - ignore
                    - reject
                  type: string
              type: object
          required:
            - default_action
            - fields
          type:
            - object
            - 'null'
        updated_at:
          description: >-
            Optional concurrency timestamp from a prior read. When sent, the
            update returns 409 Conflict if the stored configuration changed.
          example: '2026-04-02T15:30:00.000Z'
          format: date-time
          type: string
      type: object
    ProviderRoutingConfigResponse:
      properties:
        data:
          $ref: '#/components/schemas/ProviderRoutingConfig'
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
    ProviderRoutingConfig:
      allOf:
        - $ref: '#/components/schemas/ProviderRoutingConfigSummary'
        - properties:
            problems:
              description: >-
                Catalog warnings for entries or models that OpenRouter cannot
                currently route.
              items:
                $ref: '#/components/schemas/ProviderRoutingProblem'
              type: array
            problems_truncated:
              description: >-
                True when OpenRouter omitted additional model_not_served
                warnings beyond the cap.
              type: boolean
          required:
            - problems
            - problems_truncated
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
    ProviderRoutingConfigSummary:
      properties:
        created_at:
          description: ISO 8601 timestamp when the API created the configuration.
          example: '2026-04-01T12:00:00.000Z'
          format: date-time
          type: string
        default:
          description: >-
            Ordered default provider list and optional traffic splits used when
            no per-model list matches. Null when unset. Split shares must total
            100, and every split member counts toward the 8-route limit.
          items:
            anyOf:
              - additionalProperties: false
                properties:
                  provider:
                    maxLength: 128
                    pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                    type: string
                  type:
                    enum:
                      - public
                      - byok
                      - onprem
                    type: string
                required:
                  - provider
                  - type
                type: object
              - additionalProperties: false
                properties:
                  split:
                    items:
                      additionalProperties: false
                      properties:
                        provider:
                          maxLength: 128
                          pattern: >-
                            ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                          type: string
                        share:
                          maximum: 99
                          minimum: 1
                          type: integer
                        type:
                          enum:
                            - public
                            - byok
                            - onprem
                          type: string
                      required:
                        - provider
                        - type
                        - share
                      type: object
                    maxItems: 8
                    minItems: 2
                    type: array
                required:
                  - split
                type: object
          maxItems: 8
          minItems: 1
          type:
            - array
            - 'null'
        id:
          description: Unique identifier of the routing configuration
          example: 7f1d9c6a-8c34-4a5b-9e8e-1f6d0b4e2a11
          format: uuid
          type: string
        models:
          additionalProperties:
            items:
              anyOf:
                - additionalProperties: false
                  properties:
                    provider:
                      maxLength: 128
                      pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                      type: string
                    type:
                      enum:
                        - public
                        - byok
                        - onprem
                      type: string
                  required:
                    - provider
                    - type
                  type: object
                - additionalProperties: false
                  properties:
                    split:
                      items:
                        additionalProperties: false
                        properties:
                          provider:
                            maxLength: 128
                            pattern: >-
                              ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                            type: string
                          share:
                            maximum: 99
                            minimum: 1
                            type: integer
                          type:
                            enum:
                              - public
                              - byok
                              - onprem
                            type: string
                        required:
                          - provider
                          - type
                          - share
                        type: object
                      maxItems: 8
                      minItems: 2
                      type: array
                  required:
                    - split
                  type: object
            maxItems: 8
            minItems: 1
            type: array
          description: >-
            Per-model provider lists keyed by model permaslug. Empty object when
            unset. Each list holds at most 8 routes (counting every split
            member), and split shares must total 100.
          type: object
        request_overrides:
          additionalProperties: false
          description: >-
            Rules for client routing overrides (such as provider.order or
            provider.only) that allow, ignore, or reject each field. Null when
            unset.
          properties:
            default_action:
              enum:
                - ignore
                - reject
              type: string
            fields:
              properties:
                provider.allow_fallbacks:
                  enum:
                    - allow
                    - ignore
                    - reject
                  type: string
                provider.ignore:
                  enum:
                    - allow
                    - ignore
                    - reject
                  type: string
                provider.only:
                  enum:
                    - allow
                    - ignore
                    - reject
                  type: string
                provider.order:
                  enum:
                    - allow
                    - ignore
                    - reject
                  type: string
                provider.sort:
                  enum:
                    - allow
                    - ignore
                    - reject
                  type: string
              type: object
          required:
            - default_action
            - fields
          type:
            - object
            - 'null'
        updated_at:
          description: >-
            ISO 8601 timestamp of the last update. Send this value as updated_at
            on PATCH or DELETE to enforce optimistic concurrency.
          example: '2026-04-02T15:30:00.000Z'
          format: date-time
          type: string
        workspace_id:
          description: Workspace ID for this routing configuration
          example: 550e8400-e29b-41d4-a716-446655440000
          format: uuid
          type: string
      required:
        - id
        - workspace_id
        - default
        - models
        - request_overrides
        - created_at
        - updated_at
      type: object
    ProviderRoutingProblem:
      oneOf:
        - properties:
            code:
              description: >-
                No live provider matches this slug, or the private provider
                lacks a grant.
              enum:
                - provider_not_found
              type: string
            entry:
              additionalProperties: false
              properties:
                provider:
                  maxLength: 128
                  pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                  type: string
                type:
                  enum:
                    - public
                    - byok
                    - onprem
                  type: string
              required:
                - provider
                - type
              type: object
            list:
              $ref: '#/components/schemas/ProviderRoutingListRef'
          required:
            - code
            - list
            - entry
          type: object
        - properties:
            code:
              description: The provider has no live endpoint for this entry type.
              enum:
                - endpoint_not_found
              type: string
            entry:
              additionalProperties: false
              properties:
                provider:
                  maxLength: 128
                  pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                  type: string
                type:
                  enum:
                    - public
                    - byok
                    - onprem
                  type: string
              required:
                - provider
                - type
              type: object
            list:
              $ref: '#/components/schemas/ProviderRoutingListRef'
          required:
            - code
            - list
            - entry
          type: object
        - properties:
            code:
              description: >-
                The provider does not support this entry type (for example, the
                provider disables or requires BYOK).
              enum:
                - type_not_supported
              type: string
            entry:
              additionalProperties: false
              properties:
                provider:
                  maxLength: 128
                  pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*(?:\/(?:org|user)_[a-z0-9]+)?$
                  type: string
                type:
                  enum:
                    - public
                    - byok
                    - onprem
                  type: string
              required:
                - provider
                - type
              type: object
            list:
              $ref: '#/components/schemas/ProviderRoutingListRef'
          required:
            - code
            - list
            - entry
          type: object
        - properties:
            code:
              description: No live model accessible to this account matches this permaslug.
              enum:
                - model_not_found
              type: string
            list:
              $ref: '#/components/schemas/ProviderRoutingListRef'
          required:
            - code
            - list
          type: object
        - properties:
            code:
              description: >-
                An allowed model in the workspace guardrail has no per-model
                list and no matching entry in default.
              enum:
                - model_not_served
              type: string
            list:
              properties:
                level:
                  enum:
                    - default
                  type: string
              required:
                - level
              type: object
            model:
              description: Allowed model ID from the workspace guardrail
              example: anthropic/claude-sonnet-4
              type: string
          required:
            - code
            - list
            - model
          type: object
    ProviderRoutingListRef:
      oneOf:
        - properties:
            level:
              description: Default provider list for the workspace
              enum:
                - default
              type: string
          required:
            - level
          type: object
        - properties:
            key:
              description: Model permaslug key in the models map
              example: openai/gpt-4o-2024-08-06
              type: string
            level:
              description: Per-model provider list
              enum:
                - model
              type: string
          required:
            - level
            - key
          type: object
  securitySchemes:
    apiKey:
      description: API key as bearer token in Authorization header
      scheme: bearer
      type: http

````
