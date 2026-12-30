# SmartScreen 16:9

A landscape Android web-app wrapper for MangaLib and YouTube. It opens sites in a landscape, immersive WebView and requests the browser's native fullscreen mode when a video player supports it.

## Build without Android Studio
1. Create a new empty GitHub repository.
2. Upload all files from this project, including the hidden `.github` folder.
3. Open **Actions** and run **Build Android APK** (or push to `main`).
4. Open the completed workflow run, download the `SmartScreen16x9-debug` artifact, and extract `app-debug.apk`.

## Important limitations
This app does not intercept or modify video rendered by other apps. It opens the two sites inside its own landscape browser. Whether a site offers true fullscreen video depends on its player and Android/WebView compatibility. It cannot bypass DRM, protected-video restrictions, or force a 16:9 crop when the source video itself has a different aspect ratio.
