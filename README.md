# Kling Avatar 2.0 API Examples for PoYo

[![Model page](https://img.shields.io/badge/Model%20page-kling--avatar--2--0-84cc16)](https://poyo.ai/models/kling-avatar-2-0)
[![API docs](https://img.shields.io/badge/API%20docs-docs.poyo.ai-22d3ee)](https://docs.poyo.ai/api-manual/video-series/kling-avatar-2-0)
[![License: MIT](https://img.shields.io/badge/License-MIT-111827)](LICENSE)
[![Main examples](https://img.shields.io/badge/Main%20examples-PoyoAPI%2Fpoyo--examples-0f172a?logo=github)](https://github.com/PoyoAPI/poyo-examples)

Focused server-side examples for building audio-driven talking avatar workflows with Kling Avatar 2.0 on PoYo.

Kling Avatar 2.0 is useful for narration avatars, product explainers, multilingual creator tools, and audio-driven character videos from one image and one voice track.

[Try on PoYo](https://poyo.ai/models/kling-avatar-2-0) | [Get API Key](https://poyo.ai/dashboard/api-key) | [Docs](https://docs.poyo.ai/api-manual/video-series/kling-avatar-2-0) | [Pricing](https://poyo.ai/pricing) | [Main Examples](https://github.com/PoyoAPI/poyo-examples)

## What This Repo Covers

- Talking avatar generation with `kling-avatar-2.0/standard`
- Higher-quality path with `kling-avatar-2.0/pro`
- Image and audio input request patterns
- Async task flow with polling and webhooks
- cURL and Node.js backend examples

## Quick Start

```bash
cp .env.example .env
export POYO_API_KEY="your-api-key"
```

Run the Node.js example:

```bash
cd node
npm start
```

Keep `POYO_API_KEY` on the server. Do not expose it in browser code, mobile apps, screenshots, or public logs.

## Production Pattern

- Keep `POYO_API_KEY` on the server
- Submit a generation task
- Store `data.task_id`
- Poll status while testing
- Use `callback_url` webhooks in production

## Models

This repo uses `kling-avatar-2.0/standard` and `kling-avatar-2.0/pro`.

## Examples

| Path | What it covers |
| --- | --- |
| [`curl/generate.md`](curl/generate.md) | Copy-paste async submit request. |
| [`node/`](node/) | Native Node.js backend example with polling. |
| [`docs/prompt-examples.md`](docs/prompt-examples.md) | Practical prompts for product workflows and creative tests. |
| [`docs/production-notes.md`](docs/production-notes.md) | Security and reliability notes before launch. |
| [`webhooks/express-webhook/`](webhooks/express-webhook/) | Minimal Express receiver for PoYo callbacks. |

## Run Checks

```bash
make check
```

On Windows:

```powershell
./scripts/check.ps1
```

## License

MIT
