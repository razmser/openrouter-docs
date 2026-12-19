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

# Submit a Decisions request

> Asks a Decisions model typed questions about the content in `state` and returns one typed answer per question. Every `/api/alpha/decisions` body works here unchanged; the [Decisions guide](../../../guides/features/decisions.md) walks through each question type.

### Question types

| `type` | Answer |
| --- | --- |
| `noul` | Probability the statement is true |
| `predicate` | Same as `noul` |
| `choice` | Winning key and probabilities |
| `score` | Expected score and probabilities |
| `box` | Bounding box in an image |
| `extract_text` | String |
| `extract_number` | Number |
| `extract_date` | ISO date |
| `extract_time` | Time of day |
| `extract_datetime` | ISO date and time |
| `extract_duration` | Length of time |
| `extract_estimate` | Number or date distribution |
| `extract_forecast` | One estimate per step |
| `multi_extract_text` | List of strings |
| `multi_extract_number` | List of numbers |
| `multi_extract_date` | List of ISO dates |

`extract_*` and `multi_extract_*` questions take their settings in `criteria`. A value answer's `value` is `null` when the probability of no answer passes `criteria.null_threshold`, and `choice` and `score` answers can omit `probabilities`.

### Mixed requests

A request that mixes value questions with `noul`, `predicate`, `choice`, `score` or `box` runs as one generation on an endpoint that serves both. The answers are merged, usage is summed, and the request succeeds or fails as a whole. See [Mixed requests](../../../guides/features/decisions.md#mixed-requests).

### Errors

A question type, setting or asset the endpoint cannot serve fails with `400` before anything is sent upstream. A failed request is not billed. See [Capability errors](../../../guides/features/decisions.md#capability-errors).



## OpenAPI

````yaml /openapi/openapi.yaml post /decisions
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
  /decisions:
    post:
      tags:
        - Decisions
      summary: Submit a Decisions request
      description: >-
        Asks a Decisions model typed questions about the content in `state` and
        returns one typed answer per question. Every `/api/alpha/decisions` body
        works here unchanged; the [Decisions
        guide](/docs/guides/features/decisions) walks through each question
        type.


        ### Question types


        | `type` | Answer |

        | --- | --- |

        | `noul` | Probability the statement is true |

        | `predicate` | Same as `noul` |

        | `choice` | Winning key and probabilities |

        | `score` | Expected score and probabilities |

        | `box` | Bounding box in an image |

        | `extract_text` | String |

        | `extract_number` | Number |

        | `extract_date` | ISO date |

        | `extract_time` | Time of day |

        | `extract_datetime` | ISO date and time |

        | `extract_duration` | Length of time |

        | `extract_estimate` | Number or date distribution |

        | `extract_forecast` | One estimate per step |

        | `multi_extract_text` | List of strings |

        | `multi_extract_number` | List of numbers |

        | `multi_extract_date` | List of ISO dates |


        `extract_*` and `multi_extract_*` questions take their settings in
        `criteria`. A value answer's `value` is `null` when the probability of
        no answer passes `criteria.null_threshold`, and `choice` and `score`
        answers can omit `probabilities`.


        ### Mixed requests


        A request that mixes value questions with `noul`, `predicate`, `choice`,
        `score` or `box` runs as one generation on an endpoint that serves both.
        The answers are merged, usage is summed, and the request succeeds or
        fails as a whole. See [Mixed
        requests](/docs/guides/features/decisions#mixed-requests).


        ### Errors


        A question type, setting or asset the endpoint cannot serve fails with
        `400` before anything is sent upstream. A failed request is not billed.
        See [Capability
        errors](/docs/guides/features/decisions#capability-errors).
      operationId: createDecisions
      requestBody:
        content:
          application/json:
            examples:
              judgment_and_value:
                summary: A judgment and an extracted value
                value:
                  model: liquid/d1.2
                  questions:
                    invoice_number:
                      criteria:
                        null_threshold: 0.5
                      instructions: The invoice the customer refers to
                      type: extract_text
                    is_churn_risk:
                      instructions: Is the customer threatening to cancel or leave?
                      type: noul
                  state: >-
                    Ticket from Dana Ruiz: my card was charged twice for invoice
                    INV-2291 ($1080). Please refund the duplicate charge or I
                    will cancel my subscription.
              judgments:
                summary: 'Judgments: noul, choice and score'
                value:
                  model: typesafe/jev-1.13
                  questions:
                    is_bug:
                      criteria:
                        'false': >-
                          The customer is asking a question or requesting a
                          feature.
                        'true': >-
                          The customer describes broken or unexpected product
                          behavior.
                      instructions: Is the customer reporting a software defect?
                      type: noul
                    team:
                      criteria:
                        account: Login, permissions, or profile issues.
                        frontend: Rendering, layout, or browser compatibility issues.
                        payments: Checkout, billing, or payment processing issues.
                      instructions: Which team should own this ticket?
                      type: choice
                    urgency:
                      criteria:
                        - Can wait for the next release
                        - Should be fixed this week
                        - Blocking revenue right now
                      instructions: How urgent is this ticket?
                      type: score
                  state:
                    customer_tier: enterprise
                    ticket: >-
                      My checkout page shows a blank screen after I click Pay. I
                      have tried two browsers.
            schema:
              $ref: '#/components/schemas/DecisionsV1Request'
        required: true
      responses:
        '200':
          content:
            application/json:
              examples:
                judgment_and_value:
                  summary: A judgment and an extracted value
                  value:
                    answers:
                      invoice_number:
                        confidence: 0.98
                        p_null: 0.01
                        type: extract_text
                        value: INV-2291
                      is_churn_risk:
                        noul: 0.91
                        type: noul
                    id: gen-dec-1789741022-Qm4tVb7LkP2sXe9RhW1a
                    model: liquid/d1.2
                    provider: Liquid
                    usage:
                      cost: 0.0000318
                      input_tokens: 212
                      output_tokens: 0
                judgments:
                  summary: 'Judgments: noul, choice and score'
                  value:
                    answers:
                      is_bug:
                        noul: 0.96
                        type: noul
                      team:
                        choice: payments
                        confidence: 0.75
                        probabilities:
                          account: 0
                          frontend: 0.16
                          payments: 0.84
                        type: choice
                      urgency:
                        confidence: 0.99
                        legend:
                          '0': Can wait for the next release
                          '1': Should be fixed this week
                          '2': Blocking revenue right now
                        probabilities:
                          '0': 0
                          '1': 0.01
                          '2': 0.99
                        score: 1.99
                        type: score
                    id: gen-dec-1789738314-X5e5eKGQdvR9rblyX250
                    model: typesafe/jev-1.13-20260917
                    provider: TypeSafe
                    usage:
                      cost: 0.000019992
                      input_tokens: 476
                      output_tokens: 70
              schema:
                $ref: '#/components/schemas/DecisionsV1Response'
          description: Decisions response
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
        '402':
          content:
            application/json:
              example:
                error:
                  code: 402
                  message: >-
                    Insufficient credits. Add more using
                    https://openrouter.ai/credits
              schema:
                $ref: '#/components/schemas/PaymentRequiredResponse'
          description: Payment Required - Insufficient credits or quota to complete request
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
        '413':
          content:
            application/json:
              example:
                error:
                  code: 413
                  message: Request payload too large
              schema:
                $ref: '#/components/schemas/PayloadTooLargeResponse'
          description: Payload Too Large - Request payload exceeds size limits
        '429':
          content:
            application/json:
              example:
                error:
                  code: 429
                  message: Rate limit exceeded
              schema:
                $ref: '#/components/schemas/TooManyRequestsResponse'
          description: Too Many Requests - Rate limit exceeded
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
        '502':
          content:
            application/json:
              example:
                error:
                  code: 502
                  message: Provider returned error
              schema:
                $ref: '#/components/schemas/BadGatewayResponse'
          description: Bad Gateway - Provider/upstream API failure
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
        '524':
          content:
            application/json:
              example:
                error:
                  code: 524
                  message: Request timed out. Please try again later.
              schema:
                $ref: '#/components/schemas/EdgeNetworkTimeoutResponse'
          description: Infrastructure Timeout - Provider request timed out at edge network
        '529':
          content:
            application/json:
              example:
                error:
                  code: 529
                  message: Provider returned error
              schema:
                $ref: '#/components/schemas/ProviderOverloadedResponse'
          description: Provider Overloaded - Provider is temporarily overloaded
components:
  schemas:
    DecisionsV1Request:
      properties:
        assets:
          additionalProperties:
            $ref: '#/components/schemas/ExtractionAsset'
          description: >-
            Assets keyed by reference string. Value questions read images and
            PDFs from here. Write a reference wherever the asset belongs in
            `state` or a question `instructions`; every asset must be referenced
            at least once. A value-only request with an empty or omitted `state`
            is the exception: its assets are read without a reference. `noul`,
            `choice`, `score` and `box` questions also receive the assets
            referenced in `state` or in their own `instructions` or `criteria`,
            and those assets must be PNG or JPEG; an asset referenced only by
            value questions can be a PDF. When value questions carry two or more
            assets, an object or array `state` cannot name an asset as a whole
            value (for example `{"receipt": "receipt_a"}`), because the
            extractor reads images by position and cannot map the key; that
            returns 400. Name it inside a string `state` or a question
            `instructions` instead.
          type: object
        model:
          type: string
        provider:
          allOf:
            - $ref: '#/components/schemas/ProviderPreferences'
            - description: Provider routing preferences for the request.
        questions:
          additionalProperties:
            description: >-
              A typed question. `noul`, `choice`, `score` and `box` are the
              original Decisions questions, and `predicate` is another name for
              `noul`. `multi_choice` selects every option in `criteria` that
              applies, possibly none. The value types (`extract_text`,
              `extract_number`, `extract_date`, `extract_time`,
              `extract_datetime`, `extract_duration`, `extract_estimate`,
              `extract_forecast`) take their settings in `criteria`.
              `multi_extract_text`, `multi_extract_number` and
              `multi_extract_date` answer with several values.
            discriminator:
              mapping:
                box: '#/components/schemas/DecisionsBoxQuestion'
                choice: '#/components/schemas/DecisionsChoiceQuestion'
                extract_date: '#/components/schemas/DecisionsV1ExtractDateQuestion'
                extract_datetime: '#/components/schemas/DecisionsV1ExtractDatetimeQuestion'
                extract_duration: '#/components/schemas/DecisionsV1ExtractDurationQuestion'
                extract_estimate: '#/components/schemas/DecisionsV1ExtractEstimateQuestion'
                extract_forecast: '#/components/schemas/DecisionsV1ExtractForecastQuestion'
                extract_number: '#/components/schemas/DecisionsV1ExtractNumberQuestion'
                extract_text: '#/components/schemas/DecisionsV1ExtractTextQuestion'
                extract_time: '#/components/schemas/DecisionsV1ExtractTimeQuestion'
                multi_choice: '#/components/schemas/DecisionsMultiChoiceQuestion'
                multi_extract_date: '#/components/schemas/DecisionsV1MultiExtractDateQuestion'
                multi_extract_number: '#/components/schemas/DecisionsV1MultiExtractNumberQuestion'
                multi_extract_text: '#/components/schemas/DecisionsV1MultiExtractTextQuestion'
                noul: '#/components/schemas/DecisionsNoulQuestion'
                predicate: '#/components/schemas/DecisionsV1PredicateQuestion'
                score: '#/components/schemas/DecisionsScoreQuestion'
              propertyName: type
            oneOf:
              - $ref: '#/components/schemas/DecisionsNoulQuestion'
              - $ref: '#/components/schemas/DecisionsV1PredicateQuestion'
              - $ref: '#/components/schemas/DecisionsChoiceQuestion'
              - $ref: '#/components/schemas/DecisionsScoreQuestion'
              - $ref: '#/components/schemas/DecisionsBoxQuestion'
              - $ref: '#/components/schemas/DecisionsMultiChoiceQuestion'
              - $ref: '#/components/schemas/DecisionsV1ExtractTextQuestion'
              - $ref: '#/components/schemas/DecisionsV1ExtractNumberQuestion'
              - $ref: '#/components/schemas/DecisionsV1ExtractDateQuestion'
              - $ref: '#/components/schemas/DecisionsV1ExtractTimeQuestion'
              - $ref: '#/components/schemas/DecisionsV1ExtractDatetimeQuestion'
              - $ref: '#/components/schemas/DecisionsV1ExtractDurationQuestion'
              - $ref: '#/components/schemas/DecisionsV1ExtractEstimateQuestion'
              - $ref: '#/components/schemas/DecisionsV1MultiExtractTextQuestion'
              - $ref: '#/components/schemas/DecisionsV1MultiExtractNumberQuestion'
              - $ref: '#/components/schemas/DecisionsV1MultiExtractDateQuestion'
              - $ref: '#/components/schemas/DecisionsV1ExtractForecastQuestion'
          description: Questions keyed by name; each answer is returned under the same key.
          type: object
        reference_date:
          description: >-
            ISO date that anchors dates written without a year in
            `extract_date`, `extract_datetime` and `multi_extract_date` answers.
            Other question types do not read it.
          pattern: ^\d{4}-\d{2}-\d{2}$
          type: string
        session_id:
          description: >-
            A unique identifier for grouping related requests (e.g., a
            conversation or agent workflow). Used for observability grouping in
            Broadcast and private logging; never sent to the provider. If
            provided in both the request body and the x-session-id header, the
            body value takes precedence. Maximum of 256 characters.
          example: session-1234
          maxLength: 256
          type: string
        state:
          anyOf:
            - type: string
            - additionalProperties: {}
              type: object
            - items: {}
              type: array
          default: ''
          description: >-
            The content to evaluate: a plain string, or a JSON object or array
            of related context. Required when any question is `noul`, `choice`,
            `score` or `box`: omitting it then returns 400. A request whose
            questions are all value questions may omit it when it carries
            assets. Value questions read an object or array `state` as its JSON
            serialization, so their span offsets index that string, not the
            original field values; inline `image_url`, `input_audio` and
            `video_url` parts are not read by value questions and are rejected
            with 400.
        trace:
          $ref: '#/components/schemas/TraceConfig'
        user:
          maxLength: 256
          type: string
      required:
        - model
        - questions
      type: object
    DecisionsV1Response:
      properties:
        annotations:
          description: >-
            Sources for the request as a whole, when the provider returns them.
            Not attributed to individual answers.
          items:
            $ref: '#/components/schemas/DecisionsUrlCitationAnnotation'
          type: array
        answers:
          additionalProperties:
            description: >-
              The answer to one question, typed like the question, or a refusal
              of that question.
            discriminator:
              mapping:
                box: '#/components/schemas/DecisionsBoxAnswer'
                choice: '#/components/schemas/DecisionsChoiceAnswer'
                extract_date: '#/components/schemas/DecisionsV1ExtractDateAnswer'
                extract_datetime: '#/components/schemas/DecisionsV1ExtractDatetimeAnswer'
                extract_duration: '#/components/schemas/DecisionsV1ExtractDurationAnswer'
                extract_estimate: '#/components/schemas/DecisionsV1ExtractEstimateAnswer'
                extract_forecast: '#/components/schemas/DecisionsV1ExtractForecastAnswer'
                extract_number: '#/components/schemas/DecisionsV1ExtractNumberAnswer'
                extract_text: '#/components/schemas/DecisionsV1ExtractTextAnswer'
                extract_time: '#/components/schemas/DecisionsV1ExtractTimeAnswer'
                multi_choice: '#/components/schemas/DecisionsMultiChoiceAnswer'
                multi_extract_date: '#/components/schemas/DecisionsV1MultiExtractDateAnswer'
                multi_extract_number: '#/components/schemas/DecisionsV1MultiExtractNumberAnswer'
                multi_extract_text: '#/components/schemas/DecisionsV1MultiExtractTextAnswer'
                noul: '#/components/schemas/DecisionsNoulAnswer'
                refusal: '#/components/schemas/DecisionsRefusalAnswer'
                score: '#/components/schemas/DecisionsScoreAnswer'
              propertyName: type
            oneOf:
              - $ref: '#/components/schemas/DecisionsNoulAnswer'
              - $ref: '#/components/schemas/DecisionsChoiceAnswer'
              - $ref: '#/components/schemas/DecisionsScoreAnswer'
              - $ref: '#/components/schemas/DecisionsBoxAnswer'
              - $ref: '#/components/schemas/DecisionsMultiChoiceAnswer'
              - $ref: '#/components/schemas/DecisionsRefusalAnswer'
              - $ref: '#/components/schemas/DecisionsV1ExtractTextAnswer'
              - $ref: '#/components/schemas/DecisionsV1ExtractNumberAnswer'
              - $ref: '#/components/schemas/DecisionsV1ExtractDateAnswer'
              - $ref: '#/components/schemas/DecisionsV1ExtractTimeAnswer'
              - $ref: '#/components/schemas/DecisionsV1ExtractDatetimeAnswer'
              - $ref: '#/components/schemas/DecisionsV1ExtractDurationAnswer'
              - $ref: '#/components/schemas/DecisionsV1ExtractEstimateAnswer'
              - $ref: '#/components/schemas/DecisionsV1ExtractForecastAnswer'
              - $ref: '#/components/schemas/DecisionsV1MultiExtractTextAnswer'
              - $ref: '#/components/schemas/DecisionsV1MultiExtractNumberAnswer'
              - $ref: '#/components/schemas/DecisionsV1MultiExtractDateAnswer'
          type: object
        id:
          type: string
        model:
          type: string
        provider:
          type: string
        state_text:
          description: >-
            The text that spans index into, when requested through provider
            options.
          type:
            - string
            - 'null'
        truncated:
          description: True when the provider read only a prefix of the state.
          type: boolean
        usage:
          properties:
            cost:
              description: >-
                What OpenRouter charges for the request, in credits. On a BYOK
                request this is the OpenRouter fee only.
              format: double
              type: number
            cost_details:
              $ref: '#/components/schemas/CostDetails'
            image_tokens:
              type: integer
            input_tokens:
              type: integer
            input_tokens_details:
              $ref: '#/components/schemas/DecisionsUsageInputTokensDetails'
            is_byok:
              description: >-
                Whether a request was made using a Bring Your Own Key
                configuration
              type: boolean
            output_tokens:
              type: integer
            passes:
              description: Number of upstream passes when the fields did not fit in one.
              type: integer
            schema_tokens:
              type: integer
            state_tokens:
              type: integer
          required:
            - input_tokens
            - output_tokens
          type: object
      required:
        - model
        - answers
        - usage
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
    PaymentRequiredResponse:
      description: Payment Required - Insufficient credits or quota to complete request
      example:
        error:
          code: 402
          message: Insufficient credits. Add more using https://openrouter.ai/credits
      properties:
        error:
          $ref: '#/components/schemas/PaymentRequiredResponseErrorData'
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
    PayloadTooLargeResponse:
      description: Payload Too Large - Request payload exceeds size limits
      example:
        error:
          code: 413
          message: Request payload too large
      properties:
        error:
          $ref: '#/components/schemas/PayloadTooLargeResponseErrorData'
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
    TooManyRequestsResponse:
      description: Too Many Requests - Rate limit exceeded
      example:
        error:
          code: 429
          message: Rate limit exceeded
      properties:
        error:
          $ref: '#/components/schemas/TooManyRequestsResponseErrorData'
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
    BadGatewayResponse:
      description: Bad Gateway - Provider/upstream API failure
      example:
        error:
          code: 502
          message: Provider returned error
      properties:
        error:
          $ref: '#/components/schemas/BadGatewayResponseErrorData'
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
    EdgeNetworkTimeoutResponse:
      description: Infrastructure Timeout - Provider request timed out at edge network
      example:
        error:
          code: 524
          message: Request timed out. Please try again later.
      properties:
        error:
          $ref: '#/components/schemas/EdgeNetworkTimeoutResponseErrorData'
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
    ProviderOverloadedResponse:
      description: Provider Overloaded - Provider is temporarily overloaded
      example:
        error:
          code: 529
          message: Provider returned error
      properties:
        error:
          $ref: '#/components/schemas/ProviderOverloadedResponseErrorData'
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
    ExtractionAsset:
      additionalProperties: false
      description: >-
        An image or PDF sent once and referenced by its key in the `assets` map.
        `data_base64` is the file in standard base64 with no `data:` prefix.
        Which formats are read is model-specific: a format the model cannot read
        fails with a 400.
      properties:
        data_base64:
          minLength: 1
          pattern: ^(?:[A-Za-z0-9+/]{4})*(?:[A-Za-z0-9+/]{2}==|[A-Za-z0-9+/]{3}=)?$
          type: string
        format:
          enum:
            - png
            - jpg
            - jpeg
            - webp
            - pdf
          type: string
        type:
          enum:
            - image
            - document
          type: string
      required:
        - format
        - data_base64
      type: object
    ProviderPreferences:
      additionalProperties: false
      description: >-
        When multiple model providers are available, optionally indicate your
        routing preference.
      example:
        allow_fallbacks: true
      properties:
        allow_fallbacks:
          description: >
            Whether to allow backup providers to serve requests

            - true: (default) when the primary provider (or your custom
            providers in "order") is unavailable, use the next best provider.

            - false: use only the primary/custom provider, and return the
            upstream error if it's unavailable.
          type:
            - boolean
            - 'null'
        data_collection:
          description: >-
            Data collection setting. If no available model provider meets the
            requirement, your request will return an error.

            - allow: (default) allow providers which store user data
            non-transiently and may train on it


            - deny: use only providers which do not collect user data.
          enum:
            - deny
            - allow
            - null
          example: allow
          type:
            - string
            - 'null'
        enforce_distillable_text:
          description: >-
            Whether to restrict routing to only models that allow text
            distillation. When true, only models where the author has allowed
            distillation will be used.
          example: true
          type:
            - boolean
            - 'null'
        ignore:
          description: >-
            List of provider slugs to ignore. If provided, this list is merged
            with your account-wide ignored provider settings for this request.
          example:
            - openai
            - anthropic
          items:
            anyOf:
              - $ref: '#/components/schemas/ProviderName'
              - type: string
          type:
            - array
            - 'null'
        max_price:
          description: >-
            The object specifying the maximum price you want to pay for this
            request. USD price per million tokens, for prompt and completion.
          properties:
            audio:
              description: Maximum price in USD per audio unit
              type: string
            completion:
              description: Maximum price in USD per million completion tokens
              type: string
            image:
              description: Maximum price in USD per image
              type: string
            prompt:
              description: Maximum price in USD per million prompt tokens
              type: string
            request:
              description: Maximum price in USD per request
              type: string
          type: object
        only:
          description: >-
            List of provider slugs to allow. If provided, this list is merged
            with your account-wide allowed provider settings for this request.
          example:
            - openai
            - anthropic
          items:
            anyOf:
              - $ref: '#/components/schemas/ProviderName'
              - type: string
          type:
            - array
            - 'null'
        options:
          $ref: '#/components/schemas/ProviderOptions'
        order:
          description: >-
            An ordered list of provider slugs. The router will attempt to use
            the first provider in the subset of this list that supports your
            requested model, and fall back to the next if it is unavailable. If
            no providers are available, the request will fail with an error
            message.
          example:
            - openai
            - anthropic
          items:
            anyOf:
              - $ref: '#/components/schemas/ProviderName'
              - type: string
          type:
            - array
            - 'null'
        preferred_max_latency:
          $ref: '#/components/schemas/PreferredMaxLatency'
        preferred_min_throughput:
          $ref: '#/components/schemas/PreferredMinThroughput'
        quantizations:
          description: A list of quantization levels to filter the provider by.
          items:
            $ref: '#/components/schemas/Quantization'
          type:
            - array
            - 'null'
        require_parameters:
          description: >-
            Whether to filter providers to only those that support the
            parameters you've provided. If this setting is omitted or set to
            false, then providers will receive only the parameters they support,
            and ignore the rest.
          type:
            - boolean
            - 'null'
        sort:
          anyOf:
            - $ref: '#/components/schemas/ProviderSort'
            - $ref: '#/components/schemas/ProviderSortConfig'
            - type: 'null'
          description: >-
            The sorting strategy to use for this request, if "order" is not
            specified. When set, no load balancing is performed.
          example: price
        tee:
          description: >-
            Whether to restrict routing to TEE endpoints, where the request is
            encrypted to a key held inside the provider enclave. When true, only
            TEE endpoints will be used.
          example: true
          type:
            - boolean
            - 'null'
        zdr:
          description: >-
            Whether to restrict routing to only ZDR (Zero Data Retention)
            endpoints. When true, only endpoints that do not retain prompts will
            be used.
          example: true
          type:
            - boolean
            - 'null'
      type:
        - object
        - 'null'
    DecisionsBoxQuestion:
      description: >-
        Finds one target in an image in `state` and answers with one bounding
        box (`top`, `bottom`, `left`, `right` as fractions of the image). Served
        by TypeSafe Jev endpoints only; every other provider rejects a box
        question with `400` before anything is sent upstream.
      properties:
        instructions:
          anyOf:
            - type: string
            - additionalProperties: {}
              type: object
            - items: {}
              type: array
          description: >-
            A description of the target to find, naming the image in `state` it
            is in; not a command, and no `criteria`.
        type:
          enum:
            - box
          type: string
      required:
        - type
        - instructions
      type: object
    DecisionsChoiceQuestion:
      properties:
        criteria:
          additionalProperties:
            anyOf:
              - type: string
              - additionalProperties: {}
                type: object
              - items: {}
                type: array
              - type: 'null'
            description: A plain string, or a JSON object or array of structured guidance.
          type: object
        instructions:
          anyOf:
            - type: string
            - additionalProperties: {}
              type: object
            - items: {}
              type: array
            - type: 'null'
          description: A plain string, or a JSON object or array of structured guidance.
        type:
          enum:
            - choice
          type: string
      required:
        - type
        - criteria
      type: object
    DecisionsV1ExtractDateQuestion:
      additionalProperties: false
      description: An ISO date (`YYYY-MM-DD`).
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            null_threshold:
              description: Probability of null above which `value` is null. Default 0.5.
              format: double
              maximum: 1
              minimum: 0
              type: number
            unit:
              description: Unit label for the value.
              type: string
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - extract_date
          type: string
      required:
        - type
      type: object
    DecisionsV1ExtractDatetimeQuestion:
      additionalProperties: false
      description: An ISO date and time.
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            null_threshold:
              description: Probability of null above which `value` is null. Default 0.5.
              format: double
              maximum: 1
              minimum: 0
              type: number
            unit:
              description: Unit label for the value.
              type: string
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - extract_datetime
          type: string
      required:
        - type
      type: object
    DecisionsV1ExtractDurationQuestion:
      additionalProperties: false
      description: A length of time.
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            decimals:
              description: Decimal places kept in `value`.
              maximum: 6
              minimum: 0
              type: integer
            integer:
              description: Whole numbers only.
              type: boolean
            null_threshold:
              description: Probability of null above which `value` is null. Default 0.5.
              format: double
              maximum: 1
              minimum: 0
              type: number
            unit:
              description: seconds, minutes, hours, days, weeks, months or years.
              type: string
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - extract_duration
          type: string
      required:
        - type
      type: object
    DecisionsV1ExtractEstimateQuestion:
      additionalProperties: false
      description: A number or date distribution between `criteria.min` and `criteria.max`.
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            max:
              anyOf:
                - format: double
                  type: number
                - type: string
            min:
              anyOf:
                - format: double
                  type: number
                - type: string
            null_threshold:
              description: >-
                Not read on this field type: no model takes a null threshold
                here, and a request that sets it fails with a 400.
              format: double
              maximum: 1
              minimum: 0
              type: number
            scale:
              enum:
                - linear
                - log
              type: string
            step:
              anyOf:
                - exclusiveMinimum: 0
                  format: double
                  type: number
                - enum:
                    - month
                  type: string
                - enum:
                    - year
                  type: string
            unit:
              description: Unit label for the value.
              type: string
          required:
            - min
            - max
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - extract_estimate
          type: string
      required:
        - type
        - criteria
      type: object
    DecisionsV1ExtractForecastQuestion:
      additionalProperties: false
      description: >-
        A forecast: one estimate per step, `criteria.horizon` steps of
        `criteria.interval`.
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            horizon:
              description: Number of forecast steps.
              maximum: 64
              minimum: 1
              type: integer
            interval:
              enum:
                - step
                - minute
                - hour
                - day
                - week
                - month
                - quarter
                - year
              type: string
            max:
              anyOf:
                - format: double
                  type: number
                - type: string
            min:
              anyOf:
                - format: double
                  type: number
                - type: string
            null_threshold:
              description: >-
                Not read on this field type: no model takes a null threshold
                here, and a request that sets it fails with a 400.
              format: double
              maximum: 1
              minimum: 0
              type: number
            scale:
              enum:
                - linear
                - log
              type: string
            step:
              anyOf:
                - exclusiveMinimum: 0
                  format: double
                  type: number
                - enum:
                    - month
                  type: string
                - enum:
                    - year
                  type: string
            unit:
              description: Unit label for the value.
              type: string
          required:
            - min
            - max
            - horizon
            - interval
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - extract_forecast
          type: string
      required:
        - type
        - criteria
      type: object
    DecisionsV1ExtractNumberQuestion:
      additionalProperties: false
      description: A number read or computed from the state.
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            decimals:
              description: Decimal places kept in `value`.
              maximum: 6
              minimum: 0
              type: integer
            integer:
              description: Whole numbers only.
              type: boolean
            null_threshold:
              description: Probability of null above which `value` is null. Default 0.5.
              format: double
              maximum: 1
              minimum: 0
              type: number
            unit:
              description: Unit label for the value.
              type: string
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - extract_number
          type: string
      required:
        - type
      type: object
    DecisionsV1ExtractTextQuestion:
      additionalProperties: false
      description: A string read from the state.
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            null_threshold:
              description: Probability of null above which `value` is null. Default 0.5.
              format: double
              maximum: 1
              minimum: 0
              type: number
            unit:
              description: Unit label for the value.
              type: string
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - extract_text
          type: string
      required:
        - type
      type: object
    DecisionsV1ExtractTimeQuestion:
      additionalProperties: false
      description: A time of day.
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            null_threshold:
              description: Probability of null above which `value` is null. Default 0.5.
              format: double
              maximum: 1
              minimum: 0
              type: number
            unit:
              description: Unit label for the value.
              type: string
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - extract_time
          type: string
      required:
        - type
      type: object
    DecisionsMultiChoiceQuestion:
      description: >-
        Selects every option in `criteria` that applies, possibly none, in one
        pass. Answered only by endpoints that serve it natively; every other
        endpoint rejects it with `400` before anything is sent upstream.
      properties:
        criteria:
          additionalProperties:
            anyOf:
              - type: string
              - additionalProperties: {}
                type: object
              - items: {}
                type: array
              - type: 'null'
            description: A plain string, or a JSON object or array of structured guidance.
          minProperties: 1
          type: object
        instructions:
          anyOf:
            - type: string
            - additionalProperties: {}
              type: object
            - items: {}
              type: array
            - type: 'null'
          description: A plain string, or a JSON object or array of structured guidance.
        type:
          enum:
            - multi_choice
          type: string
      required:
        - type
        - criteria
      type: object
    DecisionsV1MultiExtractDateQuestion:
      additionalProperties: false
      description: >-
        A list of ISO dates. No current provider reads `criteria.null_threshold`
        on a list; setting it returns 400.
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            null_threshold:
              description: Probability of null above which `value` is null. Default 0.5.
              format: double
              maximum: 1
              minimum: 0
              type: number
            unit:
              description: Unit label for the value.
              type: string
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - multi_extract_date
          type: string
      required:
        - type
      type: object
    DecisionsV1MultiExtractNumberQuestion:
      additionalProperties: false
      description: >-
        A list of numbers. No current provider reads `criteria.null_threshold`
        on a list; setting it returns 400.
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            decimals:
              description: Decimal places kept in `value`.
              maximum: 6
              minimum: 0
              type: integer
            integer:
              description: Whole numbers only.
              type: boolean
            null_threshold:
              description: Probability of null above which `value` is null. Default 0.5.
              format: double
              maximum: 1
              minimum: 0
              type: number
            unit:
              description: Unit label for the value.
              type: string
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - multi_extract_number
          type: string
      required:
        - type
      type: object
    DecisionsV1MultiExtractTextQuestion:
      additionalProperties: false
      description: >-
        A list of strings. Of the current providers only Mercury reads
        `criteria.null_threshold` on a list; the others return 400 when it is
        set.
      properties:
        criteria:
          additionalProperties: false
          description: >-
            Settings for this value type. `type` and `instructions` stay on the
            question, and `multi_extract_*` criteria take no `items`: the
            question type sets the item type.
          properties:
            null_threshold:
              description: Probability of null above which `value` is null. Default 0.5.
              format: double
              maximum: 1
              minimum: 0
              type: number
            unit:
              description: Unit label for the value.
              type: string
          type: object
        instructions:
          description: What the answer should contain.
          type: string
        type:
          enum:
            - multi_extract_text
          type: string
      required:
        - type
      type: object
    DecisionsNoulQuestion:
      properties:
        criteria:
          properties:
            'false':
              anyOf:
                - type: string
                - additionalProperties: {}
                  type: object
                - items: {}
                  type: array
                - type: 'null'
              description: >-
                A plain string, or a JSON object or array of structured
                guidance.
            'true':
              anyOf:
                - type: string
                - additionalProperties: {}
                  type: object
                - items: {}
                  type: array
                - type: 'null'
              description: >-
                A plain string, or a JSON object or array of structured
                guidance.
          type: object
        instructions:
          anyOf:
            - type: string
            - additionalProperties: {}
              type: object
            - items: {}
              type: array
            - type: 'null'
          description: A plain string, or a JSON object or array of structured guidance.
        type:
          enum:
            - noul
          type: string
      required:
        - type
      type: object
    DecisionsV1PredicateQuestion:
      description: >-
        Another name for a `noul` question. It is answered exactly as `noul` and
        its answer has type `noul`.
      properties:
        criteria:
          properties:
            'false':
              anyOf:
                - type: string
                - additionalProperties: {}
                  type: object
                - items: {}
                  type: array
                - type: 'null'
              description: >-
                A plain string, or a JSON object or array of structured
                guidance.
            'true':
              anyOf:
                - type: string
                - additionalProperties: {}
                  type: object
                - items: {}
                  type: array
                - type: 'null'
              description: >-
                A plain string, or a JSON object or array of structured
                guidance.
          type: object
        instructions:
          anyOf:
            - type: string
            - additionalProperties: {}
              type: object
            - items: {}
              type: array
            - type: 'null'
          description: A plain string, or a JSON object or array of structured guidance.
        type:
          enum:
            - predicate
          type: string
      required:
        - type
      type: object
    DecisionsScoreQuestion:
      properties:
        criteria:
          items:
            anyOf:
              - type: string
              - additionalProperties: {}
                type: object
              - items: {}
                type: array
            description: A plain string, or a JSON object or array of structured guidance.
          minItems: 1
          type: array
        instructions:
          anyOf:
            - type: string
            - additionalProperties: {}
              type: object
            - items: {}
              type: array
            - type: 'null'
          description: A plain string, or a JSON object or array of structured guidance.
        type:
          enum:
            - score
          type: string
      required:
        - type
        - criteria
      type: object
    TraceConfig:
      additionalProperties: {}
      description: >-
        Metadata for observability and tracing. Known keys (trace_id,
        trace_name, span_name, generation_name, parent_span_id) have special
        handling. Additional keys are passed through as custom metadata to
        configured broadcast destinations.
      example:
        trace_id: trace-abc123
        trace_name: my-app-trace
      properties:
        generation_name:
          type: string
        parent_span_id:
          type: string
        span_name:
          type: string
        trace_id:
          type: string
        trace_name:
          type: string
      type: object
    DecisionsUrlCitationAnnotation:
      description: >-
        A web source the provider used for this request. Applies to the whole
        request, not to a specific answer.
      properties:
        type:
          enum:
            - url_citation
          type: string
        url_citation:
          properties:
            content:
              type: string
            title:
              type: string
            url:
              type: string
          required:
            - url
          type: object
      required:
        - type
        - url_citation
      type: object
    DecisionsBoxAnswer:
      properties:
        box:
          properties:
            bottom:
              format: double
              type: number
            left:
              format: double
              type: number
            right:
              format: double
              type: number
            top:
              format: double
              type: number
          required:
            - top
            - bottom
            - left
            - right
          type: object
        confidence:
          format: double
          type: number
        type:
          enum:
            - box
          type: string
      required:
        - type
        - box
      type: object
    DecisionsChoiceAnswer:
      properties:
        choice:
          type: string
        confidence:
          format: double
          type: number
        evidence:
          description: >-
            Supporting excerpts for this answer, when available. An empty array
            means the provider returned no excerpts.
          items:
            $ref: '#/components/schemas/DecisionsEvidence'
          type: array
        probabilities:
          additionalProperties:
            format: double
            type: number
          type: object
        type:
          enum:
            - choice
          type: string
      required:
        - type
        - choice
      type: object
    DecisionsV1ExtractDateAnswer:
      properties:
        confidence:
          format: double
          type: number
        guess:
          description: >-
            The most likely value even when `value` is null because `p_null`
            crossed the threshold.
          type: string
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        span:
          description: >-
            Unicode code point offsets [start, end) into the state text: index
            code points (not UTF-16 code units or UTF-8 bytes), so an emoji or
            accented letter counts once. Absent for an answer that has no
            offsets in the state text, for example a null answer, one read from
            an image or a document, or one the provider returned without offsets
            that delimit it.
          items:
            type: integer
          maxItems: 2
          minItems: 2
          type: array
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        type:
          enum:
            - extract_date
          type: string
        value:
          type:
            - string
            - 'null'
      required:
        - type
        - value
      type: object
    DecisionsV1ExtractDatetimeAnswer:
      properties:
        confidence:
          format: double
          type: number
        guess:
          description: >-
            The most likely value even when `value` is null because `p_null`
            crossed the threshold.
          type: string
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        span:
          description: >-
            Unicode code point offsets [start, end) into the state text: index
            code points (not UTF-16 code units or UTF-8 bytes), so an emoji or
            accented letter counts once. Absent for an answer that has no
            offsets in the state text, for example a null answer, one read from
            an image or a document, or one the provider returned without offsets
            that delimit it.
          items:
            type: integer
          maxItems: 2
          minItems: 2
          type: array
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        type:
          enum:
            - extract_datetime
          type: string
        value:
          type:
            - string
            - 'null'
      required:
        - type
        - value
      type: object
    DecisionsV1ExtractDurationAnswer:
      properties:
        confidence:
          format: double
          type: number
        guess:
          description: >-
            The most likely value even when `value` is null because `p_null`
            crossed the threshold.
          format: double
          type: number
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        span:
          description: >-
            Unicode code point offsets [start, end) into the state text: index
            code points (not UTF-16 code units or UTF-8 bytes), so an emoji or
            accented letter counts once. Absent for an answer that has no
            offsets in the state text, for example a null answer, one read from
            an image or a document, or one the provider returned without offsets
            that delimit it.
          items:
            type: integer
          maxItems: 2
          minItems: 2
          type: array
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        type:
          enum:
            - extract_duration
          type: string
        unit:
          description: The unit `value` is expressed in.
          type: string
        value:
          format: double
          type:
            - number
            - 'null'
      required:
        - type
        - value
      type: object
    DecisionsV1ExtractEstimateAnswer:
      properties:
        confidence:
          format: double
          type: number
        guess:
          anyOf:
            - format: double
              type: number
            - type: string
          description: >-
            The most likely value even when `value` is null because `p_null`
            crossed the threshold.
        mean:
          anyOf:
            - format: double
              type: number
            - type: string
        median:
          anyOf:
            - format: double
              type: number
            - type: string
        p_above:
          description: Probability mass above `max`.
          format: double
          type: number
        p_below:
          description: Probability mass below `min`.
          format: double
          type: number
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        p10:
          anyOf:
            - format: double
              type: number
            - type: string
        p90:
          anyOf:
            - format: double
              type: number
            - type: string
        quantiles:
          description: 99 percentiles, present when the provider is asked for quantiles.
          items:
            anyOf:
              - format: double
                type: number
              - type: string
          type: array
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        type:
          enum:
            - extract_estimate
          type: string
        value:
          anyOf:
            - format: double
              type: number
            - type: string
            - type: 'null'
      required:
        - type
        - value
      type: object
    DecisionsV1ExtractForecastAnswer:
      properties:
        confidence:
          format: double
          type: number
        guess:
          description: >-
            The most likely value even when `value` is null because `p_null`
            crossed the threshold.
          items:
            anyOf:
              - format: double
                type: number
              - type: string
          type: array
        mean:
          items:
            anyOf:
              - format: double
                type: number
              - type: string
          type: array
        median:
          items:
            anyOf:
              - format: double
                type: number
              - type: string
          type: array
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        p10:
          items:
            anyOf:
              - format: double
                type: number
              - type: string
          type: array
        p90:
          items:
            anyOf:
              - format: double
                type: number
              - type: string
          type: array
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        steps:
          items:
            $ref: '#/components/schemas/ExtractionForecastStep'
          type: array
        type:
          enum:
            - extract_forecast
          type: string
        value:
          items:
            anyOf:
              - format: double
                type: number
              - type: string
          type:
            - array
            - 'null'
      required:
        - type
        - value
      type: object
    DecisionsV1ExtractNumberAnswer:
      properties:
        confidence:
          format: double
          type: number
        guess:
          description: >-
            The most likely value even when `value` is null because `p_null`
            crossed the threshold.
          format: double
          type: number
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        span:
          description: >-
            Unicode code point offsets [start, end) into the state text: index
            code points (not UTF-16 code units or UTF-8 bytes), so an emoji or
            accented letter counts once. Absent for an answer that has no
            offsets in the state text, for example a null answer, one read from
            an image or a document, or one the provider returned without offsets
            that delimit it.
          items:
            type: integer
          maxItems: 2
          minItems: 2
          type: array
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        type:
          enum:
            - extract_number
          type: string
        value:
          format: double
          type:
            - number
            - 'null'
      required:
        - type
        - value
      type: object
    DecisionsV1ExtractTextAnswer:
      properties:
        confidence:
          format: double
          type: number
        guess:
          description: >-
            The most likely value even when `value` is null because `p_null`
            crossed the threshold.
          type: string
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        span:
          description: >-
            Unicode code point offsets [start, end) into the state text: index
            code points (not UTF-16 code units or UTF-8 bytes), so an emoji or
            accented letter counts once. Absent for an answer that has no
            offsets in the state text, for example a null answer, one read from
            an image or a document, or one the provider returned without offsets
            that delimit it.
          items:
            type: integer
          maxItems: 2
          minItems: 2
          type: array
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        type:
          enum:
            - extract_text
          type: string
        value:
          type:
            - string
            - 'null'
      required:
        - type
        - value
      type: object
    DecisionsV1ExtractTimeAnswer:
      properties:
        confidence:
          format: double
          type: number
        guess:
          description: >-
            The most likely value even when `value` is null because `p_null`
            crossed the threshold.
          type: string
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        span:
          description: >-
            Unicode code point offsets [start, end) into the state text: index
            code points (not UTF-16 code units or UTF-8 bytes), so an emoji or
            accented letter counts once. Absent for an answer that has no
            offsets in the state text, for example a null answer, one read from
            an image or a document, or one the provider returned without offsets
            that delimit it.
          items:
            type: integer
          maxItems: 2
          minItems: 2
          type: array
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        type:
          enum:
            - extract_time
          type: string
        value:
          type:
            - string
            - 'null'
      required:
        - type
        - value
      type: object
    DecisionsMultiChoiceAnswer:
      properties:
        choices:
          description: Every selected option key; empty when no option applies.
          items:
            type: string
          type: array
        confidence:
          description: The probability that `choices` is exactly the right set.
          format: double
          type: number
        probabilities:
          additionalProperties:
            format: double
            type: number
          description: >-
            The probability that each option applies, judged on its own; they
            need not sum to 1.
          type: object
        type:
          enum:
            - multi_choice
          type: string
      required:
        - type
        - choices
      type: object
    DecisionsV1MultiExtractDateAnswer:
      properties:
        confidence:
          format: double
          type: number
        confidences:
          description: One confidence per item of `value`, in the same order.
          items:
            format: double
            type: number
          type: array
        guess:
          items:
            type: string
          type: array
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        spans:
          description: >-
            One span per item of `value`, in the same order; null for an item
            that has no offsets in the state text: one read from an image or a
            document, or one the provider returned without offsets that delimit
            it.
          items:
            description: >-
              Unicode code point offsets [start, end) into the state text: index
              code points (not UTF-16 code units or UTF-8 bytes), so an emoji or
              accented letter counts once.
            items:
              type: integer
            maxItems: 2
            minItems: 2
            type:
              - array
              - 'null'
          type: array
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        type:
          enum:
            - multi_extract_date
          type: string
        value:
          items:
            type: string
          type:
            - array
            - 'null'
      required:
        - type
        - value
      type: object
    DecisionsV1MultiExtractNumberAnswer:
      properties:
        confidence:
          format: double
          type: number
        confidences:
          description: One confidence per item of `value`, in the same order.
          items:
            format: double
            type: number
          type: array
        guess:
          items:
            format: double
            type: number
          type: array
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        spans:
          description: >-
            One span per item of `value`, in the same order; null for an item
            that has no offsets in the state text: one read from an image or a
            document, or one the provider returned without offsets that delimit
            it.
          items:
            description: >-
              Unicode code point offsets [start, end) into the state text: index
              code points (not UTF-16 code units or UTF-8 bytes), so an emoji or
              accented letter counts once.
            items:
              type: integer
            maxItems: 2
            minItems: 2
            type:
              - array
              - 'null'
          type: array
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        type:
          enum:
            - multi_extract_number
          type: string
        value:
          items:
            format: double
            type: number
          type:
            - array
            - 'null'
      required:
        - type
        - value
      type: object
    DecisionsV1MultiExtractTextAnswer:
      properties:
        confidence:
          format: double
          type: number
        confidences:
          description: One confidence per item of `value`, in the same order.
          items:
            format: double
            type: number
          type: array
        guess:
          items:
            type: string
          type: array
        p_null:
          description: Probability that the state contains nothing for this field.
          format: double
          type: number
        source:
          description: >-
            Set to `image` or `document` when the answer was read from an image
            or a PDF rather than the state text.
          enum:
            - state
            - image
            - document
          type: string
        spans:
          description: >-
            One span per item of `value`, in the same order; null for an item
            that has no offsets in the state text: one read from an image or a
            document, or one the provider returned without offsets that delimit
            it.
          items:
            description: >-
              Unicode code point offsets [start, end) into the state text: index
              code points (not UTF-16 code units or UTF-8 bytes), so an emoji or
              accented letter counts once.
            items:
              type: integer
            maxItems: 2
            minItems: 2
            type:
              - array
              - 'null'
          type: array
        spell_confidence:
          description: Confidence in the spelling of text read from an image.
          format: double
          type: number
        type:
          enum:
            - multi_extract_text
          type: string
        value:
          items:
            type: string
          type:
            - array
            - 'null'
      required:
        - type
        - value
      type: object
    DecisionsNoulAnswer:
      properties:
        confidence:
          format: double
          type: number
        evidence:
          description: >-
            Supporting excerpts for this answer, when available. An empty array
            means the provider returned no excerpts.
          items:
            $ref: '#/components/schemas/DecisionsEvidence'
          type: array
        noul:
          format: double
          type: number
        type:
          enum:
            - noul
          type: string
      required:
        - type
        - noul
      type: object
    DecisionsRefusalAnswer:
      description: >-
        The provider declined to answer this question; no value or probabilities
        are returned. Other questions in the same request can still have
        answers.
      properties:
        type:
          enum:
            - refusal
          type: string
      required:
        - type
      type: object
    DecisionsScoreAnswer:
      properties:
        confidence:
          format: double
          type: number
        evidence:
          description: >-
            Supporting excerpts for this answer, when available. An empty array
            means the provider returned no excerpts.
          items:
            $ref: '#/components/schemas/DecisionsEvidence'
          type: array
        legend:
          additionalProperties:
            anyOf:
              - type: string
              - additionalProperties: {}
                type: object
              - items: {}
                type: array
            description: A plain string, or a JSON object or array of structured guidance.
          type: object
        probabilities:
          additionalProperties:
            format: double
            type: number
          type: object
        score:
          format: double
          type: number
        type:
          enum:
            - score
          type: string
      required:
        - type
        - score
      type: object
    CostDetails:
      description: Breakdown of upstream inference costs
      example:
        upstream_inference_completions_cost: 0.0004
        upstream_inference_cost: null
        upstream_inference_prompt_cost: 0.0008
        upstream_inference_request_cost: 0.0005
      properties:
        server_tool_cost:
          description: >-
            Metered server-tool execution cost (for example, shell sandbox time)
            billed for this request, in USD. Matches the billed checkpoint and
            settlement amounts exactly. 0 when a metered server tool ran but
            settled at zero dollars; absent when no metered server tool ran.
          format: double
          type:
            - number
            - 'null'
        upstream_inference_completions_cost:
          format: double
          type: number
        upstream_inference_cost:
          format: double
          type:
            - number
            - 'null'
        upstream_inference_prompt_cost:
          format: double
          type: number
        upstream_inference_request_cost:
          description: >-
            Flat per-request fee charged by the endpoint for this request, in
            USD. Absent when the endpoint has no per-request fee.
          format: double
          type: number
      required:
        - upstream_inference_prompt_cost
        - upstream_inference_completions_cost
      type:
        - object
        - 'null'
    DecisionsUsageInputTokensDetails:
      description: Of `input_tokens`, those the provider served from its prompt cache.
      properties:
        cached_tokens:
          type: integer
      required:
        - cached_tokens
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
    PaymentRequiredResponseErrorData:
      description: Error data for PaymentRequiredResponse
      example:
        code: 402
        message: Insufficient credits. Add more using https://openrouter.ai/credits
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
    PayloadTooLargeResponseErrorData:
      description: Error data for PayloadTooLargeResponse
      example:
        code: 413
        message: Request payload too large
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
    TooManyRequestsResponseErrorData:
      description: Error data for TooManyRequestsResponse
      example:
        code: 429
        message: Rate limit exceeded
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
    BadGatewayResponseErrorData:
      description: Error data for BadGatewayResponse
      example:
        code: 502
        message: Provider returned error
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
    EdgeNetworkTimeoutResponseErrorData:
      description: Error data for EdgeNetworkTimeoutResponse
      example:
        code: 524
        message: Request timed out. Please try again later.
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
    ProviderOverloadedResponseErrorData:
      description: Error data for ProviderOverloadedResponse
      example:
        code: 529
        message: Provider returned error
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
    ProviderName:
      enum:
        - Hyperbolic
        - Modal
        - AkashML
        - AI21
        - AionLabs
        - Alibaba
        - Ambient
        - Ant Digital
        - Baidu
        - Amazon Bedrock
        - Amazon Nova
        - Anthropic
        - Anyscale
        - Arcee AI
        - AssemblyAI
        - AtlasCloud
        - Avian
        - Azure
        - BaseTen
        - BytePlus
        - Black Forest Labs
        - Celeris
        - Cerebras
        - Chutes
        - Cirrascale
        - Claude Platform on AWS
        - Clarifai
        - Cloudflare
        - Cohere
        - Confidential AI
        - CoreWeave
        - Cosine
        - Crucible
        - Crusoe
        - Darkbloom
        - Databricks
        - Decart
        - Deepgram
        - DeepInfra
        - DeepSeek
        - DekaLLM
        - DigitalOcean
        - Doubleword
        - ElevenLabs
        - Fal
        - Featherless
        - Fireworks
        - Fish Audio
        - Friendli
        - GMICloud
        - Google
        - Google AI Studio
        - Groq
        - HeyGen
        - Inception
        - Inceptron
        - InferenceNet
        - Ionstream
        - Infermatic
        - Io Net
        - Inferact vLLM
        - Inflection
        - Inworld
        - Juice
        - KT
        - LangChain
        - Liquid
        - Makora
        - Mara
        - Mancer 2
        - Meta
        - Minimax
        - ModelRun
        - Mistral
        - Modular
        - Moonshot AI
        - Morph
        - VoyageAI by MongoDB
        - TypeSafe
        - Near AI
        - Nebius
        - Nex AGI
        - NextBit
        - Nscale
        - Novita
        - Nvidia
        - Ollama
        - OpenAI
        - OpenInference
        - Ornn
        - Parallel
        - Parasail
        - ParetoAlpha
        - Pareto Inference
        - Particle AI
        - Pearl Research
        - Poolside
        - PrimaLabs
        - PrimeIntellect
        - Perceptron
        - Perplexity
        - Phala
        - Recraft
        - Recursive
        - Reflection
        - Reka
        - Relace
        - Respan
        - River
        - Sail Research
        - Sakana AI
        - SambaNova
        - ScaleDown
        - Seed
        - SiliconFlow
        - Sourceful
        - Speechify
        - StepFun
        - Stealth
        - StreamLake
        - Subquadratic
        - Switchpoint
        - Tencent
        - Tenstorrent
        - Thinking Machines
        - Tinfoil
        - Together
        - Unbiased
        - Upstage
        - Venice
        - Wafer
        - WandB
        - Quiver
        - Krea
        - Runway
        - Xiaomi
        - xAI
        - Z.AI
        - FakeProvider
      example: OpenAI
      type: string
    ProviderOptions:
      description: >-
        Provider-specific options keyed by provider slug. The provider segment
        is case-insensitive; an endpoint tag after `/` must match the endpoint
        slug exactly. Only options for the matched provider are forwarded; the
        rest are ignored. Unrecognized keys are silently dropped.
      example:
        openai:
          max_tokens: 1000
      properties:
        01ai:
          additionalProperties: {}
          type: object
        ai21:
          additionalProperties: {}
          type: object
        aion-labs:
          additionalProperties: {}
          type: object
        akashml:
          additionalProperties: {}
          type: object
        alibaba:
          additionalProperties: {}
          type: object
        amazon-bedrock:
          additionalProperties: {}
          type: object
        amazon-bedrock/claude-on-aws:
          additionalProperties: {}
          type: object
        amazon-nova:
          additionalProperties: {}
          type: object
        ambient:
          additionalProperties: {}
          type: object
        antdigital:
          additionalProperties: {}
          type: object
        anthropic:
          additionalProperties: {}
          type: object
        anthropic/2:
          additionalProperties: {}
          type: object
        anyscale:
          additionalProperties: {}
          type: object
        arcee-ai:
          additionalProperties: {}
          type: object
        assemblyai:
          additionalProperties: {}
          type: object
        atlas-cloud:
          additionalProperties: {}
          type: object
        atoma:
          additionalProperties: {}
          type: object
        avian:
          additionalProperties: {}
          type: object
        azure:
          additionalProperties: {}
          type: object
        baidu:
          additionalProperties: {}
          type: object
        baseten:
          additionalProperties: {}
          type: object
        black-forest-labs:
          additionalProperties: {}
          type: object
        byteplus:
          additionalProperties: {}
          type: object
        celeris:
          additionalProperties: {}
          type: object
        centml:
          additionalProperties: {}
          type: object
        cerebras:
          additionalProperties: {}
          type: object
        chutes:
          additionalProperties: {}
          type: object
        cirrascale:
          additionalProperties: {}
          type: object
        clarifai:
          additionalProperties: {}
          type: object
        claude-on-aws:
          additionalProperties: {}
          type: object
        cloudflare:
          additionalProperties: {}
          type: object
        cohere:
          additionalProperties: {}
          type: object
        confidential-ai:
          additionalProperties: {}
          type: object
        coreweave:
          additionalProperties: {}
          type: object
        cosine:
          additionalProperties: {}
          type: object
        crofai:
          additionalProperties: {}
          type: object
        crucible:
          additionalProperties: {}
          type: object
        crusoe:
          additionalProperties: {}
          type: object
        darkbloom:
          additionalProperties: {}
          type: object
        databricks:
          additionalProperties: {}
          type: object
        decart:
          additionalProperties: {}
          type: object
        deepgram:
          additionalProperties: {}
          type: object
        deepinfra:
          additionalProperties: {}
          type: object
        deepseek:
          additionalProperties: {}
          type: object
        dekallm:
          additionalProperties: {}
          type: object
        digitalocean:
          additionalProperties: {}
          type: object
        doubleword:
          additionalProperties: {}
          type: object
        elevenlabs:
          additionalProperties: {}
          type: object
        enfer:
          additionalProperties: {}
          type: object
        fake-provider:
          additionalProperties: {}
          type: object
        fal:
          additionalProperties: {}
          type: object
        featherless:
          additionalProperties: {}
          type: object
        fireworks:
          additionalProperties: {}
          type: object
        fish-audio:
          additionalProperties: {}
          type: object
        friendli:
          additionalProperties: {}
          type: object
        gmicloud:
          additionalProperties: {}
          type: object
        google-ai-studio:
          additionalProperties: {}
          type: object
        google-vertex:
          additionalProperties: {}
          type: object
        gopomelo:
          additionalProperties: {}
          type: object
        groq:
          additionalProperties: {}
          type: object
        heygen:
          additionalProperties: {}
          type: object
        huggingface:
          additionalProperties: {}
          type: object
        hyperbolic:
          additionalProperties: {}
          type: object
        hyperbolic-quantized:
          additionalProperties: {}
          type: object
        inception:
          additionalProperties: {}
          type: object
        inceptron:
          additionalProperties: {}
          type: object
        inferact-vllm:
          additionalProperties: {}
          type: object
        inference-net:
          additionalProperties: {}
          type: object
        infermatic:
          additionalProperties: {}
          type: object
        inflection:
          additionalProperties: {}
          type: object
        inocloud:
          additionalProperties: {}
          type: object
        inworld:
          additionalProperties: {}
          type: object
        io-net:
          additionalProperties: {}
          type: object
        ionstream:
          additionalProperties: {}
          type: object
        juice:
          additionalProperties: {}
          type: object
        klusterai:
          additionalProperties: {}
          type: object
        krea:
          additionalProperties: {}
          type: object
        kt:
          additionalProperties: {}
          type: object
        lambda:
          additionalProperties: {}
          type: object
        langchain:
          additionalProperties: {}
          type: object
        lepton:
          additionalProperties: {}
          type: object
        liquid:
          additionalProperties: {}
          type: object
        lynn:
          additionalProperties: {}
          type: object
        lynn-private:
          additionalProperties: {}
          type: object
        makora:
          additionalProperties: {}
          type: object
        mancer:
          additionalProperties: {}
          type: object
        mancer-old:
          additionalProperties: {}
          type: object
        mara:
          additionalProperties: {}
          type: object
        meta:
          additionalProperties: {}
          type: object
        minimax:
          additionalProperties: {}
          type: object
        mistral:
          additionalProperties: {}
          type: object
        modal:
          additionalProperties: {}
          type: object
        modelrun:
          additionalProperties: {}
          type: object
        modular:
          additionalProperties: {}
          type: object
        moonshotai:
          additionalProperties: {}
          type: object
        morph:
          additionalProperties: {}
          type: object
        ncompass:
          additionalProperties: {}
          type: object
        near-ai:
          additionalProperties: {}
          type: object
        nebius:
          additionalProperties: {}
          type: object
        nex-agi:
          additionalProperties: {}
          type: object
        nextbit:
          additionalProperties: {}
          type: object
        nineteen:
          additionalProperties: {}
          type: object
        novita:
          additionalProperties: {}
          type: object
        nscale:
          additionalProperties: {}
          type: object
        nvidia:
          additionalProperties: {}
          type: object
        octoai:
          additionalProperties: {}
          type: object
        ollama:
          additionalProperties: {}
          type: object
        open-inference:
          additionalProperties: {}
          type: object
        openai:
          additionalProperties: {}
          type: object
        ornn:
          additionalProperties: {}
          type: object
        parallel:
          additionalProperties: {}
          type: object
        parasail:
          additionalProperties: {}
          type: object
        pareto-alpha:
          additionalProperties: {}
          type: object
        pareto-inference:
          additionalProperties: {}
          type: object
        particle-ai:
          additionalProperties: {}
          type: object
        pearl-research:
          additionalProperties: {}
          type: object
        perceptron:
          additionalProperties: {}
          type: object
        perplexity:
          additionalProperties: {}
          type: object
        phala:
          additionalProperties: {}
          type: object
        poolside:
          additionalProperties: {}
          type: object
        primalabs:
          additionalProperties: {}
          type: object
        primeintellect:
          additionalProperties: {}
          type: object
        quiver:
          additionalProperties: {}
          type: object
        recraft:
          additionalProperties: {}
          type: object
        recursal:
          additionalProperties: {}
          type: object
        recursive:
          additionalProperties: {}
          type: object
        reflection:
          additionalProperties: {}
          type: object
        reka:
          additionalProperties: {}
          type: object
        relace:
          additionalProperties: {}
          type: object
        replicate:
          additionalProperties: {}
          type: object
        respan:
          additionalProperties: {}
          type: object
        river:
          additionalProperties: {}
          type: object
        runway:
          additionalProperties: {}
          type: object
        sail-research:
          additionalProperties: {}
          type: object
        sakana:
          additionalProperties: {}
          type: object
        sakana-ai:
          additionalProperties: {}
          type: object
        sambanova:
          additionalProperties: {}
          type: object
        sambanova-cloaked:
          additionalProperties: {}
          type: object
        scaledown:
          additionalProperties: {}
          type: object
        seed:
          additionalProperties: {}
          type: object
        sf-compute:
          additionalProperties: {}
          type: object
        siliconflow:
          additionalProperties: {}
          type: object
        sourceful:
          additionalProperties: {}
          type: object
        speechify:
          additionalProperties: {}
          type: object
        stealth:
          additionalProperties: {}
          type: object
        stepfun:
          additionalProperties: {}
          type: object
        streamlake:
          additionalProperties: {}
          type: object
        subquadratic:
          additionalProperties: {}
          type: object
        switchpoint:
          additionalProperties: {}
          type: object
        targon:
          additionalProperties: {}
          type: object
        tencent:
          additionalProperties: {}
          type: object
        tenstorrent:
          additionalProperties: {}
          type: object
        thinkingmachines:
          additionalProperties: {}
          type: object
        tinfoil:
          additionalProperties: {}
          type: object
        together:
          additionalProperties: {}
          type: object
        together-lite:
          additionalProperties: {}
          type: object
        typesafe:
          additionalProperties: {}
          type: object
        ubicloud:
          additionalProperties: {}
          type: object
        unbiased:
          additionalProperties: {}
          type: object
        upstage:
          additionalProperties: {}
          type: object
        venice:
          additionalProperties: {}
          type: object
        voyageai:
          additionalProperties: {}
          type: object
        wafer:
          additionalProperties: {}
          type: object
        wandb:
          additionalProperties: {}
          type: object
        wandb-legacy:
          additionalProperties: {}
          type: object
        xai:
          additionalProperties: {}
          type: object
        xiaomi:
          additionalProperties: {}
          type: object
        z-ai:
          additionalProperties: {}
          type: object
      type: object
    PreferredMaxLatency:
      anyOf:
        - format: double
          type: number
        - $ref: '#/components/schemas/PercentileLatencyCutoffs'
        - type: 'null'
      description: >-
        Preferred maximum latency (in seconds). Can be a number (applies to p50)
        or an object with percentile-specific cutoffs. Endpoints above the
        threshold(s) may still be used, but are deprioritized in routing. When
        using fallback models, this may cause a fallback model to be used
        instead of the primary model if it meets the threshold.
      example: 5
    PreferredMinThroughput:
      anyOf:
        - format: double
          type: number
        - $ref: '#/components/schemas/PercentileThroughputCutoffs'
        - type: 'null'
      description: >-
        Preferred minimum throughput (in tokens per second). Can be a number
        (applies to p50) or an object with percentile-specific cutoffs.
        Endpoints below the threshold(s) may still be used, but are
        deprioritized in routing. When using fallback models, this may cause a
        fallback model to be used instead of the primary model if it meets the
        threshold.
      example: 100
    Quantization:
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
      example: fp16
      type: string
    ProviderSort:
      description: The provider sorting strategy (price, throughput, latency)
      enum:
        - price
        - throughput
        - latency
        - exacto
      example: price
      type: string
    ProviderSortConfig:
      description: The provider sorting strategy (price, throughput, latency)
      example:
        by: price
        partition: model
      properties:
        by:
          description: The provider sorting strategy (price, throughput, latency)
          enum:
            - price
            - throughput
            - latency
            - exacto
            - null
          example: price
          type:
            - string
            - 'null'
        partition:
          description: >-
            Partitioning strategy for sorting: "model" (default) groups
            endpoints by model before sorting (fallback models remain
            fallbacks), "none" sorts all endpoints together regardless of model.
          enum:
            - model
            - none
            - null
          example: model
          type:
            - string
            - 'null'
      type: object
    DecisionsEvidence:
      description: >-
        A supporting excerpt with offsets in the provider’s formatted input, a
        relevance score and references to the original input.
      properties:
        end:
          type: integer
        native_sources:
          description: >-
            Original LangSmith references that needed conversion to a path or
            lacked a complete range. Only references with both offsets also
            appear in sources.
          items:
            $ref: '#/components/schemas/DecisionsNativeEvidenceSource'
          type: array
        score:
          format: double
          type: number
        sources:
          items:
            $ref: '#/components/schemas/DecisionsEvidenceSource'
          type: array
        start:
          type: integer
        text:
          type: string
      required:
        - start
        - end
        - text
        - score
        - sources
      type: object
    ExtractionForecastStep:
      properties:
        mean:
          anyOf:
            - format: double
              type: number
            - type: string
        median:
          anyOf:
            - format: double
              type: number
            - type: string
        p_above:
          description: Probability mass above `max`.
          format: double
          type: number
        p_below:
          description: Probability mass below `min`.
          format: double
          type: number
        p10:
          anyOf:
            - format: double
              type: number
            - type: string
        p90:
          anyOf:
            - format: double
              type: number
            - type: string
        quantiles:
          description: 99 percentiles, present when the provider is asked for quantiles.
          items:
            anyOf:
              - format: double
                type: number
              - type: string
          type: array
        value:
          anyOf:
            - format: double
              type: number
            - type: string
            - type: 'null'
      required:
        - value
      type: object
    PercentileLatencyCutoffs:
      description: >-
        Percentile-based latency cutoffs. All specified cutoffs must be met for
        an endpoint to be preferred.
      example:
        p50: 5
        p90: 10
      properties:
        p50:
          description: Maximum p50 latency (seconds)
          format: double
          type:
            - number
            - 'null'
        p75:
          description: Maximum p75 latency (seconds)
          format: double
          type:
            - number
            - 'null'
        p90:
          description: Maximum p90 latency (seconds)
          format: double
          type:
            - number
            - 'null'
        p99:
          description: Maximum p99 latency (seconds)
          format: double
          type:
            - number
            - 'null'
      type: object
    PercentileThroughputCutoffs:
      description: >-
        Percentile-based throughput cutoffs. All specified cutoffs must be met
        for an endpoint to be preferred.
      example:
        p50: 100
        p90: 50
      properties:
        p50:
          description: Minimum p50 throughput (tokens/sec)
          format: double
          type:
            - number
            - 'null'
        p75:
          description: Minimum p75 throughput (tokens/sec)
          format: double
          type:
            - number
            - 'null'
        p90:
          description: Minimum p90 throughput (tokens/sec)
          format: double
          type:
            - number
            - 'null'
        p99:
          description: Minimum p99 throughput (tokens/sec)
          format: double
          type:
            - number
            - 'null'
      type: object
    DecisionsNativeEvidenceSource:
      properties:
        block:
          description: Zero-based content block index, or null for plain text.
          type:
            - integer
            - 'null'
        end:
          type: integer
        message:
          type: integer
        path:
          items:
            $ref: '#/components/schemas/DecisionsNativePathSegment'
          type: array
        start:
          type: integer
      required:
        - message
        - block
      type: object
    DecisionsEvidenceSource:
      description: >-
        A text range located by a path (optionally relative to a message) or by
        a message and block pair.
      properties:
        block:
          description: Zero-based content block index within the specified message.
          type: integer
        end:
          type: integer
        message:
          description: Zero-based message index in the input.
          type: integer
        path:
          description: >-
            Field names and array indices from state, or from the specified
            message, to the source text.
          items:
            anyOf:
              - type: string
              - type: integer
          type: array
        start:
          type: integer
      required:
        - start
        - end
      type: object
    DecisionsNativePathSegment:
      anyOf:
        - type: string
        - type: integer
  securitySchemes:
    apiKey:
      description: API key as bearer token in Authorization header
      scheme: bearer
      type: http

````
