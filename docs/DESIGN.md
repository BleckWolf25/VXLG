# VXLG (Voxel Cross-Platform Layered Graph) — System & Rendering Architecture Design Plan (v2.0)

**Project:** VXLG — Next-Generation Multi-Backend Minecraft Rendering Engine  
**Target Runtimes:** Vulkan 1.3 (Windows/Linux Primary), DirectX 12 (Windows), Apple Metal 3 (macOS Future)  
**Target Platforms:** Java 21+ | Minecraft 1.21.x | Fabric, NeoForge, and Forge  
**Core Language:** C++20 (Native Rendering Engine) + Java 21 Panama FFM (Loader Shim)

---

## 1. Problem Statement & Core Thesis

Vanilla Minecraft renders its world through **Blaze3D**, a state-heavy wrapper over legacy OpenGL. Even with existing optimization mods (such as Sodium or Embeddium), three structural bottlenecks remain:

1. **CPU-Bound Scene Traversal & Submission:** While block meshing happens on worker threads, the main render thread still performs frustum/graph traversal, draw sorting, and thousands of driver-validated OpenGL state changes every frame.
2. **State-Mutating Draw Overhead:** OpenGL prevents true GPU-driven command generation, forcing CPU draw loops to feed the GPU.
3. **The Compatibility vs. Speed Deadlock:**
   * **1:1 API Translation (e.g., GL-on-Vulkan / Zink):** Preserves mod compatibility, but inherits OpenGL's single-threaded state machine and cannot leverage modern GPU-driven indirect pipelines.
   * **Scorched-Earth Replacement (e.g., VulkanMod):** Achieves high vanilla frame rates by deleting OpenGL, but breaks any mod that calls `GlStateManager`, custom `ShaderInstance`, or raw LWJGL `GL*` functions.

**VXLG's Core Thesis (Inverted Interop Architecture):** Keep GLFW's OpenGL context as the window and swapchain owner so vanilla passes, entities, sorted translucency, particles, and modded renderers (`GlStateManager` / raw LWJGL) execute in their exact vanilla order without conflict. Offload opaque and cutout world terrain—the dominant geometric workload—into a **native C++20 GPU-driven engine (`vxlg_core`)** that renders into external GPU memory and imports both color and depth directly into Minecraft's main framebuffer before entities and translucent layers draw.

---

## 2. System Architecture: Three-Tier Decoupled Stack

To support multiple graphics APIs, Minecraft versions, and mod loaders without maintaining a combinatorial matrix of codebases, VXLG enforces a strict air-gap between **Minecraft world extraction** and **GPU execution**:

| Layer | Language & Tech | Responsibilities | Version / Loader Coupling |
| :--- | :--- | :--- | :--- |
| **Tier 1: Loader Sensor Shim** | Java 21 + Mixin + Architectury | Meshes dirty chunk sections on worker threads, funnels build results on the main thread, owns GL external memory/semaphore imports, and executes the fullscreen terrain composite pass. | **Coupled** (~1,500–2,500 LOC per loader/version target). |
| **Tier 2: Shared-Memory ABI Bus** | Java Panama FFM (`MemorySegment`) + C11/C++20 ABI | Cache-line-isolated SPSC ring buffer in off-heap native memory (`VxlgRingHeader`) + POD frame packets (`VxlgFramePacket`) with zero JNI overhead. | **Decoupled** (Fixed binary struct layout). |
| **Tier 3: Native Core (`vxlg_core`)** | C++20 + Slang + Thin RHI | RenderGraph scheduler, GPU buddy memory allocator, two-pass compute Hi-Z culling, indirect draw submission, and external handle export. **Zero knowledge of OpenGL, Java, or Minecraft.** | **Decoupled** (Pure native shared library). |

---

## 3. Inverted Dual-Lane Frame Execution & Compositing

Rather than stealing window presentation from GLFW (which breaks `NSOpenGLView`/`CAMetalLayer` on macOS and causes WGL/DXGI swapchain conflicts on Windows), VXLG executes terrain inside `vxlg_core` and composites into Minecraft's live OpenGL framebuffer mid-frame:

