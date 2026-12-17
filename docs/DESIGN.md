# VXLG (Voxel Cross-Platform Layered Graph) | Architecture & System Design (v3.0)

**Status:** Pre-Implementation Design Spec (Phase 0 Ready)  
**License Model:** GNU GPL v3.0
**Primary Target:** Minecraft **1.21.1** (NeoForge & Fabric, Java 21)  
**Secondary Target:** Minecraft **1.20.1** (Forge & Fabric, Java 17)  
**Graphics Scope (V1):** Windows & Linux (`Vulkan 1.3` Primary via OpenGL Interop; Vanilla GL Fallback everywhere else)

---

## 1. Executive Thesis & Product Boundaries

### 1.1 Why VXLG Exists
VXLG targets the **1.20.1 and 1.21.1 modded ecosystems**, where OpenGL remains permanent (unlike Minecraft 26.x+, where Mojang migrated to Vulkan). Modpacks on these versions suffer from two orthogonal bottlenecks:
1. **Rendering CPU/State Overhead:** Vanilla `Blaze3D` issues thousands of per-section GL draw calls and state changes across opaque/cutout terrain.
2. **Performance Mod Fragmentation:** Modpack authors must stitch together incompatible or version-skewed optimization mods across loaders.

### 1.2 Core Architectural Choice: Inverted GL↔Vulkan Terrain Offload
VXLG keeps GLFW's OpenGL context as the window, input, and swapchain owner so modded OpenGL calls (`GlStateManager`, LWJGL `GL*`, Create/Flywheel, custom `RenderType`s, entities, block entities, sorted translucency, and particles) execute in exact vanilla order.

Opaque and cutout terrain (`Solid`, `CutoutMipped`, `Cutout`) is offloaded into a **native C++20 Vulkan 1.3 engine (`vxlg_core`)**, rendered via GPU-driven two-pass Hi-Z culling and Multi-Draw Indirect (`MDI`) into Vulkan-allocated color + depth images, and composited back into Minecraft's live OpenGL framebuffer before entities and translucent layers draw.

---

## 2. Licensing & Upstream Reuse Policy (GNU GPL v3.0)

VXLG is licensed under the **GNU General Public License v3.0** (`LICENSE`, 29 June 2007).

### 2.1 Minecraft & Loader Linking Rule
Because Minecraft is proprietary software, pure GPL-3.0 linking against `net.minecraft.*` requires explicit compatibility handling:
* **Recommended:** Maintain **LGPL-3.0-only** boundaries for any loader-linked Java modules (`vxlg-render`, `vxlg-suite`) and/or add a **GPL-3.0 Section 7 Linking Exception** covering original VXLG code linking with Minecraft, Fabric/Forge/NeoForge, LWJGL, and OS Vulkan/OpenGL ICD drivers.
* **Source Distribution Obligation:** Any distributed release (JAR + `vxlg_core` binaries) must publish full corresponding source code, Slang shader sources, build scripts, and retained copyright/license notices.

---

## 3. Modular Product Architecture

VXLG is split into two strictly decoupled layers packaged together (or as separate JARs) so a failure or mod conflict in one subsystem never forces disabling the whole project:

| Package / Module | Runtime Dependency | Responsibilities | Kill Switch |
| :--- | :--- | :--- | :--- |
| **`vxlg-render` + `vxlg_core`** | Native shared library (`vxlg_core.dll` / `libvxlg_core.so`) | Interop probe, chunk buffer capture, JNI staging upload, Vulkan Hi-Z + MDI terrain rendering, GL composite, `X-RAY` GPU profiler. | Runtime/startup toggle falls back to Vanilla GL (`F3+A` rebuild). |
| **`vxlg-display`** | Pure Java + LWJGL/GLFW | Borderless fullscreen mode (Windows/Linux/macOS), monitor & refresh selection ergonomics, optional internal render scaling. | Single config flag. |
| **`vxlg-ui`** | Pure Java (MC GUI) | Modular, searchable Video & Performance Settings screen exposing per-feature flags and `X-RAY` overlay controls. | Falls back to vanilla Video Settings. |
| **`vxlg-tweaks`** | Pure Java (Isolated Mixins) | Clean-room, strictly verified CPU/RAM micro-optimizations (e.g., model/blockstate table dedup, lightmap/sky cache, safe frustum/distance entity skip). | **Every Mixin class** has a boolean gate in `vxlg-mixins.toml` (`IMixinConfigPlugin`). |

---

## 4. Tiered Engine Stack & Loader Strategy (`vxlg-render`)

### 4.1 Three-Tier Air-Gap

