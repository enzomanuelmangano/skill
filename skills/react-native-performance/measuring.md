# Measuring

Most performance work that fails, fails here: a debug build, one run, or a metric that counts something else.

### Judge speed on a release bundle only

*Measured, iOS simulator, Hermes*

- Why: dev Hermes compiles each function on first use, so every first visit to a screen pays compilation that release bytecode does not.
- Evidence: first open of a tab had a 170 ms blank in dev, none in release (~270 vs 117 ms to fully drawn). A JS profile that is "94% [root]" was the Hermes compiler: a JS sampler cannot see it.
- Check: `npx expo start --no-dev --minify`, or a Release build; use a native profiler and look for `hermes::` compile frames.

### A sideloaded Android build runs interpreted: install the compiled profile first

*Measured, mid-range Android and budget Android*

- Why: adb and tester installs do not apply the embedded baseline profile at install; Android 10 compiles it only in an idle, charging maintenance job.
- Evidence: mid-range Android, one screen push: 76% of main-thread samples interpreted, 3.38G cycles; compiled 7%, 1.69G. Launch cost ~0.6-0.7 s on mid-range Android, ~0.15 s on budget Android.
- Check: `adb install-multiple app.apk app.dm` with the `.dm` Gradle leaves in `outputs/apk/release/baselineProfiles/` (`1/` for Android 9-11, `0/` for 12+; the wrong one is ignored silently). Or launch once, wait for logcat `ProfileInstaller: Installing profile`, then `adb shell cmd package compile -f -m speed-profile <pkg>`. Compiling before that launch does nothing; `-m speed` flatters. Trust samples (`art::interpreter::Execute`), not the dexopt status.

### Ship your app's own baseline profile and record it again regularly

*Measured, mid-range Android, store-like install, 12 cold launches each*

- Why: rules for old code are ignored, new code has none.
- Evidence: re-recorded after two months of new code: `TotalTime` median 1475 -> 1249 ms; JIT work in the first launch 292-335 -> 54-104 ms. A noisier round showed 50-230 ms; one earlier refresh gave no measurable gain.
- Check: `adb shell cmd package dump-profiles <pkg>`; record from a build without R8, or the names are obfuscated.

### Compare interleaved pairs, report medians and spread

*Measured, iOS simulator and phones*

- Why: machine load, heat and clock caps drift during a session; one block of A then one of B measures the drift.
- Evidence: Debug render times doubled (44 -> 108 ms) because other simulators ran; repeated fresh installs heated an older iPhone until one phase went 2.5 -> 5.9 s in 8 rounds; video of 4 launches per build (spread 2.7-4.5 s) could not resolve 200 ms.
- Check: order ABBA, drop a warm-up, cool down between rounds, publish n, median, spread. Overlapping spreads mean "no change". Reinstall both variants each run: the first iOS launch after an install does extra dyld work (~250 samples vs ~16 on iOS simulator).

### Never anchor a timing on an event your change moves

*Measured, older iPhone (A12), n=11 per side*

- Evidence: a warm-up made JS start earlier (849 -> 680 ms) but the splash lifted later (2093 -> 2188 ms).
- Check: anchor on process start or on a native `+load` timestamp on a steady clock; judge the last user-visible mark, not an inner one.

### Write down where a launch metric starts and stops, then segment it

*Observed in the field; metric read in source, `expo-app-metrics` 58*

- Why: that TTI starts at the first `onResume` (Android) or `didFinishLaunching` (iOS), so process start is missing; prewarmed iOS launches are not reported. `am start -W` is another interval.
- Check: split launches by the same install's previous one: first of the day, later that day, first after an update, offline.

### "The pixels stopped moving" measures animation, not readiness

*Measured, iOS simulator, 30 fps video*

- Evidence: a push "settled" at ~1967 ms only because a chart draws itself in.
- Check: use a pop to an already mounted screen as the control (367-400 ms there): it mounts nothing. A push that equals it has no content cost left to remove.

### A gap in a screen recording is a stall only with motion on both sides

*Measured, iOS simulator*

- Why: recorders use a variable frame rate and skip unchanged frames.
- Evidence: this test refuted three reported stalls (1 s, 450 ms, 103-162 ms).
- Check: diff frames and require changed pixels closely spaced before and after the gap; validate on a clip with 150 ms cut out.

### Measure what the measuring tool costs

*Measured, iOS simulator and mid-range Android*

- Evidence: Android `screenrecord` moved `TotalTime` from 1.44-1.87 to 2.1-2.5 s; attaching `sample` at launch moved JS start from 1.3 to 4.2 s.
- Check: launch from the profiler instead of attaching: `xcrun xctrace record --template 'Time Profiler' --device <udid> --launch -- <app>`. If every thread is idle, the wait is in another process (often the shader compiler).

### Compare CPU cycles, not CPU percent

*Measured, mid-range Android; Mac host for iOS simulator*

- Why: with less work the governor lowers the clock, and the share stays the same.
- Evidence: two builds with equal instruction counts read 20% apart in `ps`; `top` gave 4-14% for one idle screen.
- Check: Perfetto with `sched` + `cpufreq`, sum run time x clock per thread; or `simpleperf stat`. On a simulator read `ri_instructions` from `proc_pid_rusage`.

### Count frames that reached the glass

*Measured, mid-range Android*

- Why: `gfxinfo` calls a frame janky when it took over 16 ms end to end, but several are in flight and most are shown on time. Motion drawn only by Skia reports 0 frames.
- Check: `adb shell dumpsys SurfaceFlinger --latency '<window>'` each second (it keeps 128 frames), second column: late = 1.5 refresh periods or more after the previous one. Ignore gaps where nothing moves.

### Use footprint for memory, and no allocation numbers from Debug

*Measured, iOS simulator; React 19*

- Why: RSS misses compressed and GPU memory; dev React makes an Error per element for owner stacks.
- Evidence: 395 MB RSS against 1,629 MB footprint in one process; one dev screen "allocated" 167.6 MB.
- Check: `footprint <pid>` before, after, and after a pause, 3-4 rounds: returns = transient, plateau = cache, climbs every round = leak. In Release read `HermesInternal.getInstrumentedStats()`.

### A/B JavaScript by swapping the bundle in one release shell

*Method used for the measurements here, iOS simulator and Android*

- Why: minutes, not a native build, and identical native code.
- Check: `npx expo export:embed --platform ios --dev false --entry-file <entry> --bundle-output main.js --assets-dest out`, then the shell's own `hermesc -emit-binary -O -out main.jsbundle main.js` (bytecode versions must match). Delete the app's `Library/Application Support/.expo-internal`, or the updates library runs an older bundle. `cmp` the two bundles first: identical A and B has happened.
