Here are miscellaneous links to resources that will be helpful for Ruffle developers:

## Documentation

* [Adobe SWF File Format Specification](https://web.archive.org/web/20220205011833if_/https://www.adobe.com/content/dam/acom/en/devnet/pdf/swf-file-format-spec.pdf): The official SWF spec. Also lists all AVM1 opcodes. This is referred to as **SWF19** in Ruffle code documentation.
* [AVM2 Overview](https://web.archive.org/web/20220110030016if_/https://www.adobe.com/content/dam/acom/en/devnet/pdf/avm2overview.pdf): High level overview and AVM2 opcode list (initial release of AVM2, so does not include later features).
* [ActionScript 2.0 Language Reference](https://open-flash.github.io/mirrors/as2-language-reference/): Reference for all AVM1 (AS1/2) APIs.
* [ActionScript 3.0 Language Reference](https://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/): Reference for all AVM2 (ActionScript 3) APIs. [Mirror](https://docs.ruffle.rs/en_US/FlashPlatform/reference/actionscript/3/) on docs.ruffle.rs in case it goes down (again).
* [AMF0 Specification](https://web.archive.org/web/20220122035929if_/https://www.adobe.com/content/dam/acom/en/devnet/pdf/amf0-file-format-specification.pdf): Adobe's official documentation of Action Message Format used in AVM1's `SharedObject`.
* [AMF3 Specification](https://web.archive.org/web/20220122035930if_/https://www.adobe.com/content/dam/acom/en/devnet/pdf/amf-file-format-spec.pdf): Adobe's official documentation of Action Message Format used in AVM2's `flash.net.SharedObject`, `ByteArray.readObject` and `ByteArray.writeObject`.
* [FLV Specification](http://download.macromedia.com/f4v/video_file_format_spec_v10_1.pdf): Adobe's official documentation of the Flash Video file format.
* [Cross-domain policy file specification](https://web.archive.org/web/20200720090306/https://www.adobe.com/devnet/articles/crossdomain_policy_file_spec.html): Adobe's official documentation of the `crossdomain.xml` standard.
* [JPEXS AVM2 Instruction List](https://jindrapetrik.github.io/as3_pcode_instructions.en.html): List of AVM2 instructions (including undocumented).
* [AVM2 Instructions](https://web.archive.org/web/20160215185222if_/https://www.anotherbigidea.com/javaswf/avm2/AVM2Instructions.html): Another list of AVM2 instructions with descriptions.
* [`wasm-bindgen` documentation](https://rustwasm.github.io/wasm-bindgen/): Docs and examples for `wasm-bindgen`, the tool used for interop between Rust and WebAssembly.
* [Flash Player release notes](https://web.archive.org/web/*/https://helpx.adobe.com/flash-player/release-note/*): Official Adobe release notes for each Flash Player version
* [Flash Player and Adobe AIR feature list](https://web.archive.org/web/20210420120406/https://www.adobe.com/devnet/articles/flashplayer-air-feature-list.html): Lists new features introduced in Flash and AIR by SWF version
* [Pixel Bender developer center](https://web.archive.org/web/20190816105337/https://www.adobe.com/devnet/archive/pixelbender.html)
* [AIR SDK setup](https://helpx.adobe.com/animate/kb/get-started-with-latest-airsdk.html): Instructions for adding AIR SDK to Adobe animate.
* [Adobe Texture Format (ATF) spec](https://web.archive.org/web/20170725052219/https://www.adobe.com/devnet/archive/flashruntimes/articles/atf-file-format.html): Spec for the ATF format used with Stage3D
* [Using Adobe Flex 4.6](https://help.adobe.com/archive/en_US/flex/using/flex_4.6_help.pdf)
* [Gnash Wiki](https://web.archive.org/web/20151013182323/http://wiki.gnashdev.org/Main_Page): Information gathered by the GNU Gnash developers. Useful for understanding early SWFs; see in particular the [Timeline Control page](https://web.archive.org/web/20090212212743/http://wiki.gnashdev.org/TimelineControl).
* [Alexis' SWF Reference](https://www.doc.ic.ac.uk/lab/labman/swwf/SWFalexref.html): An old but very detailed reference document, last updated in 2005.

## Tools

* [Ruffle Regressions](https://ruffle-regressions.github.io/): A website for quickly testing old versions of Ruffle. Useful for figuring out when a new bug was introduced, or when an old bug was fixed.
* [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler): The best Flash decompiler. Indispensable for investigating content and debugging emulator issues.
* [Apache Flex](https://flex.apache.org/): SDK for building Flash-based applications. Includes many utilities, notably an AS3 compiler. Open-sourced at [GitHub](https://github.com/apache/flex-sdk).
* [Flash Player Debug Downloads](http://web.archive.org/web/20220401020702/https://www.adobe.com/support/flashplayer/debug_downloads.html): Standalone Flash Player projectors for Windows, MacOS, and Linux.
* [Flash Player Archive](https://web.archive.org/web/20200522093623/http://helpx.adobe.com/flash-player/kb/archived-flash-player-versions.html): A list of versions of Flash Player projectors, plugins, and SWCs.
* [MTASC](https://web.archive.org/web/20230315095249/http://tech.motion-twin.com/mtasc.html#download): ActionScript 2.0 compiler (original, last released 2009).
* [MTASC (maintained fork)](https://github.com/markhughes/mtasc): Builds and runs on modern Windows, macOS and Linux.
* [buraks.com](https://www.buraks.com/): A website with old utilities for SWF files.
* [Flasm](http://www.nowrap.de/flasm.html): An old AVM1 (dis)assembler.
* [Flare](http://www.nowrap.de/flare.html): An old AVM1 decompiler.
* [RABCDAsm](https://github.com/CyberShadow/RABCDAsm): AVM2 (dis)assembler.
* [pbasm](https://github.com/ruffle-rs/pbasm): Ruffle's Pixel Bender assembler
* [OpenFL SWF](https://github.com/openfl/swf): SWF parser written in Haxe.
* [Haxe support for Pixel Bender bytecode](https://github.com/HaxeFoundation/format/tree/master/format/pbj): The Haxe project's code for parsing Adobe Pixel Bender bytecode.
* [Pixel Bender Tools for ActionScript](https://github.com/jamesward/pbjas): An ActionScript library for reading/writing Adobe Pixel Bender bytecode. This is based off of the same Haxe code, and contains unit tests that assemble and run a shader: https://jamesward.com/2009/04/29/announcing-pbjas-an-actionscript-3-pixel-bender-shader-library/
* [ATF-Encoder](https://github.com/plepers/ATF-Encoder): An ActionScript library for encoding/decoding ATF textures
* [dds2atf](https://github.com/adobe/dds2atf): Adobe tool for creating ATF files from DDS textures
* [dpbj / apbj](https://web.archive.org/web/20100223210221/http://www.kaourantin.net/2008/09/pixel-bender-pbj-files.html): PixelBender assembler/disassembler

## Similar projects

* [AVMplus](https://github.com/adobe/avmplus), Adobe's open-sourced AVM2 virtual machine, MPL licensed. Sometimes known as Tamarin.
* [Lightspark](http://lightspark.github.io/) (started in 2008): Open-source, written in C++. Supports most of AS3, and has some support for AS1/2.
* [GNU Gnash](https://www.gnu.org/software/gnash/) (started in 2005): Open-source, written in C++. Focused on AS1/2, but has basic AS3 support.
* [Mozilla Shumway](https://github.com/mozilla/shumway) (started in 2012): Open-source, written in TypeScript.
* [AwayFL](https://awayfl.org/): Open-source, written in TypeScript. Focuses on early AS3 content.
* [swf2js](https://swf2js.com/en/) (started in 2013): Written in JavaScript. Has a paid version that supports more features. The open-source [Next2D](https://next2d.app/) animation library is based upon the paid version of swf2js.
* [swfdec](https://github.com/mltframework/swfdec) (open-source since 2002): Written in C. Supports only AS1/2.
* [WAFlash](https://vidkidz.github.io/): Closed-source. Supports both AS1/2 and AS3 well.
* [OpenFL](https://github.com/openfl/openfl/): An open-source implementation of most Flash APIs, written in Haxe.
* [DirPlayer](https://github.com/igorlira/dirplayer-rs): An open-source Adobe Director/Shockwave Player emulator, written in Rust.

## SWF resources

* [Newgrounds.com](https://www.newgrounds.com/portal): Many historic SWF files.
* [Flashpoint Archive](https://flashpointarchive.org/): The largest archive of SWF content available.

## Pages in this Wiki

* [SWF Specification Errata](https://github.com/ruffle-rs/ruffle/wiki/SWF-AVM-Specification-Errata): Errors in the official specs, so that I'm not constantly forgetting them
* [Flash Player Oddities](https://github.com/ruffle-rs/ruffle/wiki/Flash-Player-Oddities): Behavior we don't quite understand
* [SWF version chart](https://github.com/ruffle-rs/ruffle/wiki/SWF-version-chart): Map of SWF versions to Flash Player versions