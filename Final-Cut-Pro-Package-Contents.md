This document is a random collection of notes, thoughts and comments as we start to experiment and play with the "insides" of Final Cut Pro.

***

## Frameworks

### Bloodhound

I'm not exactly sure what this is but I'm ASSUMING it has something to do with the more complex side of Apple Motion (possibly rendering?) - due to the following string found in the executable:

`PROGRAM:Bloodhound  PROJECT:Motion-29551.8.52`

I don't think this is much help to FCPX Hacks.

### CoreMedia

[Represent time-based audio-visual assets with essential data types.](https://developer.apple.com/reference/coremedia)

### CoreMediaIO

[The CoreMediaIO Device Abstraction Layer (DAL) is analogous to CoreAudio’s Hardware Abstraction Layer (HAL). Just as the HAL deals with audio streams from audio hardware, the DAL handles video (and muxed) streams from video devices. This SDK will demonstrate how to create a user-level DAL plugIn, a user-level “assistant” server process that allows the device to vend its video data to several processes at once, and a kernel extension (KEXT) for manipulating the device’s hardware.](https://developer.apple.com/library/content/samplecode/CoreMediaIO/Introduction/Intro.html#//apple_ref/doc/uid/DTS40012293-Intro-DontLinkElementID_2)

### Flexo

This seems to be one of the most important frameworks for iMovie & Final Cut Pro.

It contains: 

* All the default `.audio.effectBundle` and `.effectBundle` files.
* The FCPX Document Type Definition's (version 1.0 to 1.6)
* Compressor settings for FCPX Bundles, Library XMLs and Project XMLs
* 72 Fonts used internally by Final Cut Pro & iMovie
* 3D Luts (`VLog_to_V709_forV35_ver100.3dlut` & `VLog_to_V2020_forV35_20160707.3dlut`)
* Files for `Trailers`, `Themes`, `Titles` and `Maps`
* Metadata Definitions (`DPPEditorialServices`, `DPPMedia` & `MXFMetadata`)
* Color Presets (in the `.cboard` format)
* [Nib files](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/LoadingResources/CocoaNibs/CocoaNibs.html) for a huge range of different Final Cut Pro & iMovie Windows & Modules. 
* `FFLocalizable.strings` which contains a huge range of different UI strings for both iMovie and Final Cut Pro
* `ProMSRendererTool` seems to be both a video and audio rendering engine based on the `ProMSRendererLocalizable.strings` file.

It also contains the following Frameworks:

#### DeepSkyLite

This framework seems to be the database engine for Final Cut Pro?

#### FaceCoreEmbedded

FaceCore is Apple's Face Recognition framework, which was [acquired from Polar Rose](http://www.darkreading.com/risk-management/apple-to-acquire-polar-rose-face-recognition-firm/d/d-id/1092644?).

### FxPlug

TBC

### Helium

TBC

### Lithium

TBC

### LunaKit

TBC

### MediaToolbox

TBC

### MIO

TBC

### Ozone

TBC

### PluginManager

TBC

### ProAppsFxSupport

TBC

### ProChannel

TBC

### ProCore

TBC

### ProCurveEditor

TBC

### ProGL

TBC

### ProGraphics

TBC

### ProInspector

TBC

### ProKit

TBC

### ProMedia

TBC

### ProOSC

TBC

### ProShapes

TBC

### RetimingMath

TBC

### Stalgo

TBC

### StudioSharedResources

TBC

### TextFramework

TBC

### TLKEventDispatcher

TBC

### TLKit

TBC

### VideoToolbox

TBC