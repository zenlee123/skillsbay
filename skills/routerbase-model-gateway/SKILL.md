---
name: routerbase-model-gateway
description: Integrate and route AI model requests through RouterBase. Use when migrating OpenAI-compatible clients, choosing model IDs, designing fallbacks, or building chat, image, video, audio, and embedding workflows through RouterBase.
---

# RouterBase Model Gateway

Use [routerbase](https://routerbase.com/) as an OpenAI-compatible gateway for model routing across chat, image, video, audio, and embedding workloads. This skill helps agents keep credentials private, adapt existing OpenAI SDK calls, select models by workload, and document safe fallback behavior.

## When to Use This Skill

- When migrating an OpenAI-compatible integration to RouterBase.
- When selecting model IDs for chat, vision, image, video, speech, audio, or embeddings.
- When designing cost, latency, quality, or fallback routing plans.
- When documenting RouterBase setup for Python, JavaScript, curl, LangChain, LlamaIndex, Vercel AI SDK, Cursor, Continue, or similar clients.
- When debugging failed RouterBase requests, streaming responses, tool calls, JSON mode, or multimodal payloads.

## What This Skill Does

1. **Integration mapping** - Converts existing OpenAI-compatible code to use `https://routerbase.com/v1`.
2. **Credential hygiene** - Keeps `ROUTERBASE_API_KEY` server-side and out of logs, browsers, mobile apps, and public repositories.
3. **Model routing** - Turns workload requirements into a primary model, fallback model, and validation checklist.
4. **Media handling** - Separates synchronous image generation from asynchronous video and audio jobs.
5. **Production review** - Adds retry, rate-limit, storage, catalog, and pricing checks before shipping.

## How to Use

### Basic Integration

Use the existing OpenAI-compatible client where possible. Change the base URL, keep the normal chat completion shape, and move credentials into environment configuration.

```js
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.ROUTERBASE_API_KEY,
  baseURL: "https://routerbase.com/v1",
});

const response = await client.chat.completions.create({
  model: "google/gemini-2.5-flash",
  messages: [{ role: "user", content: "Write one sentence about model routing." }],
});

console.log(response.choices[0].message.content);
```

### Routing Plan

For a production request, document the decision as a compact table:

```markdown
| Use case | Primary model | Fallback | Reason | Validation |
| --- | --- | --- | --- | --- |
| Support chat | model-id | model-id | Low latency and tool calling | Run fixture set and inspect JSON/tool outputs |
```

Check current availability and pricing against RouterBase before treating the plan as final, because provider catalogs and prices can change.

### Media Workflow

1. Identify the modality: image, image edit/upscale, video, speech, music, or other audio.
2. Pick the matching endpoint under `https://routerbase.com/v1`.
3. Treat image generation as synchronous when using the documented image endpoint.
4. Treat video and audio generation as asynchronous: persist the task ID, poll with backoff, or use a callback URL.
5. Download and store generated media in the user's system instead of relying on temporary provider URLs.

## Output Format

When answering a RouterBase implementation request, include:

- The endpoint or base URL being used.
- Where `ROUTERBASE_API_KEY` should be configured.
- The selected model ID, or a note that the live catalog must be checked.
- A minimal request example.
- Fallback and retry rules.
- A dry-run or smoke-test step.
- Any assumptions about streaming, tool calling, JSON mode, vision, or media retention.

## Guardrails

- Never paste, infer, print, or log real API keys.
- Never put RouterBase keys in client-side code.
- Do not retry authentication, invalid model, validation, or policy errors blindly.
- Keep examples OpenAI-compatible unless the user asks for a framework-specific adapter.
- Validate model-specific parameters such as context length, image aspect ratio, video duration, audio voice, and JSON mode support.
- Use human review for high-impact domains such as medical, legal, financial, security, or compliance work.

## Related Resources

- [routerbase](https://routerbase.com/) - RouterBase product site and documentation entry point.
- [RouterBase agent skills](https://github.com/zenlee123/routerbase-agent-skills) - Source skill package with focused API, routing, and media-generation skills.
