# Mali-G710 (MT6983) hardware validation — working notes

Status: in progress (3 real-device bugs found and fixed with proposed patches; vkmark, vkcube, headless compute and mock tests all pass).
Target: Alhkxsj/mesa `main` @ `31831f0cdadedff07e20c2bf93010a71788746eb` (2026-12-27 tarball).

## Test device

| Item | Value |
|---|---|
| Device / SoC | OnePlus Ace 2V (PHP110), MediaTek MT6983 (Dimensity 9000) |
| GPU | Mali-G710 MC10 (10 cores, `shader_present=0x770017`) |
| GPU ID / model lookup | `RAW_GPU_ID=0xa8620004`, `CORE_FEATURES=0` (variant 0), `MMU_FEATURES=0x2830` (40-bit VA), `GPU_FEATURES=0` → `pan_get_model()` = `"Mali-G710"` |
| Kernel kbase | CSF, `VERSION_CHECK_CSF` = **uAPI 1.18** (`VERSION_CHECK_JM` nr 0 → EPERM) |
| Memory | `RAW_COHERENCY_MODE=31` (not IO-coherent), `TLS_ALLOC=0x800`, 2048 threads/core, 65536 regs/core |
| dma-heaps openable | `system`, `system-uncached`, `mtk_mm`, `mtk_mm-uncached` |
| Host | Ubuntu 24.04.5 arm64 proot-distro container, `PRoot-Distro 6.17.0` aarch64, uid 1001, no root, `/dev/mali0` 0666 |
| Display | Termux:X11 `:0.0` (2240x1080 desktop, compositor uses the GPU concurrently) |

## Build

- `./build.sh --platforms x11 --profile release --jobs 8` (Bifrost C compiler, no KRAID; `wayland-protocols` missing so x11 only).
- Toolchain: meson 1.12.1, ninja 1.11.1, gcc 13.3, LLVM 18.1.3; `/usr/bin/python3` (has mako/yaml; the bundled python3 in PATH does not).
- Artifacts: `build/release/src/panfrost/vulkan/libvulkan_panfrost.so` (23.6 MB), `panvk-kbase-powerd` (89 KB).
- Isolated run env (no system changes): `VK_DRIVER_FILES=run/panvk-g710-icd.json`, `PANVK_KBASE_DEVICE=/dev/mali0`, `PAN_KMOD_RESTRICT_TO_BACKENDS=kbase`, `PANVK_KBASE_DVFS=none`, `PANVK_KBASE_POWERD=/bin/false`, `PANVK_KBASE_MEM_GROUP=0`.
  All GPU tests are launched as one-shot `env -i` child processes; the pre-existing ICD/driver
  (`/usr/local/lib/aarch64-linux-gnu/libvulkan_panfrost.so`, `glibc-g615-v11-csf`) and the parent
  shell environment are untouched (sha256 verified before/after).

## Issue 1: vkCreateDevice fails with VK_ERROR_INITIALIZATION_FAILED on UAPI 1.18 kernels without CSG-create ioctl 58

Symptom (unpatched): physical device enumerates (`Mali-G710 MC10`, api 1.4.0), but `vkCreateDevice` returns `-3` and no message is logged.

Debug (temporary prints, reverted): `kbase_compute_init_with_priority()` →
`kbase_csf_group_create(..., oom_handler=true, dvs_buf=0)` →
`kbase_csg_create()` tries `KBASE_IOCTL_CS_QUEUE_GROUP_CREATE_1_18` (nr 58, 40-byte union) →
**ENOTTY** (this MT6983 kernel only implements the 32-byte 1.6 layout on nr 42) →
because `tiler_oom_handler` is set, code refuses the 1.6 fallback with `ENOTSUP` →
`VK_ERROR_INITIALIZATION_FAILED`.

Workaround verified: `PANVK_KBASE_EXPERIMENT=noTilerHeapOps` makes `vkCreateDevice` succeed.

