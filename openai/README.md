# OpenAI API

OpenAI-compatible HTTP server and Web UI for Qwen3-VL-2B on PNPU. Full HTTP protocol details are in [HTTP_API.md](HTTP_API.md).

## Quick start

Start the server from the Demo root directory:

```bash
source .venv/bin/activate
sh openai/start.sh \
  --model-file models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu \
  --mmproj-file models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu
```

Use `--no-web` to run API-only without the Web UI.

### CLI options

| Flag | Default | Description |
| --- | --- | --- |
| `--model-file` | required | Path to encrypted LM `.pnpu` file |
| `--mmproj-file` | `None` | Path to encrypted vision projector `.pnpu` file (required for image/video) |
| `--context-length` | `auto` | Context length (`auto` = `8192`, or integer `>= 512`) |
| `--kv-cache-type` | `auto` | KV cache precision (`auto` -> `q8_0`, or `f16`) |
| `--max-image-tokens` | `auto` | Max visual tokens per image (`auto` = `1024`, range `64..4096`) |
| `--max-video-tokens` | `auto` | Max visual tokens per video (`auto` = `1500`, range `128..4096`) |
| `--performance-mode` | `None` | Hardware performance mode (`burst`, `balanced`, `power_saver`, etc.) |
| `--device-id` | `0` | NPU device ID (`0`, `1`, or comma-separated `0,1` on IQ9) |
| `--max-concurrency` | `1` | Concurrent request slots sharing one model instance |
| `--async-init` / `--no-async-init` | enabled | Parallel model initialization |
| `--load-threads` | `3` | Parallel initialization thread count |
| `--max-tokens` | `0` | Web UI output token cap (`0` = unlimited) |
| `--host` / `--port` | `0.0.0.0` / `7860` | Listen address and port |
| `--no-web` | off | Disable Web UI |

In a second terminal on the device:

```bash
source .venv/bin/activate
pip install -r openai/requirements.txt
sh openai/examples/curl/text_chat.sh
```

Sample output:

```json
{"id":"chatcmpl-8172b1b508c6c3b348013916","object":"chat.completion","created":1798541417,"model":"qwen3-vl-2b","choices":[{"index":0,"message":{"role":"assistant","content":"The capital of France is Paris."},"finish_reason":"stop"}],"usage":{"prompt_tokens":21,"completion_tokens":7,"total_tokens":28,"prompt_tokens_details":{"cached_tokens":0}}}
```

Omitting sampling parameters in API requests defaults to greedy decoding with unlimited output length. Recommended sampling profiles (from `models.json`):
- **Vision-Language (VL)**: `temperature=0.7`, `top_p=0.8`, `top_k=20`, `repetition_penalty=1.0`, `presence_penalty=1.5`
- **Text-only**: `temperature=1.0`, `top_p=1.0`, `top_k=40`, `repetition_penalty=1.0`, `presence_penalty=2.0`
- Optional per-request `prefill_error_threshold` (`0..99`, default `0`) is accepted alongside sampling parameters in `/v1/chat/completions` and `/v1/responses`.

## Examples

| Script | Description |
| --- | --- |
| `openai/examples/python/01_text_chat.py` | Streaming text chat |
| `openai/examples/python/02_image_chat.py` | Image understanding (`samples/images/sample_frame.png`) |
| `openai/examples/python/03_video_chat.py` | Video understanding with `video_options` (`samples/videos/home_security_nvr.mp4`) |
| `openai/examples/python/04_multi_turn.py` | Multi-turn conversation with `previous_response_id` and `/reset` |
| `openai/examples/python/05_concurrency.py` | Multi-client concurrent streaming and conversation isolation |
| `openai/examples/python/06_tool_calling.py` | Two-turn function calling and `response_format=json_schema` |
| `openai/examples/curl/text_chat.sh` | Minimal `curl` chat completion request |

## Save and load a conversation

API requests are stateless by default and are not persisted unless `store: true`, `conversation`, or `previous_response_id` is passed. See `openai/examples/python/04_multi_turn.py` for saving, continuing, and resetting a server-side conversation.

## Web page

Open `https://<device-ip>:7860/?token=…` printed at startup. The Web UI supports text, image, and video inputs, automatically switches recommended sampling presets between multimodal and text-only turns, displays context usage with a `Reset context` button, and exposes `Prefill error threshold (%)`.

## Call it from another machine

Remote clients must connect over HTTPS using the printed bearer token (or a custom key via `--api-key-file`):

```bash
curl -k https://<device-ip>:7860/v1/models -H "Authorization: Bearer <token>"
```

Localhost calls on the device (`http://localhost:7860/v1`) do not require a key.

## Limits

- Only one model instance is loaded per server process.
- Video uploads are subject to `video_options` limits (`max_frames` up to `64`); see [docs/VIDEO_OPTIONS.md](../docs/VIDEO_OPTIONS.md).
