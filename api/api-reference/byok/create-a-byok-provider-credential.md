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

# Create a BYOK provider credential

> Create a new bring-your-own-key (BYOK) provider credential. The raw key is encrypted at rest and never returned in API responses. When `workspace_id` is omitted, the credential is created in the default workspace; if that default has been deleted, the request returns a 400 and you must pass `workspace_id` explicitly. A workspace-scoped management key creates the credential in its own workspace when `workspace_id` is omitted, and any other `workspace_id` returns 403. Treat the raw key as write-only; it is never returned after creation. Use `allowed_api_key_hashes` to restrict the credential to specific OpenRouter API keys. [Management key](../../../guides/overview/auth/management-api-keys.md) required.



## OpenAPI

````yaml /openapi/openapi.yaml post /byok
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
  /byok:
    post:
      tags:
        - BYOK
      summary: Create a BYOK provider credential
      description: >-
        Create a new bring-your-own-key (BYOK) provider credential. The raw key
        is encrypted at rest and never returned in API responses. When
        `workspace_id` is omitted, the credential is created in the default
        workspace; if that default has been deleted, the request returns a 400
        and you must pass `workspace_id` explicitly. A workspace-scoped
        management key creates the credential in its own workspace when
        `workspace_id` is omitted, and any other `workspace_id` returns 403.
        Treat the raw key as write-only; it is never returned after creation.
        Use `allowed_api_key_hashes` to restrict the credential to specific
        OpenRouter API keys. [Management
        key](/docs/guides/overview/auth/management-api-keys) required.
      operationId: createBYOKKey
      requestBody:
        content:
          application/json:
            example:
              key: sk-proj-abc123...
              name: Production OpenAI Key
              provider: openai
            schema:
              $ref: '#/components/schemas/CreateBYOKKeyRequest'
        required: true
      responses:
        '201':
          content:
            application/json:
              example:
                data:
                  allowed_api_key_hashes: null
                  allowed_models: null
                  allowed_user_ids: null
                  created_at: '2025-08-24T10:30:00Z'
                  declared_region: null
                  declared_zdr: null
                  disabled: false
                  id: 11111111-2222-3333-4444-555555555555
                  is_byok_only: false
                  is_exclusive: false
                  is_fallback: false
                  is_required: false
                  label: sk-...AbCd
                  name: Production OpenAI Key
                  provider: openai
                  sort_order: 0
                  workspace_id: 550e8400-e29b-41d4-a716-446655440000
              schema:
                $ref: '#/components/schemas/CreateBYOKKeyResponse'
          description: BYOK credential created successfully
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
    CreateBYOKKeyRequest:
      example:
        key: sk-proj-abc123...
        name: Production OpenAI Key
        provider: openai
      properties:
        allowed_api_key_hashes:
          description: >-
            Optional allowlist of OpenRouter API key hashes (`api_keys.hash`)
            that may use this credential. `null` means no restriction. Must
            contain at least one hash if provided. Hashes that do not belong to
            your account return a 400; for a credential pinned to a workspace,
            so do hashes of API keys outside that workspace.
          example:
            - f01d52606dc8f0a8303a7b5cc3fa07109c2e346cec7c0a16b40de462992ce943
          items:
            pattern: ^[a-f0-9]{64}$
            type: string
          maxItems: 100
          minItems: 1
          type:
            - array
            - 'null'
        allowed_models:
          description: >-
            Optional allowlist of model slugs this credential may be used for.
            `null` means no restriction.
          example: null
          items:
            type: string
          maxItems: 100
          type:
            - array
            - 'null'
        allowed_user_ids:
          description: >-
            Optional allowlist of user IDs that may use this credential. `null`
            means no restriction.
          example: null
          items:
            type: string
          maxItems: 100
          type:
            - array
            - 'null'
        declared_region:
          description: >-
            Your declaration of the data region in which the upstream provider
            account behind this credential processes requests, used for routing
            eligibility on OpenRouter's regional hosts. `null` means undeclared
            and `global` is behaviorally identical: the credential follows the
            region OpenRouter records for the endpoint. `europe` or `us` lets
            requests to `eu.openrouter.ai` or `us.openrouter.ai` use this
            credential for that provider (private endpoints, endpoints pinned to
            another cloud region, cross-region inference profiles and video
            models are excluded). Self-declared and not verified by OpenRouter.
            For OpenAI and Fireworks the region comes from the key material (a
            `{"api_key": ..., "region": ...}` key), so the value must match the
            key's region. Among other providers, Azure accepts `europe` or `us`
            and Anthropic accepts `us` only. Defaults to the key's region for
            OpenAI and Fireworks, otherwise `null`.
          enum:
            - global
            - europe
            - us
            - null
          example: null
          type:
            - string
            - 'null'
        declared_zdr:
          description: >-
            Your declaration of whether the upstream provider account behind
            this credential has zero data retention (ZDR). `null` inherits
            OpenRouter's data policy for the provider's endpoint; `true`
            declares the account ZDR so requests that require ZDR may route to
            this credential even when the shared endpoint retains data; `false`
            declares it non-ZDR so such requests never route to it.
            Self-declared and not verified by OpenRouter. Defaults to `null`.
          example: null
          type:
            - boolean
            - 'null'
        disabled:
          description: Whether this credential should be created in a disabled state.
          example: false
          type: boolean
        is_byok_only:
          description: >-
            Whether OpenRouter's shared endpoints on this provider are removed
            for every model, including models outside `allowed_models` and after
            all of your keys for the provider fail. The provider is skipped
            instead of spending OpenRouter credits. Only valid on non-fallback
            credentials. Defaults to `false`.
          example: false
          type: boolean
        is_exclusive:
          description: >-
            Whether requests for the models this credential covers run only on
            exclusive credentials covering that model: never on another
            provider, a non-exclusive key, or OpenRouter's shared capacity.
            Every exclusive credential that covers the model and is eligible for
            the request may serve it, so two exclusive credentials with
            overlapping models share those models. Only credentials eligible for
            the request (its API key and member restrictions) count, so a
            request no exclusive credential is eligible for uses normal routing.
            A request for a model that an eligible exclusive credential covers
            returns a 404 when none of those credentials can serve it. The
            covered models are `allowed_models` when non-empty; with no or an
            empty `allowed_models`, an OpenAI, Anthropic, or Google credential
            covers every closed-weight model by that lab (for example every
            `openai/*` model except open-weight models such as
            `openai/gpt-oss-120b`, which stay on normal routing unless listed),
            and other providers must set a non-empty `allowed_models`. Only
            valid on non-fallback credentials. Defaults to `false`.
          example: false
          type: boolean
        is_fallback:
          description: >-
            Whether this credential is treated as a fallback — used only after
            non-fallback keys for the same provider have been tried. Cannot be
            combined with `is_byok_only`.
          example: false
          type: boolean
        is_required:
          description: >-
            Whether OpenRouter's shared endpoints on this provider are removed
            for the models this credential applies to (its `allowed_models`, or
            every model when `null`). Requests for those models run only on your
            keys; models outside the allowlist may still fall back to shared
            capacity on this provider. Defaults to `false`.
          example: false
          type: boolean
        key:
          description: >-
            The raw provider API key or credential. This value is encrypted at
            rest and never returned in API responses. Amazon Bedrock key JSON
            with an `authMode` field (IAM role keys) can only be added in the
            OpenRouter dashboard, which generates their external ID; this
            endpoint rejects it with a 400.
          example: sk-proj-abc123...
          minLength: 1
          type: string
        name:
          description: Optional human-readable name for the credential.
          example: Production OpenAI Key
          maxLength: 255
          type:
            - string
            - 'null'
        provider:
          $ref: '#/components/schemas/BYOKProviderSlug'
        workspace_id:
          description: >-
            Optional workspace ID to scope the credential to. When omitted, a
            workspace-scoped management key creates it in its own workspace. An
            organization management key creates it in the account's default
            workspace; if that default has been deleted, the request returns a
            400 and you must pass `workspace_id` explicitly.
          example: 550e8400-e29b-41d4-a716-446655440000
          format: uuid
          type: string
      required:
        - provider
        - key
      type: object
    CreateBYOKKeyResponse:
      example:
        data:
          allowed_api_key_hashes: null
          allowed_models: null
          allowed_user_ids: null
          created_at: '2025-08-24T10:30:00Z'
          declared_region: null
          declared_zdr: null
          disabled: false
          id: 11111111-2222-3333-4444-555555555555
          is_byok_only: false
          is_exclusive: false
          is_fallback: false
          is_required: false
          label: sk-...AbCd
          name: Production OpenAI Key
          provider: openai
          sort_order: 0
          workspace_id: 550e8400-e29b-41d4-a716-446655440000
      properties:
        data:
          allOf:
            - $ref: '#/components/schemas/BYOKKey'
            - description: The created BYOK credential.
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
    BYOKProviderSlug:
      description: >-
        The upstream provider this credential authenticates against, as a
        lowercase slug (e.g. `openai`, `anthropic`, `amazon-bedrock`).
      enum:
        - ai21
        - aion-labs
        - akashml
        - alibaba
        - amazon-bedrock
        - amazon-bedrock/claude-on-aws
        - amazon-nova
        - ambient
        - antdigital
        - anthropic
        - anthropic/2
        - anyscale
        - arcee-ai
        - assemblyai
        - atlas-cloud
        - avian
        - azure
        - baidu
        - baseten
        - black-forest-labs
        - byteplus
        - celeris
        - cerebras
        - chutes
        - cirrascale
        - clarifai
        - claude-on-aws
        - cloudflare
        - cohere
        - confidential-ai
        - coreweave
        - cosine
        - crusoe
        - darkbloom
        - databricks
        - decart
        - deepgram
        - deepinfra
        - deepseek
        - dekallm
        - digitalocean
        - doubleword
        - elevenlabs
        - fal
        - featherless
        - fireworks
        - fish-audio
        - friendli
        - gmicloud
        - google-ai-studio
        - google-vertex
        - groq
        - heygen
        - hyperbolic
        - inception
        - inceptron
        - inferact-vllm
        - inference-net
        - infermatic
        - inflection
        - inworld
        - io-net
        - ionstream
        - juice
        - krea
        - kt
        - langchain
        - liquid
        - makora
        - mancer
        - mara
        - meta
        - minimax
        - mistral
        - modal
        - modelrun
        - modular
        - moonshotai
        - morph
        - near-ai
        - nebius
        - nex-agi
        - nextbit
        - novita
        - nscale
        - nvidia
        - ollama
        - open-inference
        - openai
        - ornn
        - parallel
        - parasail
        - pareto-alpha
        - pareto-inference
        - particle-ai
        - pearl-research
        - perceptron
        - perplexity
        - phala
        - poolside
        - primalabs
        - primeintellect
        - quiver
        - recraft
        - recursive
        - reflection
        - reka
        - relace
        - respan
        - river
        - runway
        - sail-research
        - sakana
        - sakana-ai
        - sambanova
        - scaledown
        - seed
        - siliconflow
        - sourceful
        - speechify
        - stepfun
        - streamlake
        - subquadratic
        - switchpoint
        - tencent
        - tenstorrent
        - thinkingmachines
        - tinfoil
        - together
        - typesafe
        - unbiased
        - upstage
        - venice
        - voyageai
        - wafer
        - wandb
        - wandb-legacy
        - xai
        - xiaomi
        - z-ai
      example: openai
      type: string
    BYOKKey:
      example:
        allowed_api_key_hashes: null
        allowed_models: null
        allowed_user_ids: null
        created_at: '2025-08-24T10:30:00Z'
        declared_region: null
        declared_zdr: null
        disabled: false
        id: 11111111-2222-3333-4444-555555555555
        is_byok_only: false
        is_exclusive: false
        is_fallback: false
        is_required: false
        label: sk-...AbCd
        name: Production OpenAI Key
        provider: openai
        sort_order: 0
        workspace_id: 550e8400-e29b-41d4-a716-446655440000
      properties:
        allowed_api_key_hashes:
          description: >-
            Optional allowlist of OpenRouter API key hashes (`api_keys.hash`)
            that may use this credential. `null` means no restriction. Keys
            newly added to a credential pinned to a workspace must be in that
            workspace; a listed key that has since moved to another workspace
            stays listed.
          example:
            - f01d52606dc8f0a8303a7b5cc3fa07109c2e346cec7c0a16b40de462992ce943
          items:
            type: string
          maxItems: 100
          type:
            - array
            - 'null'
        allowed_models:
          description: >-
            Optional allowlist of model slugs this credential may be used for.
            `null` means no restriction.
          example: null
          items:
            type: string
          maxItems: 100
          type:
            - array
            - 'null'
        allowed_user_ids:
          description: >-
            Optional allowlist of user IDs that may use this credential. `null`
            means no restriction.
          example: null
          items:
            type: string
          maxItems: 100
          type:
            - array
            - 'null'
        created_at:
          description: ISO timestamp of when the credential was created.
          example: '2025-08-24T10:30:00Z'
          type: string
        declared_region:
          description: >-
            Your declaration of the data region in which the upstream provider
            account behind this credential processes requests, used for routing
            eligibility on OpenRouter's regional hosts. `null` means undeclared
            and `global` is behaviorally identical: the credential follows the
            region OpenRouter records for the endpoint. `europe` or `us` lets
            requests to `eu.openrouter.ai` or `us.openrouter.ai` use this
            credential for that provider (private endpoints, endpoints pinned to
            another cloud region, cross-region inference profiles and video
            models are excluded). Self-declared and not verified by OpenRouter.
            For OpenAI and Fireworks the region comes from the key material (a
            `{"api_key": ..., "region": ...}` key), so the value must match the
            key's region. Among other providers, Azure accepts `europe` or `us`
            and Anthropic accepts `us` only.
          enum:
            - global
            - europe
            - us
            - null
          example: null
          type:
            - string
            - 'null'
        declared_zdr:
          description: >-
            Your declaration of whether the upstream provider account behind
            this credential has zero data retention (ZDR). `null` inherits
            OpenRouter's data policy for the provider's endpoint; `true`
            declares the account ZDR so requests that require ZDR may route to
            this credential even when the shared endpoint retains data; `false`
            declares it non-ZDR so such requests never route to it.
            Self-declared and not verified by OpenRouter.
          example: null
          type:
            - boolean
            - 'null'
        disabled:
          description: Whether this credential is currently disabled.
          example: false
          type: boolean
        id:
          description: Stable public identifier for this BYOK credential.
          example: 11111111-2222-3333-4444-555555555555
          format: uuid
          type: string
        is_byok_only:
          description: >-
            Whether OpenRouter's shared endpoints on this provider are removed
            for every model, including models outside `allowed_models` and after
            all of your keys for the provider fail. The provider is skipped
            instead of spending OpenRouter credits. Only valid on non-fallback
            credentials.
          example: false
          type: boolean
        is_exclusive:
          description: >-
            Whether requests for the models this credential covers run only on
            exclusive credentials covering that model: never on another
            provider, a non-exclusive key, or OpenRouter's shared capacity.
            Every exclusive credential that covers the model and is eligible for
            the request may serve it, so two exclusive credentials with
            overlapping models share those models. Only credentials eligible for
            the request (its API key and member restrictions) count, so a
            request no exclusive credential is eligible for uses normal routing.
            A request for a model that an eligible exclusive credential covers
            returns a 404 when none of those credentials can serve it. The
            covered models are `allowed_models` when non-empty; with no or an
            empty `allowed_models`, an OpenAI, Anthropic, or Google credential
            covers every closed-weight model by that lab (for example every
            `openai/*` model except open-weight models such as
            `openai/gpt-oss-120b`, which stay on normal routing unless listed),
            and other providers must set a non-empty `allowed_models`. Only
            valid on non-fallback credentials.
          example: false
          type: boolean
        is_fallback:
          description: >-
            Whether this credential is treated as a fallback — used only after
            non-fallback keys for the same provider have been tried. Cannot be
            combined with `is_byok_only`.
          example: false
          type: boolean
        is_required:
          description: >-
            Whether OpenRouter's shared endpoints on this provider are removed
            for the models this credential applies to (its `allowed_models`, or
            every model when `null`). Requests for those models run only on your
            keys; models outside the allowlist may still fall back to shared
            capacity on this provider.
          example: false
          type: boolean
        label:
          description: >-
            Short masked snippet of the key (e.g. the first/last few characters)
            used to identify it in the UI.
          example: sk-...AbCd
          type: string
        name:
          description: Optional human-readable name for the credential.
          example: Production OpenAI Key
          type:
            - string
            - 'null'
        provider:
          $ref: '#/components/schemas/BYOKProviderSlug'
        sort_order:
          description: >-
            Position within the provider — credentials are tried in ascending
            sort order.
          example: 0
          type: integer
        workspace_id:
          description: >-
            The workspace this credential is scoped to, or `null` when it is
            global — usable across every workspace in the account. A `null`
            value does not mean the default workspace.
          example: 550e8400-e29b-41d4-a716-446655440000
          format: uuid
          type:
            - string
            - 'null'
      required:
        - id
        - provider
        - workspace_id
        - label
        - disabled
        - is_fallback
        - is_required
        - is_byok_only
        - is_exclusive
        - declared_zdr
        - declared_region
        - allowed_models
        - allowed_api_key_hashes
        - allowed_user_ids
        - sort_order
        - created_at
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