1. **Java Worker Funnel -> Lock-Free SPSC Ring:** Java chunk-meshing worker threads build vertex/index data into thread-local off-heap scratch arenas (`Arena.ofConfined()`) and push completed builds onto a `ConcurrentLinkedQueue`. The main render thread drains this queue sequentially into the shared ring buffer, keeping the native ring strictly Single-Producer Single-Consumer (`SPSC`) without CAS contention.
2. **Pre-Terrain Semaphore Handoff:** At the exact hook point inside `LevelRenderer.renderLevel()` where `solid()`, `cutoutMipped()`, and `cutout()` chunk layers normally render, the Java shim calls `glSignalSemaphoreEXT` to hand synchronization over to `vxlg_core`.
3. **GPU-Driven Terrain Pass (`vxlg_core`):**
   * **Bindless Geometry Mega-Buffer:** Chunk meshes are sub-allocated inside a persistent GPU storage buffer via a C++20 buddy allocator—eliminating per-chunk VBO bindings.
   * **Two-Pass GPU Compute Culling (Zero Disocclusion Pop-In):**
     * *Pass 1:* Compute shader culls all active chunk AABBs against the camera frustum and Frame $N-1$'s Hi-Z depth pyramid, drawing the immediately visible set and generating Frame $N$'s fresh Hi-Z pyramid.
     * *Pass 2:* Compute shader re-tests only chunks rejected in Pass 1 against Frame $N$'s updated Hi-Z pyramid and draws newly disoccluded chunks.
   * **Multi-Draw Indirect (`MDI`):** Visible chunks append draw commands via GPU atomic counters, executing the entire opaque/cutout world in a single `vkCmdDrawIndexedIndirectCount` / `ExecuteIndirect` call.
4. **Fullscreen Depth-Aware Composite into OpenGL:** `vxlg_core` signals `vxlg_to_gl_sem`. The Java shim waits via `glWaitSemaphoreEXT` and runs a single fullscreen triangle shader bound to Minecraft's main `RenderTarget` (`GL_DEPTH_FUNC = GL_ALWAYS`, `GL_DEPTH_MASK = GL_TRUE`), writing `texelFetch(u_vxlg_color)` to `FragColor` and `texelFetch(u_vxlg_depth).r` to `gl_FragDepth`.
5. **Vanilla & Modded Remainder Pass:** Minecraft immediately resumes rendering entities, block entities, sorted translucent terrain, particles, weather, and mod hooks (Create/Flywheel, Iris/custom GL calls) directly into the real framebuffer against accurate terrain depth.

---

## 4. Multi-API & Shader Strategy (Vulkan / DX12 / Metal)

`vxlg_core` (~8,000–12,000 LOC) isolates RenderGraph scheduling and memory management from backend command recording:

### Handle-Based C++20 RHI
* All GPU resources use 32-bit generational integer handles (`BufferHandle`, `TextureHandle`, `PipelineHandle`) backed by contiguous slot maps—avoiding virtual dispatch and heap pointer chasing.
* **Clip-Space & Depth Reconciliation:** Vulkan enables `VK_EXT_depth_clip_control` (`negativeOneToOne = VK_TRUE`) and negative viewport height so NDC coordinates and `[-1, 1]` depth range match OpenGL's conventions identically without matrix conversion drift.
* **Backend Priority:**
  * **Primary (Windows & Linux):** **Vulkan 1.3** (`VK_KHR_dynamic_rendering`, `VK_KHR_buffer_device_address`, `VK_KHR_external_memory`).
  * **Secondary (Windows):** **DirectX 12** (`SM 6.6` bindless descriptor heaps, `ExecuteIndirect`, shared NT handles).
  * **Future (macOS):** **Apple Metal 3** (`metal-cpp`, Argument Buffers Tier 2, Indirect Command Buffers via `IOSurface` interop).

### Shader Pipeline (Slang)
* Core terrain, culling, and Hi-Z pyramid shaders are written once in **Slang**, compiling to **SPIR-V**, **DXIL**, and **MSL** with unified parameter reflection and disk-cached PSOs (`.vxlg_pso_cache`).

