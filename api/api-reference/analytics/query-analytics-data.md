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

# Query analytics data

> Execute an analytics query with specified metrics, dimensions, filters, and time range. Custom access requires an organization-scoped key with `analytics:read`; grouping or filtering by `api_key_id` or `api_key_tag` also requires `api_keys:read`, and by `user` requires `org_members:read` for organization accounts. Key hash filters resolve only non-deleted ordinary keys. Workspace-scoped keys with base Read Only or Read Write access can query only their own workspace: a `workspace` filter naming another workspace is refused, legacy rows with no workspace are excluded (including for the default workspace), and possible-cache metrics such as `possible_cached_tokens` return 400. [Management key](../../../guides/overview/auth/management-api-keys.md) required.



## OpenAPI

````yaml /openapi/openapi.yaml post /analytics/query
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
  /analytics/query:
    post:
      tags:
        - Analytics
      summary: Query analytics data
      description: >-
        Execute an analytics query with specified metrics, dimensions, filters,
        and time range. Custom access requires an organization-scoped key with
        `analytics:read`; grouping or filtering by `api_key_id` or `api_key_tag`
        also requires `api_keys:read`, and by `user` requires `org_members:read`
        for organization accounts. Key hash filters resolve only non-deleted
        ordinary keys. Workspace-scoped keys with base Read Only or Read Write
        access can query only their own workspace: a `workspace` filter naming
        another workspace is refused, legacy rows with no workspace are excluded
        (including for the default workspace), and possible-cache metrics such
        as `possible_cached_tokens` return 400. [Management
        key](/docs/guides/overview/auth/management-api-keys) required.
      operationId: queryAnalytics
      requestBody:
        content:
          application/json:
            example:
              dimensions:
                - model
              granularity: day
              limit: 100
              metrics:
                - request_count
              time_range:
                end: '2025-01-08T00:00:00Z'
                start: '2025-01-01T00:00:00Z'
            schema:
              properties:
                api_key_tag_key:
                  description: >-
                    Tag key to group by when `dimensions` includes
                    `api_key_tag`, e.g. `team`. Each API key has at most one
                    value per tag key, so groups do not overlap: keys with the
                    tag group under its value, and keys with the tag but no
                    value under the key name. Keys without the tag are left out
                    of the results. Without this field, each `key:value` tag is
                    its own group and a key with several tags counts toward
                    each.
                  example: team
                  maxLength: 32
                  minLength: 1
                  type: string
                classifier_dimensions:
                  description: >-
                    Group results by custom classifier tags, breaking down
                    metrics by the specified dimension values. Requires an
                    active classifier on the workspace.
                  properties:
                    classifier_id:
                      description: UUID of the classifier whose tags to group by.
                      example: 550e8400-e29b-41d4-a716-446655440000
                      format: uuid
                      type: string
                    dimension_names:
                      items:
                        description: >-
                          Classifier dimension name (snake_case identifier).
                          Each name becomes its own column key in the response;
                          providing two names cross-groups results by both
                          dimensions. With no names, the response uses
                          `clf_dimension_name`/`clf_dimension_value` columns
                          (one row per dimension/value pair).
                        example: department
                        pattern: ^[a-zA-Z_][a-zA-Z0-9_]{0,63}$
                        type: string
                      maxItems: 2
                      type: array
                    include_nulls:
                      description: >-
                        When true, also include generations that have no tag
                        from this classifier. Defaults to false, which returns
                        only classified generations.
                      type: boolean
                  required:
                    - classifier_id
                  type: object
                classifier_filters:
                  description: >-
                    Filter results to generations with specific classifier tag
                    values. Can be combined with classifier_dimensions (must use
                    the same classifier_id) or used independently with standard
                    dimensions.
                  properties:
                    classifier_id:
                      description: >-
                        UUID of the classifier whose tags to filter by. Must
                        match classifier_dimensions.classifier_id when both are
                        specified.
                      example: 550e8400-e29b-41d4-a716-446655440000
                      format: uuid
                      type: string
                    filters:
                      items:
                        $ref: '#/components/schemas/ClassifierFiltersFilter'
                      maxItems: 10
                      minItems: 1
                      type: array
                  required:
                    - classifier_id
                    - filters
                  type: object
                dimensions:
                  items:
                    description: >-
                      Dimension to group by (up to 3). More than 2 requires
                      every metric, dimension and filter to be available from
                      the activity rollups, or for token-kind metrics from their
                      daily rollup; otherwise the request fails with 400. Use
                      the /meta endpoint for available dimensions.
                    example: model
                    type: string
                  maxItems: 3
                  type: array
                filters:
                  items:
                    $ref: '#/components/schemas/Filter'
                  maxItems: 20
                  type: array
                granularity:
                  description: Time granularity
                  example: day
                  type: string
                group_limit:
                  description: >-
                    Maximum rows per distinct combination of dimensions. When
                    omitted on time-series queries (granularity + dimensions),
                    auto-computed to avoid truncating time windows. Explicit
                    values override the default and may truncate time buckets if
                    set lower than the number of buckets in the range. Ignored
                    when no dimensions are specified.
                  example: 100
                  type: integer
                limit:
                  description: >-
                    Maximum total rows returned. Defaults to 1000. On
                    time-series queries with dimensions and no explicit
                    group_limit, the server may raise this to accommodate the
                    expected number of unique time-bucket/dimension
                    combinations.
                  type: integer
                metrics:
                  items:
                    description: >-
                      Metric name. Spend metrics are in USD: `total_usage` is
                      credit spend plus BYOK spend, `credits_usage` is credit
                      spend only, and `byok_usage` is BYOK spend only. /meta
                      lists the public metric catalog, and a few metrics in it
                      are unavailable to workspace-scoped keys. A raw-only
                      metric such as `p50_throughput` moves the query to raw
                      generations, where `byok_usage` and `total_usage` omit
                      external inference cost for rows without a provider key
                      ID, such as on-prem gateway traffic.
                    example: request_count
                    type: string
                  minItems: 1
                  type: array
                order_by:
                  properties:
                    direction:
                      enum:
                        - asc
                        - desc
                      type: string
                    field:
                      description: >-
                        Field to order by: a metric included in `metrics` (or
                        "request_count", which may be ordered by without being
                        requested), a requested dimension, or "date".
                      example: request_count
                      type: string
                  required:
                    - field
                    - direction
                  type: object
                time_range:
                  properties:
                    end:
                      description: >-
                        ISO 8601 UTC timestamp. Must include seconds
                        (YYYY-MM-DDTHH:MM:SSZ; fractional seconds allowed);
                        minute-precision timestamps are rejected.
                      example: '2027-12-31T23:59:59Z'
                      format: date-time
                      type: string
                    start:
                      description: >-
                        ISO 8601 UTC timestamp. Must include seconds
                        (YYYY-MM-DDTHH:MM:SSZ; fractional seconds allowed);
                        minute-precision timestamps are rejected.
                      example: '2027-12-31T23:59:59Z'
                      format: date-time
                      type: string
                  required:
                    - start
                    - end
                  type: object
              required:
                - metrics
              type: object
        required: true
      responses:
        '200':
          content:
            application/json:
              example:
                data:
                  data:
                    - date__day: '2025-01-01T00:00:00.000Z'
                      request_count: 1500
                  metadata:
                    query_time_ms: 42
                    row_count: 1
                    truncated: false
              schema:
                properties:
                  data:
                    properties:
                      cachedAt:
                        format: double
                        type: number
                      data:
                        items:
                          description: A row of analytics data with metric/dimension values
                          type: object
                        type: array
                      metadata:
                        properties:
                          query_time_ms:
                            format: double
                            type: number
                          row_count:
                            type: integer
                          truncated:
                            type: boolean
                        required:
                          - query_time_ms
                          - row_count
                          - truncated
                        title: Metadata
                        type: object
                      warnings:
                        description: >-
                          Warnings about filter resolution issues (e.g.
                          unresolvable api_key_id hashes). The query still runs
                          normally; these inform the caller that some filter
                          values could not be resolved.
                        items:
                          type: string
                        type: array
                    required:
                      - data
                      - metadata
                    type: object
                required:
                  - data
                type: object
          description: Analytics query results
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
        '408':
          content:
            application/json:
              example:
                error:
                  code: 408
                  message: Operation timed out. Please try again later.
              schema:
                $ref: '#/components/schemas/RequestTimeoutResponse'
          description: Request Timeout - Operation exceeded time limit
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
    ClassifierFiltersFilter:
      anyOf:
        - $ref: '#/components/schemas/ClassifierScalarFilter'
        - $ref: '#/components/schemas/ClassifierSetFilter'
    Filter:
      anyOf:
        - $ref: '#/components/schemas/ScalarFilter'
        - $ref: '#/components/schemas/SetFilter'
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
    RequestTimeoutResponse:
      description: Request Timeout - Operation exceeded time limit
      example:
        error:
          code: 408
          message: Operation timed out. Please try again later.
      properties:
        error:
          $ref: '#/components/schemas/RequestTimeoutResponseErrorData'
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
    ClassifierScalarFilter:
      properties:
        field:
          description: >-
            Classifier dimension name to filter on (snake_case identifier, e.g.
            "department", "work_type").
          example: department
          pattern: ^[a-zA-Z_][a-zA-Z0-9_]{0,63}$
          type: string
        operator:
          $ref: '#/components/schemas/ClassifierScalarFilterOperator'
        value:
          anyOf:
            - type: string
            - format: double
              type: number
          description: Scalar (string or number) filter value.
          example: Engineering
      required:
        - field
        - operator
        - value
      type: object
    ClassifierSetFilter:
      properties:
        field:
          description: >-
            Classifier dimension name to filter on (snake_case identifier, e.g.
            "department", "work_type").
          example: department
          pattern: ^[a-zA-Z_][a-zA-Z0-9_]{0,63}$
          type: string
        operator:
          $ref: '#/components/schemas/ClassifierSetFilterOperator'
        value:
          description: Array of scalar filter values.
          example:
            - Engineering
            - Support
          items:
            anyOf:
              - type: string
              - format: double
                type: number
          type: array
      required:
        - field
        - operator
        - value
      type: object
    ScalarFilter:
      properties:
        field:
          description: >-
            Dimension to filter on. Use the /meta endpoint for available
            dimensions.
          example: model
          type: string
        operator:
          $ref: '#/components/schemas/ScalarFilterOperator'
        value:
          anyOf:
            - type: string
            - format: double
              type: number
          description: >-
            Several dimensions are enriched in responses (returned as
            human-readable labels), but filters must use the underlying ID:
            `api_key_id` — numeric ID (from generation metadata) or key hash
            (64-char hex from GET /api/v1/keys, resolved server-side); `user` —
            Clerk user ID (e.g. "user_abc123"), not the display name;
            `workspace` — workspace UUID, not the workspace name (filtering or
            grouping by the account default workspace also covers activity
            recorded before workspace resolution existed, which is attributed to
            that default workspace); `app` — numeric app ID, not the app title;
            `model` — permaslug (e.g. "openai/gpt-4o"), not the display name;
            `endpoint` — endpoint UUID, returned as is (the same `endpoint_id`
            /activity reports). Other dimensions (provider, origin, country,
            etc.) are not enriched and accept the value as returned.
      required:
        - field
        - operator
        - value
      type: object
    SetFilter:
      properties:
        field:
          description: >-
            Dimension to filter on. Use the /meta endpoint for available
            dimensions.
          example: model
          type: string
        include_unset:
          description: >-
            Include rows where the dimension has no value. Applies only to
            dimensions that have an unset bucket.
          type: boolean
        operator:
          $ref: '#/components/schemas/SetFilterOperator'
        value:
          items:
            anyOf:
              - type: string
              - format: double
                type: number
            description: >-
              Several dimensions are enriched in responses (returned as
              human-readable labels), but filters must use the underlying ID:
              `api_key_id` — numeric ID (from generation metadata) or key hash
              (64-char hex from GET /api/v1/keys, resolved server-side); `user`
              — Clerk user ID (e.g. "user_abc123"), not the display name;
              `workspace` — workspace UUID, not the workspace name (filtering or
              grouping by the account default workspace also covers activity
              recorded before workspace resolution existed, which is attributed
              to that default workspace); `app` — numeric app ID, not the app
              title; `model` — permaslug (e.g. "openai/gpt-4o"), not the display
              name; `endpoint` — endpoint UUID, returned as is (the same
              `endpoint_id` /activity reports). Other dimensions (provider,
              origin, country, etc.) are not enriched and accept the value as
              returned.
          type: array
      required:
        - field
        - operator
        - value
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
    RequestTimeoutResponseErrorData:
      description: Error data for RequestTimeoutResponse
      example:
        code: 408
        message: Operation timed out. Please try again later.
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
    ClassifierScalarFilterOperator:
      description: >-
        Equality operator taking a scalar filter value. Ordered comparisons are
        not available because classification values are strings.
      enum:
        - eq
        - neq
      example: eq
      type: string
    ClassifierSetFilterOperator:
      description: Set-membership operator taking an array filter value.
      enum:
        - in
        - not_in
      example: in
      type: string
    ScalarFilterOperator:
      description: Comparison operator taking a scalar filter value.
      enum:
        - eq
        - neq
        - gt
        - gte
        - lt
        - lte
      example: eq
      type: string
    SetFilterOperator:
      description: Set-membership operator taking an array filter value.
      enum:
        - in
        - not_in
      example: in
      type: string
  securitySchemes:
    apiKey:
      description: API key as bearer token in Authorization header
      scheme: bearer
      type: http

````
