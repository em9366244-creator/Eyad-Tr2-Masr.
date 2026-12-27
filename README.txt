Eyad - طرق مصر APK build setup

1) Keep your existing index.html in the repository root.
2) Upload the contents of this ZIP to the root of your GitHub repository, preserving the .github/workflows folder.
3) Open the repository's Actions tab.
4) Select "Build Eyad Android APK" and click "Run workflow" (or wait for the automatic run after committing).
5) When the run finishes successfully, open the run and download the artifact named "Eyad-Tr2-Masr-APK". It contains app-debug.apk.

This creates an installable debug APK for testing/sharing. For a public store release, a separately signed release build is needed. The game currently loads Three.js from a CDN, so an internet connection is required for that library to load.
