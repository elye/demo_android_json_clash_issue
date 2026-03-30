# TestJsonLib

A minimal Android project that demonstrates the **`org.json` dependency conflict** between the [MUX Player Android SDK](https://github.com/muxinc/mux-player-android) and the Android framework, and three ways to resolve it.

---

## The Problem

Android has shipped `org.json` classes (`JSONObject`, `JSONArray`, `JSONException`, etc.) as part of its **framework API** since API level 1. These classes are provided by the device at runtime and are **not** bundled inside your APK.

The MUX Player SDK (`com.mux.player:android:1.5.2`) declares a **transitive dependency** on the standalone Maven artifact `org.json:json`. This is the original open-source JSON-Java library published on Maven Central — the very library that the Android framework classes were originally derived from.

When both sources of `org.json` are present on the compile and runtime classpath, a **duplicate-class conflict** occurs:

| Source | Where it lives | Controlled by |
|---|---|---|
| Android framework `org.json` | Device ROM / `android.jar` (compile-time stub) | `compileSdk` / `targetSdk` |
| Maven `org.json:json` | Pulled into the APK via MUX's transitive dependency | Gradle dependency resolution |

### How the conflict manifests

- **Debug builds** — may appear to work because `isMinifyEnabled` is `false`; the runtime uses the framework classes and the duplicate Maven classes are simply ignored by ART.
- **Release builds** (`isMinifyEnabled = true`) — R8 processes **all** classes on the classpath, including the bundled Maven `org.json` classes. R8 may attempt to merge, obfuscate, or strip these duplicates, resulting in:
  - `ClassNotFoundException` or `NoSuchMethodError` at runtime.
  - Type-resolution errors during the R8 compilation step itself.

This project reproduces the problem with a simple `MainActivity` that instantiates `org.json.JSONObject` and reads a field from it:

```kotlin
val jsonObject = org.json.JSONObject(value)
```

The conflict is triggered specifically because the app's `targetSdk` (35) does not match the SDK level that MUX was compiled against (36), and no exclusion or keep rule is in place.

---

## Resolutions

There are three independent ways to resolve this conflict. **Each one is sufficient on its own**; you do not need to apply all three.

---

### 1. Raise `targetSdk` from 35 to 36

```kotlin
// app/build.gradle.kts
defaultConfig {
    targetSdk = 36  // was 35
}
```

#### Why this works

Starting with **Android API 36**, the platform's built-in `org.json` classes were updated to align with a more recent version of the standalone `org.json:json` library. Correspondingly, **AGP 9.x** (paired with `compileSdk 36`) includes improved classpath deduplication rules that recognise the Maven `org.json:json` artifact as a duplicate of the framework-provided classes.

When `targetSdk` is raised to 36 (matching the SDK level the MUX SDK compiles against), the Android Gradle Plugin and R8 can **safely merge or discard** the duplicate `org.json` classes without any API gaps. The framework version is authoritative and complete, so no methods or classes are missing at runtime.

With `targetSdk = 35`, this automatic deduplication does **not** kick in because AGP cannot guarantee that the older framework `org.json` contains every method the Maven artifact exposes, so the conflict remains unresolved.

---

### 2. Exclude `org.json:json` from the MUX dependency

```kotlin
// app/build.gradle.kts
implementation(libs.mux.player.android.sdk) {
    exclude(group = "org.json", module = "json")
}
```

#### Why this works

The `exclude` directive tells Gradle to **strip the transitive `org.json:json` Maven artifact** from the MUX dependency graph entirely. It will no longer be downloaded, compiled against, or bundled into the APK.

At runtime the app will rely exclusively on the **Android framework's `org.json`** classes, which have been part of the platform since API 1. The MUX SDK's internal calls to `JSONObject`, `JSONArray`, etc. will resolve to the framework implementation on the device — and this is perfectly fine because:

- The MUX SDK only uses standard `org.json` APIs (`JSONObject`, `JSONArray`, `JSONException`, `JSONTokener`, etc.).
- These classes exist and behave identically in the Android framework.

By removing the duplicate Maven artifact from the classpath, there is no longer a second copy of `org.json` for R8 to conflict with, so the release build succeeds without any special ProGuard rules.

---

### 3. Add a ProGuard / R8 keep rule for `org.json`

```pro
# app/proguard-rules.pro
-keep class org.json.** { *; }
```

#### Why this works

The duplicate-class conflict primarily causes problems during **R8 processing** in release builds. When R8 encounters two sources of the same `org.json` classes (the framework stubs and the Maven artifact), its optimisation passes — shrinking, obfuscation, and class merging — can produce incorrect results: renaming a class that the framework expects to find by its original name, or stripping a method that is only referenced via reflection.

The `-keep class org.json.** { *; }` rule instructs R8 to:

1. **Do not remove** (shrink) any class under the `org.json` package.
2. **Do not rename** (obfuscate) any class or member under `org.json`.
3. **Preserve all members** (fields and methods) of those classes.

This effectively tells R8 to leave `org.json` untouched. The duplicate classes pass through R8 without being mangled, and at runtime ART correctly loads the framework version. The conflict is neutralised because R8 no longer attempts to merge or optimise the conflicting copies.

---

## Summary & Risk Assessment

| # | Approach | Where to change | Risk level |
|---|---|---|---|
| 1 | Raise `targetSdk` to 36 | `app/build.gradle.kts` | ⚠️ **Medium** |
| 2 | Exclude `org.json:json` | `app/build.gradle.kts` | 🟢 **Low** |
| 3 | ProGuard keep rule | `app/proguard-rules.pro` | ⚠️ **Medium** |

### Risk Details

**Option 1 — Raise `targetSdk` to 36** (⚠️ Medium Risk)

Changing `targetSdk` is an **app-wide** change. Each new target SDK level introduces behavioural changes enforced by the OS — new permission requirements, stricter background restrictions, storage policy changes, etc. This means a full regression test of the **entire app** is required, not just the `org.json` usage. The `org.json` conflict is only resolved as a side-effect of a much broader change.

**Option 2 — Exclude `org.json:json`** (🟢 Low Risk)

The Android framework's `org.json` is a subset of the standalone Maven library. If a future version of the MUX SDK starts using a method that exists in the Maven artifact but **not** in the framework version, the app would crash at runtime. In practice this is unlikely — the MUX SDK only uses standard APIs (`JSONObject`, `JSONArray`, etc.) that have been in the framework since API 1.

**Option 3 — ProGuard keep rule** (⚠️ Medium Risk)

This is a **workaround**, not a root-cause fix. The duplicate classes still exist on the classpath; R8 is simply told to leave them alone. In edge cases, the dexer may still encounter conflicts if the two copies have incompatible method signatures. Additionally, all `org.json` classes are kept unoptimised, which slightly increases APK size and skips any security/performance optimisations R8 would normally apply to that code.

---

**Recommendation:** For most apps, **option 2 (exclude)** is the simplest, most targeted, and lowest-risk fix.

---

## Additional Note

The sample code in `MainActivity` uses `getString("isNewUser")` to read a **boolean** JSON field. This works, but returns the string `"true"` or `"false"` instead of an actual `Boolean`. Prefer using the type-appropriate accessor:

```kotlin
// ❌ Returns a String — "true" / "false"
jsonObject.getString("isNewUser")

// ✅ Returns a Boolean — true / false
jsonObject.getBoolean("isNewUser")
```

Use `getBoolean()` when the JSON value is a boolean, `getInt()` when it is an integer, and so on. This avoids unnecessary type conversions and makes the intent of the code clearer.




