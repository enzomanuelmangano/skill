# Skia Patterns

Skia is the signature of memorable animations. More than 50% of the most memorable demos use it. It lets you draw instead of render — opening up effects impossible with regular views.

---

## The Skia Canvas

All Skia components must be rendered inside a **Canvas**. You cannot put normal React Native components inside a Canvas, and you cannot put Skia elements outside one.

```tsx
import { Canvas, RoundedRect } from '@shopify/react-native-skia';

<Canvas style={{ height: 100, width: 100 }}>
  <RoundedRect
    x={0}
    y={0}
    width={100}
    height={100}
    r={20}
    color="red"
  />
</Canvas>
```

Think of the Canvas as a special container. Inside, you use Skia primitives like RoundedRect, Circle, and Path instead of View and Text.

---

## The Coordinate System

Inside a Canvas, position elements using **x**, **y**, **width**, and **height** instead of flexbox.

```tsx
<RoundedRect
  x={16}           // 16 pixels from left
  y={16}           // 16 pixels from top
  width={160}
  height={80}
  r={20}           // border radius
  color="red"
/>
```

The origin (0, 0) is at the top-left corner of the Canvas.

---

## The Sweep Gradient

A SweepGradient creates colors that radiate from a center point in a circular pattern.

```tsx
import { RoundedRect, SweepGradient, vec } from '@shopify/react-native-skia';

const center = { x: width / 2, y: height / 2 };

<RoundedRect x={0} y={0} width={width} height={height} r={width / 2}>
  <SweepGradient
    c={center}
    colors={['cyan', 'magenta', 'yellow', 'cyan']}
  />
</RoundedRect>
```

Place the SweepGradient as a child of the shape you want to fill.

---

## Applying Blur

A BlurMask blurs the content of its parent element, creating that soft glow effect.

```tsx
import { BlurMask } from '@shopify/react-native-skia';

<RoundedRect x={0} y={0} width={width} height={height} r={width / 2}>
  <SweepGradient c={center} colors={['cyan', 'magenta', 'yellow', 'cyan']} />
  <BlurMask blur={20} style="solid" />
</RoundedRect>
```

The style prop controls edge behavior. Using "solid" keeps the blur sharp at boundaries.

---

## The External Padding Problem

Skia does not have overflow visible. When the blur extends beyond the Canvas bounds, it gets clipped.

The solution: make the Canvas larger than the element itself. Add external padding to expand the Canvas bounds, giving the blur room to breathe.

```tsx
const externalPadding = 200;
const realWidth = width + externalPadding;
const realHeight = height + externalPadding;
const realX = externalPadding / 2;
const realY = externalPadding / 2;

<Canvas style={{ width: realWidth, height: realHeight }}>
  <RoundedRect
    x={realX}
    y={realY}
    width={width}
    height={height}
    r={width / 2}
  >
    <BlurMask blur={20} style="solid" />
  </RoundedRect>
</Canvas>
```

---

## Animating on Tap

Track whether the user is pressing with a shared value. Use useDerivedValue with withSpring for smooth animation.

```tsx
const isTouched = useSharedValue(false);

const scale = useDerivedValue(() => {
  return withSpring(isTouched.get() ? 1.2 : 1);
});

const tapGesture = Gesture.Tap()
  .onBegin(() => {
    isTouched.set(true);
  })
  .onFinalize(() => {
    isTouched.set(false);
  });
```

---

## Rotating the Gradient

The Group component wraps elements and accepts a transform prop.

```tsx
const rotate = useDerivedValue(() => {
  return withTiming(isTouched.get() ? Math.PI * 2 : 0, {
    duration: 1000,
  });
});

const transform = useDerivedValue(() => {
  return [{ rotate: rotate.get() }];
});
```

Important: Skia uses radians, not degrees. A full rotation is Math.PI * 2.

---

## Setting Transform Origin

By default, rotation happens around point (0, 0). Specify the origin prop on the Group to rotate around a different point.

```tsx
import { Group, vec } from '@shopify/react-native-skia';

<Group
  origin={vec(realX + width / 2, realY + height / 2)}
  transform={transform}
>
  <RoundedRect>
    <SweepGradient />
    <BlurMask />
  </RoundedRect>
</Group>
```

Calculate the origin from the position and dimensions of the element.

---

## The Touchable Area Problem

The Canvas is much larger than the visible element because of the external padding. Tapping anywhere on the Canvas triggers the gesture.

The solution: **react-native-skia-gesture** lets you create touchable Skia elements.

```tsx
import Touchable, { useGestureHandler } from 'react-native-skia-gesture';
import { scheduleOnRN } from 'react-native-worklets';

const tapGesture = useGestureHandler({
  onStart: () => {
    'worklet';
    isTouched.set(true);
  },
  onEnd: () => {
    'worklet';
    isTouched.set(false);
    if (onPress) scheduleOnRN(onPress);
  },
});

<Touchable.Canvas>
  {/* Gradient layer */}
  <Group transform={transform}>
    <RoundedRect>
      <SweepGradient />
      <BlurMask />
    </RoundedRect>
  </Group>

  {/* Touchable black button on top */}
  <Touchable.RoundedRect
    x={realX}
    y={realY}
    width={width}
    height={height}
    color="black"
    {...tapGesture}
  />
</Touchable.Canvas>
```

