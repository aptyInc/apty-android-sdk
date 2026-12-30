# Apty Android SDK: release artifact checks

**Verdict: PASS**

- Commit: `c957dc557878c33b60d6aab782b458befc2900e5`
- Apty version: 1.0.0
- Generated: 2026-12-30T09:01:52.159Z
- Tools: ndk 27.1.12297006; build-tools 37.0.0; javac javac 17.0.21.1; node v24.21.0
- Release-strict (EXPIRES release entries enforced): yes

## Artifacts

| Artifact | SHA-256 | Size (bytes) |
| --- | --- | --- |
| sdk | 66c6168de62da28ba1acc1182b3a826eba59a39e38b89049b0032d755a35b9ff | 2123802 |
| core | 866e4520b26cdf026eb7569063b87988c2b80d56aabd28e04857b24db70a5ed7 | 252608 |

## Summary

| Layer | Result | Failures | Allowed items |
| --- | --- | --- | --- |
| 1. Source scan | PASS | 0 | 62 |
| 2. Our bytecode | PASS | 0 | 0 |
| 3. Third-party bytecode | PASS | 0 | 76 |
| 4. Hidden APIs (veridex) | PASS | 0 | 3 |
| 5. Native libraries | PASS | 0 | 31 |
| 6. Manifests, assets, resources, debuggable | PASS | 0 | 10 |
| 7. Consumer ProGuard/R8 rules | PASS | 0 | 8 |
| 8. Licences and SBOM | PASS | 0 | 10 |
| 9. Known vulnerabilities | PASS | 0 | 0 |
| 10. Sizes | PASS | 0 | 0 |

## 1. Source scan

Result: **PASS**

- 163 source files scanned under sdk-android/sdk/src/main/java, core-android/src/main/java, sdk-android/yoga/java.
- Network entries: the gate proves the named rule's guard is called in the named file, not that it guards that exact call; each site is reviewed in network-sites.txt.

### Allowed, with reasons

