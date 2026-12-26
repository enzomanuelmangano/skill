# Launch

### Never let the splash wait on a cache key that changes by itself

*Observed in the field*

- Why: a query key holding today's date is never on disk on a new day, so the first launch of each day waits for the network.
- Evidence: the first launch of the day was much slower online than with no network at all. The gain after the fix is not measured yet.
- Check: launch with the clock moved one day on, under a slow network. Lift on data already on disk, prefetch tomorrow's key while idle, reserve the late content's space so nothing shifts.

### Cap the update check separately from the update download

*Measured, recent iPhone, few runs*

- Why: if a first run waits for an over-the-air check, a slow network adds up to the whole cap. Local builds have no channel and never wait, which hides it.
- Evidence: the first screen mounted 720 ms after JS start instead of 107 in one run; the hold itself was measured at 539 ms once and 8 ms once.
- Check: test a build with a real channel on a throttled network; log check start, answer and mount. An 800 ms check cap was proposed; its benefit is not verified.

### Register only the native views you render

*Measured, iOS simulator and mid-range Android, `@expo/ui` 57-58*

- Why: Expo module definitions are built during launch, on the JS thread before the first line of your bundle on iOS; a UI kit brings dozens of views.
- Evidence: iOS 61 -> 11 views: launch to home 2603 -> 2373 ms. Android 86 -> 17: `TotalTime` 1860 -> 1738 ms. It needs a patch (on Android, built from source).
- Check: sample launch and count `*.definition()` frames on the JS thread. Exclude unused modules with `expo.autolinking.<platform>.exclude`; the platform list replaces the shared one, so repeat its entries. Guard the view list with a test.

### On Android, legacy view-manager constants cost launch time

*Measured, mid-range Android, New Architecture*

- Why: the first import of `UIManager` runs `getConstants` on every eager view manager, on the JS thread.
- Evidence: turning off `useNativeViewConfigsInBridgelessMode` took `TotalTime` from 1565 to 1434 ms.
- Check: profile from bundle line 1 and look for `BridgelessUIManager`. Every legacy `requireNativeComponent` you render then needs a static view config: fail a test on a new one.

### A smaller Hermes bundle does not mean a faster launch

*Measured, Android release and iOS*

- Why: Hermes maps bytecode and touches only what runs.
- Evidence: -2.7 MB changed Android cold start by nothing measurable; -1.45 MB on iOS gave +12 ms median over 10 pairs, noise.

### Work deferred past the splash lands in your first animation

*Measured, older iPhone (A12)*

- Why: a synchronous system call costs the same later, when motion is on screen.
- Evidence: moving haptic-engine and audio-session setup after the lift gained 100 ms, then caused 30-70 ms hitches in one variant and 350-490 ms in the other. Rejected.
- Check: record frame gaps for the first seconds after the lift, not only the lift time. Untested next step: move the call off the JS and main threads before deferring it.

### Start native crash reporting before React Native, and budget for it

*Measured, iOS simulator, 9 cold launches; crash SDK 8.x*

- Why: a JS-side init cannot report a crash that happens before JS.
- Evidence: a real launch crash reached nobody; native init costs ~130 ms on iOS simulator.
- Check: force a native crash right after init in a test build; the next launch must report it.

### Two redirects to one destination build it twice

*Measured, iOS simulator, expo-router SDK 58, 11 pairs*

- Why: navigation intents are queued; the second `replace` runs after the first destination mounted and recreates it under a new key.
- Evidence: leaving one redirect took the first 3D frame of the first screen from 1439 to 1354 ms median.
- Check: log `useRoute().key` on mount; two keys mean two mounts.

## Storage and network during launch

### Persist the last success, not the current status

*Read in source, TanStack Query persist*

- Why: only `success` queries are saved by default, so a failed refresh removes good data from disk and the next launch waits for the server.
- Check: refresh against a 503, kill, relaunch offline: the old data must show, marked stale. Keep it for network errors, 5xx, 401, 408, 429; let 403 and 404 drop it. A build-tied cache buster also drops the whole blob: keep unsent writes outside it.

### Refresh the access token before it expires

*Measured in a test, 8 parallel launch requests*

- Why: after a pause longer than the token's life, every launch request gets a 401 and goes out twice.
- Evidence: 16 hits on the server before, 8 after, one refresh either way. Also seen: `invalidateQueries` right after a query with `initialData` sent both fetches; pass `{ cancelRefetch: false }`.
- Check: store expiry by the device clock at receipt, refresh when under 30 s remain. Only a rejected refresh ends a session: 5xx, 429 and timeouts must not sign anyone out.
