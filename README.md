# TurboQuant QLauncher

The first versions of TurboQuant QLauncher were written in Python. I switched to **native Rust binaries** to make releases easier for me to package and the launcher easier for you to install. On Linux, Windows and Apple Silicon macOS, you can use QLauncher without setting up Python.

QLauncher works with llama.cpp / TurboQuant, Flash-Next / Strata and Xolotl. Choose a model, an inference server and a device in one window. QLauncher helps you manage server builds, context settings and benchmarks, and opens the local server in your browser.

**[Download QLauncher 1.70](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/latest)** · [Server setup and prompt](docs/SERVER_SETUP.md) · [Version history](CHANGELOG.md)

| Platform | Download | Installation |
| --- | --- | --- |
| Windows x64 | [Windows installer (.msi)](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.70/TurboQuant_QLauncher-Windows-1.70-Setup-r11-x64.msi) | Open the MSI, choose the program folder, and select **Install** or **Update**. |
| Linux x86-64 (Ubuntu 24.04 or a compatible DEB distribution, glibc 2.39+) | [Linux package (.deb)](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.70/TurboQuant_QLauncher-Linux-1.70-r9-amd64.deb) | Open the DEB in your package manager and select **Install**. |
| macOS Apple Silicon (macOS 27.0+) | [Mac setup (.zip)](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.70/TurboQuant_QLauncher-macOS-1.70-AppleSilicon-Setup.zip) · [Mac app (.zip)](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.70/TurboQuant_QLauncher-macOS-1.70-AppleSilicon.zip) | Unzip and open Setup, or move the app to Applications. Both are ad-hoc signed and are not notarized. |

