# Reduced Motion

Reduced motion is a design of its own, not the full motion switched off.

---

### Design the reduced branch; the library default is a cut

`ReduceMotion.System` jumps to the end: a fade becomes a cut and progress-driven scenes skip states. Branch yourself, use opacity, and pass `ReduceMotion.Never` to the fade. `withDelay` drops its delay too (read in source). Keep direct manipulation; drop loops, parallax, overshoot.

```ts
const go = (to: number) => { 'worklet';
  return reduced.get() ? withTiming(to, { duration: 150, reduceMotion: ReduceMotion.Never }) : withSpring(to); };
```

### `useReducedMotion()` is read once at app start

Listen to `AccessibilityInfo`'s `reduceMotionChanged` and mirror it in a shared value. Read in source (4.7.1).

### The reduced path must run the same completion

Skipped callbacks left controls invisible; a jump to 1 broke a threshold that waited to be crossed. Observed.

### Opacity 0 does not hide from screen readers

TalkBack read every faded page. Also set `accessibilityElementsHidden` and `importantForAccessibility="no-hide-descendants"`, flipped once. Observed.

---

## Key Takeaways

- Replace movement with a short fade; do not cut
- Drop loops, parallax and overshoot; keep what follows the finger
- Pass `ReduceMotion.Never` to the replacement fade, or the system setting removes it too
- Run the same completion on both paths
- Opacity 0 does not hide anything from a screen reader
