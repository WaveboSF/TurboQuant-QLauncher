# Changelog

## 1.98

- **Muse Glimmer 1.5 with DFlash2.** If a tensor override or lazy loading prevents a reliable memory estimate, QLauncher names the conflicting options. Clear them for Muse and retry. The memory check stays enabled.
- **Model checks.** Start a text model, wait for **Ready**, then choose **More → Model checks** or press **Ctrl+Shift+D**. Test replies, streaming, the current thinking setting and tool-call formatting with local prompts. The check never executes a tool.
- **Context and reply limits.** Compare model capacity, configured and loaded context, reply limits and the thinking budget separately. Unknown limits stay marked as unknown.

**Windows x64 verified.** The MSI upgrade from 1.97 to 1.98 preserved the existing profile. QLauncher started from the desktop shortcut, loaded a model automatically, returned the correct answer to a test prompt and shut down cleanly. The portable ZIP passed package checks.

## 1.96

- **Thinking controls.** QLauncher checks the model's chat template and the selected llama.cpp server. If the server lacks budget support, it skips **1536** and remembers your choice for compatible builds.
- **Live defaults.** After startup, compare the model preset and your settings with the sampling values the server reports. Client requests can still override those defaults.
- **More model presets.** The catalog now covers 73 entries, including additional Qwen4, Muse Glimmer 1.5 and NemoChonk variants.

