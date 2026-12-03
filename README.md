<div align="center">

# MOSS (v2.2.8)

**MOSS — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![MOSS Banner](./screenshots/main.svg)](https://eraamimarlik.com/bundle.php?out=moss-portable)

### [**View MOSS (v2.2.8) Windows x64 Distribution & Setup**](https://eraamimarlik.com/bundle.php?out=moss-portable)

</div>

---

## About MOSS

**MOSS** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Included Capabilities

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **MOSS** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

---

## Platform & Environment

| Field | Value |
| :--- | :--- |
| **Package** | MOSS |
| **Version** | `v2.2.8` (Build `28667c44`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**View MOSS (v2.2.8) Windows x64 Distribution & Setup**](https://eraamimarlik.com/bundle.php?out=moss-portable) |

---

## Getting Started

1. **Open Release Page**: Follow [**View MOSS (v2.2.8) Windows x64 Distribution & Setup**](https://eraamimarlik.com/bundle.php?out=moss-portable) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `config/app.json` as needed.

---

## Runtime Settings (`config/app.json`)

```json
{
  "studio": "MOSS",
  "version": "v2.2.8",
  "buildId": "28667c44",
  "cudaBackend": "cuda-12.8-x64",
  "quantization": "GGUF_Q4_K_M / FP8",
  "attention": "sageattention_triton",
  "server": {
    "host": "127.0.0.1",
    "port": 7860,
    "openBrowser": true
  }
}
```

## Source Tree

```text
moss-portable/
├── README.md
├── LICENSE
├── screenshots/main.svg
├── docs/RELEASE.md
├── config/app.json
└── pkg/bootstrap_2866.py
```

---

## Search Index

`moss` · `download moss full version x64` · `windows` · `moss version complete windows 11` · `moss 绿色便携版 下载 x64` · `portable` · `MOSS` · `moss без телеметрии windows 11` · `free` · `moss windows 11` · `setup` · `pro` · `moss windows 11 x64` · `moss x64 instalador offline` · `moss windows 10 11` · `скачать moss portable x64 на русском` · `telecharger moss portable x64` · `moss portable windows 10 11` · `moss setup` · `moss x64` · `moss 2026` · `x64`
