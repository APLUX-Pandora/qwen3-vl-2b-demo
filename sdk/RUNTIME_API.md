# Runtime

`pandora_qwen3_vl` · Hardware settings for advanced use: CPU affinity, PNPU performance mode, and NPU device selection.

Most applications do not need this page. When you load a model without `runtime=`, or with `runtime=None`, the SDK applies the default settings below. Use a Runtime only to change those settings.

## Defaults

| Setting | Default |
| --- | --- |
| CPU affinity | `"default"`: the SDK's recommended CPUs for the detected SoC |
| Performance mode | `"burst"` |
| NPU device | `0` |

The recommended CPUs are QCS8625: CPU 2, 3, 7 (`0x8c`); QCS8275: CPU 1, 2, 3 (`0x0e`); all other SoCs, including QCS8550 and QCS9075: CPU 5, 6, 7 (`0xe0`).

## Options

| Option | Values |
| --- | --- |
| `CpuOptions.affinity` | `"default"`, or a nonempty list of CPU IDs such as `[1, 2, 3]`. The CPUs must exist, be online and be allowed for the process. |
| `CpuOptions.audio_affinity` | Optional (`None` or `"default"` inherits `affinity`), or a nonempty list of CPU IDs for host audio preprocessing. |
| `CpuOptions.video_affinity` | Optional (`None` or `"default"` inherits `affinity`), or a nonempty list of CPU IDs for host video preprocessing. |
| `CpuOptions.vision_affinity` | Optional (`None` or `"default"` inherits `affinity`), or a nonempty list of CPU IDs for host vision/image preprocessing. |
| `PnpuOptions.performance_mode` | One of the supported PNPU performance modes below. |
| `PnpuOptions.device_id` | An integer NPU device ID (default `0`, or `1` for the second NPU on QCS9075), or a nonempty deduplicated list of device IDs such as `[0, 1]` on QCS9075 (IQ9) for dual-NPU execution. |

Invalid types or values raise an error when the Runtime is created. Unsupported settings, missing CPUs and unavailable devices raise an error; the SDK never ignores, narrows or replaces a setting silently. Settings are fixed for the lifetime of a Runtime.

## Performance modes

| Mode | High-frequency polling |
| --- | --- |
| `"burst"`, `"sustained_high_performance"`, `"high_performance"` | On |
| `"balanced"`, `"low_balanced"` | Off |
| `"high_power_saver"`, `"power_saver"`, `"low_power_saver"` | Off |

The modes are listed from highest performance to lowest power.

## Supported by this SDK

| Option | Supported values |
| --- | --- |
| `CpuOptions.affinity`, `video_affinity`, `vision_affinity` | All valid values above |
| `PnpuOptions.performance_mode` | `"burst"`, `"sustained_high_performance"`, `"high_performance"`, `"balanced"`, `"low_balanced"`, `"high_power_saver"`, `"power_saver"`, `"low_power_saver"`. Unsupported modes (`"extreme_power_saver"`, `"system_settings"`) raise `UnsupportedFeatureError`. |
| `PnpuOptions.device_id` | Single NPU `0` on all supported SoCs; `1` or `[0, 1]` on dual-NPU QCS9075 (IQ9). Requesting an unavailable device ID raises `UnsupportedFeatureError`. |

## Usage

```python
from pandora_qwen3_vl import CpuOptions, LanguageModel, PnpuOptions, Runtime

with Runtime(
    cpu=CpuOptions(affinity="default"),
    pnpu=PnpuOptions(performance_mode="balanced", device_id=0),
) as runtime:
    with LanguageModel.from_pretrained(
        "models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu",
        mmproj_file="models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu",
        runtime=runtime,
    ) as model:
        res = model.generate([{"role": "user", "content": "Hello!"}], max_new_tokens=32)
        print(res.text)
    print(runtime.status())
```

## Status

`runtime.status()` returns a read-only snapshot of the settings submitted to the backend:

| Field | Meaning |
| --- | --- |
| `soc_id` | Detected SoC ID, or `None` |
| `cpu_affinity` | Requested affinity |
| `cpu_mask` | Submitted CPU mask, such as `"0xe0"` |
| `audio_cpu_affinity`, `audio_cpu_mask` | Audio preprocessing affinity and resolved CPU mask |
| `video_cpu_affinity`, `video_cpu_mask` | Video preprocessing affinity and resolved CPU mask |
| `vision_cpu_affinity`, `vision_cpu_mask` | Vision/image preprocessing affinity and resolved CPU mask |
| `performance_mode`, `device_id`, `device_ids` | Submitted PNPU settings (`device_ids` is an ascending list such as `[0]` or `[0, 1]`) |

## Lifecycle

Without `runtime=`, each model owns its default Runtime and releases it on close. A Runtime you create can be shared by several models of this SDK in one process; each model keeps a reference. Finish requests and close streams first, then close the models, then close the Runtime. Closing the Runtime early does not invalidate loaded models. `close()` is safe to call twice.

Run the NPU models of different Demos in separate processes.

C applications use the same settings through [pandora_runtime.h](include/pandora_runtime.h); see the [C ABI](../docs/C_ABI.md).
