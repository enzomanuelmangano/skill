# Gesture Patterns

## Touchable Feedback with pressto

Every tap needs feedback. Without it, users don't know if their touch registered. The pressto library provides animated touchables that feel right out of the box.

### PressableScale

The most common pattern. Scale down on press, scale back on release.

```tsx
import { PressableScale } from 'pressto';

<PressableScale onPress={handlePress}>
  <View style={styles.button}>
    <Text>Tap me</Text>
  </View>
</PressableScale>
```

### PressableOpacity

Fade on press. Use for secondary actions or when scale feels too heavy.

```tsx
import { PressableOpacity } from 'pressto';

<PressableOpacity onPress={handlePress}>
  <Text style={styles.link}>Learn more</Text>
</PressableOpacity>
```

### Global Haptic Feedback

Configure haptics for all pressables at the root of your app.

```tsx
import { PressablesConfig } from 'pressto';
import * as Haptics from 'expo-haptics';

<PressablesConfig
  globalHandlers={{
    onPress: () => {
      Haptics.selectionAsync();
    },
  }}
  defaultProps={{ rippleColor: 'transparent' }}
>
  {children}
</PressablesConfig>
```

Every PressableScale and PressableOpacity in your app now triggers haptic feedback automatically.

### Custom Animated Pressables

Create fully custom press animations with createAnimatedPressable. The progress value goes from 0 (idle) to 1 (pressed).

```tsx
import { createAnimatedPressable } from 'pressto';
import { interpolateColor } from 'react-native-reanimated';

const HighlightButton = createAnimatedPressable(progress => {
  'worklet';
  return {
    backgroundColor: interpolateColor(
      progress,
      [0, 1],
      ['#ffffff00', '#bababa9b']
    ),
    borderRadius: 8,
  };
});

// Use it like any other pressable
<HighlightButton onPress={handlePress}>
  <Text>Confirm</Text>
</HighlightButton>
```

### Why pressto?

- **Consistent feel** — Same animation curves across all touchables
- **Haptic integration** — Global handlers for feedback
- **Animated by default** — No manual shared values needed
- **Layout animation support** — Works with LinearTransition

---

## Setting Up the Pan Gesture

The examples use the hooks of Gesture Handler 3. The builder (`Gesture.Pan().onUpdate(...)`) is deprecated there; on Gesture Handler 2 it is the only API, with `onStart` and `onEnd` where the hooks have `onActivate` and `onDeactivate`.

Wrap your view with GestureDetector and define a gesture with `usePanGesture`. The onUpdate callback gives you translationX and translationY values.

```tsx
import { GestureDetector, usePanGesture } from 'react-native-gesture-handler';

const translateX = useSharedValue(0);
const translateY = useSharedValue(0);

const panGesture = usePanGesture({
  onUpdate: (event) => {
    translateX.set(event.translationX);
    translateY.set(event.translationY);
  },
});

const rStyle = useAnimatedStyle(() => ({
  transform: [
    { translateX: translateX.get() },
    { translateY: translateY.get() },
  ],
}));

return (
  <GestureDetector gesture={panGesture}>
    <Animated.View style={[styles.square, rStyle]} />
  </GestureDetector>
);
```

---

## The Context Problem

There's a catch: if you drag the square, release it, then drag again — it jumps back to the start. That's because translationX and translationY reset to zero on every new gesture.

The solution is to use a **context** — a shared value that stores the previous position. On gesture begin, save the current position. On update, add the translation to that saved position.

```tsx
const translateX = useSharedValue(0);
const translateY = useSharedValue(0);
const context = useSharedValue({ x: 0, y: 0 });

const panGesture = usePanGesture({
  onBegin: () => {
    context.set({ x: translateX.get(), y: translateY.get() });
  },
  onUpdate: (event) => {
    translateX.set(event.translationX + context.get().x);
    translateY.set(event.translationY + context.get().y);
  },
});
```

---

## Tracking Drag State

Track whether the user is currently dragging with a shared value. Use it to derive visual changes like scale and rotation.

```tsx
const isDragging = useSharedValue(false);

const panGesture = usePanGesture({
  onBegin: () => {
    isDragging.set(true);
    context.set({ x: translateX.get(), y: translateY.get() });
  },
  onUpdate: (event) => {
    translateX.set(event.translationX + context.get().x);
    translateY.set(event.translationY + context.get().y);
  },
  onFinalize: () => {
    isDragging.set(false);
  },
});

const rotate = useDerivedValue(() => {
  return withSpring(isDragging.get() ? '45deg' : '0deg');
});

const scale = useDerivedValue(() => {
  return withSpring(isDragging.get() ? 0.9 : 1);
});
```