| Layer | Technology | Responsibilities | Coupling |
| :--- | :--- | :--- | :--- |
| **Tier 1: Per-Version Loader Shim** | Java 21 (1.21.1 NeoForge/Fabric) or Java 17 (1.20.1 Forge/Fabric) + Mixin | Probes GL interop capabilities, hooks vanilla section compile output, writes vertex/index bytes into native staging slabs, issues GL semaphore waits/signals and fullscreen composite. | **Per-MC-Version** (~1,200–2,000 LOC per version; **no** shared 1.20.1/1.21.1 rendering Mixin module). |
| **Tier 2: Shared-Memory ABI Bus** | **JNI** + Direct `ByteBuffer` + `VarHandle` (acquire/release) + `vxlg_abi.h` | Maps 192-byte SPSC ring header, fixed 128-byte command slots (`VxlgRingSlot`), and persistent **Pinned Staging Slabs**. 4–8 JNI calls/frame (`< 2 µs`). | **Frozen Binary ABI** (C11/C++20). |
| **Tier 3: Native Engine (`vxlg_core`)** | C++20 + Slang (SPIR-V) + Vulkan 1.3 + `OffsetAllocator` | GPU memory management, staging-to-mega-buffer GPU copies, two-pass compute frustum + Hi-Z culling, MDI terrain draw, external memory/semaphore export, trace record/replay. **Zero knowledge of Java, GL, or Minecraft.** | **Zero Coupling** (shared binary across all versions/loaders). |

*Why JNI + Direct `ByteBuffer` instead of Panama FFM:* Java 17 (1.20.1 Forge/Fabric) lacks FFM, and Java 21 treats FFM as a preview API requiring `--enable-preview` on stock launchers. Direct `ByteBuffer` memory addresses mapped from `vxlg_core` work identically across Java 17 and Java 21 with zero preview flags and zero `Arena.ofConfined()` cross-thread `WrongThreadException` bugs.

### 4.2 Mesher Ownership & Dual-Pipeline Readiness Protocol
* **Phase 0b / V1 Mesher Decision:** VXLG **hooks vanilla's compiled section output** rather than writing a custom chunk mesher from scratch:
  * **1.21.1:** Intercepts `SectionRenderDispatcher.RenderSection` compile/upload results (`Solid`, `CutoutMipped`, `Cutout`).
  * **1.20.1:** Intercepts `ChunkRenderDispatcher.RenderChunk` compile/upload results.
  * *Why:* Preserves 100% of modded `BakedModel`, NeoForge/Fabric fluid/block renderers, and custom `RenderType`s automatically.
  * *Trade-off acknowledged:* Chunk-meshing CPU speed stays vanilla in V1; a clean-room parallel worker mesher is a separate Phase 2 module only after GPU-side gains are proven.
* **Custom `RenderType`s & Translucency:** Anything outside `Solid`, `CutoutMipped`, and `Cutout` remains on vanilla's GL path untouched.
* **Zero-Seam Readiness Protocol:**
  1. Each `RenderSection` owns a monotonically increasing `uint32_t section_revision`.
  2. When Java submits a `VXLG_CMD_CHUNK_UPLOAD` (`cmd_seq = S`, `section_revision = R`), Java records `(S, R)` as *pending* on that section.
  3. On each frame, `vxlg_core` returns `last_completed_seq` (all uploads whose GPU staging-to-mega-buffer copy barrier has completed and entered the active GPU draw list).
  4. **Rule:** `LevelRenderer` suppresses vanilla GL draws for a section's opaque/cutout layers **only** when that section's latest uploaded `cmd_seq <= last_completed_seq`. Until then (or if an upload overflows/falls back), vanilla continues rendering the prior GL buffer or empty transition cleanly preventing missing-chunk holes and water-edge seams.

### 4.3 Zero-Stall Staging Slab Pool (Eliminates 3-Copy & Ring Deadlocks)
Instead of copying megabytes of geometry inline through the ring buffer:
1. `vxlg_core` allocates a **Pinned Staging Pool** of `N` fixed slabs (default: `32 × 2 MiB = 64 MiB`, mapped host-visible coherent/write-combined) and exposes each slab to Java as a persistent direct `ByteBuffer`.
2. **Path A (Direct Copy):** Java meshing/upload code claims a free slab via a lock-free Java pool, copies vanilla's compiled vertex/index buffers directly into the slab (`1` CPU copy total, zero intermediate scratch arenas, zero main-thread `memcpy` stall), and pushes a **fixed 128-byte descriptor** (`VxlgRingSlot`) onto the SPSC ring.
3. **Pathological Chunk Overflow Protection:** If a single modded chunk section exceeds `staging_slab_bytes` (e.g., dense modded microblocks `> 2 MiB`), Java **does not block or deadlock the ring** it splits by layer across multiple slabs or flags `section_fallback = true` so that single section stays on vanilla GL.
4. **Fence-Guarded Reclamation:** `vxlg_core` tracks a `uint64_t cmd_seq` per staging copy batch and releases slab ownership back to Java only after the Vulkan copy fence retires (`last_completed_seq` advances).