Fix (`patches/0001-*.patch`): in `panvk_kbase_compute_queue.inc`, if the OOM-handler
group create fails with `ENOTSUP`, clear `tiler_heap_ops` on the device and retry
with `kbase_csf_group_create(..., false, 0)` (1.6 layout, CPU-driven heap renewal);
log a warning on success and `mesa_loge` errno on failure.

Result after patch (no experiment env):
`vulkaninfo --summary` / full `vulkaninfo` exit 0; GPU0 `Mali-G710 MC10`,
`apiVersion=1.4.0`, `driverInfo=Mesa 26.3.0-devel (git-675656ea2a)`,
`conformanceVersion=0.0.0.0`; warning line once.

## Issue 2: executable (shader) BO allocation rejected with EINVAL

Symptom: after Issue 1 was fixed, `vkCreateDevice` + buffer allocation succeeded,
but `vkCreateComputePipelines()` returned `VK_ERROR_OUT_OF_DEVICE_MEMORY` (`-2`).

Debug: `kbase_kmod_bo_alloc()` requires `bo->same_va != !!EXECUTABLE`. A direct
kbase probe (`probe/probe_alloc.c`) on this kernel shows:

- `KBASE_IOCTL_MEM_ALLOC_EX` (nr 59) → ENOTTY (fork already falls back to `MEM_ALLOC` nr 5);
- executable request `CPU_RD|CPU_WR|GPU_RD|GPU_EX` via `MEM_ALLOC` succeeds but returns
  `out.flags = 0x2017` = SAME_VA | CACHED? | GPU_EX | ... (i.e. `BASE_MEM_SAME_VA` is set
  together with `BASE_MEM_PROT_GPU_EX`), with `gpu_va = 0x41000` mmap cookie;
- fork's consistency check rejected `same_va && EXECUTABLE` → EINVAL → priv BO alloc
  failure → pipeline creation failed.

Fix (`patches/0002-*.patch` in `kbase_kmod.c`): accept executable BOs that are SAME_VA
as long as the kernel kept `BASE_MEM_PROT_GPU_EX` in `out.flags`; non-executable BOs
still must be SAME_VA; `gpu_va` is derived from the mapped CPU address when SAME_VA.

Result: headless compute test (`probe/headless_run.c`, 64-workitem storage-buffer
fill, SPIR-V via `glslangValidator -V`) PASS: device+queue created, buffer mapped,
compute pipeline created, queue submit completed, 0/64 mismatches.
Host mock tests still pass: `kbase_kmod_test` rc=0, `kbase_csf_test` rc=0.

## Issue 3: vkmark (3D scenes, uncapped present) dies with VK_ERROR_DEVICE_LOST in async submit mode

### Symptom and reproduction (before fix)

`vkmark 2017.08` on Termux:X11, 480x320, default `PANVK_KBASE_ASYNC_SUBMIT=1`:

| Scene | Present mode | Result (pre-fix) |
|---|---|---|
| `vertex` | `mailbox` | **DeviceLost** (`vk::Device::waitIdle: ErrorDeviceLost`), 4/4 runs |
| `vertex` | `immediate` | **DeviceLost** |
| `shading` | `mailbox` | **DeviceLost** |
| `vertex` | `fifo` | PASS, 15 s / 60 FPS (~900 frames) |
| `texture` `effect2d` `desktop` `cube` `clear` | `mailbox` | PASS (5000–9000 FPS, light GPU work) |
| `vkcube --c 300 --present_mode 1` | mailbox | PASS |
| `vertex` with `PANVK_KBASE_ASYNC_SUBMIT=0` | `mailbox` | PASS, 5 s, 2200 FPS |
| `shading` with `PANVK_KBASE_ASYNC_SUBMIT=0` | `mailbox` | PASS, 3 s, 1329 FPS |

