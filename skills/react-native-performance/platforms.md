# Platform rules

## Android

### Keep canvas screens attached

A TextureView off the window gives up its surface; the swapchain and first draw are rebuilt on return: 300–600 ms frames. Causes: detached tabs, `display: 'none'`, zIndex reorder. Use `detachInactiveScreens={false}`, constant zIndex, opacity 0 (bottom-tabs needed a patch). Mid-range Android. Measured. Check: count `CreateSwapchainKHR` per switch.

### A SurfaceView canvas is cheaper but is not a view

~120 % → ~75 % CPU on mid-range Android, but it ignores ancestor opacity and masks, is missing from view snapshots, and lingered ~250 ms over the next screen. Only for still, opaque areas. Measured.

### Time only non-debuggable release builds on a phone

`debuggable true` adds JNI checks and interpreted code; emulator jank is mostly emulated GL. Runs vary 30 %: same build, switch on/off, alternate, medians. `adb shell input swipe` is uneven: inject events every 8 ms on the device. Measured.

## iOS

### The same hex differs between a View and an image

View fills reach the screen as Display P3, images are colour-managed: a saturated gold came out visibly stronger in a View. Convert on iOS only; on Android it is wrong. Measured by pixel.

### Do not `replace` away from a screen showing a Metal canvas

The navigator's still of the leaving screen can omit the canvas: broken for ~180 ms in 4 of 9 runs. Push over it, drop the old route when the transition ends: 0 of 11. iOS simulator release. Measured.

### Never animate opacity on an ancestor of Liquid Glass

The material stopped for good on an iOS 26 device. Move it or toggle it. Observed.

### Bundled images can miss the first frame

expo-image decodes off-thread, even an 82-byte file. Draw first-frame decoration with views or gradients. Observed.

### `contentOffset` with automatic insets lands a header short

The inset is applied after the offset. Use `"never"` and pad by the header height. With LegendList 2.0.19 a scroll made in `onLoad` was ignored: retry until `onScroll` reports the target, then reveal. iOS simulator. Observed.