[Thinking controls](docs/SERVER_SETUP.md#thinking-controls) · [Sampling defaults](docs/SERVER_SETUP.md#sampling-defaults)

## 1.95

- **GPU memory estimates when switching models.** With llama.cpp on NVIDIA GPUs, QLauncher now accounts for the VRAM the running model would release on each card. This also applies when moving from one GPU to **Comb.GPU**.
- **Current and projected memory.** The active row shows free VRAM now. Other rows show **after switch** when QLauncher can estimate how much memory will become available. Hover over the meter for the breakdown.
- **Fallback for missing or stale readings.** QLauncher uses the current free VRAM when it cannot read the model process reliably. Starting a model still runs the server's memory check where supported.

[Reading the memory meter](docs/SERVER_SETUP.md#check-memory-on-two-rtx-cards)

## 1.94

- **NemoChonk on Strata.** Select a dedicated profile for a Nano 95B native pack or a supported GSQ-RCO GGUF. With the matching vision encoder, you can send images to the same chat as text. The model list keeps draft and vision files with the main model.
- **Abyss on Linux.** Choose **Runtimes → Abyss** to run a prepared GLM-5.4 model from SSD on one NVIDIA GPU. This text-only route needs a separate runtime and an offline index. Start with **Ctx Auto** (2,048 tokens).
- **Setup checks.** QLauncher checks the selected model, tokenizer, profile and companion files before starting. **More → First steps** and its copyable setup prompt cover both new routes.

[NemoChonk setup](docs/SERVER_SETUP.md#nemochonk-on-strata) · [Abyss setup](docs/SERVER_SETUP.md#glm-54-with-abyss)

## 1.93

- **Muse Glimmer 1.5 on Strata.** Choose a Strata Control profile to run a compatible Muse GGUF on one NVIDIA GPU or on Apple Silicon. QLauncher checks the model, tokenizer and companion files before starting.
- **DFlash2 and Vision.** Add a matching draft to the profile for speculative decoding. With a vision projector, send images to the same chat endpoint you use for text.

[Set up Muse Glimmer on Strata](docs/SERVER_SETUP.md#muse-glimmer-with-strata)

## 1.92

- **Qwen4 on NVIDIA.** QLauncher now reads the draft model location from Q4S packs. Keep the matching MTP file in place. You no longer need to make an extra copy or link called `experts.bin` for Q4S.
- **Qwen4 on Apple Silicon.** Strata Control and the Metal engine can have different version numbers. QLauncher checks the engine named by the standard profile against the installed component manifest. An explicitly selected profile still takes priority.

[Qwen4 setup](docs/SERVER_SETUP.md#qwen4-35b-a3b-in-strata)

## 1.91

- **Choose how much a model thinks.** For llama.cpp text models, click **Thinking** to cycle through **Full → 1536 → Off**. QLauncher remembers your choice for each model file. Servers without token budget support skip the middle setting.
- **See what the runtime is using.** Named levels such as **Low** keep their labels. When Strata reports a token limit, you can distinguish the current budget from the setting for the next start.

[How to use the thinking controls](docs/SERVER_SETUP.md#thinking-controls)

## 1.90

- **Resume long chats after a restart.** When your chat client resends the conversation, the primary llama.cpp server can reuse prompt data saved on disk. The optional SSD cache starts with a 12 GiB limit per profile. It is off by default because cache files can contain readable chat text.
- **Check both GPUs before loading Muse Glimmer.** With two RTX cards, hover over the **Comb.GPU** meter to see the estimate, free memory and 1 GiB reserve for each card. **Check GPU split** means one card may run short even when the total looks sufficient.

In one Linux restart test with CHiPS Q6 at 512,000 tokens, the server reused 510,969 tokens and processed 23 new ones. The first follow-up took 13.63 seconds from opening QLauncher to receiving the answer, including 4.43 seconds after the server was ready. Timings depend on the model, hardware and conversation.

## 1.89

- **Context and memory.** For supported GGUF files, the model card estimates the KV cache at the selected context size and precision. It also shows the image projector and compatible DFlash head when enabled.
- **Apple Silicon.** The start check combines Metal and host allocations against the estimated available unified memory.
- **NVIDIA GPUs.** The start check compares each GPU with its own budget, including layer splits. If free memory drops while a smaller context is being checked, QLauncher can repeat the search once.
- **Muse Glimmer DFlash2.** A fixed-context GPU launch now requires a working memory estimate. If the check is unavailable, check the selected server, its `llama-fit-params` utility and the matching draft file, or turn off DFlash2.

## 1.88

- **CHiPS Q4 and Q6.** Select either Muse Glimmer 1.5 CHiPS Abliterated GGUF and switch on DFlash2. Both models use a single shared pair of companion files. QLauncher checks the projector and draft before starting Text or Vision.
- **Model settings.** The CHiPS preset uses temperature 1.0, top-p 0.95, top-k 64 and min-p 0. Client requests can override these defaults. The original INT4 model keeps its own draft and projector.
- **Portable server paths.** When a server lives inside an instance folder, QLauncher can keep the path relative as you move that folder. External server paths remain absolute.

## 1.87

- **Model-specific sampling defaults.** QLauncher now passes supported presets to llama.cpp when it starts a Text or Vision server. For example, Muse Glimmer 1.5 starts with temperature 1.0, top-p 0.95 and top-k 64. If a chat client sends temperature 0.6, that request uses 0.6.
- **Muse Glimmer 1.5.** Select the main INT4 GGUF and QLauncher checks for the matching projector and optional DFlash2 draft. Choose Low for short replies or increase the reasoning effort for harder tasks. Your Muse choices are saved separately.
- **Linux Maya support.** The Runtimes menu shows the engine version for the selected model. QLauncher checks the required model parts before launch and reports startup failures.
- **Model list improvements.** Cards fit the window more closely. Partially visible rows hint that the list can scroll, and switching models keeps your place.

## 1.86

- **Change context while a model is running.** Select **Ctx**, enter a value and press Enter. QLauncher shows the proposed context before restarting the same model on the same device and port. Cancel to keep your session.
- **See what will unload.** Click a disabled toolbar button to see which model would stop. **No** is the default. When text and Vision run together, the text model can be unloaded while Vision stays active.
- **Switch Autoload at any time.** A green label shows that Autoload is on. The status line names the model that will load at startup.
- **Scan GGUF folders faster.** QLauncher now buffers reads of model headers instead of reading many small fields individually.

Model loading and inference were tested on Linux and macOS, including a live context change with oMLX on Apple Silicon. On Windows 11 the MSI upgrade, installed files, shortcuts and executable version were verified. Windows inference remains untested.

## 1.85

- **Apple Silicon update (build 1.85.2)** fixes a startup issue with Qwen4 Ultra. With one matching standard Metal profile, QLauncher can now select the Apple GPU even if the previous session used the CPU. Manual Qwen4 profiles take priority.
- **Flash-Next / Strata** lists models with matching profiles first and brings your saved selection into view. SC117 cards show the model family even when the file name omits it.
- **Setup → Runtime** keeps separate Qwen4 profiles for native Strata tiers and prepared GGUF shards. You can switch between Ultra and GSQ-RCO without replacing either profile.
- **More → First steps** explains the model files, PLE table, tokenizer and optional multi-token prediction (MTP). Apple Silicon uses the Metal conversion for Strata tiers. The current GSQ-RCO engine supports NVIDIA and AMD.

**Tested on Linux and macOS only.** Windows packages were built without a Windows runtime test. The standard Qwen4 q4-lite route uses one GPU. Separate two-GPU experiments are preliminary.

## 1.84

- Drag the small centered grip or the **Server Log** header up to see more log output, or down to see more models. QLauncher remembers the split on the next launch.
- **More → First steps** walks through a first model, NVIDIA RTX and Apple Silicon in three diagrams. Copy the setup prompt for help with your hardware and model format. The zoom buttons use the same artwork as the main window as soon as the guide opens.
- **Benchmark** and **Benchmark All** change their label colour during a run and return to the theme colour when it finishes.
- For GGUF vision models, the launcher recognizes matching family-named projector files as well as conventional `mmproj` names. The setup guide explains how to check the pairing with two images.

Installer versions for this release are 1.84-7 (Debian) and 1.84.6 (Windows MSI).

## 1.82

- Ctx sets the context of oMLX models (oMLX's per-model `max_context_window`, set through its admin API before loading). oMLX has its own Ctx value; Auto leaves oMLX's setting untouched; a model oMLX already has loaded is not changed.
- The Server Log names the previous and the new value and that oMLX keeps it after QLauncher stops, also for its other clients. Above the model's native context the value is written only where oMLX applies YaRN (Qwen3.5, Qwen4) or the model declares its own YaRN.
- QLauncher notes now also appear in the Server Log of runtimes whose log comes from their own log file (oMLX, Osaurus).
- Installer revisions: Linux DEB 1.82-1, Windows MSI 1.82.0.

## 1.81

- Ctx can be changed in the Runtimes view for tqLLM, SGLang and vLLM and is saved, even when Strata was the last engine; before, it had to be changed under llama.cpp.
- SGLang and vLLM receive Ctx (`--context-length` / `--max-model-len`), limited to what the engine accepts for the model including RoPE scaling; a configured container keeps its own setting (noted in the Server Log).
- oMLX and Osaurus keep the context in their own model settings; Ctx is greyed out for them.
- Installer revisions: Linux DEB 1.81-1, Windows MSI 1.81.0.

## 1.80

- First steps explains where QLauncher finds each runtime of the Runtimes menu (install locations, environment variables, ports, API keys, model folders) and links the official projects; the assistant prompt points to it.
- oMLX: with TLS enabled (oMLX 0.8.6+) or a wildcard host, QLauncher uses oMLX's local HTTP port. Loading a model while oMLX is still unloading it waits instead of failing.
- tqLLM: Hugging Face Qwen4 MoE folders are offered as model cards.
- vLLM: a Python installation is started through `vllm serve`.
- Installer revisions: Linux DEB 1.80-1, Windows MSI 1.80.0.

## 1.79

- Added a **Runtimes ▾** menu below TurboQuant for oMLX and Osaurus (Apple Silicon), tqLLM, SGLang and vLLM (Linux and Windows). Entries that do not apply to the current computer are greyed out. Runtime models appear as cards with Start, Browser and Stop and use the selected GPU.
- Stop unloads the model and ends a runtime server QLauncher started; a server that was already running is only unloaded.
- Tested live: oMLX on Apple Silicon and tqLLM on Linux. SGLang, vLLM and Osaurus have not yet been tested with a live server.
- Runtime server output appears in the Server Log with API keys and passwords masked.
- A line below the model heading names model folders the selected engine cannot load and the reason. **More → Other installed models** was removed.
- macOS: own menu bar instead of the toolkit's default, no briefly visible empty window at start, and actions respond immediately after a menu has been used.
- The main window can shrink to 640×420 with a compact layout.
- Advanced the installer revisions: Linux DEB 1.79-1, Windows MSI 1.79.0.

## 1.70

- Corrected Apple Silicon Braille bars to scale against physical unified memory and to distinguish estimated model memory from a running engine’s resident memory. Resident memory is not exact GPU-only usage.
- Added a native macOS setup and an optional Linux per-user setup; existing settings are preserved. Updated the Windows MSI and Linux DEB installer revisions.

- Added **More → First steps** with an offline backend checklist and a copyable assistant prompt. The guide explains platform support, model formats, Strata Control and Metal engines, required profiles, local privacy and end-to-end testing.
- Show verified version information for the selected engine in the main window; ambiguous metadata is left unverified.
- Added persistent font zoom controls and keyboard shortcuts across launcher windows.
- Advanced the Windows and Linux installer revisions so the final release can update earlier v1.70 test installations while preserving existing settings.

## 1.68

- Added a server setup guide and reusable prompt for selecting, building and verifying a compatible inference server.
- Added a native Apple Silicon app with Metal device detection, separately configured llama.cpp and Strata support, and a local oMLX model pool.
- Added separate native WebKit quick-chat windows on macOS. The Browser action opens the selected oMLX model when available.
- Added Ling-3.2-Air SQ-96 `.strata` discovery and a configured Ling profile. The current Ling engine uses one GPU per request.
- Corrected available-memory bars for idle runtime-managed models and hid bars for unavailable routes.
- Added Qwen4 GGUF selection for compatible llama.cpp builds and excluded MTP sidecars from the model list.
- Open local chat in a separate window with supported default desktop browsers. macOS packages are ad-hoc signed and not notarized.

## 1.60

- **See the thinking budget while a request runs.** The status row shows **Think max** alongside Temp, Top-p and Top-k. On Strata, a reported per-request token limit takes priority. Auto lets the runtime choose. A change to **Next reasoning** applies to the next launch.
- **See which sampling defaults apply.** The offline catalog follows the selected reasoning mode. Hover over the row to see model and family guidance. GLM-4.5-Air-Derestricted and Ripple show **Runtime defaults** with an explanation. The row adapts to the available width.
- **Set generation defaults per model.** Setup offers maximum output tokens and sampling temperature for Strata and QLauncher quick chat. Clients can supply their own request values. You can also select **Auto** again after choosing a Strata reasoning level.

- Added **Switch and start**, **Update path and start** and **Open Runtime Setup** to the model compatibility notice. The action depends on the installed engines and the selected model.
- Strata and Xolotl can repair supported profiles after a model folder moves. QLauncher checks the selected model, its required files and the profile before applying a confirmed change. Ambiguous matches lead to Runtime Setup. The profile keeps its context size, engine and tokenizer. DeepSeek packs tied to their source folder are outside this repair.
- Added recognition of the `glm5-next` and `minimax-m3` architecture identifiers when checking backend compatibility.
- Added local-only and LAN access in **Setup → Connection**. The English labels show the listen address. At **Ready**, **Copy API URL** uses the selected client-facing address and the running text port. If the chosen LAN address is unavailable, QLauncher asks for another.
- Adjusted the offline handbook, suggestions and review-prompt editor to match the surrounding Setup text at each zoom level.

## 1.56

- **Installer refresh (Linux 1.56-6, Windows r8).** The **Port** button shows the port in use. QLauncher checks the proposed port before asking to restart the same text model on the same device. A busy port or a cancelled change leaves the model running. A separate Vision server keeps serving during the switch.
- At **Ready**, **Copy API URL** copies the new base URL including `/v1`. QLauncher saves the new port after a successful restart. If startup fails, it offers to restart on the previous port.
- Flash-Next / Strata now offers **Comb.GPU** for compatible profiles on multiple NVIDIA GPUs. Select the group on the model card to let Strata choose the layer split at startup.
- Supported Strata profiles expose **Off**, **Low**, **Medium** and **High** reasoning levels before launch. **Auto** indicates the profile has no explicit level. With a running server, **Next reasoning** saves the level for the next launch. Chat clients can supply their own level per request.
- Fixed a profile-selection error that could prevent a second Strata profile from starting after an edit to its reasoning level.
- Double-clicking a text model from the Vision view starts the clicked text model on the selected device. The explicit Vision start still loads the configured Vision model.
- Memory bars expand with the model cards and use eight fill steps per cell. The launcher reuses cards and button artwork while resizing. Five-second hover hints now cover the main-window buttons.
- **Start** lights up after selection. Pressing **Start** or double-clicking a device row shows a blue **Loading…** animation. **Ready** turns green when the server can accept requests. **Browser** is bright blue when available, green while a launcher-opened chat tab is connected, and blue again when the last such tab closes.
- Windows now ships as an MSI with one application executable. Choose the program folder and follow the native progress bar during installation and updates. Existing settings are preserved, including when the program moves to another drive.
- Linux now ships as an amd64 DEB with an application menu entry, a desktop shortcut on first launch and installation progress through the package manager.

## 1.55

- The redesigned main window groups engine selection, launch controls and display options. Model cards have more space, and the colors distinguish selected, available and unavailable controls. An engine hint appears after a five-second hover.
- Select a model or device with one click to see available memory. Double-click or use **Start** to load it. Loading has a moving blue indicator. **Ready** turns green when the server answers.
- **Setup** opens in its own movable, resizable window. It groups models, runtimes and connection settings, finds nested server builds on the first folder selection, and includes searchable **Help** with per-model suggestions.
- Upstream llama.cpp and TurboQuant forks have separate engine buttons and build lists. The TurboQuant view groups KV-cache, Layer-Adaptive and benchmark controls.
- **Browser** can open a local quick chat for a ready text server that provides a chat API without a web page. Supported CUDA build and context checks also account for prediction memory and an attached projector.

## 1.54

- Added support for compatible Inkling profiles through separately installed [Xolotl](https://github.com/Indras-Mirror/Xolotl); tested on Linux, with Windows support not yet verified.
- Highlight server builds with recognized support for the selected model and simplify server selection in Paths.
- Match No Thinking and DFlash2 controls to the launcher buttons, and organize credits and licenses in a readable, movable window.

Thanks to [Indras-Mirror and the Xolotl contributors](https://github.com/Indras-Mirror/Xolotl) for their work.

## 1.53

- Optional DFlash2 acceleration for compatible Ripple models, with a Q4 draft and per-device context estimation.
- Clearer running, stop, unload, browser and autoload controls; DFlash2 matches the other checkbox controls.
- Windows can open Microsoft's official Visual C++ runtime download when needed.
- Updated credits and third-party license notices in both release packages.

The bundled DFlash2 estimator is for Linux with the matching llama.cpp b12503 build. Windows DFlash2 requires a separately supplied matching helper and has not yet been tested.

## 1.44

- Native Linux and Windows packages, with separate llama.cpp / TurboQuant and Flash-Next / Strata backends.
- Comb.GPU model loading on compatible NVIDIA GPUs, editable context and a browser button.

See [Releases](https://github.com/WaveboSF/TurboQuant-QLauncher/releases) for downloads and detailed release notes. Changes to the historical Python version remain in the [legacy changelog](legacy/CHANGELOG.md).
