# Cranpose plugin template 0.15.0

- New Project creates the Showcase 0.1.40 starter on Cranpose 0.37.0. Its web
  build uses cranpose-build 0.7.5.
- The SDK and the plugin UI crates build on Cranpose 0.37.0.
- The host waits ten seconds in place of half a second for the end of a process
  that it killed.

## Cranpose plugin template 0.14.0

- New Project creates the Showcase 0.1.39 starter on Cranpose 0.36.0. Its web
  build uses cranpose-build 0.7.4, which records the first screen on a machine
  without a GPU too, such as a GitHub runner.
- The SDK and the plugin UI crates build on Cranpose 0.36.0.

## Cranpose plugin template 0.13.0

- New Project creates the Showcase 0.1.38 starter on Cranpose 0.35.0. Its web
  build uses cranpose-build 0.7.0.
- The SDK and the plugin UI crates build on Cranpose 0.35.0.
- The Linux build needs no D-Bus crates: Cranpose has a client of its own.

## Cranpose plugin template 0.12.0

- New Project creates the Showcase 0.1.37 starter on Cranpose 0.34.0. Its web
  build uses cranpose-build 0.6.0, which asks for the WebGPU pipelines of the
  first screen while the browser still reads the page.
- The SDK and the plugin UI crates build on Cranpose 0.34.0.

## Cranpose plugin template 0.11.0

- New Project creates the Showcase 0.1.36 starter on Cranpose 0.33.1.
- The SDK and the plugin UI crates build on Cranpose 0.33.1.
- A release build for Linux needs `spirv-opt`, from the package `spirv-tools`.
- The hot-reload smoke test finds the binaries of Cargo 1.100.

## Cranpose plugin template 0.10.6

- The SDK builds on rand 0.10, sha2 0.11, syn 3 and zip 9.

## Cranpose plugin template 0.10.5

- New Project creates the Showcase 0.1.33 starter on Cranpose 0.22.4.
- The SDK and the plugin UI crates build on Cranpose 0.22.4.

## Cranpose plugin template 0.10.4

- New Project creates the Showcase 0.1.32 starter on Cranpose 0.17.2.
- The SDK and the plugin UI crates build on Cranpose 0.17.2.

## Included since 0.10.3

- The project snapshot reports the Cranpose the project resolves and the
  newest on crates.io, which `cargo search` finds through Cargo's own network
  settings. The `updateCranpose` action moves the workspace's Cranpose
  requirements to it and resolves the lockfile again, or restores both when
  Cargo cannot.
- The SDK builds on Cranpose 0.17.0, and the GPU crate uses `cranpose-wgpu`,
  which Cranpose renders with on every platform since 0.16.
- The framework override of the Cranpose main check also rewrites Cranpose
  requirements that main's version does not meet.

## Cranpose plugin template 0.10.2

- New Project creates the Showcase 0.1.30 starter. Its Release workflow
  installs cranpose-build for the web bundle, which the 0.1.29 starter's
  Release workflow did not, so a tagged release failed there.

## Included since 0.10.1

- The SDK builds on Cranpose 0.13.0 from crates.io.
- The GPU crate uses `wgpu` 30.0.1 from crates.io, which Cranpose renders with
  on desktop since 0.13.0, so devices and textures still pass between them as
  one `wgpu` type.
- New Project creates the Showcase 0.1.29 starter on Cranpose 0.13.0. A new
  package depends on `cranpose = "0.13.0"`.

Consumers that pin Cranpose themselves move to 0.13.0 with this release; two
framework versions in one graph do not share types.

## Included since 0.10.0

- The SDK builds on Cranpose 0.9.32 from crates.io in place of a 0.1.176
  commit. The GPU crate uses the `cranpose-wgpu` fork that Cranpose renders
  with, so devices and textures pass between them as one `wgpu` type.
- New Project creates the Showcase 0.1.28 starter on Cranpose 0.9.32: Wear OS
  and Apple Watch apps, CI and release builds of every target, a TestFlight
  workflow and the cranpose-build workflow for Apple builds from Linux or
  Windows. A new package depends on `cranpose = "0.9.32"`.
- `AppShell` sets the renderer's root scale from its density, so the
  decorations no longer call `set_root_scale`.

Consumers that pin Cranpose themselves move to 0.9.32 with this release; two
framework versions in one graph do not share types.

## Included since 0.9.0

- Shared native GPU presentation for animated editor counters and edit-to-preview
  lightning: Metal on macOS, DirectComposition/DX12 on Windows, and Vulkan on
  Linux X11 and JetBrains Runtime Wayland.
- One renderer per IDE window follows scrolling, folding and display scaling.
  Animations stop when settled, with no rendered frame copies through the CPU.
  Unsupported graphics environments retain static editor counter text.
- Preview recomposition counts link inspection data to composable definitions.
  Overlapping Pick targets offer a chooser before source navigation.
- Native probes cover transparency, input passthrough, text updates, movement,
  lightning and idle behavior. Hardware checks passed on Apple M5, Windows
  RTX 2070 and Linux Intel UHD 730, including Wayland at 125% scaling.

These facilities are reusable template SDK components. Preview tracking and
decoration rendering do not affect application release builds.

`WorkspaceLease::artifacts_path()` provides separate build output for each
concurrent lease and retains it across clean restarts. This moves the preview
build isolation fix into the SDK for other plugin compilers to reuse.

## Included since 0.8.2

- The preview controller reconnection test turns off automatic preview start,
  so controllers that start a preview on their own, like Cranpose Studio
  0.14.4, can run it. No behavior change in the SDK.

## Included since 0.8.1

- Live values for literals that have not run yet apply immediately again. 0.8.0
  compiled every value edit in a file that had such a literal, for example an
  animation duration or a number in a click handler, so most edits waited for
  the compiler.
- Strings and characters get no glyph or popup; they are edited in place and
  their edits still apply live. Numbers, booleans and colors keep their controls.
- Plainer wording in the New Project card, the popup hint, project statuses and
  messages.
- The hot-smoke `--structural-state` step checks that an edit to a literal that
  has not run applies without compiling.

## Included since 0.8.0

The first tagged release of the template and its Rust SDK. The SDK crates
share the template version, and Cranpose Studio and Cranpose Build pin this
release.

## Editor and live values

- Value knobs, color swatches, stability badges and composable-call underlines
  are painted by the editor itself, so they stay attached to the text while
  scrolling. The transparent overlay only draws transient effects.
- Live-value popups apply every complete value as you edit. Typing shares one
  Undo step per popup, drags and boolean choices get their own, and incomplete
  input shows its reason inline.
- Live values for a literal that has not run since its file was compiled are
  compiled, so the compiler reports values that do not fit their type. Values
  for literals that have run still apply without compilation.
- Clicking a glyph gives its open hover control keyboard focus. Dense files
  insert glyphs in guarded editor batches without moving carets.

## Studio building blocks

- Native IDE list popups with speed search, checkmarks and separators, and
  native tooltips, for plugin toolbars.
- Previews stay mounted across source navigation. Pick works without the
  inspector. Compiled source paths resolve to editable files, including
  generated launchers.
- Inspection discards observations that arrive after visibility changes.

## Cranpose

- The SDK, **Create Cranpose App** manifests and the bundled Showcase starter
  use Cranpose 0.1.176. New projects offer Cranpose's development-only
  `hot-reload` feature, which keeps remembered state across structural hot
  patches.
- The hot-smoke tool's `--structural-state` step checks that structural edits
  keep state and that literals that have not run are compiled.
- The framework compatibility check builds the complete Cranpose main graph.
