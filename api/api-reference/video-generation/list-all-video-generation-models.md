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

# List all video generation models

> Returns a list of all available video generation models and their properties



## OpenAPI

````yaml /openapi/openapi.yaml get /videos/models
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
  /videos/models:
    get:
      tags:
        - Video Generation
      summary: List all video generation models
      description: >-
        Returns a list of all available video generation models and their
        properties
      operationId: listVideosModels
      responses:
        '200':
          content:
            application/json:
              example:
                data:
                  - allowed_passthrough_parameters:
                      - personGeneration
                      - aspectRatio
                      - negativePrompt
                      - conditioningScale
                      - enhancePrompt
                    canonical_slug: google/veo-3.1-20260320
                    created: 1774277148
                    creativity: null
                    default_resolution: 720p
                    description: Google video generation model
                    generate_audio: true
                    hugging_face_id: null
                    id: google/veo-3.1
                    input_modalities:
                      - type: text
                      - supported_inputs:
                          role:
                            type: enum
                            values:
                              - first_frame
                              - last_frame
                        type: image
                    name: 'Google: Veo 3.1'
                    output_modalities:
                      - supported_parameters:
                          aspect_ratio:
                            type: enum
                            values:
                              - '16:9'
                              - '9:16'
                          duration:
                            type: enum
                            values:
                              - 4
                              - 6
                              - 8
                          generate_audio:
                            type: boolean
                          resolution:
                            default: 720p
                            type: enum
                            values:
                              - 720p
                              - 1080p
                              - 4K
                          seed:
                            type: integer
                          size:
                            type: enum
                            values:
                              - 1280x720
                              - 1080x1920
                              - 1920x1080
                              - 720x1280
                              - 3840x2160
                              - 2160x3840
                        type: video
                    pricing_skus:
                      duration_seconds_with_audio: '0.40'
                      duration_seconds_with_audio_4k: '0.60'
                      duration_seconds_without_audio: '0.20'
                      duration_seconds_without_audio_4k: '0.40'
                    required_input_modalities:
                      - text
                    seed: true
                    supported_aspect_ratios:
                      - '16:9'
                      - '9:16'
                    supported_durations:
                      - 4
                      - 6
                      - 8
                    supported_frame_images:
                      - first_frame
                      - last_frame
                    supported_qualities: null
                    supported_resolutions:
                      - 720p
                      - 1080p
                      - 4K
                    supported_sizes:
                      - 1280x720
                      - 1080x1920
                      - 1920x1080
                      - 720x1280
                      - 3840x2160
                      - 2160x3840
                    supported_tasks: null
                    upscale_factor: null
              schema:
                $ref: '#/components/schemas/VideoModelsListResponse'
          description: Returns a list of video generation models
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
    VideoModelsListResponse:
      example:
        data:
          - allowed_passthrough_parameters:
              - personGeneration
              - aspectRatio
              - negativePrompt
              - conditioningScale
              - enhancePrompt
            canonical_slug: google/veo-3.1-20260320
            created: 1774277148
            creativity: null
            default_resolution: 720p
            description: Google video generation model
            generate_audio: true
            hugging_face_id: null
            id: google/veo-3.1
            input_modalities:
              - type: text
              - supported_inputs:
                  role:
                    type: enum
                    values:
                      - first_frame
                      - last_frame
                type: image
            name: 'Google: Veo 3.1'
            output_modalities:
              - supported_parameters:
                  aspect_ratio:
                    type: enum
                    values:
                      - '16:9'
                      - '9:16'
                  duration:
                    type: enum
                    values:
                      - 4
                      - 6
                      - 8
                  generate_audio:
                    type: boolean
                  resolution:
                    default: 720p
                    type: enum
                    values:
                      - 720p
                      - 1080p
                      - 4K
                  seed:
                    type: integer
                  size:
                    type: enum
                    values:
                      - 1280x720
                      - 1080x1920
                      - 1920x1080
                      - 720x1280
                      - 3840x2160
                      - 2160x3840
                type: video
            pricing_skus:
              duration_seconds_with_audio: '0.40'
              duration_seconds_with_audio_4k: '0.60'
              duration_seconds_without_audio: '0.20'
              duration_seconds_without_audio_4k: '0.40'
            required_input_modalities:
              - text
            seed: true
            supported_aspect_ratios:
              - '16:9'
              - '9:16'
            supported_durations:
              - 4
              - 6
              - 8
            supported_frame_images:
              - first_frame
              - last_frame
            supported_qualities: null
            supported_resolutions:
              - 720p
              - 1080p
              - 4K
            supported_sizes:
              - 1280x720
              - 1080x1920
              - 1920x1080
              - 720x1280
              - 3840x2160
              - 2160x3840
            supported_tasks: null
            upscale_factor: null
      properties:
        data:
          items:
            $ref: '#/components/schemas/VideoModel'
          type: array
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
    VideoModel:
      example:
        allowed_passthrough_parameters:
          - personGeneration
          - aspectRatio
          - negativePrompt
          - conditioningScale
          - enhancePrompt
        canonical_slug: google/veo-3.1-20260320
        created: 1774277148
        creativity: null
        default_resolution: 720p
        description: Google video generation model
        generate_audio: true
        hugging_face_id: null
        id: google/veo-3.1
        input_modalities:
          - type: text
          - supported_inputs:
              role:
                type: enum
                values:
                  - first_frame
                  - last_frame
            type: image
        name: 'Google: Veo 3.1'
        output_modalities:
          - supported_parameters:
              aspect_ratio:
                type: enum
                values:
                  - '16:9'
                  - '9:16'
              duration:
                type: enum
                values:
                  - 4
                  - 6
                  - 8
              generate_audio:
                type: boolean
              resolution:
                default: 720p
                type: enum
                values:
                  - 720p
                  - 1080p
                  - 4K
              seed:
                type: integer
              size:
                type: enum
                values:
                  - 1280x720
                  - 1080x1920
                  - 1920x1080
                  - 720x1280
                  - 3840x2160
                  - 2160x3840
            type: video
        pricing_skus:
          duration_seconds_with_audio: '0.40'
          duration_seconds_with_audio_4k: '0.60'
          duration_seconds_without_audio: '0.20'
          duration_seconds_without_audio_4k: '0.40'
        required_input_modalities:
          - text
        seed: true
        supported_aspect_ratios:
          - '16:9'
          - '9:16'
        supported_durations:
          - 4
          - 6
          - 8
        supported_frame_images:
          - first_frame
          - last_frame
        supported_qualities: null
        supported_resolutions:
          - 720p
          - 1080p
          - 4K
        supported_sizes:
          - 1280x720
          - 1080x1920
          - 1920x1080
          - 720x1280
          - 3840x2160
          - 2160x3840
        supported_tasks: null
        upscale_factor: null
      properties:
        allowed_passthrough_parameters:
          description: >-
            List of parameters that are allowed to be passed through to the
            provider
          items:
            type: string
          type: array
        canonical_slug:
          description: Canonical slug for the model
          example: openai/gpt-4
          type: string
        created:
          description: Unix timestamp of when the model was created
          example: 1692901234
          type: integer
        creativity:
          description: Supported creativity levels for video upscaling models
          items:
            type: integer
          type:
            - array
            - 'null'
        default_resolution:
          description: >-
            Resolution the model renders and bills at when the request omits
            resolution. Omitted when the model does not publish one.
          enum:
            - 360p
            - 480p
            - 720p
            - 768p
            - 1080p
            - 1K
            - 2K
            - 4K
          type: string
        description:
          description: Description of the model
          example: >-
            GPT-4 is a large multimodal model that can solve difficult problems
            with greater accuracy.
          type: string
        generate_audio:
          description: >-
            Whether the model generates audio alongside video by default (models
            with always-on audio report true here and omit generate_audio from
            output_modalities supported_parameters)
          type:
            - boolean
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
        input_modalities:
          description: >-
            Typed inputs the model accepts, following the Models API V2
            document. An image input lists the frame roles it may take.
          items:
            $ref: '#/components/schemas/ModelInputModalityV2'
          minItems: 1
          type: array
        name:
          description: Display name of the model
          example: GPT-4
          type: string
        output_modalities:
          description: >-
            Typed outputs with the request fields each accepts, following the
            Models API V2 document. Pricing stays in `pricing_skus`.
          items:
            $ref: '#/components/schemas/ModelOutputModalityV2'
          minItems: 1
          type: array
        pricing_skus:
          additionalProperties:
            type: string
          description: Pricing SKUs with provider prefix stripped, values as strings
          type:
            - object
            - 'null'
        required_input_modalities:
          description: >-
            Baseline input modalities required for requests to the model (union
            of model-declared and adapter-enforced requirements). Empty when
            none are required. Some models allow a provider passthrough option
            to substitute for a required modality at request time (for example,
            HeyGen Avatar IV accepts an allowed provider.options.heygen.voice_id
            in place of an audio reference).
          items:
            enum:
              - text
              - image
              - audio
              - video
            type: string
          type: array
        seed:
          description: >-
            Whether the model supports deterministic generation via seed
            parameter
          type:
            - boolean
            - 'null'
        supported_aspect_ratios:
          description: Supported output aspect ratios
          items:
            enum:
              - '16:9'
              - '9:16'
              - '1:1'
              - '4:3'
              - '3:4'
              - '3:2'
              - '2:3'
              - '21:9'
              - '9:21'
              - '2:1'
              - '5:2'
            type: string
          type:
            - array
            - 'null'
        supported_durations:
          description: >-
            Supported video durations in seconds. -1 means the model accepts
            duration -1 and chooses the length itself.
          items:
            type: integer
          type:
            - array
            - 'null'
        supported_frame_images:
          description: Supported frame image types (e.g. first_frame, last_frame)
          items:
            enum:
              - first_frame
              - last_frame
            type: string
          type:
            - array
            - 'null'
        supported_qualities:
          description: Supported rendering quality tiers (e.g. low, high)
          items:
            enum:
              - low
              - high
            type: string
          type:
            - array
            - 'null'
        supported_resolutions:
          description: Supported output resolutions
          items:
            enum:
              - 360p
              - 480p
              - 720p
              - 768p
              - 1080p
              - 1K
              - 2K
              - 4K
            type: string
          type:
            - array
            - 'null'
        supported_sizes:
          description: Supported output sizes (width x height)
          items:
            enum:
              - 360x360
              - 360x480
              - 360x540
              - 360x640
              - 360x840
              - 480x360
              - 480x480
              - 480x640
              - 480x720
              - 480x854
              - 480x1120
              - 496x864
              - 540x360
              - 560x752
              - 640x360
              - 640x480
              - 640x640
              - 720x360
              - 720x480
              - 720x720
              - 720x960
              - 720x1080
              - 720x1280
              - 720x1680
              - 752x560
              - 768x768
              - 768x1024
              - 768x1152
              - 768x1366
              - 768x1792
              - 834x1112
              - 840x360
              - 854x480
              - 864x496
              - 960x480
              - 900x360
              - 960x720
              - 960x960
              - 992x432
              - 1024x768
              - 1080x720
              - 1080x1080
              - 1080x1440
              - 1080x1620
              - 1080x1920
              - 1080x2520
              - 1112x834
              - 1120x480
              - 1152x768
              - 1200x480
              - 1280x720
              - 1366x768
              - 1440x720
              - 1440x1080
              - 1440x1440
              - 1440x1920
              - 1440x2160
              - 1440x2560
              - 1440x3360
              - 1470x630
              - 1536x768
              - 1620x1080
              - 1680x720
              - 1792x768
              - 1800x720
              - 1920x768
              - 1920x1080
              - 1920x1440
              - 2160x1080
              - 2160x1440
              - 2160x2160
              - 2160x2880
              - 2160x3240
              - 2160x3840
              - 2160x5040
              - 2520x1080
              - 2560x1440
              - 2880x1440
              - 2700x1080
              - 2880x2160
              - 3240x2160
              - 3360x1440
              - 3600x1440
              - 3840x2160
              - 4320x2160
              - 5040x2160
              - 5400x2160
            type: string
          type:
            - array
            - 'null'
        supported_tasks:
          description: >-
            Request task values the model accepts (generate, edit, extend). Null
            means generate only.
          items:
            enum:
              - generate
              - edit
              - extend
            type: string
          type:
            - array
            - 'null'
        upscale_factor:
          description: Supported upscale factor range for video upscaling models
          properties:
            max:
              format: double
              type:
                - number
                - 'null'
            min:
              format: double
              type:
                - number
                - 'null'
          type:
            - object
            - 'null'
      required:
        - id
        - canonical_slug
        - name
        - created
        - supported_resolutions
        - supported_qualities
        - supported_aspect_ratios
        - supported_sizes
        - supported_durations
        - supported_frame_images
        - supported_tasks
        - upscale_factor
        - creativity
        - generate_audio
        - seed
        - allowed_passthrough_parameters
        - required_input_modalities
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
