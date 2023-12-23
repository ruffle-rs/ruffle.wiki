Ruffle is a [Flash Player](https://www.adobe.com/products/flashplayer.html) emulator for the web and desktop written in the [Rust programming language](https://www.rust-lang.org/). As browsers drop support for the Flash plugin, Ruffle hopes to reimplement the Flash Player to keep the rich legacy of content alive and accessible.

Ruffle reads [SWF files](https://en.wikipedia.org/wiki/SWF) and attempts to play them back just as the Flash Player does. Ruffle can run on the desktop as a standalone application or in a web browser using WebAssembly. The following platforms are currently supported:

## Desktop ##
 * Windows
 * macOS
 * Linux

## Web ##
 * Officially supported:
    * Chrome v87 or higher
    * Edge v87 or higher (much slower with the "Enhance your security on the web" setting, [see the FAQ](https://github.com/ruffle-rs/ruffle/wiki/Frequently-Asked-Questions-For-Users#edge-webassembly-error))
    * Firefox v84 or higher
    * Safari v14 or higher on macOS
    * Safari v14 or higher on iOS and iPadOS
    * Chrome on Android
    * Firefox on Android
 * Not officially supported, but may work:
    * Brave
    * Opera
    * Tor Browser (no audio due to Tor restrictions. See [#1992](https://github.com/ruffle-rs/ruffle/issues/1992) for more information)
    * Waterfox G3
    * Kiwi Browser
    * Yandex Browser (extension has issues, see [#7279](https://github.com/ruffle-rs/ruffle/issues/7279) for more information)
    * Older versions of officially supported browsers
    * SwitchBru DNS
 * Not officially supported, and does not work:
    * Internet Explorer
    * Waterfox Classic
    * Pale Moon (as of July 2021, doesn't work on all content it was tested on, and freezes browser)
    * Basilisk
    * Epic Privacy Browser
    * PlayStation 4 browser
    * Nintendo 3DS browser
    * Nintendo DSI browser

A [browser extension](https://github.com/ruffle-rs/ruffle/wiki/Using-Ruffle#browser-extension) for Chrome and Firefox is also available that will use Ruffle to play Flash content on web pages without any Flash plugin.

Grab a [nightly build](https://ruffle.rs) and [read the usage page](https://github.com/ruffle-rs/ruffle/wiki/Using-Ruffle) for instructions on how to test Ruffle.

Ruffle is still in the early stages of development, so many features are still being implemented. A current focus is adding ActionScript 2.0 and 3.0 support. [Contributions](https://github.com/ruffle-rs/ruffle/blob/HEAD/CONTRIBUTING.md) are welcome! Follow the [project roadmap](https://github.com/ruffle-rs/ruffle/wiki/Roadmap) for more information about the timeline of development.