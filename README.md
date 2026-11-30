# Video Splitter Lite

Android app source project.

## Features
- Pick a video using Android's document picker.
- Split into 2–50 equal-duration MP4 parts.
- Output frame: 720 × 1280 (9:16).
- Crop-to-fill portrait layout.
- H.264 video + AAC audio.
- Copies completed clips into Downloads/VideoSplitterLite.

## Build APK with GitHub Actions (phone-friendly)
1. Create a new GitHub repository.
2. Upload the contents of this project (not the parent folder).
3. Open the repository's **Actions** tab.
4. Run **Build Video Splitter Lite APK** (or push to `main`).
5. Open the completed workflow run and download the `VideoSplitterLite-debug` artifact.
6. Extract the ZIP and install `app-debug.apk` on Android.

## Build locally
Requires JDK 17, Android SDK platform 36, Build Tools 36.0.0, and Gradle 8.13:
`gradle :app:assembleDebug`

## Notes
- First build requires internet access to download Android/Media3 dependencies.
- Export time depends on video length, resolution, and phone encoder performance.
- Crop-to-fill may cut off edges of landscape videos.
- The app keeps temporary working files in its app-specific Movies folder and publishes final clips to Downloads.
