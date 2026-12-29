# Mobile WebView: file upload, camera, and identity flows

Configure an embedded **WebView** in your mobile app so customers can complete **Cleared-hosted** identity and address verification. This guide covers **Flutter** (`webview_flutter`), **native iOS** (**Swift** / **Xcode**, **WKWebView**), and **React Native** (`react-native-webview`), plus the Android WebView contract those pages rely on. It is not a REST endpoint reference — see the other guides in this docs set for HTTP APIs.

**Audience:** Engineers embedding Cleared-hosted identity or onboarding pages in a mobile app on **Flutter**, **Swift (UIKit or SwiftUI)**, or **React Native** (iOS and Android).

**What you implement:** file chooser / camera bridge for `<input type="file">` and `capture` (chiefly on Android), MIME filters, in-page camera and microphone via `getUserMedia`, geolocation where the hosted flow needs it, and the three permission layers (manifest / Info.plist, OS runtime, WebView callbacks — [§5](#5-permissions-what-must-be-entitled-for-the-webview)). Restrict WebView permission grants to the **hosted origin** your Cleared integration agreement defines ([§5.5](#55-restrict-grants-to-the-hosted-origin)). Stack-specific copy-paste code is in [§7](#7-flutter-implementation-guide) (Flutter), [§8](#8-swift--xcode-implementation-guide) (Swift), and [§9](#9-react-native-implementation-guide) (React Native). The QA checklist is [§14](#14-qa-checklist).

---

## Table of contents

1. [Goals and scope](#1-goals-and-scope)
2. [Background: Android WebView and file uploads](#2-background-android-webview-and-file-uploads)
3. [Android: required native behaviour](#3-android-required-native-behaviour)
4. [The file URI contract (critical)](#4-the-file-uri-contract-critical)
5. [Permissions (entitling the WebView)](#5-permissions-what-must-be-entitled-for-the-webview)
6. [Android manifest and package visibility](#6-android-manifest-and-package-visibility)
7. [Flutter implementation guide](#7-flutter-implementation-guide)
8. [Swift / Xcode implementation guide](#8-swift--xcode-implementation-guide)
9. [React Native implementation guide](#9-react-native-implementation-guide)
10. [Integration paths across stacks](#10-integration-paths-across-stacks)
11. [iOS notes](#11-ios-notes)
12. [Hosted page behaviour (summary)](#12-hosted-page-behaviour-summary)
13. [Troubleshooting](#13-troubleshooting)
14. [QA checklist](#14-qa-checklist)
15. [Security and privacy notes](#15-security-and-privacy-notes)

---

## 1. Goals and scope

### Goals

- When the user taps **Take photo**, **Choose file**, or equivalent in the **hosted web page**, your app should:
  - Open the **system camera** or **document / gallery picker** as appropriate.
  - Return the chosen **image or video** to the WebView’s file input so JavaScript receives a `change` event with a usable `File` and the flow can continue.
- The hosted experience may use:
  - **`<input type="file">`** with `accept` and `capture` (common for mobile-friendly capture).
  - **`navigator.mediaDevices.getUserMedia`** for in-page camera preview (separate from file upload; see [§3.2](#32-getusermedia-vs-file-input)).

### Out of scope

- Backend session design, tokens, and release coordination for the hosted site (work with Cleared on those separately).
- Desktop browsers (file APIs work without a native bridge).

---

## 2. Background: Android WebView and file uploads

### 2.1 No file chooser bridge (Android)

On **Android**, Chromium WebView **does not** automatically connect `<input type="file">` to the system picker. You must implement **`WebChromeClient.onShowFileChooser`** and return one or more **`Uri`** values the engine can pass to the page.

**Symptom:** User taps upload or take photo; **nothing happens** or the control does not respond.

**Fix:** Register a file-chooser handler on the WebView that loads your hosted URL.

### 2.2 Invalid URI: raw filesystem path

If the handler returns a **plain absolute path** (e.g. `/data/user/0/.../cache/photo.jpg`) instead of a **`file:`** or **`content:`** URI, Chromium may log:

```text
The file choice request has an invalid Uri: /data/user/0/.../cache/....jpg
```

The page **does not** receive a valid file; the step **does not** complete.

**Fix:** Return **`Uri.fromFile(file)`** / **`file://...`** or a **`content://`** URI from **`FileProvider`**. Do not return an unqualified path string.

### 2.3 Activity lifecycle

Opening the camera often moves your activity through **`onStop`**. Ensure:

- Results are delivered to the **same** callback your WebView integration expects.
- Optional: handle **configuration changes** if the user rotates the device during capture.

**Flutter:** return **`Future<List<String>>`** from the file-selector callback; empty list = cancel.

### 2.4 Permissions

Without **camera** or **media / storage** permissions where required, pickers may fail or appear to do nothing. Request permissions **before** launching camera or gallery when the OS requires it.

---

## 3. Android: required native behaviour

### 3.1 File chooser bridge

When the WebView requests a file:

1. Read **MIME types** (`accept`), **capture** flag, and **single vs multiple** selection.
2. Launch the right UI:
   - **Camera** when `capture` is set and the request is image-only (often **`environment`** for ID scans, **`user`** for selfie—match the page).
   - **Gallery / document picker** when there is no capture flag or the page allows general file pick.
   - **Video** when `accept` includes `video/*` (duration rules, if any, are enforced in the page).
3. On success, return **`List<Uri>`** (or string **`file:`** / **`content:`** URIs, depending on your wrapper).
4. On cancel, return **`null`** or an **empty list** per your API (Flutter **`webview_flutter_android`:** empty list = cancel).

### 3.2 `getUserMedia` vs file input

| Mechanism | Native hook |
|-----------|----------------|
| `<input type="file">` | `onShowFileChooser` |
| `getUserMedia` / in-page preview | `onPermissionRequest` (plus manifest permissions) |

Hosted verification pages may use **both**. Delegate **permission requests** to the OS, then allow the WebView to grant camera (and microphone if needed) according to your policy.

---

## 4. The file URI contract (critical)

Paths from **`ImagePicker`**, **`FilePicker`**, camera **`Intent`** extras, etc. must be turned into **URIs** before handing them to WebView:

- If the value already starts with **`content:`** or **`file:`**, use it as-is.
- Otherwise treat it as a filesystem path; in **Dart** use **`Uri.file(path).toString()`**. On raw Android, equivalents are **`Uri.fromFile`** / **`FileProvider`** URIs.

Android WebView validates the value as a **Uri**; a path with **no scheme** is invalid.

---

## 5. Permissions: what must be “entitled” for the WebView

The WebView does **not** inherit camera, microphone, location, or storage by itself. You need **three aligned layers**; missing any layer produces “nothing happens” or a frozen preview with **no** useful JS error.

### 5.1 Layer 1 — OS declaration (Android manifest / iOS Info.plist)

**Android (`AndroidManifest.xml`):** declare every capability the hosted page may use, for example **`CAMERA`**, **`RECORD_AUDIO`**, **`READ_MEDIA_IMAGES`**, **`READ_MEDIA_VIDEO`**, **`READ_EXTERNAL_STORAGE`** (with `maxSdkVersion` where appropriate), and **`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`** if the page calls **`navigator.geolocation`**. Without the matching **`<uses-permission>`** entry, runtime requests can fail immediately.

**iOS (`Info.plist`):** add the **usage description** keys (`NSCameraUsageDescription`, `NSMicrophoneUsageDescription`, `NSPhotoLibraryUsageDescription`, **`NSLocationWhenInUseUsageDescription`** when location is used, etc.). These are required for the system sheet to appear; they are separate from optional **Runner.entitlements** (e.g. App Groups) unless your app adds other capabilities.

### 5.2 Layer 2 — Runtime OS grant

After declarations, the user must still **grant at runtime** (Flutter: **`permission_handler`** or your own flow). Request **before** you open the camera app or before the page expects **`getUserMedia`** to succeed.

### 5.3 Layer 3 — WebView / engine second gate

Even with OS permission granted, the embedded browser may **block the page** until the **host app** answers WebView callbacks. On every stack, treat Layer 3 as **entitling the WebView for that origin**, not only entitling the host app in the abstract. Only grant when the request matches your **allowed hosted host** ([§5.5](#55-restrict-grants-to-the-hosted-origin)).

| Web need | Flutter (`webview_flutter_android`) | Swift (`WKWebView`, iOS) | React Native (`react-native-webview` **17.x**, see [§9](#9-react-native-implementation-guide)) |
|----------|--------------------------------------|---------------------------|-----------------------------------------------------------------------------------------------|
| In-page camera / mic (`getUserMedia`) | **`onPermissionRequest`** on **`WebViewController.fromPlatformCreationParams`** — request OS permission, then **`await request.grant()`** (or deny). | **`webView(_:requestMediaCapturePermissionFor:initiatedByFrame:type:decisionHandler:)`** (**iOS 15+**). Deny when the security origin host ≠ allowed hosted host. | **Android:** handled in **`RNCWebChromeClient.onPermissionRequest`** (camera / microphone runtime prompts, then **`request.grant()`**). **iOS:** **`mediaCapturePermissionGrantType`** (e.g. **`grantIfSameHostElsePrompt`**, **iOS 15+**). |
| Page geolocation | **`setGeolocationPermissionsPromptCallbacks`** + **`setGeolocationEnabled(true)`** — request location, then **`GeolocationPermissionsResponse(allow: true, …)`** only for the expected origin. | **`NSLocationWhenInUseUsageDescription`** + user grant; WebKit prompts when the page calls **`navigator.geolocation`**. Optionally prefetch with **`CLLocationManager`** before the step. | **Android:** set **`geolocationEnabled={true}`** (default **`false`**); library implements **`onGeolocationPermissionsShowPrompt`** and runtime location requests. **iOS:** Info.plist location usage string + user grant (no `geolocationEnabled` prop). |
| File / camera picker | **`setOnShowFileSelector`** ([§3](#3-android-required-native-behaviour), [§7](#7-flutter-implementation-guide)). | **WKWebView** presents system UI for **`<input type="file">`** without a custom bridge on typical iOS builds; still require Info.plist usage strings. | **Android:** built-in **`onShowFileChooser`** (**`RNCWebViewModule`**) — camera / gallery / capture; manifest + **`<queries>`** still required. **iOS:** WKWebView system UI; Info.plist usage strings. **No** public prop to replace the Android file chooser — use a custom native WebView only if you outgrow the default picker. |
| Navigation | Restrict loads to HTTPS on your allowed host (Flutter: **`NavigationDelegate`**, **`onNavigationRequest`**). | **`WKNavigationDelegate`** — cancel non-HTTPS or wrong host ([§8](#8-swift--xcode-implementation-guide)). | **`onShouldStartLoadWithRequest`** + **`originWhitelist`** ([§9](#9-react-native-implementation-guide)). |

### 5.4 Quick reference — Android runtime `permission_handler` targets

| OS permission | Typical use |
|----------------|-------------|
| `Permission.camera` | Camera capture, `getUserMedia` video |
| `Permission.microphone` | In-page recording with audio |
| `Permission.photos` / storage reads | Gallery / file pickers (platform-specific APIs) |
| `Permission.locationWhenInUse` | Geolocation in WebView (with §5.3 callback) |

See [§6](#6-android-manifest-and-package-visibility) for manifest examples and the per-stack checklists in [§7.6](#76-integration-checklist), [§8.5](#85-integration-checklist), and [§9.6](#96-integration-checklist).

### 5.5 Restrict grants to the hosted origin

Your Cleared integration agreement defines the **HTTPS host** (and environments) for hosted verification. Use that hostname as an allow-list everywhere you approve WebView capabilities:

- **Do not** call **`request.grant()`**, return **`GeolocationPermissionsResponse(allow: true, …)`**, or **`WKPermissionDecision.grant`** when the requesting **origin / URL host** differs from the allowed host.
- **Do** cancel navigation to other hosts in **`WKNavigationDelegate`** / **`onShouldStartLoadWithRequest`** (still permit `https` on the same host for in-flow redirects).
- Store the allowed host in one constant (e.g. **`ALLOWED_HOSTED_HOST`**) shared by your WebView screen and permission handlers.

Placeholder pattern (replace with the host Cleared gives you):

```text
ALLOWED_HOSTED_HOST=verify.example.cleared.id
INITIAL_URL=https://verify.example.cleared.id/…
```

---

## 6. Android manifest and package visibility

### 6.1 Manifest permissions

Example baseline (adjust to your security and product requirements):

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:name="android.hardware.camera" android:required="false" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<!-- Gallery / file input (API 33+) -->
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
<uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
<!-- If the hosted page uses navigator.geolocation (e.g. address verification): -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

### 6.2 Package visibility (`<queries>`)

From **Android 11** onward, package visibility can block intents to other apps. If camera or gallery **never opens** and logcat shows **resolveActivity** failures, add the appropriate **`<queries>`** entries per [Package visibility](https://developer.android.com/training/package-visibility). For **`http`/`https`** helpers (e.g. “open in browser”), you may also need **`VIEW`** intents for those schemes.

---

## 7. Flutter implementation guide

The sections below are a **self-contained worked example**: controller creation, URI normalisation, file selection, and safe **`loadRequest`** timing. Adapt names and structure to your app.

### 7.1 Dependencies (`pubspec.yaml`)

```yaml
dependencies:
  webview_flutter: ^4.13.1
  webview_flutter_android: ^4.10.1
  webview_flutter_wkwebview: ^3.23.0
  file_picker: ^10.3.2
  image_picker: ^1.0.4
  permission_handler: ^12.0.1
```

Imports for the snippets:

```dart
import 'dart:io' show Platform;

import 'package:file_picker/file_picker.dart';
import 'package:flutter/foundation.dart';
import 'package:image_picker/image_picker.dart';
import 'package:permission_handler/permission_handler.dart';
import 'package:webview_flutter/webview_flutter.dart';
import 'package:webview_flutter_android/webview_flutter_android.dart';
import 'package:webview_flutter_wkwebview/webview_flutter_wkwebview.dart';
```

### 7.2 Create the `WebViewController` (permissions + Android file selector)

Use **`WebViewController.fromPlatformCreationParams`** for **`onPermissionRequest`**. On Android, cast **`controller.platform`** to **`AndroidWebViewController`** and call **`setOnShowFileSelector`**.

```dart
Future<WebViewController> createHostedWebViewController() async {
  const defaultParams = PlatformWebViewControllerCreationParams();
  late final PlatformWebViewControllerCreationParams params;

  if (!kIsWeb && WebViewPlatform.instance is WebKitWebViewPlatform) {
    params = WebKitWebViewControllerCreationParams
        .fromPlatformWebViewControllerCreationParams(
      defaultParams,
      allowsInlineMediaPlayback: true,
      mediaTypesRequiringUserAction: const <PlaybackMediaTypes>{},
    );
  } else {
    params = defaultParams;
  }

  final controller = WebViewController.fromPlatformCreationParams(
    params,
    onPermissionRequest: (WebViewPermissionRequest request) async {
      for (final t in request.types) {
        if (t == WebViewPermissionResourceType.camera) {
          await Permission.camera.request();
        } else if (t == WebViewPermissionResourceType.microphone) {
          await Permission.microphone.request();
        }
      }
      await request.grant();
    },
  );

  await controller.setJavaScriptMode(JavaScriptMode.unrestricted);

  if (!kIsWeb && Platform.isAndroid) {
    final platform = controller.platform;
    if (platform is AndroidWebViewController) {
      await platform.setGeolocationEnabled(true);
      await platform.setOnShowFileSelector(_pickFilesForAndroidWebView);
      await platform.setGeolocationPermissionsPromptCallbacks(
        onShowPrompt: (GeolocationPermissionsRequestParams request) async {
          final st = await Permission.locationWhenInUse.request();
          if (!st.isGranted) {
            return const GeolocationPermissionsResponse(
              allow: false,
              retain: false,
            );
          }
          return const GeolocationPermissionsResponse(
            allow: true,
            retain: true,
          );
        },
      );
    }
  }

  return controller;
}
```

### 7.3 Normalise paths to `file:` / `content:` URIs (required on Android)

```dart
String filePathToWebViewChooserUri(String path) {
  if (path.isEmpty) return path;
  final lower = path.toLowerCase();
  if (lower.startsWith('content:') || lower.startsWith('file:')) {
    return path;
  }
  return Uri.file(path).toString();
}
```

### 7.4 Implement `setOnShowFileSelector` (camera vs gallery / video)

Return **`List<String>`** of URIs. Empty list = cancel. Use **`FileSelectorParams`** to choose camera vs **`FilePicker`**.

```dart
Future<List<String>> _pickFilesForAndroidWebView(FileSelectorParams params) async {
  final allowMultiple = params.mode == FileSelectorMode.openMultiple;

  final acceptEmpty = params.acceptTypes.isEmpty;
  final wantsVideo =
      params.acceptTypes.any((e) => e.toLowerCase().startsWith('video/'));
  final wantsImage = acceptEmpty ||
      params.acceptTypes.any((e) => e.toLowerCase().startsWith('image/'));
  final wantsPdf = params.acceptTypes.any((e) {
    final l = e.toLowerCase();
    return l.contains('pdf');
  });

  if (params.isCaptureEnabled && wantsImage && !wantsVideo) {
    final st = await Permission.camera.request();
    if (!st.isGranted) return <String>[];

    final xfile = await ImagePicker().pickImage(source: ImageSource.camera);
    if (xfile == null) return <String>[];

    return <String>[filePathToWebViewChooserUri(xfile.path)];
  }

  FileType ft = FileType.any;
  if (wantsImage && wantsVideo) {
    ft = FileType.media;
  } else if (acceptEmpty || wantsPdf) {
    ft = FileType.any;
  } else if (wantsImage) {
    ft = FileType.image;
  } else if (wantsVideo) {
    ft = FileType.video;
  }

  final result = await FilePicker.platform.pickFiles(
    type: ft,
    allowMultiple: allowMultiple,
    withData: false,
  );
  if (result == null || result.files.isEmpty) return <String>[];

  return result.files
      .map((f) => f.path)
      .whereType<String>()
      .where((p) => p.isNotEmpty)
      .map(filePathToWebViewChooserUri)
      .toList();
}
```

### 7.5 Attach the widget and load the URL (avoid race)

Create the controller asynchronously, assign it with **`setState`**, then call **`loadRequest`** on the **next frame** so the Android **`WebView`** is attached before navigation.

```dart
import 'package:flutter/material.dart';
import 'package:webview_flutter/webview_flutter.dart';

class IdentityWebViewPage extends StatefulWidget {
  const IdentityWebViewPage({super.key, required this.initialUri});
  final Uri initialUri;

  @override
  State<IdentityWebViewPage> createState() => _IdentityWebViewPageState();
}

class _IdentityWebViewPageState extends State<IdentityWebViewPage> {
  WebViewController? _controller;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addPostFrameCallback((_) => _bootstrap());
  }

  Future<void> _bootstrap() async {
    final c = await createHostedWebViewController();
    await c.setNavigationDelegate(
      NavigationDelegate(
        onProgress: (p) { /* update progress bar */ },
      ),
    );

    if (!mounted) return;
    setState(() => _controller = c);

    WidgetsBinding.instance.addPostFrameCallback((_) async {
      final wc = _controller;
      if (!mounted || wc == null) return;
      await wc.loadRequest(widget.initialUri);
    });
  }

  @override
  Widget build(BuildContext context) {
    final c = _controller;
    return Scaffold(
      appBar: AppBar(title: const Text('ID Check')),
      body: c == null
          ? const Center(child: CircularProgressIndicator())
          : WebViewWidget(controller: c),
    );
  }
}
```

Optional debugging:

```dart
await controller.setOnConsoleMessage((message) {
  debugPrint('WEB_CONSOLE: ${message.level.name}: ${message.message}');
});
```

### 7.6 Integration checklist

1. **`fromPlatformCreationParams`** + **`onPermissionRequest`** → request OS permission → **`request.grant()`** when appropriate.
2. **`AndroidWebViewController.setGeolocationEnabled(true)`** before **`setGeolocationPermissionsPromptCallbacks`** / file selector when address flows use **`navigator.geolocation`**.
3. **`AndroidWebViewController.setOnShowFileSelector`** returns **URI strings**, not raw paths.
4. **`loadRequest`** runs after **`WebViewWidget`** exists (post-frame after **`setState`**).
5. Use **HTTPS** for the hosted URL. If the host rejects default WebView user agents, set a **`User-Agent`** per your integration agreement.

### 7.7 Logging (optional)

Use stable tags in logcat (e.g. **`WEBVIEW_FILE:`**, **`WEBVIEW_JS:`**) to separate native picker issues from JavaScript errors.

---

## 8. Swift / Xcode implementation guide

Self-contained **UIKit** recipe using **`WKWebView`**, plus a **SwiftUI** host. Tested mentally against Apple’s WebKit documentation; **not compiled** in CI (no Xcode toolchain on the build host).

**Minimum platform:** **iOS 15.0+** for **`requestMediaCapturePermissionFor`** (`getUserMedia`); file inputs work on earlier iOS versions when usage strings are present.

### 8.1 Xcode project setup

1. Add a **`WKWebView`** to your scene (UIKit or SwiftUI wrapper below).
2. Set **Info.plist** usage descriptions ([§5.1](#51-layer-1--os-declaration-android-manifest--ios-infoplist)) — at minimum for identity and address flows:

```xml
<key>NSCameraUsageDescription</key>
<string>We use the camera to capture identity documents and selfies for verification.</string>
<key>NSMicrophoneUsageDescription</key>
<string>We use the microphone when a verification step records video with audio.</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>We use your photo library when you choose an existing document image.</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>We use your location when address verification asks for your current position.</string>
```

3. Enable **App Transport Security** for **HTTPS** only (default). Load the **`https://`** URL Cleared supplies — do not downgrade to HTTP.

### 8.2 `HostedVerificationWebViewController` (UIKit)

Replace **`ALLOWED_HOSTED_HOST`** and the sample **`initialURL`** with values from your Cleared integration agreement.

```swift
import UIKit
import WebKit

/// Hostname only (no scheme), e.g. `verify.example.cleared.id`
private let allowedHostedHost = "verify.example.cleared.id"

final class HostedVerificationWebViewController: UIViewController {
    private let initialURL: URL
    private var webView: WKWebView!

    init(initialURL: URL) {
        self.initialURL = initialURL
        super.init(nibName: nil, bundle: nil)
        guard let host = initialURL.host, host == allowedHostedHost, initialURL.scheme?.lowercased() == "https" else {
            preconditionFailure("Initial URL must be HTTPS on the Cleared-hosted host")
        }
    }

    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }

    override func viewDidLoad() {
        super.viewDidLoad()
        let config = WKWebViewConfiguration()
        config.allowsInlineMediaPlayback = true
        if #available(iOS 10.0, *) {
            config.mediaTypesRequiringUserActionForPlayback = []
        }
        webView = WKWebView(frame: .zero, configuration: config)
        webView.navigationDelegate = self
        webView.uiDelegate = self
        webView.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(webView)
        NSLayoutConstraint.activate([
            webView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            webView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            webView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
            webView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
        ])
        webView.load(URLRequest(url: initialURL))
    }
}

extension HostedVerificationWebViewController: WKNavigationDelegate {
    func webView(
        _ webView: WKWebView,
        decidePolicyFor navigationAction: WKNavigationAction,
        decisionHandler: @escaping (WKNavigationActionPolicy) -> Void
    ) {
        guard let url = navigationAction.request.url,
              url.scheme?.lowercased() == "https",
              url.host == allowedHostedHost else {
            decisionHandler(.cancel)
            return
        }
        decisionHandler(.allow)
    }
}

extension HostedVerificationWebViewController: WKUIDelegate {
    @available(iOS 15.0, *)
    func webView(
        _ webView: WKWebView,
        requestMediaCapturePermissionFor origin: WKSecurityOrigin,
        initiatedByFrame frame: WKFrameInfo,
        type: WKMediaCaptureType,
        decisionHandler: @escaping (WKPermissionDecision) -> Void
    ) {
        guard origin.host == allowedHostedHost, webView.url?.host == allowedHostedHost else {
            decisionHandler(.deny)
            return
        }
        decisionHandler(.grant)
    }
}
```

**File input:** On iOS, **`WKWebView`** normally surfaces the system picker / camera for **`<input type="file">`** without **`runOpenPanelWith`** (that delegate API targets macOS). If a step does nothing on tap, confirm Info.plist keys and that the page is on your **allowed host**.

**Geolocation:** With **`NSLocationWhenInUseUsageDescription`** set, WebKit can prompt when the page calls **`navigator.geolocation`**. If users denied location earlier, direct them to **Settings → Your app → Location**.

### 8.3 SwiftUI host

```swift
import SwiftUI
import WebKit

struct HostedVerificationWebView: UIViewControllerRepresentable {
    let initialURL: URL

    func makeUIViewController(context: Context) -> HostedVerificationWebViewController {
        HostedVerificationWebViewController(initialURL: initialURL)
    }

    func updateUIViewController(_ uiViewController: HostedVerificationWebViewController, context: Context) {}
}

struct VerificationScreen: View {
    var body: some View {
        HostedVerificationWebView(
            initialURL: URL(string: "https://verify.example.cleared.id/path-from-cleared")!
        )
    }
}
```

### 8.5 Optional debugging

Implement **`WKNavigationDelegate.webView(_:didFailProvisionalNavigation:withError:)`** and log **`WKScriptMessageHandler`** console forwarding only in non-production builds. Do not log document paths or capture contents.

### 8.6 Integration checklist

1. Info.plist usage strings for every sensor the hosted flow may use ([§5.1](#51-layer-1--os-declaration-android-manifest--ios-infoplist)).
2. **`WKNavigationDelegate`** restricts navigation to **HTTPS** on **`allowedHostedHost`** ([§5.5](#55-restrict-grants-to-the-hosted-origin)).
3. **`requestMediaCapturePermissionFor`** (**iOS 15+**) grants **`getUserMedia`** only for the allowed host ([§5.3](#53-layer-3--webview--engine-second-gate)).
4. Load the **`https://`** initial URL from Cleared after the **`WKWebView`** is in the hierarchy.
5. Physical device QA ([§14](#14-qa-checklist)) — the Simulator’s camera and location differ from production hardware.

---

## 9. React Native implementation guide

Uses **`react-native-webview`** [**17.2.0**](https://www.npmjs.com/package/react-native-webview/v/17.2.0) (current npm **latest** at publication). That release targets **React Native 0.80+** with the **New Architecture** enabled and **iOS 15.1+** ([library README](https://github.com/react-native-webview/react-native-webview/blob/master/packages/react-native-webview/README.md)). On older React Native versions, pin a **`react-native-webview`** major that matches your app and re-check props against that version’s **`WebViewTypes`**.

Props and behaviour below were verified against the **17.2.0** npm package (`lib/WebViewTypes.d.ts`, `android/.../RNCWebChromeClient.java`, `android/.../RNCWebViewModule.java`).

### 9.1 Dependencies

```bash
npm install react-native-webview@17.2.0
# or: yarn add react-native-webview@17.2.0
```

Rebuild the native app after install (`npx pod-install` on iOS).

**Expo:** run **`npx expo install react-native-webview`** so the SDK pins a compatible version. Declare iOS usage strings and Android permissions in **`app.json` / `app.config.js`** (same keys as [§5.1](#51-layer-1--os-declaration-android-manifest--ios-infoplist) and [§6](#6-android-manifest-and-package-visibility)) — Expo does not add camera / location / microphone text for you. Config plugins from third parties are only needed if you extend the default WebView native module.

### 9.2 What the library handles vs what you configure

| Capability | Android (`react-native-webview` 17.2.0) | iOS (`react-native-webview` 17.2.0) | Your app must still |
|------------|----------------------------------------|-------------------------------------|---------------------|
| **`<input type="file">`**, capture, images / video / PDF | **`onShowFileChooser`** → **`RNCWebViewModule.startPhotoPickerIntent`** (camera permission request, **`content:`** / **`FileProvider`** URIs) | **WKWebView** system UI | Manifest **[§6](#6-android-manifest-and-package-visibility)**, **`<queries>`**, Info.plist usage strings |
| **`getUserMedia`** | **`onPermissionRequest`** → runtime **CAMERA** / **RECORD_AUDIO** | **`mediaCapturePermissionGrantType`** (**iOS 15+**, default **`prompt`**) | OS declarations; on iOS prefer **`grantIfSameHostElsePrompt`** or **`grantIfSameHostElseDeny`** plus allowed-host checks in navigation |
| **`navigator.geolocation`** | **`onGeolocationPermissionsShowPrompt`**; requires **`geolocationEnabled={true}`** (default **`false`**) | WebKit + **`NSLocationWhenInUseUsageDescription`** | Android location permissions; user grant on both platforms |
| Inline media playback | N/A | **`allowsInlineMediaPlayback`**, **`mediaPlaybackRequiresUserAction={false}`** when pages embed preview video | — |
| Custom file-chooser replacement | No documented public prop | — | Fork / **`nativeConfig`** only if default picker fails your MIME mix |

The library does **not** expose Flutter-style **`setOnShowFileSelector`**; on Android you rely on its built-in chooser unless you ship a custom native WebView.

### 9.3 Example screen (TypeScript)

Replace **`ALLOWED_HOSTED_HOST`** and the sample URI with Cleared-provided values. Props match **`react-native-webview@17.2.0`** type definitions; verified with TypeScript against those definitions (stubbed React Native types).

```tsx
import React, { useCallback, useMemo, useRef } from 'react';
import { Platform, StyleSheet, View } from 'react-native';
import { WebView, type WebViewMessageEvent } from 'react-native-webview';

const ALLOWED_HOSTED_HOST = 'verify.example.cleared.id';

type Props = { uri: string };

export function HostedVerificationWebView({ uri }: Props) {
  const webViewRef = useRef<WebView>(null);

  const source = useMemo(() => {
    const parsed = new URL(uri);
    if (parsed.protocol !== 'https:' || parsed.hostname !== ALLOWED_HOSTED_HOST) {
      throw new Error('URI must be HTTPS on the Cleared-hosted host');
    }
    return { uri: parsed.toString() };
  }, [uri]);

  const onShouldStartLoadWithRequest = useCallback((request: { url: string }) => {
    try {
      const next = new URL(request.url);
      return next.protocol === 'https:' && next.hostname === ALLOWED_HOSTED_HOST;
    } catch {
      return false;
    }
  }, []);

  return (
    <View style={styles.flex}>
      <WebView
        ref={webViewRef}
        source={source}
        originWhitelist={['https://*']}
        javaScriptEnabled
        domStorageEnabled
        allowsInlineMediaPlayback
        mediaPlaybackRequiresUserAction={false}
        geolocationEnabled={Platform.OS === 'android'}
        mediaCapturePermissionGrantType="grantIfSameHostElsePrompt"
        onShouldStartLoadWithRequest={onShouldStartLoadWithRequest}
        onMessage={(_event: WebViewMessageEvent) => {
          /* noop — required if you add injectedJavaScript later */
        }}
        onError={(event) => {
          console.warn('WebView error', event.nativeEvent);
        }}
      />
    </View>
  );
}

const styles = StyleSheet.create({ flex: { flex: 1 } });
```

Mount **`HostedVerificationWebView`** only after any native permission education UI you use; the library requests **CAMERA** / **MIC** / **location** when the page needs them.

### 9.4 Android manifest

Use the same **[§6](#6-android-manifest-and-package-visibility)** manifest block as Flutter. React Native merges permissions from **`android/app/src/main/AndroidManifest.xml`** (or Expo **`android.permissions`**).

### 9.5 Optional debugging

- **Android:** enable **`webviewDebuggingEnabled={true}`** in debug builds ([`Reference.md`](https://github.com/react-native-webview/react-native-webview/blob/master/packages/react-native-webview/docs/Reference.md#webviewdebuggingenabled)) and attach Chrome **remote debugging** to inspect console errors.
- **iOS:** Safari **Develop** menu → simulator / device → WKWebView.

### 9.6 Integration checklist

1. Pin **`react-native-webview@17.2.0`** (or Expo’s compatible build) and rebuild native projects.
2. **Android:** manifest + **`<queries>`**; **`geolocationEnabled={true}`** when address flows use geolocation.
3. **iOS:** Info.plist usage strings; **`mediaCapturePermissionGrantType`** aligned with [§5.5](#55-restrict-grants-to-the-hosted-origin).
4. **`onShouldStartLoadWithRequest`** / **`originWhitelist`** restrict navigation to the Cleared host.
5. **HTTPS** `source.uri` only; set **`userAgent`** if Cleared requires a custom agent string.
6. Physical-device QA ([§14](#14-qa-checklist)).

---

## 10. Integration paths across stacks

| Stack | Guide | When to use |
|-------|--------|-------------|
| **Flutter** | [§7](#7-flutter-implementation-guide) | **`webview_flutter`** + **`webview_flutter_android`** — explicit **`setOnShowFileSelector`**, geolocation callbacks, and **`onPermissionRequest`**. |
| **Swift / Xcode** | [§8](#8-swift--xcode-implementation-guide) | Native iOS apps using **`WKWebView`** (UIKit or SwiftUI). |
| **React Native** | [§9](#9-react-native-implementation-guide) | Cross-platform apps using **`react-native-webview`** — Android chooser and permission bridges are largely built in. |

Cleared’s own mobile shells may use **Flutter**, but the same **Cleared-hosted HTTPS URLs** and WebView contracts apply to **Swift** and **React Native** integrations.

**Plain Android (Kotlin / Java)** without these wrappers: implement **`WebChromeClient.onShowFileChooser`**, **`onPermissionRequest`**, geolocation prompts, and valid **`file:` / `content:`** URIs per [§2](#2-background-android-webview-and-file-uploads)–[§4](#4-the-file-uri-contract-critical). See [Android `WebChromeClient` documentation](https://developer.android.com/reference/android/webkit/WebChromeClient#onShowFileChooser(android.webkit.WebView,%20android.webkit.ValueCallback%3Candroid.net.Uri[]%3E,%20android.webkit.WebChromeClient.FileChooserParams)).

---

## 11. iOS notes

Applies to **Swift [§8](#8-swift--xcode-implementation-guide)**, **Flutter** via **`webview_flutter_wkwebview`**, and **React Native** on iOS.

- **`WKWebView`** usually handles **`<input type="file">`** without a custom chooser bridge; usage descriptions are still mandatory.
- **Info.plist** ([§5.1](#51-layer-1--os-declaration-android-manifest--ios-infoplist)): **`NSCameraUsageDescription`**, **`NSMicrophoneUsageDescription`**, **`NSPhotoLibraryUsageDescription`**, **`NSPhotoLibraryAddUsageDescription`** when saving to the library, **`NSLocationWhenInUseUsageDescription`** for address geolocation.
- **`getUserMedia`:** implement **`requestMediaCapturePermissionFor`** in native Swift, or set **`mediaCapturePermissionGrantType`** in React Native (**iOS 15+**). Restrict grants to the allowed hosted host ([§5.5](#55-restrict-grants-to-the-hosted-origin)).
- **Flutter:** optional **`WebKitWebViewControllerCreationParams`** — **`allowsInlineMediaPlayback: true`**, **`mediaTypesRequiringUserAction: const <PlaybackMediaTypes>{}`** (see [§7.2](#72-create-the-webviewcontroller-permissions--android-file-selector)).
- **React Native:** **`allowsInlineMediaPlayback`**, **`mediaPlaybackRequiresUserAction={false}`** for in-page previews ([§9.3](#93-example-screen-typescript)).

---

## 12. Hosted page behaviour (summary)

Typical identity flows in a WebView:

- **`<input type="file">`** with **`accept="image/*"`** or **`video/*`**, sometimes with **`capture`** for direct camera.
- JavaScript listening for **`change`** and reading **`files`**.
- Some steps may rely on **camera capture only**; your **`onShowFileChooser`** / **`setOnShowFileSelector`** implementation should still honour **`capture`** for images when the page requests it.

**Address verification (same WebView host):**

- **`navigator.geolocation`** — **Android:** **Flutter:** **`setGeolocationPermissionsPromptCallbacks`**; **React Native:** **`geolocationEnabled={true}`** (library geolocation prompt); **Kotlin:** **`WebChromeClient.onGeolocationPermissionsShowPrompt`**. Declare **`ACCESS_FINE_LOCATION`** / **`ACCESS_COARSE_LOCATION`** and grant runtime location only for your **allowed hosted origin** ([§5.5](#55-restrict-grants-to-the-hosted-origin)). **iOS (Swift / Flutter / React Native):** **`NSLocationWhenInUseUsageDescription`** and user grant via system settings.
- **Cleared-hosted pages** call **`getCurrentPosition`** with **moderate** options (not **high accuracy** with a **short timeout**): embedded **WebView** often needs longer to obtain a fix than **Chrome** on the same device, and the same error UI is shown for **timeout** and **permission denied**. If you fork the hosted UI, keep the same pattern for WebView parity.
- **Android WebView (Flutter):** call **`AndroidWebViewController.setGeolocationEnabled(true)`** when configuring the controller.
- **Proof-of-address file** — Prefer an explicit **`accept`** that includes **PDF** (e.g. `image/*` and `application/pdf`). **Flutter:** empty **`accept`** → **`FileType.any`** in **`setOnShowFileSelector`**. **React Native:** rely on the built-in chooser’s MIME handling; if PDFs are excluded, confirm **`accept`** on the hosted page rather than inventing a custom bridge unless necessary.

Coordinate **environment URLs** (e.g. QA vs production) with Cleared as part of your rollout.

---

## 13. Troubleshooting

| Symptom | Likely cause | Action |
|--------|----------------|--------|
| Tap upload / take photo, nothing happens (Android) | Missing file chooser bridge | **Flutter:** **`setOnShowFileSelector`** ([§7](#7-flutter-implementation-guide)); **React Native:** ensure **`react-native-webview`** native module is linked and activity is not null; **Kotlin:** **`onShowFileChooser`** ([§3](#3-android-required-native-behaviour)) |
| Tap upload, nothing happens (iOS) | Missing Info.plist usage strings | Add camera / photo keys ([§5.1](#51-layer-1--os-declaration-android-manifest--ios-infoplist), [§11](#11-ios-notes)) |
| Logcat: `invalid Uri` + raw `/data/...` path | Path returned without `file:` / `content:` | **Flutter:** URI normalisation ([§4](#4-the-file-uri-contract-critical), [§7.3](#73-normalise-paths-to-file--content-uris-required-on-android)); **React Native:** rare with stock module — check custom native overrides |
| Camera opens, then page unchanged | URI issue or JS error | Fix URI (Flutter); inspect WebView console ([§9.5](#95-optional-debugging)) |
| Camera never opens | Permission or intent resolution | Runtime + manifest permissions; `<queries>` ([§6](#6-android-manifest-and-package-visibility)) |
| Gallery empty / cannot pick | Media permissions on API 33+ | `READ_MEDIA_*` |
| Black in-page preview but file upload works | `getUserMedia` not granted at Layer 3 | **Flutter:** **`onPermissionRequest`**; **Swift:** **`requestMediaCapturePermissionFor`**; **React Native:** **`mediaCapturePermissionGrantType`**; all over **HTTPS** ([§5.3](#53-layer-3--webview--engine-second-gate)) |
| Repeated iOS camera/mic prompts | Default **`prompt`** grant type | **React Native:** set **`mediaCapturePermissionGrantType`**; **Swift:** grant only for allowed host ([§5.5](#55-restrict-grants-to-the-hosted-origin)) |
| “Could not get your location” in WebView; Chrome OK | Timeout, OS location denied for **your app**, or missing Android geolocation enablement | **Flutter:** **`setGeolocationPermissionsPromptCallbacks`** + **`setGeolocationEnabled(true)`**; **React Native:** **`geolocationEnabled={true}`**; grant **Location** in system settings ([§12](#12-hosted-page-behaviour-summary)) |

---

## 14. QA checklist

Test on **physical devices** (WebView behaviour differs from desktop Chrome and from emulators).

**Android (Flutter [§7](#7-flutter-implementation-guide), React Native [§9](#9-react-native-implementation-guide))**

- [ ] **ID front / back (image):** Camera and gallery paths both advance the step.
- [ ] **Selfie (image, often front camera):** Capture completes and the step advances.
- [ ] **Video step (if the flow includes it):** Record or pick video; page validation (e.g. length) passes.
- [ ] **Cancel picker:** No crash; user can retry.
- [ ] **Deny camera permission:** Your app shows a clear message or retry path.
- [ ] **Cold start (Flutter):** No race where **`loadRequest`** runs before the platform **`WebView`** exists (post-frame after **`setState`** with controller).
- [ ] **Address “Get location”:** Completes in embedded WebView; user granted **Location** to **your** app.

**iOS (Swift [§8](#8-swift--xcode-implementation-guide), Flutter, React Native)**

- [ ] **ID / selfie file steps:** Camera and library paths advance the step.
- [ ] **In-page camera preview (`getUserMedia`):** Preview is not black after granting permission.
- [ ] **Address geolocation:** **`NSLocationWhenInUseUsageDescription`** present; step completes on device.
- [ ] **Navigation lock:** Tapping in-flow links stays on the **allowed hosted host**.

---

## 15. Security and privacy notes

- Load hosted pages over **HTTPS** (`getUserMedia` and modern file APIs expect a secure context).
- Restrict WebView **navigation** and **permission grants** to the **hosted origin** Cleared assigns ([§5.5](#55-restrict-grants-to-the-hosted-origin)); do not grant camera, microphone, or location to third-party hosts loaded by mistake.
- Avoid logging **full paths** or **PII** in production; use redacted diagnostics.
- Define retention and deletion for any cached media under your agreements.
- Prefer **`FileProvider`** with **`exported="false"`** when sharing **`content://`** URIs into WebView on strict Android devices.

---

## Support

For **session APIs**, **authentication headers**, **allowed origins**, or **hosted URL** details, use your **Cleared integration or technical contact**. This document covers **native WebView integration** only.

---

## Document history

| Version | Date | Notes |
|---------|------|--------|
| 1.0 | 2026-04-27 | First published implementation guide |
| 1.1 | 2026-04-27 | Flutter + Kotlin snippets |
| 1.2 | 2026-04-27 | Clarified client integration tone; retitled sections |
| 1.3 | 2026-04-27 | Address verification: geolocation + PDF / empty-`accept` file picker notes ([§12](#12-hosted-page-behaviour-summary)) |
| 1.4 | 2026-04-27 | Flutter-first guide: removed Kotlin sample block; stack choice section (now [§10](#10-integration-paths-across-stacks)) |
| 1.5 | 2026-04-27 | §5 expanded: manifest, runtime, and WebView permission bridges (“entitling” the WebView) |
| 1.6 | 2026-04-27 | WebView geolocation: **`setGeolocationEnabled(true)`**, hosted **`getCurrentPosition`** tuning vs Chrome, troubleshooting + QA |
| 1.7 | 2026-12-29 | Swift (**WKWebView**) and React Native (**`react-native-webview` 17.2.0**) guides; §5.5 hosted-origin allow-list; cross-stack troubleshooting, QA, and security ([§8](#8-swift--xcode-implementation-guide), [§9](#9-react-native-implementation-guide), [§10](#10-integration-paths-across-stacks)) |
