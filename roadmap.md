# VXLG (Voxel Cross-Platform Layered Graph) — Engineering Roadmap

**Status:** Pre-Phase 0 (Architecture & ABI Locked)  
**Primary Stack:** C++20 (`vxlg_core`) · Vulkan 1.3 · Java 21 Panama FFM · OpenGL External Memory Interop  
**License:** GNU General Public License v3.0 (`GPL-3.0`)

---

## Guiding Execution Principles

1. **Gate-Driven Progression:** No phase begins until the previous phase passes every quantitative Go/No-Go exit gate.
2. **Correctness Before Multi-Backend Scale:** Prove external-memory GL/Vulkan interop, depth reconciliation, and frame pacing on a single loader and Minecraft version before adding DX12, Metal, or multi-loader abstractions.
3. **Strict Air-Gap Discipline:** `vxlg_core` must never include OpenGL headers, JNI headers, or Minecraft/loader concepts. All cross-boundary communication flows strictly through `vxlg_abi.h`.

---

## Phase 0: Hardware Interop & Depth Compositing Proof-of-Concept

**Objective:** Prove inside a live Minecraft client (1 loader, 1 version: **Fabric or NeoForge 1.21.1**, **Vulkan 1.3 + OpenGL**) that `vxlg_core` can render opaque/cutout terrain into external GPU memory and composite color and depth cleanly into Minecraft's main framebuffer before entities, water, and UI draw.

### Technical Deliverables
* **Repository & Build Scaffolding:**
  * Hybrid CMake (C++20, Vulkan 1.3 SDK, Volk/Vulkan-Hpp) + Gradle (Java 21, Mixin) workspace with automated ABI layout verification (`static_assert` / `_Static_assert` mirrored against Panama `MemoryLayout`).
* **C11/C++20 ABI & SPSC Ring Buffer (`vxlg_abi.h`):**
  * Cache-line-isolated (`64`-byte aligned) `VxlgRingHeader` with Java `VarHandle` acquire/release producer and C++20 `std::atomic_ref` consumer.
  * Worker-thread off-heap scratch arena funnel (`ConcurrentLinkedQueue` -> main thread SPSC drain) with wrap-around sentinel framing (`VXLG_CMD_WRAP_PADDING`) and backpressure FIFO retention (zero dropped uploads).
* **Vulkan 1.3 External Memory & Semaphore Export:**
  * Allocate `VK_FORMAT_R8G8B8A8_UNORM` (color) and `VK_FORMAT_D32_SFLOAT` (depth) with `VK_KHR_external_memory` (`OPAQUE_WIN32` / `OPAQUE_FD`) and query dedicated allocation flags (`vkGetImageMemoryRequirements2`).
  * Export binary/timeline semaphores (`gl_to_vxlg_sem`, `vxlg_to_gl_sem`) via `VK_KHR_external_semaphore`.
  * Enable `VK_EXT_depth_clip_control` (`negativeOneToOne = VK_TRUE`) and negative viewport height so Vulkan NDC matches OpenGL's `[-1, 1]` Y-up clip space identically.
* **Java/LWJGL Interop & Fullscreen Composite Pass:**
  * Import external memory handles via `GL_EXT_memory_object` and semaphores via `GL_EXT_semaphore`.
  * Hook `LevelRenderer.renderLevel()` immediately before `renderChunkLayer(RenderType.solid())`, skipping vanilla `solid()`, `cutoutMipped()`, and `cutout()` draws while leaving `translucent()`, entities, particles, and UI in vanilla OpenGL.
  * Execute a fullscreen triangle composite pass into Minecraft's main `RenderTarget` (`GL_DEPTH_TEST` enabled, `GL_DEPTH_FUNC = GL_ALWAYS`, `GL_DEPTH_MASK = GL_TRUE`) writing `gl_FragDepth`.
* **Explicit Resize Handshake:**
  * Implement `vxlg_resize_targets()` with `generation_id` tracking so window resizes never read stale or freed external memory handles.

