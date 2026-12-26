<p align="center">
  <img src="./banner.png" alt="AndroidFolate" style="max-height: 220px; object-fit: cover;">
</p>

<p align="center">
  <a href="https://huggingface.co/figranium/folate"><strong>Folate (Web)</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/figranium/frowse"><strong>Frowse (CLI Harness)</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><strong>Apache 2.0 License</strong></a>
</p>

> **Development deferred:** AndroidFolate has been postponed indefinitely. There is no fixed development or release timeframe. The project has not been canceled; the specifications below describe the planned design and may change.

**AndroidFolate** is a dedicated, on-device neural UI element ranker built for autonomous Android automation within tight mobile memory constraints (**6 GB physical RAM minimum / 8 GB+ recommended** on physical devices, plus **host-offloaded inference support** for desktop emulators). Fine-tuned from [`google/electra-large-discriminator`](https://huggingface.co/google/electra-large-discriminator) (`335M` parameters) as a discriminative cross-encoder on multi-framework Android accessibility trees and quantized to **INT8 (~335 MB)**, AndroidFolate runs via **LiteRT** with hardware NPU acceleration across **Google Tensor**, **Qualcomm Hexagon**, **Samsung Exynos**, and **MediaTek APU**—and executes directly on desktop host accelerators when grounding trees dumped from emulated Android sessions without requiring PyTorch or `transformers` at inference time.

AndroidFolate acts as a fast, zero-hallucination UI grounding engine for single-step Android actions (`click`, `type`, `scroll`, `long_click`) across **Native Android Views / Jetpack Compose**, **React Native**, **Flutter**, and embedded **WebViews**. For a turnkey desktop CLI and emulator automation harness (AVD discovery, compact tree snapshots, session management, and action execution), see **[Frowse](https://github.com/figranium/frowse)** (`AndroidDriver`).

## Highlights

- **Multi-Framework Accessibility Grounding:** Unified serialization schema covering **Native Views / Jetpack Compose**, **React Native**, **Flutter** Semantics trees, and embedded **WebViews**.
- **All Four Mobile NPU Vendors at Launch:** Static-bucketed **INT8 LiteRT** compilation targeting **Google Tensor**, **Qualcomm Hexagon**, **Samsung Exynos**, and **MediaTek APU**.
- **Host-Offloaded Inference for Desktop Emulators:** Accepts serialized accessibility trees extracted from desktop emulators/VMs (via **[Frowse](https://github.com/figranium/frowse)** `AndroidDriver` or custom ADB/UIAutomator harnesses), bypassing physical SoC allowlists so the INT8 model runs natively on the desktop host (**Apple Neural Engine / Core ML**, **desktop GPU**, or **CPU XNNPACK**).
- **Tiered 6 GB / 8 GB+ Physical Memory Footprint:** Compact ~335 MB INT8 model with on-demand NPU session unloading on **6 GB RAM** devices (~5.2 GB usable RAM floor) and persistent warm NPU sessions on **8 GB+ RAM** devices.
- **Zero-Hallucination Node Resolution:** Scores and ranks only interactive nodes present in the live `AccessibilityNodeInfo` hierarchy—never inventing coordinates or missing elements.

## Artifacts & Architecture

| Artifact | Backbone | Precision / Format | Disk Size | Target Runtime |
| :--- | :--- | :--- | :--- | :--- |
| **`model_quantized.tflite` (Planned)** | `google/electra-large-discriminator` | Static `INT8` LiteRT | ~335 MB | LiteRT NPU Delegates (Tensor / Hexagon / Exynos / APU) & Desktop Host (ANE / GPU / XNNPACK) |
| **`androidfolate-large` (Checkpoint)** | `google/electra-large-discriminator` | `float32` Safetensors | ~1.34 GB | PyTorch / Training |

- **Backbone:** `ElectraForSequenceClassification` (`24` transformer layers, `1024` hidden size, `16` attention heads, `num_labels=1`) initialized from `google/electra-large-discriminator` (`335M` parameters).
- **Serialization Schema:** Normalizes framework-specific node attributes (`className`, `resource-id`, `testID`, `contentDescription`, `accessibilityLabel`, Flutter Semantics `label`/`hint`, ARIA labels, visible `text`, and interactive state flags) while pruning unlabeled layout containers.

## Supported Hardware & NPU Matrix

### Physical Android Devices

Hardware NPU acceleration requires **6 GB+ physical RAM** (~5.2 GB usable RAM floor) and a dedicated transformer-capable NPU across flagship and upper-midrange Android devices (generally 2022 onwards):

- **6 GB Physical RAM (Minimum Tier):** Supported via on-demand NPU session unloading after inference to avoid memory pressure alongside foreground apps.
- **8 GB+ Physical RAM (Recommended / Optimal Tier):** Keeps the ~335 MB INT8 NPU session warm in memory for zero cold-start latency.

| NPU Vendor | Supported SoCs | Example Supported Devices (6 GB+ RAM) |
| :--- | :--- | :--- |
| **Google Tensor** | Tensor G2 and newer (all Pixel 7 series onwards) | Pixel 7a / 7 / 7 Pro, Pixel 8a / 8 / 8 Pro, Pixel 9 / 9 Pro / 9 Pro Fold, Pixel 10 / 11 series |
| **Qualcomm Hexagon** | Snapdragon 8-series and upper 7-series | Galaxy S22–S26 (Snapdragon), OnePlus 10–15, Nothing Phone (2) / (3) / (4a), Poco F5 / F6 |
| **Samsung Exynos** | Exynos 1380, 1480, 1580, and 2400+ series | Galaxy A54 / A55 / A56 (6 GB / 8 GB+), Galaxy S24 / S24+ (Exynos), Galaxy Z Flip 7, Galaxy S26 |
| **MediaTek APU** | Dimensity 7200, 8000-series, and 9000-series | Redmi Note 13 Pro+, Nothing Phone (2a), Xiaomi 13T / 14T Pro, Vivo X100 / X200 |

### Emulated Android on Desktop (Host-Offloaded Inference)

- **Supported Environments:** Android Studio AVD, Cuttlefish, Waydroid, Genymotion, and desktop Android VMs on macOS, Linux, and Windows.
- **Harness-Decoupled Execution:** Instead of emulating a mobile NPU or consuming guest VM memory inside the emulator, AndroidFolate processes accessibility trees extracted by an external host harness—such as **[Frowse](https://github.com/figranium/frowse)** (`AndroidDriver`) or custom ADB/UIAutomator pipelines—bypassing physical SoC allowlists so the INT8 model runs natively on the desktop host (**Apple Silicon Neural Engine / Core ML**, **desktop GPU**, or **CPU XNNPACK**).

### Unsupported Hardware Examples

Physical devices lacking a transformer-capable NPU or falling below the usable memory floor are excluded to maintain on-device performance:

- **Physical Devices with <= 4 GB RAM:** Entry-level 4 GB devices fall below the ~5.2 GB usable RAM floor and cannot safely host the runtime alongside foreground apps.
- **Physical Budget / Older SoCs:** Budget lines such as the **Galaxy A1x series**, 6-series Snapdragon chips (including **Nothing Phone (4b)** on Snapdragon 6 Gen 4) lacking transformer-capable NPUs, and non-Android mobile platforms (iOS/iPadOS).

## Planned Usage

Model weights (`figranium/androidfolate` on Hugging Face), serialization utilities, and LiteRT NPU inference bindings are not yet released. The following is the planned download command once available:

```bash
hf download figranium/androidfolate --local-dir ./androidfolate-int8
```

For end-to-end CLI automation on desktop emulators or ADB-connected devices, use **[Frowse](https://github.com/figranium/frowse)** with `AndroidDriver`.

## Framework-Stratified Evaluation

*Weights and benchmark results are pending; no release date is scheduled.*

| Split | UI Framework | Steps | Avg Candidates | Top-1 | Top-3 | Top-5 | MRR | NPU Latency |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`eval_native_compose`** | Native Android Views & Jetpack Compose | — | — | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* |
| **`eval_react_native`** | React Native | — | — | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* |
| **`eval_flutter`** | Flutter Semantics | — | — | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* |
| **`eval_webview`** | Android WebView | — | — | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* |

## License & Attribution

Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

*Android is a trademark of Google LLC. AndroidFolate is an independent open-source project by Figranium and is not affiliated with or endorsed by Google.*
