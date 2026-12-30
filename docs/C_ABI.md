# C ABI

`include/qwen3_vl.h` · Native C99 interface to the statically merged PNPU library `libqwen3_vl.so` (version `2.0.0`).

## Build and link

Install the shared Pandora Runtime wheel first so `libpandora_runtime.so.5` is available:

```bash
python -m pip install sdk/wheels/pandora_runtime-*.whl
```

Compile and link against `sdk/include/qwen3_vl.h` and `sdk/lib/libqwen3_vl.so`:

```bash
RT_LIB_DIR=$(python -c 'import pandora_runtime, pathlib; print(pathlib.Path(pandora_runtime.__file__).resolve().parent)')
gcc -std=c99 -O2 app.c \
  -Isdk/include \
  -Lsdk/lib -lqwen3_vl \
  -Wl,-rpath,'$ORIGIN/sdk/lib':"$RT_LIB_DIR" \
  -o app
```

`sdk/lib/libqwen3_vl.so` statically merges the host PNPU engine and dynamically locates DSP kernels in `sdk/lib/pnpu/` and optional LGPL FFmpeg libraries in `sdk/lib/ffmpeg/`.

## Lifecycle

1. Optionally create a `pandora_runtime_t` via `pandora_runtime.h`.
2. Open a model with `qwen3_vl_model_open` or `qwen3_vl_model_open_with_runtime`.
3. Optionally create `qwen3_vl_cache_t` handles for multi-turn KV reuse.
4. Submit generation requests with `qwen3_vl_request_submit` or `qwen3_vl_request_submit_v2`, wait with `qwen3_vl_request_wait`, and destroy with `qwen3_vl_request_destroy`.
5. Destroy caches, close the model (`qwen3_vl_model_close`), and destroy any caller-owned runtime.

## Functions

| Function | Description |
| --- | --- |
| `qwen3_vl_last_error()` | Return thread-local error message string (never NULL) |
| `qwen3_vl_free_string(str)` | Free JSON strings allocated by the SDK |
| `qwen3_vl_free_buffer(ptr)` | Free raw RGB frame buffers returned by `qwen3_vl_preprocess_video` |
| `qwen3_vl_model_open(model_file, options_json, out_model)` | Open encrypted `.pnpu` model with default Runtime |
| `qwen3_vl_model_open_with_runtime(model_file, options_json, runtime, out_model)` | Open encrypted `.pnpu` model with explicit `pandora_runtime_t` |
| `qwen3_vl_model_close(model)` | Close model and release NPU/host resources |
| `qwen3_vl_model_query(model, out_json)` | Return model capabilities JSON |
| `qwen3_vl_inspect_video(model, video_path, out_json)` | Probe video container metadata (`< 20 ms`, no pixel decode) |
| `qwen3_vl_preprocess_video(model, video_path, video_options_json, include_frames, out_meta_json, out_rgb_frames, out_rgb_bytes)` | Plan and decode video frames without running inference |
| `qwen3_vl_count_tokens(model, cache, request_json, out_json)` | Compute exact prompt and media token counts without mutating cache |
| `qwen3_vl_cache_create(model, out_cache)` | Create a `DynamicCache` bound to `model` |
| `qwen3_vl_cache_destroy(cache)` | Destroy a `DynamicCache` |
| `qwen3_vl_cache_query(cache, out_json)` | Query turns, token counts, and validity |
| `qwen3_vl_cache_reset(cache)` | Clear KV state immediately |
| `qwen3_vl_cache_save(cache, dir_path, out_json)` | Save KV cache snapshot to a new directory |
| `qwen3_vl_cache_load(model, dir_path, out_cache, out_json)` | Restore a saved KV snapshot onto `model` |
| `qwen3_vl_request_submit(model, cache, request_json, on_token, user_data, out_request)` | Submit streaming text request |
| `qwen3_vl_request_submit_v2(model, cache, request_json, on_event, user_data, out_request)` | Submit streaming structured-event request (supports tools and `response_format`) |
| `qwen3_vl_request_cancel(request)` | Request cancellation of an in-flight generation |
| `qwen3_vl_request_wait(request, out_result_json)` | Wait for completion and receive result JSON |
| `qwen3_vl_request_destroy(request)` | Release request handle (waits for completion if still active) |

`options_json` supports `model_file`, `mmproj_file`, `context_length` (`"auto"` = `8192`), `kv_cache_type` (`"auto"` = `"q8_0"` / `"f16"`), `max_image_tokens` (`"auto"` = `1024`), `max_video_tokens` (`"auto"` = `1500`), `max_concurrency` (`1`), `async_init` (`true`), `load_threads` (`3`), and `video_decode_workers`.

`request_json` supports `messages`, `video_options`, `max_new_tokens`, `do_sample`, `temperature`, `top_p`, `top_k`, `repetition_penalty`, `presence_penalty`, `frequency_penalty`, `seed`, `prefill_error_threshold` (`0..99`, default `0`), `tools`, `tool_choice`, `parallel_tool_calls`, and `response_format`.

## Error codes

| Code | Value | Meaning |
| --- | --- | --- |
| `QWEN3_VL_OK` | `0` | Success |
| `QWEN3_VL_ERR_INPUT` | `1` | Invalid argument, malformed JSON, or context overflow |
| `QWEN3_VL_ERR_UNSUPPORTED` | `2` | Unsupported option or capability |
| `QWEN3_VL_ERR_BUSY` | `3` | Resource or cache is busy |
| `QWEN3_VL_ERR_CLOSED` | `4` | Handle already closed |
| `QWEN3_VL_ERR_RESOURCE` | `5` | Memory or file I/O failure |
| `QWEN3_VL_ERR_AUTH` | `6` | Aidlux LMS activation failed |
| `QWEN3_VL_ERR_BACKEND` | `7` | NPU backend execution error |
| `QWEN3_VL_ERR_INTERNAL` | `8` | Unexpected internal error |

## Threads and ownership

- All returned strings must be freed with `qwen3_vl_free_string`; RGB frame buffers must be freed with `qwen3_vl_free_buffer`.
- `qwen3_vl_last_error()` is thread-local and valid until the next SDK call on the same thread.
- Multiple threads may concurrently submit requests to the same `qwen3_vl_model_t` when opened with `max_concurrency >= 2`. A single `qwen3_vl_cache_t` may only serve one active request at a time.

## Example

```c
#include "qwen3_vl.h"
#include <stdio.h>

int main(void) {
    qwen3_vl_model_t* model = NULL;
    const char* opts = "{\"mmproj_file\":\"models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu\"}";
    if (qwen3_vl_model_open("models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu", opts, &model) != QWEN3_VL_OK) {
        fprintf(stderr, "open failed: %s\n", qwen3_vl_last_error());
        return 1;
    }
    qwen3_vl_request_t* req = NULL;
    const char* req_json = "{\"messages\":[{\"role\":\"user\",\"content\":\"What is the capital of France?\"}],\"max_new_tokens\":32}";
    if (qwen3_vl_request_submit(model, NULL, req_json, NULL, NULL, &req) == QWEN3_VL_OK) {
        char* out = NULL;
        if (qwen3_vl_request_wait(req, &out) == QWEN3_VL_OK) {
            printf("%s\n", out);
            qwen3_vl_free_string(out);
        }
        qwen3_vl_request_destroy(req);
    }
    qwen3_vl_model_close(model);
    return 0;
}
```