### Mandatory Exit Criteria (Go / No-Go Gates)
| Gate | Metric | Pass Threshold (GO) |
| :--- | :--- | :--- |
| **G0.1 — Interop Overhead** | Combined cost of `glSignalSemaphoreEXT` + `vxlg_render_terrain_pass` submit + `glWaitSemaphoreEXT` + fullscreen depth/color composite pass | **$\le 0.35\text{ ms}$** at 1080p; **$\le 0.55\text{ ms}$** at 1440p (measured via `GL_TIME_ELAPSED` + Vulkan timestamps) |
| **G0.2 — Validation & Leak Hygiene** | Vulkan Validation Layers + `KHR_debug` OpenGL error log across 1,000 forced window resizes | **0 validation errors**, **0 leaked OS handles/FDs**, **0 stale generation frames** |
| **G0.3 — Depth & Precision Correctness** | Visual and pixel-diff inspection of entities, chests/banners, water, and stained glass against terrain at $1,000+$ blocks from spawn | **0 Z-fighting artifacts** (camera-relative `float32` + `float64` camera origin) and **100% accurate depth occlusion** |
| **G0.4 — Baseline Throughput** | Terrain pass GPU time vs. Sodium 0.6 on identical 32-chunk camera path | **$\ge 1.3\times$ faster** terrain GPU frame time before compute culling is enabled |
| **G0.5 — Vendor Matrix Verification** | Execution across NVIDIA Proprietary, AMD Adrenalin / Mesa RADV, and Intel Arc/Iris Xe | Documented and verified dedicated-allocation and semaphore behavior on all three vendors |

---

## Phase 1: GPU-Driven Terrain Pipeline & Two-Pass Hi-Z Culling

**Objective:** Replace CPU frustum/occlusion traversal and per-chunk draw submission with a fully GPU-driven bindless pipeline featuring zero-disocclusion two-pass Hierarchical-Z culling.

### Technical Deliverables
* **Bindless Geometry Mega-Buffer:**
  * Persistent GPU storage buffer (`SSBO` / Buffer Device Address) managed by a C++20 buddy sub-allocator inside `vxlg_core` for chunk vertex and index slices, eliminating per-chunk VBO bindings.
  * Dedicated async DMA transfer queue uploads (`VK_QUEUE_TRANSFER_BIT`) with queue-family ownership transfers.
* **Atlas & Lightmap Streaming (`VXLG_CMD_ATLAS_UPDATE`):**
  * Stream animated block/item texture sub-regions and lightmap updates directly into native sampled textures.
* **Two-Pass GPU Compute Occlusion Culling:**
  * **Pass 1:** Compute shader tests all active chunk AABBs against the camera frustum and Frame $N-1$'s Hi-Z depth pyramid, appending visible chunks via GPU atomic counters and drawing them via a single `vkCmdDrawIndexedIndirectCount` call.
  * **Hi-Z Pyramid Generation:** Compute downsampling pass builds Frame $N$'s `R32_SFLOAT` depth mip-chain (`min`/`max` depth reduction) from Pass 1's depth buffer.
  * **Pass 2:** Compute shader re-tests only chunks rejected in Pass 1 against Frame $N$'s updated Hi-Z pyramid and draws newly disoccluded chunks in a second indirect draw—eliminating 1-frame pop-in when turning rapidly.
* **Compact Chunk Vertex Format:**
  * Bit-packed vertex representation (quantized section-local position, face normal/direction, UV coordinates, biome tint index, and block/sky light coordinates) tuned for cache locality and bandwidth reduction.

### Mandatory Exit Criteria (Go / No-Go Gates)
* **G1.1 — Zero Disocclusion Pop-In:** Rapid $180^\circ$ camera snaps and cave-exit transitions show **0 missing chunks** on Frame $N$ (verified via frame-by-frame capture).
* **G1.2 — Draw Call Collapse:** Entire opaque + cutout terrain renders in **$\le 4$ indirect draw calls** total regardless of render distance (tested up to 48 chunks).
* **G1.3 — Performance Gain:** **$\ge 2.0\times$ lower terrain GPU frame time** and **$\ge 50\%$ reduction in main-thread render CPU time** vs. Sodium 0.6 on dense 32-chunk scenes.

---

## Phase 2: Compatibility Hardening, Translucent Terrain & `VXLG // X-RAY` HUD

**Objective:** Expand world rendering coverage to translucent terrain, support custom block/model loader extensions, and ship the built-in diagnostic telemetry HUD.

### Technical Deliverables
* **GPU-Assisted Translucent Terrain Sorting:**
  * Compute/radix-sort visible translucent chunk quads by camera-relative distance and execute order-correct translucent passes without stalling the main JVM thread.
* **Modded Block & Atlas Compatibility:**
  * Support Fabric Rendering API (`FRAPI`) / NeoForge `ModelData` baked quad extraction, custom sprite atlases, and emissive/biome-tinted block layers.