---

## 5. Graphics Interop, Sync, Precision & VRAM Design

### 5.1 GL-Driven GPU Matching & Startup Probe (Hybrid-GPU Safe)
Hybrid laptops frequently put Minecraft's OpenGL context on one GPU and enumerate the other GPU first in Vulkan. `vxlg_core` **never** picks its own GPU independently:
1. Java creates or activates Minecraft's GL context and queries:
   * `GL_EXT_memory_object`, `GL_EXT_semaphore`
   * OS handle extensions: `GL_EXT_memory_object_win32` + `GL_EXT_semaphore_win32` (Windows) **or** `GL_EXT_memory_object_fd` + `GL_EXT_semaphore_fd` (Linux)
   * `GL_DEVICE_UUID_EXT` (16 bytes) and, on Windows, `GL_DEVICE_LUID_EXT` (8 bytes)
2. Java passes `gl_device_uuid` / `gl_device_luid` into `vxlg_initialize()`.
3. `vxlg_core` enumerates `VkPhysicalDevice` via `VkPhysicalDeviceIDProperties`, selects **only** the physical device whose `deviceUUID` (or `deviceLUID`) matches OpenGL's active device, and verifies `VK_KHR_external_memory_*` + `VK_KHR_external_semaphore_*` support for `D32_SFLOAT` and `RGBA8`/`RGBA16F` optimal tiling images.
4. **Any mismatch or missing extension immediately returns `VXLG_ERR_NO_EXTERNAL_MEMORY`**; `vxlg-render` logs the reason cleanly and disables native rendering for the session (zero crash).

### 5.2 Cross-API Synchronization & OS Handle Ownership Contract
* **Pre-Terrain Handoff (GL -> Vulkan):**
  1. Java ensures Minecraft's active FBO state is prepared, calls `glSignalSemaphoreEXT(gl_to_vxlg_sem, 0, nullptr, 2, [colorTex, depthTex], [GL_NONE, GL_NONE])` (first frame uses `GL_NONE`; subsequent frames transition imported textures back to `GL_LAYOUT_COLOR_ATTACHMENT_EXT` / `GL_LAYOUT_DEPTH_STENCIL_ATTACHMENT_EXT` or `GL_LAYOUT_GENERAL_EXT`).
  2. Java immediately calls **`glFlush()`** before calling `vxlg_render_terrain_pass()` so the GL driver flushes the semaphore signal before Vulkan queues its wait. (The CPU cost of this flush + wait is explicitly measured against Gate G1 in Phase 0a.)
* **Vulkan Execution & Export Handoff (Vulkan -> GL):**
  1. `vxlg_core` waits on `gl_to_vxlg_sem` at `VK_PIPELINE_STAGE_TOP_OF_PIPE_BIT` / `ALL_GRAPHICS_BIT`, drains up to `packet->last_submitted_seq`, runs Pass-1 culling + draw + Hi-Z build + Pass-2 disoccluded culling + draw into the exported `color` (`RGBA8_UNORM`) and `depth` (`D32_SFLOAT`) images.
  2. `vxlg_core` issues a `VkImageMemoryBarrier2` releasing both images from `VK_QUEUE_FAMILY_IGNORED`/graphics to `VK_QUEUE_FAMILY_EXTERNAL` in `VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL` (or `GENERAL` for `glBlitFramebuffer`/compatibility validated per driver in Phase 0a) and signals `vxlg_to_gl_sem`.
  3. Java calls `glWaitSemaphoreEXT(vxlg_to_gl_sem, 0, nullptr, 2, [colorTex, depthTex], [GL_LAYOUT_SHADER_READ_ONLY_EXT, GL_LAYOUT_SHADER_READ_ONLY_EXT])` and executes the composite pass.
* **OS Handle Ownership Rules (Zero Leaks):**
  * **Linux (`OPAQUE_FD`):** Calling `glImportMemoryFdEXT` / `glImportSemaphoreFdEXT` **transfers fd ownership to the OpenGL driver on success**. `vxlg_core` exports a fresh fd via `vkGetMemoryFdKHR` / `vkGetSemaphoreFdKHR`; Java closes the fd **only if** the GL import fails (`glGetError() != GL_NO_ERROR`).
  * **Windows (`OPAQUE_WIN32`):** Calling `glImportMemoryWin32HandleEXT` / `glImportSemaphoreWin32HandleEXT` **does NOT transfer ownership** of the Win32 `HANDLE`. `vxlg_core` tracks every exported NT handle and calls `CloseHandle` after GL import completes or during teardown/resize.

