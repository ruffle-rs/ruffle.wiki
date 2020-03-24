[Nightly builds](http://ruffle-rs.s3-website-us-west-1.amazonaws.com) of Ruffle are available for all platforms.

You will also need an SWF file to run; try some [Ruffle approved test SWFs](https://github.com/ruffle-rs/ruffle/wiki/Test-SWFs).

# Desktop

Grab the [latest desktop player](http://ruffle-rs.s3-website-us-west-1.amazonaws.com/) for your desired platform. Extract the files to a directory of your choice, then navigate to that directory and run the ruffle executable from the command line:

`ruffle test.swf`

# Web

To test an SWF in the web client, you can visit the [web demo page](https://ruffle.rs/demo/), and load the SWF of your choice.

For integrating Ruffle onto your own website:
 * Download the latest [Ruffle nightly build for web](http://ruffle-rs.s3-website-us-west-1.amazonaws.com/web/)
 * Extract it into a directory on your web server
   * (**Note:** If you are using Python to spin up an HTTP server please use Python `3.8.*` as previous versions of Python do not support the WebAssembly MIME type.)

You may then use Ruffle as a polyfill for legacy Flash embeds, or use the Ruffle JavaScript API directly.

## Polyfill

When using Ruffle as a polyfill, it will dynamically replace any old-style Flash embeds on the site with Ruffle players. This is ideal for someone looking to preserve a legacy website with a minimum amount of work. To enable polyfill mode, paste the following script onto your website before the closing `</body>` tag:

```html
  <script>
    window.RufflePlayer = window.RufflePlayer || {};
    // Update the paths below to the directory containing the Ruffle files on your web server.
    window.RufflePlayer.config = {
      "public_path": "path/to/ruffle/"
    };
  </script>
  <script src="path/to/ruffle/ruffle.js"></script>
```


Static Flash embeds on the page should now be replaced with Ruffle. If you'd like to also replace dynamically created embeds (such as those created by SWFObject), you can set the `polyfills` config option:

```javascript
    window.RufflePlayer.config = {
      "public_path": "path/to/ruffle/",
      "polyfills": ["static-content", "plugin-detect", "dynamic-content"]
    };
```

## JavaScript API

The Ruffle JavaScript API can be used to create Ruffle instances directly. This is ideal for sites that already create Flash embeds dynamically and would like more control over Ruffle.

Here is an example of using the Ruffle JavaScript API to play back an SWF file called `movie.swf` located in our web server's root directory. Paste the following script onto your website before the closing `</body>` tag:
```html
  <script>
    window.RufflePlayer = window.RufflePlayer || {};
    // public_path should point to the directory containing the Ruffle files on your web server.
    window.RufflePlayer.config = {
      "public_path": "path/to/ruffle/",
    };
    window.addEventListener('DOMContentLoaded', (event) => {
      let ruffle = window.RufflePlayer.newest();
      let player = ruffle.create_player();
      let container = document.getElementById('container');
      container.appendChild(player);
      player.stream_swf_url("movie.swf");
    });
  </script>
  <script src="path/to/ruffle/ruffle.js"></script>
```

`RufflePlayer` is a DOM object that can be attached and resized as desired.

# Browser extension

The browser extension works in both Chrome and Firefox. Grab the [latest extension](http://ruffle-rs.s3-website-us-west-1.amazonaws.com/extension/), unzip it to a folder, and install it using the following steps:

## Chrome

 * Navigate to [chrome://extensions/](chrome://extensions/)
 * Turn on Developer mode in the top right corner.
 * Click Load unpacked.
 * Select the extension folder.

## Firefox
 * Navigate to [about:debugging](about:debugging)
 * Click on This Firefox.
 * Click Load Temporary Add-on...
 * Select `manifest.json` from your extension folder.