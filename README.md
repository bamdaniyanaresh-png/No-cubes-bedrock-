# No-cubes-bedrock-

Smooth, rounded terrain for Minecraft Bedrock Edition on Android.

NoCubesLite is a native terrain-smoothing mod for Minecraft Bedrock, designed for "LeviLauncher" (https://github.com/LiteLDev/LeviLauncher-Android).

Inspired by the original "NoCubes" (https://github.com/Cadiboo/NoCubes) Java Edition mod by Cadiboo, NoCubesLite brings a similar NoCubes-style terrain appearance to Minecraft Bedrock through a fresh C++ implementation. It is not a direct port and does not use code from the original project.

Features

- Smooth Terrain: Transforms naturally generated block-shaped terrain into smooth, rounded surfaces.
- Natural Landscapes: Smooths hills, mountains, cliffs, caves and shorelines.
- Multiple Block Categories: Supports natural materials including grass, dirt, stone, ores, sand, sandstone, netherrack and more.
- Preserved Structures: Artificial blocks such as planks, bricks and glass retain their original cube shape.
- Original Textures: Preserves Minecraft's existing block textures, lighting and ambient occlusion.
- Adjustable Settings: Control which terrain materials are smoothed and adjust smoothing strength.

## Screenshots

![mod Preview](docs/showcase/Screenshot_20261216_205558.jpg)
![screenshot](docs/showcase/Screenshot_20261216_205615.jpg)
![screenshot](docs/showcase/Screenshot_20261217_100623.jpg)
![screenshot](docs/showcase/Screenshot_20261217_100810.jpg)
![screenshot](docs/showcase/Screenshot_20261217_100944.jpg)
![screenshot](docs/showcase/Screenshot_20261217_194718.jpg)


## How It Works

NoCubesLite uses a custom terrain-smoothing technique based on Surface Nets principles.

Instead of completely replacing Minecraft's terrain generation, the mod modifies the vertices of the game's existing chunk mesh to create smoother terrain surfaces.

The smoothing calculations consider the surrounding blocks, helping neighbouring surfaces and chunks connect consistently without visible gaps.

Corners touching blocks that should retain their original shape are kept in place, allowing natural terrain to meet buildings and structures cleanly.

## Mod Settings

NoCubesLite provides configurable smoothing options through the LeviLauncher mod menu.

Setting| Description
Smooth Stone| Smooths stone, andesite, diorite, granite, deepslate, tuff, calcite and ores.
Smooth Soil| Smooths grass, dirt, podzol, mycelium, mud, clay, gravel and snow.
Smooth Sand| Smooths sand, sandstone and terracotta.
Smooth Nether| Smooths netherrack, soul sand, soul soil, end stone, nylium, basalt and blackstone.
Strength| Controls the smoothing intensity.

Changing settings rebuilds loaded chunks to apply the updated terrain appearance.

Limitations

- Terrain smoothing is visual only.
- Original Minecraft block collision remains unchanged.
- Players may sink slightly into slopes or appear to float above smoothed surfaces.
- Artificial structures and non-supported decorative blocks retain their original shapes.

Future Possibilities

Potential improvements for future versions include:

- Additional terrain-smoothing algorithms.
- Custom block selection.
- Smoothing support for leaves and ice.
- Improved terrain detail and level-of-detail options.

Credits

- NoCubesLite: Original C++ implementation.
- NoCubes by Cadiboo: Inspiration for the NoCubes-style terrain concept. No original NoCubes code is used.
- BedrockTools by RadiantByte / MrPokeG: Runtime and SDK foundation.

License

NoCubesLite is licensed under the MIT License.

The runtime and SDK are derived from "BedrockTools" (https://github.com/QYCottage/BedrockTools), which is also licensed under MIT.

The original "NoCubes" (https://github.com/Cadiboo/NoCubes) project is licensed under LGPL-3.0.

NoCubesLite is an independent implementation and is not affiliated with Mojang, Microsoft or the original NoCubes project.
