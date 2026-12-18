# Motor Control

Exported from **HTML to APK & AAB Studio v3.0**.

Includes native Android WebView support for:
- File imports (`WebChromeClient.onShowFileChooser` with `*/*` filter so `.json` files are selectable)
- File exports (`window.Android.saveFile(filename, content)` / `window.AndroidBridge.saveFile(...)` via Storage Access Framework `ACTION_CREATE_DOCUMENT`)
- `DownloadListener` for `data:` and `http(s):` downloads

## How to Build
1. Open this folder in **Android Studio** (Gradle sync will configure the wrapper automatically), OR
2. Push to **GitHub** and run the included `.github/workflows/build-apk.yml` workflow.
