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

# Update organization settings

> Update the settings of the organization associated with the authenticated management key. [Management key](../../../guides/overview/auth/management-api-keys.md) required.



## OpenAPI

````yaml /openapi/openapi.yaml patch /organization/settings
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
  /organization/settings:
    patch:
      tags:
        - Organization
      summary: Update organization settings
      description: >-
        Update the settings of the organization associated with the
        authenticated management key. [Management
        key](/docs/guides/overview/auth/management-api-keys) required.
      operationId: updateOrganizationSettings
      requestBody:
        content:
          application/json:
            example:
              is_filtered_model_catalog_enabled: true
            schema:
              $ref: '#/components/schemas/UpdateOrganizationSettingsRequest'
        required: true
      responses:
        '200':
          content:
            application/json:
              example:
                data:
                  api_key_tag_policy:
                    is_admin_defined_keys_only: false
                    is_tags_required_on_new_keys: true
                    required_tag_keys:
                      - team
                  id: org_2dHFtVWx2n56w6HkM0000000000
                  is_filtered_model_catalog_enabled: true
              schema:
                properties:
                  data:
                    $ref: '#/components/schemas/OrganizationSettings'
                required:
                  - data
                type: object
          description: Organization settings updated successfully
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
    UpdateOrganizationSettingsRequest:
      additionalProperties: false
      description: Fields to update. Omitted fields keep their value; send at least one.
      example:
        api_key_tag_policy:
          is_admin_defined_keys_only: true
          is_tags_required_on_new_keys: true
          required_tag_keys:
            - team
      properties:
        api_key_tag_policy:
          $ref: '#/components/schemas/ApiKeyTagPolicyRequest'
        is_filtered_model_catalog_enabled:
          description: >-
            When true, the signed-in dashboard lists only the models the
            organization can use. `GET /api/v1/models` called with an API key
            always returns only the models that key can use, whatever this
            setting says; anonymous requests receive the public catalog.
          example: true
          type: boolean
      type: object
    OrganizationSettings:
      example:
        api_key_tag_policy:
          is_admin_defined_keys_only: false
          is_tags_required_on_new_keys: true
          required_tag_keys:
            - team
        id: org_2dHFtVWx2n56w6HkM0000000000
        is_filtered_model_catalog_enabled: true
      properties:
        api_key_tag_policy:
          $ref: '#/components/schemas/ApiKeyTagPolicy'
        id:
          description: ID of the organization the settings belong to
          example: org_2dHFtVWx2n56w6HkM0000000000
          type: string
        is_filtered_model_catalog_enabled:
          description: >-
            When true, the signed-in dashboard lists only the models the
            organization can use. `GET /api/v1/models` called with an API key
            always returns only the models that key can use, whatever this
            setting says; anonymous requests receive the public catalog.
          example: true
          type: boolean
      required:
        - id
        - is_filtered_model_catalog_enabled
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
    ApiKeyTagPolicyRequest:
      additionalProperties: false
      description: >-
        Rules for the tags on every API key in the organization. Each
        workspace's own rules apply on top. Present only when the management key
        can view organization settings. Replaced as a whole: send every field. A
        policy that some workspace could not meet returns 400.
      example:
        is_admin_defined_keys_only: false
        is_tags_required_on_new_keys: true
        required_tag_keys:
          - team
      properties:
        is_admin_defined_keys_only:
          description: >-
            When true, members may tag API keys only with tag keys that already
            exist: those defined in `/api/v1/api-key-tags` and those already set
            on one of the organization's API keys.
          example: false
          type: boolean
        is_tags_required_on_new_keys:
          description: >-
            When true, every new API key must carry at least one tag, plus each
            key in `required_tag_keys`.
          example: true
          type: boolean
        required_tag_keys:
          description: >-
            Tag keys every new API key must carry with a non-empty value,
            lowercased; a tag with the key but no value does not count. Applies
            only while `is_tags_required_on_new_keys` is true. At most 5,
            including the organization's own required keys.
          example:
            - team
          items:
            type: string
          maxItems: 5
          type: array
      required:
        - is_tags_required_on_new_keys
        - required_tag_keys
        - is_admin_defined_keys_only
      type: object
    ApiKeyTagPolicy:
      description: >-
        Rules for the tags on every API key in the organization. Each
        workspace's own rules apply on top. Present only when the management key
        can view organization settings.
      example:
        is_admin_defined_keys_only: false
        is_tags_required_on_new_keys: true
        required_tag_keys:
          - team
      properties:
        is_admin_defined_keys_only:
          description: >-
            When true, members may tag API keys only with tag keys that already
            exist: those defined in `/api/v1/api-key-tags` and those already set
            on one of the organization's API keys.
          example: false
          type: boolean
        is_tags_required_on_new_keys:
          description: >-
            When true, every new API key must carry at least one tag, plus each
            key in `required_tag_keys`.
          example: true
          type: boolean
        required_tag_keys:
          description: >-
            Tag keys every new API key must carry with a non-empty value,
            lowercased; a tag with the key but no value does not count. Applies
            only while `is_tags_required_on_new_keys` is true. At most 5,
            including the organization's own required keys.
          example:
            - team
          items:
            type: string
          maxItems: 5
          type: array
      required:
        - is_tags_required_on_new_keys
        - required_tag_keys
        - is_admin_defined_keys_only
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