### 5.3 Depth Invariance, Early-Z, and World-Scale Precision
* **World-Scale Precision (Exact at `±29,999,984` Blocks):**
  * Never store world-space `float32` coordinates in AABBs or vertices.
  * `VxlgFramePacket` passes `int32_t camera_block_pos[3]` and `float camera_subblock_pos[3]` (`[0, 1)`). No GPU `float64` is used.
  * Each section stores `ivec3 section_coord` and **section-local float32 AABBs** (`[-1.0, 17.0]` to allow tall blocks/overhangs).
  * Vertex & culling shaders compute camera-relative position in integer-subtracted blocks before float conversion:
    ```slang
    float3 origin_rel = float3(section_coord * 16 - camera_block_pos) - camera_subblock_pos;
    float3 world_rel  = origin_rel + vertex.local_pos;
    ```
* **Clip-Space Parity (`[-1, 1]` vs `[0, 1]`):**
  * If `VK_EXT_depth_clip_control` is supported (available on modern NVIDIA, AMD, and Mesa drivers), enable `negativeOneToOne = VK_TRUE` + negative viewport height.
  * Fallback (zero extension dependency): apply `z_ndc = 0.5 * (z_gl + w_gl)` in the Slang vertex shader.
* **Depth Composite & Z-Fighting Verification:**
  * Writing `gl_FragDepth` in a fullscreen composite shader can interact with vendor Hi-Z / depth compression, and two different shader compilers (GLSL vs. SPIR-V) + matrix paths can disagree by 1–2 ULPs on coplanar decals (block-break overlay, block outline, entity shadows).
  * **Phase 0a Mandatory Test:** Benchmark **Method A** (fullscreen shader writing `FragColor` + `gl_FragDepth` with `GL_DEPTH_FUNC = GL_ALWAYS`) vs. **Method B** (`glBlitNamedFramebuffer` depth copy + color draw without `gl_FragDepth`), AND render vanilla-style `GL_POLYGON_OFFSET_FILL` overlays + entity contact geometry against imported terrain depth at `0`, `1,000`, `1,000,000`, and `29,000,000` blocks to tune exact matrix invariance and bias before Phase 0b.

### 5.4 Terrain Vertex Format & Mega-Buffer Allocation
* **32-Byte Packed Vertex (`VxlgTerrainVertex`):** Byte-for-byte compatible with Minecraft 1.21.1 `DefaultVertexFormat.BLOCK` (`Position float3` 12B + `Color ubyte4` 4B + `UV0 float2` 8B + `UV2 short2` 4B + `Normal byte3 + pad byte1` 4B = **32 bytes**).
* **Shared Sequential Quad Index Buffer:** Terrain quads use deterministic `(0,1,2, 2,3,0)` indexing. When `layer_index_bytes[i] == 0`, `vxlg_core` binds one global shared static quad index buffer saving ~25% VRAM and staging bandwidth. Explicit `uint32_t` index buffers remain supported when `layer_index_bytes[i] > 0`.
* **Allocator:** `OffsetAllocator` (MIT) manages vertex and optional index sub-allocations inside persistent `VMA` device-local `VkBuffer`s (`256 MiB` blocks, expandable), eliminating power-of-2 buddy waste.

### 5.5 Heavy-Modpack Atlas VRAM Strategy
* A `16384 × 16384` `RGBA8` modded atlas uses `1.0 GiB` (~`1.33 GiB` with mipmaps); duplicating it via `ATLAS_UPDATE` risks VRAM exhaustion on 8 GB GPUs.
* **Phase 0 Value Check Gate:** Measure actual atlas dimensions in 3 representative heavy packs.
  * If atlases stay `<= 4096 × 4096` (`<= 86 MiB` with mips): keep `ATLAS_UPDATE` sub-rect mirroring (simplest, zero invasive GL atlas hooks).
  * If target packs hit `8192+`: export the block atlas from `vxlg_core` to GL via `glTexStorageMem2DEXT` (single shared GPU allocation, zero duplication).

---

## 6. Two-Pass GPU-Driven Pipeline (`vxlg_core`)

1. **Upload Drain Pass:** Drain ring slots up to `packet->last_submitted_seq`, record `vkCmdCopyBuffer` from staging slabs into `OffsetAllocator` mega-buffer slots, update GPU `SectionMetaSSBO` (chunk coords, local AABB, per-layer vertex/index offsets & counts), and issue a transfer-to-compute/draw memory barrier.
2. **Hi-Z Pass 1 (Prev-Frame Pyramid):** Compute shader tests all active `SectionMeta` entries against current frustum + Frame $N-1$ Hi-Z depth pyramid -> writes surviving `VkDrawIndexedIndirectCommand` entries to `Pass1IndirectBuf` (atomic count) and rejected section indices to `CulledSectionList`.
3. **Draw Pass 1:** `vkCmdDrawIndexedIndirectCount` executes `Solid` + `CutoutMipped` + `Cutout` pipelines (`Cutout` uses `alpha_cutout_threshold` + `VK_FORMAT` mip-alpha parity).
4. **Hi-Z Build:** Compute downsample (`MAX` depth reduction for standard depth) generates Frame $N$ Hi-Z pyramid from the rendered Pass-1 depth target.
5. **Hi-Z Pass 2 (Zero Disocclusion Pop-In):** Compute shader re-tests *only* `CulledSectionList` against Frame $N$'s fresh Hi-Z pyramid -> emits newly exposed sections into `Pass2IndirectBuf` -> `vkCmdDrawIndexedIndirectCount`.
6. **External Release Barrier:** Transition color + depth attachments to `VK_QUEUE_FAMILY_EXTERNAL` and signal `vxlg_to_gl_sem`.