---

## Linear Gradients

```tsx
import { LinearGradient, Rect, vec } from '@shopify/react-native-skia';

<Rect x={0} y={0} width={200} height={200}>
  <LinearGradient
    start={vec(0, 0)}
    end={vec(200, 200)}
    colors={['#FF0000', '#0000FF']}
  />
</Rect>
```

---

## Animated Paths

Draw and animate along custom paths.

```tsx
import { Canvas, Path, Skia } from '@shopify/react-native-skia';

const path = Skia.Path.Make();
path.moveTo(0, 0);
path.lineTo(100, 100);
path.lineTo(200, 0);

<Canvas style={{ width: 200, height: 100 }}>
  <Path
    path={path}
    color="black"
    style="stroke"
    strokeWidth={4}
  />
</Canvas>
```

---

## Derived Paths

Create paths that update reactively based on shared values.

```tsx
const animatedPath = useDerivedValue(() => {
  const path = Skia.Path.Make();
  path.moveTo(0, center);
  path.lineTo(progress.get() * width, center);
  return path;
});

<Canvas style={{ width, height }}>
  <Path path={animatedPath} color="blue" style="stroke" strokeWidth={4} />
</Canvas>
```

---

## usePathValue

When you need to update a path every frame, `usePathValue` is optimized for this. It reuses the same path object instead of creating new ones.

```tsx
import { usePathValue, Path } from '@shopify/react-native-skia';

const path = usePathValue(skPath => {
  'worklet';

  // skPath is reused — just modify it
  for (let i = 0; i < N_POINTS; i++) {
    const x = Math.cos(i * angle.value) * radius;
    const y = Math.sin(i * angle.value) * radius;
    skPath.addCircle(x, y, pointRadius);
  }

  return skPath;
});

<Canvas style={{ flex: 1 }}>
  <Path path={path} color="white" />
</Canvas>
```

Use `usePathValue` when:
- Drawing many points/shapes that update every frame
- Creating particle systems
- Building visualizations with hundreds of elements

The worklet runs on the UI thread, so it doesn't block JavaScript.

---

## Picture (GPU Caching)

For complex drawings that update every frame, `Picture` caches the result on the GPU. This is essential for performance with many draw calls.

```tsx
import { Canvas, Picture, Skia } from '@shopify/react-native-skia';
import { useDerivedValue } from 'react-native-reanimated';

const picture = useDerivedValue(() => {
  'worklet';

  // Create a recorder
  const recorder = Skia.PictureRecorder();
  const canvas = recorder.beginRecording(
    Skia.XYWHRect(0, 0, width, height)
  );

  // Draw directly to the canvas
  const paint = Skia.Paint();
  paint.setColor(Skia.Color('#00d9ff'));

  for (let i = 0; i < points.length; i++) {
    canvas.drawCircle(points[i].x, points[i].y, 2, paint);
  }

  // Finish and return the picture
  return recorder.finishRecordingAsPicture();
});

<Canvas style={{ width, height }}>
  <Picture picture={picture} />
</Canvas>
```

Use `Picture` when:
- Drawing hundreds or thousands of shapes
- Performance is critical (60fps required)
- Using low-level Skia APIs like `drawPoints`, `drawCircle` directly

The picture is recorded once per frame and cached on the GPU.

---

## Picture with drawPoints

For maximum performance with many points, use `drawPoints` inside a Picture:

```tsx
const picture = useDerivedValue(() => {
  'worklet';

  const recorder = Skia.PictureRecorder();
  const canvas = recorder.beginRecording(
    Skia.XYWHRect(0, 0, width, height)
  );

  // Collect points
  const points: { x: number; y: number }[] = [];
  for (let i = 0; i < N_POINTS; i++) {
    points.push({
      x: computeX(i, time.value),
      y: computeY(i, time.value),
    });
  }

  // Create paint with gradient
  const paint = Skia.Paint();
  const shader = Skia.Shader.MakeLinearGradient(
    { x: 0, y: 0 },
    { x: width, y: height },
    [Skia.Color('#00d9ff'), Skia.Color('#ff006e')],
    null,
    0
  );
  paint.setShader(shader);
  paint.setStyle(1); // Stroke
  paint.setStrokeCap(1); // Round
  paint.setStrokeWidth(2);

  // Draw all points in one call
  canvas.drawPoints(PointMode.Points, points, paint);

  return recorder.finishRecordingAsPicture();
});
```

This batches thousands of points into a single GPU call.

---

## Image Shaders

Display images with GPU-accelerated effects.

