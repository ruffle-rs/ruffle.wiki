Ruffle is built using the [Rust programming language](https://www.rust-lang.org/). The first step to building Ruffle:

 - [Install Rust](https://www.rust-lang.org/tools/install) for your platform.

## Building for desktop

Ruffle can be built for Linux, OSX, and Windows using the following commands:

 - `cd desktop`
 - `cargo run -- testing.swf`

## Building for web

Ruffle uses `npm` and `wasm-pack` to build for web.

 - Install [Node.js](https://nodejs.org)
 - Install [wasm-pack](https://rustwasm.github.io/wasm-pack/installer/)

Navigate to your cloned repository's main directory and build with these steps:

- `cd web/self-hosted`
- `npm install`
- `npm run build`
- Build files will be placed in the `dist` folder

### Building the web demo

 - Install [Node.js](https://nodejs.org)
 - Install [wasm-pack](https://rustwasm.github.io/wasm-pack/installer/)

The demo page is a quick way to test SWF content in Ruffle on the web. Navigate to your cloned repository's main directory and run it with these steps:

 - `cd web/demo`
 - `npm install`
 - `npm run serve -- --mode=production`
 - Navigate to the indicated page in your browser (usually http://localhost:8080)

### Building the modules without a web bundler

 - [Install Rust](https://www.rust-lang.org/tools/install) for your platform.
 - [Install wasm-pack](https://rustwasm.github.io/wasm-pack/installer/).

Navigate to your cloned repository's main directory and follow these steps:
 - `cd web`
 - `wasm-pack build --out-name=ruffle --target=web`
 - The package scripts are built in the `pkg` folder

### Building the Web Extension
 - Install [Node.js](https://nodejs.org)
 - Install [wasm-pack](https://rustwasm.github.io/wasm-pack/installer/)

Navigate to your cloned repository's main directory and follow these steps:
 - `cd web/extension`
 - `npm install`
 - `npm run build`
 - Build files will be placed in the `build` folder, which is an unpacked extension and can be loaded using the instructions in the extension section of the [Using Ruffle](https://github.com/ruffle-rs/ruffle/wiki/Using-Ruffle#browser-extension) wiki page.

## Tests

To run unit and regression tests:

`cargo test --all`