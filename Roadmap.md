# Motivation

The Flash Player has existed since 1996, and there are millions of pieces of Flash content around the web. This content represents an important piece of computing history and culture. Unfortunately, as browser support has faded, this history is no longer easily accessible. This will become even worse [as the Flash Player reaches end-of-life in 2020](https://theblog.adobe.com/adobe-flash-update/).

Ruffle's chief goal is to preserve this legacy content and keep it accessible for the future. Ruffle is an Adobe Flash Player written in the Rust programming language, compiling both to the desktop and to the web.

Ruffle has 4 goals, roughly in order of priority:
1) **Ease of Use**: SWF content should remain easily accessible. Ruffle's HTML5 client is a first-class citizen, allowing the playback of SWFs without external software.
2) **Compatibility**: Strive to acceptably display the wide range of SWF content available on the web.
3) **Accuracy**: Behave as close to the original Flash Player as possible.
4) **Speed**: The content should run full-speed.

In-browser emulation is the best way to accomplish these goals:
 * Manual conversion to modern platforms is time-consuming and simply not possible given the vast amount of SWF content.
 * Automatic conversion is possible, but still requires user intervention. Ideally users can run the SWF content directly without a conversion process.
 * Desktop players and plug-ins have the best performance, but most users do not want to install extra software. Ruffle offers a desktop player, but the primary focus is on the web client.
 * Accurate emulation of the majority of SWF content is possible given the current state of web APIs.
 * WebAssembly has opened to door for better performance in the browser.
 
Rust was chosen as the programming language because:
 * Rust is a systems programming language, giving the tools and performance necessary for emulation.
 * Rust is the best way to target WebAssembly. Rust considers WebAssembly [a primary platform](https://forge.rust-lang.org/platform-support.html), allowing Ruffle to run in the browser with high speed.
 * [Rust has a thriving community](https://insights.stackoverflow.com/survey/2019#most-loved-dreaded-and-wanted), which is key for attracting contributors.
 * Rust has a large focus on [memory safety](https://blog.gds-gov.tech/appreciating-rust-memory-safety-438301fee097), avoiding bugs and easing traditional concerns about the security of Flash content.

There have been existing efforts to re-implement the Flash Player, including Gnash, Shumway, and Lightspark. Of these, only Lightspark is still maintained. Porting one of the existing C++ projects to Web using Emscripten is another path forward, and, in fact, may be the fastest way to getting a large amount of content running quickly. This project's goal is a fresh start in a modern codebase with the web as a primary platform.

# Milestones
 * **Initial proof-of-concept**. In progress.
    * Estimated time: 2 months
    * First display of animations and SWF content
    * Basic animations and test movies
    * Initial audio output
    * Functionality both on the desktop and the web
    * Example SWFs:
      * [Heroes of Cybertron](https://www.newgrounds.com/portal/view/5136) (Animation, complex art, gradients)
 * **Interactivity and basic ActionScript 1.0/2.0**
   * Estimated time: 3 months
   * Preloaders (support streaming download of the SWF)
   * Interaction (play buttons, keyboard, mouse)
   * V-Cam
   * Example SWFs:
     * [Bitey of Brackenwood](https://www.newgrounds.com/portal/view/158417) (Preloader, some scripting)
     * [Trapped](https://www.newgrounds.com/portal/view/2366) (Early game, keyboard interaction)
     * [Combat Instinct](https://www.newgrounds.com/portal/view/3516) (Early game, mouse interaction)
     * [Tankmen 2](https://www.newgrounds.com/portal/view/332674) (V-Cam)
 * **Full ActionScript 1.0/2.0**
   * AS API
   * Example SWFs:
     * [Alien Hominid](https://www.newgrounds.com/portal/view/59593)
     * [Achievement Unlocked](https://www.newgrounds.com/portal/view/474371)
     * [The Room Tribute](https://www.newgrounds.com/portal/view/547307) (Bitmap effects)
 * **Initial ActionScript 3.0**
   * Estimated time: 4 months
   * Execution of AVM2 bytecode (ABC)
   * Implementation of key AS3 APIs (DisplayObject, MovieClip, EventListener, etc.)
   * Example SWFs:
     * [Madness: Rising](https://www.newgrounds.com/portal/view/512343) (Scripted effects, animations)

# Rendering

Ruffle could support multiple rendering backends:

 * GPU rendering via tessellation using [lyon](https://github.com/nical/lyon). This is the current method used in the Ruffle desktop player. Tessellation is performed via [lyon](https://github.com/nical/lyon).
 * GPU rendering via [Pathfinder](https://github.com/servo/pathfinder). This offers high-quality vector art rasterization and anti-aliasing. Long-term, this will probably be the best rendering solution for both desktop and web.
 * Rendering using the [web Canvas APIs](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API). The vector art is converted to SVG and drawn onto an HTML Canvas element. This is the current method used by the Web player.
 * Pure software rendering. It would be good to have a pure software renderer for reference. Ideally, this could be a pixel-perfect match to the official Flash Player renderer, which may be necessary for 100% accuracy in some cases.
