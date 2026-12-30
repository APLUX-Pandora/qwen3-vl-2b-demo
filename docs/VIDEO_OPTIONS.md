# Video Options & Preprocessing

Qwen3-VL-2B decodes local video files natively in C++ using dynamically loaded minimal LGPL FFmpeg libraries bundled in `sdk/lib/ffmpeg/`.

## 1. Supported `video_options` Parameters

| Key | Type | Default | Valid Range | Description |
| --- | --- | --- | --- | --- |
| `mode` | `str` | `"frames"` | `"frames"` | Video preprocessing mode |
| `sampling` | `str` | `"fps"` | `"fps"`, `"uniform"`, `"keyframes"` | Frame selection policy across `[start_s, end_s]` |
| `fps` | `float` | `1.0` | `(0, 30]` | Target sampling rate when `sampling="fps"`. Combining `fps` with `sampling="uniform"` raises `InputError`. |
| `max_frames` | `int` | `16` | `2 .. 64` | Upper cap on extracted frames (aligned to temporal patch multiple `2`) |
| `min_frames` | `int` | `2` | `2 .. max_frames` | Lower bound on extracted frames |
| `start_s` | `float \| None` | `None` | `>= 0.0` | Optional start timestamp in seconds (`None` = `0.0`) |
| `end_s` | `float \| None` | `None` | `> start_s` | Optional end timestamp in seconds (`None` = full duration) |

Passing unsupported cross-mode keys (such as `target_canvases`, `group_size`, `images_per_group`, or `mode="codec"`) raises `UnsupportedFeatureError` (HTTP `400`). Out-of-range values or wrong types raise `InputError` (HTTP `400`).

## 2. Short vs. Long Videos & Context Budget

- **Short videos**: sampled at `fps` without redundant oversampling.
- **Long videos**: when `duration * fps > max_frames`, frames are uniformly downsampled across `[start_s, end_s]` up to `max_frames` (default `16`) and smart-resized within `max_video_tokens` (default `1500`).
- **Time slicing**: use `start_s` and `end_s` to inspect a specific segment at higher frame rate.
- **Budget check**: call `model.count_tokens(messages, video_options=...)` (container probe + planning only, zero pixel decode) before inference.

## 3. CPU Affinity Tuning for Concurrent Video

By default (`video_affinity=None`), video decoding inherits `CpuOptions.affinity`. For concurrent video workloads (`max_concurrency >= 2`), widen `video_affinity` via `Runtime`:

```python
from pandora_qwen3_vl import CpuOptions, LanguageModel, Runtime

rt = Runtime(cpu=CpuOptions(affinity="default", video_affinity=[2, 3, 4, 5, 6, 7]))
with LanguageModel.from_pretrained(
    "models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu",
    mmproj_file="models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu",
    runtime=rt,
    max_concurrency=2,
) as model:
    ...
```