---

## 5. Native C11 / C++20 ABI Contract (`vxlg_abi.h`)

The binary boundary between Java 21 (`java.lang.foreign.Linker`) and `vxlg_core` uses strict C11/C++20 dual-compatible types, explicit static layout assertions, cache-line-padded atomic cursors, and OS handle exports:

```c
/* vxlg_abi.h — Strict C11 & C++20 Dual-Compatible ABI Contract */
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

#define VXLG_ABI_VERSION_MAJOR 0u
#define VXLG_ABI_VERSION_MINOR 1u
#define VXLG_ABI_VERSION_PATCH 0u
#define VXLG_MAKE_VERSION(maj, min, patch) (((maj) << 22) | ((min) << 12) | (patch))
#define VXLG_ABI_VERSION VXLG_MAKE_VERSION(VXLG_ABI_VERSION_MAJOR, VXLG_ABI_VERSION_MINOR, VXLG_ABI_VERSION_PATCH)

typedef enum VxlgResult {
    VXLG_OK                       = 0,
    VXLG_ERR_ABI_MISMATCH         = -1,
    VXLG_ERR_INVALID_ARG          = -2,
    VXLG_ERR_BACKEND_UNAVAILABLE  = -3,
    VXLG_ERR_NO_EXTERNAL_MEMORY   = -4,
    VXLG_ERR_ALLOCATION_FAILED    = -5,
    VXLG_ERR_GENERATION_MISMATCH  = -6,
    VXLG_ERR_DEVICE_LOST          = -7
} VxlgResult;

typedef enum VxlgBackend {
    VXLG_BACKEND_AUTO   = 0,
    VXLG_BACKEND_VULKAN = 1,
    VXLG_BACKEND_DX12   = 2,
    VXLG_BACKEND_METAL  = 3
} VxlgBackend;

typedef enum VxlgHandleType {
    VXLG_HANDLE_NONE       = 0,
    VXLG_HANDLE_WIN32_NT   = 1, /* Windows HANDLE (NT handle) */
    VXLG_HANDLE_OPAQUE_FD  = 2, /* Linux/POSIX file descriptor */
    VXLG_HANDLE_IOSURFACE  = 3  /* macOS IOSurfaceRef / MTLSharedEvent */
} VxlgHandleType;

typedef enum VxlgCmdType {
    VXLG_CMD_CHUNK_UPLOAD = 1,
    VXLG_CMD_CHUNK_UNLOAD = 2,
    VXLG_CMD_ATLAS_UPDATE = 3,
    VXLG_CMD_WRAP_PADDING = 0xFFFF
} VxlgCmdType;

/*
 * Shared SPSC Ring Header placed at byte 0 of the mapped off-heap region.
 * Payload region begins at byte 192 (sizeof(VxlgRingHeader)).
 * Commands never split across the ring boundary; if tail space is insufficient,
 * producer emits VXLG_CMD_WRAP_PADDING (if >= 8 bytes remain) and wraps to 0.
 * If ring is full, Java retains pending uploads in its FIFO queue (zero drops).
 */
typedef struct VxlgRingHeader {
    /* Cache Line 0 (Bytes 0..63): Immutable init metadata */
    VXLG_ALIGNAS(64) uint32_t abi_version;
    uint32_t header_bytes;
    uint64_t payload_capacity_bytes;
    uint64_t _pad_meta[6];

    /* Cache Line 1 (Bytes 64..127): Producer-owned cursor (Java VarHandle release) */
    VXLG_ALIGNAS(64) uint64_t write_offset;
    uint64_t producer_committed_cmds;
    uint64_t _pad_producer[6];

    /* Cache Line 2 (Bytes 128..191): Consumer-owned cursor (C++ std::atomic_ref release) */
    VXLG_ALIGNAS(64) uint64_t read_offset;
    uint64_t consumer_processed_cmds;
    uint64_t _pad_consumer[6];
} VxlgRingHeader;

VXLG_STATIC_ASSERT(sizeof(VxlgRingHeader) == 192, "VxlgRingHeader must be 192 bytes");
VXLG_STATIC_ASSERT(offsetof(VxlgRingHeader, write_offset) == 64, "write_offset must be cache-line aligned");
VXLG_STATIC_ASSERT(offsetof(VxlgRingHeader, read_offset) == 128, "read_offset must be cache-line aligned");

typedef struct VxlgCmdHeader {
    uint16_t type;          /* VxlgCmdType */
    uint16_t flags;
    uint32_t payload_bytes; /* Aligned to 8 bytes */
} VxlgCmdHeader;

VXLG_STATIC_ASSERT(sizeof(VxlgCmdHeader) == 8, "VxlgCmdHeader must be 8 bytes");

typedef struct VxlgChunkUpload {
    int32_t  chunk_x;
    int32_t  chunk_y;
    int32_t  chunk_z;
    uint32_t layer_mask;         /* Bit 0: Solid, Bit 1: Cutout, Bit 2: Cutout Mipped */
    uint32_t vertex_byte_length;
    uint32_t index_byte_length;
    float    aabb_min[3];
    float    aabb_max[3];
} VxlgChunkUpload;

VXLG_STATIC_ASSERT(sizeof(VxlgChunkUpload) == 48, "VxlgChunkUpload must be 48 bytes");

typedef struct VxlgChunkUnload {
    int32_t  chunk_x;
    int32_t  chunk_y;
    int32_t  chunk_z;
    uint32_t _pad0;
} VxlgChunkUnload;

VXLG_STATIC_ASSERT(sizeof(VxlgChunkUnload) == 16, "VxlgChunkUnload must be 16 bytes");

typedef struct VxlgAtlasUpdate {
    uint32_t atlas_id;         /* 0 = Block/Item Atlas, 1 = Lightmap Texture */
    uint32_t mip_level;
    uint32_t x_offset;
    uint32_t y_offset;
    uint32_t width;
    uint32_t height;
    uint32_t pixel_format;     /* 0 = RGBA8_UNORM, 1 = RGBA16F */
    uint32_t data_byte_length;
} VxlgAtlasUpdate;

VXLG_STATIC_ASSERT(sizeof(VxlgAtlasUpdate) == 32, "VxlgAtlasUpdate must be 32 bytes");

typedef struct VxlgSharedHandles {
    uint64_t generation_id;         /* Incremented on every resize; echoed in FramePacket */
    uint64_t color_mem_handle;      /* RGBA8/RGBA16F external image memory handle */
    uint64_t color_mem_bytes;
    uint64_t depth_mem_handle;      /* D32_SFLOAT external image memory handle */
    uint64_t depth_mem_bytes;
    uint64_t gl_to_vxlg_sem_handle; /* GL signals when ready for terrain pass */
    uint64_t vxlg_to_gl_sem_handle; /* Core signals when terrain color+depth are ready */
    uint32_t handle_type;           /* VxlgHandleType */
    uint32_t flags;                 /* Bit 0: Dedicated allocation required on GL import */
} VxlgSharedHandles;

VXLG_STATIC_ASSERT(sizeof(VxlgSharedHandles) == 64, "VxlgSharedHandles must be 64 bytes");

/*
 * Per-frame render submission packet (192 bytes).
 * view_proj_matrix and prev_view_proj_matrix MUST be CAMERA-RELATIVE
 * (camera world translation subtracted in float64 so camera sits at 0,0,0).
 */
typedef struct VxlgFramePacket {
    float    view_proj_matrix[16];      /* Offset 0..63   (Camera-relative VP) */
    float    prev_view_proj_matrix[16]; /* Offset 64..127 (Camera-relative previous VP) */
    double   camera_world_pos[3];       /* Offset 128..151 (Exact float64 camera position) */
    uint64_t frame_index;               /* Offset 152..159 */
    uint64_t target_generation_id;      /* Offset 160..167 (Resize handshake ack) */
    uint32_t viewport_width;            /* Offset 168..171 */
    uint32_t viewport_height;           /* Offset 172..175 */
    uint32_t layer_mask;                /* Offset 176..179 (Bit 0: Solid, Bit 1: Cutout) */
    uint32_t flags;                     /* Offset 180..183 (Bit 0: Hi-Z On, Bit 1: X-Ray) */
    float    fog_start;                 /* Offset 184..187 */
    float    fog_end;                   /* Offset 188..191 */
} VxlgFramePacket;

VXLG_STATIC_ASSERT(sizeof(VxlgFramePacket) == 192, "VxlgFramePacket must be 192 bytes");

int32_t vxlg_initialize(uint32_t abi_version, uint32_t backend, uint32_t width, uint32_t height);
void*   vxlg_map_upload_ring(uint64_t payload_capacity_bytes);
int32_t vxlg_get_shared_handles(VxlgSharedHandles* out_handles);
int32_t vxlg_resize_targets(uint32_t new_width, uint32_t new_height, VxlgSharedHandles* out_handles);
int32_t vxlg_render_terrain_pass(const VxlgFramePacket* packet);
void    vxlg_shutdown(void);

#if defined(__cplusplus)
}
#endif
#endif /* VXLG_ABI_H */
```