---

## 7. Native ABI Contract (`vxlg_abi.h`)

All struct sizes and offsets are verified under a 64-bit pointer model (`x86_64` / `arm64`). Variable-length inline geometry and wrap-padding are eliminated.

```c
/* vxlg_abi.h - Strict C11 & C++20 Dual-Compatible ABI Contract (v3.0) */
#ifndef VXLG_ABI_H
#define VXLG_ABI_H

#include <stdint.h>
#include <stddef.h>

#if defined(__cplusplus)
  #define VXLG_ALIGNAS(x) alignas(x)
  #define VXLG_STATIC_ASSERT(cond, msg) static_assert(cond, msg)
  extern "C" {
#else
  #define VXLG_ALIGNAS(x) _Alignas(x)
  #define VXLG_STATIC_ASSERT(cond, msg) _Static_assert(cond, msg)
#endif

VXLG_STATIC_ASSERT(sizeof(void*) == 8, "VXLG requires a 64-bit JVM and native target");

#define VXLG_ABI_VERSION_MAJOR 0u
#define VXLG_ABI_VERSION_MINOR 3u
#define VXLG_ABI_VERSION_PATCH 0u
#define VXLG_MAKE_VERSION(maj, min, patch) (((maj) << 22) | ((min) << 12) | (patch))
#define VXLG_ABI_VERSION VXLG_MAKE_VERSION(VXLG_ABI_VERSION_MAJOR, VXLG_ABI_VERSION_MINOR, VXLG_ABI_VERSION_PATCH)

typedef enum VxlgResult {
    VXLG_OK                       =  0,
    VXLG_ERR_ABI_MISMATCH         = -1,
    VXLG_ERR_INVALID_ARG          = -2,
    VXLG_ERR_BACKEND_UNAVAILABLE  = -3,
    VXLG_ERR_NO_EXTERNAL_MEMORY   = -4,
    VXLG_ERR_UUID_MISMATCH        = -5,
    VXLG_ERR_ALLOCATION_FAILED    = -6,
    VXLG_ERR_GENERATION_MISMATCH  = -7,
    VXLG_ERR_DEVICE_LOST          = -8,
    VXLG_ERR_INTERNAL_FAULT       = -9
} VxlgResult;

typedef enum VxlgBackend {
    VXLG_BACKEND_AUTO   = 0,
    VXLG_BACKEND_VULKAN = 1
} VxlgBackend;

typedef enum VxlgHandleType {
    VXLG_HANDLE_NONE      = 0,
    VXLG_HANDLE_WIN32_NT  = 1, /* Windows NT HANDLE (GL does NOT take ownership) */
    VXLG_HANDLE_OPAQUE_FD = 2  /* POSIX fd (GL takes ownership on successful import) */
} VxlgHandleType;

typedef enum VxlgCmdType {
    VXLG_CMD_CHUNK_UPLOAD = 1,
    VXLG_CMD_CHUNK_UNLOAD = 2,
    VXLG_CMD_ATLAS_UPDATE = 3
} VxlgCmdType;

typedef enum VxlgLogLevel {
    VXLG_LOG_TRACE = 0,
    VXLG_LOG_INFO  = 1,
    VXLG_LOG_WARN  = 2,
    VXLG_LOG_ERROR = 3,
    VXLG_LOG_FATAL = 4
} VxlgLogLevel;

typedef void (*VxlgLogFn)(int32_t level, const char* message, void* user_data);

/* Init configuration passing OpenGL's active GPU UUID/LUID so Vulkan selects the identical adapter. */
typedef struct VxlgInitParams {
    uint32_t  abi_version;
    uint32_t  backend;               /* VxlgBackend */
    uint32_t  width;
    uint32_t  height;
    uint8_t   gl_device_uuid[16];    /* From GL_DEVICE_UUID_EXT */
    uint8_t   gl_device_luid[8];     /* From GL_DEVICE_LUID_EXT (Windows) */
    uint32_t  gl_id_flags;           /* Bit 0: uuid_valid, Bit 1: luid_valid, Bit 2: validation, Bit 3: trace_record */
    uint32_t  ring_slot_count;       /* Power of 2, e.g. 4096 */
    uint32_t  staging_slab_bytes;    /* Fixed slab capacity, e.g. 2 MiB */
    uint32_t  staging_slab_count;    /* Number of pooled slabs, e.g. 32 */
    uint32_t  preferred_handle_type; /* VxlgHandleType */
    uint32_t  _reserved_u32;
    VxlgLogFn log_callback;
    void*     log_user_data;
} VxlgInitParams;

VXLG_STATIC_ASSERT(sizeof(VxlgInitParams) == 80, "VxlgInitParams must be 80 bytes");

/* 32-byte Terrain Vertex - matches Minecraft 1.21.1 DefaultVertexFormat.BLOCK stride & fields. */
typedef struct VxlgTerrainVertex {
    float   pos[3];        /* Section-local [0..16] (overhangs permitted) */
    uint8_t color_rgba[4];
    float   uv0[2];
    int16_t uv2_light[2];
    int8_t  normal_pad[4];
} VxlgTerrainVertex;

VXLG_STATIC_ASSERT(sizeof(VxlgTerrainVertex) == 32, "VxlgTerrainVertex must be 32 bytes");

/* SPSC Descriptor Ring Header (192 bytes, 3 isolated cache lines). */
typedef struct VxlgRingHeader {
    VXLG_ALIGNAS(64) uint32_t abi_version;
    uint32_t header_bytes;
    uint32_t ring_slot_count;      /* Power of 2 */
    uint32_t slot_stride_bytes;    /* 128 bytes */
    uint64_t staging_pool_bytes;
    uint64_t _pad_meta[5];

    VXLG_ALIGNAS(64) uint64_t write_index; /* Producer-owned monotonic slot index */
    uint64_t producer_flags;
    uint64_t _pad_producer[6];

    VXLG_ALIGNAS(64) uint64_t read_index;  /* Consumer-owned monotonic slot index */
    uint64_t last_completed_seq;           /* Highest cmd_seq whose GPU copy + barrier retired */
    uint64_t _pad_consumer[6];
} VxlgRingHeader;

VXLG_STATIC_ASSERT(sizeof(VxlgRingHeader) == 192, "VxlgRingHeader must be 192 bytes");
VXLG_STATIC_ASSERT(offsetof(VxlgRingHeader, write_index) == 64, "write_index cache-line isolated");
VXLG_STATIC_ASSERT(offsetof(VxlgRingHeader, read_index) == 128, "read_index cache-line isolated");

/* Payload variants (112 bytes each). Layer order: 0=Solid, 1=CutoutMipped, 2=Cutout. */
typedef struct VxlgCmdUploadPayload {
    int32_t  section_x;
    int32_t  section_y;
    int32_t  section_z;
    uint32_t section_revision;
    uint32_t staging_slab_id;
    uint32_t staging_offset_bytes;
    uint32_t total_payload_bytes;
    uint32_t vertex_stride_bytes;    /* 32 for VxlgTerrainVertex */
    uint32_t layer_vertex_bytes[3];
    uint32_t layer_index_bytes[3];   /* 0 = use global shared sequential quad index buffer */
    float    local_aabb_min[3];      /* Section-local AABB min */
    float    local_aabb_max[3];      /* Section-local AABB max */
    uint32_t _pad[8];
} VxlgCmdUploadPayload;

typedef struct VxlgCmdUnloadPayload {
    int32_t  section_x;
    int32_t  section_y;
    int32_t  section_z;
    uint32_t min_revision;
    uint32_t _pad[24];
} VxlgCmdUnloadPayload;

typedef struct VxlgCmdAtlasPayload {
    uint32_t atlas_id;               /* 0 = Block Atlas, 1 = Lightmap */
    uint32_t mip_level;
    uint32_t x_offset;
    uint32_t y_offset;
    uint32_t width;
    uint32_t height;
    uint32_t pixel_format;           /* 0 = RGBA8_UNORM, 1 = RGBA16F */
    uint32_t staging_slab_id;
    uint32_t staging_offset_bytes;
    uint32_t data_byte_length;
    uint32_t _pad[18];
} VxlgCmdAtlasPayload;

VXLG_STATIC_ASSERT(sizeof(VxlgCmdUploadPayload) == 112, "Upload payload must be 112 bytes");
VXLG_STATIC_ASSERT(sizeof(VxlgCmdUnloadPayload) == 112, "Unload payload must be 112 bytes");
VXLG_STATIC_ASSERT(sizeof(VxlgCmdAtlasPayload)  == 112, "Atlas payload must be 112 bytes");

/* Fixed-size 128-byte Ring Slot (zero wrapping, zero boundary split). */
typedef struct VxlgRingSlot {
    uint16_t cmd_type;               /* VxlgCmdType */
    uint16_t flags;
    uint32_t layer_mask;
    uint64_t cmd_seq;
    union {
        VxlgCmdUploadPayload upload;
        VxlgCmdUnloadPayload unload;
        VxlgCmdAtlasPayload  atlas;
        uint8_t              raw[112];
    } payload;
} VxlgRingSlot;

VXLG_STATIC_ASSERT(sizeof(VxlgRingSlot) == 128, "VxlgRingSlot must be 128 bytes");

typedef struct VxlgSharedHandles {
    uint64_t generation_id;
    uint64_t color_mem_handle;
    uint64_t color_mem_bytes;
    uint64_t depth_mem_handle;
    uint64_t depth_mem_bytes;
    uint64_t gl_to_vxlg_sem_handle;
    uint64_t vxlg_to_gl_sem_handle;
    uint32_t handle_type;            /* VxlgHandleType */
    uint32_t flags;                  /* Bit 0: Dedicated allocation required */
} VxlgSharedHandles;

VXLG_STATIC_ASSERT(sizeof(VxlgSharedHandles) == 64, "VxlgSharedHandles must be 64 bytes");

typedef struct VxlgCapabilities {
    uint32_t abi_version;
    uint32_t active_backend;
    uint32_t selected_handle_type;
    uint32_t capability_flags;       /* Bit 0: depth_clip_control, Bit 1: calibrated_timestamps */
    uint8_t  device_uuid[16];
    uint8_t  device_luid[8];
    uint32_t luid_valid;
    uint32_t max_staging_slabs;
    uint32_t staging_slab_bytes;
    uint32_t max_atlas_dim;
    uint32_t vendor_id;
    uint32_t device_id;
} VxlgCapabilities;

VXLG_STATIC_ASSERT(sizeof(VxlgCapabilities) == 64, "VxlgCapabilities must be 64 bytes");

typedef struct VxlgTelemetry {
    uint64_t frame_index;
    uint64_t last_completed_seq;
    uint64_t gpu_hiz_cull_ns;
    uint64_t gpu_terrain_draw_ns;
    uint64_t gpu_hiz_build_ns;
    uint32_t chunks_submitted;
    uint32_t chunks_drawn_pass1;
    uint32_t chunks_drawn_pass2;
    uint32_t chunks_culled;
    uint32_t vram_mega_used_kib;
    uint32_t vram_mega_capacity_kib;
} VxlgTelemetry;

VXLG_STATIC_ASSERT(sizeof(VxlgTelemetry) == 64, "VxlgTelemetry must be 64 bytes");

/* 256-byte Per-Frame Packet with integer+fraction camera origin & versioned shading params. */
typedef struct VxlgFramePacket {
    float    view_proj_matrix[16];      /* 0..63    Camera-relative VP */
    float    prev_view_proj_matrix[16]; /* 64..127  Camera-relative previous VP */
    int32_t  camera_block_pos[3];       /* 128..139 Exact integer block origin */
    uint32_t viewport_width;            /* 140..143 */
    float    camera_subblock_pos[3];    /* 144..155 [0,1) sub-block fraction */
    uint32_t viewport_height;           /* 156..159 */
    uint64_t frame_index;               /* 160..167 */
    uint64_t target_generation_id;      /* 168..175 */
    uint64_t last_submitted_seq;        /* 176..183 */
    uint32_t layer_mask;                /* 184..187 */
    uint32_t flags;                     /* 188..191 Bit 0: Hi-Z On, Bit 1: X-Ray Heatmap */
    /* Shading Parameter Block (192..255) */
    float    fog_color_rgba[4];         /* 192..207 */
    float    fog_start;                 /* 208..211 */
    float    fog_end;                   /* 212..215 */
    uint32_t fog_shape;                 /* 216..219 0=Sphere, 1=Cylinder */
    uint32_t render_distance_chunks;    /* 220..223 */
    float    ambient_brightness;        /* 224..227 */
    float    darkness_factor;           /* 228..231 */
    uint32_t game_time_ticks;           /* 232..235 */
    float    alpha_cutout_threshold;    /* 236..239 */
    uint32_t _pad_shading[4];           /* 240..255 */
} VxlgFramePacket;

VXLG_STATIC_ASSERT(sizeof(VxlgFramePacket) == 256, "VxlgFramePacket must be 256 bytes");

/* Lifecycle & Thread-Safety Contract:
 * All functions below MUST be called exclusively from the render thread owning the GL context,
 * except reading producer/consumer ring cursors and writing free staging slabs.
 */
int32_t vxlg_initialize(const VxlgInitParams* params, VxlgCapabilities* out_caps);
void*   vxlg_get_ring_base(uint64_t* out_ring_bytes);
void*   vxlg_get_staging_slab_ptr(uint32_t slab_id, uint32_t* out_slab_bytes);
int32_t vxlg_get_shared_handles(VxlgSharedHandles* out_handles);
int32_t vxlg_resize_targets(uint32_t new_width, uint32_t new_height, VxlgSharedHandles* out_handles);
int32_t vxlg_render_terrain_pass(const VxlgFramePacket* packet, VxlgTelemetry* out_telemetry);
void    vxlg_shutdown(void);

#if defined(__cplusplus)
}
#endif
#endif /* VXLG_ABI_H */
```

