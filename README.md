# Qwen3-VL-2B

<p align="center">
  <a href="https://huggingface.co/APLUX-Pandora/Qwen3-VL-2B"><img src="https://img.shields.io/badge/Hugging%20Face-QWEN3--VL--2B-E3B800?style=for-the-badge&amp;logo=huggingface&amp;logoColor=FFD21E&amp;labelColor=555555" alt="Hugging Face: Qwen3-VL-2B"></a>
  <a href="https://github.com/APLUX-Pandora/qwen3-vl-2b-demo"><img src="https://img.shields.io/badge/GitHub-QWEN3--VL--2B-000000?style=for-the-badge&amp;logo=github&amp;logoColor=white&amp;labelColor=555555" alt="GitHub: Qwen3-VL-2B"></a>
</p>

Multimodal vision-language model supporting text, image, and video understanding, multi-turn KV cache, tool calling, structured JSON output, and concurrent inference on Qualcomm NPU via PNPU.

Based on [Qwen3-VL-2B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct).

**Demo recording:** reserved for a post-release recording.

## 1. Install

Clone the Demo and enter its root directory:

```bash
git clone https://github.com/APLUX-Pandora/qwen3-vl-2b-demo.git
cd qwen3-vl-2b-demo
```

### Prepare the device

Use a compatible Linux device with Aidlux LMS and the required drivers, DSP firmware, and BSP/FastRPC support. The SDK includes its PNPU runtime libraries; no separate runtime installation or path configuration is required.

Check the activation:

```bash
sudo lms check
```

Continue only when it returns true.

Install the system packages the Demo needs:

```bash
sudo apt install python3-venv
```

### Install the Demo and SDK

Use Python 3.10–3.12. Create and activate the Demo environment, then install:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

This installs the SDK, the Web Demo and the Hugging Face CLI. To use only the SDK in your own application, see the [SDK installation](sdk/README.md#install).

## 2. Get the model

Download the encrypted PNPU model package (`Q4_K_M` language model + `Q8_0` vision projector). A single package works across all supported devices; see [Model setup](docs/MODEL_SETUP.md#targets).

For a private model, run `hf auth login` first.

```bash
hf download APLUX-Pandora/Qwen3-VL-2B --local-dir models \
  --include "targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu" \
  --include "targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu"
```

Available `.pnpu` variants under `targets/pnpu/` (see [Model setup](docs/MODEL_SETUP.md)):

| Component / Variant | File | Size |
| --- | --- | --- |
| Language model `Q4_K_M` (recommended) | `models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu` | ~1.03 GiB |
| Language model `Q4_0` (faster, smaller) | `models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_0.pnpu` | ~0.99 GiB |
| Vision projector `Q8_0` (`mmproj`) | `models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu` | ~424 MiB |

## 3. Run the Web Demo

```bash
sh openai/start.sh \
  --model-file models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu \
  --mmproj-file models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu
```

Open the printed `https://<device-ip>:7860/?token=…` address in your browser, accept the certificate warning once, and chat with text, images, or uploaded videos. Stop it with `Ctrl+C`. See the [Web Demo guide](demo/README.md).

## 4. Python Usage

In the same environment, from the Demo root:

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

More in the [Python API](sdk/PYTHON_API.md) and [examples](examples/README.md).

## 5. OpenAI API

Call Qwen3-VL-2B from any OpenAI client. Start the server on the device (the Web Demo in section 3 is the same server; if it is already running, skip this step):

```bash
sh openai/start.sh --model-file models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu --mmproj-file models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu            # API + Web page (default)
sh openai/start.sh --model-file models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu --mmproj-file models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu --no-web   # API only
```

In a second terminal on the device, from the Demo root:

```bash
source .venv/bin/activate
pip install -r openai/requirements.txt
```

```python
import base64
from pathlib import Path
from openai import OpenAI

img_b64 = base64.b64encode(Path("samples/images/sample_frame.png").read_bytes()).decode()
client = OpenAI(base_url="http://localhost:7860/v1", api_key="local")
reply = client.chat.completions.create(
    model="qwen3-vl-2b",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{img_b64}"}},
                {"type": "text", "text": "Describe what is happening in this image concisely."},
            ],
        }
    ],
    max_tokens=96,
    temperature=0.7,
    top_p=0.8,
    presence_penalty=1.5,
    extra_body={"top_k": 20, "repetition_penalty": 1.0},
)
print(reply.choices[0].message.content)
```

More in the [OpenAI API guide](openai/README.md): image/video input, tool calling, structured output, streaming, multi-turn conversations, curl, and calls from other machines.

## Documentation

- [Model setup](docs/MODEL_SETUP.md): device requirements, targets, download and folder layout
- [Python API](sdk/PYTHON_API.md): every public class, method and parameter
- [Runtime API](sdk/RUNTIME_API.md): CPU affinity, NPU device selection, and performance modes
- [C ABI](docs/C_ABI.md): native integration
- [Video options](docs/VIDEO_OPTIONS.md): frame sampling, context budget, and video CPU affinity
- [Examples](examples/README.md): runnable Python examples
- [OpenAI API guide](openai/README.md): HTTP server, Web UI, curl, and client examples
- [Web Demo guide](demo/README.md): starting and using the Web Demo

## License

See [LICENSING.md](LICENSING.md), [NOTICE](NOTICE) and [LICENSES](LICENSES/).
