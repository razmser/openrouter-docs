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

# Guide a Video with Reference Images

> Use reference images to influence video subject, style, or identity without exact frame control

Use this guide when you need to add reference-to-video generation where images influence the output without forcing exact first or last frames.

By the end, your implementation should submit a reference-to-video job with `input_references`.

> [!TIP]
>
> For reusable agent knowledge across projects, install the [openrouter-video skill](https://github.com/OpenRouterTeam/skills/tree/main/skills/openrouter-video).

## Before you start

You need:

* An OpenRouter API key available as `OPENROUTER_API_KEY`
* Node.js 20 or newer
* One or more public HTTPS image URLs, starting with `REFERENCE_IMAGE_URL`
* A model that supports reference-to-video, confirmed from the current OpenRouter video docs or model description

> [!TIP]
>
> If you haven't chosen a model yet, read [Choose a Video Generation Model](choose-video-model.md) first. It helps you pick one based on clip duration, output shape, input type, audio, provider controls, and cost.

Use the API reference pages as the source of truth for exact fields:

* [Create video generation request](../../api/api-reference/video-generation/submit-a-video-generation-request.md)
* [List video generation models](../../api/api-reference/video-generation/list-all-video-generation-models.md)
* [TypeScript SDK video generation reference](../../client-sdks/typescript/sdks/videogeneration/README.md)

Use `input_references` for visual guidance. Use `frame_images` only when you need exact frame control.

Use stable, directly downloadable image URLs. Some providers cannot fetch image URLs that require cookies, redirects through HTML pages, bot checks, or unusual headers.

> [!WARNING]
>
> Submitting `POST /api/v1/videos` starts a real video generation job and may spend OpenRouter credits.

The video models endpoint doesn't expose a dedicated structured reference-image field for every provider. Confirm reference support from the model description or current docs before you submit:

```bash lines theme={null}
curl https://openrouter.ai/api/v1/videos/models
```

```typescript title="TypeScript" lines theme={null}
const response = await fetch('https://openrouter.ai/api/v1/videos/models');
const models = await response.json();
```

```python title="Python" lines theme={null}
import requests  # pip install requests

models = requests.get("https://openrouter.ai/api/v1/videos/models").json()
```

```go title="Go" lines theme={null}
resp, err := http.Get("https://openrouter.ai/api/v1/videos/models")
if err != nil {
	log.Fatal(err)
}
defer resp.Body.Close()

body, err := io.ReadAll(resp.Body)
if err != nil {
	log.Fatal(err)
}
fmt.Println(string(body))

```

Example model output excerpt:

```json expandable lines theme={null}
{
  "id": "bytedance/seedance-2.0-fast",
  "supported_durations": [
    4,
    5,
    6,
    7,
    8,
    9,
    10,
    11,
    12,
    13,
    14,
    15
  ],
  "supported_resolutions": ["480p", "720p"],
  "supported_aspect_ratios": [
    "1:1",
    "3:4",
    "9:16",
    "4:3",
    "16:9",
    "21:9",
    "9:21"
  ]
}
```

For `bytedance/seedance-2.0-fast`, the model list can confirm the example `duration`, `resolution`, and `aspect_ratio`; reference-image support may still need confirmation from the model description or docs.

## Step 1: Write a prompt that tells the model how to use the references

Reference images work best when the prompt explains what should stay consistent.

```text lines theme={null}
Create a 4-second product video of the same backpack from the reference image.
Keep the shape, color, and logo placement consistent.
Place it on a wet city sidewalk at night with neon reflections.
Use a slow orbiting camera move and realistic lighting.
```

## Step 2: Submit the reference-to-video job

Set `OPENROUTER_API_ORIGIN` to `https://eu.openrouter.ai` or `https://us.openrouter.ai` for regional routing. Leave it unset to use `https://openrouter.ai`.

Build the video request with `input_references` when the images should guide subject, identity, or style. Unlike `frame_images`, reference images are not exact frame anchors.

Example request shape:

```js expandable lines theme={null}
const apiKey = process.env.OPENROUTER_API_KEY;
const referenceImageUrl = process.env.REFERENCE_IMAGE_URL;

if (!apiKey) {
  throw new Error("Set OPENROUTER_API_KEY first.");
}

if (!referenceImageUrl) {
  throw new Error(
    "Set REFERENCE_IMAGE_URL to a directly downloadable image URL.",
  );
}

const apiOrigin = process.env.OPENROUTER_API_ORIGIN || "https://openrouter.ai";
if (!["https://openrouter.ai", "https://eu.openrouter.ai", "https://us.openrouter.ai"].includes(apiOrigin)) {
  throw new Error("Invalid OpenRouter API origin.");
}

const response = await fetch(`${apiOrigin}/api/v1/videos`, {
  method: "POST",
  redirect: "error",
  headers: {
    Authorization: `Bearer ${apiKey}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "bytedance/seedance-2.0-fast",
    prompt:
      "Create a 4-second product video of the same backpack from the reference image. Keep the shape, color, and logo placement consistent. Place it on a wet city sidewalk at night with neon reflections. Use a slow orbiting camera move and realistic lighting.",
    duration: 4,
    resolution: "720p",
    aspect_ratio: "16:9",
    generate_audio: false,
    input_references: [
      {
        type: "image_url",
        image_url: {
          url: referenceImageUrl,
        },
      },
    ],
  }),
});

