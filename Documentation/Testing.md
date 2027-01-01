<!-- Copyright 2026 Software Deck Pty Ltd; SPDX-License-Identifier: Apache-2.0 -->
# Tests and coverage

[Documentation index](README.md) | [Public API reference](APIReference.md)

## PR #6 merge verification

The maintainer requested completing PR #6 while continuing to accept the previously measured Android color difference. The decoded-color tests retain their original 8/255 assertion and report a known issue only for the BT.709 fixture's red channel, in the observed direction and within a maximum difference of 24/255. The independent Media3 control and SwiftVideo export use the same acceptance rule. Other channels, other fixtures, larger deviations, missing frames, timing, audio, effects and cleanup remain failures. No renderer or color-conversion implementation changed.

A new production-preview regression applies the raw player's unchanged overlay and gap assertions to SwiftVideo's adapter through both Surface and SurfaceView boundaries. It seeks forward to the overlay, forward into a gap, and backward to the overlay. The maintainer approved separating the three raw Media3 seek/reset failures from supported API merge gates. All six raw controls remain enabled with their original assertions under the display name "Upstream diagnostic: raw Media3 multi-sequence seeking". Only the observed missing-green-overlay assertion with no player error is recorded as an intermittent known issue for raw seek (both pipelines) and legacy reset. Initial/background frames, errors, recreation controls and release checks remain hard failures. Public-preview tests never receive this exception; player recreation remains the supported SwiftVideo strategy. Swift Testing reports upstream diagnostics and the accepted color limitation as known issues in the retained test events, rather than claiming those upstream operations passed.

The first full API 35 run of `33e9ad3` exposed an audio export watchdog timeout (no output for 25 seconds). Swift Testing events showed three rendering suites running concurrently: audio effects, motion titles and general render behavior. The two newer suites each had their own `.serialized` trait, which does not serialize them with other suites. They now extend the existing serialized `RenderBehaviorTests`, matching masks and segmentation. Assertions, fixture sizes and watchdog deadlines remain unchanged; the failed baseline is retained with candidate evidence. Focused repeated checks and full platform checks verify the shared scheduling boundary.

