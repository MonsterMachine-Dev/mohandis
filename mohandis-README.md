# Mohandis A — A Fully Offline AI Engineering Assistant

**Author:** Nicolas Yammouny (MMC-DEV Lab)
**Status:** Working on-device
**Platform:** Android (Flutter + native LLM inference)

---

## What It Is

Mohandis A is an Android app for electrical and cooling (HVAC) engineering — amp
loads, kW calculations, cable sizing, BTU sizing, duct sizing, AC troubleshooting —
that runs **entirely offline**. No cloud, no API keys, no network dependency at all.
The full AI model ships bundled inside the APK itself.

Bilingual (Arabic and English), with a deliberately simple black-and-silver
interface. The whole point of the product is that it works exactly the same in a
basement with no signal as it does anywhere else — because nothing about it
depends on a connection.

---

## Architecture

- **Flutter** frontend, **Kotlin** native layer for the parts Flutter can't handle
  alone.
- **Qwen2.5-3B-Instruct**, quantized to Q4_K_M GGUF (2.0GB), bundled directly inside
  the APK as an asset.
- **llama_cpp_dart**, calling a prebuilt native `libllama.so` binary for inference
  — CPU-only, no GPU layers, by design, since the target hardware is ordinary
  consumer Android phones, not anything with dedicated AI acceleration.
- A native Kotlin `MethodChannel` extracts the bundled GGUF from the APK's asset
  bundle to the app's local storage on first launch, in 8MB chunks — a deliberate
  choice, not an arbitrary one (see below).
- Multi-session chat history persisted locally via `SharedPreferences`, with a
  drawer-based session list and live token-streaming chat bubbles.

---

## Two Real Engineering Problems, Solved

**`dlopen failed: libllama.so not found`**
The Dart-side LLM binding library didn't ship usable prebuilt Android binaries in
a form the standard dependency resolution picked up. Rather than fall back to a
cloud API (which would have defeated the entire point of the app), the native
`.so` binaries were hand-extracted directly from the library's GitHub Release AAR
archive and placed into the correct `jniLibs` architecture folder manually. This
is the fix that made on-device inference possible at all.

**Java heap OOM extracting a 2GB asset**
Copying a 2GB bundled model file from the APK's asset bundle to local storage in
one operation reliably exceeded the Android Java heap. Fixed by chunking the copy
into 8MB pieces on the native Kotlin side, with a one-time completion check so the
extraction only ever runs once per install, not on every launch.

---

## What Didn't Work (Kept Deliberately, Not Deleted)

A documented record of abandoned approaches, kept specifically so the reasoning
behind the final architecture doesn't get lost or accidentally re-attempted:

- An alternative Flutter LLM binding library was tried first — it turned out to be
  built against a 2023-era version of the underlying inference engine with no
  support for the Qwen2 model architecture, and its Dart API was incomplete (could
  load a model file but had no actual generate/inference call exposed).
- An older version of the library that was eventually used had no Android
  binaries published at all for that release, and would have caused an immediate
  low-level crash (SIGSEGV) if forced.
- Multiple Gradle/Android-Gradle-Plugin version combinations were tried and
  rejected — some failed Flutter's own minimum version gates, others were missing
  a required file-permissions API only available from Gradle 8.3 onward.

---

## Real Hardware Validation

Tested and confirmed working on a **Samsung Galaxy A50** (2019 hardware, 4GB RAM,
Android 11) — genuinely weak, budget hardware, not a best-case device. Performance
there runs 2-4 tokens/second and the device runs hot under sustained inference,
which is the expected physical reality of CPU-only inference on memory-bandwidth-
constrained hardware — not a bug, and not something further code optimization
would meaningfully fix. If the app performs acceptably on a 2019 mid-range phone,
it comfortably clears the bar on any modern delivery device.

---

## Why This Matters

Most "AI assistant" apps for a professional trade like electrical or HVAC
engineering assume constant connectivity and route every query through a cloud
API. Mohandis A takes the harder path deliberately: the entire model lives on the
device, inference happens on the device, and the app works identically whether
the phone has signal or not. That constraint — no cloud fallback, ever — is what
forced solving both of the real engineering problems above, rather than papering
over them with a network call.
