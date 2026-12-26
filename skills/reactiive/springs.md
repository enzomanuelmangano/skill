# Spring Animations

Springs are physics simulations. Understanding the physics helps you craft better motion.

---

## The Physics

A spring follows Hooke's Law: force is proportional to displacement.

When you pull a spring and release it, it doesn't snap back instantly. It overshoots, oscillates, and gradually settles. This is exactly what makes spring animations feel natural — they match how objects move in the real world.

Three forces are at play:

1. **Stiffness** — How strong the spring pulls back toward equilibrium
2. **Mass** — How heavy the object feels (affects acceleration)
3. **Damping** — The friction that slows and eventually stops the oscillation

Without damping, a spring would bounce forever.

---

## Damping States

The damping ratio determines how the spring settles:

### Underdamped (dampingRatio < 1)

The spring overshoots and oscillates before settling. The lower the value, the bouncier the animation.

```tsx
// Very bouncy
withSpring(1, { dampingRatio: 0.4 });

// Subtle bounce
withSpring(1, { dampingRatio: 0.8 });
```

### Critically Damped (dampingRatio = 1)

The fastest possible settling without any overshoot. The spring goes directly to its target.

```tsx
// No bounce, precise landing
withSpring(targetX, { dampingRatio: 1 });
```

### Overdamped (dampingRatio > 1)

Slower than critically damped, no overshoot. Feels sluggish and heavy — rarely what you want.

```tsx
// Sluggish, avoid this
withSpring(1, { dampingRatio: 1.5 });
```

---

## Choosing dampingRatio

Stay between 0.95 and 1 for professional UI.

| Context | dampingRatio | Why |
| --- | --- | --- |
| Default | 1.0 | Clean, no overshoot |
| Softer feel | 0.95 - 0.98 | Barely perceptible ease |
| Intentionally bouncy | < 0.95 | Only when you want visible bounce |

Go below 0.95 only for intentional effects like celebrations or playful UI.

---

## Duration-Based Configuration

The easier way to configure springs. You control:

- **duration** — Perceptual duration in milliseconds (actual duration is ~1.5x this value)
- **dampingRatio** — Bounciness (default: 1)

```tsx
withSpring(targetValue, {
  duration: 400,
  dampingRatio: 0.7,
});
```

This is more intuitive for UI work because you think in terms of "how long should this feel" rather than physics constants.

---

## Physics-Based Configuration

Direct control over the physics simulation:

- **mass** — Weight of the object (default: 4)
- **stiffness** — Spring tension (default: 900)
- **damping** — Friction (default: 120)

These are the defaults of Reanimated 4, and together they are critically damped. Reanimated 3 had 1 / 100 / 10, which bounces; the exported `Reanimated3DefaultSpringConfig` brings it back. Set the three together. `{ mass: 0.5 }` alone keeps the other two and gives an overdamped, sluggish spring, not a lighter one.

```tsx
withSpring(targetValue, {
  mass: 1,
  stiffness: 100,
  damping: 10,
});
```

Higher stiffness = faster, snappier animation.
Higher damping = less bounce, faster settling.
Higher mass = slower response, more inertia.

---

## Velocity Continuation

The most important spring parameter after dampingRatio. When a gesture ends, pass its velocity to create seamless motion.

```tsx
const panGesture = usePanGesture({
  onDeactivate: (event) => {
    translateX.set(withSpring(0, {
      velocity: event.velocityX,
      dampingRatio: 1,
    }));
    translateY.set(withSpring(0, {
      velocity: event.velocityY,
      dampingRatio: 1,
    }));
  },
});
```

Without velocity, the animation restarts from zero speed — disconnected from the gesture.

Since Reanimated 4.4 (and 4.3.4), a velocity that points away from the target is ignored: the spring starts from rest. Earlier 4.x versions keep it, so the spring first carries on in that direction.

---

## Clamping

Prevent the spring from overshooting specific bounds.

```tsx
withSpring(targetX, {
  dampingRatio: 0.6,
  clamp: { min: 0, max: 200 },
});
```

Useful for:
- Preventing negative values
- Keeping elements within screen bounds
- Constraining sliders

---

## Common Patterns

### Snap to Nearest Point

```tsx
const snapPoints = [0, 100, 200];

onDeactivate: (event) => {
  const nearest = snapPoints.reduce((prev, curr) =>
    Math.abs(curr - translateX.get()) < Math.abs(prev - translateX.get()) ? curr : prev
  );

  translateX.set(withSpring(nearest, {
    velocity: event.velocityX,
    dampingRatio: 1,
  }));
},
```

### Scale on Press

```tsx
const scale = useDerivedValue(() => {
  return withSpring(isPressed.get() ? 0.95 : 1, {
    dampingRatio: 1,
  });
});
```

### Entrance Animation

```tsx
useEffect(() => {
  translateY.set(withSpring(0, {
    duration: 500,
    dampingRatio: 1,
  }));
}, []);

// Initial value
const translateY = useSharedValue(100);
```

---

## Performance Notes

Springs are computed on the UI thread — they don't block JavaScript. However:

- Avoid creating new spring configs inside callbacks
- Reuse config objects when possible
- Set the new spring straight over the old one: it inherits velocity that points toward the new target, which `cancelAnimation` would throw away

```tsx
// ✓ Good: config outside
const SPRING_CONFIG = { dampingRatio: 0.7, duration: 400 };

onFinalize: () => {
  translateX.set(withSpring(0, SPRING_CONFIG));
},
```

---

## Key Takeaways

- Springs feel natural because they simulate real physics
- Keep dampingRatio between 0.95 and 1 for professional UI
- Use duration-based config for UI work, physics-based for simulations
- Always pass velocity when ending gestures
- Below 0.95 is intentional — only for celebrations or playful effects
