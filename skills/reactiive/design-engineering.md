# Design Engineering

Building animations in React Native isn't just about making things move. It's about making interfaces feel inevitable.

---

## What Makes an Animation Good

A good animation is invisible. Users don't think "nice animation" — they just feel like the app understood them.

Bad animations call attention to themselves. Good animations disappear into the experience.

The test: can you remove the animation without the interaction feeling broken? If yes, the animation was decoration. If no, it was doing real work.

---

## Feedback Loops

Every touch needs acknowledgment. The gap between tap and response is where trust lives.

```tsx
const panGesture = usePanGesture({
  onBegin: () => {
    // Immediate: user knows they're in control
    scale.set(withSpring(0.96, { duration: 100 }));
  },
  onUpdate: (event) => {
    // Continuous: element follows finger
    translateX.set(event.translationX + context.get().x);
  },
  onFinalize: () => {
    // Resolution: spring back or snap to target
    scale.set(withSpring(1));
  },
});
```

Three phases: acknowledge, track, resolve. Miss any and the interaction feels hollow.

---

## Scale for Touch Feedback

Scale is the most reliable touch feedback in React Native. It's cheap to compute, and users instinctively understand it. Two exceptions: text is drawn once and resampled, so it goes soft while it scales, and a scaled parent can blur a Skia canvas. Fade those instead.

```tsx
const scale = useDerivedValue(() => {
  return withSpring(isPressed.get() ? 0.95 : 1, {
    dampingRatio: 1,
    duration: 150,
  });
});
```

The numbers matter:
- 0.95–0.97 for buttons — subtle, professional
- 0.90–0.93 for cards — more noticeable, confirms drag
- 0.85 or lower — dramatic, use sparingly

---

## Stagger Creates Hierarchy

When multiple elements animate, stagger them. Simultaneous animation is noise. Sequential animation tells a story.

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

The first item leads. The rest follow.

---

## Shared Element Thinking

When navigating between screens, ask: what persists?

If a card opens into a detail view, the card image should morph — not disappear and reappear. This continuity tells users they're going deeper, not somewhere else.

```tsx
// Laid out at full size once, then scaled evenly: no layout work per frame.
// If the aspect ratios differ, clip: unequal scaleX and scaleY stretch the image
const rContainerStyle = useAnimatedStyle(() => ({
  transform: [
    { scale: interpolate(progress.get(), [0, 1], [CARD_WIDTH / SCREEN_WIDTH, 1]) },
  ],
}));
```

Preserve context. Never teleport the user.

---

## Frequency Determines Intensity

Animations users see constantly must be subtle. Animations users see rarely can be expressive.

| Frequency | Intensity | Example |
| --- | --- | --- |
| Every tap | Minimal | Button press scale: 0.97 |
| Every scroll | None or minimal | List item hover states |
| Once per session | Moderate | Pull-to-refresh completion |
| Once ever | Expressive | Onboarding, achievements |

A bouncy achievement animation delights. A bouncy keyboard toggle annoys.

---

## Define Your Animation Language

Pick your springs once. Use them everywhere.

```tsx
// constants/animations.ts
export const SPRING = {
  quick: { dampingRatio: 1, duration: 200 },
  default: { dampingRatio: 1, duration: 300 },
  slow: { dampingRatio: 1, duration: 450 },
  soft: { dampingRatio: 0.95, duration: 350 },
} as const;
```

Now every animation in your app shares the same feel. Consistency is polish.

---

## Interpolate, Don't Switch

Whenever a value changes, interpolate between states instead of jumping.

```tsx
// ✗ Jumpy
const backgroundColor = isActive ? '#007AFF' : '#E5E5EA';

// ✓ Smooth
const backgroundColor = useDerivedValue(() => {
  return withTiming(isActive.get() ? '#007AFF' : '#E5E5EA', {
    duration: 200,
  });
});
```

This applies to colors, sizes, positions, opacities — anything visual.

---

## Haptics Complete the Loop

Animation without haptics is like a movie without sound. The tap isn't fully acknowledged until you feel it.

```tsx
import * as Haptics from 'expo-haptics';

const onPress = () => {
  scale.set(withSpring(0.95));
  Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
};
```

Match intensity to action:
- Light: buttons, toggles
- Medium: selections, confirmations
- Heavy: destructive actions, errors

---

## Anticipation and Follow-Through

Real objects don't start and stop instantly. They wind up and settle.

**Anticipation:** Before moving forward, pull back slightly.

```tsx
// Button press: scale down before action
scale.set(withSequence(
  withTiming(0.95, { duration: 100 }),
  withSpring(1.05, { dampingRatio: 0.5 }),
  withSpring(1, { dampingRatio: 0.8 }),
));
```

**Follow-through:** After stopping, overshoot and settle.

This is why springs feel natural — they have follow-through built in.

---

## Loading States That Breathe

Static loading indicators feel frozen. Animated ones feel alive.

```tsx
const opacity = useDerivedValue(() => {
  return withRepeat(
    withSequence(
      withTiming(0.4, { duration: 800 }),
      withTiming(1, { duration: 800 }),
    ),
    -1, // infinite
    true, // reverse
  );
});
```

Stop the loop when the content arrives or the screen is hidden: on Android one moving view redraws the whole window. Under reduced motion, show the skeleton still.

The pulsing skeleton tells users: "I'm working on it." Static spinners just say: "Wait."

---

## Exit as Important as Enter

Most developers animate entrances and forget exits. But abrupt disappearance is jarring.

```tsx
<Animated.View
  entering={FadeInUp.duration(300)}
  exiting={FadeOutDown.duration(200)}  // Don't forget this
>
  <Toast message={message} />
</Animated.View>
```

Exits can be faster than entrances — users are already moving on. But they must exist.

---

## Test on Device

Animations that feel good in the simulator often feel wrong on device. The frame rate, the touch latency, the haptic feedback — it all changes.

Before shipping:
1. Test on a real device
2. Test on a slower device
3. Test with reduced motion enabled ([reduced-motion.md](reduced-motion.md))
4. Watch someone else use it

What feels obvious to you might confuse someone else.

---

## Key Principles

1. **Acknowledge every touch** — feedback within 100ms
2. **Scale for touch, spring for motion** — the reliable defaults
3. **Stagger creates story** — never animate everything at once
4. **Preserve context** — shared elements over teleportation
5. **Intensity matches frequency** — subtle for common, expressive for rare
6. **Define once, use everywhere** — consistency is polish
7. **Interpolate, don't switch** — smooth beats abrupt
8. **Haptics complete the loop** — touch without feel is incomplete
9. **Exit matters** — don't just fade in, fade out
10. **Test on device** — the simulator lies
