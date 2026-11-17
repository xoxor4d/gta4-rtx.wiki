# General Info / Guides
- You **need** Grand Theft Auto IV: The Complete Edition (**1.2.0.59**) either from Steam or the R* launcher  
  (some reported that 1.2.0.4x works as well - but it's not actively supported)
- Other mods can / will cause issues so try a clean install (install the game in a path that is not inside `Program Files`)

<br>

If you create an Issue on GitHub or Discord:
- Please attach `logfile.txt` from the `rtx_comp` folder
- Please attach the log files from `rtx-remix/logs` to your message
- Provide as much info as you can (game version, launcher, your install steps, clean game install?, etc.)
- A screenshot of your game folder (where GTAIV.exe is located) + a screenshot of the `.trex` folder is helpful as well!

<br>

## Using RTX Remix
YouTube Tutorial Series: https://www.youtube.com/playlist?list=PL4w6jm6S2lzvgJ97T1_VbLGBR_l6zzOUm  
Written Documentation: https://docs.omniverse.nvidia.com/kit/docs/rtx_remix/latest/docs/gettingstarted/learning-toolkitsetup.html

***

<br>

## Windowed / Fullscreen

Fullscreen:  
- Open the `commandline.txt` in the main game folder and remove `-windowed`
- _[opt.]_ FusionFix: edit `GTAIV.EFLC.FusionFix.cfg` and set `Windowed = 0` + `BorderlessWindowed = 0`

Windowed Borderless (FusionFix only):  
- Open the `commandline.txt` in the main game folder and add `-windowed`
- FusionFix: edit `GTAIV.EFLC.FusionFix.cfg` and set `Windowed = 1` + `BorderlessWindowed = 1`

Windowed:
- Open the `commandline.txt` in the main game folder and add `-windowed`
- _[opt.]_ FusionFix: edit `GTAIV.EFLC.FusionFix.cfg` and set `Windowed = 1` + `BorderlessWindowed = 0`

<br>
<br>

## Suggestion: 60 FPS Target
I'd suggest limiting your framerate to 60FPS (without FG). Adjust your graphics, game quality and anti-culling settings  
so you hit this target in a multitude of scenarios. If you can not achieve a near steady 60FPS, try with a 50FPS cap instead.  
Only then use framegen to hit your monitors refresh rate.

<br>
<br>

## Game Graphic Settings

- Make sure that Texture Quality is set to `High`. Restart the game after you've changed this setting.
- Settings you are not supposed to change are forced. 

- **DON'T** go overboard with the sliders. Drawing lots of meshes still has some slight overhead.  
  - Suggested slider values: 50/55/45  
  - Sliders are currently limited to 60/65/60 - if you want to unlock them, go to the WIP tab - Settings:

<img width="956" height="140" alt="image" src="https://github.com/user-attachments/assets/bb64fbd4-b545-4334-a6e5-65ed041cbf96" />

<br>
<br>

# Performance / Quality Tipps

### **Using Quality Presets**  
  Open the Remix menu by pressing `Alt + X` and use `Graphics Settings Menu` at the top.  
  Switch to the `Graphics` tab and adjust the `Graphics Preset` dropdown to adjust various quality settings

<img width="1009" height="392" alt="image" src="https://github.com/user-attachments/assets/1077529f-a62c-4e47-a531-9800802606d9" />

***

<br>

_The next settings can be found in the Developer Settings Menu:_

<br>

### **Sky/Sun Haze** (Game Setup tab -> Parameter Tuning tab -> Sky -> Haze tab)  
The current version of the mod (1.7.1 as of writing) ships rather heavy haze settings that can drastically impact performance.  
Expand the Quality & scattering limits section and reduce the _**Resolution **_ to `164` (or even further to 128) and _**Depth Slices**_ down to `16` (more important).  

<img width="1828" alt="Screenshot 2026-10-31 220039" src="https://github.com/user-attachments/assets/84833d12-d6b9-451c-a821-067cf0fb99c0" />

<br>
<br>
<br>


### **Sparse Rendering** (Rendering tab)  
Can be used to adjust the sampling rate. Improves performance but decreases graphics quality.  

<img width="492" height="140" alt="Screenshot 2026-10-29 173319" src="https://github.com/user-attachments/assets/e09e64dc-1bcd-469c-8c7e-44053d029c4c"/>

<br>
<br>
<br>

### **SHARC** (Rendering tab - Lighting - Indirect Illumination)  
  Alternative to Nvidia's NRC (Neural Radiance Cache). Slightly improves performance while looking almost identical.  

<img width="497" height="390" alt="Screenshot 2026-10-29 173336" src="https://github.com/user-attachments/assets/7cfc578c-7847-406a-be3a-0beed3acf41d"/>

***

<br>

_The next settings can be found in F4 menu of the Compatibility Mod:_

### **Water Quality** (WIP tab)  
  Water quality can be quickly adjusted via presets. Settings are automatically saved to `comp_settings.toml`  

<img width="960" height="254" alt="image" src="https://github.com/user-attachments/assets/ac981642-1624-4fcb-95fb-ce0393a2cb38" />

<br>
<br>
<br>

### **Global Wetness Quality**  (WIP tab)  
  Adjust Wetness Quality via Presets. Settings are automatically saved to `comp_settings.toml`

<img width="959" height="203" alt="image" src="https://github.com/user-attachments/assets/8ebf5413-40f3-4d67-bca1-acb2f472ba0b" />

<br>
<br>
<br>

### **Anti Culling** (WIP tab or Rendering tab - Culling Settings)  
  Reducing anti culling distances can also improve performance a lot.  
  Decreasing them too much can result in shadows popping in and out of existence.

<img width="673" height="698" alt="image" src="https://github.com/user-attachments/assets/d0578277-5e4f-4e0f-adac-9e787be554ff" />

<br>
<br>
  
  If you experience shadow pop-in and have some performance headroom, you can try enabling this setting in the WIP tab:
  
<img width="500" height="461" alt="image" src="https://github.com/user-attachments/assets/3d8696d5-429c-46af-ac63-a9a05734d8b7" />

<br>
<br>
<br>

# Post Processing

## Timecyle Post Processing
The mod slightly adjusts some post processing values based on the game's current timecycle.  
You can enable/disable or adjust the strength within the F4 menu under __Timecycle Related Settings - Post (tab)__:

<img width="716" height="877" alt="image" src="https://github.com/user-attachments/assets/7b1a4b92-806e-4c1b-badc-c1539d93ba93" />

<br>
<br>

## Remix Post Processing and HDR

### Auto Exposure and other post processing effects 
Can be found within the Remix Developer Menu (Alt+X) inside the Rendering tab - Post-Processing:

<img width="489" height="942" alt="Screenshot 2026-10-29 173407" src="https://github.com/user-attachments/assets/c767739d-4581-4800-b37d-fc0ab32ecea0" />

<br>
<br>

### Tonemapping / HDR 
`PsychoV17_Beta` (default) and `Alt (HDR10)` can be used if you want to experience the game in HDR:

<img width="489" height="920" alt="Screenshot 2026-10-29 173433" src="https://github.com/user-attachments/assets/8ebe1f03-6664-46cd-8423-76eb050c3805" />

<br>
<br>

### DLSS5 / Neural Rendering
Neural Rendering can be enabled within the Remix Developer (Advanced) Menu (Alt+X)  
inside the Rendering tab under DLSS 3D-Guided Neural Generation:

<img width="493" height="971" alt="Screenshot 2026-10-29 173306" src="https://github.com/user-attachments/assets/7fadb55d-18d4-4eed-9ae1-ef591661ea37" />

<br>
<br>

Or inside the User menu:  
<img width="634" height="723" alt="image" src="https://github.com/user-attachments/assets/51b9582f-46b1-444e-9ac2-b0cc9afa78ef" />

<br>

> [!TIP]
> If you prefer the first generation DLSS5 Model, use `Network Preset 1`

<br>
<br>

# Weather / Sky Tweaking
The mod ships a custom Remix Runtime that is based on (the great work) from [RemixPlus](https://github.com/RemixProjGroup/dxvk-remix).  
RemixPlus ships a physically based atmospheric system with volumetric clouds and a weather system that this mod makes heavy use of.  

Weather presets are stored in `.conf` files in `GTA4\rtx_comp\weather_presets\`.  
No worries, these can be adjusted and exported from the game. To tweak a specific weather:

1. Open the F4 menu and go to: `Dev tab - Debug Section - Timecycle related ...`

2. Choose the weather you want to tweak and hit the corresponding button

3. Make sure to also hit `Apply` next to the `absolute blend` slider to set the weather blender to 100% (think of it as a keyframe system)

<img width="926" height="342" alt="image" src="https://github.com/user-attachments/assets/b1ef2a8b-357f-40c3-a6e6-54347d33022b" />

<br>
<br>

4. Close the F4 menu and open the Alt+X remix menu.  
  Go to: `Game Setup (tab) - Step 2 (tab) - Sky - Weather (tab)` and use the `Open Preset Editor` button:

<img width="478" height="812" alt="image" src="https://github.com/user-attachments/assets/1b00f048-14cb-4d23-832a-1641e6613fea" />

<br>
<br>

5. Use the `Use Active` button to choose the currently active weather preset and tweak settings to your heart content.  
To export your settings, use the `Copy as user.conf lines` button and paste everything into the  
corresponding weather-preset `.conf` mentioned at the start of this section.

<img width="594" height="288" alt="image" src="https://github.com/user-attachments/assets/9f8153bc-6af4-4106-9a0e-28c603168c3c" />

<br>
<br>
<br> 

# Troubleshooting 

### Stuttering

- You can try enabling the `Unpin Main Thread from Processor 0` setting in the F4 menu under _Other_:
<img width="804" height="369" alt="image" src="https://github.com/user-attachments/assets/a5cd562e-1d2a-4911-8df2-ec73060eddd7" />

- Launching the game with the included `_LaunchWithProcessorAffinity_2Cores_GTA4.bat` or `_LaunchWithProcessorAffinity_4Cores_GTA4.bat` can help.   
Both files set the CPU affinity in a way that GTAIV and Remix do not share cores. 

<br>

----------------

### Input Lag
- `.trex/bridge.conf` - adjusting `presentSemaphoreMaxFrames = 2` to `1` can help

<br>

----------------

### Instability
There are multiple things I suggest you try one after another:  
- `.trex/bridge.conf` - set `sendAllServerResponses` and `sendCreateFunctionServerResponses` to `True`

- `commandline.txt` in your game folder (next to GTAIV.exe) - add the `-noprecache` launch argument

<br>

----------------

### RTX Remix Error: Exception on CS thread: DxvkMemoryAllocator
See below.

### Game does not Launch / Crash / Visual C++ Runtime Error
- If your game fails to initiate, it might be because the game is choosing a weird resolution.
  - Open `comp_settings.toml`
  - Find `manual_game_resolution_enabled = false` and change it to `true`
  - Find `manual_game_resolution = [ 1920.00, 1080.00 ]` and change it to your desired resolution

- Clipping software is known to cause issues with Remix, so make sure  
  that you disable any clipping software like medal or equivalent that run in the background.  

- R* Launcher? Assigning full permissions for the folder can help:
<img width="589" height="797" alt="image" src="https://github.com/user-attachments/assets/14fbbcc8-611d-4481-8946-b41a0863a230" />

<br>

----------------

### Black Screen / Not Rendering
This might be caused by other mods you have installed that use a `d3d9.dll` or similar.  
Make sure that you use the `d3d9.dll` that comes with the Compatibility Mod!

<br>

----------------

### Blue tint when using FrameGen
Disable DSR (dynamic super resolution) in your nvidia settings

<br>

----------------

### DirectX Startup Error
Install the June 2010 DX9 Runtime: https://www.microsoft.com/en-us/download/details.aspx?id=8109

<br>

----------------

### D3D Errors - Failed to create texture or similar
Remove any custom launch parameters from GTAIV (check launch arguments in steam)

<br>

----------------

### Invalid Resource detected

1) Remove all FusionFix files manually
2) Reinstall the Compatibility Mod together and make sure to install the FusionFix version the installer suggests

<img width="541" height="232" alt="image" src="https://github.com/user-attachments/assets/8a3d3ebf-c517-4d88-98d2-029f5b5b7eef" />

<br>
<br>
<br>


# Known Issues

### Artifacts on Tires
Low DLSS presets can result in artifacts especially on vehicle tires. Using Framegen amplifies them even more.  
Using DLSS balanced and achieving a higher base framerate (before FG) can help.

<br>

----------------

### Vehicle Glass / Paint looks weird
If you are using custom vehicle mods that do not use the original game textures,  
you'll be missing the required remix overrides that make glass actually translucent and the paint reflective.  
You'll need to take a scene capture and do that yourself via the Toolkit.  