---

## 6. Signature Diagnostic Feature: VXLG // X-RAY HUD

Because VXLG separates native GPU terrain passes from OpenGL entity/mod rendering, `VXLG // X-RAY` provides accurate, non-speculative telemetry:

* **Hardware Pass Timing Breakdown:** Displays real GPU microsecond timings via Vulkan timestamp queries and `GL_TIME_ELAPSED` across `Hi-Z Cull`, `Terrain MDI Draw`, `GL Interop Composite`, and `GL Entities/Mods`.
* **Mod GL Call-Site Attribution:** Uses lightweight bytecode/mixin call-site sampling on `GlStateManager` and LWJGL entrypoints to flag which mod is generating excessive CPU-side GL state churn.
* **Live Hi-Z Occlusion Heatmap:** Toggles a debug visualization highlighting Pass-1 visible chunks, Pass-2 disoccluded chunks, and GPU-culled underground/occluded sections.

---

## 7. Phased Engineering Roadmap & Go/No-Go Gates

| Phase | Scope & Deliverable | Mandatory Exit Criteria (Go / No-Go) |
| :--- | :--- | :--- |
| **Phase 0: Interop Proof-of-Concept** | Single loader + version (Fabric or NeoForge 1.21.1), Vulkan 1.3 + OpenGL external memory/semaphore handshake + fullscreen depth/color composite pass. | **G1:** Total interop + composite overhead $\le 0.35\text{ ms}$ (1080p) / $\le 0.55\text{ ms}$ (1440p).<br>**G2:** 0 Vulkan/GL validation errors and 0 leaked OS handles across 1,000 forced window resizes.<br>**G3:** 0 Z-fighting at $>1,000$ blocks from origin and exact depth occlusion behind terrain.<br>**G4:** Verified across NVIDIA, AMD, and Intel drivers. |
| **Phase 1: C++20 Core & Two-Pass Hi-Z Culling** | Full bindless chunk mega-buffer, buddy allocator, two-pass compute frustum + Hi-Z culling, and single-call `vkCmdDrawIndexedIndirectCount`. | Terrain GPU frame time $\ge 1.3\times$ faster than Sodium 0.6 on identical 32-chunk fly-through benchmark with zero disocclusion pop-in. |
| **Phase 2: Multi-Loader & Version Shim** | Architectury common Mixin module (`dev.vxlg.shim.*`) targeting Mojang mappings with loader entrypoints for Fabric, NeoForge, and Forge. | Identical `vxlg_core` binary runs across all three loaders on 1.21.x with major modpacks (Create, Botania, etc.) rendering cleanly. |
| **Phase 3: DX12 & Metal Backends + Slang** | Add DirectX 12 (`ExecuteIndirect` + NT handles) and Metal 3 (`metal-cpp` + `IOSurface`) encoders behind the handle-based RHI. | Feature parity across Windows (DX12/Vulkan), Linux (Vulkan), and macOS (Metal) with automatic hardware backend selection. |