* **`VXLG // X-RAY` Diagnostic Overlay:**
  * Real-time hardware pass profiler (`Hi-Z Cull`, `Terrain MDI`, `GL Composite`, `GL Entities/Mods`) driven by Vulkan timestamp queries and `GL_TIME_ELAPSED`.
  * CPU-side GL state-churn call-site sampler attributing excessive `GlStateManager` / LWJGL calls to specific mods.
  * Live Hi-Z occlusion heatmap debug toggle visualizing Pass-1 visible, Pass-2 disoccluded, and GPU-culled chunks.

### Mandatory Exit Criteria (Go / No-Go Gates)
* **G2.1 — Modpack Stability Suite:** 30-minute automated stress test across a curated 100+ mod benchmark pack (including Create/Flywheel, Botania, Ars Nouveau, and Immersive Portals) with **0 visual corruption regressions** and **0 crashes**.
* **G2.2 — Telemetry Overhead:** `VXLG // X-RAY` HUD adds **$< 0.05\text{ ms}$** frame overhead when active and **$0.00\text{ ms}$** when toggled off.

---

## Phase 3: Multi-Loader & Multi-Version Shim (`Architectury` / Mojmap)

**Objective:** Generalize the Tier 1 Java shim across **Fabric, NeoForge, and Forge** on Minecraft **1.21.x** while keeping `vxlg_core` 100% unchanged.

### Technical Deliverables
* **Common Mojang-Mapped Core (`vxlg-common`):**
  * Consolidate Panama FFM bindings, ring-buffer producer queue, chunk meshing workers, and GL external-memory/semaphore interop into a loader-agnostic module.
* **Thin Loader Entrypoints (`vxlg-fabric`, `vxlg-neoforge`, `vxlg-forge`):**
  * Isolate loader-specific Mixin configs, platform service hooks (client tick, keybindings, resource reload listeners, modded model data extraction), and native library extraction/loading.
* **CI Matrix Build & Automated ABI Verification:**
  * GitHub Actions workflow compiling `vxlg_core` (Windows x64 + Linux x64) and building all three loader JARs on every pull request.

### Mandatory Exit Criteria (Go / No-Go Gates)
* **G3.1 — Binary Identity:** Exact same `vxlg_core.dll` / `libvxlg_core.so` SHA-256 binary runs unmodified across Fabric, NeoForge, and Forge builds.
* **G3.2 — Thin Glue Budget:** Loader-specific entrypoint modules remain **$< 800\text{ LOC}$ per loader**, with $> 90\%$ of Java code shared in `vxlg-common`.

---

## Phase 4: Multi-Backend RHI (`DirectX 12` & `Apple Metal 3`) + `Slang` Shaders

**Objective:** Extend `vxlg_core` behind its handle-based C++20 RHI to support native **DirectX 12** on Windows and **Apple Metal 3** on macOS, unified by **Slang** shader compilation.

### Technical Deliverables
* **Handle-Based C++20 RHI Abstraction:**
  * Formalize generational resource pools (`BufferHandle`, `TextureHandle`, `PipelineHandle`) and RenderGraph barrier synthesis across Vulkan 1.3, DirectX 12, and Metal 3.
* **DirectX 12 Backend (Windows):**
  * `SM 6.6` bindless `ResourceDescriptorHeap`, `ExecuteIndirect` terrain submission, and NT-handle external memory/fence interop (`WGL_NV_DX_interop2` / `EXT_memory_object_win32`).
* **Apple Metal 3 Backend (macOS):**
  * Header-only `metal-cpp` backend utilizing Argument Buffers Tier 2, Indirect Command Buffers (ICBs), and `IOSurface` + `MTLSharedEvent` interop with macOS OpenGL 4.1.
* **Slang Unified Shader Pipeline:**
  * Migrate core terrain, compute culling, and Hi-Z pyramid shaders to **Slang**, compiling to **SPIR-V**, **DXIL**, and **MSL** with disk-cached PSOs (`.vxlg_pso_cache`).

### Mandatory Exit Criteria (Go / No-Go Gates)
* **G4.1 — Cross-API Visual & Frame-Time Parity:** Identical rendered output and within **$\pm 10\%$** GPU frame time between Vulkan 1.3 and DirectX 12 on Windows hardware.
* **G4.2 — macOS Apple Silicon Bring-Up:** Stable rendering and resize handling on M-series macOS hardware via Metal 3 + `IOSurface` interop with **0 validation/API layer errors**.