---

## 8. Diagnostics, Reliability, and AI-Workflow Safeguards

1. **Deterministic Record / Replay Trace Harness:** Passing `gl_id_flags |= (1 << 3)` records binary `VxlgRingSlot` + staging payloads + `VxlgFramePacket` streams to disk. Any GPU hang, Hi-Z culling bug, or vendor-specific validation warning reported by a user can be replayed offline in the standalone C++ harness without launching Minecraft or needing the user's modpack.
2. **Native Crash Handler & Safe Disable:** Installs a lightweight SEH/signal handler (`SIGSEGV`/`SIGABRT`/Win32 unhandled exception filter) writing a native backtrace to `logs/vxlg_crash.log` alongside a marker file (`config/vxlg_safe_mode.flag`). If `vxlg_core` crashes on startup or returns `VXLG_ERR_DEVICE_LOST` mid-session, `vxlg-render` immediately shuts down the native context, triggers a vanilla section rebuild (`levelRenderer.allChanged()`), and continues the game in Vanilla GL without losing the player's world.
3. **Calibrated `VXLG // X-RAY` Telemetry:** Combines Vulkan timestamp queries (`gpu_hiz_cull_ns`, `gpu_terrain_draw_ns`, `gpu_hiz_build_ns`) with `GL_TIME_ELAPSED` (converted to common nanoseconds via `VK_EXT_calibrated_timestamps` where supported, flagged as relative-delta otherwise) and throttled `GlStateManager` call-site sampling.

