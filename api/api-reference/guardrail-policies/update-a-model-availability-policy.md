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

# Update a model availability policy

> Replace a model availability policy's name and config, and optionally its assignments. [Management key](../../../guides/overview/auth/management-api-keys.md) required.



## OpenAPI

````yaml /openapi/openapi.yaml put /guardrails/policies/model-availability/{id}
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
  /guardrails/policies/model-availability/{id}:
    put:
      tags:
        - Guardrail Policies
      summary: Update a model availability policy
      description: >-
        Replace a model availability policy's name and config, and optionally
        its assignments. [Management
        key](/docs/guides/overview/auth/management-api-keys) required.
      operationId: updateModelAvailabilityPolicy
      parameters:
        - description: Policy ID
          in: path
          name: id
          required: true
          schema:
            description: Policy ID
            example: 550e8400-e29b-41d4-a716-446655440000
            format: uuid
            type: string
      requestBody:
        content:
          application/json:
            schema:
              $ref: >-
                #/components/schemas/UpdateModelAvailabilityGuardrailPolicyRequest
        required: true
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ModelAvailabilityGuardrailPolicyResponse'
          description: model availability policy updated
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
    UpdateModelAvailabilityGuardrailPolicyRequest:
      properties:
        api_key_hashes:
          description: >-
            Complete new list of assigned API keys. Send together with
            `member_ids`, or omit both to keep the stored assignments.
          example:
            - c56454edb818d6b14bc0d61c46025f1450b0f4012d12304ab40aacb519fcbc93
          items:
            maxLength: 255
            minLength: 1
            type: string
          type: array
        config:
          $ref: '#/components/schemas/GuardrailModelAvailabilityPolicyAuthoringConfig'
        is_workspace_default:
          description: >-
            Omit to keep the stored default status; `false` unsets the policy as
            the workspace default.
          type: boolean
        member_ids:
          description: >-
            Complete new list of assigned members. Send together with
            `api_key_hashes`, or omit both to keep the stored assignments.
          example:
            - user_2abcDEFghiJKLmnoPQRstu
          items:
            maxLength: 255
            minLength: 1
            type: string
          type: array
        name:
          description: Policy name
          example: Engineering monthly budget
          maxLength: 255
          minLength: 1
          type: string
        opted_out_api_key_hashes:
          description: API key hashes
          example:
            - c56454edb818d6b14bc0d61c46025f1450b0f4012d12304ab40aacb519fcbc93
          items:
            maxLength: 255
            minLength: 1
            type: string
          type: array
        opted_out_member_ids:
          description: Organization member user IDs
          example:
            - user_2abcDEFghiJKLmnoPQRstu
          items:
            maxLength: 255
            minLength: 1
            type: string
          type: array
        workspace_id:
          description: >-
            Workspace the policy belongs to. Required for an organization
            management key; a workspace-scoped key defaults to its own workspace
            and gets 403 for any other.
          example: 0df9e665-d932-5740-b2c7-b52af166bc11
          format: uuid
          type: string
      required:
        - name
        - config
      type: object
    ModelAvailabilityGuardrailPolicyResponse:
      properties:
        data:
          $ref: '#/components/schemas/ModelAvailabilityGuardrailPolicy'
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
    GuardrailModelAvailabilityPolicyAuthoringConfig:
      additionalProperties: false
      example:
        allowed_models:
          - openai/gpt-4o
          - anthropic/claude-sonnet-4
        allowed_providers:
          - openai
          - anthropic
        enforce_zdr_anthropic: true
        enforce_zdr_openai: true
      properties:
        allow_provisional_providers:
          type:
            - boolean
            - 'null'
        allow_safety_retention_google:
          type:
            - boolean
            - 'null'
        allow_safety_retention_openai:
          type:
            - boolean
            - 'null'
        allow_safety_retention_other:
          type:
            - boolean
            - 'null'
        allowed_data_regions:
          items:
            type: string
          minItems: 1
          type:
            - array
            - 'null'
        allowed_models:
          items:
            type: string
          type:
            - array
            - 'null'
        allowed_providers:
          items:
            type: string
          type:
            - array
            - 'null'
        enable_free_model_publication:
          type:
            - boolean
            - 'null'
        enable_free_model_training:
          type:
            - boolean
            - 'null'
        enable_paid_model_training:
          type:
            - boolean
            - 'null'
        enforce_first_party_harness_models:
          type:
            - boolean
            - 'null'
        enforce_verified_zdr:
          type:
            - boolean
            - 'null'
        enforce_zdr:
          type:
            - boolean
            - 'null'
        enforce_zdr_anthropic:
          type:
            - boolean
            - 'null'
        enforce_zdr_google:
          type:
            - boolean
            - 'null'
        enforce_zdr_openai:
          type:
            - boolean
            - 'null'
        enforce_zdr_other:
          type:
            - boolean
            - 'null'
        enforce_zdr_xai:
          type:
            - boolean
            - 'null'
        ignored_models:
          description: >-
            Model identifiers to exclude from routing (slug or canonical_slug
            accepted). `["all"]` blocks every model wherever this policy
            applies; `all` must be the only entry.
          example:
            - openai/gpt-4o-mini
          items:
            type: string
          type:
            - array
            - 'null'
        ignored_providers:
          items:
            type: string
          type:
            - array
            - 'null'
        platform_banned_authors:
          items:
            type: string
          type:
            - array
            - 'null'
        platform_banned_models:
          items:
            type: string
          type:
            - array
            - 'null'
        platform_banned_providers:
          items:
            type: string
          type:
            - array
            - 'null'
        require_eu_data_region:
          type:
            - boolean
            - 'null'
      type: object
    ModelAvailabilityGuardrailPolicy:
      properties:
        config:
          $ref: '#/components/schemas/GuardrailModelAvailabilityPolicyConfig'
        id:
          description: Policy ID
          example: 550e8400-e29b-41d4-a716-446655440000
          format: uuid
          type: string
        name:
          description: Policy name
          example: Engineering monthly budget
          maxLength: 255
          minLength: 1
          type: string
        policy_type:
          enum:
            - model_availability
          type: string
      required:
        - id
        - name
        - policy_type
        - config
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
    GuardrailModelAvailabilityPolicyConfig:
      additionalProperties: false
      example:
        allowed_models:
          - openai/gpt-4o
          - anthropic/claude-sonnet-4
        allowed_providers:
          - openai
          - anthropic
        enforce_zdr_anthropic: true
        enforce_zdr_openai: true
      properties:
        allow_provisional_providers:
          type:
            - boolean
            - 'null'
        allow_safety_retention_google:
          type:
            - boolean
            - 'null'
        allow_safety_retention_openai:
          type:
            - boolean
            - 'null'
        allow_safety_retention_other:
          type:
            - boolean
            - 'null'
        allowed_data_regions:
          items:
            type: string
          type:
            - array
            - 'null'
        allowed_models:
          items:
            type: string
          type:
            - array
            - 'null'
        allowed_providers:
          items:
            type: string
          type:
            - array
            - 'null'
        enable_free_model_publication:
          type:
            - boolean
            - 'null'
        enable_free_model_training:
          type:
            - boolean
            - 'null'
        enable_paid_model_training:
          type:
            - boolean
            - 'null'
        enforce_first_party_harness_models:
          type:
            - boolean
            - 'null'
        enforce_verified_zdr:
          type:
            - boolean
            - 'null'
        enforce_zdr:
          type:
            - boolean
            - 'null'
        enforce_zdr_anthropic:
          type:
            - boolean
            - 'null'
        enforce_zdr_google:
          type:
            - boolean
            - 'null'
        enforce_zdr_openai:
          type:
            - boolean
            - 'null'
        enforce_zdr_other:
          type:
            - boolean
            - 'null'
        enforce_zdr_xai:
          type:
            - boolean
            - 'null'
        ignored_models:
          description: >-
            Model identifiers to exclude from routing (slug or canonical_slug
            accepted). `["all"]` blocks every model wherever this policy
            applies; `all` must be the only entry.
          example:
            - openai/gpt-4o-mini
          items:
            type: string
          type:
            - array
            - 'null'
        ignored_providers:
          items:
            type: string
          type:
            - array
            - 'null'
        platform_banned_authors:
          items:
            type: string
          type:
            - array
            - 'null'
        platform_banned_models:
          items:
            type: string
          type:
            - array
            - 'null'
        platform_banned_providers:
          items:
            type: string
          type:
            - array
            - 'null'
        require_eu_data_region:
          type:
            - boolean
            - 'null'
      type: object
  securitySchemes:
    apiKey:
      description: API key as bearer token in Authorization header
      scheme: bearer
      type: http

````
