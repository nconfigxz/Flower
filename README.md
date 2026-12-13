# Flow

**Quiet world, steady frames.**

Flow is a resource pack for Minecraft Bedrock Edition. It is built to help the game do less work every frame, so older phones, laptops, and consoles can hold a steadier frame rate in busy scenes.

You can see the project website here: https://flowersxz.vercel.app

## What Flow does

Flow does not try to hide pixels. It removes work that the game does not really need.

- It turns down or turns off many particle emitters, including rain, campfire smoke, and portal effects.
- It freezes or simplifies animated textures for water, lava, fire, nether portals, sea lanterns, prismarine, bubble columns, seagrass, and kelp.
- It uses simpler fog for the overworld, caves, water, and the nether, and leaves out volumetric fog.
- It silences constant background loops such as rain, cave ambience, underwater ambience, and nether ambience. Normal gameplay sounds stay in place.
- It lightens the interface by removing the vignette and the pumpkin overlay, and by using smaller menu and HUD textures.
- It ships smaller textures and atlases for common blocks, the sky, paintings, and interface elements, and it includes renderer settings for cheaper paths where Bedrock supports them.

The site lists more than 60 shipped changes across seven categories. Every change on the site names the pack file or setting that makes it work.

## What Flow does not do

Flow is a resource pack only. There is no behavior pack, no scripts, and no gameplay change. Your worlds, Realms, and servers work the same way as before.

A resource pack also has limits. Flow cannot change render distance, simulation distance, frame rate caps, or server performance. Those settings live in the game and on the server. Flow only reduces the client side work that pack data can control.

Results depend on your device and the scene. Heavy areas with rain, smoke, fire, or many entities may improve more than a quiet field. Flow focuses on real reductions rather than invented promises.

## Compatibility

- Edition: Minecraft Bedrock Edition
- Minimum version listed on the site: 1.21.0 and newer
- Platforms: Windows, Xbox, PlayStation, Nintendo Switch, Android, and iOS
- Pack type: Resource pack only
- Behavior pack: Not required
- Scripts: None

## Releases

| Version | Channel | Date | File |
| --- | --- | --- | --- |
| 1.2 | Stable | 2026-09-18 | flow-v1.2.mcpack |
| 1.1 | Beta | 2026-08-21 | flow-v1.1.mcpack |

Downloads open the linked file host in a new tab. This website does not host or transfer the files itself.

## How to use Flow

1. Open the Downloads page on the website and choose a release.
2. Download the `.mcpack` file from the linked host.
3. Open the file so Minecraft Bedrock imports the pack.
4. Enable Flow in your world or global resource pack settings.
5. Restart the game if Minecraft asks you to do so.

## About this repository

This repository holds the Flow website. The whole site lives in a single `index.html` file, with its style and script inline. It has one page view with sections for Home, Features, Optimization, Downloads, Changelog, About, and Settings.

The site explains how each optimization works, including a frame walk through loading, world setup, particles and animation, and HUD drawing. It also includes a version check so you can compare your game version with the pack requirements before you download.

## Credits

The website interface font is Monocraft by Idrees Hassan, used under the SIL Open Font Licence 1.1, as noted on the site. Please check the licence file included with any pack download for the pack terms that apply to you.

---

Flow is not affiliated with Mojang or Microsoft. Minecraft is a trademark of Mojang Synergies AB.
