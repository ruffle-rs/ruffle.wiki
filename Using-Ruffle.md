[Nightly builds](http://ruffle-rs.s3-website-us-west-1.amazonaws.com) of Ruffle are available for all platforms. You will also need an SWF file to run; try some [Homestar Runner](https://xnode.org/archive/homestar/) cartoons as a test!

# Desktop

Grab the [latest desktop player](http://ruffle-rs.s3-website-us-west-1.amazonaws.com/) for your desired platform. Then run it from the command line:

`ruffle test.swf`

# Web

To try out an SWF, navigate to the [web demo page](https://ruffle.rs/demo/), and load the SWF of your choice.

TODO: Add instructions on integrating Ruffle into a website.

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