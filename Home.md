### Troubleshooting / Guides / Known Issues

* **[General Info](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#general-info--guides)**
  * [Using RTX Remix](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#using-rtx-remix)
  * [Windowed / Fullscreen](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#windowed--fullscreen)
  * [Game Graphic Settings](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#game-graphic-settings)
  * [Adjusting Pathtracing Quality / Performance Tweaks](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#adjusting-pathtracing-qualityperformance)

<br>

* **[Troubleshooting](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#troubleshooting)**
  * [Stuttering](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#stuttering)
  * [Broken Normals - Blocky Shadows / Broken Reflections](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#broken-normals---blocky-shadows--broken-reflections)
  * [Wrong Resolution / Hud Scaling incorrect](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#wrong-resolution--hud-scaling-incorrect)
  * [Black Screen / Not Rendering](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#black-screen--not-rendering)
  * [Blue Tint FrameGen](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#blue-tint-when-using-framegen  )
  * [DirectX Startup Error](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#directx-startup-error)
  * [D3D Errors - Failed to create texture or similar](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#d3d-errors---failed-to-create-texture-or-similar)
  * [Visual C++ Runtime Error](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#visual-c-runtime-error)
  * [Clipping Software Crash](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#crash-because-of-clipping-software-running-in-the-background)
  * [RTX Remix Error: Exception on CS-Thread DxvkMemoryAllocator](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#rtx-remix-error-exception-on-cs-thread-dxvkmemoryallocator)
  * [Invalid Resource Detected](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#invalid-resource-detected)
  * [Phone Crash](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides/_edit#phone-crash)

<br>

* **[Known Issues](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#known-issues)**
  * [Artifacts on Tires](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#artifacts-on-tires)
  * [Vehicle Glass](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#vehicle-glass)

<br>

-----



### Tweakable Settings
The Compatibility Mod has a lot of tweakable settings. Most can accessed directly via the F4 in-game menu.  
Make sure to use the Save button to make your changes persistent, if you want that. 

Settings are stored in `rtx_comp/comp_settings.toml`. This file is automatically created after the start of the game - if it does not exist.  
A few settings are only accessible via this file, as they are needed on game initialization (eg. `manual_game_resolution_enabled`)

<br>

> [!NOTE]
> Settings will be reset when you install/use a new version of the CompMod for the first time.


<br>

-----

### Map Settings
* **[Map Markers](https://github.com/xoxor4d/gta4-rtx/wiki/Map-Settings#map-marker-spawning)**
* **[Ignore Game Lights](https://github.com/xoxor4d/gta4-rtx/wiki/Map-Settings#ignore-game-lights)**
* **[Allow Game Lights](https://github.com/xoxor4d/gta4-rtx/wiki/Map-Settings#allow-game-lights)**
* **[Light Overrides](https://github.com/xoxor4d/gta4-rtx/wiki/Map-Settings#light-overrides)**
* **[Anti Culling Tweaks](https://github.com/xoxor4d/gta4-rtx/wiki/Map-Settings#anti-culling-tweaks)**


<br>

-----

### Remix Runtime Changes and differences in Usage
Current branch: https://github.com/xoxor4d/dxvk-remix/tree/game/gta4_rebase6

Some fixes and features currently require remix runtime changes.
- The streaming system of the game is reusing existing "texture slots" but remix expects a texture to always stay the same after creation. Thus, the wrong textures can start to appear on the wrong objects and assigning textures to categories becomes useless (eg. a UI texture can become a world surface  texture). This was fixed by constantly recalculating the texture hashes.

- Ability to make per drawcall changes by using unused Renderstates to send additional information to remix, which the runtime side then handles.  
  Such as: setting of texture category, hash forcing, setting emissive scale, setting roughness scale etc.

- A texture category to disable backface culling per texture to fix black spots on certain objects

- Option to capture lights created by the Remix Api so that they appear in the toolkit

- Support for UV animations (billboards)

- Global, dynamic wetness with puddles and rain splashes / rain droplets

- Usage of world positions as UVs instead of surface UVs to allow normalmaps on water surfaces (water has 0 0 UVs because the game normally uses world positions) 


<br>

**Texture Categories:**
- IgnoreLights:  
  some emissive surfaces get automatically tagged as WorldUI by the CompMod.  
  If you want to use a proper emissive mask but still let the game scale the emissive strength, assign an emissive mask and assign the IgnoreLights category.

- Terrain:  
  Disable vertex color but keeps alpha for blending

- Beam:  
  Allow vertex color and alpha

- WorldSpaceUiBackground:  
  No longer offsets surface along a fixed axis. Now offsets "along the surface normal" (using AABB dims check)

- Disable Backface Culling (NEW):  
  Disables remix' triangle backface culling which can lead to black spots on certain objects


