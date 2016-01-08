There are several reasons, why your resource pack may not be sent by server.

## Resource Pack file is too big

Minecraft has limitation of 50 MB for server resource packs. You can do nothing about this, it is client side hardcoded limitation. 

There are some open issues in bug tracker:

https://bugs.mojang.com/browse/MC-74071

https://bugs.mojang.com/browse/MC-73452

Rpbuild provides you with warning, if your resource pack is too big to be sent by server automatically. 

You can try to lower resolution of textures with `rpbuild-downscale-plugin` and optmize them with `rbuild-optipng-plugin` or/and `rpbuild-pngquant-plugin`.

