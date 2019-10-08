# Project Layout

 * [`core`](https://github.com/ruffle-rs/ruffle/tree/master/core): Core emulator code, shared among all platforms
 * [`swf`](https://github.com/ruffle-rs/ruffle/tree/master/swf): Crate to handle SWF and AS parsing
 * [`desktop`](https://github.com/ruffle-rs/ruffle/tree/master/desktop): Desktop frontend and backend code
 * [`web`](https://github.com/ruffle-rs/ruffle/tree/master/web): Web frontend and backend code
   * [`demo`](https://github.com/ruffle-rs/ruffle/tree/master/web/demo): The web demo page (served at https://ruffle.rs/demo)

## Core

The `core` directory contains the Flash Player emulation code. This is used on all platforms to parse and execute the SWF file. The [`Player`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/player.rs) struct is the main entry point of the core code.

## SWF

The `swf` directory contains a library for reading and writing SWF files and ActionScript bytecode.

## Backends

There are several different types of backends to handle platform-specific behavior. There is a trait defining the interface for each type of backend. In addition, a "null" backend is provided for "no-op" behavior during development (for example, [`NullAudioBackend`](https://github.com/ruffle-rs/ruffle/blob/dbbeccaacd733bb8a63825279187412d99b5043a/core/src/backend/audio.rs#L38-L41) does not play any audio).

An instance of each backend type is passed into `Player` when it is created. `Player` uses trait objects to reference the backends, allowing for the backends to be dynamically chosen at runtime. 

### Rendering backend

The rendering backend handles drawing vector art, bitmaps, and text in whatever way suits the platform. The interface is defined by the [`RenderBackend`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/backend/render.rs) trait.

Current rendering backends:
 * [`NullRenderBackend`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/backend/render.rs)
 * [`GliumRenderBackend`](https://github.com/ruffle-rs/ruffle/blob/master/desktop/src/render.rs) (desktop, using [`lyon`](https://github.com/nical/lyon) for vector art tessellation and `glium` for rendering)
 * [`CanvasRenderBackend`](https://github.com/ruffle-rs/ruffle/blob/master/web/src/render.rs) (web, using [HTML5 CanvasRenderingContext2d](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D))

Potential future changes:
 * Desktop
   * Drop [`glium`](https://github.com/glium/glium) in favor of [`gfx-hal`](https://github.com/gfx-rs/gfx)
   * Add [Pathfinder](https://github.com/servo/pathfinder) backend
   * Add software rendering backend?
 * Web
   * Use `gfx-hal` and WebGL over canvas by default

### Audio backend

The audio backend controls the playback, mixing, and dynamic control of audio from the SWF file. The interface is defined by the [`AudioBackend`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/backend/audio.rs) trait.

Current audio backends:
 * [`NullAudioBackend`](https://github.com/ruffle-rs/ruffle/blob/master/core/src/backend/audio.rs)
 * [`RodioAudioBackend`](https://github.com/ruffle-rs/ruffle/blob/master/desktop/src/audio.rs) (desktop, using [`rodio`](https://github.com/RustAudio/rodio))
 * [`WebAudioBackend`](https://github.com/ruffle-rs/ruffle/blob/master/web/src/audio.rs) (web, using [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)).

Potential future changes:
 * Desktop
   * Drop `rodio` and use only [`cpal`](https://github.com/RustAudio/cpal), doing all the mixing ourselves.
 * Web
   * Decode audio on the fly and playback using [`ScriptProcessorNode`](https://developer.mozilla.org/en-US/docs/Web/API/ScriptProcessorNode). (possibly as an option).
   * Use [`AudioWorklet`](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet) as they become standardized.

## UI Backend

Not yet implemented. This backend will handle things such as changing mouse pointer state.

## Navigator Backend

Not yet implemented. This backend will handle things such as loading external content, HTTP calls, or browsing to different pages.