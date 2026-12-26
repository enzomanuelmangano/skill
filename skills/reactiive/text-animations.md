# Animated Text

Text animations seem trivial, but you need the right tool. The naive approach — useState — re-renders the component dozens of times just to show a transition from 15 to 87.

The goal: migrate from React state to **shared values**. With shared values, the animation runs entirely on the UI thread — no re-renders.

---

## The Problem

You can't pass a shared value as a child to a React Native Text component:

```tsx
// ✗ Won't work: Text doesn't update
const count = useSharedValue(0);

<Text>{count.get()}</Text>
```

The text won't update because there's no re-render to pick up the new value.

---

## ReText from Redash

The simplest solution. ReText uses TextInput internally, which accepts a value prop.

```tsx
import { useDerivedValue, useSharedValue, withTiming } from 'react-native-reanimated';
import { ReText } from 'react-native-redash';

const App = () => {
  const count = useSharedValue(0);

  const countString = useDerivedValue(() => {
    return Math.floor(count.get()).toString();
  });

  return <ReText style={styles.count} text={countString} />;
};
```

**Pros:** Works with Expo Go. Simple setup.

**Cons:** Loses some Text-specific props. Occasional flickering with fast transitions.

---

## Animateable Text

A fork of React Native's Text that supports shared values while keeping all text properties.

```tsx
import AnimateableText from 'react-native-animateable-text';
import { useDerivedValue, useSharedValue } from 'react-native-reanimated';

const App = () => {
  const count = useSharedValue(0);

  const countString = useDerivedValue(() => {
    return Math.floor(count.get()).toString();
  });

  return <AnimateableText text={countString} style={styles.count} />;
};
```

**Pros:** No flickering. Full Text component API.

**Cons:** Native package — won't work with Expo Go. Requires prebuild.

---

## Skia Text

For gradients, shaders, and advanced effects. Everything is drawn on a Canvas.

```tsx
import {
  Text as SkText,
  Canvas,
  useFont,
  vec,
  SweepGradient,
} from 'react-native-skia';
import { useDerivedValue, useSharedValue } from 'react-native-reanimated';

const sfProBold = require('./assets/fonts/SF-Pro-Rounded-Bold.otf');

const App = () => {
  const count = useSharedValue(0);
  const fontSize = 150;
  const font = useFont(sfProBold, fontSize);

  const countString = useDerivedValue(() => {
    return Math.floor(count.get()).toString();
  });

  const x = useDerivedValue(() => {
    const textWidth = font?.measureText(countString.get()).width ?? 0;
    return canvasWidth / 2 - textWidth / 1.85;
  });

  const y = useDerivedValue(() => {
    return canvasHeight / 2 + fontSize / 2.8;
  });

  const c = useDerivedValue(() => {
    return vec(x.get(), y.get());
  });

  return (
    <Canvas style={{ width: canvasWidth, height: canvasHeight }}>
      <SkText font={font} text={countString} x={x} y={y}>
        <SweepGradient c={c} colors={['cyan', 'magenta', 'yellow', 'cyan']} />
      </SkText>
    </Canvas>
  );
};
```

**Pros:** Gradients, shaders, visual effects impossible with regular Text.

**Cons:** Manual font loading. Manual position calculations. Steeper learning curve.

---

## The Width Problem

Numbers have different widths. Animating from 5 to 100 makes the container jump around.

```tsx
// ✗ Container jumps as numbers change width
<ReText text={countString} style={{ fontSize: 150 }} />

// ✓ Fixed width keeps container stable
<ReText
  text={countString}
  style={{
    fontSize: 150,
    width: 200,
    textAlign: 'center',
  }}
/>
```

---

## Choosing the Right Approach

| Approach | When to Use |
| --- | --- |
| **ReText** | Prototyping, Expo Go projects |
| **Animateable Text** | Production apps, need full Text API |
| **Skia Text** | Gradients, shaders, advanced effects |

**ReText** is fine for a prototype. Use **Animateable Text** in production. Reach for **Skia** when you need visual effects.

---

## Character-by-Character Animation

For dynamic text that changes frequently (search, input), split into individual characters.

```tsx
import Animated, {
  FadeIn,
  FadeOut,
  LayoutAnimationConfig,
  LinearTransition,
} from 'react-native-reanimated';

export const ComposableText = ({ text, style }) => {
  // Generate unique keys for repeated characters
  const buildKeys = useMemo(() => {
    const charCounts = {};
    return text.split('').map(char => {
      const count = charCounts[char] || 0;
      charCounts[char] = count + 1;
      return `${char}-${count}`;
    });
  }, [text]);

  return (
    <LayoutAnimationConfig skipEntering>
      <Animated.View
        style={{ flexDirection: 'row' }}
        layout={LinearTransition.springify()
          .mass(0.4)
          .damping(12)
          .stiffness(100)}>
        {text.split('').map((char, index) => (
          <Animated.Text
            key={buildKeys[index]}
            entering={FadeIn.duration(200)
              .withInitialValues({ transform: [{ scale: 0.5 }] })
              .springify()
              .mass(0.3)
              .damping(12)
              .stiffness(80)}
            exiting={FadeOut.duration(200)}
            layout={LinearTransition.springify()
              .mass(0.3)
              .damping(12)
              .stiffness(80)}
            style={style}>
            {char}
          </Animated.Text>
        ))}
      </Animated.View>
    </LayoutAnimationConfig>
  );
};
```

---

## Rolling Digits (Odometer Effect)

Stack all digits 0-9 vertically and translate to show the current one.

```tsx
const AnimatedDigit = ({ digit, height, width, textStyle }) => {
  const rStyle = useAnimatedStyle(() => ({
    transform: [
      {
        translateY: withSpring(-height * digit, {
          duration: 1000,
          dampingRatio: 0.9,
        }),
      },
    ],
  }));

  return (
    <Animated.View
      layout={LinearTransition.duration(800)}
      entering={FadeIn.duration(250)}
      exiting={FadeOut.duration(250)}
      style={{ height, width, overflow: 'hidden' }}>
      <Animated.View style={[{ flexDirection: 'column' }, rStyle]}>
        {new Array(10).fill(0).map((_, index) => (
          <Text key={index} style={[textStyle, { width, height, textAlign: 'center' }]}>
            {index}
          </Text>
        ))}
      </Animated.View>
    </Animated.View>
  );
};
```

---

## Staggered Text Entrance

Each character animates with a delay, creating a wave effect.

```tsx
// One component per character: a hook cannot be called inside `map`
const StaggeredCharacter = ({ char, index, progress, delay, style }) => {
  const rStyle = useAnimatedStyle(() => {
    const shown = withDelay(
      index * 40 + delay,
      withSpring(progress.get(), { duration: 350, dampingRatio: 1 }),
    );
    return { opacity: shown };
  });

  return <Animated.Text style={[style, rStyle]}>{char}</Animated.Text>;
};

const StaggeredText = ({ text, progress, delay = 0, style }) => (
  <View style={{ flexDirection: 'row', flexWrap: 'wrap' }}>
    {text.split('').map((char, index) => (
      <StaggeredCharacter
        key={index}
        char={char}
        index={index}
        progress={progress}
        delay={delay}
        style={style}
      />
    ))}
  </View>
);

// progress.set(1) starts the wave
```

---

#### Resources

- [Redash Documentation](https://wcandillon.gitbook.io/redash)
- [Animateable Text](https://github.com/axelra-ag/react-native-animateable-text)
- [React Native Skia Text](https://shopify.github.io/react-native-skia/docs/text/text/)