| List | Subject | Literal | Reason |
| --- | --- | --- | --- |
| source.txt | sdk-android/yoga/java/ai/apty/yoga/YogaNative.java | System.loadLibrary("aptyyoga") | loads our own vendored, renamed Yoga (libaptyyoga.so, built from yoga/ in this repo); spec §6 ruling allows our bundled native libraries |
| source.txt | core-android/src/main/java/ai/apty/core/AppWindows.kt | TOOLBAR_TYPE = 1005 | the @hide window type value is only compared with the public WindowManager.LayoutParams.type field; nothing hidden is called or read |
| source.txt | core-android/src/main/java/ai/apty/core/AppWindows.kt | text toolbar (type 1005) | a KDoc comment naming the same compared value; no code |
| source.txt | core-android/src/main/java/ai/apty/core/AppWindows.kt | "android.widget.PopupWindow\$PopupDecorView" | compared with view.javaClass.name only; no class is loaded or called by name |
| source.txt | core-android/src/main/java/ai/apty/core/AppWindows.kt | "android.widget.PopupWindow\$PopupBackgroundView" | compared with view.javaClass.name only; no class is loaded or called by name |
| source.txt | core-android/src/main/java/ai/apty/core/AppWindows.kt | "android.widget.Editor\$" | a name prefix compared with view.javaClass.name only; no class is loaded or called by name |
| source.txt | core-android/src/main/java/ai/apty/core/AppWindows.kt | "androidx.compose.ui.platform.AbstractComposeView" | compared with names from a Class.getSuperclass walk (java.lang.Class metadata, not java.lang.reflect); nothing is invoked |
| source.txt | core-android/src/main/java/ai/apty/core/ScreenPicture.kt | "androidx.compose.ui.platform.AndroidComposeView" | compared with view.javaClass.name only; no class is loaded or called by name |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderViews.kt | "androidx.view.accessibility.AccessibilityNodeInfoCompat.TOOLTIP_TEXT_KEY" | an AccessibilityNodeInfo extras key string, as AndroidX sets it; data, not a class lookup |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderViews.kt | "android.widget.Button" | AccessibilityNodeInfo.className role name, as React Native Android sets it; a string handed to accessibility services, never loaded |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderViews.kt | "android.widget.ImageButton" | AccessibilityNodeInfo.className role name; never loaded |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderViews.kt | "android.widget.ImageView" | AccessibilityNodeInfo.className role name; never loaded |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderViews.kt | "android.widget.TextView" | AccessibilityNodeInfo.className role name; never loaded |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderViews.kt | "android.widget.CheckBox" | AccessibilityNodeInfo.className role name; never loaded |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderViews.kt | "android.widget.RadioButton" | AccessibilityNodeInfo.className role name; never loaded |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderViews.kt | "android.widget.Switch" | AccessibilityNodeInfo.className role name; never loaded |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderViews.kt | "android.widget.ToggleButton" | AccessibilityNodeInfo.className role name; never loaded |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderViews.kt | "android.widget.ProgressBar" | AccessibilityNodeInfo.className role name; never loaded |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/WebViewer.kt | evaluateJavascript(PAUSE_MEDIA, null) (2 sites) | runs one fixed constant script (PAUSE_MEDIA) that pauses audio/video when the viewer hides; no outside data, no JavaScript bridge |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/WebViewer.kt | pageAddress?.let(web::loadUrl) | loads only pageAddress, the URL as env.fetch.address checked it (https only in release, Task 9), before the WebView is made; JavaScript bridge, file and content access off, mixed content never allowed |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/WebViewer.kt | loadDataWithBaseURL(MediaPages.EMBED_ORIGIN, MediaPages.embedPage(content.url), HTML, UTF8, null) | our own embed page, built only after WebViewer.embeddable accepted the https URL |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/WebViewer.kt | page?.loadDataWithBaseURL(null, html, HTML, UTF8, null) | the SVG/text viewer's own HTML with a null base URL, so it gets no origin and no network or file access |
| source.txt | core-android/src/main/java/ai/apty/core/LayoutObserver.kt | `ViewRootImpl` | a comment explaining why the observer does not depend on ViewRootImpl; no code. :core is frozen (phase 7 rule), so the comment is not reworded |
| source.txt | core-android/src/main/java/ai/apty/core/VirtualNodes.kt | `Modifier.semantics { testTagsAsResourceId = true }` | a comment telling app authors about a public Compose semantics flag; the SDK never sets it. :core is frozen |
| source.txt | core-android/src/main/java/ai/apty/core/ScrollReveal.kt | "androidx.core.widget.NestedScrollView" | compared with names from a Class.getSuperclass walk; nothing is loaded or invoked |
| source.txt | core-android/src/main/java/ai/apty/core/VirtualNodes.kt | "androidx.compose.ui.platform.AndroidComposeView" | compared with view.javaClass.name only; nothing is loaded or invoked |
| source.txt | core-android/src/main/java/ai/apty/core/VirtualNodes.kt | "android.widget.EditText" | compared with class names only; never loaded |
| source.txt | core-android/src/main/java/ai/apty/core/VirtualNodes.kt | "android.view.View" (2 sites) | a default class-name value for captured nodes; never loaded |
| source.txt | core-android/src/main/java/ai/apty/core/VirtualNodes.kt | "android.widget.ScrollView" | a class-name value reported for scrollable Compose nodes; never loaded |
| source.txt | core-android/src/main/java/ai/apty/core/VirtualNodes.kt | "android.widget.HorizontalScrollView" | a class-name value reported for scrollable Compose nodes; never loaded |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/WebViewer.kt | javaScriptEnabled = true | the media viewers (Office, embed pages) need JavaScript; there is no JavaScript bridge (addJavascriptInterface can never be listed) and only https pages load in release |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/WebViewer.kt | allowFileAccess = false | file:// access is switched off for every viewer |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/WebViewer.kt | allowContentAccess = false | content:// access is switched off for every viewer |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/WebViewer.kt | mixedContentMode = WebSettings.MIXED_CONTENT_NEVER_ALLOW | an https page can never load http subresources |
| source.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/WebViewer.kt | safeBrowsingEnabled = true | Google Safe Browsing stays on for viewer pages |
| log-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/AptyDependencies.kt | Log.println(priority, tag, message) | the SDK's one Logcat funnel; its callers pass exception class names, protocol ids and counts, never URLs, bodies or text |
| log-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/loader/ManagedConfiguration.kt | Log.e(TAG, message) | logs a refused MDM key by name, never its value (test rejectionIsLoggedByKeyNeverByValue) |
| log-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/runtime/QuickJsEngine.kt | Log.w(TAG, "a promise rejection was not handled") | a fixed sentence with no data |
| log-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/runtime/RuntimeEngine.kt | log("warn", "unhandled promise rejection: $text") | a runtime log line: it goes only to the DebugMirror, which exists only in a debuggable host app (DebugMirror.create), never to Logcat in release |
| log-sites.txt | core-android/src/main/java/ai/apty/core/VirtualNodes.kt | Log.w(TAG, "scrollToward: scan budget spent after ${budget.probes} probe(s)") | a probe count only, no user data; :core is frozen and Q6 kept these release logs |
| log-sites.txt | core-android/src/main/java/ai/apty/core/VirtualNodes.kt | Log.w( TAG, "scan: ${entries.size} node(s), $probes probe(s), " | node and probe counts and timings only, no user data; Q6 kept these release logs |
| log-sites.txt | core-android/src/main/java/ai/apty/core/VirtualNodes.kt | Log.i(TAG, "scan: ${entries.size} node(s), ids $firstHitId..$lastHitId | node counts, id ranges and timings only, no user data; Q6 kept these release logs |
| log-sites.txt | core-android/src/main/java/ai/apty/core/VirtualNodes.kt | Log.i( TAG, "scan: ${slice.hits.size} node(s), ids ${s.firstUsableId}..${s.lastUsableId} | node counts, id ranges and timings only, no user data; Q6 kept these release logs |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/runtime/Fetcher.kt | client.newCall(request) | rule webUrl: the runtime's fetch URL passes ManagedConfiguration.webHttpUrl in buildRequest, else FetchException (Task 9) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/runtime/Fetcher.kt | Request.Builder().url(url).headers(headers.build()).method(method, body).build() | rule webUrl: built from the HttpUrl that webHttpUrl returned (Task 9) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/runtime/HostCalls.kt | Request.Builder().url(target) | rule webUrl: postJson's URL passes ManagedConfiguration.webHttpUrl, else HostArgs.bad (Task 9) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/runtime/HostCalls.kt | env.post.newCall(request) | rule webUrl: sends the request built from the webHttpUrl-checked URL (Task 9) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/runtime/ChatStreamer.kt | client.newCall(request(target, body)) | rule webUrl: the chat URL passes ManagedConfiguration.webHttpUrl in start, else HostArgs.bad and no event (Task 9) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/runtime/ChatStreamer.kt | Request = Request.Builder().url(url) | rule webUrl: request() takes only the HttpUrl that webHttpUrl returned (Task 9) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderImages.kt | client.newCall(request) | rule webUrl: requestFor returns null unless ManagedConfiguration.webHttpUrl accepts the image URL (Task 9) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/render/RenderImages.kt | Request.Builder().url(it).build() | rule webUrl: built inside webHttpUrl(...)?.let (Task 9) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/loader/RuntimeResolver.kt | Request.Builder().url(url) | rule webUrl: download() takes the runtime URL only through ManagedConfiguration.webHttpUrl, else Download.Failed (Task 9's sixth site) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/loader/RuntimeResolver.kt | client.newCall(request) | rule webUrl: sends the request built from the webHttpUrl-checked runtime URL (Task 9) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/WebViewer.kt | pageAddress?.let(web::loadUrl) | rule webUrl: a Content.Page loads only pageAddress, which env.fetch.address (ManagedConfiguration.webUrl) returned; null stops the viewer with onError (Task 9) |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/MediaFetch.kt | Request.Builder().url(it) | rule webUrl: the media address comes from ManagedConfiguration.webUrl in the same function |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/media/MediaFetch.kt | client.newCall(request) | rule webUrl: sends the request built from the webUrl-checked address |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/runtime/FontLoader.kt | Request.Builder().url(remote) | rule https-only: remote is url.toHttpUrlOrNull()?.takeIf { it.isHttps }, https even in a debug host |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/runtime/FontLoader.kt | client.newCall(request) | rule https-only: sends only the https font request built above |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/loader/AppConfigClient.kt | Request.Builder().url(url) | rule webUrl in sdk-android/sdk/src/main/java/ai/apty/android/AptyController.kt: the content URL is one Apty.start/MDM gave and AptyController checked with ManagedConfiguration.webUrl before any request |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/loader/AppConfigClient.kt | client.newCall(request) | rule webUrl in sdk-android/sdk/src/main/java/ai/apty/android/AptyController.kt: sends the request for that checked content URL |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/loader/RuntimeReporter.kt | Request.Builder().url(url).header(TOKEN_HEADER, author.token) | rule webUrl in sdk-android/sdk/src/main/java/ai/apty/android/AptyController.kt: the server URL is the start/MDM URL AptyController checked with ManagedConfiguration.webUrl |
| network-sites.txt | sdk-android/sdk/src/main/java/ai/apty/android/loader/RuntimeReporter.kt | http.post.newCall(request) | rule webUrl in sdk-android/sdk/src/main/java/ai/apty/android/AptyController.kt: sends the report to that checked server URL |

## 2. Our bytecode

Result: **PASS**

- java.lang.Class metadata reads (allowed, counted): getName 8, getSimpleName 66, getSuperclass 3; System.loadLibrary("aptyyoga") from YogaNative: 1.

### Kotlin `internal`, reachable from Java (public in bytecode, `$`-mangled)

| AAR | Class | Member |
| --- | --- | --- |
| sdk | ai.apty.android.Apty | public final ai.apty.android.AptyController getController$sdk(); |
| sdk | ai.apty.android.Apty | public final void setController$sdk(ai.apty.android.AptyController); |
| sdk | ai.apty.android.Apty | public final kotlin.jvm.functions.Function1<android.content.Context, ai.apty.android.AptyDependencies> getDependencies$sdk(); |
| sdk | ai.apty.android.Apty | public final void setDependencies$sdk(kotlin.jvm.functions.Function1<? super android.content.Context, ai.apty.android.AptyDependencies>); |
| sdk | ai.apty.android.Apty | public final kotlin.jvm.functions.Function1<android.content.Context, java.lang.String> getProcessName$sdk(); |
| sdk | ai.apty.android.Apty | public final void setProcessName$sdk(kotlin.jvm.functions.Function1<? super android.content.Context, java.lang.String>); |
| sdk | ai.apty.android.Apty | public final kotlin.jvm.functions.Function1<java.lang.String, kotlin.Unit> getLog$sdk(); |
| sdk | ai.apty.android.Apty | public final void setLog$sdk(kotlin.jvm.functions.Function1<? super java.lang.String, kotlin.Unit>); |
| sdk | ai.apty.android.Apty | public final ai.apty.android.ScreenDeclarations getScreens$sdk(); |
| sdk | ai.apty.android.Apty | public final ai.apty.android.GuideList getGuideList$sdk(); |
| sdk | ai.apty.android.Apty | public final void screenReleased$sdk(ai.apty.android.AptyScreen); |
| sdk | ai.apty.android.Apty | public final void resetForTesting$sdk(); |
| sdk | ai.apty.android.Apty | public final android.app.Activity activityOf$sdk(android.content.Context); |
| sdk | ai.apty.android.AptyController$Companion | public final java.util.List<java.lang.String> getHOST_CAPABILITIES$sdk(); |
| sdk | ai.apty.android.AptyController | public final java.lang.String sessionConfig$sdk(ai.apty.android.loader.AppConfig, java.lang.String, ai.apty.android.loader.AppConfig$Environment, ai.apty.android.AptyController$Target); |
| sdk | ai.apty.android.AptyScreen | public final java.lang.String getToken$sdk(); |
| sdk | ai.apty.android.GuideList | public final void clearForTesting$sdk(); |
| sdk | ai.apty.android.ScreenDeclarations | public final void clearForTesting$sdk(); |
| sdk | ai.apty.android.loader.RuntimeStore$Attempt | public static final void write$Self$sdk(ai.apty.android.loader.RuntimeStore$Attempt, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| sdk | ai.apty.android.media.ImageViewer | public final void decoded$sdk(android.graphics.drawable.Drawable); |
| sdk | ai.apty.android.media.PdfViewer | public final java.io.File getFile$sdk(); |
| sdk | ai.apty.android.media.PdfViewer | public final java.util.Set<java.lang.Integer> getHeldPages$sdk(); |
| sdk | ai.apty.android.media.PdfViewer | public final long getHeldBytes$sdk(); |
| sdk | ai.apty.android.media.VideoViewer | public final android.widget.VideoView getVideo$sdk(); |
| sdk | ai.apty.android.media.VideoViewer | public final android.widget.MediaController getControls$sdk(); |
| sdk | ai.apty.android.media.VideoViewer | public final boolean getPausedNow$sdk(); |
| sdk | ai.apty.android.render.RenderHost | public final boolean getEngineHalted$sdk(); |
| sdk | ai.apty.android.render.RenderNode | public final void setProps$sdk(kotlinx.serialization.json.JsonObject); |
| sdk | ai.apty.android.render.RenderNode | public final void setText$sdk(java.lang.String); |
| sdk | ai.apty.android.render.RenderNode | public final void setParent$sdk(java.lang.Integer); |
| sdk | ai.apty.android.render.RenderNode | public final java.util.List<java.lang.Integer> getChildIds$sdk(); |
| sdk | ai.apty.android.render.RenderScrollMotion | public final android.animation.ValueAnimator getRunningAnimation$sdk(); |
| sdk | ai.apty.android.runtime.BlurEvent | public static final void write$Self$sdk(ai.apty.android.runtime.BlurEvent, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| sdk | ai.apty.android.runtime.CaptureSurface | public static final void write$Self$sdk(ai.apty.android.runtime.CaptureSurface, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| sdk | ai.apty.android.runtime.DeviceInfo | public static final void write$Self$sdk(ai.apty.android.runtime.DeviceInfo, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| sdk | ai.apty.android.runtime.FontLoader | public final okhttp3.OkHttpClient getClient$sdk(); |
| sdk | ai.apty.android.runtime.InputEvent | public static final void write$Self$sdk(ai.apty.android.runtime.InputEvent, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| sdk | ai.apty.android.runtime.LayerSizeEvent | public static final void write$Self$sdk(ai.apty.android.runtime.LayerSizeEvent, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| sdk | ai.apty.android.runtime.MeasuredSize | public static final void write$Self$sdk(ai.apty.android.runtime.MeasuredSize, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| sdk | ai.apty.android.runtime.PointEvent | public static final void write$Self$sdk(ai.apty.android.runtime.PointEvent, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| sdk | ai.apty.android.runtime.PostReply | public static final void write$Self$sdk(ai.apty.android.runtime.PostReply, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| core | ai.apty.core.CapturedNode | public static final void write$Self$core(ai.apty.core.CapturedNode, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| core | ai.apty.core.ComposeIdScanner | public final long now$core(); |
| core | ai.apty.core.DeviceMemory | public final void reloadForTest$core(); |
| core | ai.apty.core.ElementCapability | public static final void write$Self$core(ai.apty.core.ElementCapability, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| core | ai.apty.core.FieldValueReader | public final java.lang.String read$core(android.view.View); |
| core | ai.apty.core.HierarchySerializer | public final boolean isGenerated$core(int); |
| core | ai.apty.core.InputObserver | public final kotlin.jvm.functions.Function1<android.view.View, java.lang.Boolean> getKeyboardShown$core(); |
| core | ai.apty.core.InputObserver | public final void setKeyboardShown$core(kotlin.jvm.functions.Function1<? super android.view.View, java.lang.Boolean>); |
| core | ai.apty.core.InputObserver | public final void focusChanged$core(android.view.View); |
| core | ai.apty.core.NodeState | public static final void write$Self$core(ai.apty.core.NodeState, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| core | ai.apty.core.Rect | public static final void write$Self$core(ai.apty.core.Rect, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| core | ai.apty.core.ScrollState | public static final void write$Self$core(ai.apty.core.ScrollState, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| core | ai.apty.core.SecureStore$Sealed | public static final void write$Self$core(ai.apty.core.SecureStore$Sealed, kotlinx.serialization.encoding.CompositeEncoder, kotlinx.serialization.descriptors.SerialDescriptor); |
| core | ai.apty.core.ValueChangeObserver$Companion | public final java.lang.String valueToken$core(android.view.View); |
| core | ai.apty.core.ValueChangeObserver$Companion | public final java.lang.String valueToken$core(android.view.View, java.lang.Integer); |
| core | ai.apty.core.VirtualNodes | public final ai.apty.core.VirtualNodes$Descent children$core(android.view.View, java.lang.String, int[], java.lang.Long); |
| core | ai.apty.core.VirtualNodes | public final ai.apty.core.VirtualNodes$FieldProbe focusedField$core(android.view.View, java.lang.Integer, int); |
| core | ai.apty.core.VirtualNodes | public final ai.apty.core.VirtualNodes$ValueReading valueControlAt$core(android.view.View, int, int); |
| core | ai.apty.core.VirtualNodes | public final ai.apty.core.VirtualNodes$ValueReading valueControl$core(android.view.View, int); |
| core | ai.apty.core.VirtualNodes | public final java.util.Set<java.lang.String> getComposeHostClassNames$core(); |
| core | ai.apty.core.VirtualNodes | public final ai.apty.core.ComposeIdScanner getScanner$core(); |
| core | ai.apty.core.VirtualNodes | public final ai.apty.core.ComposeIdScanner replaceScanner$core(ai.apty.core.ComposeIdScanner); |
| core | ai.apty.core.VirtualNodes | public final void clearCompleted$core(); |
| core | ai.apty.core.VirtualNodes | public final ai.apty.core.ScanStats getLastStats$core(); |
| core | ai.apty.core.VirtualNodes | public final void setLastStats$core(ai.apty.core.ScanStats); |
| core | ai.apty.core.VirtualNodes | public final boolean isComposeHost$core(android.view.View); |
| core | ai.apty.core.VirtualNodes | public final ai.apty.core.CapturedNode toNode$core(ai.apty.core.VirtualNodes$Entry, java.lang.String, int[], double, boolean); |
| core | ai.apty.core.VirtualNodes | public final java.lang.String scrollClass$core(java.lang.String, boolean, java.util.List<android.view.accessibility.AccessibilityNodeInfo$AccessibilityAction>); |
| core | ai.apty.core.VirtualNodes | public final ai.apty.core.NodeState nodeState$core(android.view.accessibility.AccessibilityNodeInfo); |

## 3. Third-party bytecode

Result: **PASS**

- 10 artifacts; 139 banned-operation references, each listed per artifact version and class.

### Allowed, with reasons

| List | Subject | Literal | Reason |
| --- | --- | --- | --- |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.Util | java/lang/Class.getDeclaredField | readFieldOrNull: reached only from OkHttpClient.Builder.sslSocketFactory(factory) without a trust manager (deprecated); the SDK never sets a socket factory (layer 1 tls rule) |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.Util | java/lang/reflect/Field.get | readFieldOrNull: reached only from OkHttpClient.Builder.sslSocketFactory(factory) without a trust manager (deprecated); the SDK never sets a socket factory (layer 1 tls rule) |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.Util | java/lang/reflect/Field.setAccessible | readFieldOrNull: reached only from OkHttpClient.Builder.sslSocketFactory(factory) without a trust manager (deprecated); the SDK never sets a socket factory (layer 1 tls rule) |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.AndroidPlatform | java/lang/Class.getDeclaredMethod | buildTrustRootIndex: certificate-chain cleaning for CertificatePinner only; the SDK sets no pinner, and API 24+ uses the public X509TrustManagerExtensions |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.AndroidPlatform | java/lang/reflect/Method.setAccessible | buildTrustRootIndex: certificate-chain cleaning for CertificatePinner only; the SDK sets no pinner, and API 24+ uses the public X509TrustManagerExtensions |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.AndroidPlatform$CustomTrustRootIndex | java/lang/reflect/Method.invoke | the same trust-root index: only with CertificatePinner, which the SDK never sets |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.BouncyCastlePlatform | java/lang/Class.forName | desktop-JVM platform probe; Platform.findPlatform picks Android10Platform/AndroidPlatform on a device, so this never runs |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.ConscryptPlatform | java/lang/Class.forName | desktop-JVM platform probe (Conscrypt as a JVM provider); never selected on Android |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Jdk8WithJettyBootPlatform | java/lang/reflect/Method.invoke | desktop-JVM platform (Jetty ALPN boot jar); never selected on Android |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Jdk8WithJettyBootPlatform | java/lang/reflect/Proxy.newProxyInstance | desktop-JVM platform (Jetty ALPN boot jar); never selected on Android |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Jdk8WithJettyBootPlatform$AlpnProvider | java/lang/reflect/Method.invoke | desktop-JVM platform (Jetty ALPN boot jar); never selected on Android |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Jdk8WithJettyBootPlatform$Companion | java/lang/Class.forName | desktop-JVM platform probe; never selected on Android |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Jdk8WithJettyBootPlatform$Companion | java/lang/Class.getMethod | desktop-JVM platform probe; never selected on Android |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Jdk9Platform | java/lang/Class.getMethod | desktop-JVM platform probe (SSLSocket.getApplicationProtocol); never selected on Android |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.OpenJSSEPlatform | java/lang/Class.forName | desktop-JVM platform probe; never selected on Android |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Platform | java/lang/Class.forName | trustManager(sslSocketFactory): the deprecated sslSocketFactory(factory) path, which the SDK never takes; names a JDK class, never present on Android |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.AndroidSocketAdapter | java/lang/Class.getDeclaredMethod | Android 8-9 only (API < 29): Conscrypt ALPN/SNI on the platform TLS socket (grey-list, app-callable); Android 10+ uses the public SSLSockets API |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.AndroidSocketAdapter | java/lang/Class.getMethod | Android 8-9 only (API < 29): Conscrypt ALPN/SNI on the platform TLS socket (grey-list, app-callable); Android 10+ uses the public SSLSockets API |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.AndroidSocketAdapter | java/lang/reflect/Method.invoke | Android 8-9 only (API < 29): Conscrypt ALPN/SNI on the platform TLS socket (grey-list, app-callable); Android 10+ uses the public SSLSockets API |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.CloseGuard | java/lang/reflect/Method.invoke | Android 8-9 only: reports leaked responses through dalvik.system.CloseGuard (grey-list, app-callable); diagnostics only |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.CloseGuard$Companion | java/lang/Class.forName | Android 8-9 only: looks up dalvik.system.CloseGuard get/open/warnIfOpen (grey-list); diagnostics only |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.CloseGuard$Companion | java/lang/Class.getMethod | Android 8-9 only: looks up dalvik.system.CloseGuard get/open/warnIfOpen (grey-list); diagnostics only |
| third-party-reflection.txt | com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.StandardAndroidSocketAdapter$Companion | java/lang/Class.forName | Android 8-9 only (API < 29): finds the platform Conscrypt socket classes for AndroidSocketAdapter |
| third-party-reflection.txt | com.squareup.okio:okio-jvm:3.6.0#okio.ByteString | java/lang/Class.getDeclaredField | readObject: Java serialization of a ByteString; the SDK never Java-serializes anything |
| third-party-reflection.txt | com.squareup.okio:okio-jvm:3.6.0#okio.ByteString | java/lang/reflect/Field.set | readObject: Java serialization of a ByteString; the SDK never Java-serializes anything |
| third-party-reflection.txt | com.squareup.okio:okio-jvm:3.6.0#okio.ByteString | java/lang/reflect/Field.setAccessible | readObject: Java serialization of a ByteString; the SDK never Java-serializes anything |
| third-party-reflection.txt | com.squareup.okio:okio-jvm:3.6.0#okio.FileSystem | java/lang/Class.forName | probes for java.nio.file.Files to pick the JVM file system; a public class lookup, no member access |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.collections.ArraysKt__ArraysJVMKt | java/lang/reflect/Array.newInstance | arrayOfNulls: java.lang.reflect.Array.newInstance makes a typed empty array (public API, no member access) |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.coroutines.jvm.internal.DebugMetadataKt | java/lang/Class.getDeclaredField | coroutine debug metadata (stack-trace labels); reads a field of Kotlin's own continuation class |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.coroutines.jvm.internal.DebugMetadataKt | java/lang/reflect/Field.get | coroutine debug metadata (stack-trace labels); reads a field of Kotlin's own continuation class |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.coroutines.jvm.internal.DebugMetadataKt | java/lang/reflect/Field.setAccessible | coroutine debug metadata (stack-trace labels); reads a field of Kotlin's own continuation class |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.coroutines.jvm.internal.ModuleNameRetriever | java/lang/Class.getDeclaredMethod | coroutine stack-trace recovery: reads java.lang.Module names (JDK 9+ only; absent on Android, so the lookup fails fast) |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.coroutines.jvm.internal.ModuleNameRetriever | java/lang/ClassLoader.loadClass | coroutine stack-trace recovery: reads java.lang.Module names (JDK 9+ only; absent on Android, so the lookup fails fast) |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.coroutines.jvm.internal.ModuleNameRetriever | java/lang/reflect/Method.invoke | coroutine stack-trace recovery: reads java.lang.Module names (JDK 9+ only; absent on Android, so the lookup fails fast) |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.PlatformImplementations | java/lang/reflect/Method.invoke | Throwable.addSuppressed/getSuppressed on old runtimes; public java.lang.Throwable methods |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.PlatformImplementations$ReflectThrowable | java/lang/Class.getMethods | finds the public Throwable.addSuppressed/getSuppressed methods for old runtimes |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.jdk7.JDK7PlatformImplementations$ReflectSdkVersion | java/lang/Class.forName | reads the public android.os.Build.VERSION.SDK_INT field |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.jdk7.JDK7PlatformImplementations$ReflectSdkVersion | java/lang/Class.getField | reads the public android.os.Build.VERSION.SDK_INT field |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.jdk7.JDK7PlatformImplementations$ReflectSdkVersion | java/lang/reflect/Field.get | reads the public android.os.Build.VERSION.SDK_INT field |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.jdk8.JDK8PlatformImplementations$ReflectSdkVersion | java/lang/Class.forName | reads the public android.os.Build.VERSION.SDK_INT field |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.jdk8.JDK8PlatformImplementations$ReflectSdkVersion | java/lang/Class.getField | reads the public android.os.Build.VERSION.SDK_INT field |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.jdk8.JDK8PlatformImplementations$ReflectSdkVersion | java/lang/reflect/Field.get | reads the public android.os.Build.VERSION.SDK_INT field |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.jvm.internal.CollectionToArray | java/lang/reflect/Array.newInstance | toArray: java.lang.reflect.Array.newInstance makes a typed array (public API, no member access) |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.jvm.internal.Intrinsics | java/lang/Class.forName | checkHasClass: only from kotlin-reflect-dependent code paths, which the SDK does not use |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.jvm.internal.Reflection | java/lang/Class.forName | probes for the kotlin-reflect library, which the SDK does not ship, so the lookup fails and the lightweight fallback is used |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.jvm.internal.Reflection | java/lang/Class.newInstance | probes for the kotlin-reflect library, which the SDK does not ship, so the lookup fails and the lightweight fallback is used |
| third-party-reflection.txt | org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.jvm.internal.TypeParameterReference | kotlin/jvm/internal/Reflection.nullableTypeOf | typeOf support for reified type parameters; reached only from typeOf, which layer 2 bans in our code |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerialFormatKt | kotlinx/serialization/SerializersKt.serializer | the reflective serializer(KType) overloads; never called: our bytecode names every serializer explicitly (layer 2 bans the reflective overload) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerializersCacheKt | kotlinx/serialization/SerializersKt.serializerOrNull | the reflective serializer cache; never called from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerializersKt | kotlinx/serialization/SerializersKt.serializer | the reflective serializer(KType/KClass) overloads delegating to each other; never called from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerializersKt__SerializersJvmKt | kotlinx/serialization/SerializersKt.serializer | the reflective serializer(Type) overloads; never called from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerializersKt__SerializersJvmKt | kotlinx/serialization/SerializersKt.serializerOrNull | the reflective serializer(Type) overloads; never called from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerializersKt__SerializersKt | kotlinx/serialization/SerializersKt.serializer | the reflective serializer(KType/KClass) overloads; never called from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerializersKt__SerializersKt | kotlinx/serialization/SerializersKt.serializerOrNull | the reflective serializer(KType/KClass) overloads; never called from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.descriptors.SerialDescriptorsKt | kotlinx/serialization/SerializersKt.serializer | serialDescriptor<T>() by type; never called from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.CachingKt | java/lang/Class.forName | probes for java.lang.ClassValue to pick a cache; a public class lookup, no member access |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.PlatformKt | java/lang/Class.getDeclaredField | reflective serializer lookup (companion, object INSTANCE); reached only through the reflective overloads, never from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.PlatformKt | java/lang/Class.getDeclaredFields | reflective serializer lookup (companion, object INSTANCE); reached only through the reflective overloads, never from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.PlatformKt | java/lang/Class.getDeclaredMethod | reflective serializer lookup (companion, object INSTANCE); reached only through the reflective overloads, never from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.PlatformKt | java/lang/Class.getField | reflective serializer lookup (companion, object INSTANCE); reached only through the reflective overloads, never from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.PlatformKt | java/lang/Class.getMethods | reflective serializer lookup (companion, object INSTANCE); reached only through the reflective overloads, never from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.PlatformKt | java/lang/reflect/Array.newInstance | reflective serializer lookup (companion, object INSTANCE); reached only through the reflective overloads, never from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.PlatformKt | java/lang/reflect/Field.get | reflective serializer lookup (companion, object INSTANCE); reached only through the reflective overloads, never from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.PlatformKt | java/lang/reflect/Field.setAccessible | reflective serializer lookup (companion, object INSTANCE); reached only through the reflective overloads, never from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.PlatformKt | java/lang/reflect/Method.invoke | reflective serializer lookup (companion, object INSTANCE); reached only through the reflective overloads, never from our code (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.modules.PolymorphicModuleBuilderKt | kotlinx/serialization/SerializersKt.serializer | reified polymorphic registration by type; the SDK registers no polymorphic module |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0#kotlinx.serialization.json.Json | kotlinx/serialization/SerializersKt.serializer | Json.decodeFromString<T>/encodeToString<T> by reified type; our code passes explicit serializers (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0#kotlinx.serialization.json.JsonContentPolymorphicSerializer | kotlinx/serialization/SerializersKt.serializerOrNull | polymorphic JSON by content; the SDK declares none |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0#kotlinx.serialization.json.JsonKt | kotlinx/serialization/SerializersKt.serializer | reified JsonElement helpers; our code passes explicit serializers (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0#kotlinx.serialization.json.JvmStreamsKt | kotlinx/serialization/SerializersKt.serializer | reified stream decode/encode; the SDK does not use JSON streams with reified types (layer 2) |
| third-party-reflection.txt | org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0#kotlinx.serialization.json.internal.JsonStreamsKt | kotlinx/serialization/SerializersKt.serializer | reified stream helpers; not reached from our code (layer 2) |
| third-party-reflection.txt | ai.apty:quickjs-wrapper-android:3.2.3#com.whl.quickjs.android.QuickJSLoader | com/whl/quickjs/android/QuickJSLoader.initConsoleLog | loads the bundled libquickjs-android-wrapper.so (spec §6 ruling); initConsoleLog is its own optional console hook, which QuickJsEngine never calls (layer 2 bans the call in our code) (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| third-party-reflection.txt | ai.apty:quickjs-wrapper-android:3.2.3#com.whl.quickjs.android.QuickJSLoader | java/lang/System.loadLibrary | loads the bundled libquickjs-android-wrapper.so (spec §6 ruling); initConsoleLog is its own optional console hook, which QuickJsEngine never calls (layer 2 bans the call in our code) (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| third-party-reflection.txt | wang.harlon.quickjs:wrapper-java:3.2.3#com.whl.quickjs.wrapper.QuickJSObject | java/lang/Class.getMethods | setProperty(String, Class) exposes a Java class to JavaScript by reflection; QuickJsEngine only calls setProperty(String, String), so it is never reached |
| third-party-reflection.txt | wang.harlon.quickjs:wrapper-java:3.2.3#com.whl.quickjs.wrapper.QuickJSObject | java/lang/Class.newInstance | setProperty(String, Class) exposes a Java class to JavaScript by reflection; QuickJsEngine only calls setProperty(String, String), so it is never reached |
| third-party-reflection.txt | wang.harlon.quickjs:wrapper-java:3.2.3#com.whl.quickjs.wrapper.QuickJSObject | java/lang/reflect/Method.invoke | setProperty(String, Class) exposes a Java class to JavaScript by reflection; QuickJsEngine only calls setProperty(String, String), so it is never reached |

### Per artifact

| Artifact | Classes | Banned-operation references | Classes that use them |
| --- | --- | --- | --- |
| ai.apty:quickjs-wrapper-android:3.2.3 | 2 | 3 | com.whl.quickjs.android.QuickJSLoader |
| com.squareup.okhttp3:okhttp:4.12.0 | 317 | 41 | okhttp3.internal.Util, okhttp3.internal.platform.AndroidPlatform, okhttp3.internal.platform.AndroidPlatform$CustomTrustRootIndex, okhttp3.internal.platform.BouncyCastlePlatform, okhttp3.internal.platform.ConscryptPlatform, okhttp3.internal.platform.Jdk8WithJettyBootPlatform, okhttp3.internal.platform.Jdk8WithJettyBootPlatform$AlpnProvider, okhttp3.internal.platform.Jdk8WithJettyBootPlatform$Companion, okhttp3.internal.platform.Jdk9Platform, okhttp3.internal.platform.OpenJSSEPlatform, okhttp3.internal.platform.Platform, okhttp3.internal.platform.android.AndroidSocketAdapter, okhttp3.internal.platform.android.CloseGuard, okhttp3.internal.platform.android.CloseGuard$Companion, okhttp3.internal.platform.android.StandardAndroidSocketAdapter$Companion |
| com.squareup.okio:okio-jvm:3.6.0 | 107 | 4 | okio.ByteString, okio.FileSystem |
| org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.9.10 | no classes (empty jar) | 0 | none |
| org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.9.10 | no classes (empty jar) | 0 | none |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0 | 969 | 27 | kotlin.collections.ArraysKt__ArraysJVMKt, kotlin.coroutines.jvm.internal.DebugMetadataKt, kotlin.coroutines.jvm.internal.ModuleNameRetriever, kotlin.internal.PlatformImplementations, kotlin.internal.PlatformImplementations$ReflectThrowable, kotlin.internal.jdk7.JDK7PlatformImplementations$ReflectSdkVersion, kotlin.internal.jdk8.JDK8PlatformImplementations$ReflectSdkVersion, kotlin.jvm.internal.CollectionToArray, kotlin.jvm.internal.Intrinsics, kotlin.jvm.internal.Reflection, kotlin.jvm.internal.TypeParameterReference |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0 | 228 | 50 | kotlinx.serialization.SerialFormatKt, kotlinx.serialization.SerializersCacheKt, kotlinx.serialization.SerializersKt, kotlinx.serialization.SerializersKt__SerializersJvmKt, kotlinx.serialization.SerializersKt__SerializersKt, kotlinx.serialization.descriptors.SerialDescriptorsKt, kotlinx.serialization.internal.CachingKt, kotlinx.serialization.internal.PlatformKt, kotlinx.serialization.modules.PolymorphicModuleBuilderKt |
| org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0 | 136 | 11 | kotlinx.serialization.json.Json, kotlinx.serialization.json.JsonContentPolymorphicSerializer, kotlinx.serialization.json.JsonKt, kotlinx.serialization.json.JvmStreamsKt, kotlinx.serialization.json.internal.JsonStreamsKt |
| org.jetbrains:annotations:13.0 | 32 | 0 | none |
| wang.harlon.quickjs:wrapper-java:3.2.3 | 21 | 3 | com.whl.quickjs.wrapper.QuickJSObject |

### Why each class is acceptable

| Artifact#class | Reason |
| --- | --- |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.Util | readFieldOrNull: reached only from OkHttpClient.Builder.sslSocketFactory(factory) without a trust manager (deprecated); the SDK never sets a socket factory (layer 1 tls rule) |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.AndroidPlatform | buildTrustRootIndex: certificate-chain cleaning for CertificatePinner only; the SDK sets no pinner, and API 24+ uses the public X509TrustManagerExtensions |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.AndroidPlatform$CustomTrustRootIndex | the same trust-root index: only with CertificatePinner, which the SDK never sets |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.BouncyCastlePlatform | desktop-JVM platform probe; Platform.findPlatform picks Android10Platform/AndroidPlatform on a device, so this never runs |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.ConscryptPlatform | desktop-JVM platform probe (Conscrypt as a JVM provider); never selected on Android |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Jdk8WithJettyBootPlatform | desktop-JVM platform (Jetty ALPN boot jar); never selected on Android |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Jdk8WithJettyBootPlatform$AlpnProvider | desktop-JVM platform (Jetty ALPN boot jar); never selected on Android |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Jdk8WithJettyBootPlatform$Companion | desktop-JVM platform probe; never selected on Android |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Jdk9Platform | desktop-JVM platform probe (SSLSocket.getApplicationProtocol); never selected on Android |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.OpenJSSEPlatform | desktop-JVM platform probe; never selected on Android |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.Platform | trustManager(sslSocketFactory): the deprecated sslSocketFactory(factory) path, which the SDK never takes; names a JDK class, never present on Android |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.AndroidSocketAdapter | Android 8-9 only (API < 29): Conscrypt ALPN/SNI on the platform TLS socket (grey-list, app-callable); Android 10+ uses the public SSLSockets API |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.CloseGuard | Android 8-9 only: reports leaked responses through dalvik.system.CloseGuard (grey-list, app-callable); diagnostics only |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.CloseGuard$Companion | Android 8-9 only: looks up dalvik.system.CloseGuard get/open/warnIfOpen (grey-list); diagnostics only |
| com.squareup.okhttp3:okhttp:4.12.0#okhttp3.internal.platform.android.StandardAndroidSocketAdapter$Companion | Android 8-9 only (API < 29): finds the platform Conscrypt socket classes for AndroidSocketAdapter |
| com.squareup.okio:okio-jvm:3.6.0#okio.ByteString | readObject: Java serialization of a ByteString; the SDK never Java-serializes anything |
| com.squareup.okio:okio-jvm:3.6.0#okio.FileSystem | probes for java.nio.file.Files to pick the JVM file system; a public class lookup, no member access |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.collections.ArraysKt__ArraysJVMKt | arrayOfNulls: java.lang.reflect.Array.newInstance makes a typed empty array (public API, no member access) |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.coroutines.jvm.internal.DebugMetadataKt | coroutine debug metadata (stack-trace labels); reads a field of Kotlin's own continuation class |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.coroutines.jvm.internal.ModuleNameRetriever | coroutine stack-trace recovery: reads java.lang.Module names (JDK 9+ only; absent on Android, so the lookup fails fast) |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.PlatformImplementations | Throwable.addSuppressed/getSuppressed on old runtimes; public java.lang.Throwable methods |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.PlatformImplementations$ReflectThrowable | finds the public Throwable.addSuppressed/getSuppressed methods for old runtimes |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.jdk7.JDK7PlatformImplementations$ReflectSdkVersion | reads the public android.os.Build.VERSION.SDK_INT field |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.internal.jdk8.JDK8PlatformImplementations$ReflectSdkVersion | reads the public android.os.Build.VERSION.SDK_INT field |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.jvm.internal.CollectionToArray | toArray: java.lang.reflect.Array.newInstance makes a typed array (public API, no member access) |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.jvm.internal.Intrinsics | checkHasClass: only from kotlin-reflect-dependent code paths, which the SDK does not use |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.jvm.internal.Reflection | probes for the kotlin-reflect library, which the SDK does not ship, so the lookup fails and the lightweight fallback is used |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0#kotlin.jvm.internal.TypeParameterReference | typeOf support for reified type parameters; reached only from typeOf, which layer 2 bans in our code |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerialFormatKt | the reflective serializer(KType) overloads; never called: our bytecode names every serializer explicitly (layer 2 bans the reflective overload) |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerializersCacheKt | the reflective serializer cache; never called from our code (layer 2) |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerializersKt | the reflective serializer(KType/KClass) overloads delegating to each other; never called from our code (layer 2) |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerializersKt__SerializersJvmKt | the reflective serializer(Type) overloads; never called from our code (layer 2) |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.SerializersKt__SerializersKt | the reflective serializer(KType/KClass) overloads; never called from our code (layer 2) |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.descriptors.SerialDescriptorsKt | serialDescriptor<T>() by type; never called from our code (layer 2) |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.CachingKt | probes for java.lang.ClassValue to pick a cache; a public class lookup, no member access |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.internal.PlatformKt | reflective serializer lookup (companion, object INSTANCE); reached only through the reflective overloads, never from our code (layer 2) |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0#kotlinx.serialization.modules.PolymorphicModuleBuilderKt | reified polymorphic registration by type; the SDK registers no polymorphic module |
| org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0#kotlinx.serialization.json.Json | Json.decodeFromString<T>/encodeToString<T> by reified type; our code passes explicit serializers (layer 2) |
| org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0#kotlinx.serialization.json.JsonContentPolymorphicSerializer | polymorphic JSON by content; the SDK declares none |
| org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0#kotlinx.serialization.json.JsonKt | reified JsonElement helpers; our code passes explicit serializers (layer 2) |
| org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0#kotlinx.serialization.json.JvmStreamsKt | reified stream decode/encode; the SDK does not use JSON streams with reified types (layer 2) |
| org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0#kotlinx.serialization.json.internal.JsonStreamsKt | reified stream helpers; not reached from our code (layer 2) |
| ai.apty:quickjs-wrapper-android:3.2.3#com.whl.quickjs.android.QuickJSLoader | loads the bundled libquickjs-android-wrapper.so (spec §6 ruling); initConsoleLog is its own optional console hook, which QuickJsEngine never calls (layer 2 bans the call in our code) (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| wang.harlon.quickjs:wrapper-java:3.2.3#com.whl.quickjs.wrapper.QuickJSObject | setProperty(String, Class) exposes a Java class to JavaScript by reflection; QuickJsEngine only calls setProperty(String, String), so it is never reached |

## 4. Hidden APIs (veridex)

Result: **PASS**

- veridex: our code 0 hidden API uses; dependencies 3.

### Allowed, with reasons

| List | Subject | Literal | Reason |
| --- | --- | --- | --- |
| hidden-api.txt | com.squareup.okhttp3:okhttp:4.12.0 | Ldalvik/system/CloseGuard;->get | OkHttp's leak warning on Android 8-9 only (CloseGuard$Companion, also in third-party-reflection.txt): reflective, "unsupported" (grey list, still callable by apps); diagnostics only, a failed lookup just disables the warning |
| hidden-api.txt | com.squareup.okhttp3:okhttp:4.12.0 | Ldalvik/system/CloseGuard;->open | the same CloseGuard leak warning (Android 8-9); diagnostics only |
| hidden-api.txt | com.squareup.okhttp3:okhttp:4.12.0 | Ldalvik/system/CloseGuard;->warnIfOpen | the same CloseGuard leak warning (Android 8-9); diagnostics only |

### Dependency hidden-API uses

| Artifact | Kind | API | Use site |
| --- | --- | --- | --- |
| com.squareup.okhttp3:okhttp:4.12.0 | Reflection unsupported,core-platform-api | Ldalvik/system/CloseGuard;->get | okhttp3.internal.platform.android.CloseGuard$Companion |
| com.squareup.okhttp3:okhttp:4.12.0 | Reflection unsupported,core-platform-api | Ldalvik/system/CloseGuard;->open | okhttp3.internal.platform.android.CloseGuard$Companion |
| com.squareup.okhttp3:okhttp:4.12.0 | Reflection unsupported,core-platform-api | Ldalvik/system/CloseGuard;->warnIfOpen | okhttp3.internal.platform.android.CloseGuard$Companion |

## 5. Native libraries

Result: **PASS**

- scripts/check-yoga-symbols.sh passed on every libaptyyoga.so (exports, no com/facebook/yoga, 16 KB alignment).
- 8 shared libraries inspected; exports are listed for information, not judged.

### Allowed, with reasons

| List | Subject | Literal | Reason |
| --- | --- | --- | --- |
| native-libs.txt | sdk | libaptyyoga.so | our own vendored Yoga 3.2.1, renamed to ai.apty.yoga / AptyYG* (scripts/vendor-yoga.mjs), built from yoga/ in this repo |
| native-libs.txt | ai.apty:quickjs-wrapper-android:3.2.3 | libquickjs-android-wrapper.so | the bundled JavaScript engine (QuickJS) that runs runtime-native.js; spec §6 ruling allows it, pinned to this wrapper version (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | sdk/libaptyyoga.so | ai/apty/yoga/YogaNative | our relocated Yoga binds its natives to this class with RegisterNatives from JNI_OnLoad |
| jni-lookups.txt | sdk/libaptyyoga.so | ai/apty/yoga/YogaLogLevel | our relocated Yoga's logger callback (FindClass + fromInt), kept by sdk/consumer-rules.pro |
| jni-lookups.txt | sdk/libaptyyoga.so | java/lang/IllegalStateException | public JDK exception class Yoga throws back to Java on a layout error |
| jni-lookups.txt | sdk/libaptyyoga.so | java/lang/RuntimeException | public JDK exception class Yoga throws back to Java |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | com/whl/quickjs/wrapper/JSArray | the engine's own Java value class (wrapper-java), used to convert values (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | com/whl/quickjs/wrapper/JSCallFunction | the engine's own Java callback interface (wrapper-java) (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | com/whl/quickjs/wrapper/JSFunction | the engine's own Java value class (wrapper-java) (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | com/whl/quickjs/wrapper/JSObject | the engine's own Java value class (wrapper-java) (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | com/whl/quickjs/wrapper/JSObjectCreator | the engine's own Java factory interface (wrapper-java) (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | com/whl/quickjs/wrapper/ModuleLoader | the engine's module-loader interface; QuickJsEngine never installs one, so it is never called (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | com/whl/quickjs/wrapper/QuickJSContext | the engine's own context class (wrapper-java) (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | com/whl/quickjs/wrapper/QuickJSException | the engine's own exception class (wrapper-java) (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | java/lang/Boolean | public JDK box class, for value conversion (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | java/lang/Double | public JDK box class, for value conversion (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | java/lang/Integer | public JDK box class, for value conversion (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | java/lang/Long | public JDK box class, for value conversion (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | java/lang/String | public JDK class, for value conversion (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | java/lang/Object | public JDK class, for value conversion (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | java/lang/IllegalArgumentException | public JDK exception class thrown back to Java (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| jni-lookups.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | java/lang/NullPointerException | public JDK exception class thrown back to Java (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| native-imports.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | fopen | the wrapper's file-module loader; reached only through a ModuleLoader, which QuickJsEngine never installs (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| native-imports.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | __android_log_write | the wrapper's console redirection; QuickJSLoader.initConsoleLog / startRedirectingStdoutStderr are never called, so nothing reaches Logcat (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| native-imports.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | __system_property_get | arm64 only: the NDK's libc++ startup reading a system property; no Apty data (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| native-imports.txt | sdk/libaptyyoga.so | __android_log_print | Yoga's assert/log path for layout errors; logs Yoga messages only, never app data |
| native-imports.txt | sdk/libaptyyoga.so | __android_log_vprint | Yoga's log path, as above |
| native-imports.txt | sdk/libaptyyoga.so | __register_atfork | added by the NDK's libc++ (static) for fork safety; Yoga never forks |
| native-imports.txt | sdk/libaptyyoga.so | __system_property_get | arm64 only: the NDK's libc++ startup reading a system property; no Apty data |
| native-imports.txt | sdk/libaptyyoga.so | syscall | arm64, x86, x86_64: the NDK's static libc++ waits on futexes through syscall(SYS_futex) for its once-flags and atomics; Yoga makes no other system call |
| native-imports.txt | ai.apty:quickjs-wrapper-android:3.2.3/libquickjs-android-wrapper.so | syscall | arm64: the NDK's static libc++ futex wait, as above; no network, file or process call (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |

### Native libraries

| Artifact | Library | ABI | Size (bytes) | Exported symbols | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| sdk | libaptyyoga.so | arm64-v8a | 346944 | 1 | 271f6227e02837241c4a8aaa2afabe3d62709a2e260a13b3ad8c63fa5d4b52ca |
| sdk | libaptyyoga.so | armeabi-v7a | 211836 | 1 | bf3e2e8c568a9fbe80421493f07f301af6c31ad4ff5243a0d3b4e72043885bf5 |
| sdk | libaptyyoga.so | x86 | 342080 | 1 | d74bd07171b7c3a5b63d6b6f5b3bc90e6fccd310ce0bda17fa99ac21ee29487f |
| sdk | libaptyyoga.so | x86_64 | 350632 | 1 | 10774538f6225af99acd99a7a09044048ac4d0bdb49295689568822d38ab90db |
| ai.apty:quickjs-wrapper-android:3.2.3 | libquickjs-android-wrapper.so | arm64-v8a | 1327232 | 922 | 6d7b491080e5c0b6e5f49ff0aced21f120b08c1d1994392ed2f9ef46c0ef6aa7 |
| ai.apty:quickjs-wrapper-android:3.2.3 | libquickjs-android-wrapper.so | armeabi-v7a | 946424 | 924 | 01947841e8d888f8713e22b4e12a31e11220e98e8c6fa915cdef390950ea1d76 |
| ai.apty:quickjs-wrapper-android:3.2.3 | libquickjs-android-wrapper.so | x86 | 1357880 | 922 | 854eafd5d4de30b9cf950e5cedb2b3422b2cfea373869884301820e0c910f59e |
| ai.apty:quickjs-wrapper-android:3.2.3 | libquickjs-android-wrapper.so | x86_64 | 1400768 | 916 | 3728422a3a48450372e0e528da3c75da74e7e86825eeb766b2d814e54e5015d1 |

## 6. Manifests, assets, resources, debuggable

Result: **PASS**

- Bundled runtime: assets/runtime-native.js, 934305 bytes, SHA-256 59690ea7220c4cf33a16e89eacfdda99c1b8318c2ef64f8c7f0d7916d7af8f54.
- It equals sdk/src/main/assets/runtime-native.js in this tree.
- Debug-only behaviour (DebugMirror, local http) follows the host app's FLAG_DEBUGGABLE (AptyDependencies.live); the tests below prove it, and the gate checks they still exist.

### Allowed, with reasons

| List | Subject | Literal | Reason |
| --- | --- | --- | --- |
| permissions.txt | sdk | android.permission.INTERNET | the SDK downloads guidance content and the runtime and sends analytics over https; no other permission is requested |
| assets.txt | sdk | assets/runtime-native.js | the bundled runtime (bank mode runs only this); its SHA-256 and size are in the report |
| evidence.txt | sdk-android/sdk/src/test/java/ai/apty/android/DebugMirrorTest.kt | offWithoutTheOptionOrInAReleaseApp | the DebugMirror (runtime logs to Logcat) never exists in a non-debuggable host app |
| evidence.txt | sdk-android/sdk/src/test/java/ai/apty/android/loader/ManagedConfigurationTest.kt | httpIsRefusedInRelease | plain http is refused for start/MDM URLs in a release host app |
| evidence.txt | sdk-android/sdk/src/test/java/ai/apty/android/loader/ManagedConfigurationTest.kt | httpOnlyInDebuggableHost | http to a local host is allowed only when the host app is debuggable |
| evidence.txt | sdk-android/sdk/src/test/java/ai/apty/android/loader/ManagedConfigurationTest.kt | webHttpUrlIsHttpsOnlyInReleaseAndLocalHttpInDebug | the runtime-driven request rule (Task 9) is https-only in release |
| evidence.txt | sdk-android/sdk/src/test/java/ai/apty/android/AptyRuntimeUpdatesOffTest.kt | runtimeUpdatesOffStartsTheBundledBuildWithoutRequestingTheRuntime | bank mode (runtimeUpdates = false) never requests a runtime download |
| evidence.txt | sdk-android/sdk/src/test/java/ai/apty/android/AptyRuntimeUpdatesOffTest.kt | managedRuntimeUpdatesOnCannotOverrideACompiledInOff | MDM cannot turn downloads back on when the app compiled bank mode in |
| resources.txt | com.squareup.okhttp3:okhttp:4.12.0 | okhttp3/internal/publicsuffix/publicsuffixes.gz | the public-suffix list OkHttp reads to decide cookie domains; data, never executed (the SDK sets no cookie jar) |
| resources.txt | com.squareup.okhttp3:okhttp:4.12.0 | okhttp3/internal/publicsuffix/NOTICE | the licence notice for the public-suffix list (MPL 2.0 data file); text only |

### Permissions

| Artifact | Permission |
| --- | --- |
| sdk | android.permission.INTERNET |

### Assets

| Artifact | Path | Size (bytes) | SHA-256 |
| --- | --- | --- | --- |
| sdk | assets/runtime-native.js | 934305 | 59690ea7220c4cf33a16e89eacfdda99c1b8318c2ef64f8c7f0d7916d7af8f54 |

### Resources

| Artifact | Path |
| --- | --- |
| sdk | res/anim/apty_modal_fade_in.xml |
| sdk | res/anim/apty_modal_fade_out.xml |
| sdk | res/anim/apty_modal_slide_down.xml |
| sdk | res/anim/apty_modal_slide_up.xml |
| sdk | res/values/values.xml |
| sdk | res/xml/apty_app_restrictions.xml |

### Java resources from jars (reach the APK)

| Artifact | Path |
| --- | --- |
| com.squareup.okhttp3:okhttp:4.12.0 | okhttp3/internal/publicsuffix/publicsuffixes.gz |
| com.squareup.okhttp3:okhttp:4.12.0 | okhttp3/internal/publicsuffix/NOTICE |

### Debuggable evidence (tests)

| Test file | Test | Proves |
| --- | --- | --- |
| sdk-android/sdk/src/test/java/ai/apty/android/DebugMirrorTest.kt | offWithoutTheOptionOrInAReleaseApp | the DebugMirror (runtime logs to Logcat) never exists in a non-debuggable host app |
| sdk-android/sdk/src/test/java/ai/apty/android/loader/ManagedConfigurationTest.kt | httpIsRefusedInRelease | plain http is refused for start/MDM URLs in a release host app |
| sdk-android/sdk/src/test/java/ai/apty/android/loader/ManagedConfigurationTest.kt | httpOnlyInDebuggableHost | http to a local host is allowed only when the host app is debuggable |
| sdk-android/sdk/src/test/java/ai/apty/android/loader/ManagedConfigurationTest.kt | webHttpUrlIsHttpsOnlyInReleaseAndLocalHttpInDebug | the runtime-driven request rule (Task 9) is https-only in release |
| sdk-android/sdk/src/test/java/ai/apty/android/AptyRuntimeUpdatesOffTest.kt | runtimeUpdatesOffStartsTheBundledBuildWithoutRequestingTheRuntime | bank mode (runtimeUpdates = false) never requests a runtime download |
| sdk-android/sdk/src/test/java/ai/apty/android/AptyRuntimeUpdatesOffTest.kt | managedRuntimeUpdatesOnCannotOverrideACompiledInOff | MDM cannot turn downloads back on when the app compiled bank mode in |

## 7. Consumer ProGuard/R8 rules

Result: **PASS**

- R8 dry run (keep only Apty's public API, plus every consumer rule): 1025 classes survive, 973644 bytes of dex; 97 YogaNative natives and every JNI-looked-up class kept by name.

### Allowed, with reasons

| List | Subject | Literal | Reason |
| --- | --- | --- | --- |
| consumer-rules.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0 | -keepclassmembers public class **$$serializer { private ** descriptor ; } | keeps only the private `descriptor` field of the `$$serializer` classes the kotlinx compiler plugin generates (ours and the host's), and only in classes kept anyway: -keepclassmembers keeps no class by itself; no host code outside generated serializers is touched |
| consumer-rules.txt | com.squareup.okhttp3:okhttp:4.12.0 | -dontwarn javax.annotation.** | silences R8's missing-class warnings for JSR 305 nullability annotations OkHttp compiles against; keeps nothing and changes no code |
| consumer-rules.txt | com.squareup.okhttp3:okhttp:4.12.0 | -dontwarn org.codehaus.mojo.animal_sniffer.* | silences warnings for a compile-only API-compatibility annotation; keeps nothing and changes no code |
| consumer-rules.txt | com.squareup.okhttp3:okhttp:4.12.0 | -dontwarn org.conscrypt.** | silences warnings for the optional Conscrypt provider OkHttp probes for on the JVM; keeps nothing and changes no code |
| consumer-rules.txt | com.squareup.okhttp3:okhttp:4.12.0 | -dontwarn org.bouncycastle.** | silences warnings for the optional BouncyCastle provider (JVM only); keeps nothing and changes no code |
| consumer-rules.txt | com.squareup.okhttp3:okhttp:4.12.0 | -dontwarn org.openjsse.** | silences warnings for the optional OpenJSSE provider (JVM only); keeps nothing and changes no code |
| consumer-rules.txt | ai.apty:quickjs-wrapper-android:3.2.3 | -keep class com.whl.quickjs.** { * ; } | keeps the QuickJS wrapper family (com.whl.quickjs.android here and com.whl.quickjs.wrapper in wrapper-java) whole, because libquickjs-android-wrapper.so binds those classes by name over JNI; it reaches no host package. This is the repack's only rule: upstream's whole-app native-method keep is removed (Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3, native code byte-identical) |
| consumer-rules.txt | org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0 | -if @kotlinx.serialization.internal.NamedCompanion class * -keepclassmembernames class * { static <1> * ; } | runs only after -if @kotlinx.serialization.internal.NamedCompanion: keeps the names (not the members themselves) of static fields typed as such a companion, so the reflective companion lookup still finds them; no other member of any class is touched |

### Consumer rule files reaching the host

| Artifact | File | Applied by R8 |
| --- | --- | --- |
| sdk | proguard.txt | yes |
| ai.apty:quickjs-wrapper-android:3.2.3 | proguard.txt | yes |
| com.squareup.okhttp3:okhttp:4.12.0 | META-INF/proguard/okhttp3.pro | yes |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0 | META-INF/proguard/kotlinx-serialization-common.pro | no (AGP prefers the r8 copy) |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0 | META-INF/com.android.tools/proguard/kotlinx-serialization-common.pro | no (AGP prefers the r8 copy) |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0 | META-INF/com.android.tools/r8/kotlinx-serialization-common.pro | yes |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0 | META-INF/com.android.tools/r8/kotlinx-serialization-r8.pro | yes |

### R8 warnings

| Message |
| --- |
| Info in /tmp/tmp.VHZQeNmS45/r8/rules/05.pro at line 10, column 1: |
| Info in /tmp/tmp.VHZQeNmS45/r8/rules/05.pro at line 11, column 1: |
| Warning: Resource 'META-INF/versions/9/module-info.class' already exists. |
| Warning: Resource 'META-INF/versions/9/module-info.class' already exists. |
| Warning: Resource 'META-INF/versions/9/module-info.class' already exists. |
| Warning: Resource 'META-INF/versions/9/module-info.class' already exists. |

## 8. Licences and SBOM

Result: **PASS**

- sbom.json (CycloneDX 1.5): 20 components. Manual review every run: QuickJS 2024-02-14 (in ai.apty:quickjs-wrapper-android:3.2.3), Yoga 3.2.1.

### Allowed, with reasons

| List | Subject | Literal | Reason |
| --- | --- | --- | --- |
| licenses.txt | license | Apache-2.0 | permissive; requires the notice to travel with redistribution, which the SBOM and notices do |
| licenses.txt | license | MIT | permissive; requires the copyright notice only |
| licenses.txt | license | BSD-2-Clause | permissive; requires the copyright notice only |
| licenses.txt | license | BSD-3-Clause | permissive; notice plus no endorsement, nothing that binds the host app's code |
| licenses.txt | quickjs | 2024-02-14 | QuickJS BigNum 2024-02-14 as built into wang.harlon.quickjs:wrapper-android:3.2.3 (https://github.com/HarlonWang/quickjs-wrapper/tree/3.2.3) and shipped unchanged in its Apty repack ai.apty:quickjs-wrapper-android:3.2.3, MIT per https://bellard.org/quickjs/ |
| licenses.txt | com.squareup.okhttp3:okhttp:4.12.0 | Apache-2.0 | https://github.com/square/okhttp/blob/parent-4.12.0/LICENSE.txt (the published POM says Apache 2.0; Gradle keeps only its binary descriptor) |
| licenses.txt | com.squareup.okio:okio-jvm:3.6.0 | Apache-2.0 | https://github.com/square/okio/blob/parent-3.6.0/LICENSE.txt (Gradle keeps only its binary descriptor) |
| licenses.txt | com.squareup.okio:okio:3.6.0 | Apache-2.0 | https://github.com/square/okio/blob/parent-3.6.0/LICENSE.txt (metadata-only root of okio-jvm) |
| licenses.txt | org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.9.10 | Apache-2.0 | https://github.com/JetBrains/kotlin/blob/v1.9.10/license/LICENSE.txt (Gradle keeps only its binary descriptor) |
| licenses.txt | org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.9.10 | Apache-2.0 | https://github.com/JetBrains/kotlin/blob/v1.9.10/license/LICENSE.txt (Gradle keeps only its binary descriptor) |

### Release dependencies

| Artifact | Kind | Licence | Licence source | SHA-256 |
| --- | --- | --- | --- | --- |
| ai.apty:quickjs-wrapper-android:3.2.3 | aar | Apache-2.0 | ai/apty/quickjs-wrapper-android/3.2.3/quickjs-wrapper-android-3.2.3.pom | e2fe58732618dc11117985919a78cb79368dc4fe7a63118fcea255db0495f59c |
| com.squareup.okhttp3:okhttp:4.12.0 | jar | Apache-2.0 | https://github.com/square/okhttp/blob/parent-4.12.0/LICENSE.txt (the published POM says Apache 2.0; Gradle keeps only its binary descriptor) | b1050081b14bb7a3a7e55a4d3ef01b5dcfabc453b4573a4fc019767191d5f4e0 |
| com.squareup.okio:okio-jvm:3.6.0 | jar | Apache-2.0 | https://github.com/square/okio/blob/parent-3.6.0/LICENSE.txt (Gradle keeps only its binary descriptor) | 67543f0736fc422ae927ed0e504b98bc5e269fda0d3500579337cb713da28412 |
| com.squareup.okio:okio:3.6.0 | metadata only (module file redirects its runtime to com.squareup.okio:okio-jvm:3.6.0) | Apache-2.0 | https://github.com/square/okio/blob/parent-3.6.0/LICENSE.txt (metadata-only root of okio-jvm) |  |
| org.jetbrains.kotlin:kotlin-stdlib-common:2.2.0 | metadata only (module file: no variant ships a file (dependencies only)) | Apache-2.0 | org.jetbrains.kotlin/kotlin-stdlib-common/2.2.0/663d1b71549d20f7761a15553371b2eccb60139b/kotlin-stdlib-common-2.2.0.pom |  |
| org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.9.10 | jar | Apache-2.0 | https://github.com/JetBrains/kotlin/blob/v1.9.10/license/LICENSE.txt (Gradle keeps only its binary descriptor) | ac6361bf9ad1ed382c2103d9712c47cdec166232b4903ed596e8876b0681c9b7 |
| org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.9.10 | jar | Apache-2.0 | https://github.com/JetBrains/kotlin/blob/v1.9.10/license/LICENSE.txt (Gradle keeps only its binary descriptor) | a4c74d94d64ce1abe53760fe0389dd941f6fc558d0dab35e47c085a11ec80f28 |
| org.jetbrains.kotlin:kotlin-stdlib:2.2.0 | jar | Apache-2.0 | org.jetbrains.kotlin/kotlin-stdlib/2.2.0/ba1da2859c5c9d367694b535f03be65257c8531d/kotlin-stdlib-2.2.0.pom | 65d12d85a3b865c160db9147851712a64b10dadd68b22eea22a95bf8a8670dca |
| org.jetbrains.kotlinx:kotlinx-serialization-bom:1.9.0 | metadata only (POM packaging is pom (no module file)) | Apache-2.0 | org.jetbrains.kotlinx/kotlinx-serialization-bom/1.9.0/38636808e823e9d41643e3b1b52435b5fac79b51/kotlinx-serialization-bom-1.9.0.pom |  |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0 | jar | Apache-2.0 | org.jetbrains.kotlinx/kotlinx-serialization-core-jvm/1.9.0/6c1ce119847d3b7c405ca64f855bbc2a34ef8638/kotlinx-serialization-core-jvm-1.9.0.pom | 1f0afa172110e45a7231ef1b44ae8fd84c1ebaff96f3fc3ad68ef8c48120b59c |
| org.jetbrains.kotlinx:kotlinx-serialization-core:1.9.0 | metadata only (module file redirects its runtime to org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.9.0) | Apache-2.0 | org.jetbrains.kotlinx/kotlinx-serialization-core/1.9.0/742ecb5d0e656dc694478d08d90046af1c37a4af/kotlinx-serialization-core-1.9.0.pom |  |
| org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0 | jar | Apache-2.0 | org.jetbrains.kotlinx/kotlinx-serialization-json-jvm/1.9.0/9d3a0449895b3944084cbc432bd04d2deb742a9d/kotlinx-serialization-json-jvm-1.9.0.pom | d94cc34cae39246a1af74fda63f9c4812ce12216ef641d5fa3bbbb539a6922d8 |
| org.jetbrains.kotlinx:kotlinx-serialization-json:1.9.0 | metadata only (module file redirects its runtime to org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.9.0) | Apache-2.0 | org.jetbrains.kotlinx/kotlinx-serialization-json/1.9.0/ae01f8e58429803ba2182a0aa0c0d47ddec48dbd/kotlinx-serialization-json-1.9.0.pom |  |
| org.jetbrains:annotations:13.0 | jar | Apache-2.0 | org.jetbrains/annotations/13.0/fa7d3d07cc80547e2d15bf4839d3267c637c642f/annotations-13.0.pom | ace2a10dc8e2d5fd34925ecac03e4988b2c0f851650c94b8cef49ba1bd111478 |
| wang.harlon.quickjs:wrapper-java:3.2.3 | jar | Apache-2.0 | wang.harlon.quickjs/wrapper-java/3.2.3/be59417128cdda14e7f223ad879ebd55a9d79f0/wrapper-java-3.2.3.pom | 2f795c28787ecf77b7081fdc9764ce75dc7f9d39402c56b09161625d3ce97de3 |

## 9. Known vulnerabilities

Result: **PASS**

- Manual review: QuickJS 2024-02-14 (in ai.apty:quickjs-wrapper-android, the Apty repack of wang.harlon.quickjs:wrapper-android:3.2.3 with byte-identical native code), Yoga 3.2.1: native engines are not in OSV's Maven data, and OSV does not see the upstream wrapper under the repack's coordinates.
- osv-scanner version: 2.7.1 reported scanning 15 packages, exactly the 15 releaseRuntimeClasspath artifacts; 0 advisories.

### Advisories

| Advisory | Artifact | Aliases | Ruling |
| --- | --- | --- | --- |

## 10. Sizes

Result: **PASS**

- dexMinified includes the R stand-in classes generated from R.txt (a host app has them too); installDeltaPerAbi counts AAR assets, not jar resources such as OkHttp's publicsuffixes.gz (a few tens of KB).
- Per ABI (Yoga + QuickJS): arm64-v8a 1674176 B, armeabi-v7a 1158260 B, x86 1699960 B, x86_64 1751400 B. Assets reaching the host: 934305 B.

### Sizes against budget

| Measure | Bytes | Budget (bytes) | Delta |
| --- | --- | --- | --- |
| aarSdk | 2123802 | 2269184 | -145382 |
| aarCore | 252608 | 262144 | -9536 |
| nativePerAbi | 1751400 | 1927168 | -175768 |
| runtimeJs | 934305 | 1028096 | -93791 |
| dexOurs | 1447208 | 1519616 | -72408 |
| dexMinified | 973644 | 1037312 | -63668 |
| installDeltaPerAbi | 3659349 | 3992576 | -333227 |

## How to reproduce

From `packages/libs/native/sdk-android`, after the release build:

```
scripts/release-checks/check-release-artifacts.sh --aar sdk/build/outputs/aar/sdk-release.aar --aar ../core-android/build/outputs/aar/core-release.aar --report /home/runner/work/_temp/release-checks --release-strict
```
