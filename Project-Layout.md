# Project Layout

* [`core`](https://github.com/ruffle-rs/ruffle/tree/master/core): Core emulator code, shared among all platforms
* [`desktop`](https://github.com/ruffle-rs/ruffle/tree/master/desktop): Desktop frontend and backend code
* [`render`](https://github.com/ruffle-rs/ruffle/tree/master/render): Rendering backends code
* [`swf`](https://github.com/ruffle-rs/ruffle/tree/master/swf): Crate to handle SWF and AS parsing
* [`video`](https://github.com/ruffle-rs/ruffle/tree/master/video): Video decoding backends
* [`web`](https://github.com/ruffle-rs/ruffle/tree/master/web): Web frontend and backend code
  * [`packages/demo`](https://github.com/ruffle-rs/ruffle/tree/master/web/packages/demo): The web demo page (served at https://ruffle.rs/demo/)
  * [`packages/extension`](https://github.com/ruffle-rs/ruffle/tree/master/web/packages/extension): The Ruffle browser extension
* [`wstr`](https://github.com/ruffle-rs/ruffle/tree/master/wstr): A Flash-compatible implementation of strings using the UCS-2 character set

## Core

The `core` directory contains the Flash Player emulation code. This is used on all platforms to parse and execute the SWF file. The [`Player`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/player.rs) struct is the main entry point of the core code.

## SWF

The `swf` directory contains a library for reading and writing SWF files and ActionScript bytecode.

## Backends

There are several different types of backends to handle platform-specific behavior. There is a trait defining the interface for each type of backend. In addition, a "null" backend is provided for "no-op" behavior during development (for example, [`NullAudioBackend`](https://github.com/ruffle-rs/ruffle/blob/90d1ae53b7b02d0760cdf20f38c7ebc93c3de7da/core/src/backend/audio.rs#L97-L104) does not play any audio).

An instance of each backend type is passed into `Player` when it is created. `Player` uses trait objects to reference the backends, allowing for the backends to be dynamically chosen at runtime.

### Rendering backend

The rendering backend handles drawing vector art, bitmaps, and text in whatever way suits the platform. The interface is defined by the [`RenderBackend`](https://github.com/ruffle-rs/ruffle/blob/master/render/src/backend.rs) trait.

Current rendering backends:
* Desktop and web
  * [`WgpuRenderBackend`](https://github.com/ruffle-rs/ruffle/blob/master/render/wgpu/src/lib.rs) (using [`lyon`](https://github.com/nical/lyon) for vector art tessellation and [`wgpu`](https://github.com/gfx-rs/wgpu) for rendering)
  * [`NullRenderer`](https://github.com/ruffle-rs/ruffle/blob/master/render/src/backend/null.rs)
* Web only
  * [`WebCanvasRenderBackend`](https://github.com/ruffle-rs/ruffle/blob/master/render/canvas/src/lib.rs) (using [`CanvasRenderingContext2D`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D))
  * [`WebGlRenderBackend`](https://github.com/ruffle-rs/ruffle/blob/master/render/webgl/src/lib.rs) (using [WebGL](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API))

Potential future changes:
* Desktop
  * Add software rendering backend?

### Audio backend

The audio backend controls the playback, mixing, and dynamic control of audio from the SWF file. The interface is defined by the [`AudioBackend`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/backend/audio.rs) trait.

Current audio backends:
* [`NullAudioBackend`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/backend/audio.rs)
* [`CpalAudioBackend`](https://github.com/ruffle-rs/ruffle/blob/master/desktop/src/backends/audio.rs) (desktop, using [`cpal`](https://github.com/RustAudio/cpal))
* [`WebAudioBackend`](https://github.com/ruffle-rs/ruffle/blob/master/web/src/audio.rs) (web, using [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)).

Potential future changes:
* Web
  * Use [`AudioWorklet`](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet) as they become standardized.

### UI Backend

The user interface backend handles things such as keyboard and mouse events and changing mouse pointer state. The interface is defined by the [`UiBackend`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/backend/ui.rs) trait.

Current UI backends:
* [`NullUiBackend`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/backend/ui.rs)
* [`DesktopUiBackend`](https://github.com/ruffle-rs/ruffle/blob/master/desktop/src/backends/ui.rs) (desktop)
* [`WebUiBackend`](https://github.com/ruffle-rs/ruffle/blob/master/web/src/ui.rs) (web)

Potential future changes:
* [Add a desktop GUI, including a menu bar and context menu, using egui](https://github.com/ruffle-rs/ruffle/pull/10426).

### Navigator Backend

The navigator backend handles things such as loading external content, HTTP calls, or browsing to different pages. The interface is defined by the [`NavigatorBackend`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/backend/navigator.rs) trait.

Current navigator backends:
* [`NullNavigatorBackend`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/backend/navigator.rs)
* [`ExternalNavigatorBackend`](https://github.com/ruffle-rs/ruffle/blob/master/frontend-utils/src/backends/navigator.rs) (desktop)
* [`WebNavigatorBackend`](https://github.com/ruffle-rs/ruffle/blob/master/web/src/navigator.rs) (web)