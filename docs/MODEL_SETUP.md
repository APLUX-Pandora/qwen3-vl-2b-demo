# Model setup

## Device requirements

- Compatible Qualcomm Linux aarch64 device (Ubuntu 22.04 / 24.04 / 26.04) with DSP firmware and FastRPC support.
- Active Aidlux LMS license (`sudo lms check` returns `true`).
- Python 3.10–3.12 with `huggingface_hub>=1.0,<2`.

## Targets

A single encrypted PNPU model package (`targets/pnpu/`) runs across all supported Qualcomm SoCs below (not supported on QCS6490):

| SoC | Target folder | Architecture |
| --- | --- | --- |
| QCS8550 | `targets/pnpu` | v73+ |
| QCS9075 (IQ9) | `targets/pnpu` | v73+ |
| QCS8625 | `targets/pnpu` | v75+ |
| QCS8275 (IQ8) | `targets/pnpu` | v75+ |

## Download

For a private repository, sign in first with `hf auth login`.

```bash
hf download APLUX-Pandora/Qwen3-VL-2B --local-dir models \
  --include "targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu" \
  --include "targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu"
```

Or download the faster, smaller `Q4_0` language model instead of `Q4_K_M`:

```bash
hf download APLUX-Pandora/Qwen3-VL-2B --local-dir models \
  --include "targets/pnpu/Qwen3-VL-2B-Instruct-Q4_0.pnpu" \
  --include "targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu"
```

| File | Quantization | Size | Purpose |
| --- | --- | --- | --- |
| `targets/pnpu/Qwen3-VL-2B-Instruct-Q4_K_M.pnpu` | `Q4_K_M` (recommended) | ~1.03 GiB | Main language model (recommended) |
| `targets/pnpu/Qwen3-VL-2B-Instruct-Q4_0.pnpu` | `Q4_0` (faster, smaller) | ~0.99 GiB | Faster, smaller language model alternative |
| `targets/pnpu/mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu` | `Q8_0` | ~424 MiB | Vision projector for image and video inputs (optional for text-only use) |

## Folder layout

```text
models/
└── targets/
    └── pnpu/
        ├── Qwen3-VL-2B-Instruct-Q4_K_M.pnpu   # recommended LM
        ├── Qwen3-VL-2B-Instruct-Q4_0.pnpu     # optional LM (faster, smaller)
        └── mmproj-Qwen3-VL-2B-Instruct-Q8_0.pnpu
```

## PNPU backend

- Pass explicit `.pnpu` paths directly to `LanguageModel.from_pretrained(model_file, mmproj_file=...)` or CLI flags `--model-file` / `--mmproj-file`.
- The production SDK accepts only fully encrypted `.pnpu` packages verified against live Aidlux LMS authorization; unencrypted or tampered files are rejected on load.
- For text-only workloads, you may omit `mmproj_file` to reduce memory usage and startup time.

## Troubleshooting

- **Authorization error on load**: run `sudo lms check` and confirm the device license is active.
- **Missing file error**: verify both `.pnpu` files exist under `models/targets/pnpu/` and re-run `hf download` if incomplete.
- **Context length exceeded**: lower `max_frames` in `video_options` or call `model.count_tokens(...)` before inference.
