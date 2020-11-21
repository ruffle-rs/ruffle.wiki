[Nightly builds](https://github.com/ruffle-rs/ruffle/releases/) of Ruffle are available for all platforms.

You will also need an SWF file to run; try some [Ruffle approved test SWFs](https://github.com/ruffle-rs/ruffle/wiki/Test-SWFs).

# Desktop

Grab the [latest desktop player](https://github.com/ruffle-rs/ruffle/releases/) for your desired platform. Extract the files to a directory of your choice, then navigate to that directory using your Terminal or Command Prompt. If you're on Windows, run the Ruffle executable by typing this command:

```
ruffle test.swf
```

If you're on Linux or Mac, use this command:

```
./ruffle test.swf
```

If you receive an error message indicating a missing DLL on Windows, you'll need to install the x64 [2015-2019 Visual C++ Redistributable](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads).

# Web

To test an SWF in the web client, you can visit the [web demo page](https://ruffle.rs/demo/), and load the SWF of your choice.

For integrating Ruffle onto your own website:

* Download the latest [Ruffle nightly build for web](https://github.com/ruffle-rs/ruffle/releases/).
* Extract it into a directory on your web server.
    * (**Note:** If you are using Python to spin up an HTTP server please use Python `3.8.*` as previous versions of Python do not support the WebAssembly MIME type.)

You may then use Ruffle as a polyfill for legacy Flash embeds, or use the Ruffle JavaScript API directly.

## Configure WebAssembly MIME Type

Your webserver must serve any `.wasm` files with `application/wasm`, and sadly not all do by default. If you encounter the error `Incorrect response MIME type. Expected 'application/wasm'` then this is your problem.

### Apache

Apache doesn't serve these files correctly by default, you will need to add this to your configuration and restart it:

```
AddType application/wasm .wasm
```

For more information please consult [the Apache documentation](https://httpd.apache.org/docs/2.4/mod/mod_mime.html#addtype).

### NGINX

NGINX doesn't serve these files correctly by default, you will need to add this to your configuration and restart it:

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
        "public_path": "path/to/ruffle/",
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
    window.addEventListener("DOMContentLoaded", (event) => {
        const ruffle = window.RufflePlayer.newest();
        const player = ruffle.create_player();
        const container = document.getElementById("container");
        container.appendChild(player);
        player.stream_swf_url("movie.swf");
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
    "public_path": "path/to/ruffle.js",
    // public_path is set automatically by ruffle on initialization to be wherever
    // ruffle.js is included from, but can be changed here if desired.
};
```

# Browser extension

The browser extension works in both Chrome and Firefox. Grab the [latest extension](https://github.com/ruffle-rs/ruffle/releases/), unzip it to a folder, and install it using the following steps:

## Chrome

 * Navigate to [`chrome://extensions/`](chrome://extensions/).
 * Turn on Developer mode in the top right corner.
 * Click Load unpacked.
 * Select the extension folder.

## Firefox

 * Navigate to [`about:debugging`](about:debugging).
 * Click on This Firefox.
 * Click Load Temporary Add-on...
 * Select `manifest.json` from your extension folder.

**Note: The generic extension does not work correctly with Firefox. To use the above steps with Firefox, you must change the filename extension of the Firefox extension from `.xpi` to `.zip` and expand it to a folder. Alternatively, you can install the Firefox extension by opening it with Firefox if you enable unsigned extensions on a developer edition of Firefox.**

## Safari

* Download and unzip the latest extension zip file
* Launch the terminal and navigate to the unzipped folder
* Run `xcrun safari-web-extension-converter .`
* After the conversion has completed, click run on Xcode
* In Safari Enable `Allow Unsigned Extensions` from the Develop Menu
* Enable the extension by checking the box in `Safari -> Preferences -> Extensions`

**Note: Converting the extension to be Safari compatible requires Xcode 12+ to be installed. For using the extension Safari 14+ is required**