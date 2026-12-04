# layer-shika

<div align="center">
  <h1 style="font-size: 5em;">🦌</h1>
  <p><i>"A cute library where Slint UIs grow antlers and become cute Wayland shells."</i></p>
  <p><b><a href="https://codeberg.org/waydeer/layer-shika">Main repo</a> | <a href="https://git.dren.dog/waydeer/layer-shika">Mirror</a> | <a href="https://github.com/waydeerwm/layer-shika">Temp mirror (github)</a></b></p>
</div>

<p align="center">
  <a href="https://docs.rs/layer-shika/latest/layer_shika/"><img src="https://img.shields.io/docsrs/layer-shika" alt="docs.rs"></a>
</p>

> [!IMPORTANT]
> **This is Touchveil's fork of layer-shika**, not the main repository. For general use, take
> layer-shika from [upstream](https://codeberg.org/waydeer/layer-shika). See
> [About this fork](#about-this-fork) for what is different here.

Oh deer! 🦌 You've stumbled upon `layer-shika`, a Rust library providing Wayland layer shell integration with Slint UI. Create overlay windows, status bars, panels, popups, and more, that integrate seamlessly with Wayland compositors.

> [!CAUTION]
> This library is currently in early development and is not yet ready for production use. API may change before 1.0.

> [!NOTE]
> **Coming soon:** A complete Wayland shell built on top of layer-shika! Stay tuned for updates.

## Features

- **Slint Integration**: Runtime `.slint` file compilation via slint-interpreter or compile-time code generation. Support via pre-compiled is planned.
- **Multi-Surface Support**: Create multiple independent layer shell windows, each with its own configuration and lifecycle
- **Flexible Configuration**: Both fluent builder API and declarative configuration support
- **Comprehensive Popup System**: Full `xdg-popup` protocol implementation with multiple positioning modes, grab support, and content-based sizing (rework in progress)
- **Multi-Output Support**: Per-monitor component instances with flexible output policies (primary only, all outputs, specific outputs)
- **Event Loop Integration**: Custom event sources (timers, channels, file descriptors) via calloop integration
- **Clean-like Architecture**: Organized as a Cargo workspace with clear separation of concerns (domain, adapters, composition)
- **HiDPI Support**: Configurable scale factors for high-resolution displays
- **Session Lock Support**: `ext-session-lock-v1` protocol integration for lock screens

## Architecture

layer-shika is organized as a **Cargo workspace** with three crates:

- **domain** ([crates/domain/](crates/domain/)): Core domain models, value objects, and port trait definitions. No external dependencies.
- **adapters** ([crates/adapters/](crates/adapters/)): Concrete implementations for Wayland (smithay-client-toolkit), rendering (femtovg + EGL), and platform integration.
- **composition** ([crates/composition/](crates/composition/)): Public API layer providing Shell-based API, builder patterns, and system integration.

This clean-like architecture enables flexibility, and clear dependency boundaries (composition → adapters → domain).

## Current Status

**What's Working:**

- Multi-surface shell with builder and declarative configuration APIs
- Wayland layer shell protocol (wlr-layer-shell) via smithay-client-toolkit
- Full xdg-popup protocol support with flexible positioning and sizing
- EGL context management with femtovg renderer integration
- Multi-output detection, tracking, and per-output component instances
- Event handling framework with ShellEventContext and ShellControl
- Custom event loop integration (timers, channels, file descriptors)
- HiDPI scale factor support
- Session lock support via ext-session-lock-v1 protocol

> [!WARNING]
> **Known Limitations:**
>
> - Documentation is work in progress
> - Some edge cases may not be fully tested
> - It's recommended to wait for a stable release before using this library in production projects
>
> However, if you want to experiment with the current version, feel free to do so! Development is trying to be as fast as a running skippy deer!

## Quick Start

Check out the [examples/](examples/) directory for comprehensive demonstrations.
Each example includes detailed documentation and can be run with:

```bash
cargo run -p simple-bar
cargo run -p multi-surface
cargo run -p declarative-config
cargo run -p session-lock
...
```

See the [examples README](examples/README.md) for detailed usage instructions and patterns.

## Usage

> [!IMPORTANT]
> If you want to use it now, use this repo as a dependency instead of crates.io versions.

## First Stable Release

The aim is to have the first stable release by the end of February 2026, with a focus on core functionality and API stability.

Stay tuned!

## Contributing

> [!TIP]
> As the library is in a very early stage, it's recommended to open an issue to discuss ideas or proposed changes before submitting contributions. The project doesn't bite, it's not that kind of deer!

## About this fork

This fork exists for [Touchveil](https://github.com/Otzlotz/touchveil-ai), a touchscreen
overlay for Hyprland. Touchveil's overlay draws its panel with Slint on a layer-shell surface
through layer-shika, and it needs a few fixes and trims that are not in upstream (yet).
Touchveil depends on this fork as a Git dependency pinned to a commit.

It is upstream commit `0a68433` plus these changes:

- **Output names at startup:** the `OutputPolicy` got no connector names at startup, so a
  monitor could not be chosen by name. `prefetch_output_metadata()` now runs before the
  surfaces are created.
- **Output size:** because of that prefetch, the mode events arrived before any surface
  existed and the surface stayed 1×1 pixel. The mode is now remembered and applied later.
- **Rendering without a Wayland event:** if the event loop was woken by another source
  (a channel or a timer), `process_events` returned on `WouldBlock` before rendering, so the
  window showed the previous state. This affects anyone who uses channels or timers.
- **Animations:** the event loop slept until the next event, so Slint animations jumped to
  their end. During an animation it now redraws at the frame rate (~60 Hz), and Slint's
  clock is advanced before every callback.
- **Mouse and keyboard only when present:** `wl_pointer` and `wl_keyboard` were always
  requested, which wlroots compositors (e.g. Sway) answer with a protocol error when the seat
  has no such device. They are now created once the seat reports them and released when
  they go away. A pointer shared between surfaces is no longer released for all of them when
  one surface goes away (e.g. a monitor is unplugged).
- **Without winit:** the Slint feature `backend-winit-wayland` is not needed, because
  layer-shika brings its own platform, and it pulled in ~55 crates. Slint is now at least
  1.18.1 and `wayland-backend` with `client_system` is listed directly.
- **Without session lock and popups:** Touchveil uses neither `ext-session-lock-v1` nor
  `xdg_popup`. Both are removed with their domain types, API and examples (~6,300 lines), so
  a `PopupWindow` (also `ContextMenu`, `ComboBox`) in a `.slint` file does not work here.

The feature list above describes upstream, including the parts removed here. Fixes that are
useful to everyone, above all the `WouldBlock` one, are worth offering upstream.
