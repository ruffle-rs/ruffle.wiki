Here are miscellaneous links to resources that will be helpful for Ruffle developers:

 * [Adobe SWF File Format Specification](https://web.archive.org/web/20220205011833if_/https://www.adobe.com/content/dam/acom/en/devnet/pdf/swf-file-format-spec.pdf): The official SWF spec. Also lists all AVM1 opcodes. This is referred to as SWF19 in Ruffle code documentation.
 * [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler): The best Flash decompiler. Indispensable for investigating content and debugging emulator issues.
 * [AVM2 Overview](https://web.archive.org/web/20220110030016/https://www.adobe.com/content/dam/acom/en/devnet/pdf/avm2overview.pdf): High level overview and AVM2 opcode list (initial release of AVM2, so does not include later features).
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
* MochiAPI: AS3 Related, Has infamous ad preloader back in 2009~2013.
[Assets File](https://web.archive.org/web/20130823000234/http://www.mochimedia.com/dl/mochi-assets.zip)
[Preloader Fla](https://web.archive.org/web/20110102015057/http://www.mochimedia.com/dl/mochiadobe_preloader.zip)
[v3.7](https://web.archive.org/web/20100117060528/https://www.mochimedia.com/dl/MochiAPI_v3_7.zip)
[v3.8](https://web.archive.org/web/20140404124000/http://www.mochimedia.com/dl/MochiAPI_v3_8.zip)
[v3.9.2](https://web.archive.org/web/20110504011524/http://www.mochimedia.com/dl/MochiAPI_v3_9_2.zip)
[v3.9.4](https://web.archive.org/web/20121105163558/https://www.mochimedia.com/dl/MochiAPI_v3_9_4.zip)
[v3.9.5](https://web.archive.org/web/20130207085422/http://www.mochimedia.com/dl/MochiAPI_v3_9_5.zip?MMREF=support)
[v3.11](https://web.archive.org/web/20110101102916/https://www.mochimedia.com/dl/MochiAPI_v3_11.zip)
[v4.0](https://web.archive.org/web/20130512092033/http://www.mochimedia.com/dl/MochiAPI_v4_0.zip?MMREF=support)
[v4.1.0](https://web.archive.org/web/20140214064415/https://www.mochimedia.com/dl/MochiAPI_v4_1_0.zip)
[v4.1.1](https://web.archive.org/web/20140209140638/https://www.mochimedia.com/dl/MochiAPI_v4_1_1.zip?MMREF=support?MMREF=%20CPA_blogpost)
[v4.1.2](https://web.archive.org/web/20130822055529/http://www.mochimedia.com/dl/MochiAPI_v4_1_2.zip?MMREF=support)
* [Flixel Community](https://github.com/FlixelCommunity/flixel): AS3 Related, The Fork version of [Adam Atomic's Flixel](https://github.com/AdamAtomic/flixel).
* [AS3 Game Gears](http://www.as3gamegears.com/tag/mit/): AS3 Related.
* [Pouet](https://www.pouet.net/prodlist.php?platform%5B%5D=Flash): Flash Demoscene etc.
* [Away3d](https://github.com/away3d/): AS3 Related, 3D Engine.
* [as3-test](https://github.com/huwdp/as3-tests): AS3 Related, All AS3 Stuff testing.
* [FlashKit](https://board.flashkit.com/board/)
* [openfl-samples-as3](https://github.com/openfl/openfl-samples-as3)
* [openfl SWF sample](https://github.com/openfl/swf)
* [Flex SDK](https://flex.apache.org/installer.html): AS3 Related.
* [Harman AIR](https://airsdk.harman.com/): AS3 Related with more classes.
* [Flod](https://github.com/photonstorm/Flod): AS3 Related, Used for replay modules music.
* [Flare3d](http://flare3d.com/): AS3 Related, 3D Engine.
* [Papervision3D](https://code.google.com/archive/p/papervision3d/): 3D Engine, Include AS2 And AS3.
* [as3-utils](https://github.com/as3/as3-utils): reusable as3 package

Pages in this Wiki:

 * [SWF Specification Errata](https://github.com/ruffle-rs/ruffle/wiki/SWF-AVM-Specification-Errata): Errors in the official specs, so that I'm not constantly forgetting them
 * [Flash Player Oddities](https://github.com/ruffle-rs/ruffle/wiki/Flash-Player-Oddities): Behavior we don't quite understand
 * [SWF version chart](https://github.com/ruffle-rs/ruffle/wiki/SWF-version-chart): Map of SWF versions to Flash Player versions