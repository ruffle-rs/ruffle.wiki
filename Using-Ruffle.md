[Nightly builds](https://github.com/ruffle-rs/ruffle/releases/) of Ruffle are available for all platforms. To download a build, click the Assets dropdown, then click the appropriate file for your platform.

You will also need an SWF file to run; try some [Ruffle approved test SWFs](https://github.com/ruffle-rs/ruffle/wiki/Test-SWFs).

# Web Demo

The easiest way to try out Ruffle is to visit the [web demo page](https://ruffle.rs/demo/), then click the `Browse...` button to load an SWF file of your choice. This works in any modern mobile or desktop browser, as long as you have an SWF file downloaded to your device.

The [Internet Archive's Flash collection](https://archive.org/details/softwarelibrary_flash) has a constantly growing selection of Flash files running via Ruffle in your browser - no download required.

# Desktop

Desktop builds of Ruffle are available for Windows, Mac and Linux. 

## Windows

On the [Releases page](https://github.com/ruffle-rs/ruffle/releases/), click the link ending in `_windows.zip`. After the file has downloaded, right-click it and choose "Extract All." Open the extracted folder and double-click the `ruffle.exe` file. Use the file chooser that pops up to pick an SWF file on your computer.

If you receive an error message indicating a missing DLL, you'll need to install the x64 [2015-2019 Visual C++ Redistributable](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads).

## MacOS

On the [Releases page](https://github.com/ruffle-rs/ruffle/releases/), click the link ending in `_mac.tar.gz`. After the file has downloaded, double-click it to extract it. Right-click the `ruffle` executable and choose "Open." Use the file chooser that pops up to pick an SWF file on your computer.

## Linux

On the [Releases page](https://github.com/ruffle-rs/ruffle/releases/), click the link ending in `_linux.tar.gz`. After the file has downloaded, extract it and run the `ruffle` executable. Use the file chooser that pops up to pick an SWF file on your computer.

## Command-line Usage

After you have extracted the appropriate file for your platform, navigate to the extracted folder using your Terminal or Command Prompt. 

If you're on Windows, type `ruffle filename.swf` to run an SWF, or type `ruffle --help` to see the rest of the command-line options.

If you're on Linux or Mac, type `./ruffle filename.swf` to run an SWF, or type `./ruffle --help` to see the rest of the command-line options.

# Browser Extension

The browser extension works in Chrome, Firefox, and Safari 14+. Install the extension using the following steps:

## Chrome

 * On the [Releases page](https://github.com/ruffle-rs/ruffle/releases/), click the link ending in `_extension.zip`.
 * Unzip the downloaded file into a folder.
 * Navigate to [`chrome://extensions/`](chrome://extensions/).
 * Turn on Developer mode in the top right corner.
 * Click Load unpacked.
 * Select the extension folder.

## Firefox

 * On the [Releases page](https://github.com/ruffle-rs/ruffle/releases/), **right-click** the link ending in `_firefox.xpi` and choose "Save Link As..."
 * Navigate to [`about:debugging`](about:debugging).
 * Click on This Firefox.
 * Click Load Temporary Add-on...
 * Select the .xpi file that you saved.

The extension will only be loaded for the length of your browsing session. If you don't want to reinstall the extension every time you open Firefox, you'll need to use [Firefox Developer Edition](https://www.mozilla.org/en-US/firefox/developer/).

## Safari

 * On the [Releases page](https://github.com/ruffle-rs/ruffle/releases/), click the link ending in `_extension.zip`.
 * Double-click the downloaded file to unzip it.
 * Launch the terminal and navigate to the unzipped folder
 * Run `xcrun safari-web-extension-converter .`
 * After the conversion has completed, click run on Xcode
 * In Safari Enable `Allow Unsigned Extensions` from the Develop Menu
 * Enable the extension by checking the box in `Safari -> Preferences -> Extensions`

**Note: Converting the extension to be Safari compatible requires Xcode 12+ to be installed. For using the extension Safari 14+ is required**

# Web

For integrating Ruffle onto your own website:

* Download the latest [Ruffle nightly build for web](https://github.com/ruffle-rs/ruffle/releases/).
* Extract it into a directory on your web server.
    * (**Note:** If you are using Python to spin up an HTTP server please use Python `3.8.*` as previous versions of Python do not support the WebAssembly MIME type.)

You may then use Ruffle as a polyfill for legacy Flash embeds, or use the Ruffle JavaScript API directly.

<a name="configure-wasm-mime-type"></a>
## Configure WebAssembly MIME Type

Your webserver must serve any `.wasm` files with `application/wasm`, and sadly not all do by default. If you encounter the error `Incorrect response MIME type. Expected 'application/wasm'` then this is your problem.

### Apache

Apache doesn't serve these files correctly by default, you will need to add this to your `httpd.conf` configuration file and reload it:

```
AddType application/wasm .wasm
```

If you do not have access to the server's `httpd.conf` or don't want this change to apply to your entire server, you can instead add the line to a `.htaccess` file on the path where Ruffle's files are located.

For more information please consult [the Apache documentation](https://httpd.apache.org/docs/2.4/mod/mod_mime.html#addtype).

### NGINX

NGINX doesn't serve these files correctly by default, you will need to add this to your configuration and reload it:

```
types { application/wasm wasm; }
```

For more information please consult [the NGINX documentation](https://nginx.org/en/docs/http/ngx_http_core_module.html#types).

### Other HTTP Servers

Check to see if Ruffle works without any configuration changes. If you encounter the `Incorrect response MIME type. Expected 'application/wasm'` error then please do the following:

* Consult the documentation of your server software to see how to add custom MIME types. You want to set `.wasm` files to `application/wasm`.
* Inform us over at [issue #400](https://github.com/ruffle-rs/ruffle/issues/400) with your HTTP server software name & version, so we can amend this documentation and help future users.

## Polyfill

Ruffle will automatically replace any old-style Flash embeds on websites with Ruffle players. This is ideal for someone looking to preserve a legacy website with a minimum amount of work. All you need to do is include the following script tag before the closing `</body>` tag on the desired webpage:

```html
<script src="path/to/ruffle/ruffle.js"></script>
```

Both Static and Dynamic Flash embeds on the page should now be replaced with Ruffle.

### Advanced Usage

To control whether polyfills are activated, you can use code like this:

```html
<script>
    window.RufflePlayer = window.RufflePlayer || {};
    window.RufflePlayer.config = {
        "publicPath": "path/to/ruffle/",
        "polyfills": true, // Whether polyfills should be run.
    };
</script>
<script src="path/to/ruffle/ruffle.js"></script>
```

If set to true, which is the default, ruffle will polyfill flash embeds. If set to false, ruffle will not and you can only use the ruffle API.

Ruffle must be loaded before any scripts that detect flash. This can be accomplished by placing the ruffle script tag in the `<head>`, such as immediately before the closing `</head>` tag.

## JavaScript API

The Ruffle JavaScript API can be used to create Ruffle instances directly. This is ideal for sites that already create Flash embeds dynamically and would like more control over Ruffle.

Here is an example of using the Ruffle JavaScript API to play back an SWF file called `movie.swf` located in our web server's root directory. Paste the following script onto your website before the closing `</body>` tag:

```html
<script>
    window.RufflePlayer = window.RufflePlayer || {};
    window.addEventListener("load", (event) => {
        const ruffle = window.RufflePlayer.newest();
        const player = ruffle.createPlayer();
        const container = document.getElementById("container");
        container.appendChild(player);
        player.load("movie.swf");
    });
</script>
<script src="path/to/ruffle/ruffle.js"></script>
```

`RufflePlayer` is a DOM object that can be attached and resized as desired.

### Config Options

Different configuration options exists to be modified after a `RufflePlayer` object is created. The list of options is currently short, but will be updated as development continues.

To specify configuration option values simply set `window.RufflePlayer.config` to a JavaScript literal object with the default values you'd like to change after initializing `RufflePlayer` object.

Use the example below as a guide:

```javascript
window.RufflePlayer = window.RufflePlayer || {};
window.RufflePlayer.config = {
    "publicPath": "path/to/ruffle.js",
    // publicPath is set automatically by ruffle on initialization to be wherever
    // ruffle.js is included from, but can be changed here if desired.
};
```

