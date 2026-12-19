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

# List text-to-speech models

> Lists every text-to-speech model with the inputs it accepts and its speech output parameters, merged across its endpoints, plus each endpoint with its own.



## OpenAPI

````yaml /openapi/openapi.yaml get /audio/speech/models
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
  /audio/speech/models:
    get:
      tags:
        - TTS
      summary: List text-to-speech models
      description: >-
        Lists every text-to-speech model with the inputs it accepts and its
        speech output parameters, merged across its endpoints, plus each
        endpoint with its own.
      operationId: listSpeechModels
      responses:
        '200':
          content:
            application/json:
              example:
                data:
                  - created: 1742428800
                    description: Text-to-speech model with steerable delivery.
                    endpoints:
                      - input_modalities:
                          - type: text
                        output_modalities:
                          - supported_parameters:
                              instructions:
                                type: unknown
                              response_format:
                                type: enum
                                values:
                                  - mp3
                                  - pcm
                              speed:
                                max: 4
                                min: 0.25
                                type: range
                              voice:
                                type: enum
                                values:
                                  - alloy
                                  - coral
                            type: speech
                        provider_name: OpenAI
                        provider_slug: openai
                    id: openai/gpt-4o-mini-tts
                    input_modalities:
                      - type: text
                    name: 'OpenAI: GPT-4o mini TTS'
                    output_modalities:
                      - supported_parameters:
                          instructions:
                            type: unknown
                          response_format:
                            type: enum
                            values:
                              - mp3
                              - pcm
                          speed:
                            max: 4
                            min: 0.25
                            type: range
                          voice:
                            type: enum
                            values:
                              - alloy
                              - coral
                        type: speech
              schema:
                $ref: '#/components/schemas/SpeechModelsListResponse'
          description: List of text-to-speech models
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
    SpeechModelsListResponse:
      description: List of text-to-speech models, each with its endpoints.
      example:
        data:
          - created: 1742428800
            description: Text-to-speech model with steerable delivery.
            endpoints:
              - input_modalities:
                  - type: text
                output_modalities:
                  - supported_parameters:
                      instructions:
                        type: unknown
                      response_format:
                        type: enum
                        values:
                          - mp3
                          - pcm
                      speed:
                        max: 4
                        min: 0.25
                        type: range
                      voice:
                        type: enum
                        values:
                          - alloy
                          - coral
                    type: speech
                provider_name: OpenAI
                provider_slug: openai
            id: openai/gpt-4o-mini-tts
            input_modalities:
              - type: text
            name: 'OpenAI: GPT-4o mini TTS'
            output_modalities:
              - supported_parameters:
                  instructions:
                    type: unknown
                  response_format:
                    type: enum
                    values:
                      - mp3
                      - pcm
                  speed:
                    max: 4
                    min: 0.25
                    type: range
                  voice:
                    type: enum
                    values:
                      - alloy
                      - coral
                type: speech
      properties:
        data:
          items:
            $ref: '#/components/schemas/SpeechModelResponse'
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
    SpeechModelResponse:
      description: >-
        A text-to-speech model. Its members are the envelope of its endpoints':
        enums are unioned and ranges widened, so a value inside a range may be
        accepted by no single endpoint. Each record in `endpoints` lists exactly
        what that endpoint accepts.
      example:
        created: 1742428800
        description: Text-to-speech model with steerable delivery.
        endpoints:
          - input_modalities:
              - type: text
            output_modalities:
              - supported_parameters:
                  instructions:
                    type: unknown
                  response_format:
                    type: enum
                    values:
                      - mp3
                      - pcm
                  speed:
                    max: 4
                    min: 0.25
                    type: range
                  voice:
                    type: enum
                    values:
                      - alloy
                      - coral
                type: speech
            provider_name: OpenAI
            provider_slug: openai
        id: openai/gpt-4o-mini-tts
        input_modalities:
          - type: text
        name: 'OpenAI: GPT-4o mini TTS'
        output_modalities:
          - supported_parameters:
              instructions:
                type: unknown
              response_format:
                type: enum
                values:
                  - mp3
                  - pcm
              speed:
                max: 4
                min: 0.25
                type: range
              voice:
                type: enum
                values:
                  - alloy
                  - coral
            type: speech
      properties:
        created:
          description: Unix timestamp (seconds) of when the model was created
          type: integer
        description:
          type: string
        endpoints:
          description: >-
            Each endpoint serving the model, with exactly the inputs and
            parameters it accepts. Some endpoints route only after the caller
            accepts a provider requirement such as a self-attestation; until
            then, a request to them is rejected with a 403 that names the
            requirement.
          items:
            $ref: '#/components/schemas/SpeechModelEndpoint'
          type: array
        id:
          description: Model slug
          example: openai/gpt-4o-mini-tts
          type: string
        input_modalities:
          items:
            $ref: '#/components/schemas/SpeechInputModality'
          type: array
        name:
          example: 'OpenAI: GPT-4o mini TTS'
          type: string
        output_modalities:
          items:
            $ref: '#/components/schemas/SpeechOutputModality'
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
    SpeechModelEndpoint:
      description: >-
        One endpoint serving a speech model, with the inputs and parameters it
        accepts.
      example:
        input_modalities:
          - type: text
        output_modalities:
          - supported_parameters:
              instructions:
                type: unknown
              response_format:
                type: enum
                values:
                  - mp3
                  - pcm
              speed:
                max: 4
                min: 0.25
                type: range
              voice:
                type: enum
                values:
                  - alloy
                  - coral
            type: speech
        provider_name: OpenAI
        provider_slug: openai
      properties:
        input_modalities:
          items:
            $ref: '#/components/schemas/SpeechInputModality'
          type: array
        output_modalities:
          items:
            $ref: '#/components/schemas/SpeechOutputModality'
          type: array
        provider_name:
          description: Provider display name
          example: OpenAI
          type: string
        provider_slug:
          description: Provider slug
          example: openai
          type: string
      required:
        - provider_name
        - provider_slug
        - input_modalities
        - output_modalities
      type: object
    SpeechInputModality:
      description: >-
        An input the model accepts. `audio` and `image` are `input_references`
        for voice cloning and voice design, and `audio` is also the clip
        `separate_tracks` splits; `video` is a reference video the generated
        audio is made for.
      example:
        type: text
      oneOf:
        - description: The `input` text.
          properties:
            turns:
              description: >-
                `optional`: `input` may also be a multi-speaker turn array,
                which cannot be combined with `input_references`. `required`:
                `input` must be a turn array with at least two distinct voices.
                Absent: `input` is a string.
              enum:
                - required
                - optional
              type: string
            type:
              enum:
                - text
              type: string
          required:
            - type
          type: object
        - properties:
            supported_inputs:
              description: >-
                `references` is how many audio clips a request may send. With
                more than one, some providers require the text to address every
                clip with an `@AudioN` placeholder. An endpoint may accept a
                clip only for voice cloning, only for `separate_tracks`, or
                both: check `supported_parameters` for `separate_tracks` and
                `voice` before cloning a voice.
              properties:
                references:
                  $ref: '#/components/schemas/SpeechReferenceCount'
              required:
                - references
              type: object
            type:
              enum:
                - audio
              type: string
          required:
            - type
            - supported_inputs
          type: object
        - properties:
            supported_inputs:
              properties:
                audio:
                  description: >-
                    `required`: an image reference is accepted only together
                    with an audio reference. `excluded`: only without one.
                    Absent: either.
                  enum:
                    - required
                    - excluded
                  type: string
                references:
                  $ref: '#/components/schemas/SpeechReferenceCount'
              required:
                - references
              type: object
            type:
              enum:
                - image
              type: string
          required:
            - type
            - supported_inputs
          type: object
        - properties:
            supported_inputs:
              description: >-
                `references` is how many `video_url` parts a request may send. A
                video may come with `input_audio` clips, never with an image,
                but only on an endpoint that accepts both itself: the model
                lists each modality from any endpoint, so check the endpoint's
                own `audio` modality for its clip limit; and the request bills
                at the endpoint's video rate.
              properties:
                references:
                  $ref: '#/components/schemas/SpeechReferenceCount'
              required:
                - references
              type: object
            type:
              enum:
                - video
              type: string
          required:
            - type
            - supported_inputs
          type: object
    SpeechOutputModality:
      example:
        supported_parameters:
          voice:
            type: enum
            values:
              - alloy
              - coral
        type: speech
      properties:
        languages:
          description: >-
            BCP 47 tags of the languages the provider documents for this output,
            for example `en`, `hi` or `pt-BR`. How the language is chosen (from
            the text, the voice, or a provider option) varies by provider.
            Absent: not described.
          example:
            - en
            - fr
            - hi
          items:
            type: string
          type: array
        supported_parameters:
          $ref: '#/components/schemas/SpeechSupportedParameters'
        type:
          enum:
            - speech
          type: string
      required:
        - type
        - supported_parameters
      type: object
    SpeechReferenceCount:
      example:
        max: 1
        min: 1
        type: integer
      properties:
        max:
          type: integer
        min:
          type: integer
        type:
          enum:
            - integer
          type: string
      required:
        - type
        - min
      type: object
    SpeechSupportedParameters:
      example:
        instructions:
          type: unknown
        response_format:
          type: enum
          values:
            - mp3
            - pcm
        speed:
          max: 4
          min: 0.25
          type: range
        stream_format:
          type: enum
          values:
            - audio
            - sse
        timestamp_granularities:
          type: enum
          values:
            - word
            - character
        voice:
          type: enum
          values:
            - alloy
            - coral
      properties:
        instructions:
          $ref: '#/components/schemas/SpeechUnknownParameter'
        response_format:
          $ref: '#/components/schemas/SpeechEnumParameter'
        separate_tracks:
          allOf:
            - $ref: '#/components/schemas/SpeechUnknownParameter'
            - description: >-
                Present when the endpoint accepts `separate_tracks` (split one
                audio clip into speech, sound effect and music tracks). Absent:
                track separation is not supported.
        speed:
          $ref: '#/components/schemas/SpeechRangeParameter'
        stream_format:
          allOf:
            - $ref: '#/components/schemas/SpeechEnumParameter'
            - description: >-
                The `stream_format` values the endpoint supports (`audio`,
                `sse`).
        timestamp_granularities:
          allOf:
            - $ref: '#/components/schemas/SpeechEnumParameter'
            - description: >-
                The `timestamp_granularities` values the endpoint can return
                (`word`, `character`). Absent: timings are not supported.
        voice:
          $ref: '#/components/schemas/SpeechVoiceParameter'
      type: object
    SpeechUnknownParameter:
      example:
        type: unknown
      properties:
        type:
          enum:
            - unknown
          type: string
      required:
        - type
      type: object
    SpeechEnumParameter:
      example:
        type: enum
        values:
          - alloy
          - coral
      properties:
        type:
          enum:
            - enum
          type: string
        values:
          items:
            type: string
          type: array
      required:
        - type
        - values
      type: object
    SpeechRangeParameter:
      description: >-
        The accepted `speed` range. Absent: the provider documents no range;
        some providers still forward `speed`.
      example:
        max: 4
        min: 0.25
        type: range
      properties:
        max:
          format: double
          type: number
        min:
          format: double
          type: number
        type:
          enum:
            - range
          type: string
      required:
        - type
        - min
        - max
      type: object
    SpeechVoiceParameter:
      description: >-
        `enum` lists the documented voices in `values`; some providers also
        accept voice IDs not listed there (custom or cloned voices). `unknown`
        means the field is accepted but no voices are listed.
      example:
        type: enum
        values:
          - alloy
          - coral
      properties:
        references:
          description: >-
            `excluded`: `voice` is rejected when the request also sends a
            nonempty `input_references`. Absent: they can be combined.
          enum:
            - excluded
          type: string
        type:
          enum:
            - enum
            - unknown
          type: string
        values:
          items:
            type: string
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
