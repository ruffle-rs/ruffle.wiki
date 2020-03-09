Ruffle is a [Flash Player](https://www.adobe.com/products/flashplayer.html) emulator for the web and desktop written in the [Rust programming language](https://www.rust-lang.org/). As browsers drop support for the Flash plugin, Ruffle hopes to reimplement the Flash Player to keep the rich legacy of content alive and accessible.

Ruffle reads [SWF files](https://en.wikipedia.org/wiki/SWF) and attempts to play them back just as the Flash Player does. Ruffle can run on the desktop as a standalone application or in a web browser using WebAssembly. The following platforms are currently supported:

 * Desktop
    * Windows
    * macOS
    * Linux
 * Web
    * Chrome
    * Firefox
    * Safari on macOS
    * Safari on iOS
    * Chrome on Android
    * Firefox on Android

A [browser extension](https://github.com/ruffle-rs/ruffle/wiki/Using-Ruffle#browser-extension) for Firefox and Chrome is also available that will use Ruffle to play Flash content on web pages without any Flash plugin.

Grab a [nightly build](http://ruffle-rs.s3-website-us-west-1.amazonaws.com/) and [read the usage page](https://github.com/ruffle-rs/ruffle/wiki/Using-Ruffle) for instructions on how to test Ruffle.

Ruffle is still in the early stages of development, so many features are still being implemented. A current focus is adding ActionScript support. [Contributions](https://github.com/ruffle-rs/ruffle/wiki/Contributing) are welcome! Follow the [project roadmap](https://github.com/ruffle-rs/ruffle/wiki/Roadmap) for more information about the timeline of development.