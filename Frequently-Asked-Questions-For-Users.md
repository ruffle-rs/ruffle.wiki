<!-- DO NOT CHANGE THE TITLE! It is linked to directly by Ruffle! -->

### What is Ruffle?

Flash Player has been [removed from browsers in 2021](https://www.adobe.com/products/flashplayer/end-of-life.html). As of now, the only ways of using the official player is using desktop players, alternative browsers or obsolete versions of browsers.
Ruffle is a project that allows running Flash content in the browser without the official player.

### Why did I get a message about unsupported content?

Currently Ruffle only supports games written in ActionScript 1 and 2. This includes all games before 2006 and only some games released later.

Unfortunately, your content was using Actionscript 3, which Ruffle does not yet support.

### When will this work?

<!-- Update this date regularly, so that users know the information is up to date -->
There is no single release date. Development is in progress, and as it progresses, simple content will start working first, while more complex content will follow later. However, as of right now (January 14th, 2022), minimal support will take at least several months to develop. See the [ActionScript 3 tracking issue](https://github.com/ruffle-rs/ruffle/issues/1368) for more details.

If you’re wondering why ActionScript 3 support is taking a long time to develop, see [this comment](https://github.com/ruffle-rs/ruffle/issues/4537#issuecomment-870982834) for an in-depth explanation.

### What if I really want to play this content?

While you can no longer run Flash Player in modern browsers, you can still run SWF files in the [official desktop Flash Player](https://www.adobe.com/support/flashplayer/debug_downloads.html). You can also research other projects like [Flashpoint](https://bluemaxima.org/flashpoint/) or [Lightspark](https://lightspark.github.io/).

### Can I install Ruffle on my mobile device?

Ruffle does not have any official mobile apps yet. But websites that self-host content using Ruffle should work in modern mobile browsers. And if you have an Android device, you may be able to install the Ruffle Chrome extension using the Kiwi Browser - see [Using Ruffle](https://github.com/ruffle-rs/ruffle/wiki/Using-Ruffle#chrome) for more details.

As Ruffle emulates text fields, much functionality is missing, including opening the on-screen keyboard on touchscreen devices. In order to input text you can work around this by opening the touch keyboard from the taskbar on Windows or by using [Hacker's Keyboard](https://play.google.com/store/apps/details?id=org.pocketworkstation.pckeyboard) on Android. You must then enable 'use permanent notification' in its settings. It will then show an ongoing notification which you can tap on to invoke the keyboard at any point.

### How do I uninstall Ruffle?
The Ruffle desktop app is portable; just delete its folder to uninstall it.

The extension can be uninstalled by right-clicking on the extension and selecting the "Remove" option. It can also be uninstalled from chrome://extensions (in Chrome or Chromium-based browsers) or about:addons (in Firefox).

If Ruffle is still running on a website after you uninstalled the extension, that means that the site is self-hosting Ruffle - it’s already part of the website itself. If you don't want to use Ruffle, you'll have to visit a different website.

### How do I sponsor this project?

You can sponsor us by visiting [this page](https://github.com/sponsors/ruffle-rs).