Candidate verification uses an isolated worktree, the existing installed toolchains and disposable API 34/35 emulators. No dependency, deployment target or persistent toolchain setting changed. The exact-commit results and CI links are recorded in [PR #6](https://github.com/shial4/SwiftVideo/pull/6). Merge requires all supported API tests and all six existing coverage gates; known diagnostic counts are reported separately. Historical failed runs below remain evidence of the original failures, not passing results.

## Focused Android preview timing fix

Verified January 1, 2027, at `c7f06e17eac13a9087091612d314bb5b2efbda24`. The API 35 early-frame assertion paired a previously read transport position with pixels captured later. The preview clock also came from a 33 ms polling snapshot. The adapter now reads the live clock when called on its owning looper, and the probe publishes the capture-time position and RGB samples together. Off-looper position reads retain the existing atomic snapshot. Original color limits, the 100 ms early-frame tolerance, clip durations and deadlines are unchanged.

A controlled 150 ms delay between the original position and pixel reads reproduced two initial-gap failures in each of two API 35 runs. Diagnostic capture-time clocks placed the first red frames at 939 ms or later for the 1,000 ms gap, inside the existing tolerance. A new regression retains that observation delay while reading the immutable frame/clock snapshot. Five API 35 runs passed all original initial-gap and short-clip cases plus the delayed-observer regression.

### Android checks

The same APK ran 12 selected test functions on API 34 and API 35 arm64, covering the changed probe's public preview consumers and the outstanding color/raw-player controls. API 34 completed in 163.742 seconds; API 35 in 153.579 seconds. Both passed all nine selected public preview functions, including timing, effects/motion, surface replacement, seek/retiming, release and all 20 audio-trim cases. Both retained exactly seven assertions in three other functions: four BT.709 color assertions and missing overlays in legacy seek, frame-processor seek and legacy reset. The raw recreation controls passed. These are failed Android runs, not passing release gates.

The independent color experiment now identifies the new-pipeline processing exception: RC2's `QueuingGlShaderProgram` requires a framebuffer, but the hardware-buffer converter supplies a texture without one. Adding a neutral identity copy before readback lets that experiment finish; it still produces source/export red values of 253/230 and 0/18, identical to the existing pipeline. All temporary diagnostic code was restored. No rendering workaround or color compensation was adopted.

### Apple checks

The affected `LayerPreviewTests` and `LayerPlaybackTests` passed on macOS and the iOS 27.0 Simulator: eight test functions in two suites on each platform. Commands used `swift test --filter 'LayerPreviewTests|LayerPlaybackTests'` and the two matching `xcodebuild -only-testing` selectors. The installed Apple tools were Xcode 27.3 (27C47) and Swift 6.4.4. Swift/Skip metadata, native Android test-library and Kotlin APK builds passed; all 118 first-party source/configuration header checks and whitespace checks passed.

### Verification scope and release decision

Only affected tests were rerun, as requested. A task-local runner supplied Swift Testing's JSON filter to the existing native test library; emitted test IDs confirmed the selection. Generated Kotlin/Gradle and committed CI configuration were not edited. Initial isolated-run attempts failed to load native callback libraries until the local runner explicitly registered the existing SkipBridge/SwiftVideo libraries; those setup failures remain recorded. The normal generated runner was restored after testing. Android runtime checks ran without competing builds. Disposable task AVDs were removed; existing user devices and unrelated local edits were preserved.

Evidence, source diffs, every attempt, exact commands, the iOS result bundle and APK hashes remain under ignored `.build-coverage/android-fixes/`. The focused Android APK SHA-256 is `0f7843bd0e0597eb3e021931009dff2dbe8d8251f21235b5f67d644d0009c6a9`. This focused follow-up does not rerun full CI, consumer tests or coverage gates, and does not supersede the full-run records below. PR #6 remains draft and unmerged because the seven assertions still fail. Stable dependency and beta-acceptance gates also remain unchanged; no tag or release is created or moved.

## Media3 RC2 verification

Reviewed January 1, 2027, at `e4a40fd9d945554ba2561db2ceb2eb4050c2cb5f`. All six direct Media3 declarations and all 11 resolved Media3 artifacts use `1.12.0-rc02`. This is a development update, not a release candidate that passed its gates. No production renderer change or test-assertion relaxation was adopted.

| Local check | Observed result | Measured coverage |
| --- | --- | --- |
| macOS library | 121 tests in 18 suites passed | Real exports and core behavior |
| iOS 27.0 Simulator, iPhone 18 Pro | 120 tests in 18 suites passed | Core 2,379/2,460 (96.71%); segmentation 137/168 (81.55%) |
| Editor and example | Six editor-model tests and both platform example builds passed | No UI coverage claim |
| Android API 34 arm64 | 71 native core tests passed; all 138 app tests completed in 215.512 seconds with seven issues | Core 1,659/1,757 (94.42%); native segmentation 37/41 (90.24%); Media3 1,864/2,090 (89.19%); segmentation bridge 161/179 (89.94%) |
| Android API 35 arm64 | 71 native core tests passed; all 138 app tests completed in 421.115 seconds with eight issues | Core 1,659/1,757 (94.42%); native segmentation 37/41 (90.24%); Media3 1,863/2,090 (89.14%); segmentation bridge 161/179 (89.94%) |

Both APIs retained four BT.709 color assertions: source/export red-channel values of 253/230 and 0/18 in both the independent Media3 control and SwiftVideo export. Both also retained three missing-overlay assertions in raw player seek without the frame processor, seek with it, and reset without it. Recreation controls and the registered public preview effects/motion/audio-seek test passed. API 35 additionally failed the initial-gap visibility assertion: the test observed video before its timeline start with a 1,000 ms timeline offset and 250 ms source trim. No codec, export-watchdog or audio/playback-deadline failure occurred in these complete runs. The early-frame failure was unresolved at this revision; the focused timing fix above supersedes that diagnosis. Prior API 35 failures below remain recorded.

[Apple CI](https://github.com/shial4/SwiftVideo/actions/runs/53139203227) passed at the same code commit: 121 macOS tests, 120 iOS tests, six editor tests, the iOS example build, 96.75% core coverage and 81.55% segmentation coverage. [Android CI](https://github.com/shial4/SwiftVideo/actions/runs/53139203230) passed the test build and all 71 native core tests. Hosted API 34 x86_64 instrumentation completed all 138 tests in 430.254 seconds with six issues: four color assertions and raw seek/reset missing overlays without the frame processor. Frame-processor seek and the initial-gap visibility test passed in that run, but their local failures remained unresolved at that revision. Public preview effects/motion/audio-seek checks passed in 3.915 seconds. Hosted Android coverage was skipped after instrumentation failed. The Android example build also passed.

All six local coverage thresholds were met. Profiles from failed Android instrumentation are diagnostic measurements, not a passing runtime gate. The API 34 and API 35 runs used the same APK, SHA-256 `04031f2e292b01d640fcaaf03b9a790c1b826c7a6e99b23ebb500c502497e51d`, with no competing local builds. Local tools were Xcode 27.2 (27B52), Apple Swift 6.4.2, Skip 1.9.19, Swift Android 6.4.0 with NDK r30, Gradle 9.8.2, JDK 27.0.1.0.2 and Android Emulator 37.3.10. Disposable API 34/35 arm64 emulators used SwiftShader, 720x1280, two cores and 4 GB RAM. Existing installed tools were reused. Local native builds needed a process-scoped wrapper to pass `--build-system native`; hosted Android builds retained Swift Android 6.3.2 and NDK r27d from the committed setup.

A separate API 34 experiment selected `DefaultGlFrameProcessor` in the independent reference export. Its default-pipeline control retained both color assertions. The new-pipeline comparison failed with a frame-processing error before output color could be assessed; the full experimental suite completed in 280.828 seconds with eight issues. This does not establish a color fix or identify the deeper processing failure. The temporary probe edits were reverted, and the experiment's APK and logs are separate from the unchanged candidate evidence.

Logs, test events, exact commands, dependency metadata, APK hashes and coverage reports are retained locally under ignored `.build-coverage/media3-rc02/`; hosted artifacts remain with the linked runs. Historical attempts below remain recorded. Header and documentation checks passed. PR #6 stays draft and unmerged: Android runtime must pass, hosted coverage must execute successfully, and stable promotion requires compatible published stable dependencies and the remaining [release gates](ReleasePlan.md#release-gates).

## Preview and effects integration

On November 22, 2026, `develop` merged published stable `main` at `af71771` and added registry-backed composition/layer previews in `dca4f62`. Custom visual effects and motion titles use the export implementations and preserve their authored clocks after trim, split and seek. Android custom audio clears DSP history on seek and finishes processors after player release. Stable 0.0.2 and its tag are unchanged.

The follow-up `37764d6` makes the new audio-seek regression observe the first PCM callback after a DSP reset. Clearing observations before an asynchronous seek allowed an in-flight block from the old player to be mistaken for new playback. It also selects the existing `org.swift.test.SwiftTestRunner` JUnit entry point directly, avoiding dependency-class discovery while retaining every native Swift test.

| Target | Observed local result | Measured coverage |
| --- | --- | --- |
| macOS library | 121 tests in 18 suites passed; eight focused audio tests passed after the fixture correction | Real exports and core behavior |
| iOS 27 Simulator | 120 tests in 18 suites passed | Core 2,379/2,460 (96.71%); segmentation 137/168 (81.55%) |
| Android native core | 71 tests in 10 suites passed | Core 1,660/1,757 (94.48%); segmentation 37/41 (90.24%) |
| Example editor model | Six tests passed | No UI coverage claim |

Both the [implementation Apple CI](https://github.com/shial4/SwiftVideo/actions/runs/44994440137) and [corrected-commit Apple CI](https://github.com/shial4/SwiftVideo/actions/runs/44995411099) passed. The latter runs 121 macOS tests, 120 iOS tests, six editor tests and the iOS example build, with core coverage 2,380/2,460 (96.75%) and segmentation 137/168 (81.55%). Local logs remain in the ignored `.build-coverage/pr6-resume/` directory. No toolchain was installed, dependency upgraded, assertion relaxed or coverage scope reduced.

The completed [Android CI at `37764d6`](https://github.com/shial4/SwiftVideo/actions/runs/44995411064) passed both build jobs and all 71 native core tests. App instrumentation completed 138 tests in 16 suites in 388.202 seconds, recording exactly seven known diagnostic assertions: four BT.709 color checks and three raw Media3 seek/reset overlay checks. The new public preview test passed in 3.206 seconds, including custom visual/audio effects, motion titles, forward/backward seeking and processor cleanup. New layer tests and existing supported preview, export and segmentation checks passed. None of the local watchdog, codec or playback-deadline failures below recurred in this hosted run. The instrumentation failure skipped hosted Android coverage; this is not a passing platform gate.

The first API 35 arm64 app run on `dca4f62` completed 138 tests in 16 suites in 1,167.559 seconds with 26 assertions: four color, two raw seek/reset, two from the new audio-test observation race, three export watchdog timeouts, eleven audio-trim playback deadlines, one retimed-playback deadline and three canonical-preview checks. New layer-effect/motion tests passed. Both existing AVD data images lacked installation space, so this run used temporary emulator data; background app installation/compilation and heavy guest CPU activity were observed. These observations do not establish the cause of every timing failure. The original events, grouped issues, logcat and coverage are retained, not replaced by a later pass. Its measured Media3 coverage is 1,864/2,090 (89.19%) and segmentation bridge coverage 161/179 (89.94%); passing coverage percentages do not make this failed suite a passing runtime gate.

The `37764d6` comparison passed all 71 native core tests and the new public preview test (4.348 seconds), including three forward/backward seeks, custom GPU effects, motion titles, audio clock resets and processor cleanup. The app suite then reached the existing 15-minute limit without completing. Partial events retain two reference-color assertions, two PCM export/inspection errors, two continuous-video checks, six audio-trim playback deadlines, one canonical-preview check and two raw seek/reset assertions. No complete app coverage or runtime pass is claimed for this attempt. Task-owned emulators were stopped and their temporary data removed; existing AVD apps/data were preserved.

The codec error exposed a test-helper cleanup defect: a throwing `stop()` could prevent `release()` after configuration or startup failed. Follow-up `951297b` releases the inspection decoder directly, which is valid in MediaCodec error states. Swift/Skip metadata and Kotlin APK compilation pass. The local Kotlin build needed a one-command `-Pkotlin.incremental=false` rebuild after an incremental internal-helper lookup error; no persistent build setting changed. This cleanup correction does not establish that the local codec/timing failures are resolved.

Final [Apple CI at `951297b`](https://github.com/shial4/SwiftVideo/actions/runs/44997621619) passed all 121 macOS tests, 120 iOS tests, six editor tests and the iOS example build. Hosted core coverage is 2,380/2,460 (96.75%) and segmentation coverage 137/168 (81.55%).

Final [Android CI at the same commit](https://github.com/shial4/SwiftVideo/actions/runs/44997621533) passed both build jobs and 71 native core tests. App instrumentation completed all 138 tests in 16 suites in 385.005 seconds with the same seven diagnostic assertions as `37764d6`: four color checks and missing overlays in raw seek without the frame processor, raw seek with it, and raw reset without it. All new layer/effect tests passed; the public preview effects/motion/audio-seek test passed in 3.160 seconds. No additional assertion or local timing/codec failure recurred. Hosted Android coverage was skipped after instrumentation failed. The current code remains ineligible to merge; stable Media3 and passing runtime/coverage gates are still required.

The checked-in [iOS](Coverage/ios.json), [Android native core](Coverage/android-core.json), and [Media3](Coverage/android-media3.json) reports contain the measured November 22 local profiles above. The Media3 profile comes from the first complete, failed app run; it is not evidence of a passing Android runtime gate.

## Combined development verification

The merged `develop` implementation was tested locally on November 10, 2026, and its results reviewed on November 13. It combines stabilization head `b0179f4`, extensibility head `1e4a6aa`, and preview head `fb8b612`. No release tag was created or moved. This is consolidation evidence, not a stable release pass.

| Target | Observed result | Measured coverage |
| --- | --- | --- |
| macOS library | 117 tests in 18 suites passed | Real exports and core behavior |
| iOS 27 Simulator | 116 tests in 18 suites passed | 2,383 / 2,464 lines, 96.71% |
| Android native core | 69 tests in 10 suites passed | 1,593 / 1,680 lines, 94.82% |
| Android API 35 arm64 app | 132 tests in 16 suites completed; six known diagnostic assertions on recheck | Media3: 1,825 / 2,046 generated lines, 89.20% |
| Optional segmentation | Image/video and failure/recovery checks passed | iOS 137/168 (81.55%); native Android 37/41 (90.24%); Media3 161/179 (89.94%) |
| Example editor | Six model tests and both platform app builds passed | No UI coverage claim |

All six existing coverage thresholds pass when processing these local profiles. Android instrumentation remains a failed suite: four BT.709 color assertions and two raw-player seek/reset assertions match the preview baseline. The first combined run recorded those six issues plus one audio-preview startup timeout (`red-with-offset-music.mp4`, zero source trim) while example builds were running. The unchanged APK recheck, without competing builds, completed in 235.190 seconds with all audio checks passing and the original six issues. The first timeout remains recorded as an intermittent verification risk; the recheck does not establish its cause or erase it.

The initial merge regressions verified that layer masks use source coordinates before crop and that unsupported custom effects/motion titles failed before writing a preview. Export retained the custom visual/audio and motion-title callbacks through the shared Android composition builder. That snapshot did not support custom registry and motion-title previews; the November 22 integration above adds them.

The [historical coverage reports](https://github.com/shial4/SwiftVideo/tree/0626b8f/Documentation/Coverage) preserve this combined snapshot. Current checked-in reports describe the November 22 integration above. Existing installed toolchains were used, with no local toolchain installation or package-version upgrade for consolidation.

### PR #6 hosted CI review

Reviewed November 13, 2026, at `0626b8f3d071c4c794a51b4a2d6ad322033e739f`. [Apple CI](https://github.com/shial4/SwiftVideo/actions/runs/43303004344) passed. [Android CI](https://github.com/shial4/SwiftVideo/actions/runs/43303004590) passed the test-binary build, example build and 69 native core tests. App instrumentation completed 132 tests in 16 suites with seven assertions; its failure prevented the hosted Android coverage gate from running.

- Four BT.709 color assertions: source/export red-channel differences of 23 and 18, reproduced by both the independent Media3 control and SwiftVideo export.
- Three raw-player paused-seek assertions: missing green overlays for legacy seek/reset and frame-processor seek. Both recreation controls and the supported SwiftVideo preview paths passed. Audio checks passed; the local startup timeout did not recur.

The frame-processor seek assertion is additional to the latest six-assertion baseline, but it is not newly introduced by consolidation. The [earlier alpha verification](https://github.com/shial4/SwiftVideo/blob/39c1b84/Documentation/Testing.md#latest-complete-coverage-snapshot-010-alpha5) recorded the same intermittent raw control failure. Its test and probe sources are unchanged from that revision. No new production-path regression was identified in this hosted run. This does not establish that the raw failure is fixed or permit a passing Android gate.

On November 13, all development Media3 artifacts were temporarily aligned to [1.12.0-beta01](https://developer.android.com/jetpack/androidx/releases/media3#1.12.0-beta01) for a local candidate check, using the unchanged native test libraries and test assertions. Skip metadata and Android APK compilation passed. API 35 arm64 instrumentation completed 132 tests in 16 suites with six assertions: the same four color checks and two legacy seek/reset checks. Supported preview, audio, effect and segmentation checks passed. The frame-processor seek control passed in this run, but it had also passed intermittently on alpha02; this is not proof of a fix. The candidate did not clear the runtime gate and remains prerelease, so dependency declarations were restored to alpha02. Complete local events and logs are retained under `.build-coverage/pr6-beta/`; no candidate was tagged or published and no coverage pass is inferred from this failed run.

## 0.0.2 promotion verification


The stable 0.0.2 promotion preserves beta.4's implementation, tests, dependency pins, example and test tooling. The approved CI change separates the Android example build and reuses cached setup; assertions, coverage thresholds and runtime limits remain unchanged. Preview and extensibility remain on `develop` and are not part of this release. On November 21, 2026, the maintainer reported beta.4 use in Swideo without observed problems and requested publication. Exact usage dates were not supplied; see the [maintainer acceptance record](ReleasePlan.md#maintainer-acceptance).

Fresh local checks on November 21 used the existing Xcode 27.2 and Android tools:

- All 44 macOS library tests and six editor model tests passed.
- An independent macOS SwiftPM consumer resolved exact beta.4 and exported a one-second title composition with combined clip/track speed and ordered filters.
- The exact-tag iOS 27.0 Simulator consumer passed its eight-second 1280x720 title/image and captioned picture-in-picture export, including speed and EQ.
- The exact-tag API 35 arm64 Kotlin/AAR consumer passed three tests for exports, fractional PCM trims and missing-input cleanup. A second run retained outputs for independent inspection and also passed all three tests.
- AVFoundation independently decoded the iOS and Android delivery-resolution outputs: both contain eight seconds of 1280x720 H.264 video at 30 fps with non-silent audio. Decoded frames were inspected for titles, captions and picture-in-picture. All three Android fractional-trim outputs have immediate audio, the expected fade and a silent tail, with no delayed start.
- Source headers, dependency notices, documentation links and whitespace checks passed. No toolchain was installed and no assertion or coverage threshold was relaxed.

Local logs, media and test bundles are retained in the ignored `.build-coverage/release-002/` directory. Final hosted verification must pass on the release commit before tagging; its commit and CI links are recorded in the [0.0.2 release notes](https://github.com/shial4/SwiftVideo/releases/tag/0.0.2). The coverage figures below remain the measured beta.4 baseline, not a claim that a newer CI run has already passed.

The first promotion commit, `c7796a1`, passed [Apple CI](https://github.com/shial4/SwiftVideo/actions/runs/44897275670): 44 macOS tests, 44 iOS tests, six editor-model tests, the iOS example build and 95.39% iOS line coverage. [Android CI](https://github.com/shial4/SwiftVideo/actions/runs/44897275687) was cancelled at its 45-minute build-job limit while finishing the example APK. Native compilation and portable test packaging passed; runtime tests and coverage did not run. This timeout is not a passing Android gate. The November 22 CI fix runs the example independently, using the setup action already on `develop`, and requires a fresh successful run before publication.

Independent consumers also resolved `c7796a1` and passed the macOS export, iOS canonical scene and all three Kotlin/AAR checks. The first Kotlin rerun could not install because the emulator lacked storage; removing the disposable SwiftVideo instrumentation package resolved that setup failure. No test assertion was changed.

Published November 22 at `af717712951834e18d2d1266c4102fc0503743f6`. [Apple CI](https://github.com/shial4/SwiftVideo/actions/runs/44957712746) and [Android CI](https://github.com/shial4/SwiftVideo/actions/runs/44957712698) passed. Independent SwiftPM, iOS Simulator and all three Kotlin/AAR consumer checks then resolved and passed the published `0.0.2` tag. Coverage was 95.39% iOS, 95.94% Android core and 91.02% Media3. This stable evidence does not replace the separate development gates above.

## Frozen beta.4 evidence

The [0.0.2-beta.4](https://github.com/shial4/SwiftVideo/releases/tag/0.0.2-beta.4) snapshot was verified on November 10, 2026, at `311107384330d3c1670546b6eeef806447fdb0d9` with Media3 1.11.1. Exact-commit [Apple CI](https://github.com/shial4/SwiftVideo/actions/runs/42682862180) and [Android CI](https://github.com/shial4/SwiftVideo/actions/runs/42682863148) pass, including example builds and all coverage gates. The 0.0.1 tag predates playback speed and ordered filters. The stable promotion is recorded above; see the [release plan](ReleasePlan.md).

| Target | Observed result | Coverage |
| --- | --- | --- |
| macOS library | 44 tests, 6 suites passed | Integration and core behavior |
| iOS Simulator | 44 tests, 6 suites passed | 1,469 / 1,540 lines, 95.39% |
| Android API 34 hosted / API 35 local instrumentation | 47 tests, 6 suites passed on each | Real Media3 exports and native Swift tests |
| Android native Swift core | 35 tests, 4 suites passed | 921 / 960 lines, 95.94% |
| Android Media3 bridge | Hosted instrumentation coverage | 578 / 635 generated lines, 91.02% |
| Example editor model on macOS | 6 tests passed | Asset loading, edits, history, selection, failure handling |

The beta.4 coverage reports remain available at its immutable tag. Coverage files on `develop` describe the combined implementation recorded above; they must not be treated as beta.4 evidence. Workflow badges link to live CI.

Independent SwiftPM and native Kotlin/AAR consumers passed before publication and after resolving exact `0.0.2-beta.4` to the SHA above. The macOS consumer exported a title with combined clip/track speed and filters. A separate iOS 27.0 Simulator package consumer exported the eight-second canonical example and decoded frames at 0, 1, 3, 5 and 7 seconds. The API 35 arm64 Kotlin consumer passed three tests covering export and missing-input cleanup, fractional PCM source ranges, and the same canonical example. Post-tag iOS smoke took 2.425 seconds and the three Kotlin tests took 15.770 seconds; these are emulator/simulator observations, not phone benchmarks.

The original 0.0.1 manual editor checks covered macOS, iOS Simulator, and Android Emulator. That historical Android export was independently decoded as an eight-second 1920x1080 MP4. Current routine tests use 320x180; release smoke checks use 1280x720. An earlier unsigned Release build for physical iPhones compiled, but has not been run on hardware.

## Preview baseline before consolidation

At `fb8b612`, [Apple CI](https://github.com/shial4/SwiftVideo/actions/runs/42685774218) passed 56 macOS and 56 iOS tests and six editor tests. [Android CI](https://github.com/shial4/SwiftVideo/actions/runs/42685774348) passed compilation, the example build and 40 native core tests. Instrumentation completed 75 tests with six assertions: four BT.709 color checks and two missing-overlay checks in raw CompositionPlayer seek/reset controls. The supported recreation path and all audio checks passed. This is not a passing Android release gate; CI coverage processing was skipped after instrumentation failed. The same six assertions occurred locally on API 35.

This historical preview baseline used Media3 1.12.0-alpha02 because 1.11.1 lacks the required preview builder and a published native helper artifact. Stable adoption requires compatible stable dependencies and passing platform gates. Existing diagnostic thresholds remain unchanged; see the [release plan](ReleasePlan.md#known-limitations-and-preview-blockers).

## What the tests verify

- Rational frame/time arithmetic, overflow, input validation, and JSON round trips.
- Builder loops, branches, reusable arrays, thrown errors, stable IDs, immutable modifiers, and bounded text allocation.
- Atomic edits, missing targets, failed-batch rollback, split/trim source ranges, animation continuity, and audio envelopes.
- Export progress, cancellation, cleanup after failure, unsupported capabilities, and protection of existing destinations.
- Independently decoded real exports: duration, dimensions, frame changes, filters, crop, stacking, image opacity, text/animation, audio energy, stereo pan, and fades.
- One-frame Android MP4 exports retain their requested 25 ms or 33.33 ms duration and decode the expected image. The regression test reproduced zero-duration output before the muxer endpoint fix.
- Empty Android video tracks close safely after early cancellation; normal exports retain their requested final duration.
- Android fixture copies have independent file contents, so parallel tests cannot overwrite media another test is decoding.

The media fixtures are deterministic red/blue videos, a green image, and synthesized audio. Pixel and PCM measurements use platform decoders independently of the compositor. Tests allow codec/color conversion tolerances; they do not compare byte-identical compressed files across platforms.

Android Media3 rendering and source-frame decoding share the serialized `RenderBehaviorTests` suite so concurrent tests do not compete for the hosted emulator's graphics and codec resources. Core and fixture file-copy tests remain parallel.

Routine composition tests on both platforms render at 320x180. They verify decoded pixels, overlay placement, relative text motion, timing, and audio fades with much less rendering work than a full HD export. The beta.4 release smoke checks exported the eight-second title/image and captioned picture-in-picture example at 1280x720 and 30 fps with H.264 video and AAC audio on iOS 27.0 Simulator and the Android API 35 arm64 emulator. These checks used clip 2x and track 0.5x audio rates together with a 1000 Hz low-pass filter. iOS used an independent SwiftPM consumer; Android used the same canonical scene through the public Swift API and a native Kotlin consumer. Candidate outputs were independently decoded with AVFoundation for dimensions, duration, frames and non-silent audio. Earlier stable-line checks also covered the API 34 arm64 emulator.

CI compiles Android binaries on macOS and runs them on an Ubuntu KVM emulator with two virtual CPU cores and 4 GB of RAM. Emulator 36.6.11 is pinned to match the version used for local verification. CI uses the same composition tests and Media3 timeout as local tests. The complete device-test command has a fifteen-minute deadline, with thirty seconds to collect diagnostics before forced termination. Individual test assertions and timeouts are unchanged.

Platform-specific renderer failure, text-orientation and PCM preparation tests account for differences in test counts. The orientation test independently checks an asymmetric glyph in decoded output; it reproduced the iOS inversion before the fix and passes on both Apple targets. The Android instrumentation runner appears as one JUnit wrapper; `swt-events.jsonl` records the individual Swift Testing results.

## Coverage scope and gates

CI requires at least 90% iOS source lines, 90% Android shared Swift core lines, and 75% Media3 bridge bytecode lines.

The iOS report includes executable first-party `Sources/SwiftVideo` code for that target, including the Apple renderer. The collector uses the tested binary's LLVM mapping and profiles for the result bundle's devices, because Xcode's `xccov` summary can omit package sources. The report parser also accepts `xccov` input and checks duplicate package/product entries for consistency.

Android core coverage runs an instrumented native Swift test process without a JVM. `SWIFTVIDEO_CORE_COVERAGE` excludes real Android media tests from this process. The Android renderer facade is excluded from this specific percentage because it needs an initialized Android app/JVM; it is exercised by the separate instrumentation suite. The native core percentage must not be described as coverage of the entire Android backend.

JaCoCo measures the generated Kotlin bytecode for the Swift-authored `SwiftVideoMedia3` implementation. It is a separate measurement, not Swift source-line coverage. Dependencies, generated bridge support, fixtures, tools, and the example UI are excluded from the library percentages. The three percentages are not averaged.

## Optional segmentation module

The unreleased `develop` branch includes separate coverage gates for `SwiftVideoSegmentation`: 75% Apple source lines, 90% Android native source lines, and 75% `SwiftVideoSegmentationMedia3` generated bytecode lines. These are independent of the three existing core-library gates and are never averaged with them. The iOS scope includes the Vision adapter even though that system model cannot run in the simulator; macOS tests exercise it with real inference.

At implementation commit `01f70f16b693152b92c9f1724a114941dde4e1f5`, [Apple CI](https://github.com/shial4/SwiftVideo/actions/runs/42684980302) and [Android CI](https://github.com/shial4/SwiftVideo/actions/runs/42684980550) pass, including example builds and every coverage gate. Apple runs 103 macOS and 102 iOS test functions; Android native core runs 64. Local API 35 instrumentation passes 102 functions in 14 suites after the shared PCM fix. Real image and video tests retain the person, remove the background, and recover after missing/corrupt model errors. The normal SwiftVideo Android runtime dependency graph contains no segmentation module or MediaPipe runtime.

| Hosted CI coverage scope | Covered / executable lines | Coverage | Gate |
| --- | --- | --- | --- |
| iOS core library | 2,266 / 2,342 | 96.75% | 90% |
| iOS optional segmentation | 137 / 168 | 81.55% | 75% |
| Android native core | 1,529 / 1,573 | 97.20% | 90% |
| Android native segmentation | 37 / 41 | 90.24% | 90% |
| Android Media3 bridge | 911 / 1,014 | 89.84% | 75% |
| Android segmentation bridge | 161 / 179 | 89.94% | 75% |

These CI measurements cover the extensibility implementation, not the stable beta. The earlier feature reports are attached to the linked CI runs; checked-in JSON files now describe the combined local snapshot above. The separate macOS segmentation measurement is 160/169 executable lines (94.67%), including real Vision inference. Android native segmentation coverage excludes the JVM process; its uncovered native factory calls are exercised in the app suite. The stable-first release order still applies despite passing feature CI. These historical consumer results predate consolidation and do not verify the combined branch.

Independent consumers resolved exact revision `931ea199b7bf0831149f281c628e722301d8e5a6`, whose library implementation matches the passing CI commit above. The native macOS SwiftPM consumer exported ten sequential clips with a compiled Core ML model and one clip with the raw model, checking decoded foreground/background pixels in every clip and total duration. A separate iOS 27.0 Simulator SwiftPM consumer passed a three-clip export with the same per-clip pixel/duration checks in 2.922 seconds. The rebuilt native Kotlin/AAR consumer passed its three-clip check on API 35 arm64 with no skips or failures (1.856 seconds reported by the test runner). All three consumers also verified missing-model cleanup and a successful export afterward through the same service. They use independent package/application targets; these are short integration checks, not phone throughput benchmarks.

The first Android packaging attempt encountered stale Kotlin internal-visibility metadata; cleaning only the generated Media3 module allowed the same source to build. The new iOS consumer initially failed to sign its fixture bundle before tests ran; copying the fixture files individually corrected its layout. Neither required a library source change. Existing installed toolchains and models were used. The [segmentation guide](PersonSegmentation.md#performance-and-verification) retains the separately measured Apple time/memory diagnostic at its original revision.

Apple tests use the app-supplied DeepLabV3 Core ML model on iOS Simulator and also exercise the system Vision model on macOS. Android emulator tests explicitly use CPU inference because the emulator GL translator rejects the MediaPipe GPU delegate's shader-storage-buffer query. Downsampling and compositing still run through the production GPU path. Physical-device GPU inference and sustained phone performance remain unverified. See [person segmentation](PersonSegmentation.md) for the exact model, memory-transfer and quality limits.

## Reproduce Apple tests

From the repository root:

```sh
swift test --build-system native --disable-xctest --enable-code-coverage
swift test --build-system native --package-path Example --disable-xctest
swift Tools/CheckHeaders.swift
```

For iOS, use the `xcodebuild` command in [apple.yml](../.github/workflows/apple.yml), selecting an installed simulator. It runs all applicable suites and writes an `.xcresult`. [CollectIOSCoverage.sh](../Tools/CollectIOSCoverage.sh) requires a passing, nonempty result, exports matching LLVM coverage, and enforces the iOS threshold through `Tools/Coverage.swift`.

Local verification used Xcode 27.2, the iOS 27.0 Simulator, and macOS 26.6.2. CI selects Xcode 26.6 on `macos-26`. Apple video tests require a Metal-capable rendering environment. Blocking decoder and offline audio operations run on the renderer's dedicated serial executor.

## Reproduce Android tests

The complete commands live in [android.yml](../.github/workflows/android.yml). Use an existing Skip installation with a matching Swift Android toolchain/SDK. The local verification configuration is Swift 6.3.2, NDK r27d, Gradle 9.8.2, and an API 34 arm64 emulator. Hosted CI cross-compiles x86_64 Android binaries on `macos-26-intel`, then transfers them to `ubuntu-24.04` for execution. Xcode's compiler builds host metadata, including the Apple AVKit preview; Swift 6.3.2 builds Android binaries. The emulator runner needs only ADB and the packaged binaries; it does not install Swift. On Apple Silicon development machines, use `--arch aarch64` for native builds, `ANDROID_ARCH=aarch64` when packaging, and an arm64 emulator.

The workflow has three jobs: `build` packages the test binaries, `tests` runs after `build`, and `example` builds the editor independently. The example no longer delays the emulator tests. Both macOS jobs use the same [setup action](../.github/actions/setup-android/action.yml), which caches the pinned toolchains and SwiftPM downloads. Gradle manages its dependency and task caches; cache writes are also enabled for same-repository PRs and the development branch. Generated Skip bridges and native incremental build directories are rebuilt from source. Toolchain caches have exact version/setup keys; SwiftPM caches are separated by build job and dependency manifests.

The test jobs perform these steps in order:

1. Generate Skip metadata with `SKIP_DYNAMIC_LIBRARIES=1 xcrun swift build --build-system native --scratch-path .build-media3 --target SwiftVideoTests`.
2. Build the native `SwiftVideo` library and Swift Testing bundle into the generated module's JNI directories.
3. [BuildAndroidTests.sh](../Tools/BuildAndroidTests.sh) builds the instrumented native core executable, runtime libraries, and Media3 test APK, and replaces their generated coverage inputs so read-only files from a prior run do not break packaging. The macOS job also compiles the example editor APK.
4. On the emulator host, [TestAndroid.sh](../Tools/TestAndroid.sh) runs the core executable and Android instrumentation APK, pulls native profiles and JaCoCo data, and retains core output, Swift Testing events and logcat even when a test fails. It removes its copied runtime directory after collecting profiles and on failure. It checks the JUnit result explicitly because Android's instrumentation command can exit zero after test failures.
5. Process the core profiles with the matching NDK `llvm-profdata` and `llvm-cov`, generate the Media3 JaCoCo XML report, and enforce both Android coverage gates.

For local use after generating metadata and building the JNI libraries, set `ANDROID_MODULE` to the generated `SwiftVideo` Gradle module and `SWIFT_VERSION` to the installed version. Run `bash Tools/BuildAndroidTests.sh`, then `bash Tools/TestAndroid.sh` with an emulator connected. Both scripts accept `ANDROID_TEST_ARTIFACTS` to override the default `.build-android-tests` directory. Standard `ANDROID_SERIAL` selects a specific connected device.

Use the NDK LLVM tools matching the Swift Android SDK. A different LLVM version can reject its profile format. On a host with a newer incompatible Apple SDK, select a compatible host SDK using process-scoped `DEVELOPER_DIR` and `SDKROOT`; no global Xcode setting is required.

For a CI instrumentation failure, download the `android-test-results` artifact. `android/swt-events.jsonl` identifies individual Swift tests and recorded issues; `android/logcat.txt` contains Android runtime diagnostics. The single JUnit wrapper failure alone does not identify which Swift test failed. If the job fails before the emulator test step starts, use the workflow step's build/setup log instead.

After editing Swift-authored Media3 code, clean that generated module before rebuilding if Kotlin's incremental cache retains stale internal visibility metadata. Do not patch generated Kotlin or Gradle output to fix a Swift source problem.

## Known color limitation

A separate diagnostic on candidate `7947b27` confirms a synthetic BT.709 color shift with stable Media3 1.11.1. This affects the stable candidate as well as the preview branch. The API 34 arm64 emulator used SwiftShader and exported one second at 1280x720 through the documented Kotlin wrapper. The source was the [320x180 tagged BT.709 fixture](https://github.com/shial4/SwiftVideo/blob/c9577c1f6f75434576aac28810ada1d8fc10f78c/Tests/SwiftVideoTests/Resources/Milestone/bt709.mp4), SHA-256 `60afd7ee563ab14f0497e2898efa2da4242f7972a51535b866761e3223478b5c`.

| Inspection at 0.5 seconds | Source red / blue channel | Export red / blue channel |
| --- | --- | --- |
| Android MediaMetadataRetriever | 255 / 255 | 231 / 239 |
| Independent Apple sRGB decode | 252 / 252 | 232 / 240 |

The independent decode confirms a difference in the exported file, not only in one inspection API. A first-frame comparison of the bundled coastal example also showed RGB differences in both iOS Simulator and Android emulator exports; that comparison includes scaling and encoding differences and is not a perceptual-visibility score. The coastal source is generated artwork animated into video, as recorded in the [asset provenance](../Example/ASSETS.md).

On November 9, 2026, the maintainer accepted these measured SDR color differences as a documented limitation for 0.0.2. They do not block this release. The measurements do not establish visibility across ordinary footage or scope on physical devices. General export tests passing does not prove color fidelity. See the [bounded release exception](ReleasePlan.md#known-limitations-and-preview-blockers); existing pixel assertions and coverage thresholds are unchanged.
The alpha's local example build required `-Pkotlin.incremental=false` on the Gradle command after changing SDK versions: incremental compilation had retained stale SkipLib and SkipFoundation metadata. This is a process-scoped rebuild option, not a project setting or dependency source change. The example declares SDK 37 in its own Skip configuration, as described in [preview integration](Integration.md#experimental-android-preview).

## Limits of verification

The recorded iOS and Android runtime results use simulators and emulators. This is the agreed release-verification scope; physical-device checks are follow-up work when hardware becomes available. Hardware codec availability, vendor GPU/driver behavior, thermal limits, memory pressure and sustained export throughput on phones remain unverified. No frame-rate or GPU-utilization performance claim is inferred from line coverage. Manual editor checks complement the tests; there is no automated cross-platform UI coverage percentage.
