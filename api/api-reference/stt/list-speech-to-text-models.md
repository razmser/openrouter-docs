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

# List speech-to-text models

> Lists every speech-to-text model with its typed Models API V2 input and output members, merged across its endpoints, plus each endpoint with its own.



## OpenAPI

````yaml /openapi/openapi.yaml get /audio/transcriptions/models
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
  /audio/transcriptions/models:
    get:
      tags:
        - STT
      summary: List speech-to-text models
      description: >-
        Lists every speech-to-text model with its typed Models API V2 input and
        output members, merged across its endpoints, plus each endpoint with its
        own.
      operationId: listTranscriptionModels
      responses:
        '200':
          content:
            application/json:
              example:
                data:
                  - created: 1758000000
                    description: General-purpose speech recognition model.
                    endpoints:
                      - input_modalities:
                          - type: audio
                        output_modalities:
                          - supported_parameters:
                              response_format:
                                type: enum
                                values:
                                  - json
                                  - verbose_json
                              timestamp_granularities:
                                items:
                                  type: enum
                                  values:
                                    - word
                                    - segment
                                type: array
                            type: transcription
                        provider_name: OpenAI
                        provider_slug: openai
                    id: openai/whisper-1
                    input_modalities:
                      - type: audio
                    name: 'OpenAI: Whisper'
                    output_modalities:
                      - supported_parameters:
                          response_format:
                            type: enum
                            values:
                              - json
                              - verbose_json
                          timestamp_granularities:
                            items:
                              type: enum
                              values:
                                - word
                                - segment
                            type: array
                        type: transcription
              schema:
                $ref: '#/components/schemas/TranscriptionModelsListResponse'
          description: List of speech-to-text models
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
        '503':
          content:
            application/json:
              example:
                error:
                  code: 503
                  message: Service temporarily unavailable
              schema:
                $ref: '#/components/schemas/ServiceUnavailableResponse'
          description: Service Unavailable - Service temporarily unavailable
      security: []
components:
  schemas:
    TranscriptionModelsListResponse:
      additionalProperties: false
      properties:
        data:
          items:
            $ref: '#/components/schemas/TranscriptionModel'
          type: array
      required:
        - data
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
    ServiceUnavailableResponse:
      description: Service Unavailable - Service temporarily unavailable
      example:
        error:
          code: 503
          message: Service temporarily unavailable
      properties:
        error:
          $ref: '#/components/schemas/ServiceUnavailableResponseErrorData'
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
    TranscriptionModel:
      additionalProperties: false
      description: >-
        A speech-to-text model: its endpoints' members widened across endpoints,
        plus each endpoint with its own.
      properties:
        created:
          description: Unix seconds when the model was added
          type: integer
        description:
          type: string
        endpoints:
          items:
            $ref: '#/components/schemas/TranscriptionModelEndpoint'
          minItems: 1
          type: array
        id:
          example: openai/whisper-1
          type: string
        input_modalities:
          description: >-
            Typed inputs the model accepts, following the Models API V2
            document.
          items:
            $ref: '#/components/schemas/ModelInputModalityV2'
          minItems: 1
          type: array
        name:
          example: 'OpenAI: Whisper'
          type: string
        output_modalities:
          description: >-
            Typed outputs with the /api/v1/audio/transcriptions request fields
            each accepts, following the Models API V2 document.
          items:
            $ref: '#/components/schemas/ModelOutputModalityV2'
          minItems: 1
          type: array
      required:
        - id
        - name
        - description
        - created
        - input_modalities
        - output_modalities
        - endpoints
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
    ServiceUnavailableResponseErrorData:
      description: Error data for ServiceUnavailableResponse
      example:
        code: 503
        message: Service temporarily unavailable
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
    TranscriptionModelEndpoint:
      additionalProperties: false
      description: An endpoint that serves a speech-to-text model, with its own members.
      properties:
        input_modalities:
          description: >-
            Typed inputs the model accepts, following the Models API V2
            document.
          items:
            $ref: '#/components/schemas/ModelInputModalityV2'
          minItems: 1
          type: array
        output_modalities:
          description: >-
            Typed outputs with the /api/v1/audio/transcriptions request fields
            each accepts, following the Models API V2 document.
          items:
            $ref: '#/components/schemas/ModelOutputModalityV2'
          minItems: 1
          type: array
        provider_name:
          example: OpenAI
          type: string
        provider_slug:
          example: openai
          type: string
      required:
        - provider_name
        - provider_slug
        - input_modalities
        - output_modalities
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
  securitySchemes:
    apiKey:
      description: API key as bearer token in Authorization header
      scheme: bearer
      type: http

````
