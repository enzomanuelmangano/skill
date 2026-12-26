# Frames

What takes a frame away from a motion, and where to put that work instead.

## The UI thread while something moves

### Animate only props Reanimated can write straight to the view, and check that the direct path is on

Other props (width, height, top, padding, borderWidth, pointerEvents) commit the shadow tree each frame. The direct list has transform, opacity, background/border colours and radii. The flags `IOS_/ANDROID_SYNCHRONOUSLY_UPDATE_UI_PROPS` default to **false** in 4.7.1; with them off, transforms are committed too. Evidence: 3–6 ms of main thread per frame, mid-range Android, flags on. Measured; read in source.

```json
"reanimated": { "staticFeatureFlags": {
  "IOS_SYNCHRONOUSLY_UPDATE_UI_PROPS": true, "ANDROID_SYNCHRONOUSLY_UPDATE_UI_PROPS": true } }
```

Rebuild native after a change. A growing pill = fixed clipping box + full-size child translated inside.

### Never return a layout prop or `pointerEvents` beside a transform

One non-direct prop sends that view's whole update through the commit. Put it in its own `useAnimatedStyle`, so frames where only the transform changes stay direct. Read in source.

### No React render while something moves

Mount every label first and cross-fade by opacity; a text change at half a page commits inside the motion. Reanimated itself also writes settled styles back through React every 500 ms: 6 ms on mid-range Android. Measured (fixed by a local patch that holds the write while busy). `FORCE_REACT_RENDER_FOR_SETTLED_ANIMATIONS: false` turns it off per source; effect not tested.

### Do one-off work before the first motion, not "when still"

A finger going back and forth rests only 200–600 ms, so deferred work lands in the next swipe. Mount canvases and hidden views under the splash. All fixes here plus native patches: 553 of 1356 frames lost → 3 of 1205, mid-range Android. Measured as a whole.

### Stop endless loops at rest

On Android one moving view recomposites the whole window. A breathing shadow on one small chip: 87–88 % of a core; still: 8–10 %. Alpha on a hardware layer: still 79 %. Mid-range Android. Measured. If a full-screen canvas must breathe, step the driver: 32 steps per swing took 127 % → 93 % CPU and 60 → 8 presents/s.

```ts
useAnimatedReaction(() => Math.round(breath.get() * 32) / 32,
  (v, prev) => { if (v !== prev) stepped.set(v); });
```

### In `useAnimatedReaction`, compare with `previous` whenever you want an edge

Without it the reaction runs on every frame its inputs change: ~35 JS hops in one transition. Observed.

### Collect the UI runtime's garbage once after a heavy mount

Mount leftovers cost a 7 ms collection 570 ms into the first animation; one `gc()` on the UI runtime after mount moved it. At every rest was worse (11–29 ms). Mid-range Android. Measured.

### On-time UI frames do not prove presented frames

Skia ≥ 3.9 presents on its own thread; a compile there froze the picture while the UI callback lost 0–1 frames. Count canvas presents (Android: Perfetto, per TextureView and vsync; iOS: `nextDrawable`). Shader edits under hot reload also fake freezes (each is a new program), and a desktop compiles too fast to show real ones: judge on a cold release launch on a phone. Recorders lie too: some emit nothing during a stall, so the clip is just shorter; the iOS simulator shows two stops every ~1.1 s with any Skia canvas (phone not checked). An accessibility dump after an automated tap costs 44–112 ms. Observed.

## Opening a screen

### Count animated styles, gestures and reactions on a screen: each is a closure rebuilt in the UI runtime before its first call

A mount schedules them in one batch, so they share one frame: 30–60 ms, mid-range Android. Measured. Unpacking on the JS thread (library patch) cut the longest hole on the heaviest screen 132 → 66 ms (median of 4), others by 0–11 ms. Without it: fewer hooks per row (inferred). On iOS it gained nothing (release build on a simulator, n = 6 per side), and with the app held on slow cores the heaviest screens opened later. Also keep offscreen Skia rendering out of the first frame: two images cost 60–75 ms of UI thread; render them on JS just before.

### Start an animation's clock at the first drawn frame, not at the call

A heavy commit eats a time-based animation: a 380 ms native morph vanished in a ~500 ms stall. Cap each step (≤ 34 ms). Observed on mid-range Android.

```ts
useFrameCallback(({ timeSincePreviousFrame }) => {
  if (progress.get() < 1)
    progress.set(Math.min(1, progress.get() + Math.min(timeSincePreviousFrame ?? 0, 34) / DURATION));
});
```

### Do not trust "idle" callbacks at launch

With a 450 ms timeout they fired inside the first screen's entrance. Wait for "entrance settled + first canvas frame", with a cap. First 3D frame 2.97–3.37 → 2.26–2.63 s; total jank unchanged, only moved. Mid-range Android. Measured.

## Worklets

### Declare module constants above the worklet that reads them, and never assign a module `let` inside one

Capture happens at creation: a later `const` is silently `undefined`; an assigned `let` throws "Property 'x' doesn't exist" (Bundle Mode). Mutate a box: `const box = { value: null }`. Observed. After worklet edits restart Metro with `--clear`.

### Every function a UI worklet calls needs `'worklet'`, helpers of helpers too, and Jest will not tell you

The mock runs them inline; the app shows "Tried to synchronously call a Remote Function". Observed.

### Do not use an animation to the current value as a clock

`withTiming(x)`/`withSpring(x)` when the value is already `x` calls back at once with `finished: true`. Put the callback on something that changes, or wrap in `withDelay`. Read in source.

### Return the same style keys in every branch, and set settled values explicitly when you remove an animated style

Native values persist: a dropped key or style leaves the last transform on screen (an interrupted entrance stayed half-way). Use neutral values (`opacity: 1, scale: 1, translateY: 0`). Observed.

### Never write a shared value that the same derived value reads

It re-triggers itself: ~30 redraws/s while idle. Also, only shared values found in the updater's own closure are tracked; ones reached only inside a helper worklet are not, and the dependency array is ignored on native. Read them in the updater's own body and pass the results to the helper. Observed.

### Two things that must move together read one value

A shared value set inside a mapper reaches its followers one frame late. 4.7.1. Read in source, seen on device; Jest's web registry hides it.

### `scheduleOnRN` hands objects back as copies

Identity checks fail on device but pass in Jest; pass an id. Do not call it every frame until something stops: that aborted on each JS reload (2/2). Send once. Observed.

### Prefer native scrolling to `withDecay` for lists

It multiplies the already-decayed velocity by a factor of total elapsed time, so a flick stops short. iOS is `v0 · 0.998^ms`. Read in source (4.7.1); the iOS curve was fitted from a recording.

## Touch

### On iOS, grow a small target with padding and equal negative margins, not `hitSlop`

On Fabric, touches outside the parent's frame are found only through layout overflow; `hitSlop` is not layout. A 20 pt text line in a parent its own size missed taps. 2025 iPhone. Observed on two controls.

```ts
{ paddingVertical: 12, marginVertical: -12 } // 20pt line → 44pt target
```

### Do not guard "back" by cancelling a native pop

The navigator starts an interactive pop and cancels it ~10 ms later; anything following the transition jumps, and under a race the pop completes. Route the back button to JS and decide there. iOS, react-native-screens 4.26. Read in source and seen.
