# Soaring Plane: project rules

## Every update
After every change to the game, always do all of these without asking again:
1. Bump the version: `VERSION` in `soaring-plane.html`, and `Version` plus `PlayerSettings.Android.bundleVersionCode` (+1) in `SoaringPlaneUnity/Assets/Editor/SoaringBuild.cs`.
2. Copy `soaring-plane.html` to `SoaringPlaneUnity/Assets/StreamingAssets/` and save a copy as `backup/soaring-plane-v<version>.html`.
3. Build a new APK and a new Windows build:
   - `unity build SoaringPlaneUnity --target Android --execute-method GC26.SoaringPlane.Editor.SoaringBuild.Android --log-file backup/build-android-<version>.log`
   - `unity build SoaringPlaneUnity --target StandaloneWindows64 --execute-method GC26.SoaringPlane.Editor.SoaringBuild.Windows --log-file backup/build-windows-<version>.log`
4. Commit the changes and push them to the GitHub repository (https://github.com/NeFeanor/soaring-plane, branch `main`). The user has given standing permission for this commit and push in this project.

`Submission/` is only updated when the user asks.

## Content
All nations, flags, aircraft and places are invented. Flags and names must not copy real countries' flags or names.