---

## 9. Phased Execution Plan & Mandatory Exit Gates

Every phase has an explicit **Kill / Go-No-Go Gate** before advancing.

| Phase | Deliverable | Mandatory Go / No-Go Exit Criteria |
| :--- | :--- | :--- |
| **Phase 0a: Standalone Interop Harness** | Minimal C++ GLFW + GL 3.2 + Vulkan 1.3 test app (**zero Minecraft code**). Tests Windows & Linux NVIDIA, AMD, and Intel GPUs. | **G1:** CPU+GPU interop + composite overhead `<= 0.35 ms` (1080p) / `<= 0.55 ms` (1440p).<br>**G2:** `0` Vulkan/GL validation errors and `0` leaked OS handles (`fd`/Win32 `HANDLE`) across 1,000 window resizes.<br>**G3:** `gl_FragDepth` vs `glBlitNamedFramebuffer` early-Z impact measured; `0` Z-fighting on decal/polygon-offset tests at `0`, `1k`, `1M`, and `29M` blocks.<br>**G4:** Hybrid-GPU laptop correctly matches GL's active adapter via UUID/LUID. |
| **Phase 0-Val: Heavy-Modpack Profiling Gate** | 2-hour Spark + GPU frame capture on 3 target 1.20.1/1.21.1 packs (e.g., All the Mods–class, Create-heavy, Better MC–class) comparing Vanilla vs. Sodium/Embeddium. | Confirm opaque terrain GPU time is a meaningful slice of frame time (`>= 20%` or clear CPU draw-loop bottleneck) and record peak block atlas sizes (`<= 4k` vs `>= 8k`). **If terrain is `< 10%` of frame time across all packs, pivot effort to `vxlg-suite` Java/entity/BE optimization instead of `vxlg_core`.** |
| **Phase 0b: In-Game Vertical Slice (1.21.1 NeoForge)** | JNI + `ByteBuffer` transport, `SectionRenderDispatcher` interception, fallback off-switch, and static quad terrain rendering in live Minecraft. | Clean chunk rendering parity, working `VK_ERROR_DEVICE_LOST` live fallback to Vanilla GL, and working Record/Replay trace export. |
| **Phase 1: Full Hi-Z + MDI Engine (`vxlg_core`)** | `OffsetAllocator` mega-buffers, Staging Slab Pool, two-pass Hi-Z compute culling, Slang SPIR-V shaders, and `X-RAY` HUD. | **End-to-end frame time and 1% low** beats Vanilla GL dramatically and matches or beats current NeoForge Sodium on 32-chunk fly-throughs *and* target heavy modpacks, with zero disocclusion pop-in or water-edge seams. |
| **Phase 2: `vxlg-suite` & 1.21.1 Fabric + 1.20.1 Shim** | Decoupled `vxlg-display` (borderless/scaling), `vxlg-ui` (searchable modular settings), clean-room `vxlg-tweaks` (with per-mixin kill switches), plus 1.21.1 Fabric & 1.20.1 Forge/Fabric shims. | Full parity across target loaders with zero modpack regressions across Create, Botania, and Distant Horizons compatibility tests. |
