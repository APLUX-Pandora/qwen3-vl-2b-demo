# Python API

`pandora_qwen3_vl` · Multimodal Python SDK for Qwen3-VL-2B on PNPU.

## Quick start

```python
from pandora_qwen3_vl import LanguageModel

with LanguageModel.from_pretrained(
    "models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu",
    mmproj_file="models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu",
) as model:
    result = model.generate(
        [
            {
                "role": "user",
                "content": [
                    {"type": "image", "image": "samples/images/sample_frame.png"},
                    {"type": "text", "text": "Describe what is happening in this image concisely."},
                ],
            }
        ],
        max_new_tokens=96,
        do_sample=True,
        temperature=0.7,
        top_p=0.8,
        top_k=20,
        repetition_penalty=1.0,
        presence_penalty=1.5,
    )
    print(result.text)
```

## API overview

| Symbol | Purpose |
| --- | --- |
| `LanguageModel.from_pretrained(model_file, *, mmproj_file=None, ...)` | Load encrypted `.pnpu` model and optional vision projector |
| `model.generate(messages, *, ...)` | Synchronous generation returning `GenerationResult` |
| `model.generate_stream(messages, *, ...)` | Streaming generation returning `GenerationStream` context manager |
| `model.count_tokens(messages, *, ...)` | Exact prompt/media token budget estimation without pixel decode or cache mutation |
| `model.inspect_video(path)` | Fast video container probe (`< 20 ms`, no pixel decode) |
| `model.preprocess_video(path, *, video_options=None, include_frames=False)` | Standalone frame planning & decoding returning `VideoPreprocessResult` |
| `model.capabilities` | Read-only capability dictionary |
| `DynamicCache()` | Explicit multi-turn KV cache (`query()`, `reset()`, `save(path)`, `DynamicCache.load(path, model)`, `close()`) |
| `Runtime`, `CpuOptions`, `PnpuOptions` | Hardware affinity, NPU device, and performance mode settings (see [Runtime API](RUNTIME_API.md)) |

## Parameters

### `LanguageModel.from_pretrained`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_file` | `str \| PathLike` | required | Path to encrypted LM `.pnpu` file |
| `mmproj_file` | `str \| PathLike \| None` | `None` | Path to encrypted vision projector `.pnpu` file (required for image/video inputs) |
| `context_length` | `int \| "auto"` | `"auto"` | Context length (`"auto"` = `8192`, range `512..train_ctx`) |
| `kv_cache_type` | `"auto" \| "q8_0" \| "f16"` | `"auto"` | KV cache precision (`"auto"` resolves to `"q8_0"`) |
| `max_image_tokens` | `int \| "auto"` | `"auto"` | Max visual tokens per image (`"auto"` = `1024`, range `64..4096`) |
| `max_video_tokens` | `int \| "auto"` | `"auto"` | Max visual tokens per video (`"auto"` = `1500`, range `128..4096`, `<= context_length - 512`) |
| `runtime` | `Runtime \| None` | `None` | Optional shared `Runtime` (invalid type raises `InputError`) |
| `max_concurrency` | `int` | `1` | Maximum concurrent requests sharing one model instance (`1..64`) |
| `async_init` | `bool` | `True` | Enable parallel initialization on load |
| `load_threads` | `int` | `3` | Parallel initialization thread count when `async_init=True` (`>= 1`) |
| `video_decode_workers` | `int \| None` | `None` | Optional host CPU video decode worker count (`>= 1`) |

