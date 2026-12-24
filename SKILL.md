---
name: jenvid
description: Use when user wants AI image, video or lip-sync generation, campaign/ad/product video. NOT for ad copy only or editing footage without generation.
---
Connect MCP https://jenvid.com/mcp with Bearer API key. List models, confirm prompt/duration/price, generate, poll task, return result. Starter $5=50 credits up to 625 images/83 videos. https://jenvid.com

# JenVid

JenVid is a hosted MCP server for AI image, video, and lip-sync generation (models such as HappyWan, Seedance, Wan, and Kling Video). Use this skill when the user wants an actual generated asset: a product shot, campaign or ad video, social clip, talking-head/lip-sync video, or image variations. Do not use it for writing ad copy alone, or for trimming/editing existing footage when nothing needs to be generated.

## Setup

- Endpoint: `https://jenvid.com/mcp` (Streamable HTTP, hosted and remote — nothing to install).
- Auth: send the user's JenVid API key as a Bearer token (`Authorization: Bearer YOUR_API_KEY`). Never print, log, or commit the key.
- No key or no credits: point the user to https://jenvid.com. There is no free trial; the starter pack is $5 for 50 credits ($0.10/credit), enough for up to 625 images or 83 videos depending on model and duration. Credits are prepaid, there is no subscription, and credits are valid 30 days.

## Tools

- `list_models` — live catalog of image, video, and lip-sync models with supported durations, aspect ratios, resolutions, input types (text, image, audio), and per-generation price. Always call this first; model names and prices change.
- `get_model` — full parameter schema for one model before generating with it.
- `generate` — start a generation task. Typical inputs: `model`, `prompt`, and depending on the model `duration`, `aspect_ratio`, `resolution`, a reference/start image, or audio for lip-sync.
- `get_task` — poll a task by ID for status and, when finished, the result URL.
- `cancel_task` — cancel a queued or running task the user no longer wants.
- `get_balance` — remaining credits.

## Workflow

1. Clarify the brief if it is underspecified: subject, style, aspect ratio (16:9, 9:16 for reels/shorts, 1:1), duration for video, and any reference image or audio.
2. Call `list_models`, pick the model that fits the medium and budget, and check its schema with `get_model`.
3. Before generating, confirm with the user: the exact prompt, model, duration/aspect ratio, and the fixed price in credits. Generation spends real credits, so never generate on a vague brief or an unconfirmed price.
4. Call `generate`, keep the returned task ID, and poll `get_task` at reasonable intervals until it succeeds or fails. Video tasks can take minutes — tell the user it is rendering instead of going silent.
5. Return the result URL with the model, duration, and credits spent. Offer one concrete variation (different aspect ratio, longer cut, new seed/prompt tweak) rather than regenerating unprompted.

## Prompting guidance

- Images: name subject, setting, lighting, camera/lens feel, style, and what to avoid. For product shots, describe background, surface, and hero angle.
- Video: describe one clear action per clip, camera movement (static, slow push-in, pan, orbit), mood, and how the shot should end; short, single-action prompts render more reliably than multi-scene stories.
- Lip-sync: confirm the portrait image and the audio/script first, keep the script short, and warn that likeness consent matters — only animate people the user has rights to use.
- Campaign work: generate a still key visual first and get approval before spending credits on the video version.

## Errors and limits

- Insufficient balance: report the balance from `get_balance` and the price of the requested generation; do not top up or buy credits for the user.
- Failed generation: credits for failed generations are automatically refunded — say so, show the error, and suggest a prompt or model change before retrying.
- 401/403: the key is missing or invalid; ask the user to check it instead of retrying.
- Task stuck: keep polling for a few minutes, then report the task ID and status so the user can check later; do not start a duplicate paid generation.

## Guardrails

- Every generation costs credits: confirm prompt, duration, and price first, and never batch-generate variations without explicit approval of the total cost.
- Do not generate deceptive content: fake endorsements, impersonation of real people without consent, or misleading product claims.
- Respect copyrighted characters, logos, and likenesses unless the user owns the rights.

Docs: https://jenvid.com/docs/mcp · Pricing and credits: https://jenvid.com
