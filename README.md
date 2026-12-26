# React Native skills

Two skills for coding agents:

- **reactiive**: animation craft. Patterns for Reanimated 4, Gesture Handler 3 and Skia 3 that make mobile interfaces feel alive.
- **react-native-performance**: find and fix dropped frames, slow screens, slow launches and mid-animation shader compiles, with rules mostly measured on release builds and slow Android phones.

## Install

```bash
npx skills add enzomanuelmangano/skill
```

## reactiive

### The Fundamentals
- **The Recipe** — shared value, animated style, Animated.View
- **The Four Hooks** — useSharedValue, useAnimatedStyle, useDerivedValue, useAnimatedReaction
- **Common Mistakes** — transform order, key stability, iOS bounce, timing vs spring

### Motion
- **Springs** — dampingRatio (0.95-1), velocity, physics-based config
- **Easings** — Easing.out for entrances, Easing.in for exits
- **Layout Animations** — entering, exiting, keyframes, LinearTransition.springify()

### Interaction
- **Gestures** — pan, tap, context pattern
- **pressto** — PressableScale, PressableOpacity, global haptics
- **Scroll Animations** — parallax, progress indicators, interpolate

### Advanced
- **Skia** — Canvas, shaders, blur, path animations, bezier curves
- **Shared Transitions** — morph elements between screens
- **Text Animations** — ReText, AnimateableText, Skia Text

### Philosophy
- **Functional vs Memorable** — confirm touches, then surprise
- **Design Engineering** — feedback loops, stagger, consistency
- **Reduced Motion** — the other half of every animation

## react-native-performance

- **Measuring** — what each number counts, and how it misleads
- **Frames** — the UI thread, opening a screen, worklets, touch
- **GPU** — Skia, first-use shader compilation, WebGPU and three.js
- **Platforms** — what only Android does, what only iOS does
- **Launch** — from the icon to the first screen, storage, network
- **Renders and navigation** — React Compiler, lists, tabs, routers
- **Size and release** — what to remove, and what breaks only in release

