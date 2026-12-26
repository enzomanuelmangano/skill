# GPU: Skia, WebGPU, three.js

The first time something is drawn is the expensive time. A compile looks like an idle thread.

## Drawing

### A `Picture` is a command list, not a cached bitmap

Replay issues every draw again, blurs included. Render static layers to an image at device pixels, then draw image, moving part, image. Main thread 18–20.5 % → 8.9–10.9 %, present thread 10.7–13.6 % → 5.6–6.9 %; pictures saved recording but not presenting. Observed on release builds, three pairs. Cost: some MB on 3x screens.

```ts
const s = Skia.Surface.MakeOffscreen(w * dpr, h * dpr)!;
const c = s.getCanvas(); c.scale(dpr, dpr); drawStatic(c); s.flush();
const layer = s.makeImageSnapshot(); // draw at w × h
```

### Keep a canvas mounted and visible; empty it instead of unmounting or hiding it

Under `display: 'none'` it stayed blank when shown again; mounted only once it had content it painted nothing ~4 of 5 times. Cause unknown; iOS. Observed.

### iOS: at most one scaled view above a canvas; better none

Under two nested scales the compositor showed it at about half resolution, even when the scales cancelled. Move by whole pixels and scale inside the canvas. Observed.

### Never swap two canvases in one frame

Each presents on its own thread, so the switch lands one or more frames apart. Mount the new one early with something unseen drawn, overlap, then clear the old. Skia ≥ 3.9. Observed; test from a cold start.

### On weak Android GPUs draw full-screen blur shaders at half size

Canvas at W/2, view scale 2, `<Group>` scale to keep units: 20 → ~60 fps, mid-range Android. Measured.

### Free large surfaces a beat after use

The first `dispose()` right after a full-screen composite held JS 30–52 ms; 250 ms later 0–1 ms. Mid-range Android. Measured. Reading a view snapshot back on the main thread: 45 ms.

### Do not scale text

It is rasterised once and resampled, so even 0.98 → 1 goes soft; fractional translations shimmer. Fade and use a pixel-snapped rise. Edge-sharpness ratio in motion 0.11 → 0.79 (at rest 1.06), iOS. Observed.

```ts
translateY: Math.round(y.get() * dpr) / dpr
```

## First use and shader compilation

### Slow first open, fast second, in release = suspect a compile

The blocked thread looks idle in time profilers. A canvas screen's first open 900–1500 ms while its JS ended at ~140 ms; drawing the same things offscreen on a background runtime first: 1300 → 367–533 ms. iOS simulator, Skia 2.6. Measured. On mid-range Android an offscreen warm-up did **not** help around Skia 2.12 (rehearsing the real draw unseen, at rest, did); on current versions a background-thread warm-up started under the splash does.

### A warm-up counts only if it draws the same thing

Match colour space, pixel format, sample count, image kind and every state of the first second. A wrong colour space made it useless: 767–900 against 433–667 ms. iOS simulator. Measured. Default canvas space changed between versions: now P3 on Apple, while offscreen surfaces are sRGB (read in source).

### Opacity 1 and opacity < 1 are different GPU programs in Graphite

A fade that reaches 1 compiled mid-motion: 150–183 ms gap (4/4). Warm both or stop at 254/255: no gap (3/3), ≤ 1 colour level of difference. Android, Skia Graphite. Measured; iOS assumed there.

### Android's own view renderer compiles too

First draw of a new kind of view: 10–24 ms, a shadow about 100 ms. Draw the real view once under the splash at the opacity you will use; 1/255 truncates to nothing. Mid-range Android. Measured. Check: `setprop debug.hwui.skia_atrace_enabled true`, look for `Shader Compile` on RenderThread.

### Put sizes, colours and theme values in uniforms, never in shader text

A baked device value misses the precompiled program on every other device, which then compiles at first use: 818–879 ms for one large shader. Observed (one iPhone model, n = 2).

### Leave the compiler and a fast core free while the screen moves

A 2018 iPhone runs two compiles at once; a warm-up holding both froze the first screen: worst gap 118–1676 → 17–116 ms with one at a time (n = 10 per build). On mid-range Android compile threads held a fast core 60 % of the motion; lower priority plus one core kept free fixed it, slow cores only was 300 ms late. Measured (native changes).

### After a Skia upgrade read logcat for "GPU pipelines" on two launches

Skia 3.10 recompiled 420 built-in programs (~25 s of background work) at every cold launch and recorded none used; skipping them: 3301 → 3005 ms to first 3D frame. Mid-range Android. Measured.

## WebGPU and three.js

### Give three a cheap yield

`compileAsync` yields per stage and object; with no `scheduler.yield` it waits for a frame (~4.6 ms × ~130). `self.scheduler = { yield: () => Promise.resolve() }`: 595 → 200 ms. iOS simulator, three 0.185. Measured. Keep real yields if the thread also pumps input.

### Compile for the target you draw into, with `samples` stated on the pass

Compiling against the canvas while a pass renders to an MSAA float target builds every pipeline twice; first draw 124 → 39 ms on a simulator. webgpu 0.8 also hid a feature name, so three silently turned antialiasing off. Observed.

```ts
const scenePass = pass(scene, camera, { samples: 4 }); scenePass.setSize(w, h);
```

### Assign bounding spheres to morph-target meshes

Sorting computes them over every target: 449 ms for 8 geometries × 54 targets. `frustumCulled = false` does not avoid it. iOS simulator. Measured. Use the base pose with a margin.

### Reduce objects, not triangles

On Hermes the cost is per-object bookkeeping: ~70 % of the render thread was the interpreter. Merge parts that never move against each other, feed only the active morph targets, skip matrices of hidden groups. 81 → 7 objects: first frame ~1030 → 622–688 ms; cost at rest unchanged. Mid-range Android. Measured. Give fading parts a `renderOrder`.

### Stop the loop when the scene is hidden or the app is in background

One drew ~53 fps in background. Observed. Do not stop because alpha reached 0 while the camera still moves (100–133 ms gap).

### Plan for GPUs below WebGPU core

Some cheap PowerVR and older Mali GPUs miss its limits (4096 px textures, 4 attachments): the adapter is null and every canvas blank. Ask core, then `featureLevel: 'compatibility'`; if both fail show a static page, and report it. Checked with a limits-faking Vulkan layer, not on a real PowerVR phone.