```tsx
import { Canvas, Fill, ImageShader, useImage } from '@shopify/react-native-skia';

const image = useImage(require('./photo.jpg'));

if (!image) return null;

<Canvas style={{ width: 200, height: 200 }}>
  <Fill>
    <ImageShader image={image} fit="cover" />
  </Fill>
</Canvas>
```

---

## Shader Transitions

Blend two images with custom GLSL shaders. The shader runs on the GPU, processing all pixels in parallel.

```tsx
import { Canvas, Fill, Shader, ImageShader, Skia, useImage } from '@shopify/react-native-skia';

const shaderSource = `
  uniform shader image1;
  uniform shader image2;
  uniform float progress;
  uniform float2 resolution;

  half4 main(vec2 xy) {
    vec2 uv = xy / resolution;
    return mix(
      image1.eval(uv * resolution),
      image2.eval(uv * resolution),
      progress
    );
  }
`;

const shaderEffect = Skia.RuntimeEffect.Make(shaderSource);

const firstImage = useImage(IMAGE_1_URL);
const secondImage = useImage(IMAGE_2_URL);
const progress = useSharedValue(0);

const uniforms = useDerivedValue(() => ({
  progress: progress.get(),
  resolution: [canvasWidth, canvasHeight],
}));

<Canvas style={{ width: canvasWidth, height: canvasHeight }}>
  <Fill>
    <Shader source={shaderEffect} uniforms={uniforms}>
      <ImageShader image={firstImage} width={canvasWidth} height={canvasHeight} fit="cover" />
      <ImageShader image={secondImage} width={canvasWidth} height={canvasHeight} fit="cover" />
    </Shader>
  </Fill>
</Canvas>
```

Use [gl-transitions.com](https://gl-transitions.com/gallery) for ready-made transition effects.

---

## Bezier Curves

Build curves with **cubicTo**. Move to the start point, then specify two control points and an end point.

```tsx
const bezierPath = useDerivedValue(() => {
  const path = Skia.Path.Make();
  path.moveTo(start.x, start.y);
  path.cubicTo(
    control1.x, control1.y,  // first control point
    control2.x, control2.y,  // second control point
    end.x, end.y             // end point
  );
  return path;
});

<Canvas style={{ width, height }}>
  <Path path={bezierPath} color="white" style="stroke" strokeWidth={3} />
</Canvas>
```

---

## Animate Through a Path

Use **ContourMeasure** to get points at specific distances along a path.

```tsx
import { Skia } from '@shopify/react-native-skia';

class PathGeometry {
  private contour: SkContourMeasure;

  constructor(path: SkPath) {
    const it = Skia.ContourMeasureIter(path, false, 1);
    this.contour = it.next()!;
  }

  getTotalLength() {
    return this.contour.length();
  }

  getPointAtLength(length: number) {
    const [pos] = this.contour.getPosTan(length);
    return pos;
  }
}

// Get evenly spaced points along the path
const getPathPoints = (path: SkPath): Point[] => {
  const geometry = new PathGeometry(path);
  const totalLength = geometry.getTotalLength();
  const points: Point[] = [];

  for (let i = 0; i < totalLength; i++) {
    const point = geometry.getPointAtLength(i);
    points.push({ x: point.x, y: point.y });
  }
  return points;
};
```

---

## Animate Position Through Points

Interpolate X and Y coordinates based on progress from 0 to 1.

```tsx
const points = useSharedValue<Point[]>([]);
const progress = useSharedValue(0);

const cx = useDerivedValue(() => {
  if (points.get().length <= 1) return 0;
  const inputRange = points.get().map((_, i) => i / points.get().length);
  const pointsX = points.get().map(p => p.x);
  return interpolate(progress.get(), inputRange, pointsX);
});

const cy = useDerivedValue(() => {
  if (points.get().length <= 1) return 0;
  const inputRange = points.get().map((_, i) => i / points.get().length);
  const pointsY = points.get().map(p => p.y);
  return interpolate(progress.get(), inputRange, pointsY);
});

// Trigger animation
const startAnimation = (path: SkPath) => {
  points.set(getPathPoints(path));
  progress.set(0);
  progress.set(withTiming(1, { duration: 1000 }));
};
```

---

## Global Shared Values with makeMutable

Share animation state across different screens or components that are not in the same component tree.

```tsx
import { makeMutable } from 'react-native-reanimated';

// Define at module level — works like useSharedValue but global
export const SharedPathString = makeMutable(
  'M80 712C330 200 330 632 168 387'
);

// Access from any component
const path = Skia.Path.MakeFromSVGString(SharedPathString.get());
```

---

## Key Takeaways

- Canvas is a special container — Skia elements only work inside it
- Use x, y coordinates instead of flexbox
- External padding gives blur room to breathe
- Use react-native-skia-gesture for precise touch detection
- Skia uses radians for rotation (Math.PI * 2 = full rotation)
- Set transform origin explicitly for rotation around center
- `usePathValue` for paths that update every frame
- `Picture` for complex drawings with many shapes (GPU caching)
- `drawPoints` batches thousands of points into one GPU call
