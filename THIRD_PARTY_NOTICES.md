# Third-Party Notices

This project bundles the following third-party libraries and model assets so
that the application can run fully offline.

## Three.js r160.0

- Project: https://threejs.org/
- Source: https://github.com/mrdoob/three.js
- License: MIT
- Files: `vendor/three/three.module.js`, `vendor/three/addons/**`

Copyright © 2010-2024 three.js authors.

## MediaPipe Hands

- Package: `@mediapipe/hands@0.4.1675469240`
- Project: https://developers.google.com/mediapipe/solutions/vision/hand_landmarker
- Source: https://github.com/google-ai-edge/mediapipe
- License: Apache License 2.0
- Files: `vendor/hands/**` including:
  - `hands.js`
  - `hands_solution_packed_assets.data` / loader
  - SIMD and non-SIMD WebAssembly binaries
  - `hands.binarypb`
  - `hand_landmark_full.tflite`, `hand_landmark_lite.tflite`

The hand landmark model files are distributed by Google as part of the
MediaPipe project and are used here under the Apache License 2.0.

## Fonts and imagery

- Typography uses system fonts only; no font files are bundled.
- All sample "photos" are generated procedurally at runtime with the Canvas 2D
  API. No third-party photography is included.
- UI icons are inline SVG authored for this project.

## License texts

- MIT: https://opensource.org/license/mit
- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
