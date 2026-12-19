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

# List all embeddings models

> Returns a list of all available embeddings models and their properties



## OpenAPI

````yaml /openapi/openapi.yaml get /embeddings/models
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
  /embeddings/models:
    get:
      tags:
        - Embeddings
      summary: List all embeddings models
      description: Returns a list of all available embeddings models and their properties
      operationId: listEmbeddingsModels
      parameters:
        - description: >-
            Number of records to skip for pagination. When both offset and limit
            are omitted, the full list is returned
          in: query
          name: offset
          required: false
          schema:
            default: 0
            description: >-
              Number of records to skip for pagination. When both offset and
              limit are omitted, the full list is returned
            example: 0
            minimum: 0
            type:
              - integer
              - 'null'
        - description: >-
            Maximum number of records to return (max 1000). When both offset and
            limit are omitted, the full list is returned
          in: query
          name: limit
          required: false
          schema:
            default: 500
            description: >-
              Maximum number of records to return (max 1000). When both offset
              and limit are omitted, the full list is returned
            example: 500
            maximum: 1000
            minimum: 1
            type: integer
      responses:
        '200':
          content:
            application/json:
              example:
                data:
                  - architecture:
                      input_modalities:
                        - text
                      instruct_type: null
                      modality: text->embeddings
                      output_modalities:
                        - embeddings
                      tokenizer: GPT
                    canonical_slug: openai/text-embedding-3-small
                    context_length: 8192
                    created: 1692901234
                    default_parameters: null
                    description: OpenAI text embedding model optimized for performance.
                    endpoints:
                      - /api/v1/embeddings
                    expiration_date: null
                    id: openai/text-embedding-3-small
                    input_modalities:
                      - supported_inputs:
                          max_context_length:
                            unit: token
                            value: 8192
                        type: text
                    is_open_weight: false
                    knowledge_cutoff: null
                    links:
                      details: /api/v1/models/openai/text-embedding-3-small/endpoints
                    name: Text Embedding 3 Small
                    output_modalities:
                      - supported_parameters:
                          encoding_format:
                            type: enum
                            values:
                              - float
                              - base64
                        type: embeddings
                    per_request_limits: null
                    pricing:
                      completion: '0'
                      image: '0'
                      prompt: '0.00000002'
                      request: '0'
                    supported_parameters: []
                    supported_voices: null
                    top_provider:
                      context_length: 8192
                      is_moderated: false
                      max_completion_tokens: null
              schema:
                $ref: '#/components/schemas/EmbeddingsModelsListResponse'
          description: Returns a list of embeddings models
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
    EmbeddingsModelsListResponse:
      allOf:
        - $ref: '#/components/schemas/ModelsListResponse'
        - properties:
            data:
              description: List of embeddings models
              items:
                $ref: '#/components/schemas/EmbeddingsModel'
              type: array
          type: object
      description: List of embeddings models available through the embeddings API
      example:
        data:
          - architecture:
              input_modalities:
                - text
              instruct_type: null
              modality: text->embeddings
              output_modalities:
                - embeddings
              tokenizer: GPT
            canonical_slug: openai/text-embedding-3-small
            context_length: 8192
            created: 1692901234
            default_parameters: null
            description: OpenAI text embedding model optimized for performance.
            endpoints:
              - /api/v1/embeddings
            expiration_date: null
            id: openai/text-embedding-3-small
            input_modalities:
              - supported_inputs:
                  max_context_length:
                    unit: token
                    value: 8192
                type: text
            is_open_weight: false
            knowledge_cutoff: null
            links:
              details: /api/v1/models/openai/text-embedding-3-small/endpoints
            name: Text Embedding 3 Small
            output_modalities:
              - supported_parameters:
                  encoding_format:
                    type: enum
                    values:
                      - float
                      - base64
                type: embeddings
            per_request_limits: null
            pricing:
              completion: '0'
              image: '0'
              prompt: '0.00000002'
              request: '0'
            supported_parameters: []
            supported_voices: null
            top_provider:
              context_length: 8192
              is_moderated: false
              max_completion_tokens: null
        links:
          next: null
        total_count: 1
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
    ModelsListResponse:
      description: List of available models
      example:
        data:
          - architecture:
              input_modalities:
                - text
              instruct_type: chatml
              modality: text->text
              output_modalities:
                - text
              tokenizer: GPT
            canonical_slug: openai/gpt-4
            context_length: 8192
            created: 1692901234
            default_parameters: null
            description: >-
              GPT-4 is a large multimodal model that can solve difficult
              problems with greater accuracy.
            endpoints:
              - /api/v1/chat/completions
              - /api/v1/completions
              - /api/v1/messages
              - /api/v1/responses
            expiration_date: null
            id: openai/gpt-4
            is_open_weight: false
            knowledge_cutoff: null
            links:
              details: /api/v1/models/openai/gpt-4/endpoints
            name: GPT-4
            per_request_limits: null
            pricing:
              completion: '0.00006'
              image: '0'
              prompt: '0.00003'
              request: '0'
            supported_parameters:
              - temperature
              - top_p
              - max_tokens
            supported_voices: null
            top_provider:
              context_length: 8192
              is_moderated: true
              max_completion_tokens: 4096
        links:
          next: /api/v1/models?offset=500&limit=500
        total_count: 150
      properties:
        data:
          $ref: '#/components/schemas/ModelsListResponseData'
        links:
          description: Pagination links
          properties:
            next:
              description: >-
                URL for the next page of results, or null if this is the last
                page
              example: /api/v1/models?offset=500&limit=500
              type:
                - string
                - 'null'
          required:
            - next
          type: object
        total_count:
          description: Total number of models matching the query
          example: 150
          type: integer
      required:
        - data
        - total_count
        - links
      type: object
    EmbeddingsModel:
      allOf:
        - $ref: '#/components/schemas/Model'
        - properties:
            input_modalities:
              description: >-
                Typed inputs the model accepts, following the Models API V2
                document. The text input carries the context length.
              items:
                $ref: '#/components/schemas/ModelInputModalityV2'
              minItems: 1
              type: array
            output_modalities:
              description: >-
                Typed outputs with the request fields each accepts, following
                the Models API V2 document. Pricing stays in `pricing`.
              items:
                $ref: '#/components/schemas/ModelOutputModalityV2'
              minItems: 1
              type: array
          type: object
      description: An embeddings model available on OpenRouter
      example:
        architecture:
          input_modalities:
            - text
          instruct_type: null
          modality: text->embeddings
          output_modalities:
            - embeddings
          tokenizer: GPT
        canonical_slug: openai/text-embedding-3-small
        context_length: 8192
        created: 1692901234
        default_parameters: null
        description: OpenAI text embedding model optimized for performance.
        endpoints:
          - /api/v1/embeddings
        expiration_date: null
        id: openai/text-embedding-3-small
        input_modalities:
          - supported_inputs:
              max_context_length:
                unit: token
                value: 8192
            type: text
        is_open_weight: false
        knowledge_cutoff: null
        links:
          details: /api/v1/models/openai/text-embedding-3-small/endpoints
        name: Text Embedding 3 Small
        output_modalities:
          - supported_parameters:
              encoding_format:
                type: enum
                values:
                  - float
                  - base64
            type: embeddings
        per_request_limits: null
        pricing:
          completion: '0'
          image: '0'
          prompt: '0.00000002'
          request: '0'
        supported_parameters: []
        supported_voices: null
        top_provider:
          context_length: 8192
          is_moderated: false
          max_completion_tokens: null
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
    ModelsListResponseData:
      description: List of available models
      example:
        - architecture:
            input_modalities:
              - text
            instruct_type: chatml
            modality: text->text
            output_modalities:
              - text
            tokenizer: GPT
          canonical_slug: openai/gpt-4
          context_length: 8192
          created: 1692901234
          default_parameters: null
          description: >-
            GPT-4 is a large multimodal model that can solve difficult problems
            with greater accuracy.
          endpoints:
            - /api/v1/chat/completions
            - /api/v1/completions
            - /api/v1/messages
            - /api/v1/responses
          expiration_date: null
          id: openai/gpt-4
          is_open_weight: false
          knowledge_cutoff: null
          links:
            details: /api/v1/models/openai/gpt-4/endpoints
          name: GPT-4
          per_request_limits: null
          pricing:
            completion: '0.00006'
            image: '0'
            prompt: '0.00003'
            request: '0'
          supported_parameters:
            - temperature
            - top_p
            - max_tokens
          supported_voices: null
          top_provider:
            context_length: 8192
            is_moderated: true
            max_completion_tokens: 4096
      items:
        $ref: '#/components/schemas/Model'
      type: array
    Model:
      description: Information about an AI model available on OpenRouter
      example:
        architecture:
          input_modalities:
            - text
          instruct_type: chatml
          modality: text->text
          output_modalities:
            - text
          tokenizer: GPT
        canonical_slug: openai/gpt-4
        context_length: 8192
        created: 1692901234
        default_parameters: null
        description: >-
          GPT-4 is a large multimodal model that can solve difficult problems
          with greater accuracy.
        endpoints:
          - /api/v1/chat/completions
          - /api/v1/completions
          - /api/v1/messages
          - /api/v1/responses
        expiration_date: null
        id: openai/gpt-4
        is_open_weight: false
        knowledge_cutoff: null
        links:
          details: /api/v1/models/openai/gpt-4/endpoints
        name: GPT-4
        per_request_limits: null
        pricing:
          completion: '0.00006'
          image: '0'
          prompt: '0.00003'
          request: '0'
        supported_parameters:
          - temperature
          - top_p
          - max_tokens
        supported_voices: null
        top_provider:
          context_length: 8192
          is_moderated: true
          max_completion_tokens: 4096
      properties:
        alias_target:
          $ref: '#/components/schemas/ModelAliasTarget'
        architecture:
          $ref: '#/components/schemas/ModelArchitecture'
        benchmarks:
          $ref: '#/components/schemas/ModelBenchmarks'
        canonical_slug:
          description: Canonical slug for the model
          example: openai/gpt-4
          type: string
        context_length:
          description: Maximum context length in tokens
          example: 8192
          type:
            - integer
            - 'null'
        created:
          description: Unix timestamp of when the model was created
          example: 1692901234
          type: integer
        default_parameters:
          $ref: '#/components/schemas/DefaultParameters'
        description:
          description: Description of the model
          example: >-
            GPT-4 is a large multimodal model that can solve difficult problems
            with greater accuracy.
          type: string
        endpoints:
          description: >-
            Request API paths that serve this model, derived from the same
            modality and adapter rules the routers use. A model served only
            through an alpha surface lists only that path.
          example:
            - /api/v1/chat/completions
            - /api/v1/completions
            - /api/v1/messages
            - /api/v1/responses
          items:
            type: string
          type: array
        expiration_date:
          description: >-
            The date after which the model may be removed. ISO 8601 date string
            (YYYY-MM-DD) or null if no expiration.
          example: '2025-06-01'
          type:
            - string
            - 'null'
        hugging_face_id:
          description: Hugging Face model identifier, if applicable
          example: microsoft/DialoGPT-medium
          type:
            - string
            - 'null'
        id:
          description: Unique identifier for the model
          example: openai/gpt-4
          type: string
        is_open_weight:
          description: >-
            Whether the model has publicly released weights. A preset reports
            true only when every listed model is known to be open-weight;
            routing presets report false.
          example: false
          type: boolean
        knowledge_cutoff:
          description: >-
            The date up to which the model was trained on data. ISO 8601 date
            string (YYYY-MM-DD) or null if unknown.
          example: '2024-10-01'
          type:
            - string
            - 'null'
        links:
          $ref: '#/components/schemas/ModelLinks'
        name:
          description: Display name of the model
          example: GPT-4
          type: string
        per_request_limits:
          $ref: '#/components/schemas/PerRequestLimits'
        pricing:
          $ref: '#/components/schemas/PublicPricing'
        reasoning:
          $ref: '#/components/schemas/ModelReasoning'
        supported_parameters:
          description: List of supported parameters for this model
          items:
            $ref: '#/components/schemas/Parameter'
          type: array
        supported_voices:
          description: >-
            List of supported voice identifiers for TTS models. Null for non-TTS
            models.
          example: null
          items:
            type: string
          type:
            - array
            - 'null'
        top_provider:
          $ref: '#/components/schemas/TopProviderInfo'
      required:
        - id
        - canonical_slug
        - name
        - created
        - pricing
        - context_length
        - architecture
        - top_provider
        - per_request_limits
        - supported_parameters
        - default_parameters
        - supported_voices
        - links
        - endpoints
      type: object
    ModelInputModalityV2:
      oneOf:
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            supported_inputs:
              additionalProperties: false
              properties:
                max_context_length:
                  additionalProperties: false
                  properties:
                    unit:
                      enum:
                        - second
                        - pixel
                        - byte
                        - token
                        - character
                      type: string
                    value:
                      minimum: 1
                      type: integer
                  required:
                    - value
                  type: object
                max_prompt_length:
                  additionalProperties: false
                  properties:
                    unit:
                      enum:
                        - second
                        - pixel
                        - byte
                        - token
                        - character
                      type: string
                    value:
                      minimum: 1
                      type: integer
                  required:
                    - value
                  type: object
              type: object
            type:
              enum:
                - text
              type: string
          required:
            - type
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            supported_inputs:
              additionalProperties: false
              properties:
                detail_levels:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - auto
                          - low
                          - high
                          - original
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
                formats:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - image/png
                          - image/jpeg
                          - image/webp
                          - image/gif
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
                max_content_size_bytes:
                  additionalProperties: false
                  properties:
                    unit:
                      enum:
                        - second
                        - pixel
                        - byte
                        - token
                        - character
                      type: string
                    value:
                      minimum: 1
                      type: integer
                  required:
                    - value
                  type: object
                references:
                  additionalProperties: false
                  properties:
                    max:
                      type: integer
                    min:
                      type: integer
                    type:
                      enum:
                        - integer
                      type: string
                    unit:
                      enum:
                        - second
                        - pixel
                        - byte
                        - token
                        - character
                      type: string
                  required:
                    - type
                  type: object
                role:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - reference
                          - first_frame
                          - last_frame
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
                sources:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - url
                          - base64
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
              type: object
            type:
              enum:
                - image
              type: string
          required:
            - type
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            supported_inputs:
              additionalProperties: false
              properties:
                formats:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - video/mp4
                          - video/webm
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
                max_content_size_bytes:
                  additionalProperties: false
                  properties:
                    unit:
                      enum:
                        - second
                        - pixel
                        - byte
                        - token
                        - character
                      type: string
                    value:
                      minimum: 1
                      type: integer
                  required:
                    - value
                  type: object
                max_duration_seconds:
                  additionalProperties: false
                  properties:
                    unit:
                      enum:
                        - second
                        - pixel
                        - byte
                        - token
                        - character
                      type: string
                    value:
                      exclusiveMinimum: 0
                      minimum: 0
                      type: number
                  required:
                    - value
                  type: object
                sources:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - url
                          - base64
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
              type: object
            type:
              enum:
                - video
              type: string
          required:
            - type
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            supported_inputs:
              additionalProperties: false
              properties:
                formats:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - audio/wav
                          - audio/mpeg
                          - audio/pcm
                          - audio/pcmu
                          - audio/pcma
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
                max_content_size_bytes:
                  additionalProperties: false
                  properties:
                    unit:
                      enum:
                        - second
                        - pixel
                        - byte
                        - token
                        - character
                      type: string
                    value:
                      minimum: 1
                      type: integer
                  required:
                    - value
                  type: object
                max_duration_seconds:
                  additionalProperties: false
                  properties:
                    unit:
                      enum:
                        - second
                        - pixel
                        - byte
                        - token
                        - character
                      type: string
                    value:
                      exclusiveMinimum: 0
                      minimum: 0
                      type: number
                  required:
                    - value
                  type: object
                sources:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - url
                          - base64
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
              type: object
            type:
              enum:
                - audio
              type: string
          required:
            - type
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            supported_inputs:
              additionalProperties: false
              properties:
                formats:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - application/pdf
                          - text/plain
                          - text/markdown
                          - text/html
                          - text/csv
                          - application/json
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
                max_content_size_bytes:
                  additionalProperties: false
                  properties:
                    unit:
                      enum:
                        - second
                        - pixel
                        - byte
                        - token
                        - character
                      type: string
                    value:
                      minimum: 1
                      type: integer
                  required:
                    - value
                  type: object
                references:
                  additionalProperties: false
                  properties:
                    max:
                      type: integer
                    min:
                      type: integer
                    type:
                      enum:
                        - integer
                      type: string
                    unit:
                      enum:
                        - second
                        - pixel
                        - byte
                        - token
                        - character
                      type: string
                  required:
                    - type
                  type: object
                sources:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - url
                          - base64
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
              type: object
            type:
              enum:
                - file
              type: string
          required:
            - type
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            supported_inputs:
              additionalProperties: false
              properties:
                assets:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - png
                          - jpg
                          - jpeg
                          - webp
                          - pdf
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
                media_parts:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - image_url
                          - input_audio
                          - video_url
                          - file
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
                state:
                  additionalProperties: false
                  properties:
                    type:
                      enum:
                        - enum
                      type: string
                    values:
                      items:
                        enum:
                          - string
                          - object
                          - array
                        type: string
                      type: array
                  required:
                    - type
                    - values
                  type: object
              type: object
            type:
              enum:
                - decisions
              type: string
          required:
            - type
          type: object
    ModelOutputModalityV2:
      oneOf:
        - additionalProperties: false
          properties:
            max_length:
              additionalProperties: false
              properties:
                unit:
                  enum:
                    - second
                    - pixel
                    - byte
                    - token
                    - character
                  type: string
                value:
                  minimum: 1
                  type: integer
              required:
                - value
              type: object
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            streaming:
              type: boolean
            supported_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            type:
              enum:
                - text
              type: string
          required:
            - type
            - supported_parameters
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            streaming:
              type: boolean
            supported_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            type:
              enum:
                - image
              type: string
          required:
            - type
            - supported_parameters
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            streaming:
              type: boolean
            supported_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            type:
              enum:
                - video
              type: string
          required:
            - type
            - supported_parameters
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            streaming:
              type: boolean
            supported_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            type:
              enum:
                - speech
              type: string
          required:
            - type
            - supported_parameters
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            streaming:
              type: boolean
            supported_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            type:
              enum:
                - transcription
              type: string
          required:
            - type
            - supported_parameters
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            supported_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            type:
              enum:
                - embeddings
              type: string
          required:
            - type
            - supported_parameters
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            supported_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            type:
              enum:
                - rerank
              type: string
          required:
            - type
            - supported_parameters
          type: object
        - additionalProperties: false
          properties:
            max_choice_options:
              minimum: 1
              type: integer
            max_score_levels:
              minimum: 1
              type: integer
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            supported_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            type:
              enum:
                - decisions
              type: string
          required:
            - type
            - supported_parameters
          type: object
        - additionalProperties: false
          properties:
            passthrough_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            streaming:
              type: boolean
            supported_parameters:
              additionalProperties:
                $ref: '#/components/schemas/ParameterDescriptor'
              type: object
            type:
              enum:
                - audio
              type: string
          required:
            - type
            - supported_parameters
          type: object
    ModelAliasTarget:
      description: Concrete model targeted by this tilde-latest alias, when applicable
      example:
        name: Claude Sonnet 4.5
        slug: anthropic/claude-sonnet-4.5
      properties:
        name:
          description: Human-readable name of the concrete model targeted by this alias
          type: string
        slug:
          description: >-
            Routable model ID of the concrete target, matching that model row's
            id
          type: string
      required:
        - slug
        - name
      type: object
    ModelArchitecture:
      description: Model architecture information
      example:
        input_modalities:
          - text
        instruct_type: chatml
        modality: text->text
        output_modalities:
          - text
        tokenizer: GPT
      properties:
        input_modalities:
          description: Supported input modalities
          items:
            $ref: '#/components/schemas/InputModality'
          type: array
        instruct_type:
          $ref: '#/components/schemas/InstructType'
        modality:
          description: Primary modality of the model
          example: text->text
          type:
            - string
            - 'null'
        output_modalities:
          description: Supported output modalities
          items:
            $ref: '#/components/schemas/OutputModality'
          type: array
        tokenizer:
          $ref: '#/components/schemas/ModelGroup'
      required:
        - modality
        - input_modalities
        - output_modalities
      type: object
    ModelBenchmarks:
      description: >-
        Third-party benchmark rankings for this model. Omitted when no benchmark
        data is available.
      example:
        artificial_analysis:
          agentic_index: null
          coding_agent_index: 64.2
          coding_index: null
          cyber_index: 36.4
          decision_index: 75.7
          economics_index: 57.2
          engineering_index: 60.4
          finance_and_accounting_index: 58.1
          healthcare_and_medical_index: 56.9
          intelligence_index: 71.4
          legal_index: 52.3
          multilingual_index: 82
          openness_index: 33.3
          strategy_and_ops_index: 61.7
        design_arena:
          - arena: models
            category: website
            elo: 1385.2
            rank: 5
            win_rate: 62.5
      properties:
        artificial_analysis:
          $ref: '#/components/schemas/AABenchmarkEntry'
        design_arena:
          description: Design Arena ELO rankings across arena+category pairs.
          example:
            - arena: models
              category: website
              elo: 1385.2
              rank: 5
              win_rate: 62.5
          items:
            $ref: '#/components/schemas/DABenchmarkEntry'
          type: array
      required:
        - design_arena
      type: object
    DefaultParameters:
      additionalProperties: false
      description: Default parameters for this model
      example:
        frequency_penalty: 0
        presence_penalty: 0
        repetition_penalty: 1
        temperature: 0.7
        top_k: 0
        top_p: 0.9
      properties:
        frequency_penalty:
          format: double
          type:
            - number
            - 'null'
        presence_penalty:
          format: double
          type:
            - number
            - 'null'
        repetition_penalty:
          format: double
          type:
            - number
            - 'null'
        temperature:
          format: double
          type:
            - number
            - 'null'
        top_k:
          type:
            - integer
            - 'null'
        top_p:
          format: double
          type:
            - number
            - 'null'
      type:
        - object
        - 'null'
    ModelLinks:
      description: Related API endpoints and resources for this model.
      example:
        details: /api/v1/models/openai/gpt-5.4/endpoints
      properties:
        details:
          description: URL for the model details/endpoints API
          example: /api/v1/models/openai/gpt-5.4/endpoints
          type: string
      required:
        - details
      type: object
    PerRequestLimits:
      description: Per-request token limits
      example:
        completion_tokens: 1000
        prompt_tokens: 1000
      properties:
        completion_tokens:
          description: Maximum completion tokens per request
          example: 1000
          type: number
        prompt_tokens:
          description: Maximum prompt tokens per request
          example: 1000
          type: number
      required:
        - prompt_tokens
        - completion_tokens
      type:
        - object
        - 'null'
    PublicPricing:
      description: >-
        Pricing information for the model. A prompt and completion of "-1" mean
        the model has no fixed price of its own: routers such as openrouter/auto
        bill each request at the prices of the models they call.
      example:
        completion: '0.00006'
        image: '0'
        prompt: '0.00003'
        request: '0'
      properties:
        audio:
          description: Price in USD per audio input token
          type: string
        audio_output:
          description: Price in USD per audio output token
          type: string
        completion:
          description: Price in USD per token for completion (output) generation
          type: string
        discount:
          description: >-
            Fractional discount applied to this endpoint's pricing; the price is
            multiplied by (1 - discount) (0 = no discount, 1 = free)
          format: double
          type: number
        image:
          description: Price in USD per input image
          type: string
        image_output:
          description: Price in USD per output image
          type: string
        image_token:
          description: Price in USD per image token
          type: string
        input_audio_cache:
          description: Price in USD per cached audio input token
          type: string
        input_cache_read:
          description: Price in USD per cached input token (read)
          type: string
        input_cache_write:
          description: >-
            Price per cache-write token, in USD per token. For providers with
            multiple cache TTLs (e.g. Anthropic), this is the default (5-minute)
            cache-write rate.
          type: string
        input_cache_write_1h:
          description: >-
            Price per 1-hour cache-write token, in USD per token. Only present
            for providers that price an extended (1-hour) cache TTL separately,
            such as Anthropic.
          type: string
        internal_reasoning:
          description: Price in USD per internal reasoning token
          type: string
        overrides:
          description: >-
            Conditional overrides of the base pricing (e.g. long-context or
            time-based pricing). An entry applies when all of its condition
            fields (e.g. min_prompt_tokens, or the utc_start/utc_end time
            window) match the request; applicable entries without
            min_prompt_tokens apply in order, then only the applicable entry
            with the highest min_prompt_tokens; price keys absent from an entry
            inherit the base price. The top-level pricing keys always reflect
            the price that applies under default conditions.
          items:
            $ref: '#/components/schemas/PricingOverride'
          type: array
        prompt:
          description: Price in USD per token for prompt (input) processing
          type: string
        request:
          description: >-
            Price in USD per request. For rerank endpoints priced by search
            unit, this is the price in USD per search unit. How search units are
            counted depends on the provider. For Amazon Bedrock rerank,
            OpenRouter counts 500-token chunks (512-token chunks for Amazon
            Rerank) based on the estimated token count of each query-document
            pair, with up to 100 chunks per search unit.
          type: string
        web_search:
          description: Price in USD per web search
          type: string
      required:
        - prompt
        - completion
      type: object
    ModelReasoning:
      description: >-
        Reasoning effort configuration. Omitted for non-reasoning models and
        dynamic router models.
      example:
        default_effort: medium
        default_enabled: true
        mandatory: false
        supported_efforts:
          - high
          - medium
          - low
          - minimal
      properties:
        default_effort:
          allOf:
            - $ref: '#/components/schemas/ReasoningEffort'
            - description: >-
                Default reasoning effort when the client enables reasoning
                without specifying effort. Maps to `reasoning.effort` in chat
                requests. When `"none"`, prefer omitting effort unless the user
                explicitly disables reasoning.
        default_enabled:
          description: >-
            Default reasoning enabled state when the client does not set
            `reasoning.enabled`.
          type: boolean
        mandatory:
          description: >-
            When true, reasoning cannot be disabled and effort "none" is
            rejected.
          type: boolean
        persistent:
          description: >-
            Present and `true` when the model supports Persistent reasoning in
            Codex. This is a separate mode, not a `reasoning.effort` value.
          type: boolean
        supported_efforts:
          description: >-
            Allowed reasoning effort values for this model, in descending effort
            order (highest first). Null means no allowlist — all gateway effort
            values are accepted.
          items:
            $ref: '#/components/schemas/ReasoningEffort'
          type:
            - array
            - 'null'
        supports_max_tokens:
          description: >-
            Present and `true` when the model accepts `reasoning.max_tokens` in
            requests (Anthropic-style) instead of or in addition to
            `reasoning.effort`. Omitted otherwise.
          type: boolean
      required:
        - mandatory
      type: object
    Parameter:
      enum:
        - temperature
        - top_p
        - top_k
        - min_p
        - top_a
        - frequency_penalty
        - presence_penalty
        - repetition_penalty
        - max_tokens
        - max_completion_tokens
        - logit_bias
        - logprobs
        - top_logprobs
        - prediction
        - seed
        - response_format
        - structured_outputs
        - strict_tool_schemas
        - stop
        - tools
        - tool_choice
        - parallel_tool_calls
        - include_reasoning
        - reasoning
        - reasoning_effort
        - web_search_options
        - verbosity
      example: temperature
      type: string
    TopProviderInfo:
      description: Information about the top provider for this model
      example:
        context_length: 8192
        is_moderated: true
        max_completion_tokens: 4096
      properties:
        context_length:
          description: Context length from the top provider
          example: 8192
          type:
            - integer
            - 'null'
        is_moderated:
          description: Whether the top provider moderates content
          example: true
          type: boolean
        max_completion_tokens:
          description: >-
            Maximum completion tokens from the top provider. Input and output
            tokens share the context window, so the effective maximum output for
            a request is further limited by the context remaining after input
            tokens.
          example: 4096
          type:
            - integer
            - 'null'
      required:
        - is_moderated
      type: object
    ParameterDescriptor:
      additionalProperties: false
      description: >-
        A request parameter descriptor: `type` is range, integer, boolean, enum,
        array, object or unknown, with the constraint fields of that type.
      properties:
        default:
          oneOf:
            - type: string
            - type: number
            - type: boolean
        items:
          $ref: '#/components/schemas/ParameterDescriptor'
        max:
          type: number
        max_items:
          minimum: 1
          type: integer
        min:
          type: number
        properties:
          additionalProperties:
            $ref: '#/components/schemas/ParameterDescriptor'
          type: object
        type:
          enum:
            - range
            - integer
            - boolean
            - enum
            - array
            - object
            - unknown
          type: string
        unit:
          enum:
            - second
            - pixel
            - byte
            - token
            - character
          type: string
        values:
          items:
            oneOf:
              - type: string
              - type: number
          type: array
      required:
        - type
      type: object
    InputModality:
      enum:
        - text
        - image
        - file
        - audio
        - video
      example: text
      type: string
    InstructType:
      description: Instruction format type
      enum:
        - none
        - airoboros
        - alpaca
        - alpaca-modif
        - chatml
        - claude
        - code-llama
        - gemma
        - llama2
        - llama3
        - mistral
        - nemotron
        - neural
        - openchat
        - phi3
        - rwkv
        - vicuna
        - zephyr
        - deepseek-r1
        - deepseek-v3.1
        - qwq
        - qwen3
        - null
      example: chatml
      type:
        - string
        - 'null'
    OutputModality:
      enum:
        - text
        - image
        - embeddings
        - audio
        - video
        - rerank
        - decisions
        - speech
        - transcription
      example: text
      type: string
    ModelGroup:
      description: Tokenizer type used by the model
      enum:
        - Router
        - Media
        - Other
        - GPT
        - Claude
        - Gemini
        - Gemma
        - Grok
        - Cohere
        - Nova
        - Qwen
        - Yi
        - DeepSeek
        - Mistral
        - Llama2
        - Llama3
        - Llama4
        - PaLM
        - RWKV
        - Qwen3
      example: GPT
      type: string
    AABenchmarkEntry:
      description: >-
        Benchmark index scores published by Artificial Analysis
        (artificialanalysis.ai), one field per index. Each score is the model's
        best on that index across the configurations Artificial Analysis
        evaluated (for example reasoning levels), so two indexes of one model
        can come from different configurations. The deprecated Coding Index and
        Agentic Index fields are null for every model: Artificial Analysis has
        retired those indexes. Attribute Artificial Analysis when you republish
        them. Omitted when Artificial Analysis has scored the model on none of
        them.
      example:
        agentic_index: null
        coding_agent_index: 64.2
        coding_index: null
        cyber_index: 36.4
        decision_index: 75.7
        economics_index: 57.2
        engineering_index: 60.4
        finance_and_accounting_index: 58.1
        healthcare_and_medical_index: 56.9
        intelligence_index: 71.4
        legal_index: 52.3
        multilingual_index: 82
        openness_index: 33.3
        strategy_and_ops_index: 61.7
      properties:
        agentic_index:
          deprecated: true
          description: >-
            Deprecated: Artificial Analysis has retired its Agentic Index and no
            longer publishes it. Always null.
          example: null
          format: double
          type:
            - number
            - 'null'
        coding_agent_index:
          description: >-
            Artificial Analysis Coding Agent Index score, on a 0-100 scale: the
            model's best across the configurations Artificial Analysis
            evaluated. Higher is better. Each configuration pairs the model with
            a coding agent and reasoning effort; the score is the best across
            them. Null when Artificial Analysis has not published a score for
            the model.
          example: 64.2
          format: double
          type:
            - number
            - 'null'
        coding_index:
          deprecated: true
          description: >-
            Deprecated: Artificial Analysis has retired its Coding Index and no
            longer publishes it. Always null.
          example: null
          format: double
          type:
            - number
            - 'null'
        cyber_index:
          description: >-
            Artificial Analysis Cyber Index score, on a 0-100 scale: the model's
            best across the configurations Artificial Analysis evaluated. Higher
            is better. Null when Artificial Analysis has not published a score
            for the model.
          example: 36.4
          format: double
          type:
            - number
            - 'null'
        decision_index:
          description: >-
            Artificial Analysis Decision Index score, on a 0-100 scale: the
            model's best across the configurations Artificial Analysis
            evaluated. Higher is better. Published for decision models and for
            the language models Artificial Analysis evaluates on decision tasks.
            Null when Artificial Analysis has not published a score for the
            model.
          example: 75.7
          format: double
          type:
            - number
            - 'null'
        economics_index:
          description: >-
            Artificial Analysis Economics Index score, on a 0-100 scale: the
            model's best across the configurations Artificial Analysis
            evaluated. Higher is better. One of the six Artificial Analysis
            Capability Indexes. Null when Artificial Analysis has not published
            a score for the model.
          example: 57.2
          format: double
          type:
            - number
            - 'null'
        engineering_index:
          description: >-
            Artificial Analysis Engineering Index score, on a 0-100 scale: the
            model's best across the configurations Artificial Analysis
            evaluated. Higher is better. One of the six Artificial Analysis
            Capability Indexes. Null when Artificial Analysis has not published
            a score for the model.
          example: 60.4
          format: double
          type:
            - number
            - 'null'
        finance_and_accounting_index:
          description: >-
            Artificial Analysis Finance & Accounting Index score, on a 0-100
            scale: the model's best across the configurations Artificial
            Analysis evaluated. Higher is better. One of the six Artificial
            Analysis Capability Indexes. Null when Artificial Analysis has not
            published a score for the model.
          example: 58.1
          format: double
          type:
            - number
            - 'null'
        healthcare_and_medical_index:
          description: >-
            Artificial Analysis Healthcare & Medical Index score, on a 0-100
            scale: the model's best across the configurations Artificial
            Analysis evaluated. Higher is better. One of the six Artificial
            Analysis Capability Indexes. Null when Artificial Analysis has not
            published a score for the model.
          example: 56.9
          format: double
          type:
            - number
            - 'null'
        intelligence_index:
          description: >-
            Artificial Analysis Intelligence Index score, on a 0-100 scale: the
            model's best across the configurations Artificial Analysis
            evaluated. Higher is better. Null when Artificial Analysis has not
            published a score for the model.
          example: 71.4
          format: double
          type:
            - number
            - 'null'
        legal_index:
          description: >-
            Artificial Analysis Legal Index score, on a 0-100 scale: the model's
            best across the configurations Artificial Analysis evaluated. Higher
            is better. One of the six Artificial Analysis Capability Indexes.
            Null when Artificial Analysis has not published a score for the
            model.
          example: 52.3
          format: double
          type:
            - number
            - 'null'
        multilingual_index:
          description: >-
            Artificial Analysis Multilingual Index score, on a 0-100 scale: the
            model's best across the configurations Artificial Analysis
            evaluated. Higher is better. Null when Artificial Analysis has not
            published a score for the model.
          example: 82
          format: double
          type:
            - number
            - 'null'
        openness_index:
          description: >-
            Artificial Analysis Openness Index score, on a 0-100 scale: the
            model's best across the configurations Artificial Analysis
            evaluated. Higher is better. Null when Artificial Analysis has not
            published a score for the model.
          example: 33.3
          format: double
          type:
            - number
            - 'null'
        strategy_and_ops_index:
          description: >-
            Artificial Analysis Strategy & Ops Index score, on a 0-100 scale:
            the model's best across the configurations Artificial Analysis
            evaluated. Higher is better. One of the six Artificial Analysis
            Capability Indexes. Null when Artificial Analysis has not published
            a score for the model.
          example: 61.7
          format: double
          type:
            - number
            - 'null'
      required:
        - intelligence_index
        - coding_index
        - agentic_index
        - finance_and_accounting_index
        - strategy_and_ops_index
        - legal_index
        - healthcare_and_medical_index
        - engineering_index
        - economics_index
        - cyber_index
        - openness_index
        - multilingual_index
        - decision_index
        - coding_agent_index
      type: object
    DABenchmarkEntry:
      description: A single Design Arena benchmark entry for a specific arena+category
      example:
        arena: models
        category: website
        elo: 1385.2
        rank: 5
        win_rate: 62.5
      properties:
        arena:
          description: Arena type (e.g. models, builders, agents)
          example: models
          type: string
        category:
          description: Category within the arena (e.g. website, gamedev, uicomponent)
          example: website
          type: string
        elo:
          description: ELO rating from head-to-head arena battles
          example: 1385.2
          format: double
          type: number
        rank:
          description: >-
            Rank position within this arena+category among models available on
            OpenRouter (1 = highest ELO)
          example: 5
          type: integer
        win_rate:
          description: Win rate percentage in arena battles
          example: 62.5
          format: double
          type: number
      required:
        - arena
        - category
        - elo
        - win_rate
        - rank
      type: object
    PricingOverride:
      description: >-
        A conditional override of the base pricing. An entry applies only when
        all of its condition fields (e.g. min_prompt_tokens, or the
        utc_start/utc_end time window) match the request; applicable entries
        without min_prompt_tokens apply in order, then only the applicable entry
        with the highest min_prompt_tokens; price keys absent from an entry
        inherit the base price.
      example:
        completion: '0.00002'
        min_prompt_tokens: 200000
        prompt: '0.000005'
      properties:
        audio:
          description: Overridden price in USD per audio input token
          type: string
        completion:
          description: Overridden price in USD per token for completion (output) generation
          type: string
        input_audio_cache:
          description: Overridden price in USD per cached audio input token
          type: string
        input_cache_read:
          description: Overridden price in USD per cached input token (read)
          type: string
        input_cache_write:
          description: Overridden price in USD per cache-write token
          type: string
        input_cache_write_1h:
          description: Overridden price in USD per 1-hour cache-write token
          type: string
        min_prompt_tokens:
          description: >-
            Condition: the entry applies when the total prompt tokens of a
            request are strictly greater than this threshold
          format: double
          type: number
        prompt:
          description: Overridden price in USD per token for prompt (input) processing
          type: string
        utc_days:
          description: >-
            Condition: UTC weekdays the entry applies on, evaluated at the
            request instant. Scopes the utc_start/utc_end window (or, without a
            window, the whole UTC day) to the listed days. Absent means every
            day.
          items:
            enum:
              - monday
              - tuesday
              - wednesday
              - thursday
              - friday
              - saturday
              - sunday
            type: string
          minItems: 1
          type: array
        utc_end:
          description: >-
            Condition: exclusive end of a daily UTC time window as an HHMM clock
            number (e.g. 400 = 04:00)
          format: double
          type: number
        utc_start:
          description: >-
            Condition: inclusive start of a daily UTC time window as an HHMM
            clock number (e.g. 100 = 01:00, 1030 = 10:30). The entry applies
            while the current UTC time is inside the half-open window
            [utc_start, utc_end), which may wrap past midnight (utc_start >
            utc_end).
          format: double
          type: number
      type: object
    ReasoningEffort:
      enum:
        - max
        - xhigh
        - high
        - medium
        - low
        - minimal
        - none
        - null
      example: medium
      type:
        - string
        - 'null'
  securitySchemes:
    apiKey:
      description: API key as bearer token in Authorization header
      scheme: bearer
      type: http

````