if (!response.ok) {
  throw new Error(await response.text());
}

const job = await response.json();
console.log(job);
```

The submit call returns the job fields immediately. In the QA run, the submitted job later completed and downloaded with this final summary:

```json lines theme={null}
{
  "id": "Mu1opxXnpIIpwMhwFl8v",
  "status": "completed",
  "polls": ["pending", "pending", "pending", "pending", "completed"],
  "output_path": "reference-video.mp4",
  "bytes": 2020562
}
```

## Step 3: Add more references when consistency matters

Some models can use multiple reference images. Before doing this in production, check the current docs or model description for the selected model. Start with the smallest number of references that gives you enough consistency.

```js expandable lines theme={null}
const characterSideUrl = process.env.CHARACTER_SIDE_URL;
const styleReferenceUrl = process.env.STYLE_REFERENCE_URL;

if (!characterSideUrl || !styleReferenceUrl) {
  throw new Error("Set CHARACTER_SIDE_URL and STYLE_REFERENCE_URL first.");
}

const inputReferences = [
  {
    type: "image_url",
    image_url: { url: referenceImageUrl },
  },
  {
    type: "image_url",
    image_url: { url: characterSideUrl },
  },
  {
    type: "image_url",
    image_url: { url: styleReferenceUrl },
  },
];
```

```bash title="cURL" lines theme={null}
if [ -z "$REFERENCE_IMAGE_URL" ] || [ -z "$CHARACTER_SIDE_URL" ] || [ -z "$STYLE_REFERENCE_URL" ]; then
  echo "Set REFERENCE_IMAGE_URL, CHARACTER_SIDE_URL, and STYLE_REFERENCE_URL first." >&2
  exit 1
fi

INPUT_REFERENCES=$(jq -n \
  --arg ref "$REFERENCE_IMAGE_URL" \
  --arg side "$CHARACTER_SIDE_URL" \
  --arg style "$STYLE_REFERENCE_URL" \
  '[$ref, $side, $style] | map({type: "image_url", image_url: {url: .}})')

# --argjson inserts the array as JSON. --arg would insert it as a quoted string.
REQUEST_BODY=$(jq -n \
  --argjson input_references "$INPUT_REFERENCES" \
  '{
    model: "bytedance/seedance-2.0-fast",
    prompt: "Create a 4-second product video of the same backpack from the reference image. Keep the shape, color, and logo placement consistent. Place it on a wet city sidewalk at night with neon reflections. Use a slow orbiting camera move and realistic lighting.",
    duration: 4,
    resolution: "720p",
    aspect_ratio: "16:9",
    generate_audio: false,
    input_references: $input_references
  }')
