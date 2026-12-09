# Getting a server running with QLauncher

QLauncher manages a compatible inference server. Install a server and obtain a model separately, then register their paths in **Setup → Runtime** and **Setup → Models**. The runtimes under **Runtimes ▾** are found by their install location instead; see [Runtimes](#runtimes-runtimes--below-turboquant). The steps depend on the operating system, GPU, model format and engine.

## Choose a route

| What you have | Starting point |
| --- | --- |
| A supported GGUF model | An official [llama.cpp release](https://github.com/ggml-org/llama.cpp/releases) with `llama-server`, or a build from its [source repository](https://github.com/ggml-org/llama.cpp). |
| A model for a particular TurboQuant fork | That fork's own source and instructions. Check the model, cache formats and platform before building. |
| A supported Flash-Next, Inkling or Ling profile | The [Strata project](https://github.com/Niko1221/Strata) and the engine and files for that model. A `.strata` file needs its matching engine and profile. |
| Apple Silicon and an MLX model | [oMLX](https://github.com/jundot/omlx) or [Osaurus](https://github.com/osaurus-ai/osaurus); Osaurus also runs JANG packages. MLX and GGUF are different formats. |
| A Qwen, Inkling-2, MiniMax or GLM-5-Next model for tqLLM | [tqLLM](https://github.com/turbo-tan/tqllm) (`tqserve`), on NVIDIA GPUs or Apple Silicon. |
| A Safetensors model on an NVIDIA GPU (Linux, Windows) | [SGLang](https://github.com/sgl-project/sglang) or [vLLM](https://github.com/vllm-project/vllm), installed natively, in Python, as a local Docker image or (Windows) in WSL. |

For llama.cpp, first check whether an official prebuilt archive already matches your machine. CUDA archives may require the matching CUDA runtime libraries from the same release. Keep the executable and its libraries together in a dedicated folder. On Apple Silicon select a macOS arm64 build with Metal support. The [official build instructions](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) describe source builds and backend dependencies.

In QLauncher, add the model directory under **Setup → Models**. Under **Runtime**, browse to `llama-server` or `llama-server.exe`, or use **Find server builds…** on the parent folder. For Strata or Xolotl, configure the corresponding executable and matching profile and companion files. On Apple Silicon, a Strata Metal route needs Strata Control, the Metal engine and a compatible profile; their version numbers can differ. The current QLauncher Xolotl/Inkling route requires NVIDIA/CUDA. Strata Metal support alone does not establish Xolotl/Inkling support on Apple Silicon. Save settings, select the model and device, and press **Start**. After **Ready**, open **Browser**. Exact support varies with the model, server version, device and driver.

## Building llama.cpp from source

If the official release does not provide a suitable executable, the following is the basic CMake workflow on a machine with Git, CMake and a working C/C++ toolchain. Choose the [appropriate backend flags and dependencies](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) for your version and hardware. This baseline does not by itself guarantee GPU acceleration.

```sh
git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
# Select a compatible release or commit before configuring.
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
```

Find `llama-server` in the build output and keep its runtime libraries alongside it. Verify the executable version and supported devices when the build provides those options. Configure the path in QLauncher. Windows Visual Studio and GPU backends can require additional commands and dependencies from the build documentation.

## Runtimes (Runtimes ▾ below TurboQuant)

Choose a runtime there to see its models as cards; Start, Browser and Stop work as for llama.cpp. QLauncher starts the runtime server itself when it is not running, and Stop ends only a server QLauncher started; a server that was already running is only unloaded. A runtime and a GGUF/Strata model do not run at the same time. Servers listen on 127.0.0.1 only. Ctx on the main screen applies to tqLLM, SGLang, vLLM and oMLX; it is greyed out for Osaurus, which sets the context in its own settings. Auto leaves the runtime's own setting in place. Environment variables must be set for the QLauncher process (for example in the shell or desktop session that starts it).

- **oMLX (Apple Silicon):** install oMLX.app, open it once and set an API key in its settings. QLauncher reads its settings from ~/.omlx (or OMLX_BASE_PATH) and only offers models inside oMLX's own model folders. Cards: MLX-quantized Safetensors folders (config.json with quantization bits and group_size). Port and key come from oMLX's settings. Ctx has its own value for oMLX (Auto until you change it with oMLX selected); QLauncher stores it as the model's max_context_window in oMLX (its admin API, the same API key), where it stays after QLauncher stops and also applies to oMLX's other clients. It is not changed while oMLX already has the model loaded, and Auto never changes oMLX's setting.
- **Osaurus (Apple Silicon):** install Osaurus.app (or put the osaurus CLI on PATH, or set OSAURUS_CLI). Models belong in ~/MLXModels, ~/Documents/MLXModels or the folder chosen in Osaurus settings. Cards: MLX-quantized folders and JANG packages (jang_config.json). Default port 1337; an API key is optional (OSAURUS_API_KEY).
- **tqLLM (all platforms):** QLauncher starts tqserve from TQSERVE_CLI, ~/.local/bin, /opt/homebrew/bin or /usr/local/bin (macOS), %LOCALAPPDATA%\Programs\tqllm (Windows) or PATH, on port 8086 (TQLLM_PORT). Ctx is passed as --context. Cards: GGUF and Safetensors models of architectures QLauncher recognizes for tqLLM (currently Qwen 3.x and 4, Inkling-2, MiniMax, GLM-5-Next; a folder without a card is named in the line below the model heading), .tqfn files, and MLX Qwen 3/4 folders on Apple Silicon. Models in ~/.cache/tqllm/models are found as well.
- **SGLang and vLLM (Linux, Windows; NVIDIA):** QLauncher uses, in this order, a Docker container named under external_gpu_services in the QLauncher settings file (its model folder mounted at /model), the sglang/vllm command (SGLANG_CLI / VLLM_CLI, ~/.local/bin, PATH), a Python with the package (SGLANG_PYTHON / VLLM_PYTHON), a local Docker image (lmsysorg/sglang or vllm/vllm-openai; QLauncher never downloads images, pull one yourself) and, on Windows, WSL. Ports 30000 (SGLang) and 8000 (vLLM); keys SGLANG_API_KEY / VLLM_API_KEY. One GPU per model, the one selected on the card; Ctx is passed as --context-length (SGLang) or --max-model-len (vLLM), except to a configured container, which keeps its own setting; tensor parallelism is not passed. Cards: unquantized or non-MLX Safetensors folders with a chat config.json.

When a folder from Setup → Models has no card for the selected engine, the line below the model heading names it and the reason.

## A prompt for an AI assistant

Open **More → First steps** in QLauncher to copy the prompt, or copy it below into Claude, GPT, DeepSeek or another AI assistant. Replace usernames, device names, network addresses and personal paths with placeholders before sending information to an external service. Never share keys, passwords, tokens or private configuration. A coding agent with terminal access on the computer can inspect the machine and carry out the checks. In an ordinary chat without computer access, provide the requested details and run the suggested commands yourself. Replace bracketed information when known. Review proposed downloads and system changes before approving them.

```text
Help me set up TurboQuant QLauncher on this computer so I can load and chat with a local model.

Operating system and version: [fill in, or inspect]
CPU, GPU and available RAM / VRAM: [fill in, or inspect]
Model name and format: [fill in, or inspect]
Model path: [placeholder, or inspect locally]
Preferred engine, if any: [llama.cpp / TurboQuant fork / Strata / Xolotl / oMLX / Osaurus / SGLang / vLLM / tqLLM / undecided]
Goal: [chat / vision / other]

1. Inspect only the machine and files I authorize. Never ask me to paste API keys, passwords, tokens or private configuration into the chat. Before sending information to an external AI service, replace usernames, device names, network addresses and personal paths with placeholders. Keep real settings and paths on my computer. Identify the operating system and version, processor architecture, accelerator, driver, available RAM or unified memory / VRAM, model format, QLauncher version and installed servers. Preserve my existing settings, models and running workloads.
2. Consult current official documentation and releases. For each requested combination, check both (a) engine support and (b) support in my exact QLauncher version. Check the model architecture, quantization, operating system and accelerator. Distinguish GGUF, .strata, native weights and MLX; identify companion weights, tokenizer, projector, prediction head, runtime libraries and profile only where needed. Report sources and component versions. Do not treat inherited documentation or a similarly named engine as proof of compatibility.
3. Choose a verified platform-specific prebuilt package when suitable; otherwise explain a source build using the official instructions, required dependencies, version or commit, accelerator flags and placeholder paths. On Apple Silicon use an arm64/Metal build where supported; MLX and JANG models need a compatible runtime, not a GGUF server. QLauncher offers further runtimes as model cards under Runtimes ▾ below TurboQuant: oMLX and Osaurus on Apple Silicon, SGLang and vLLM on Linux/Windows, tqLLM on all platforms. They have no Setup field; read the RUNTIMES section of First steps (also in docs/SERVER_SETUP.md of the QLauncher repository) for where QLauncher looks for each runtime, its port, API key variable and model folders, and install the runtime there or set the named environment variable for the QLauncher process. QLauncher starts these servers itself, never downloads Docker images, passes Ctx to tqLLM, SGLang, vLLM and oMLX (for oMLX as its per-model max_context_window; Osaurus keeps its own setting) and uses one GPU for SGLang and vLLM. On Linux and Windows select the appropriate OS and accelerator build. Do not invent flags or claim that all optional backends are required.
4. For Strata, distinguish the app, Control frontend and model-specific engine: they can have different versions. On Apple Silicon, verify Strata Control, the Metal engine, the matching profile and all its referenced files; confirm the frontend and launcher accept that route. For Xolotl, check its actual engine and QLauncher integration independently. The current QLauncher Xolotl/Inkling route requires NVIDIA/CUDA; do not assume that Strata's Metal support or inherited Mac documentation makes it available on Apple Silicon. Recheck this against the versions actually installed.
5. Verify publisher checksums when available. Keep each build with its own matching libraries in a separate versioned folder. Back up the current settings. Register the model folder and compatible executable in Setup; add new server builds to free slots without changing my active selection. Where applicable register the correct frontend and model profile, and verify every required referenced file locally. Preserve existing builds and settings; never silently overwrite them. If you cannot make a change, explain the exact local steps using placeholder paths.
6. Check versions and device enumeration. For each requested test, select the backend, model and device in QLauncher, start with an appropriate modest context, wait for Ready and send a short local chat request. Report which device was actually used and whether the answer completed. A version check, profile plan or Ready state alone is not an inference test. Ask before stopping an existing workload or making system-wide changes.
7. Present a concise checklist for each requested backend and model: QLauncher and engine support; frontend and engine versions; profile and required files; device and memory fit; live start and complete answer. Label each item verified, untested or blocked, explain missing requirements and errors, and give the next useful step. Do not generalize one successful model test to other combinations.

Show me the evidence using placeholder paths and anonymized details. Treat any performance or memory estimate as an estimate until it has been tested on this machine.
```
