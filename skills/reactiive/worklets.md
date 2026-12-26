# Worklets & Threading

Animations run on the UI thread. The moment they touch JavaScript, they stutter. Understanding this boundary is the difference between smooth and janky.

---

## The UI Thread

React Native has two threads: the JavaScript thread (where your React code runs) and the UI thread (where animations render). Shared values live on the UI thread. That's why they can animate at 60fps without React re-renders.

---

## The 'worklet' Directive

Functions that run on the UI thread must be marked with 'worklet'.

```tsx
const clamp = (value: number, min: number, max: number) => {
  'worklet';
  return Math.min(Math.max(value, min), max);
};
```

You need this when:
- Writing helper functions called from gesture handlers
- Writing functions used inside useDerivedValue
- Writing functions used inside useAnimatedStyle

---

## scheduleOnRN

When you need to call JavaScript from the UI thread, use `scheduleOnRN`. This is required when calling callbacks passed as props.

```tsx
import { scheduleOnRN } from 'react-native-worklets';

const tapGesture = useGestureHandler({
  onEnd: () => {
    'worklet';
    isTouched.set(false);
    if (onPress) scheduleOnRN(onPress);
  },
});
```

Without `scheduleOnRN`, the callback would try to execute on the UI thread and crash.

**Note:** `runOnJS` from Reanimated is deprecated. Use `scheduleOnRN` from `react-native-worklets` instead.

---

## Replacing a Running Animation

Set the new one. A shared value holds one animation at a time, so setting it replaces the old one, and a spring that replaces a spring keeps its velocity if it points toward the new target. Calling `cancelAnimation` first throws that velocity away: use it only to stop a value where it is.

```tsx
useAnimatedReaction(
  () => left.get(),
  (curr, prev) => {
    if (prev !== null && curr !== prev) {
      scale.set(0);
      scale.set(withSpring(1, { dampingRatio: 0.8 }));
    }
  },
);
```

---

## Animation Callbacks

Execute code when an animation finishes.

```tsx
import { scheduleOnRN } from 'react-native-worklets';

translateX.set(withSpring(targetX, config, (finished) => {
  'worklet';
  if (finished) {
    scheduleOnRN(onComplete);
  }
}));
```

The callback receives a boolean indicating whether the animation completed or was interrupted.

---

## Shared Value Operations

Reading and writing shared values (use `.get()` and `.set()` for React Compiler compatibility):

```tsx
// Reading
const current = translateX.get();

// Writing
translateX.set(100);

// Writing with animation
translateX.set(withSpring(100));
```

---

## Common Worklet Utilities

### Clamp

```tsx
import { clamp } from 'react-native-reanimated';

// Built-in, no need to define manually
const clamped = clamp(value, min, max);
```

### Interpolate

```tsx
import { interpolate, Extrapolation } from 'react-native-reanimated';

const scale = interpolate(
  scrollOffset.get(),
  [0, 100, 200],
  [1, 1.5, 1],
  Extrapolation.CLAMP
);
```

---

## The Scroll Handler

Capture scroll events on the UI thread.

```tsx
const scrollHandler = useAnimatedScrollHandler({
  onScroll: (event) => {
    scrollOffset.set(event.contentOffset.x);
  },
});

<Animated.ScrollView onScroll={scrollHandler} />
```

---

## useScrollOffset

A simpler way to track scroll position.

```tsx
const scrollRef = useAnimatedRef<Animated.ScrollView>();
const scrollOffset = useScrollOffset(scrollRef);

<Animated.ScrollView ref={scrollRef}>
  {/* content */}
</Animated.ScrollView>
```

The hook returns a shared value that updates automatically. (`useScrollViewOffset` is its old, deprecated name.)

---

## Clamping Scroll Values

On iOS, scroll views bounce past their bounds. This can cause your interpolations to produce unexpected values.

```tsx
import { clamp } from 'react-native-reanimated';

const rStyle = useAnimatedStyle(() => {
  // Clamp to valid range
  const clampedOffset = clamp(scrollOffset.get(), 0, maxOffset);

  const scale = interpolate(
    clampedOffset,
    inputRange,
    outputRange,
  );

  return { transform: [{ scale }] };
});
```

Always clamp scroll values when they drive visual properties.

---

## measure

Get the layout of a component on the UI thread.

```tsx
import { measure, useAnimatedRef } from 'react-native-reanimated';

const viewRef = useAnimatedRef<View>();

const gesture = useTapGesture({
  onBegin: () => {
    const layout = measure(viewRef);
    if (layout) {
      // layout.x, layout.y, layout.width, layout.height
    }
  },
});

<Animated.View ref={viewRef} />
```

---

## Performance Tips

### Avoid creating functions in callbacks

```tsx
// ✗ Bad: creates function every frame
onUpdate: (event) => {
  const helper = (x) => x * 2;
  translateX.set(helper(event.translationX));
},

// ✓ Good: function defined outside
const double = (x: number) => {
  'worklet';
  return x * 2;
};

onUpdate: (event) => {
  translateX.set(double(event.translationX));
},
```

### Use useDerivedValue for computed values

```tsx
// ✗ Bad: recomputes in useAnimatedStyle
const rStyle = useAnimatedStyle(() => {
  const computed = expensiveCalculation(value.get());
  return { transform: [{ scale: computed }] };
});

// ✓ Good: computes once in derived value
const computed = useDerivedValue(() => {
  return expensiveCalculation(value.get());
});

const rStyle = useAnimatedStyle(() => {
  return { transform: [{ scale: computed.get() }] };
});
```

---

## Traps

- **Capture happens when the worklet is created.** A `const` declared below it is silently `undefined` inside. Declare constants above.
- **Mark helpers of helpers too.** An unmarked function crashes with "Tried to synchronously call a Remote Function". Jest runs worklets inline and stays green. Keep helpers at module level.
- **`withTiming(x)` when the value is already `x` finishes at once.** Do not use it as a clock; use `withDelay`.
- **Return the same style keys in every branch.** A key you stop returning keeps its last value on the native view.
- **Never write a shared value inside the derived value that reads it.** It triggers itself for ever.
- **`scheduleOnRN` passes copies.** Compare ids, not object identity.
- **Two things that move together read one value.** One that follows through a reaction is a frame late.

---

## Key Takeaways

- Animations run on the UI thread, React runs on the JS thread
- Shared values bridge these threads without re-renders
- Use `.get()` and `.set()` for React Compiler compatibility
- Mark UI thread functions with 'worklet'
- Use `scheduleOnRN` from `react-native-worklets` to call JavaScript from the UI thread
- Set a new animation over the old one; `cancelAnimation` only to stop
- Clamp scroll values on iOS to handle bounce
