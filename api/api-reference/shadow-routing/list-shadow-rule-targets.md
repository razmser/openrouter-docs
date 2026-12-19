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

# List shadow rule targets

> List the endpoints and BYOK credentials a workspace's shadow rules may pin copies to, by the same eligibility rule writes enforce. Each endpoint lists the reasons the workspace's data policy refuses its copies there, empty when a rule can pin it. Pass `model` to include the public endpoints serving it. Enterprise private beta. Accounts without access receive 403. Requires an organization [management key](../../../guides/overview/auth/management-api-keys.md) with `shadow_rules:read`, `private_endpoints:read` and `byok:read`.



## OpenAPI

````yaml /openapi/openapi.yaml get /routing/shadow-rules/targets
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
  /routing/shadow-rules/targets:
    get:
      tags:
        - Shadow Routing
      summary: List shadow rule targets
      description: >-
        List the endpoints and BYOK credentials a workspace's shadow rules may
        pin copies to, by the same eligibility rule writes enforce. Each
        endpoint lists the reasons the workspace's data policy refuses its
        copies there, empty when a rule can pin it. Pass `model` to include the
        public endpoints serving it. Enterprise private beta. Accounts without
        access receive 403. Requires an organization [management
        key](/docs/guides/overview/auth/management-api-keys) with
        `shadow_rules:read`, `private_endpoints:read` and `byok:read`.
      operationId: listShadowRuleTargets
      parameters:
        - description: The workspace whose rules would pin the targets.
          in: query
          name: workspace_id
          required: true
          schema:
            description: The workspace whose rules would pin the targets.
            example: 550e8400-e29b-41d4-a716-446655440000
            format: uuid
            type: string
        - description: >-
            Also list the public endpoints serving this model. A model variant
            permaslug: the `canonical_slug` of a model in `GET /api/v1/models`,
            followed by the variant suffix of its `id` for a variant such as
            `:free`. Stored and returned exactly as sent; slugs and aliases are
            rejected, not resolved.
          in: query
          name: model
          required: false
          schema:
            description: >-
              Also list the public endpoints serving this model. A model variant
              permaslug: the `canonical_slug` of a model in `GET
              /api/v1/models`, followed by the variant suffix of its `id` for a
              variant such as `:free`. Stored and returned exactly as sent;
              slugs and aliases are rejected, not resolved.
            example: anthropic/claude-opus-5.5-20260921
            maxLength: 256
            minLength: 1
            type: string
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ListShadowRuleTargetsResponse'
          description: The targets the workspace rules may pin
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
    ListShadowRuleTargetsResponse:
      example:
        data:
          byok_keys:
            - allowed_models: null
              id: 3f2b9c1e-5d6a-4e7b-9c8d-0a1b2c3d4e5f
              name: Production Anthropic Key
          endpoints:
            - id: 7f1e2d3c-4b5a-4c6d-8e7f-901234567890
              ineligibility_reasons: []
              is_draft: false
              is_private: true
              model: anthropic/claude-opus-5.5-20260921
              provider_name: Anthropic
              provider_region: null
              quantization: null
              service_tier: null
      properties:
        data:
          description: The targets the workspace rules may pin.
          properties:
            byok_keys:
              description: >-
                BYOK credentials usable in the workspace whose allowed lists
                admit the workspace shadow key.
              items:
                $ref: '#/components/schemas/ShadowRuleByokKeyTarget'
              type: array
            endpoints:
              description: >-
                Private endpoints granted to your organization, public endpoints
                serving `model` when given, and public endpoints the workspace
                rules already pin.
              items:
                $ref: '#/components/schemas/ShadowRuleEndpointTarget'
              type: array
          required:
            - endpoints
            - byok_keys
          type: object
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
    ShadowRuleByokKeyTarget:
      properties:
        allowed_models:
          description: >-
            The model variants the credential is limited to; `null` or an empty
            list serves any model of its provider.
          example: null
          items:
            type: string
          type:
            - array
            - 'null'
        id:
          description: The BYOK credential ID, for `target_byok_key_id`.
          example: 3f2b9c1e-5d6a-4e7b-9c8d-0a1b2c3d4e5f
          format: uuid
          type: string
        name:
          description: The credential name, or its masked label when it has none.
          example: Production Anthropic Key
          type: string
      required:
        - id
        - name
        - allowed_models
      type: object
    ShadowRuleEndpointTarget:
      properties:
        id:
          description: The endpoint ID, for `target_endpoint_id`.
          example: 7f1e2d3c-4b5a-4c6d-8e7f-901234567890
          format: uuid
          type: string
        ineligibility_reasons:
          description: >-
            Why the workspace's data policy (account privacy settings and the
            guardrails its shadow key runs under) refuses copies on this
            endpoint. Empty when it accepts them; a rule can pin the endpoint
            only then. `null` when the workspace has no live shadow key to check
            against.
          example: []
          items:
            enum:
              - provider-not-allowed-by-guardrail
              - provider-not-allowed-by-account
              - provider-ignored-by-account
              - provider-ignored-by-guardrail
              - model-ignored-by-guardrail
              - model-author-not-allowed-by-account
              - model-author-blocked-by-account
              - provisional-provider-not-allowed-by-account
              - provisional-provider-not-allowed-by-guardrail
              - data-region-not-allowed-by-guardrail
              - zdr-violation-by-account
              - zdr-violation-by-guardrail
              - verified-zdr-violation-by-account
              - verified-zdr-violation-by-guardrail
              - free-model-training-violation-by-account
              - free-model-training-violation-by-guardrail
              - paid-model-training-violation-by-account
              - paid-model-training-violation-by-guardrail
              - free-model-publication-violation-by-account
              - free-model-publication-violation-by-guardrail
              - provider-requires-workspace-key
              - byok-only-requires-own-key
              - private-endpoint-requires-own-key
              - service-tier-disabled-by-workspace
              - model-not-served-by-required-preset
              - approval-required-by-openrouter
            type: string
          type:
            - array
            - 'null'
        is_draft:
          description: >-
            Whether the endpoint is not yet active, so it receives shadow copies
            only.
          example: false
          type: boolean
        is_private:
          description: Whether this is a private endpoint granted to your organization.
          example: true
          type: boolean
        model:
          description: >-
            The model variant the endpoint serves. A rule pinning the endpoint
            must copy this model: its `target_model`, or its `source_model` when
            `target_model` is `null`.
          example: anthropic/claude-opus-5.5-20260921
          type: string
        provider_name:
          description: The provider as the catalog names it.
          example: Anthropic
          type: string
        provider_region:
          description: The region the endpoint is pinned to, `null` when it pins none.
          example: null
          type:
            - string
            - 'null'
        quantization:
          description: The endpoint quantization, `null` when unknown.
          enum:
            - int4
            - int8
            - fp4
            - mxfp4
            - nvfp4
            - fp6
            - fp8
            - mxfp8
            - fp16
            - bf16
            - fp32
            - unknown
            - null
          example: null
          type:
            - string
            - 'null'
        service_tier:
          description: >-
            The service tier the endpoint sells under, `null` for the default
            tier.
          enum:
            - flex
            - priority
            - ultrafast
            - fast
            - turbo
            - highspeed
            - prime
            - null
          example: null
          type:
            - string
            - 'null'
      required:
        - id
        - model
        - provider_name
        - is_private
        - is_draft
        - quantization
        - service_tier
        - provider_region
        - ineligibility_reasons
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