---

## The Tap Gesture

Use `useTapGesture` for tap interactions. The onBegin callback gives you the x and y coordinates of the tap.

```tsx
const CIRCLE_RADIUS = 30;

const left = useSharedValue(0);
const top = useSharedValue(0);

const tapGesture = useTapGesture({
  onBegin: (event) => {
    // Subtract radius to center the circle on the tap point
    left.set(event.x - CIRCLE_RADIUS);
    top.set(event.y - CIRCLE_RADIUS);
  },
});
```

---

## Storing Previous Position

To show where the previous tap was, store the position before updating it.

```tsx
const left = useSharedValue(0);
const top = useSharedValue(0);
const previousLeft = useSharedValue(0);
const previousTop = useSharedValue(0);

const tapGesture = useTapGesture({
  onBegin: (event) => {
    // Save current as previous BEFORE updating
    previousLeft.set(left.get());
    previousTop.set(top.get());

    // Then update current
    left.set(event.x - CIRCLE_RADIUS);
    top.set(event.y - CIRCLE_RADIUS);
  },
});
```

---

## Animating Position Changes

Wrap the position with withTiming to create a smooth following animation.

```tsx
const animatedLeft = useDerivedValue(() => {
  return withTiming(left.get(), {
    duration: 1000,
    easing: Easing.inOut(Easing.quad),
  });
});

const animatedTop = useDerivedValue(() => {
  return withTiming(top.get(), {
    duration: 1000,
    easing: Easing.inOut(Easing.quad),
  });
});

// Translate, do not animate left and top: those are layout props, and each
// frame would go through a layout commit
const rMagicCircleStyle = useAnimatedStyle(() => ({
  transform: [
    { translateX: animatedLeft.get() },
    { translateY: animatedTop.get() },
  ],
}));
```

Whenever left changes instantly, animatedLeft smoothly animates to match it. The easing curve Easing.inOut(Easing.quad) gives it that satisfying acceleration and deceleration.

---

## Triggering Animations on Change

Use useAnimatedReaction to trigger animations when values change.

```tsx
const scale = useSharedValue(0);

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

`prev` is `null` on the first run, so the check skips the mount. Always compare with `prev`: without it the reaction runs on every frame its inputs change. There is no need for `cancelAnimation`: setting a shared value replaces the running animation. Here `scale.set(0)` restarts from rest; a spring set directly over a running spring keeps its velocity, if it points toward the new target.

---

## Spring Snap Back

Use withSpring in onFinalize to snap back to the origin with physics.

```tsx
const panGesture = usePanGesture({
  onBegin: () => {
    context.set({ x: translateX.get(), y: translateY.get() });
  },
  onUpdate: (event) => {
    translateX.set(event.translationX + context.get().x);
    translateY.set(event.translationY + context.get().y);
  },
  onFinalize: () => {
    translateX.set(withSpring(0));
    translateY.set(withSpring(0));
  },
});
```

---

## Velocity-Aware Springs

Pass the gesture velocity into the spring for natural momentum.

Since Reanimated 4.4 (and 4.3.4), a velocity that points away from the target is ignored: the spring starts from rest. Earlier 4.x versions keep it, so the spring first carries on in that direction.

```tsx
onDeactivate: (event) => {
  translateX.set(withSpring(0, { velocity: event.velocityX }));
  translateY.set(withSpring(0, { velocity: event.velocityY }));
},
```

---

## Complete Pan Gesture Example

```tsx
const App = () => {
  const translateX = useSharedValue(0);
  const translateY = useSharedValue(0);
  const context = useSharedValue({ x: 0, y: 0 });
  const isDragging = useSharedValue(false);

  const panGesture = usePanGesture({
    onBegin: () => {
      isDragging.set(true);
      context.set({ x: translateX.get(), y: translateY.get() });
    },
    onUpdate: (event) => {
      translateX.set(event.translationX + context.get().x);
      translateY.set(event.translationY + context.get().y);
    },
    onFinalize: () => {
      isDragging.set(false);
    },
  });

  const rotate = useDerivedValue(() => {
    return withSpring(isDragging.get() ? '45deg' : '0deg');
  });

  const scale = useDerivedValue(() => {
    return withSpring(isDragging.get() ? 0.9 : 1);
  });

  const rStyle = useAnimatedStyle(() => ({
    transform: [
      { translateX: translateX.get() },
      { translateY: translateY.get() },
      { scale: scale.get() },
      { rotate: rotate.get() },
    ],
  }));

  return (
    <GestureDetector gesture={panGesture}>
      <Animated.View style={[styles.square, rStyle]} />
    </GestureDetector>
  );
};
```