It is deterministic per configuration, not random: time-to-failure varies (0.4–1.1 s)
only because it depends on when the failing heap renewal coincides with in-flight frames.

### Diagnosis

`PANVK_KBASE_DIAG_CSF=1` showed the queue seqno stalling at ~773/774 and then:

```
KBASE_CSF_CSG_ERROR handle=0 error_type=0 payload=...  # BASE_GPU_QUEUE_GROUP_ERROR_FATAL
```

i.e. the kernel reported a **fatal CSG error**, which `check_notifications()` turns
into `ctx->lost` → `errno=EIO` → `VK_ERROR_DEVICE_LOST` (previously silent; see patch 0004).

Root cause: with the CS exception-handler CSG layout unavailable (Issue 1 path,
`tiler_heap_ops=false`), the heap is a fixed generation renewed every 128 submits.
On renewal `kbase_compute_submit_immediate()` did:

1. `kbase_graphics_heap_desc(queue, new_heap)` — **overwrites the shared
   `queue->tiler_heap.desc` buffer** (base/bottom/top) that `subctx->render.tiler_heap`
   points to;
2. submit the two rearm no-op streams (encoded with the *new* heap) and wait for them;
3. destroy the old heap;
4. submit the current frame.

With synchronous submission the previous frame is already complete in step 1, so this is
safe. With async submission (`PANVK_KBASE_ASYNC_SUBMIT=1`, default) the previous frames
can still be executing on the GPU while step 1 rewrites the heap descriptor they are
reading, corrupting the tiler heap and killing the queue group with a fatal CSG error.
FIFO keeps only ~1 frame in flight; `ASYNC_SUBMIT=0` waits per submit. The 128-submit
amortization only reduces how often the race window is hit, and the existing comment in
the file already noted that renewing every frame "races the previous heap generation
still in flight ... and strands the fragment seqno".

### Fix (`patches/0003-panvk-kbase-drain-before-tiler-heap-renewal.patch`)

In `panvk_kbase_compute_queue.inc`:

- encode the rearm streams with the **old** heap while `renew_heap` is true (so the
  descriptor they/previous frames read still matches);
- move `kbase_compute_execute(rearm, true)` (drain + wait for every prior VT/FRAG entry)
  **before** switching `queue->kbase.heap`, calling `kbase_graphics_heap_desc()` and
  destroying the old heap.

No extra wait is added: the rearm wait already existed, it is just done before the
descriptor/heap switch instead of after it.

### Results after fix (default env, no `ASYNC_SUBMIT` workaround, no experiment tokens)

| Test | Result |
|---|---|
| `vkmark -b vertex:duration=5 -p mailbox` 480x320 | PASS, **3596 FPS** |
| `vkmark -b shading:duration=3 -p mailbox` 480x320 | PASS, **2501 FPS** |
| `vkmark -b vertex:duration=5 -b shading:duration=5 -b effect2d:duration=2 -b cube:duration=2 -p mailbox` | PASS (`rc=0`; vertex 4150, shading 3053, effect2d 5577, cube 7248 FPS; score 5007) |
| `vkmark -b vertex:duration=3 -p mailbox` (final build smoke) | PASS, 3650 FPS |
| `vkmark` all 7 scenes (`vertex texture shading effect2d desktop cube clear`), mailbox, 480x320, 3 s each | PASS (`rc=0`, 22 s total, score 5949: vertex 3389, texture 7434, shading 2781, effect2d 4745, desktop 7466, cube 9486, clear 6346 FPS) |
| `vkcube --c 3000 --width 480 --height 320 --present_mode 1` | PASS (`rc=0`) |
| `vulkaninfo --summary` | PASS (`rc=0`, Mali-G710 MC10, api 1.4.0, Mesa 26.3.0-devel (git-675656ea2a)) |
| `kbase_kmod_test` / `kbase_csf_test` (host mock) | PASS (`rc=0` both, clean logs) |

