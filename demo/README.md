# Qwen3-VL-2B Web Demo

The interactive Web Demo is served by `openai/start.sh` together with the OpenAI-compatible HTTP API.

## Start

From the Demo root directory (with `.venv` activated and models downloaded under `models/targets/pnpu/`):

```bash
sh openai/start.sh \
  --model-file models/targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu \
  --mmproj-file models/targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu \
  --port 7860
```

Open the printed `https://<device-ip>:7860/?token=…` URL in your browser and accept the self-signed certificate warning once.

## Features

- Text, image, and uploaded video chat with built-in sample prompts (`samples/images/sample_frame.png` and `samples/videos/home_security_nvr.mp4`).
- Automatic recommended sampling preset switching between Vision-Language and Text-only turns.
- Context usage indicator, `Reset context` button, and per-request `Prefill error threshold (%)` control.
- Multi-concurrency support via `--max-concurrency 2`.

## Stop

Press `Ctrl+C` in the terminal running `openai/start.sh`.

For API endpoints, curl usage, and full CLI flags, see [openai/README.md](../openai/README.md).
