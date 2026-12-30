# Qwen3-VL-2B SDK

Self-contained Python and C SDK for running Qwen3-VL-2B on Qualcomm NPU with PNPU.

## What's included

| Path | Contents |
| --- | --- |
| `include/qwen3_vl.h`, `include/pandora_runtime.h` | Public C ABI and Runtime headers |
| `lib/libqwen3_vl.so` | Statically merged native PNPU SDK library |
| `lib/pnpu/` | Hexagon DSP kernels for supported NPU architectures |
| `lib/ffmpeg/` | Minimal LGPL FFmpeg shared libraries loaded dynamically for video input |
| `wheels/` | Bundled `pandora-runtime` and `pandora-openai` wheels |
| `python/pandora_qwen3_vl/` | Python SDK package |
| `SHA256SUMS` | File integrity checksums |

## Install

In your application's activated Python 3.10–3.12 environment, from the Demo root:

```bash
python -m pip install sdk/wheels/pandora_runtime-*.whl
python -m pip install ./sdk
```

The device must pass `sudo lms check`. The SDK does not install LMS or drivers and does not download models; see [Get the model](../README.md#2-get-the-model).

## Usage

```python
from pandora_qwen3_vl import LanguageModel

with LanguageModel.from_pretrained(
    "models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu",
    mmproj_file="models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu",
    context_length=8192,
) as model:
    messages = [
        {
            "role": "user",
            "content": [
                {"type": "image", "image": "samples/images/sample_frame.png"},
                {"type": "text", "text": "Describe what is happening in this image concisely."},
            ],
        }
    ]
    result = model.generate(
        messages,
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

Omitting sampling parameters defaults to greedy decoding. Recommended sampling profiles (from `models.json`):

| Mode | `do_sample` | `temperature` | `top_p` | `top_k` | `presence_penalty` |
| --- | --- | --- | --- | --- | --- |
| Vision-Language (VL) | `True` | `0.7` | `0.8` | `20` | `1.5` |
| Text-only | `True` | `1.0` | `1.0` | `40` | `2.0` |

## Documentation

- [Python API](PYTHON_API.md)
- [Runtime API](RUNTIME_API.md)
- [C ABI](../docs/C_ABI.md)
- [Model setup](../docs/MODEL_SETUP.md)
