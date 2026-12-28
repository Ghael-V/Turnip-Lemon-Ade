# Turnip Lemon-Ade

Vulkan driver for Adreno 8xx GPUs, tuned for [Lemon](https://github.com/Ghael-V/Lemon-Project), a Nintendo Switch emulator for Android.

Lemon-Ade is Mesa's Turnip driver on recent Mesa main (since v0.0.8), plus
whitebelyash's generic commits from [`turnip/gen8`](https://github.com/whitebelyash/mesa-unified/tree/turnip/gen8)
(adrenotools versioning, UBWC detection in the fallback gralloc, `disable_gmem`, no concurrent binning). It is
packaged as an [adrenotools](https://github.com/bylaws/libadrenotools) driver zip and loaded by the emulator in
place of the device's stock Qualcomm driver.

v0.0.9 also picks 16 newer Mesa main commits (up to 2026-11-27, each with its upstream hash in the message): the
Adreno 8xx gen1 private-memory workaround QCTDD10982019, which covers the A830; ir3 fixes (missing `(ss)`/`(sy)`
waits after local atomics, `resinfo` and uGPR writes, a use-after-free in array_to_ssa, a sign-folding bug,
"Unhandled ALU op: fmadz", a stack overrun in opt_group_loads); occlusion query ordering fixes; dynamic descriptor
sizes with graphics pipeline libraries; the heap budget shared across instances, with the vk_memory_budget helpers
it needs; and the per-GPU descriptor prefetch and sampler preload limits.

v0.0.10 adds 7 more (up to 2026-12-07): ir3 constant folding only when every use converts to the same size,
`(ss)`/`(sy)` kept on jumps that opt_jump removes, register allocation comparing reloaded definitions when merging
live-in predicates, no double rounding when folding 16-bit `ffma`, dot-product zero removal only under nnan and nsz,
no GMEM blit-event resolves for 4444 and 1555 formats, and no dynamic descriptor offsets loaded for an empty
fragment shader.

v0.0.11 adds 22 more (up to 2026-12-15): the A830 workaround for GPU faults on indexed draws with many degenerate
triangles (QCTDD11454083, KGSL only); no LRZ writes when the fragment shader reads input attachments;
rasterization order access no longer carried over from a previously bound pipeline; ir3 merge-set interference
checked per set (much faster register allocation for huge shaders) and the missing `icsel_eqz` in bit-size
lowering; and NIR fixes: incorrect or NaN-unsafe algebraic patterns, the `ldexp`, `fpow` and non-32-bit
`bitfield_insert` definitions, late `ibfe` folding with two constants, range analysis of `ishr` on negative
sources, float-to-int conversions just below the minimum, large-constant offsets checked for every component,
phi components read by if conditions kept by vector shrinking, and a typo in the `txd` to `txl` fold.

v0.0.12 adds 7 more (up to 2026-12-28): vertex shader constants kept when an indirect draw uploads its driver
parameters (A750 and later); allocations checked against the heap budget before the kernel is asked for the memory;
images larger than the advertised maximum refused with an error instead of overflowing, and 64-bit offsets and sizes
in image layouts; and NIR fixes: 8 and 16-bit extracts from 64-bit values, constant folding of 64-bit bitfield
extracts, and no reassociation of arithmetic across interpolation.

## Changes on top of Mesa

- **UBWC swapchains** (since v0.0.9): on A8xx, R8G8B8A8 swapchain and AHB buffers are allocated compressed
  (Qualcomm's private gralloc usage bit). The display hardware only rotates UBWC buffers, so a landscape game on
  a portrait panel no longer makes the compositor redraw the screen on the GPU and preempt the app: in Lemon on
  an Odin 3, 349 GPU preemptions a minute instead of 7,081. The fallback gralloc also reads the UBWC flag from
  snapalloc handles (Snapdragon 8 Elite), which it read as linear before. A one-time probe keeps it off on a
  gralloc it does not recognize; `TU_GRALLOC_UBWC=0` turns it off.
- **Queue priorities on KGSL** (since v0.0.9): `VK_KHR_global_priority` exposes LOW, MEDIUM, HIGH and REALTIME
  and sets the KGSL context priority. REALTIME puts the app on the compositor's ring, where nothing preempts it;
  MEDIUM, the default, is unchanged.
- **Adreno 830 detection:** also recognizes the KGSL revision-0 chip id (`0x44050000`).
- **Float atomics:** `VK_EXT_shader_atomic_float` add operations are exposed and lowered to compare-and-swap loops
  in ir3, for Unreal Engine 5 global illumination / radiance accumulation.
- A8xx advertises fp16 denormal flush-to-zero; the driver reports itself as "Lemon-Ade Turnip Driver" with its
  build version.
- **Faster shader compiles:** ir3's NIR optimization loop gets a single round instead of running to
  convergence (the loop's lowering passes still run to a fixed point afterwards). In Lemon on an Adreno 830
  (Tears of the Kingdom, cold shader cache): per-stage compile time 9.05 -> 6.96 ms, time spent waiting on
  shaders -24%, no extra GPU time in a fixed scene. `IR3_OPT_MAX_ITERS=0` restores upstream behaviour.
- **Global code motion** (`nir_opt_gcm`) is off by default, as upstream: with global value numbering (`GCM=1`,
  the default in v0.0.5 and v0.0.6) it miscompiled Lemon's BCn decoder shader on an Adreno 830.
- Pipeline and KGSL profiling suballocators use 512 KiB blocks instead of 128 KiB.

Lemon-Ade is only tested on the Adreno 830 (Snapdragon 8 Elite).

## Building

Requires the Android NDK r26b at `/opt/android-ndk/android-ndk-r26b` (edit `cross-android.txt` otherwise) and
Mesa's usual build dependencies (meson, ninja, python3 with mako/pyyaml, glslang).

```sh
lemon-ade/build.sh
```

This configures `build-android/`, builds `libvulkan_freedreno.so` and writes `<version>.zip` (the library plus
the adrenotools `meta.json`) at the repository root, e.g. `lemon-ade/build.sh Lemon-Ade-v0.0.9`.

Note: `cross-android.txt` targets `armv8.2-a+dotprod+fp16`, so the library needs a CPU with the dot-product
extension (Snapdragon 845 and later).

## License

Mesa is licensed under the MIT license; see `docs/license.rst`. The original Mesa README is `README.rst`.
