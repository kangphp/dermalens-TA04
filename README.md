# DermaLens

An academic Flutter application exploring AI-assisted skin image classification and mobile user experience. This project demonstrates mobile engineering and applied computer vision, not a clinically validated diagnostic tool.

> Research prototype only. Do not use it for medical diagnosis or treatment decisions. Use synthetic or consented demonstration data and avoid uploading sensitive images to unverified services.

## Architecture

```mermaid
flowchart TD
  A[Flutter startup] --> M[MLService initialization]
  A --> P[MultiProvider]
  P --> U[AuthProvider]
  P --> H[HistoryProvider]
  U --> W[AuthWrapper]
  W --> S[Splash screen]
  W --> L[Landing page]
  W --> D[Dashboard]
```

This diagram describes startup and navigation logic observed in the entry point. The dependency manifest includes TensorFlow Lite, image processing, face detection, HTTP and Supabase libraries; their presence alone does not establish an operational backend or clinically validated inference pipeline.

| Source | Purpose |
| --- | --- |
| [lib/main.dart](lib/main.dart) | Startup, theme, provider initialization and auth-based routing |
| [pubspec.yaml](pubspec.yaml) | SDK constraints, dependencies, fonts and model/image assets |
| [lib/providers](lib/providers) | Authentication and history state |
| [lib/services](lib/services) | Application services |
| [lib/screens](lib/screens) | User interface |
| [assets](assets) | Bundled resources |

## Development setup

Prerequisites: Flutter SDK with Dart compatible with the declared `^3.6.1` constraint, Android SDK or another supported target, and any authorized development backend configuration required by the application.

```sh
git clone https://github.com/kangphp/dermalens-TA04.git
cd dermalens-TA04
flutter doctor
flutter pub get
flutter analyze
flutter test
```

Review service/provider configuration and model assets before launching. Use a dedicated development backend if needed; never commit private keys or personal health data. Run `flutter run` only after configuration and dependency checks pass. These commands are a proposed verification sequence, not a tested installation guarantee.

## Portfolio demonstration

Present the academic problem, mobile interface, model initialization and user-state management. Use a synthetic example to explain the intended image analysis workflow. Clearly separate measured research outcomes from application behavior, and credit all project collaborators.

## Limitations and next steps

- Verify supported devices, model assets, preprocessing, class labels and inference behavior.
- Review privacy, backend authorization and data retention before processing user images.
- Exclude generated native build artifacts from future commits after reviewing build requirements.
- Verify reproducibility and test results before claiming completed features or performance.

Static inspection covered the dependency manifest, application entry point, ignore rules and repository layout. No Flutter build, inference benchmark, clinical validation or backend integration test was performed.

The previous README identifies the project as MIT licensed; confirm the applicable license before redistribution.
