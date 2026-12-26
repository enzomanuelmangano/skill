# Scroll Animations

Scroll position is the input for some of the most satisfying animations. Track it on the UI thread and derive everything else.

---

## useScrollOffset

The simplest way to track scroll position. Returns a shared value that updates automatically.

```tsx
import { useAnimatedRef, useScrollOffset } from 'react-native-reanimated';

const scrollRef = useAnimatedRef<Animated.ScrollView>();
const scrollOffset = useScrollOffset(scrollRef);

<Animated.ScrollView ref={scrollRef} horizontal>
  {items.map((item, index) => (
    <ListItem scrollOffset={scrollOffset} index={index} />
  ))}
</Animated.ScrollView>
```

---

## useAnimatedScrollHandler

For more control, use the scroll handler. Access content offset, content size, and layout measurements.

```tsx
import { useAnimatedScrollHandler, clamp } from 'react-native-reanimated';

const progress = useSharedValue(0);
const scrollHeight = useSharedValue(0);

const onScroll = useAnimatedScrollHandler({
  onScroll: event => {
    progress.set(clamp(
      event.contentOffset.y / (event.contentSize.height - scrollHeight.get()),
      0,
      1
    ));
  },
});

<Animated.ScrollView
  onScroll={onScroll}
  onLayout={e => {
    scrollHeight.set(e.nativeEvent.layout.height);
  }}
>
```

---

## Why Clamping Matters

On iOS, scroll views bounce past their boundaries. Without clamping, progress can go negative at the top or exceed 1 at the bottom.

```tsx
import { clamp } from 'react-native-reanimated';

// Raw progress can be < 0 or > 1 during bounce
const rawProgress = offset / maxOffset;

// Clamped progress stays in valid range
progress.set(clamp(rawProgress, 0, 1));
```

---

## Deriving State from Progress

Rather than complex conditionals everywhere, derive a state value from progress.

```tsx
const state = useDerivedValue(() => {
  if (progress.get() === 0) return 'idle';
  if (progress.get() === 1) return 'end';
  return 'expanded';
});

// Use state to drive UI changes
const rStyle = useAnimatedStyle(() => ({
  transform: [{ scale: withTiming(state.get() === 'expanded' ? 1 : 0.8) }],
  opacity: withTiming(state.get() === 'idle' ? 1 : 0),
}));
```

---

## The Parallax Effect

Move elements at different speeds to create depth. When the user scrolls in one direction, the image shifts in the opposite direction.

```tsx
const rImageStyle = useAnimatedStyle(() => {
  const translateX = interpolate(
    scrollOffset.get(),
    inputRange,
    [-SCREEN_WIDTH / 2, 0, SCREEN_WIDTH / 2]
  );

  return {
    transform: [{ scale: 1.7 }, { translateX }],
  };
});
```

Scale the image by 1.7 — this ensures there's enough image content to shift without revealing empty space at the edges.

---

## The Input Range Pattern

Each item in a list needs its own input range based on its index.

```tsx
const inputRange = [
  itemWidth * (index - 1),  // previous item position
  itemWidth * index,        // current item centered
  itemWidth * (index + 1),  // next item position
];

const rStyle = useAnimatedStyle(() => {
  const scale = interpolate(
    scrollOffset.get(),
    inputRange,
    [1, 1.05, 1]  // centered item gets 5% scale boost
  );

  return { transform: [{ scale }] };
});
```

---

## Common Bug: Item Width vs Image Width

The input range must use the **item container width** (image + padding), not just the image width.

```tsx
// ✗ Wrong: using image width
const inputRange = [imageWidth * (index - 1), ...];

// ✓ Correct: using container width (image + padding)
const itemWidth = imageWidth + padding * 2;
const inputRange = [itemWidth * (index - 1), ...];
```

If you use the image width instead, your calculations drift further off with each item.

---

## Scroll to Position

Use a ref to programmatically scroll.

```tsx
const scrollRef = useRef<Animated.ScrollView>(null);

const scrollToTop = () => {
  scrollRef.current?.scrollTo({ y: 0 });
};

const scrollToIndex = (index: number) => {
  scrollRef.current?.scrollTo({ x: index * itemWidth });
};
```

---

## Progress Bar from Scroll

Slide a full-width bar inside a clipping track. Animating `width` would run a layout commit on every scroll frame.

```tsx
const rProgressBarStyle = useAnimatedStyle(() => ({
  transform: [{ translateX: (progress.get() - 1) * trackWidth }],
}));

<View style={[styles.track, { width: trackWidth, overflow: 'hidden' }]}>
  <Animated.View style={[styles.progressBar, rProgressBarStyle]} />
</View>
```