Linux also offers an optional [per-user setup](https://github.com/WaveboSF/TurboQuant-QLauncher/releases/download/v1.70/TurboQuant_QLauncher-Linux-1.70-User-Setup-x86_64.run), independent of the DEB package. Both use the same per-user settings.

The native launcher manages separately installed models and inference servers.

## What's new in 1.70

- **Mac memory feedback.** Braille bars use the Mac’s physical unified memory as their scale. Before launch they show an estimate; for an identified running engine they show its resident memory, which is not an exact GPU-only measurement.
- **Convenient setup.** Installers preserve settings on Linux, Windows and macOS. The optional Linux user setup and the Mac setup offer user-level installation alongside existing copies.

- **First steps in the launcher.** Open **More → First steps** for an offline setup guide and a copyable prompt for your preferred AI assistant. The guide distinguishes engine support from what this QLauncher version can actually launch, including the separate Strata Control, engine and profile components on Apple Silicon.
- **Engine versions at a glance.** The selected engine's detected version is shown in the main window when it can be verified; unknown or ambiguous metadata is not presented as a confirmed build.
- **Readable text across windows.** Use the **−** and **+** controls or keyboard shortcuts to adjust the launcher font size. The setting is saved.
- **Cross-platform setup guidance.** Use compatible builds and model profiles for the selected OS and accelerator. The current QLauncher Xolotl/Inkling route requires NVIDIA/CUDA; Strata Metal support does not imply Xolotl/Inkling support on Apple Silicon.

## Highlights from 1.68

- **Apple Silicon support.** Use compatible llama.cpp Metal builds, Strata Metal profiles and the local oMLX model pool. The Mac app opens its quick chat in a separate native window.
- **Ling-3.2-Air SQ-96.** Select the main `.strata` model through a configured Ling profile. Ling runs on one GPU per request with the current engine.
- **Clearer memory bars.** Available-memory bars and unavailable device routes are easier to distinguish. Qwen4 GGUF models are offered with compatible llama.cpp builds, while MTP sidecars are kept out of the model list.
- **Separate browser windows.** QLauncher opens the local chat in a dedicated window on supported desktop browsers.

## Highlights from 1.60

- **See the thinking budget while a request runs.** The status row shows **Think max** alongside Temp, Top-p and Top-k. On Strata, a reported per-request token limit takes priority. Auto lets the runtime choose. A change to **Next reasoning** applies to the next launch.
- **See which sampling defaults apply.** The offline catalog follows the selected reasoning mode. Hover over the row to see model and family guidance. GLM-4.5-Air-Derestricted and Ripple show **Runtime defaults** with an explanation. The row adapts to the available width.
- **Set generation defaults per model.** Setup offers maximum output tokens and sampling temperature for Strata and QLauncher quick chat. Clients can supply their own request values. You can also select **Auto** again after choosing a Strata reasoning level.

- **Start a model with a compatible engine.** If the current backend cannot load the selected model, QLauncher offers **Switch and start** when a compatible engine is configured. **Open Runtime Setup** takes you to the missing configuration when there is no suitable route.
- **Reconnect a moved model.** For a supported Strata or Xolotl profile, **Update path and start** shows the replacement path for your approval. QLauncher checks the model and its required companion files before updating the profile.
- **Use the model from another computer.** Under **Setup → Connection**, choose **This computer only** or **Share on local network**. Once the server is **Ready**, **Copy API URL** copies the client address with the active port and `/v1`. On a computer with several network adapters, you can choose which address to share.
- **Read Help at the same size as Setup.** The handbook, suggested settings and prompt editor follow the Setup font size and zoom.

## Quick start

**Need help setting up a server?** In QLauncher, open **More → First steps** and copy the included prompt into your preferred AI assistant. Setting up compatible server builds, accelerators, models and profiles can be complex; the prompt helps the assistant guide you through your platform and verify the result. Review commands before running them, and do not share passwords, API keys or identifying local paths. The same guide and prompt are available in [Server setup and prompt](docs/SERVER_SETUP.md).

1. Install the package for your operating system from the table above. On Linux you can also run `sudo apt install ./TurboQuant_QLauncher-Linux-1.70-r9-amd64.deb` from the download directory.
2. Open **TurboQuant QLauncher** from the Windows desktop or Start menu, from the Linux application menu, or from Applications on macOS. The Linux launcher adds a desktop shortcut on first launch when a desktop folder is available.
3. Get a compatible inference engine and model. For llama.cpp you need a server build and a GGUF model. [Server builds](#get-a-llama-server-build) · [GGUF models](https://huggingface.co/models?search=GGUF)
4. Open **Setup**. Add your model folder under **Models**, choose the server or profile under **Runtime**, and select **Save settings**.
5. Click a device row to inspect its free memory. Press **Start** or double-click that row to load the model. When **Ready** turns green, select **Browser** to open the chat.

The Windows installer shows progress while it installs the program and shortcuts. If Setup requests the Visual C++ runtime, install the x64 Redistributable and run the MSI again. [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/)

**Windows settings.** The desktop and Start menu shortcuts use `%LOCALAPPDATA%\Programs\TurboQuant QLauncher\TurboQuant_QLauncher.json`. Moving the program in an update keeps this profile. A settings file in another destination folder is preserved. To use that folder as a separate profile, start the executable with `--instance-dir "D:\My QLauncher Profile"`.

## Get a llama-server build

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
- **DFlash2 for Ripple:** optional Q4 draft and one draft token. The Linux package includes a memory-estimation helper for the CUDA build of [llama.cpp b12503](https://github.com/ggml-org/llama.cpp/releases/tag/b12503); obtain the [Q4 draft GGUF](https://huggingface.co/ashbash/Ripple-65B-Preview-DFlash2-GGUF) separately and configure it under **Setup → Runtime**. A matching helper for Windows must be supplied separately and has not yet been tested there.
- Text and Vision controls for separately configured compatible models. **More** offers model searches; **Credits / Licenses** shows acknowledgements and notices.

For Strata, follow the [Strata installation instructions](https://github.com/Niko1221/Strata) and configure its executable and the compatible model profile under **Setup → Runtime**. Strata and its models have their own requirements and licenses.

For Inkling with [Xolotl](https://github.com/Indras-Mirror/Xolotl), install Xolotl separately and configure its executable, source folder, and a compatible profile under **Setup → Runtime**. See `docs/XOLOTL.md` in the installed application files. This integration was tested on Linux; Windows support has not yet been verified.

## Credits and licenses

Thank you to [Indras-Mirror and the Xolotl contributors](https://github.com/Indras-Mirror/Xolotl) for Xolotl and its Inkling engine.

Thank you to the [llama.cpp](https://github.com/ggml-org/llama.cpp), [Strata](https://github.com/Niko1221/Strata), [TheTom](https://github.com/TheTom/llama-cpp-turboquant), [spiritbuun](https://github.com/spiritbuun/buun-llama-cpp) and [turbo-tan](https://github.com/turbo-tan/llama.cpp-tq3) teams and contributors. TurboQuant is based on [research by Zandieh et al.](https://arxiv.org/abs/2504.19874).

DFlash2 builds on the original [DFlash research and project](https://github.com/z-lab/dflash) and [Inco AI's DFlash2 work](https://inco.ai/blog/dflash2/). Thanks to [SubSir and the llama.cpp contributors](https://github.com/ggml-org/llama.cpp/pull/27342), [iSevenDays and contributors](https://github.com/ggml-org/llama.cpp/pull/31904), [Ricursive Intelligence](https://huggingface.co/ricursiveAI/Ripple-65B-Preview-DFlash2) and [ashbash](https://huggingface.co/ashbash/Ripple-65B-Preview-DFlash2-GGUF) for the engine, models and conversion.

We also thank [seanrasch](https://github.com/seanrasch), [AmesianX](https://github.com/AmesianX), [primoco](https://github.com/primoco), and the [Rust](https://www.rust-lang.org/), [Tcl/Tk](https://www.tcl-lang.org/), [FreeType](https://freetype.org/) and [Ubuntu Font Family](https://design.ubuntu.com/font/) contributors. Development and documentation were assisted by [Claude](https://www.anthropic.com/claude) and [OpenAI Codex](https://openai.com/codex/).

QLauncher is an independent community project under the [MIT License](LICENSE). Release packages include the full third-party notices and licenses; external servers and models carry their own terms.

## Older Python version

The [legacy folder](legacy/) contains the historical Python launcher and older manual. The current native launcher is distributed through the binary releases. GitHub's automatically generated release source archives contain the older Python repository, not the current native Rust source.