No residual `vkmark`/`vkcube`/`panvk-kbase-powerd` processes; pre-existing ICD/driver
hashes unchanged (`c65abe30…`, `a1925c30…`).

`patches/0004-kbase-log-CSG-group-error-details-under-DIAG_CSF.patch` is an optional
diagnostic patch: under `PANVK_KBASE_DIAG_CSF=1`, log the CSG error handle, `error_type`
and raw payload (and short/malformed notification reads) instead of silently marking the
context lost. This is what exposed `error_type=0` for Issue 3; it is off by default.

## Issue 4: Zink memory blow-up from VK_EXT_multisampled_render_to_single_sampled (MSRTSS)

### Symptom

On the new driver Slay the Spire grows memory quickly and Termux is killed by the
Android LMK.  The old fork (`panvk-kbase-android-maliG710`) does not reproduce because
its `002-panvk-disable-msrtss-for-zink.patch` hides the extension.

### Diagnosis

Diffing `vulkaninfo` device extensions between the two ICDs showed only one relevant
image extension added by the new driver: `VK_EXT_multisampled_render_to_single_sampled`.
Zink sets `VK_IMAGE_CREATE_MULTISAMPLED_RENDER_TO_SINGLE_SAMPLED_BIT_EXT` on every
single-sampled image when the extension is advertised (`zink_resource.c`), so PanVK
allocates 2x/4x/8x/16x companion images for every texture: a 16 MiB 2048x2048 texture
becomes ~496 MiB.  In the old fork Slay the Spire `VkDeviceMemory` went from 6 GiB+ to
~870 MiB once MSRTSS was disabled.

MSRTSS was enabled in two places in the kbase path:
`panvk_kbase_device.c` (`extensions->EXT_multisampled_render_to_single_sampled = api14`
and `features->multisampledRenderToSingleSampled = api14`), overriding the generic
table.  The Zink-side workaround in newer Mesa (`zink_screen.c`, matching
`VK_DRIVER_ID_MESA_PANVK`) is not present in the container's Mesa 25.2.8 build, so the
driver must not advertise the extension.

### Fix (`patches/0005-panvk-kbase-disable-msrtss-by-default.patch`)

Hide `VK_EXT_multisampled_render_to_single_sampled` and its feature in
`panvk_kbase_physical_device_capabilities()` by default
(`api14 && kbase_experiment("msrtss")`); opt back in with
`PANVK_KBASE_EXPERIMENT=msrtss` for clients that handle the companion allocations.
Updated `panvk_kbase_device_test.c` expectations and added an opt-in assertion.

### Results after fix

- `vulkaninfo`: exit 0, extension/feature gone (`grep -c` = 0); restored with
  `PANVK_KBASE_EXPERIMENT=msrtss` (count = 1).
- `panvk_kbase_device_test`, `kbase_kmod_test`, `kbase_csf_test`: exit 0.
- Slay the Spire started headless-on-X11 with the rebuilt driver via the workspace ICD:
  reached the main menu, Java RSS stable at ~1.6 GiB (previously 6 GiB+ and LMK-killed),
  clean shutdown via window close; desktop/audio stayed alive.

## TODO

- [x] `vkcube` / `vkmark` render + present test on X11 (`DISPLAY=:0`): PASS (after patch 0003)
- [x] compute / transfer smoke test (headless): PASS (`probe/headless_run.c`)
- [ ] `PANVK_KBASE_MEM_GROUP=6` A/B (MT6983 has MTK SLC; code only auto-selects group 6 for G720/G925)
- [x] host mock tests (`kbase_kmod_test`, `kbase_csf_test`) pass with patches
- [x] check Zink-side pitfalls seen on this device in the other fork (BO cap / MSRTSS): MSRTSS fixed by patch 0005; BO memory cap still tracked separately
- [ ] prepare PR text / update STATUS.md table for G710 (UAPI 1.18, MT6983)
