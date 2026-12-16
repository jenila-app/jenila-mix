# Third-party notices

## miniaudio

- Upstream: <https://github.com/mackron/miniaudio>
- Version: 0.11.26
- Revision: `9634bedb5b5a2ca38c1ee7108a9358a4e233f14d`
- Selected licence: MIT No Attribution (MIT-0)
- Licence text: `third_party/miniaudio/LICENSE`

## stb_vorbis

- Upstream: <https://github.com/nothings/stb> (`stb_vorbis.c`)
- Version: 1.22, fetched 2026-10-05 from the `master` branch
- Selected licence: MIT, one of the two it is offered under (the other is the public domain)
- Licence text: at the end of `third_party/stb_vorbis/stb_vorbis.c`
- Use: decodes Ogg Vorbis files (`src/engine/engine_vorbis.inc`)

## Apple Lossless (ALAC) decoder

- Upstream: <https://github.com/macosforge/alac> (`codec/`, decoder files only)
- Revision: `c38887c5c5e64a4b31108733bd79ca9b2496d987`, each file pinned by
  SHA-256 in `hook/third_party_alac.dart`
- Licence: Apache License 2.0; Copyright (c) 2011 Apple Inc.
- Licence text: `third_party/alac/LICENSE`
- Use: decodes Apple Lossless on Android, which has no decoder for it
  (`src/jenila_alac.cpp`, `src/engine/engine_mediacodec_alac.inc`, #1590)

## Signalsmith Stretch

- Upstream: <https://github.com/Signalsmith-Audio/signalsmith-stretch>
- Revision: `57b93f4e9206a089a45387eaa39bdc9f310d3308`
- Web release version: 1.3.2
- Licence: MIT
- Licence text: `third_party/signalsmith-stretch/LICENSE.txt`

## Signalsmith Linear

- Upstream: <https://github.com/Signalsmith-Audio/linear>
- Version: 0.6.6
- Revision: `7bb1c8f36794d6980080ce817c91f8da8fe56a66`
- Licence: MIT
- Licence text: `third_party/signalsmith-linear/LICENSE.txt`

## ONNX Runtime headers

- Upstream: <https://github.com/microsoft/onnxruntime>
- Vendored content: C and C++ API headers only
- API version: 29
- Licence: MIT
- Copyright: Microsoft Corporation
- Licence text: `third_party/onnxruntime/LICENSE`
- Distribution note: the runtime binary is dynamically discovered at runtime
  and is not bundled by this package. Pin its upstream release and record its
  platform-specific notices before distributing it with a Jenila release.

## ONNX Runtime, DirectML build (Windows x64)

- Upstream: <https://www.nuget.org/packages/Microsoft.ML.OnnxRuntime.DirectML>
- Version: 1.24.4 (`onnxruntime.dll`, pinned by SHA-256 in
  `../jenila_model_runtime_onnx/hook/third_party_lock.dart`)
- Licence: MIT; Copyright: Microsoft Corporation
- Distribution note: bundled with the Windows app beside the executable.

## ONNX Runtime (Android arm64)

- Upstream: <https://central.sonatype.com/artifact/com.microsoft.onnxruntime/onnxruntime-android>
- Version: 1.29.0 (`jni/arm64-v8a/libonnxruntime.so` of the AAR, pinned by
  SHA-256 in `../jenila_model_runtime_onnx/hook/third_party_lock.dart`)
- Licence: MIT; Copyright: Microsoft Corporation
- Distribution note: bundled in the Android app's native libraries (#864).

## DirectML (Windows x64)

- Upstream: <https://www.nuget.org/packages/Microsoft.AI.DirectML>
- Version: 1.15.4 (`DirectML.dll`, pinned by SHA-256 in
  `../jenila_model_runtime_onnx/hook/third_party_lock.dart`)
- Licence: Microsoft's redistributable licence for `Microsoft.AI.DirectML`,
  which allows shipping `DirectML.dll` with an application.
- Distribution note: bundled with the Windows app beside `onnxruntime.dll`.

## HTDemucs ONNX export (`meta/htdemucs-onnx`)

- Network and weights: HTDemucs, Meta Platforms
  (<https://github.com/facebookresearch/demucs>), MIT
- ONNX export without STFT: <https://huggingface.co/Ghilda/htdemucs-onnx>
  (Ghilda), MIT
- Use: downloaded on demand from Settings, pinned by URL, size and SHA-256 in
  `stem_models`' download lock; never committed.

## WhisperKit (`argmax-oss-swift`)

- Upstream: <https://github.com/argmaxinc/argmax-oss-swift> (formerly
  `argmaxinc/WhisperKit`)
- Version: 1.1.1
- Revision: `1bbc57cb7fe6410248a685b1c5a3c6d56adc2ed4`
- Licence: MIT; Copyright (c) 2024 argmax, inc.
- Licence text: `LICENSE` at that revision
- Use: a Swift Package Manager dependency of the macOS plugin (its `WhisperKit`
  product, through `JenilaLyrics`), fetched at build time and linked into the
  app, never vendored: transcribes vocal stems with Whisper on the Neural
  Engine (lyrics, issue #694).

## swift-transformers Hub and Tokenizers (inside WhisperKit)

- Upstream: <https://github.com/huggingface/swift-transformers>, version
  1.1.6 (`573e5c9036c2f136b3a8a071da8e8907322403d0`)
- Vendored content: the Hub and Tokenizers sources, copied and modified by
  Argmax into WhisperKit's `ArgmaxCore` target (`Sources/ArgmaxCore/External`),
  so they ship with the `WhisperKit` product
- Licence: Apache License 2.0; Copyright 2022 Hugging Face SAS
- Licence text: in WhisperKit's `NOTICES`, at the revision above
- Distribution note: a release with the lyrics feature must carry the
  Apache-2.0 text and that attribution in the app's acknowledgements.
