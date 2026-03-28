# Easing Functions

Easing defines *how* a timing animation progresses. Use easings with `withTiming` for **static properties only** (opacity, colors).

For transforms (scale, translate, rotate), use `withSpring` instead.

For interactive visualization, see [easings.dev](https://www.easings.dev/).

---

## The Rule

| Property Type | Animation | Example |
| --- | --- | --- |
| **Transforms** | `withSpring` | scale, translateX, translateY, rotate |
| **Static** | `withTiming` + easing | opacity, backgroundColor, color |

```tsx
// ✓ Transforms use springs
scale.set(withSpring(1.2));
translateY.set(withSpring(0));

// ✓ Static properties use timing with easing
opacity.set(withTiming(1, {
  duration: 200,
  easing: Easing.out(Easing.quad),
}));
```

---

## Easing Modifiers

Three modifiers transform any base easing:

| Modifier | Behavior | Use Case |
| --- | --- | --- |
| `Easing.in(fn)` | Starts slow, ends fast | Fading out |
| `Easing.out(fn)` | Starts fast, ends slow | Fading in |
| `Easing.inOut(fn)` | Slow at both ends | Looping |

```tsx
// Fade in: fast start, gentle landing
opacity.set(withTiming(1, {
  duration: 200,
  easing: Easing.out(Easing.quad),
}));

// Fade out: gentle start, fast exit
opacity.set(withTiming(0, {
  duration: 150,
  easing: Easing.in(Easing.quad),
}));
```

---

## Base Easing Functions

From gentle to aggressive:

| Function | Feel |
| --- | --- |
| `Easing.linear` | Mechanical |
| `Easing.quad` | Subtle, natural |
| `Easing.cubic` | Smooth |
| `Easing.quart` | Snappy |
| `Easing.exp` | Dramatic |

For opacity and color transitions, `Easing.quad` or `Easing.cubic` work well.

---

## Layout Animations with Easing

Layout animations (entering/exiting) use easing because they handle opacity and position together:

```tsx
// FadeIn uses timing internally
entering={FadeIn.duration(300).easing(Easing.out(Easing.cubic))}

// FadeOut uses timing internally
exiting={FadeOut.duration(200).easing(Easing.in(Easing.cubic))}
```

---

## Custom Bezier Curves

Define your own easing with `Easing.bezier`:

```tsx
const customEase = Easing.bezier(0.16, 1, 0.3, 1);

opacity.set(withTiming(1, {
  duration: 300,
  easing: customEase,
}));
```

Visualize curves at [cubic-bezier.com](https://cubic-bezier.com/).

---

## Common Recipes

### Fade In

```tsx
opacity.set(withTiming(1, {
  duration: 200,
  easing: Easing.out(Easing.quad),
}));
```

### Fade Out

```tsx
opacity.set(withTiming(0, {
  duration: 150,
  easing: Easing.in(Easing.quad),
}));
```

### Color Transition

```tsx
backgroundColor.set(withTiming('#ff0000', {
  duration: 300,
  easing: Easing.inOut(Easing.cubic),
}));
```

### Shimmer/Pulse Opacity

```tsx
opacity.set(withRepeat(
  withSequence(
    withTiming(0.4, { duration: 800, easing: Easing.inOut(Easing.quad) }),
    withTiming(1, { duration: 800, easing: Easing.inOut(Easing.quad) }),
  ),
  -1,
  true,
));
```

---

## Key Takeaways

- Use `withTiming` + easing for opacity and colors only
- Use `withSpring` for all transforms (scale, translate, rotate)
- `Easing.out` for appearing, `Easing.in` for disappearing
- `Easing.quad` is subtle, `Easing.cubic` is smooth
- Layout animations (entering/exiting) are the exception — they handle both
