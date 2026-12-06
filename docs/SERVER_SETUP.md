# Getting a server running with QLauncher

QLauncher manages a compatible inference server. Install a server and obtain a model separately, then register their paths in **Setup → Runtime** and **Setup → Models**. The steps depend on the operating system, GPU, model format and engine.

## Choose a route

| What you have | Starting point |
| --- | --- |
| A supported GGUF model | An official [llama.cpp release](https://github.com/ggml-org/llama.cpp/releases) with `llama-server`, or a build from its [source repository](https://github.com/ggml-org/llama.cpp). |
| A model for a particular TurboQuant fork | That fork's own source and instructions. Check the model, cache formats and platform before building. |
| A supported Flash-Next, Inkling or Ling profile | The [Strata project](https://github.com/Niko1221/Strata) and the engine and files for that model. A `.strata` file needs its matching engine and profile. |
| Apple Silicon and an MLX model | A compatible [oMLX](https://github.com/jundot/omlx) installation and model. MLX and GGUF are different formats. |

For llama.cpp, first check whether an official prebuilt archive already matches your machine. CUDA archives may require the matching CUDA runtime libraries from the same release. Keep the executable and its libraries together in a dedicated folder. On Apple Silicon select a macOS arm64 build with Metal support. The [official build instructions](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) describe source builds and backend dependencies.

In QLauncher, add the model directory under **Setup → Models**. Under **Runtime**, browse to `llama-server` or `llama-server.exe`, or use **Find server builds…** on the parent folder. For Strata or Xolotl, configure the corresponding executable and matching profile and companion files. Save settings, select the model and device, and press **Start**. After **Ready**, open **Browser**. Exact support varies with the model, server version, device and driver.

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

## A prompt for an AI assistant

Copy the prompt below into Claude, GPT, DeepSeek or another AI assistant. A coding agent with terminal access on the computer can inspect the machine and carry out the checks. In an ordinary chat without computer access, provide the requested details and run the suggested commands yourself. Replace bracketed information when known. Review proposed downloads and system changes before approving them.

```text
Help me set up TurboQuant QLauncher on this computer so I can load and chat with a local model.

Operating system and version: [fill in, or inspect]
CPU, GPU and available RAM / VRAM: [fill in, or inspect]
Model name, path and format: [fill in, or inspect]
Preferred engine, if any: [llama.cpp / TurboQuant fork / Strata / oMLX / undecided]
Goal: [chat / vision / other]

1. Inspect the machine and the files I provide. Never ask me to paste API keys or personal configuration into the chat. Identify the operating system, architecture, GPU, driver, available memory, model format and any installed QLauncher or inference servers. Preserve my existing settings and running workloads.
2. Consult current official documentation and release notes. Identify whether the chosen engine actually supports this model, operating system and GPU. Distinguish GGUF, .strata and MLX; identify required companion files such as a projector, tokenizer, profile or runtime libraries. Cite exact sources and versions.
3. Recommend a compatible prebuilt server if available. If a source build is needed, give exact commands for this OS and hardware, including dependencies, version or commit, backend flags and expected output paths. Do not invent flags or compatibility.
4. Check the download and verify available publisher checksums. Explain how to keep each server build and its matching libraries together and how to select the server, model folder and profile in QLauncher. Do not overwrite my existing builds or settings.
5. Verify the server version and device enumeration when available. Start one compatible model with a suitable initial context, wait for Ready, and send a short local chat request. Report the actual device and whether the answer finished. Explain unresolved compatibility, memory or driver issues. Ask before stopping an existing workload or making system-wide changes.

Show me the evidence and exact paths used. Treat any performance or memory estimate as an estimate until it has been tested on this machine.
```