### `generate` and `generate_stream`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `messages` | `list[dict]` | required | Chat messages (`system`, `user`, `assistant`, `tool`). Multimodal `content` is a list of `{"type": "text"\|"image"\|"video", ...}` parts. |
| `max_new_tokens` | `int \| None` | `None` | Output token cap (`None` = unlimited up to context window) |
| `do_sample` | `bool \| None` | `None` | `False` (default when omitted) = deterministic greedy; `True` = sampling |
| `temperature` | `float \| None` | `None` | Sampling temperature (requires `do_sample=True` if explicitly set) |
| `top_p` | `float \| None` | `None` | Nucleus sampling threshold (requires `do_sample=True` if explicitly set) |
| `top_k` | `int \| None` | `None` | Top-k sampling limit (requires `do_sample=True` if explicitly set) |
| `repetition_penalty` | `float \| None` | `None` | Repetition penalty (`> 0`, `1.0` = disabled) |
| `presence_penalty` | `float \| None` | `None` | OpenAI-style presence penalty (`-2.0..2.0`, `0.0` = disabled) |
| `frequency_penalty` | `float \| None` | `None` | OpenAI-style frequency penalty (`-2.0..2.0`, `0.0` = disabled) |
| `seed` | `int \| None` | `None` | RNG seed (`None` = `42`) |
| `prefill_error_threshold` | `int \| None` | `None` | Per-request integer percentage `0..99` controlling adaptive high-precision prefill compensation (`None`/`0` = full-speed default; `10` or `20` recommended for high-precision OCR/reasoning). Stateless per request; reported in `statistics["prefill_error_threshold"]`. |
| `past_key_values` | `DynamicCache \| None` | `None` | Multi-turn KV cache. Follow-up turns on an active cache must pass only the new user or tool message. |
| `video_options` | `dict \| None` | `None` | Video frame sampling options; see [Video options](../docs/VIDEO_OPTIONS.md) |
| `tools` | `list[dict] \| None` | `None` | OpenAI-format function tool definitions |
| `tool_choice` | `str \| dict \| None` | `None` | `"auto"`, `"none"`, `"required"`, or `{"type": "function", "function": {"name": "..."}}` |
| `parallel_tool_calls` | `bool \| None` | `None` | Allow multiple tool calls in one turn |
| `response_format` | `dict \| None` | `None` | `{"type": "text"}`, `{"type": "json_object"}`, or `{"type": "json_schema", "json_schema": {"name": "...", "schema": {...}}}` |

Recommended sampling profiles (from `models.json`, sourced from `Qwen/Qwen3-VL-2B-Instruct` README and `generation_config.json`):

| Profile | `do_sample` | `temperature` | `top_p` | `top_k` | `repetition_penalty` | `presence_penalty` |
| --- | --- | --- | --- | --- | --- | --- |
| `default` (Vision-Language) | `True` | `0.7` | `0.8` | `20` | `1.0` | `1.5` |
| `text` (Text-only) | `True` | `1.0` | `1.0` | `40` | `1.0` | `2.0` |

Default system prompt is `""` (empty). Passing `system` on a follow-up turn of an active `DynamicCache` raises `InputError`.

## Results and cleanup

### `GenerationResult`

- `text`: generated assistant text
- `thinking`: `""` (Qwen3-VL-2B-Instruct is non-thinking)
- `audio`: `None`
- `tool_calls`: tuple of `{"id", "name", "arguments"}` mappings when tools are invoked
- `finish_reason`: `"stop"`, `"tool_calls"`, `"length"`, or `"cancelled"`
- `statistics`: read-only dict with `context_tokens`, `new_prefill_tokens`, `cached_tokens`, `generated_tokens`, `lm_ttft_ms`, `decode_tokens_per_second`, `vision_ms`, `video_preprocess_ms`, `total_native_request_ms`, and `prefill_error_threshold`

### Errors

All SDK exceptions inherit from `GenerationError` and expose a read-only `category` attribute:

| Exception | `category` | Meaning |
| --- | --- | --- |
| `InputError` | `"input"` | Invalid argument, malformed message, or `code="context_length_exceeded"` |
| `UnsupportedFeatureError` | `"unsupported"` | Requested capability or option is not supported |
| `BusyError` | `"busy"` | Active stream or in-use cache blocks the operation |
| `ClosedError` | `"closed"` | Model, stream, or cache is already closed |
| `ResourceError` | `"resource"` | Memory or I/O allocation failure |
| `AuthorizationError` | `"authorization"` | Aidlux LMS activation check failed |
| `BackendError` | `"backend"` | Native NPU execution failure |
| `InferenceError` | `"internal"` | Unexpected internal error |

### Lifecycle

Use `with LanguageModel.from_pretrained(...) as model:`. Close active streams before closing the model; idle `DynamicCache` instances bound to the model are closed automatically when the model closes.

## Advanced

- **Context budget & reset**: call `cache.query()` to inspect `turns`, `system_tokens`, `turn_tokens`, `logical_history_tokens`, and `remaining_tokens`; call `cache.reset()` to clear KV state immediately.
- **KV snapshots**: `cache.save(dir_path)` persists KV state to disk; `DynamicCache.load(dir_path, model)` restores it onto a compatible model instance.
- **Concurrency**: set `max_concurrency=2` (or higher) to serve concurrent text/image/video requests with isolated `DynamicCache` sessions.
