# Renders, lists and navigation

## Renders and React Compiler

### Never read an observable with `peek()` or a bare getter in render

*Observed once in a shipped build, React Compiler*

- Why: the compiler caches a call with no reactive input for the life of the mount.
- Evidence: `store$.item.peek() ?? fallback` kept the first render's value and a results screen stayed empty. A selector called only to "subscribe", its value thrown away, failed the same way. Jest ran without the compiler and stayed green.
- Check: subscribe and use the returned value; keep `peek()` in handlers and effects. Compile the file with `babel-plugin-react-compiler` and look for `memo_cache_sentinel` around the read.

### Compiler bail-outs are silent: gate them

*Read in source (compiler output)*

- Why: a component that uses unsupported syntax is just not memoized. Seen: `ref.current` in render, an ESLint disable of a hooks rule, `??=`, `try...finally`, `try` without `catch`, `throw` in `try`, `import()`.
- Check: run the compiler over the source in CI and compare its bail-outs with a committed baseline; fail on new ones.

### Keep a flag beside its only reader

*Measured, iOS simulator*

- Why: `useState` for a sheet in a large screen re-renders the whole screen per open.
- Evidence: debug build on a simulator, so a ratio and not a time: ~54 ms per open with the state in the screen; ~25 ms and no screen render with it in a small host. It pays only when the body is large and a child alone reads the flag.

### Price a screen by what it mounts

*Measured, mid-range Android, release, compiled, ms of JS per mounted instance*

- Empty component 0.03; `View` 0.12; `useSharedValue`/`useDerivedValue` 0.4; `Text` 0.46; `useAnimatedStyle` 0.59; `Animated.View` 1.1; `GestureDetector` 1.4; a scaling pressable 1.5. A React commit ~19 ms.
- So: mount before a motion or after it, never during. Nearly every late frame there was a mount or commit in the middle of one.
- Check: mount many of one thing on your slowest phone and divide.

### Write many shared values in one UI-thread block

*Measured, mid-range Android*

- Why: each `set` from JS schedules its own worklet.
- Evidence: resetting 320 mutables cost 26-29 ms of main thread; in one `scheduleOnUI` block 5-14 ms.
- Check: `scheduleOnUI(() => { 'worklet'; for (const v of values) v.set(next); })`. In the other direction, a reaction that passes its value to JS queues every step: send a bare signal and read the shared value on arrival (observed once).

## Navigation, lists and tabs

### Bound the data on screen, not only the rows

*Measured, mid-range Android, 5,000 records per source*

- Why: a recycling list saves views, not grouping, headers or arrays built from the whole history.
- Evidence: opening 2,028-2,512 -> 388-594 ms; late frames in a fling 21% -> 1.5%.
- Check: seed heavy data, fling, count late frames.

### Read your list library's defaults
LegendList (the first point on 2.0.19):
- `maintainVisibleContentPosition` defaults to true (read in source).
- With fixed item sizes, a jump needing more containers than exist left the last visible row empty until the next scroll (observed once).
- A new `drawDistance` acts only at the next scroll unless `dataVersion` changes too (observed once).
- Check: jump far by code, then look at the last row without scrolling.

### Fix the height of a canvas in a recycled Android row

*Measured, mid-range Android*

- Why: resizing a recycled `TextureView` rebuilds its swapchain.
- Evidence: scroll p99 48-73 -> 25-27 ms, for +26 MB of graphics memory.

### `router.prefetch` resolves from the focused screen

*Measured, iOS simulator, expo-router*

- Why: from a screen above the tabs it preloaded a second copy of the tab tree, rebuilt every ~550 ms.
- Evidence: idle CPU 107% -> 7% after the fix.
- Check: root navigation state and idle CPU after a prefetch. Likewise, a link or redirect into the tabs from above them stacks a second copy: use `router.dismissTo`.

### Preloading a tab moves its cost and may keep it working

*Measured, mid-range Android*

- Evidence: first open 293-346 -> 12-28 ms, but +43 MB, live queries refetching behind other screens, and the entrance animation played while hidden. Not shipped.
- Check: gate queries and entrances on focus before you preload; measure total work.

### Declare a layout's screens in the router's own order

*Measured, mid-range Android, expo-router 58.0.26*

- Why: the state is made with sorted names (anchor, groups and `index`, shorter names first, dynamic last). Another declared order resends them on mount and every mounted navigator renders again.
- Evidence: ~200 components, 55-116 ms per opening. Separately, each navigation rendered ~155 other components and spent 46-70 ms matching ~58 routes.
- Check: count renders outside the pushed screen.

### `InteractionManager.runAfterInteractions` does not wait for a push

*Read in source: in React Native 0.86 it is `setImmediate`; in 0.88 `InteractionManager` is removed*

- Check: use the native stack's `transitionEnd` and ignore events with `data.closing: true`, which also fire on the covered screen.
