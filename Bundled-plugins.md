## Bundled plugins

We ship some basic essetial plugins with rpbuild itself. 

Currently these plugins are bundled by default.

* [rpbuild-packmcmeta-plugin](https://github.com/dobrakmato/rpbuild/wiki/Bundled-plugins#rpbuild-packmcmeta-plugin)
* [rpbuild-jsonminify-plugin](https://github.com/dobrakmato/rpbuild/wiki/Bundled-plugins#rpbuild-jsonminify-plugin)
* [rpbuild-downscale-plugin](https://github.com/dobrakmato/rpbuild/wiki/Bundled-plugins#rpbuild-downscale-plugin)

### rpbuild-packmcmeta-plugin

**Name / ID**: rpbuild-packmcmeta-plugin

This plugins generates the standard resource pack descriptor required by Minecraft client (pack.mcmeta).

Default description is in format of: `projectName - cureent date & time`. You can override this description by providing override description in configuration.

**Configuration:**

`description` - String, fixed description for pack.mcmeta

### rpbuild-jsonminify-plugin

**Name / ID**: rpbuild-packmcmeta-plugin

This plugins mimnifies json files by removing whitespace.

**Configuration:**

*no configuration supported*

### rpbuild-downscale-plugin

**Name / ID**: rpbuild-downscale-plugin

This plugins provides basic support for downscaling your textures. By default, it ensures that all textures are smaller then 256 pixels or equal. By creating multiple build configurations, you can easily create different version of your resource pack (x32, x64, x128, x256, x512...)

**Configuration:**

`maxResolution` - Integer, maximum resolution of textures

`interpolation` - String, type of interpolation used to downscale textures. Can be nearest, bilinear or bicubic.