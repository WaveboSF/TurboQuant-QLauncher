# TurboQuant QLauncher

TurboQuant QLauncher is a native Rust desktop app for running local LLMs on Linux, Windows and Apple Silicon Macs. Switch server builds and benchmark compatible models from one window. QLauncher supports llama.cpp, TurboQuant, Flash-Next / Strata and Xolotl. On Linux, **Runtimes → Abyss** also supports GLM-5.4 on a single NVIDIA GPU.

Run GGUF models with CUDA or Metal. On Apple Silicon, open **Runtimes** and choose **oMLX** or **Osaurus** for MLX models.

**[Download QLauncher 1.98](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/tag/v1.98)** · [Tested servers and models](#tested-servers-and-models) · [Server setup and prompt](docs/SERVER_SETUP.md) · [Version history](CHANGELOG.md)

![QLauncher 1.87 on Linux with Muse Glimmer selected above an enlarged Runtimes menu. The oMLX and Osaurus entries are available on Apple Silicon.](docs/qlauncher-runtimes.png)

| Platform | Download | Installation |
| --- | --- | --- |
| Windows x64 | [Windows installer (.msi)](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.98/TurboQuant_QLauncher-Windows-1.98-Setup-x64.msi) | Open the MSI, choose the program folder, and select **Install** or **Update**. |
| Linux x86-64 (Ubuntu 24.04 or a compatible DEB distribution, glibc 2.39+) | [Linux package (.deb)](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.98/TurboQuant_QLauncher-Linux-1.98-amd64.deb) | Open the DEB in your package manager and select **Install**. |
| macOS Apple Silicon (macOS 27.0+) | [Mac setup (.zip)](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.98/TurboQuant_QLauncher-macOS-1.98-AppleSilicon-Setup.zip) · [Mac app (.zip)](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.98/TurboQuant_QLauncher-macOS-1.98-AppleSilicon.zip) | Unzip and open Setup, or move the app to Applications. Both are ad-hoc signed and are not notarized. |

Linux also offers an optional [per-user setup](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.98/TurboQuant_QLauncher-Linux-1.98-User-Setup-x86_64.run), independent of the DEB package. Both use the same per-user settings.

Portable bundles are available for [Windows x64](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.98/TurboQuant_QLauncher-Windows-1.98.zip) and [Linux x86-64](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.98/TurboQuant_QLauncher-Linux-1.98.tar.gz). The [SHA-256 manifest](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.98/SHA256SUMS-1.98) covers all seven packages. Install models and inference servers separately.

## What's new in 1.98

- **Muse Glimmer 1.5 with DFlash2.** If a tensor override or lazy loading prevents a reliable memory estimate, QLauncher names the conflicting options. Clear them for Muse and retry. The memory check stays enabled.
- **Model checks.** Start a text model, wait for **Ready**, then choose **More → Model checks** or press **Ctrl+Shift+D**. Test replies, streaming, the current thinking setting and tool-call formatting with local prompts. The check never executes a tool.
- **Context and reply limits.** Compare model capacity, configured and loaded context, reply limits and the thinking budget separately. Unknown limits stay marked as unknown.

**Windows x64 verified.** The MSI upgrade from 1.97 to 1.98 preserved the existing profile. QLauncher started from the desktop shortcut, loaded a model automatically, returned the correct answer to a test prompt and shut down cleanly. The portable ZIP passed package checks.

[Diagnose Muse DFlash2](docs/SERVER_SETUP.md#muse-glimmer-with-llamacpp) · [Thinking controls](docs/SERVER_SETUP.md#thinking-controls) · [Sampling defaults](docs/SERVER_SETUP.md#sampling-defaults) · [How to read the memory meter](docs/SERVER_SETUP.md#check-memory-on-two-rtx-cards) · [NemoChonk setup](docs/SERVER_SETUP.md#nemochonk-on-strata) · [Abyss setup](docs/SERVER_SETUP.md#glm-54-with-abyss) · [Muse Glimmer setup](docs/SERVER_SETUP.md#muse-glimmer-with-strata) · [Qwen4 setup](docs/SERVER_SETUP.md#qwen4-35b-a3b-in-strata)

## Tested servers and models

### NVIDIA and Apple Silicon

The following combinations passed earlier text and image checks on **Linux with NVIDIA CUDA** and **macOS on Apple Silicon**. Results depend on the exact server build, profile and weights. Install the server, model and matching companion files separately.

| Model | Server | Setup |
| --- | --- | --- |
| Muse Glimmer 1.5 30B CHiPS Abliterated, UD-Q4_K_XL or UD-Q6_K_XL | [llama.cpp b13489](https://github.com/ggml-org/llama.cpp/releases/tag/b13489) | Use the [1.5 projector and optional DFlash2 draft](docs/SERVER_SETUP.md#chips-abliterated). |
| Muse Glimmer 1.5 30B CHiPS Q4 or Q6 | Strata Control 0.1.92 with Glimmer 0.1.91 | Select the [Muse Glimmer profile](docs/SERVER_SETUP.md#muse-glimmer-with-strata). Send images to the main chat endpoint. |
| Qwen4-35B-A3B SC117 GSQ-RCO IQ3_XXS | Strata Q4 Lite (0.1.89 on Linux) | Select the [Qwen4 GGUF profile](docs/SERVER_SETUP.md#qwen4-35b-a3b-in-strata) and use the matching BF16 projector for images. |

- **Other Muse Glimmer variants on Strata.** INT4 and GSQ IQ3_S also passed on Linux. AtomicChat Q4_K_M passed on Apple Silicon with DFlash2 off.
- **SC117 on Apple Silicon.** Disabling both MTP and suffix drafting improved accuracy in a long-text check.
- **DeepSeek V4.1 Flash 1214 on Linux.** Open **Runtimes → Maya**. [Server setup](docs/SERVER_SETUP.md) lists the supported Maya-S, Megazord and GSQ-RCO variants.

### Linux with NVIDIA CUDA

- **NemoChonk Nano 95B A7B, Abiray GSQ-RCO IQ3_XXS.** In an [earlier test](CHANGELOG.md#194), QLauncher passed a short text test and read three details from a screenshot using Strata Control 0.1.92 and NCX 0.1.91 on one RTX 5090. The profile used 8,192 tokens, GPU vision and DMTP-5.
- **GLM-5.4 Mix-284G on [Abyss 1.3.296](https://github.com/zephel01/Abyss/releases/tag/v1.3.296).** A short text exchange at 2,048 tokens passed using all seven shards in a development build of the adapter now available under **Runtimes → Abyss**. Even a short exchange can involve heavy SSD reads.

### Standalone server checks

- **[llama.cpp b13689](https://github.com/ggml-org/llama.cpp/releases/tag/b13689)** answered short text prompts with Huihui Qwen3.5-4B Abliterated Q6_K and GLM-5.4 Mix-284G (`glm-loop`). We ran `llama-server` directly. For GLM we kept all seven shards together and used `--load-mode mmap`, `--cpu-moe`, `--moe-cache-mib 8192` and `--reasoning-budget 0`.

This standalone GLM test used a 2,048-token context and one NVIDIA GPU. For a first run in QLauncher, open **More → First steps** and follow the instructions for your chosen runtime.

## Quick start

<details>
<summary>View the First steps guide in QLauncher</summary>

![First steps in QLauncher 1.84](screenshot.png)

</details>

**Need help setting up a server?** Open **More → First steps → Copy AI setup prompt**. Paste it into an assistant you already use, describe your hardware and pick one model to test. Review each command before running it. Keep credentials and identifying local paths private. You can also use the [online setup prompt](docs/SERVER_SETUP.md#a-prompt-for-an-ai-assistant).

1. Install the package for your operating system from the table above. On Linux you can also run `sudo apt install ./TurboQuant_QLauncher-Linux-1.98-amd64.deb` from the download directory.
2. Open **TurboQuant QLauncher** from the Windows desktop or Start menu, from the Linux application menu, or from Applications on macOS. The Linux launcher adds a desktop shortcut on first launch when a desktop folder is available.
3. Get a compatible inference engine and model. For llama.cpp you need a server build and a GGUF model. [Server builds](#get-a-llama-server-build) · [GGUF models](https://huggingface.co/models?search=GGUF)
4. Open **Setup**. Add your model folder under **Models**, choose the server or profile under **Runtime**, and select **Save settings**.
5. Click a device row to inspect its free memory. Press **Start** or double-click that row to load the model. When **Ready** turns green, select **Browser** to open the chat.

The Windows installer shows progress while it installs the program and shortcuts. If Setup requests the Visual C++ runtime, install the x64 Redistributable and run the MSI again. [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/)

**Windows settings.** The desktop and Start menu shortcuts use `%LOCALAPPDATA%\Programs\TurboQuant QLauncher\TurboQuant_QLauncher.json`. Moving the program in an update keeps this profile. A settings file in another destination folder is preserved. To use that folder as a separate profile, start the executable with `--instance-dir "D:\My QLauncher Profile"`.

## Get a llama-server build

For Muse Glimmer 1.5 with DFlash2 on llama.cpp, use [llama.cpp b13489](https://github.com/ggml-org/llama.cpp/releases/tag/b13489) or a compatible build. See the [CHiPS and INT4 file lists](docs/SERVER_SETUP.md#muse-glimmer-15).

**Earlier server checks.** During the 1.84 release on 10–11 December 2026, llama.cpp b13146 served local chats with Qwen3.8-27B on Linux (CUDA), Cyber-Tiel-Coder-35B Q6 on Apple Silicon (Metal) and Qwen3.5-4B Q8_0 on Windows (CUDA). The Windows build needed a small parser compatibility patch for MSVC 14.38. The Linux and macOS builds used the upstream source as tagged. Server updates can change launch options, model loading and vision projector support. Record the model, server build and accelerator that work together, then repeat a short chat after an update. [llama.cpp b13146 pre-release](https://github.com/ggml-org/llama.cpp/releases/tag/b13146)

Open **More → First steps** for the offline guide and copyable assistant prompt, or see [Server setup and prompt](docs/SERVER_SETUP.md). Keep private settings, credentials and identifying local paths out of messages to external AI services.

1. Open the official [llama.cpp releases](https://github.com/ggml-org/llama.cpp/releases). Choose a release with **Assets** for your operating system and hardware. Build releases are usually named `b…`; if a release has no binaries, choose another one with matching assets.
2. For NVIDIA GPUs, look for a **CUDA** archive for Linux or Windows and a CUDA version supported by your driver. CPU, Vulkan and other variants are listed when the project provides them. Follow that release's instructions for any separately offered matching `cudart` libraries.
3. Extract each build into its own folder, keeping `llama-server`, optional `llama-bench`, and the supplied libraries together. In QLauncher use **Setup → Runtime → Find server builds…**, or browse directly to the server executable.

For **TurboQuant KV-cache types**, use a compatible community build rather than assuming they are present in the upstream build:

- [TheTom / llama-cpp-turboquant — releases](https://github.com/TheTom/llama-cpp-turboquant/releases) and [project](https://github.com/TheTom/llama-cpp-turboquant). Available platform archives vary by release; select one containing `llama-server`.
- [spiritbuun / buun-llama-cpp](https://github.com/spiritbuun/buun-llama-cpp) — see its build instructions and releases for available binaries.
- [turbo-tan / llama.cpp-tq3](https://github.com/turbo-tan/llama.cpp-tq3) — TQ weight formats and related kernels; consult the project's build instructions.

If no prebuilt server matches your platform, follow the respective project's build instructions. Model, device and cache-type support depend on the chosen build.

Choose **llama.cpp** for upstream builds or **TurboQuant** for compatible forks. The build row shows the registered builds for the selected group. The KV-cache, Layer-Adaptive and benchmark controls appear in the TurboQuant view.

**Update Binaries** uses a separately configured local build source folder; it does not download server builds from GitHub. To download models, the **More** menu also offers Hugging Face searches.

## Features

- Choose **llama.cpp**, **TurboQuant**, **Flash-Next / Strata**, or **Xolotl** for compatible models and profiles.
- **Comb.GPU** can distribute one model across compatible NVIDIA GPUs with a supporting llama.cpp server or Flash-Next / Strata profile. Strata can also use system RAM for model experts. The memory available on each device matters.
- Editable context, supported KV-cache choices, model switching, server status, optional Autoload and benchmarking with compatible tools.
- **DFlash2 for Muse Glimmer 1.5** uses the matching draft through a compatible llama.cpp server or a Strata Glimmer profile.
- **DFlash2 for Ripple** requires a separate [Q4 draft GGUF](https://huggingface.co/ashbash/Ripple-65B-Preview-DFlash2-GGUF) and a `ql-dflash-fit` helper built for your exact CUDA server version. The 1.98 packages do not include that helper.
- Text and Vision controls for separately configured compatible models. **More** offers model searches; **Credits / Licenses** shows acknowledgements and notices.

For Strata, follow the [Strata installation instructions](https://github.com/Niko1221/Strata) and configure its executable and the compatible model profile under **Setup → Runtime**. Strata and its models have their own requirements and licenses.

For Inkling with [Xolotl](https://github.com/Indras-Mirror/Xolotl), install Xolotl separately and configure its executable, source folder, and a compatible profile under **Setup → Runtime**. See `docs/XOLOTL.md` in the installed application files. This integration was tested on Linux; Windows support has not yet been verified.

## Credits and licenses

Thanks to the [Abyss project](https://github.com/zephel01/Abyss) for the GLM-5.4 runtime. QLauncher uses a separately installed copy.

Thank you to [Indras-Mirror and the Xolotl contributors](https://github.com/Indras-Mirror/Xolotl) for Xolotl and its Inkling engine.

Thank you to the [llama.cpp](https://github.com/ggml-org/llama.cpp), [Strata](https://github.com/Niko1221/Strata), [TheTom](https://github.com/TheTom/llama-cpp-turboquant), [spiritbuun](https://github.com/spiritbuun/buun-llama-cpp) and [turbo-tan](https://github.com/turbo-tan/llama.cpp-tq3) teams and contributors. TurboQuant is based on [research by Zandieh et al.](https://arxiv.org/abs/2504.19874).

Thanks to the teams and contributors behind [MLX](https://github.com/ml-explore/mlx), [oMLX](https://github.com/jundot/omlx) and [Osaurus](https://github.com/osaurus-ai/osaurus) for their work on Apple Silicon.

We also thank David Y. Tan and the [tqLLM](https://github.com/turbo-tan/tqllm) contributors, and the teams behind [SGLang](https://github.com/sgl-project/sglang), [vLLM](https://github.com/vllm-project/vllm), [Project Maya](https://github.com/mw00/project-maya) and [Atomic Engine](https://github.com/AtomicBot-ai/atomic-engine).

Thanks to [Meta](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) for Muse Glimmer 1.5 and to [ruanslv and the llama.cpp contributors](https://github.com/ggml-org/llama.cpp/pull/35153) for its vision and video support. The context-depth tests in Bench All draw on benchmark work shared by [Madreag and TheTom](https://github.com/ggml-org/llama.cpp/discussions/20969).

DFlash2 builds on the original [DFlash research and project](https://github.com/z-lab/dflash) and [Inco AI's DFlash2 work](https://inco.ai/blog/dflash2/). Thanks to [SubSir and the llama.cpp contributors](https://github.com/ggml-org/llama.cpp/pull/27342), [iSevenDays and contributors](https://github.com/ggml-org/llama.cpp/pull/31904), [Ricursive Intelligence](https://huggingface.co/ricursiveAI/Ripple-65B-Preview-DFlash2) and [ashbash](https://huggingface.co/ashbash/Ripple-65B-Preview-DFlash2-GGUF) for the engine, models and conversion.

We also thank [seanrasch](https://github.com/seanrasch), [AmesianX](https://github.com/AmesianX), [primoco](https://github.com/primoco), and the [Rust](https://www.rust-lang.org/), [Tcl/Tk](https://www.tcl-lang.org/), [FreeType](https://freetype.org/) and [Ubuntu Font Family](https://design.ubuntu.com/font/) contributors. Development and documentation were assisted by [Claude](https://www.anthropic.com/claude) and [OpenAI Codex](https://openai.com/codex/).

QLauncher is an independent community project under the [MIT License](LICENSE). Open **Credits / Licenses** in QLauncher for acknowledgements and third-party notices. External servers and models carry their own terms.

## Older Python version

The [legacy folder](legacy/) contains the historical Python launcher and older manual. The current native launcher is distributed through the binary releases. GitHub's automatically generated release source archives contain the older Python repository, not the current native Rust source.
