---
name: react-native-performance
description: Find and fix what makes a React Native app slow - dropped frames, slow screen openings, slow launches, shaders that compile mid-animation, needless renders, app size - with rules mostly measured on release builds, slow Android phones included. Use when an animation stutters, a screen opens late, a launch is slow, Skia or WebGPU hitches the first time, Android lags behind iOS, something works in debug and not in release, or before claiming that a change made anything faster.
---

# React Native Performance

Rules from optimising a real app frame by frame, mostly on a mid-range Android 10 phone from 2019. Every rule says how it is known:

- **measured**: timed on the device class it names;
- **read in source**: seen in the library's code, effect not timed;
- **observed**: seen happen, not timed or not repeated.

Treat the numbers as the size of the effect to look for, not as what your app will gain. Simulator numbers rank causes and nothing more. Unless a rule says otherwise, versions are React Native 0.88, Reanimated 4.7, Worklets 0.13, Skia 3.15 and three 0.185; where the version was not written down at the time, none is given. Some measurements come from an app that also patches its libraries, and the rule says so where it matters.

## The order of work

1. **Reproduce it in a release build, on the slowest phone you support.** Debug builds invent problems (functions compiled on first use) and hide others.
2. **Say which thread is late.** JS, UI, render, or none: if every thread is idle, the wait is in another process, often the shader compiler.
3. **Find what runs in the lost frame** with a trace (Perfetto, Instruments), not by guessing from the code.
4. **Change one thing, and compare it interleaved**: A B B A, medians, spread. If the spreads overlap, nothing changed.
5. **Look for where the cost went.** Work moved out of one moment lands in another, often in the first animation.
6. **Try the reduced-motion path, a first install and a second launch.** Each runs different code.

## Start from the symptom

| What you see | Read first |
| --- | --- |
| An animation drops frames every time | [frames.md](frames.md), the UI thread |
| It drops frames the first time only | [gpu.md](gpu.md), first use |
| A screen opens with a hitch | [frames.md](frames.md), opening a screen |
| Fine on iOS, bad on Android | [platforms.md](platforms.md), then [measuring.md](measuring.md) for the interpreted-build trap |
| A canvas is blank, blurred or a frame late | [gpu.md](gpu.md), drawing |
| Slow launch, or slow only on the first of the day | [launch.md](launch.md) |
| Typing, tabs or lists feel heavy | [renders-and-navigation.md](renders-and-navigation.md) |
| Works in debug, wrong in release | [size-and-release.md](size-and-release.md) |
| "It feels faster" | [measuring.md](measuring.md) |

## The rules that pay most often

1. **A frame has room for one thing.** At 60 Hz the UI thread has 16.7 ms, and the motion needs some of it. Mount, compile, decode and collect garbage before the motion or after it, never during.
2. **Animate transform, opacity and colour.** Anything that affects layout goes through a commit on every frame.
3. **The first draw of anything is slow.** Draw the same thing, in the same format, at the same opacity, where nobody is looking.
4. **Every animated style, gesture and reaction costs at mount.** A row with eight of them, thirty times, is the hitch when the screen opens.
5. **No React render while something moves.** Not even a label.
6. **Stop what cannot be seen.** Loops at rest, scenes in the background, canvases under another screen.
7. **An Android build installed by hand runs interpreted** until its profile is compiled. Do that before you measure.
8. **Work deferred past the splash screen lands in the first animation.** Remove it, or move it off the thread.

## Files

- [measuring.md](measuring.md): what each number counts, and how it misleads
- [frames.md](frames.md): the UI thread, opening a screen, worklets, touch
- [gpu.md](gpu.md): Skia, shader compilation, WebGPU and three.js
- [platforms.md](platforms.md): what only Android does, what only iOS does
- [launch.md](launch.md): from the tap on the icon to the first screen, storage, network
- [renders-and-navigation.md](renders-and-navigation.md): React Compiler, lists, tabs, routers
- [size-and-release.md](size-and-release.md): what to remove, and what breaks only in release

To design the motion itself, use the `reactiive` skill.