```

Then set `input_references` in the request body to `inputReferences`. In the cURL tab, `REQUEST_BODY` already holds the step 2 request with the array in place: submit it to `POST /api/v1/videos` with `-d "$REQUEST_BODY"`.

Request shape for the optional multi-reference path:

```json lines theme={null}
[
  {
    "type": "image_url",
    "image_url": { "url": "https://your-domain.example/character-front.jpg" }
  },
  {
    "type": "image_url",
    "image_url": { "url": "https://your-domain.example/character-side.jpg" }
  },
  {
    "type": "image_url",
    "image_url": { "url": "https://your-domain.example/style-reference.jpg" }
  }
]
```

## Use a face with Seedance 2.x

`bytedance/seedance-2.5` and `bytedance/seedance-2.0` reject reference or frame images and videos that may show a real person. Requests fail with the error `The request failed because the input image 'content[1]' may contain real person`. Photos and videos of real people are not supported on these models through OpenRouter.

To use a face with these models, generate it first:

1. Generate the face with `bytedance-seed/seedream-5-5` or `bytedance-seed/seedream-5-0-lite` via the [image generation API](../../api/api-reference/images/generate-an-image.md).
2. Within 30 days, send the returned image unmodified as a data URL in place of the rejected one in `input_references` or `frame_images`.

Edited, cropped, or re-hosted copies may fail the check. Output from `bytedance-seed/seedream-4.5` does not qualify.

This workaround only applies to requests that run on OpenRouter's BytePlus account. With your own BytePlus key (BYOK), the face must be generated on that same BytePlus account, so a Seedream image generated through OpenRouter can still be rejected.

## Step 4: Poll and download

After submission, poll the returned `polling_url` from a server route, worker, or job runner. Poll with a limit, stop on terminal failure, then download the selected `unsigned_urls` entry as returned. Both requests use your API key on the configured OpenRouter origin only. If you use a signed link from `urls` instead, follow its redirect without sending your API key.

Example polling and download helper:

```js expandable lines theme={null}
import { writeFile } from "node:fs/promises";

function openrouterGet(link) {
  if (!link?.startsWith(`${apiOrigin}/api/v1/videos/`)) {
    throw new Error(`Expected a video URL on ${apiOrigin}.`);
  }
  return fetch(link, {
    headers: { Authorization: `Bearer ${apiKey}` },
    redirect: "error",
  });
}

async function waitForVideo(job) {
  let current = job;

  for (let attempt = 1; attempt <= 60; attempt += 1) {
    if (current.status === "completed") {
      return current;
    }

    if (current.status === "failed") {
      throw new Error(current.error ?? "Video generation failed.");
    }

    if (["cancelled", "expired"].includes(current.status)) {
      throw new Error(current.error ?? `Video generation ${current.status}.`);
    }

    await new Promise((resolve) => setTimeout(resolve, 30_000));

    const response = await openrouterGet(job.polling_url);

    if (!response.ok) {
      throw new Error(await response.text());
    }

    current = await response.json();
  }

  throw new Error("Video generation did not complete after 60 attempts.");
}

async function downloadVideo(job, outputIndex = 0) {
  const response = await openrouterGet(job.unsigned_urls?.[outputIndex]);

  if (!response.ok) {
    throw new Error(await response.text());
  }

  return Buffer.from(await response.arrayBuffer());
}

const completedJob = await waitForVideo(job);
const videoBuffer = await downloadVideo(completedJob);
await writeFile("reference-video.mp4", videoBuffer);
console.log("Saved reference-video.mp4");
```

The QA run saved the finished video after polling completed:

```text lines theme={null}
Saved reference-video.mp4
```

## Check your work

The output should borrow subject, style, or identity cues from the reference images while still following the generated scene described in the prompt. The implementation should produce a playable MP4 from the completed job.
