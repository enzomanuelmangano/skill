# Animation Sequences

## Scale on Tap

The simplest animation: scale up when you press, scale back when you release.

```tsx
<Animated.View
  onTouchStart={() => {
    scale.set(withSpring(1.2));
  }}
  onTouchEnd={() => {
    scale.set(withSpring(1));
  }}
  style={[styles.square, rStyle]}
/>
```

Use `withSpring` for transforms — it feels natural because real objects have physics.

---

## Rotate on Release

Every time you release the tap, rotate 90 degrees. Keep track of the rotation and add 90 on each release.

```tsx
const rotate = useSharedValue(0);

const rStyle = useAnimatedStyle(() => ({
  transform: [
    { scale: scale.get() },
    { rotate: `${rotate.get()}deg` },
  ],
}));

// On touch end
rotate.set(withSpring(rotate.get() + 90));
```

Notice something? A square rotated 90° looks identical to its original position. That's why we need the animation — to actually see the rotation happen.

---

## Repeat Animations

What if you want four consecutive rotations? That's where withRepeat comes in.

```tsx
import { withRepeat, withSpring } from 'react-native-reanimated';

// 4 rotations, no reverse
rotate.set(withRepeat(
  withSpring(rotate.get() + 90),
  4,     // number of repetitions
  false  // reverse
));
```

The reverse option changes the behavior: instead of four rotations in the same direction, it alternates back and forth. Usually you want reverse set to false.

---

## Layout Animations

The easiest and most powerful way to animate mounting and unmounting. Three approaches:

- **Entering and Exiting** — Pre-built animations for mount/unmount
- **Keyframes** — Custom animations with full control
- **Layout Transitions** — Automatic animations when items change position

---

## Entering and Exiting

The simplest way to animate a component. Use the entering and exiting props.

```tsx
import Animated, { FadeIn, FadeOut } from 'react-native-reanimated';

const [isVisible, setIsVisible] = useState(true);

{isVisible && (
  <Animated.View
    entering={FadeIn.duration(300)}
    exiting={FadeOut.duration(300)}
    style={styles.square}
  />
)}
```

The key insight: exiting animations are incredibly hard to build manually. Without layout animations, you would need to delay the unmount, run the animation, and only then remove the component. Reanimated handles all of this automatically.

---

## Animation Presets

Reanimated provides many pre-built animations. Each has an **in** variant for entering and an **out** variant for exiting.

```tsx
// Different animation presets
entering={FadeInDown.duration(500)}
entering={FlipInXUp}
entering={RotateInDownLeft}
entering={SlideInRight}

// Chain modifiers
entering={FadeIn.duration(500).delay(100).springify()}
exiting={FadeOut.duration(300)}
```

---

## Keyframe Animations

When you need full control, use Keyframe. Specify a from and to state.

```tsx
import { Keyframe } from 'react-native-reanimated';

const Perspective = 150;

const CustomFlipIn = new Keyframe({
  from: {
    opacity: 0,
    transform: [
      { perspective: Perspective },
      { translateY: 75 },
      { rotateX: '-25deg' },
    ],
  },
  to: {
    opacity: 1,
    transform: [
      { perspective: Perspective },
      { translateY: 0 },
      { rotateX: '0deg' },
    ],
  },
}).duration(250);
```

Critical: you must specify the same properties in both from and to. Reanimated needs matching properties to interpolate between them.

---

## Numeric Keyframes

Use 0-100 for more granular control over intermediate states.

```tsx
const CustomAnimation = new Keyframe({
  0: {
    opacity: 0,
    transform: [{ translateY: 75 }, { rotateX: '-25deg' }],
  },
  70: {
    opacity: 1,
    transform: [{ translateY: 50 }, { rotateX: '0deg' }],
  },
  100: {
    opacity: 1,
    transform: [{ translateY: 0 }, { rotateX: '0deg' }],
  },
});
```

---

## Matching Exit Keyframes

For exiting, reverse the keyframes. Negate translations and rotations.

```tsx
const CustomFlipOut = new Keyframe({
  from: {
    opacity: 1,
    transform: [
      { perspective: Perspective },
      { translateY: 0 },
      { rotateX: '0deg' },
    ],
  },
  to: {
    opacity: 0,
    transform: [
      { perspective: Perspective },
      { translateY: -75 },   // Negative to exit upward
      { rotateX: '25deg' },  // Positive rotation
    ],
  },
}).duration(250);

<Animated.View
  entering={CustomFlipIn}
  exiting={CustomFlipOut}
/>
```

