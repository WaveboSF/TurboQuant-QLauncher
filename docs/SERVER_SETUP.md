# Getting a server running with QLauncher

QLauncher manages a compatible inference server. Install a server and obtain a model separately, then register their paths in **Setup → Runtime** and **Setup → Models**. The runtimes under **Runtimes ▾** are found by their install location instead; see [Runtimes](#runtimes-runtimes--below-turboquant). The steps depend on the operating system, GPU, model format and engine.

## Choose a route

| What you have | Starting point |
| --- | --- |
| A supported GGUF model | An official [llama.cpp release](https://github.com/ggml-org/llama.cpp/releases) with `llama-server`, or a build from its [source repository](https://github.com/ggml-org/llama.cpp). |
| A model for a particular TurboQuant fork | That fork's own source and instructions. Check the model, cache formats and platform before building. |
| A Nano 95B model with its NCX profile | [NemoChonk on Strata](#nemochonk-on-strata) |
| GLM-5.4 GGUF shards on Linux x86-64 with one NVIDIA GPU | [Abyss with an SSD index](#glm-54-with-abyss) |
| A supported Muse Glimmer, Qwen4, Flash-Next, Inkling or Ling profile | The [Strata project](https://github.com/Niko1221/Strata) and the engine and files for that model. A `.strata` file needs its matching engine and profile. |
| Apple Silicon and an MLX model | [oMLX](https://github.com/jundot/omlx) or [Osaurus](https://github.com/osaurus-ai/osaurus); Osaurus also runs JANG packages. MLX and GGUF are different formats. |
| A Qwen, Inkling-2, MiniMax or GLM-5-Next model for tqLLM | [tqLLM](https://github.com/turbo-tan/tqllm) (`tqserve`), on NVIDIA GPUs or Apple Silicon. |
| A Safetensors model on an NVIDIA GPU (Linux, Windows) | [SGLang](https://github.com/sgl-project/sglang) or [vLLM](https://github.com/vllm-project/vllm), installed natively, in Python, as a local Docker image or (Windows) in WSL. |

For llama.cpp, first check whether an official prebuilt archive already matches your machine. CUDA archives may require the matching CUDA runtime libraries from the same release. Keep the executable and its libraries together in a dedicated folder. On Apple Silicon select a macOS arm64 build with Metal support. The [official build instructions](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) describe source builds and backend dependencies.

In QLauncher, add the model directory under **Setup → Models**. Under **Runtime**, browse to `llama-server` or `llama-server.exe`, or use **Find server builds…** on the parent folder. For Strata or Xolotl, configure the corresponding executable and matching profile and companion files. On Apple Silicon, a Strata Metal route needs Strata Control, the Metal engine and a compatible profile; their version numbers can differ. The current QLauncher Xolotl/Inkling route requires NVIDIA/CUDA. Strata Metal support alone does not establish Xolotl/Inkling support on Apple Silicon. Save settings, select the model and device, and press **Start**. After **Ready**, open **Browser**. Exact support varies with the model, server version, device and driver.

## NemoChonk on Strata

The Linux test used Strata Control 0.1.92, the NCX 0.1.91 engine and one NVIDIA GPU. Install [Strata](https://github.com/Niko1221/Strata) and choose a profile built for the exact model and accelerator. Review the paths and arguments before trusting a profile. It can start a local executable.

1. Add the main model directory in **Setup → Models**. For a native Nano 95B pack, keep the original tokenizer folder beside the main `.strata` file. For Abiray GSQ-RCO, use the main GGUF with the `nemochonk` architecture.
2. Prepare a separate serving tokenizer with the compatible Strata tools. For GSQ-RCO, check for `tokenizer.json`, `vocab.json`, `merges.txt`, `token_type.json` and `chat_template.jinja` in that directory.
3. In **Setup → Runtime → Flash-Next / Strata**, register Strata Control and select **NemoChonk profile JSON**. The profile needs the NCX executable, the serving tokenizer, `--model` and `--ctx`. The Abiray IQ3_XXS test used 8,192 tokens.
4. For images or MTP, point `--vision` and `--dmtp5` at the matching Strata files. The paths must agree with `nemochonk_vision` and `nemochonk_dmtp5` in the profile. A GGUF projector or draft for another runtime cannot substitute for these files.
5. Save, leave **Text** selected, choose **Flash-Next / Strata** and press **Rescan Models**. Select the main model and one NVIDIA GPU. Press **Start**, wait for **Ready**, then open **Browser**. Try a short text request. For a card marked **Vision**, attach an image in the same chat. Check the server log for the vision encoder and DMTP-5 if enabled.

If a card is missing, verify the serving tokenizer and the model path in the profile. Draft and vision files do not appear as standalone models.

## GLM-5.4 with Abyss

Use **Runtimes → Abyss** for GLM-5.4 text generation on Linux x86-64 with CUDA 13, one NVIDIA GPU and a fast local SSD. The tested Mix-284G configuration used almost 30 GiB of VRAM and a 24 GiB host expert cache, plus system memory for other buffers. Leave additional free space for the index. Loading model data from SSD is independent of the llama.cpp prompt cache.

1. Set `QL_ABYSS_HOME` to a trusted [Abyss 1.3.296 installation](https://github.com/zephel01/Abyss/releases/tag/v1.3.296) outside your model library. Use the matching Linux x64 CUDA build and verify it against the release. The runtime directory needs `VERSION`, `serve/server.py`, an isolated Python environment in `.venv`, the packing tools and the engine files in `build/`, including `PREBUILT.json` and `abyss`.
2. Verify every GGUF shard against the model publisher's checksums. Keep the complete set in a directory of its own. Prepare the index once using the runtime's `tools/iq_pack.py`. The example below uses symbolic links between the index folder and the original shards. Set `first` to the absolute path of the first shard. Use a fresh pack directory and leave the original files in place.

```bash
set -eu
umask 077
root=$(realpath "$QL_ABYSS_HOME")
test -f "$first"
out="$root/pack/$(basename "$first" .gguf)"
test ! -e "$out"
mkdir -p "$root/pack"
for f in "$(dirname "$first")"/*-of-*.gguf; do
    ln -s "$f" "$root/pack/"
done
"$root/.venv/bin/python" -I -B "$root/tools/iq_pack.py" --gguf "$first" --out "$out"
```

3. Open QLauncher with `QL_ABYSS_HOME` set in its environment. In **Setup → Models**, add the original shard directory. Choose **Runtimes → Abyss** and rescan. The complete set appears as one card.
4. Select one NVIDIA GPU and start with **Ctx Auto** (2,048 tokens). Wait for **Ready** and send a short text request. The default local port is 8088. Set `QL_ABYSS_PORT` before launch to choose a different port.
5. If the index is missing or stale, check the selected first shard and link targets. Rebuild the index in a fresh location if the weights change. **Stop** cancels loading. **Unload GPU** releases the model after startup.

## SSD prompt cache

QLauncher offers an optional SSD cache for the primary llama.cpp server. After a restart, your client must resend the chat history. The server can then skip processing the portion of the prompt that matches a saved entry. The cache does not reduce the GPU memory required to load the model.

**Privacy.** This feature is off by default. Cache files can contain readable conversation data. Use a private local profile and keep its `prompt-cache-v1` folder out of shared folders and support reports.

1. Choose a compatible server such as [llama.cpp b13489](https://github.com/ggml-org/llama.cpp/releases/tag/b13489). Check that `llama-server --help` lists both `--cache-disk` and `--cache-disk-max-size`. Keep the RAM cache enabled.
2. Stop the model and open **Setup → Runtime → llama.cpp → llama.cpp options**. Enable **SSD cache · save prompts automatically**, set **Cache limit (GiB)** and save. The initial limit is 12 GiB. Choose between 1 and 512 GiB. All models in this profile share the limit.
3. Start the model and use your chat client as usual. When you finish, press **Stop** and let the server exit normally so it can write eligible prompts. A forced exit can lose the latest entry.
4. Restart the same model with matching settings, reopen the chat in your client and send a follow-up. Changing the model, chat template, KV format or an early message can force the server to process the prompt again. Short prompts may be skipped.

**Managing space.** The server removes older entries as it writes. Leave room for one extra file during a save. To remove existing entries, stop the model, choose **Clear cache…** and confirm. This clears cached prompts for all models in this profile. It leaves your models, client history and other profiles intact. Turning off caching alone leaves existing files on disk.

The [llama.cpp disk prompt cache](https://github.com/ggml-org/llama.cpp/blob/b4db4ebf8/tools/server/README.md#prompt-cache-on-disk) is experimental. This setting does not affect the separate Vision server or external runtimes.

## Thinking controls

Select a llama.cpp text model and click **Thinking**. The available choices depend on the chat template and server build. **Runtime** leaves the choice to the template when QLauncher cannot identify a supported switch.

| Setting | What happens when you press Start |
| --- | --- |
| **Full** | The model uses its default reasoning behavior. QLauncher adds no token cap. |
| **1536** | QLauncher asks a compatible server to limit reasoning to 1,536 tokens with `--reasoning-budget 1536`. This can leave more of the output allowance for the answer. The chat template affects how the limit works. |
| **Off** | QLauncher requests a direct answer. |

A fresh installation starts at **Full**. If you previously used **Disable thinking**, that preference applies until you save a choice for the selected model file. A build without budget support skips **1536** and preserves the saved choice for compatible builds.

To change this setting while the model is running, confirm the unload, choose the setting and press **Start** again. Cancel to keep the current session.

Muse Glimmer 1.5 uses named levels such as **Low**. These describe reasoning effort and have no fixed token equivalent. For supported Strata profiles, choose **Reasoning** to set a level or **Auto** to restore the default. **Think max** can show a runtime budget when no named level is selected. **Next reasoning** changes the next launch. Unrecognized effort values are read-only.

## Sampling defaults

After the server reaches **Ready**, compare the preset and your saved choices with the defaults reported by the running server. Check again after changing server builds. A server may accept a reasoning budget at startup without reporting the numeric value in its defaults.

QLauncher 1.98 applies presets when it recognizes a supported model file. For llama.cpp Text and Vision servers these can include temperature, top-p, top-k, min-p, presence penalty and repetition penalty. Values can differ between thinking and non-thinking modes. If the mode is undetermined, the launcher leaves conflicting values to the runtime. An unmatched model keeps its runtime defaults.

1. Select the model and check the values displayed by the launcher. Explicit server flags and environment settings take priority over a preset.
2. Start the server. For llama.cpp, check `default_generation_settings.params` at the local server's `/props` endpoint when available.
3. Check what the client sends. A request containing `"temperature": 0.6` uses that value even when the server default is 1.0. Omit a parameter in the client to inherit the server setting.

For Strata and oMLX, QLauncher quick chat can supply missing values while respecting saved settings. Other clients can specify their own values. Changing a launcher default cannot change a value already sent by a client.

## Muse Glimmer 1.5

### Muse Glimmer with Strata

1. Install [Strata](https://github.com/Niko1221/Strata) separately. Use Strata Control and the Glimmer engine for CUDA or Metal. The tests for this release used Control 0.1.92 and Glimmer 0.1.91.
2. In Control, prepare a profile for your Muse Glimmer 1.5 GGUF with its exported tokenizer. In the profile’s `args` list, supply `--model` and a positive `--ctx`. Add `--draft` for DFlash2 and `--mmproj` for images as needed. Use absolute file paths and put each flag and value in separate entries.
3. Add the GGUF folder under **Setup → Models**. Under **Setup → Runtime → Flash-Next / Strata**, set up Strata Control and choose **Muse Glimmer profile JSON**. Keep only trusted profiles in its folder. QLauncher can also match other profiles there that use the same engine.
4. Select **Flash-Next / Strata**, rescan models, choose the Muse card and one GPU, then press **Start**. Begin with a short context and a text prompt. The DFlash2 indicator reflects the selected profile. To change the draft, edit the profile in Control.
5. On a **Vision** card, send an image to the main server via `/v1/chat/completions`. Leave the separate Vision service off for this setup.

### Muse Glimmer with llama.cpp

**If QLauncher cannot estimate DFlash2 memory**, check the environment used to launch Muse. Remove the reported `LLAMA_ARG_OVERRIDE_TENSOR` or `LLAMA_ARG_LAZY_MODE` setting from that environment and restart the launcher. Keep overrides needed by other models in their own launch environments. If the estimate still exceeds available memory, reduce the context size.

Choose **llama.cpp** and keep each model family in its own folder. Select a main model in QLauncher. Leave the projector and draft beside it with their original filenames.

#### CHiPS Abliterated

Download one or both [CHiPS main models](https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-GGUF) and the [matching Unsloth companion files](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF). One copy of the Q4_K_M projector and draft serves both target models.

| File | Purpose |
| --- | --- |
| `Muse-Glimmer-1.5-30B-CHiPS-Abliterated-UD-Q4_K_XL.gguf` | Selectable Q4 target |
| `Muse-Glimmer-1.5-30B-CHiPS-Abliterated-UD-Q6_K_XL.gguf` | Selectable Q6 target |
| `mmproj-Muse-Glimmer-1.5-30B-Q4_K_M.gguf` | Projector for Text and Vision |
| `dflash-Muse-Glimmer-1.5-30B-Q4_K_M.gguf` | Draft required with DFlash2 enabled |

Select **Low** for a short test. Start at 32,768 tokens if memory allows. The Q6 target, draft, projector and context must all fit. Reduce the context or use a compatible combined GPU configuration if a single GPU runs out of memory. For a comparison, turn DFlash2 off and repeat the same request.

#### Original INT4

Use the [official INT4 GGUF files](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF). Keep the original filenames in one model directory.

| File | Purpose |
| --- | --- |
| `Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf` | Select this main model in QLauncher. |
| `mmproj-Muse-Glimmer-1.5-30B-INT4.gguf` | Matching projector required for both Text and Vision. |
| `dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf` | Matching draft required when DFlash2 is on. |

#### Start either variant

Use a server build that supports the 1.5 projector and native `draft-dflash2`. [llama.cpp b13489](https://github.com/ggml-org/llama.cpp/releases/tag/b13489) was tested with these files on Linux CUDA and Apple Silicon Metal. If the model is missing from an MLX view, switch to **llama.cpp**, select the compatible build and rescan the model folder.

A fresh Muse profile uses **Xhigh** and enables **DFlash2**. Try **Low** for short conversations. Without a draft, turn DFlash2 off before starting. The projector is still required. Start with a modest context and try one short text request. If your server returns draft statistics, look for accepted draft tokens to confirm that speculation is working. Compare response times with your own prompts and hardware.

#### Check memory on two RTX cards

With llama.cpp on NVIDIA GPUs, the active model shows how much VRAM is free now. When you select another model or switch to **Comb.GPU**, look for **after switch**. QLauncher adds the memory the current model process would release on each card to the free memory on that card. Hover over the meter to see the breakdown.

For example, if a card has 12 GiB free and the running model holds 8 GiB on it, the estimate is about 20 GiB after switching. If process readings are missing or stale, QLauncher uses the 12 GiB currently free. Other applications can change the available memory before the server starts.

Select **Comb.GPU** and hover over the meter to see each card’s estimated share and available memory. The estimate leaves 1 GiB of headroom on each card. The meter reflects the card with less headroom after that reserve. If you see **Check GPU split**, try a smaller context or free memory on the constrained card. The start check uses the server’s memory probe when available.

## Qwen4-35B-A3B in Strata

1. Install Strata Control and the engine for your device. Keep your model, tokenizer and PLE file together. Start with a modest context and one GPU.
2. For **Compact, Balanced or Ultra on NVIDIA**, prepare the tier's profile in Control. Check the model, PLE and converted tokenizer. Enable MTP only with the matching sidecar. In **Setup → Runtime**, choose **Qwen4 Strata profile JSON**.
   - For a converted NVIDIA profile, add the folder containing the converted GGUF under **Setup → Models**. Keep the original weights and PLE file in place.
   - If the MTP pack's `experts.txt` starts with `format q4s`, check that `strata_file` gives the absolute path to the matching MTP `.strata` file. Keep `dense.bin` and `dense.txt` in the pack. Other native packs still need `experts.bin`.
3. For **Apple Silicon**, convert Compact, Balanced or Ultra with Strata Control. Keep the original weights and PLE file in place. For MTP, keep the `rt` directory beside `mtp-q2_0.gguf` and retain the source sidecar.
   - Under **Setup → Runtime**, choose Control's `bin/strata` and leave the prefix arguments empty. Under **Setup → Models**, add the folder containing the converted GGUF.
   - On Apple Silicon, automatic detection uses a single standard Metal profile next to the converted GGUF. Keep the versioned Control and q4-lite directories side by side. Their versions can differ. The profile must point to the `strata` executable inside the engine directory, and the Metal component manifest must match that directory's version. Leave both Qwen4 profile fields empty to use it. Explicit settings take priority.
   - For a custom layout or multiple profiles, choose the trusted Metal JSON under **Setup → Runtime → Qwen4 Strata profile JSON**. After rescanning, choose the converted model card, for example **SC117 · Qwen4 Ultra-Metal**. Check that the Apple GPU is selected.
4. For **GSQ-RCO IQ3_XXS on a supported NVIDIA or AMD engine**, prepare both original GGUF files together. Keep the source mapping, pack and preparation records. For MTP prepare block 40 from the first shard. Choose **Qwen4 GGUF profile JSON** under **Setup → Runtime**. You can keep the Ultra profile in its own field.
5. Select **Flash-Next / Strata → Rescan Models**. Select the matching card, press **Start**, wait for **Ready** and try a short chat. Check the device and MTP in the log. Repeat this check after any engine update.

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

## First build and image check

Open More → First steps and choose Copy AI setup prompt. Paste it into the assistant on the computer that will run the model. The same text is included with the app in docs/FIRST_STEPS_PROMPT.txt (on macOS, Show Package Contents → Contents → Resources → docs).

Build the inference server only if a suitable release is unavailable. For upstream llama.cpp, start in a checkout of the chosen revision with Git, CMake and a working C++ compiler. For an NVIDIA build, verify the driver and CUDA toolkit, then configure with cmake -S . -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release. On Apple Silicon use an arm64 compiler and the revision's Metal option. On Windows 11 use the x64 Developer PowerShell, C++ tools and Windows SDK for a native x64 build. Build with cmake --build build --config Release --target llama-server. Run the resulting server with --version and --list-devices. Install its matching libraries alongside it and register its actual output path in Setup → Runtime. Use the chosen fork's own build instructions for TurboQuant, Strata and Xolotl.

For llama.cpp GGUF vision, put the matching projector beside the model, enter the full model filename in Setup → Optional · Vision → Vision model filename and save. Choose Vision and Start. For a vision-enabled NemoChonk or Muse Strata profile, leave **Text** selected and attach the image in the primary chat. For Ling, set --vision and its .strata file path in the matching Strata profile and start Ling via Flash-Next / Strata. Send two different pictures without hints about their contents. Check the actual answers and engine log. A projector supplied for a base model needs this test for each derivative before you reuse it.

## Runtimes (Runtimes ▾ below TurboQuant)

Choose a runtime there to see its models as cards; Start, Browser and Stop work as for llama.cpp. QLauncher starts the runtime server itself when it is not running, and Stop ends only a server QLauncher started; a server that was already running is only unloaded. A runtime and a GGUF/Strata model do not run at the same time. Servers listen on 127.0.0.1 only. Ctx on the main screen applies to Abyss, Maya, tqLLM, SGLang, vLLM and oMLX. It is greyed out for Osaurus, which sets the context in its own settings. Auto leaves the runtime's own setting in place. Environment variables must be set for the QLauncher process (for example in the shell or desktop session that starts it).

- **oMLX (Apple Silicon):** install oMLX.app, open it once and set an API key in its settings. QLauncher reads its settings from ~/.omlx (or OMLX_BASE_PATH) and only offers models inside oMLX's own model folders. Cards: MLX-quantized Safetensors folders (config.json with quantization bits and group_size). Port and key come from oMLX's settings. Ctx has its own value for oMLX (Auto until you change it with oMLX selected); QLauncher stores it as the model's max_context_window in oMLX (its admin API, the same API key), where it stays after QLauncher stops and also applies to oMLX's other clients. It is not changed while oMLX already has the model loaded, and Auto never changes oMLX's setting.
- **Osaurus (Apple Silicon):** install Osaurus.app (or put the osaurus CLI on PATH, or set OSAURUS_CLI). Models belong in ~/MLXModels, ~/Documents/MLXModels or the folder chosen in Osaurus settings. Cards: MLX-quantized folders and JANG packages (jang_config.json). Default port 1337; an API key is optional (OSAURUS_API_KEY).
- **tqLLM (all platforms):** QLauncher starts tqserve from TQSERVE_CLI, ~/.local/bin, /opt/homebrew/bin or /usr/local/bin (macOS), %LOCALAPPDATA%\Programs\tqllm (Windows) or PATH, on port 8086 (TQLLM_PORT). Ctx is passed as --context. Cards: GGUF and Safetensors models of architectures QLauncher recognizes for tqLLM (currently Qwen 3.x and 4, Inkling-2, MiniMax, GLM-5-Next; a folder without a card is named in the line below the model heading), .tqfn files, and MLX Qwen 3/4 folders on Apple Silicon. Models in ~/.cache/tqllm/models are found as well.
- **SGLang and vLLM (Linux, Windows; NVIDIA):** QLauncher uses, in this order, a Docker container named under external_gpu_services in the QLauncher settings file (its model folder mounted at /model), the sglang/vllm command (SGLANG_CLI / VLLM_CLI, ~/.local/bin, PATH), a Python with the package (SGLANG_PYTHON / VLLM_PYTHON), a local Docker image (lmsysorg/sglang or vllm/vllm-openai; QLauncher never downloads images, pull one yourself) and, on Windows, WSL. Ports 30000 (SGLang) and 8000 (vLLM); keys SGLANG_API_KEY / VLLM_API_KEY. One GPU per model, the one selected on the card; Ctx is passed as --context-length (SGLang) or --max-model-len (vLLM), except to a configured container, which keeps its own setting; tensor parallelism is not passed. Cards: unquantized or non-MLX Safetensors folders with a chat config.json.

- **Abyss (Linux x86-64, CUDA 13)** uses a [separately prepared GLM-5.4 index](#glm-54-with-abyss) and one NVIDIA GPU.
- **Maya (Linux x86-64, CUDA 13)** requires a separate trusted runtime installation. Set `QL_MAYA_HOME` to its absolute path. Keep model data in a registered library or the runtime's models folder. Select **Runtimes → Maya**, rescan and choose one NVIDIA GPU. DeepSeek V4.1 Flash 1214 Maya-S and Megazord use Project Maya. The supported original GSQ-RCO variants use Atomic Engine. Keep the matching shards and support files together. See **More → First steps** for details.

When a folder from Setup → Models has no card for the selected engine, the line below the model heading names it and the reason.

## Adjust a running model

1. Finish any response you want to keep. Select **Ctx**, type the new token limit and press **Enter**. Review the proposed value. It can differ from your input if the model has a known maximum.
2. Confirm to restart the text model. **Cancel** keeps the current session. Wait for **Ready**, then try a short prompt. A successful start alone does not establish how much context a full conversation can use.
3. If memory is tight, check the selected context and the server log. If offered, return to the previous setting. With Osaurus, use the runtime's own context settings.

**Autoload** can be changed without interrupting the current run. When its label is green, check the status line to see which model will load next time.

If a toolbar button is disabled, click it to see which model would be unloaded. **No** or **Escape** keeps the model running. **Yes** interrupts the current reply. If text and Vision are both running, Vision stays active. Controls shared with Vision can remain locked. Required features such as mandatory MTP stay enabled. Use **Start** when the settings are ready.

## A prompt for an AI assistant

Open **More → First steps** in QLauncher to copy the prompt, or copy it below into Claude, GPT, DeepSeek or another AI assistant. Replace usernames, device names, network addresses and personal paths with placeholders before sending information to an external service. Never share keys, passwords, tokens or private configuration. A coding agent with terminal access on the computer can inspect the machine and carry out the checks. In an ordinary chat without computer access, provide the requested details and run the suggested commands yourself. Replace bracketed information when known. Review proposed downloads and system changes before approving them.

```text
Help me set up TurboQuant QLauncher on this computer. I want a working local model and a repeatable setup I can rebuild later. Guide me one step at a time in my language. Use the details you can check locally and ask only for what is missing.

My system: [Linux distribution / macOS version and chip / Windows 10 or 11 version]
My hardware: [CPU, GPU(s), VRAM, free RAM or unified memory, free disk space]
My model: [publisher, model repository, revision, format and quantization, or undecided]
My goal: [text / coding / image input / another task]
Existing model folder and engines: [inspect locally or use placeholders]

1. Find the shortest route to one working model. Check my QLauncher version, OS and CPU architecture, GPU driver, available memory, existing executables, model files and running servers. Check the exact release notes and model card for the model architecture, quantization and accelerator. Choose one supported engine for my goal. For a first installation, check the package minimum OS version and architecture. Start with a compatible prebuilt server if one exists. Explain what comes with the launcher package and which engine, runtime libraries and weights I still need.

2. Make a build sheet for this machine. For each missing component give the official source or release URL, tag or commit, OS and architecture, prerequisites, shell, working directory, exact ordered commands, output executable and companion libraries. Give the expected result and a verification command after each stage. On Linux/CUDA check the driver, toolkit and supported host compiler. On Windows 10 or 11 check the x64 Microsoft Visual C++ Redistributable for the launcher MSI. If the engine needs a native build, use Developer PowerShell, Visual Studio C++ Build Tools and the Windows SDK; keep WSL2 or Docker commands in their own environment. On Apple Silicon check the minimum macOS version of the package, arm64, Xcode Command Line Tools and Metal; for MLX use a runtime that accepts that format. For llama.cpp source builds verify the backend options for that revision in https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md and build the llama-server target in Release mode. For Benchmark and Bench All, also build llama-bench from the same revision and place it beside the server. For a TurboQuant fork use that fork's instructions and version. Keep each complete build in its own folder. If commands fail, read the first relevant error and fix that stage before rebuilding.

3. Assemble the model from its publisher's file list. Identify the selected weights, all numbered shards and only the tokenizer, projector or prediction head the route requires. For downloads use a resumable client, one transfer at a time, and validate published checksums when available. Put each model in its own directory. Back up my current configuration. For GGUF with llama.cpp, in Setup → Models add the library folder, enable the recursive scan when appropriate, save and use Rescan Models. In Setup → Runtime select the compatible executable (llama-server or llama-server.exe for GGUF). Find server builds can register extra builds in free slots. Point the settings at my actual local paths.

4. For Strata / Flash-Next, identify the Control frontend, architecture-specific engine and matching profile separately. Verify each component version and every profile path, including tokenizer, weights, optional MTP files and accelerator. Use only the instructions below that apply to my model.

For NemoChonk Nano 95B, register a trusted NemoChonk profile JSON in Setup → Runtime → Flash-Next / Strata. Match the main .strata or supported GSQ-RCO GGUF to the NCX engine, separate serving tokenizer, --ctx and any --vision and --dmtp5 Strata files. Verify a short chat on one NVIDIA GPU. For Abiray, begin at 8,192 tokens. Check the log for the requested image encoder and MTP.

For GLM-5.4 with Abyss, check Linux x86-64, a compatible CUDA 13 driver, one NVIDIA GPU, host memory and local SSD space. Verify Abyss 1.3.296 and QL_ABYSS_HOME. Check the publisher's checksums for every shard before preparing the offline index. Keep the originals in place. Explain how to link them under pack and run tools/iq_pack.py in a fresh directory. Add the original model folder, select Runtimes → Abyss and start at Ctx Auto (2,048 tokens). Verify a short text answer and release of the GPU after Stop.

For Qwen4-35B-A3B Compact, Balanced or Ultra .strata, check the exact compatible Strata Control and q4-lite engine, the .strata weights, required PLE GGUF and converted tokenizer. Create or inspect a matching profile with --model, --ple-gguf and --max-ctx or --max-context; for MTP, set qwen4_mtp_mode and qwen4_mtp to the matching sidecar. Register the frontend and the Qwen4 Strata profile in Setup → Runtime and select one NVIDIA GPU for the standard q4-lite route. Confirm the selected GPU and MTP in the engine output and test a short chat before increasing Ctx. Initial two-GPU experiments do not establish standard support. On Apple Silicon, use Strata Control’s Metal conversion for Compact, Balanced or Ultra. Keep the original .strata weights and PLE file in place. Add the converted GGUF folder in Setup → Models. With matching Control and q4-lite installations, select Flash-Next / Strata and press Rescan Models. QLauncher can match a single standard Metal profile beside the converted GGUF and select the detected Apple GPU. For custom layouts or several profiles, select the trusted JSON under Setup → Runtime → Qwen4 Strata profile JSON. Manual settings take priority. Keep the MTP rt directory beside mtp-q2_0.gguf and retain the source sidecar. The current Strata GSQ-RCO route requires a supported NVIDIA or AMD engine. For Qwen4 GSQ-RCO IQ3_XXS GGUF, use the separate Qwen4 GGUF profile JSON field. Check the original shard1 and shard2 mapping in own_gguf_files, prepared trunk and pack source records, tokenizer, PLE and optional block 40 MTP runtime with the matching strata engine. Keep the Ultra profile in its own field. Rescan and check that both cards are selectable. Ling image input additionally requires the matching vision file in the engine profile as two arguments, --vision and the local path to Ling-3.2-Air-Vision.strata. On Apple Silicon verify a supported Metal engine and profile. Check Xolotl separately; the QLauncher Xolotl/Inkling route requires NVIDIA/CUDA. For Runtimes ▾ (oMLX, Osaurus, tqLLM, SGLang or vLLM), match the engine to the files. For GGUF on NVIDIA or Apple Silicon, start with a compatible llama.cpp CUDA or Metal build. On Apple Silicon, open oMLX once, set its API key locally and put MLX models in oMLX’s own model folders. Osaurus accepts supported MLX and JANG models in its configured library. Select the corresponding entry under Runtimes ▾. On NVIDIA, supported native Safetensors models can use SGLang or vLLM. On Windows check the selected WSL or container environment can see both the GPU and the model files. Identify the runtime's model directory, executable or container, environment, port and authentication for this machine. Consult its own documentation for a compatible installation. A desktop app may inherit a different PATH from my shell.

5. Prove text first. Verify the server version and device enumeration, then select the model and device in QLauncher, use a modest context and press Start. Wait for Ready, open Browser and send a short prompt. Record the completed answer and the device actually used. If a folder has no model card, read the reason under the model heading. For an unknown architecture check the engine build; for an allocation error check free device memory, context and supported offload settings.

6. If I need images with a vision-enabled NemoChonk or Muse Strata profile, keep Text selected and send the images to the main chat. For llama.cpp GGUF vision, bind the exact installed model filename under Setup → Optional · Vision → Vision model filename. Place its publisher-matched .gguf projector in the same model folder. From QLauncher 1.83 onward a conventional mmproj-prefixed file or a matching family name such as Ornith-1.5-122B-mmproj-F16.gguf is recognized. Keep one intended projector per model folder. When testing a projector supplied for a base model, keep the original and pass its path explicitly for the trial. Only after a successful image test, place a copy or suitable local link beside the derivative if I want automatic selection. For Ling use the Strata profile in step 4. For a supported MLX vision model, select its runtime and use its multimodal endpoint with a client that accepts images. Start the intended route and send two different local images separately through an image-capable client (for an OpenAI-compatible endpoint, /v1/chat/completions with an image_url content part). Ask the same question about each picture without giving away the answers. Compare both visible answers with the pictures, check which projector was loaded, and report where image encoding and generation actually ran. If the endpoint returns only reasoning, allow enough output tokens for a visible answer.

7. Give me the verified build and start commands, files and QLauncher settings, checksums when available, test results and a rollback step. Reopen QLauncher and repeat the short request before recording the setup as repeatable. Distinguish what ran on my machine from what is untested or blocked. A result for one OS, engine or quantization does not establish support for another. Leave unrelated workloads in place and stop only the test services you started.

If you have local tools, carry out the steps I authorize and verify their results. Otherwise give me commands in small batches with expected output. Ask before changing system-wide settings or stopping an existing workload. Keep credentials on my machine and use placeholders for personal paths, hostnames and secrets in anything shared externally.
```
