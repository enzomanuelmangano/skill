# Size, and traps that only show in release

## Size

### Attribute the bundle by source map, and clean before measuring

*Measured, iOS simulator and Android*

- Evidence: one native code base reported 60.52 then 72.52 MB of frameworks because the build swaps prebuilt flavours; incremental Android builds kept stale resources.
- Check: group source-map paths by package. Delete Android's `generated/res/react/release` and `generated/assets/react`. For native code use a device archive, stripped, or the store's number.

### Look for packages bundled twice

*Measured, Android release*

- Why: two workspaces pin different versions; or one install has separate `import` and `require` builds and both are reached.
- Evidence: one duplicated SDK core: Hermes bundle 15.44 -> 13.06 MB. Two builds of a UI package also made two React contexts, so its provider never reached some components.
- Check: list sources under nested `node_modules`, and packages present in both `lib/module` and `lib/commonjs` (or `esm`/`cjs`). Resolve each to one build in Metro. Import icon families by path (`@expo/vector-icons/Ionicons`): the package root bundled all 19 (icon fonts 2.51 -> 0.68 MB).

### Turn on R8, then test what uses reflection

*Measured, arm64 release APK*

- Evidence: raw DEX 70.7 -> 26.1 MB, APK 116.3 -> 100.4 MB.
- Check: upload the mapping, prove a crash comes back readable, and run a purchase, a push and a sign-in on the shrunk build.

### Strip prebuilt iOS frameworks, as the last build phase

*Measured, device build, Expo 58 / React Native 0.88*

- Why: Xcode strips the app, not the frameworks it embeds.
- Evidence: -14.7 MB installed, mapped segments identical. Expo 59 beta ships some already stripped.
- Check: `otool -l <binary> | grep nsyms`; tens of thousands means unstripped. `strip -x -S`, sign again, after dSYM upload: with no dSYM only 44 of 346 sampled addresses kept the right name.

### Removing a native decoder means removing its callers too

*Observed once, Android phone, expo-image*

- Why: two readers asked the AVIF class about every image, whatever its format; with the library gone and the class still there, every image failed with `UnsatisfiedLinkError`.
- Check: after any native exclusion open image screens in a release build on a phone.

## Release-only traps

### Metro's constant folding can change a value

*Observed once, Metro release bundle*

- Evidence: `const { on } = CONST; 1 / on` was folded to `NaN`; an element was missing from every release build and fine in debug.
- Check: a test that runs the production transform on such code.

### Declare worklet helpers at module level

*Observed once, React Compiler + Reanimated*

- Why: the compiler can hoist a helper out of a worklet; it becomes a remote function and crashes with "Tried to synchronously call a Remote Function", in release only.
- Check: put `'worklet'` helpers at module scope.

### A patch to a precompiled native module may never ship

*Read in source and in the binary, Expo prebuilt modules*

- Why: `EXPO_USE_PRECOMPILED_MODULES=1` links a prebuilt framework; your patched source is not compiled. If you later build from source, the patch appears, and podspec flags can differ from the prebuilt's.
- Check: `nm` or `strings` on the shipped binary, not `node_modules`.