---

## Layout Transitions

Magical for lists. When items are added, removed, or reordered, Reanimated automatically animates them to their new positions.

```tsx
import Animated, {
  FadeIn,
  FadeOut,
  LinearTransition,
} from 'react-native-reanimated';

{ids.map((colorId) => (
  <Animated.View
    key={colorId}
    layout={LinearTransition.springify()}
    entering={FadeIn.duration(250)}
    exiting={FadeOut.duration(250)}
    style={[styles.item, { backgroundColor: colorId }]}
  />
))}
```

The power comes from combining layout transitions with entering and exiting. Items fade in when added, smoothly slide when others are added above them, and fade out when removed.

---

## The Importance of Keys

A critical aspect: use **unique, stable keys**. If keys change between renders, Reanimated cannot track items.

```tsx
// ✗ Wrong: using index as key
{items.map((item, index) => (
  <Animated.View key={index} layout={LinearTransition} />
))}

// ✓ Correct: using unique ID as key
{items.map((item) => (
  <Animated.View key={item.id} layout={LinearTransition} />
))}
```

Using array indices as keys is a common mistake. When you add an item at the beginning, every index shifts, and Reanimated thinks all items are new.

---

## Spring Transitions

The spring effect adds life. It feels more natural because real objects have momentum and overshoot their target before settling.

```tsx
// Linear: smooth and predictable
layout={LinearTransition.duration(300)}

// Spring: bouncy and natural
layout={LinearTransition.springify()}
```

---

## Configuring LinearTransition.springify()

Chain spring parameters to control the feel. Use physics-based parameters for layout transitions.

```tsx
import { LinearTransition } from 'react-native-reanimated';

// Default spring
layout={LinearTransition.springify()}

// Snappy, responsive feel
const SnappyLayout = LinearTransition.springify()
  .mass(0.3)
  .damping(20)
  .stiffness(250);

// Smooth, gentle transitions
const SmoothLayout = LinearTransition.springify()
  .mass(1)
  .damping(20)
  .stiffness(120);

// For composable text and character animations
const TextLayout = LinearTransition.springify()
  .mass(0.4)
  .damping(12)
  .stiffness(100);
```

### Common Configurations

| Use Case | mass | damping | stiffness |
| --- | --- | --- | --- |
| Buttons, controls | 0.3 | 20 | 250 |
| Lists, cards | 1 | 20 | 120 |
| Text animations | 0.4 | 12 | 100 |
| Checkboxes | 1 | 30 | 250 |

### Combining with pressto

PressableScale supports layout transitions directly.

```tsx
import { PressableScale } from 'pressto';
import { LinearTransition } from 'react-native-reanimated';

<PressableScale
  onPress={handlePress}
  layout={LinearTransition.springify()}
>
  <Animated.View style={styles.button}>
    <Text>Submit</Text>
  </Animated.View>
</PressableScale>
```

When the button's content changes size (loading state, text change), it animates smoothly instead of jumping.

---

## Staggered List Entrance

Delay each item's entrance based on its index.

```tsx
{items.map((item, index) => (
  <Animated.View
    key={item.id}
    entering={FadeInDown.delay(index * 50).springify()}
  >
    <ListItem item={item} />
  </Animated.View>
))}
```

50ms per item is a good starting point. Shorter feels rushed, longer feels slow.

---

## withSequence

Chain animations in sequence.

```tsx
import { withSequence, withTiming, withSpring } from 'react-native-reanimated';

// Anticipation → overshoot → settle
scale.set(withSequence(
  withTiming(0.95, { duration: 100 }),
  withSpring(1.05, { dampingRatio: 0.5 }),
  withSpring(1, { dampingRatio: 0.8 }),
));
```

Real objects don't start and stop instantly. They wind up and settle.

---

## withRepeat

Repeat animations infinitely or a set number of times.

```tsx
import { withRepeat, withTiming } from 'react-native-reanimated';

// Infinite pulse
opacity.set(withRepeat(
  withSequence(
    withTiming(0.4, { duration: 800 }),
    withTiming(1, { duration: 800 }),
  ),
  -1,   // -1 = infinite
  true  // reverse
));

// 4 rotations, no reverse
rotate.set(withRepeat(
  withSpring(rotate.get() + 90),
  4,
  false
));
```
