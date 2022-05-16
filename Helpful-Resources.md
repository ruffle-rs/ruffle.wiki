Here are miscellaneous links to resources that will be helpful for Ruffle developers:

 * [Adobe SWF File Format Specification](https://web.archive.org/web/20220205011833if_/https://www.adobe.com/content/dam/acom/en/devnet/pdf/swf-file-format-spec.pdf): The official SWF spec. Also lists all AVM1 opcodes. This is referred to as SWF19 in Ruffle code documentation.
 * [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler): The best Flash decompiler. Indispensable for investigating content and debugging emulator issues.
 * [AVM2 Overview](http://web.archive.org/web/20220110030016/https://www.adobe.com/content/dam/acom/en/devnet/pdf/avm2overview.pdf): High level overview and AVM2 opcode list (initial release of AVM2, so does not include later features).
 * [JPEXS AVM2 Instruction List](https://www.free-decompiler.com/flash/docs/as3_pcode_instructions.en.html): List of AVM2 instructions (including undocumented).
 * [AVM2 Instructions](https://web.archive.org/web/20160215185222if_/https://www.anotherbigidea.com/javaswf/avm2/AVM2Instructions.html): Another list of AVM2 instructions with descriptions.
 * [ActionScript 2.0 Language Reference](https://open-flash.github.io/mirrors/as2-language-reference/): Reference for all AVM1 (AS1/2) APIs.
 * [ActionScript 3.0 Language Reference](https://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/): Reference for all AVM2 (ActionScript 3) APIs.
 * [avmplus](https://github.com/adobe/avmplus), Adobe's open-sourced AVM2 virtual machine, MPL licensed. Sometimes known as Tamarin.
 * [Newgrounds.com](https://www.newgrounds.com/portal): Many historic SWF files.
 * [BlueMaxima's Flashpoint](https://bluemaxima.org/flashpoint/): The largest archive of SWF content available.
 * [wasm-bindgen documentation](https://rustwasm.github.io/wasm-bindgen/): Docs and examples for `wasm-bindgen`, the tool used for interop between Rust and WebAssembly.
* [Haxe support for PixelBender bytecode](https://github.com/HaxeFoundation/format/tree/master/format/pbj): The Haxe project's code for parsing Adobe PixelBender bytecode. 
* [Pixel Bender Tools for ActionScript](https://github.com/jamesward/pbjas): An ActionScript library for reading/writing Adobe PixelBender bytecode. This is based off of the same Haxe code, and contains unit tests that assemble and run a shader: https://jamesward.com/2009/04/29/announcing-pbjas-an-actionscript-3-pixel-bender-shader-library/
* [buraks.com](https://www.buraks.com/): An website has very old swf decompile tool.

Pages in this Wiki:

 * [SWF Specification Errata](https://github.com/ruffle-rs/ruffle/wiki/SWF-AVM-Specification-Errata): Errors in the official specs, so that I'm not constantly forgetting them
 * [Flash Player Oddities](https://github.com/ruffle-rs/ruffle/wiki/Flash-Player-Oddities): Behavior we don't quite understand
 * [SWF version chart](https://github.com/ruffle-rs/ruffle/wiki/SWF-version-chart): Map of SWF versions to Flash Player versions