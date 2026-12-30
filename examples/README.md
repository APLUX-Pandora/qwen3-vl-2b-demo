# Examples

## Overview

| Script | Description |
| --- | --- |
| `examples/python/01_text_chat.py` | Streaming text chat with `--async-init` (default enabled) |
| `examples/python/02_image_chat.py` | Single-image understanding (`samples/images/sample_frame.png`) |
| `examples/python/03_video_chat.py` | Video container inspection, preprocessing, token planning, and Q&A (`samples/videos/home_security_nvr.mp4`) |
| `examples/python/04_multi_turn.py` | Multi-turn `DynamicCache`, disk KV snapshot save/load, context query, and `cache.reset()` |
| `examples/python/05_concurrency.py` | Single-instance `max_concurrency=2` concurrent text + video sessions with isolated caches |
| `examples/python/06_tool_calling.py` | Two-turn function calling with `DynamicCache` and `response_format=json_schema` structured output |

## Before you run

Complete [Install](../README.md#1-install) and [Get the model](../README.md#2-get-the-model). Run every command from the Demo root in the activated environment. Stop the Web Demo first; examples and the Web Demo share the NPU.

## Python examples

### `01_text_chat.py`

```bash
python examples/python/01_text_chat.py
```

Output:

```text
The capital of France is Paris.
finish_reason: stop
```

### `02_image_chat.py`

```bash
python examples/python/02_image_chat.py
```

Output:

```text
A man in a light blue polo shirt stands with his back to the camera, facing a wooden door. He is positioned near the door handle and lock, appearing to be opening or closing it.
```

### `03_video_chat.py`

```bash
python examples/python/03_video_chat.py
```

Output:

```text
Container metadata: {'codec': 'h264', 'duration_s': 39.96, 'format': 'mp4', 'fps': 25.0, 'frame_count': 999, 'has_audio': False, 'height': 720, 'keyframes': 40, 'path': 'samples/videos/home_security_nvr.mp4', 'size_bytes': 16875929, 'width': 1280}
Full video answer: a man enters a house, then another man enters the room, and a hacker walks through a server room.
[stats] video_preprocess_ms=345.2 vision_ms=843.6 ttft_ms=1829.8 decode_tps=32.8
Preprocessed: mode=frames frames=8 units=4 est_tokens=1400 timestamps=[2.0, 3.44, 4.84, 6.28, 7.72, 9.16, 10.56, 12.0] frame_shape=(448, 800, 3) total_ms=164.6
Token plan: {'cached_tokens': 0, 'context_capacity': 8192, 'context_usable_tokens': 8190, 'fits': True, 'image_count': 0, 'image_tokens': 0, 'input_tokens': 1454, 'media_tokens': 1400, 'new_prefill_tokens': 1454, 'new_tokens': 1454, 'remaining_tokens': 6736, 'reserved_output_tokens': 64, 'video_count': 1, 'video_frames': 8, 'video_tokens': 1400}
Sliced segment answer: A man in a blue shirt opens a wooden door, then the scene cuts to a woman in a green shirt walking past a man in a red shirt holding a phone. The final scene shows a white house with a gray door and several pairs of shoes by the entrance.
```

### `04_multi_turn.py`

```bash
python examples/python/04_multi_turn.py
```

Output:

```text
Video Turn 1: A man in a blue shirt opens the door of a house while another person in a black balaclava appears from behind.
Saved KV snapshot: {'logical_history_tokens': 1477, 'milliseconds': 116.123087, 'path': '/tmp/qwen3_vl_pnpu_kv_jhjd006r', 'total_bytes': 90026808, 'turns': 1}
Video Turn 2 (restored, cached_tokens=1477): This scene is indoors.
Context Turn 1: OK. | cache: {'context_capacity': 8192, 'context_usable_tokens': 8190, 'logical_history_tokens': 22, 'remaining_tokens': 8168, 'system_tokens': 0, 'turn_tokens': [22], 'turns': 1, 'valid': True}
Context Turn 2: Your favorite city is Chengdu. | cache: {'context_capacity': 8192, 'context_usable_tokens': 8190, 'logical_history_tokens': 45, 'remaining_tokens': 8145, 'system_tokens': 0, 'turn_tokens': [22, 23], 'turns': 2, 'valid': True}
After reset: {'context_capacity': 8192, 'context_usable_tokens': 8190, 'logical_history_tokens': 0, 'remaining_tokens': 8190, 'system_tokens': 0, 'turn_tokens': [], 'turns': 0, 'valid': True}
After reset Turn 1: That's a great question! I don't have personal feelings, so I can't say which city I personally "like
```

### `05_concurrency.py`

```bash
python examples/python/05_concurrency.py
```

Output:

```text
[Text session] turn1='OK.'
  turn2(cached=22)='The project codename is Orion.'
[Video session] turn1='A man in a blue shirt opens a door, then a woman walks through the house, followed by a man in a black jacket and mask.'
  turn2(cached=1481)='The scene takes place indoors, with a man opening a door and a woman walking through a house.'
```

### `06_tool_calling.py`

```bash
python examples/python/06_tool_calling.py
```

Output:

```text
=== 1. Two-turn Tool Calling (DynamicCache) ===
Round 1 finish_reason: tool_calls
Tool call: get_weather({"city":"Beijing"}) [id=call_90a1b2c30001]
Round 2 answer: The weather in Beijing right now is sunny with a temperature of 18°C.
Round 2 cached_tokens: 166

=== 2. Structured Output (response_format=json_schema) ===
JSON output: {"city": "Beijing", "sunny": true, "temp_c": 18}
```

## Reference

- [Python API](../sdk/PYTHON_API.md)
- [Video options](../docs/VIDEO_OPTIONS.md)
- [OpenAI API](../openai/README.md)
