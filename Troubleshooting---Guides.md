# General Info / Guides
- You **need** Grand Theft Auto IV: The Complete Edition (**1.2.0.59**) either from Steam or the R* launcher (some reported that 1.2.0.4x works as well - but it's not actively supported)
- Other mods can / will cause issues so try a clean install (install the game in a path that is not inside `Program Files`)
- If you are using the R* version, enabling write protection on the entire game folder can help (see https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#rtx-remix-error-exception-on-cs-thread-dxvkmemoryallocator)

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

## Game Graphic Settings

- Make sure that Texture Quality is set to `High`. Restart the game after you've changed this setting.
- Settings you are not supposed to change are forced. 

- **DON'T** go overboard with the sliders. Drawing lots of meshes still has some slight overhead.  
  - Suggested slider values: 50/55/45  
  - Sliders are currently limited to 60/65/60 - if you want to unlock them, go to the WIP tab - Settings:

<img width="956" height="140" alt="image" src="https://github.com/user-attachments/assets/bb64fbd4-b545-4334-a6e5-65ed041cbf96" />

<br>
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

- **Sparse Rendering** (Rendering tab)
  Can be used to adjust the sampling rate. Improves performance but decreases graphics quality.
<img width="492" height="140" alt="Screenshot 2026-10-29 173319" src="https://github.com/user-attachments/assets/e09e64dc-1bcd-469c-8c7e-44053d029c4c" />

<br>
<br>

- **SHARC**  (Rendering tab - Lighting - Indirect Illumination)  
  Alternative to Nvidia's NRC (Neural Radiance Cache). Slightly improves performance while looking almost identical.
<img width="497" height="390" alt="Screenshot 2026-10-29 173336" src="https://github.com/user-attachments/assets/7cfc578c-7847-406a-be3a-0beed3acf41d" />

***

<br>

_The next settings can be found in F4 menu of the Compatibility Mod:_

- **Water Quality** (WIP tab)  
  Water quality can be quickly adjusted via presets. Settings are automatically saved to `comp_settings.toml`
<img width="960" height="254" alt="image" src="https://github.com/user-attachments/assets/ac981642-1624-4fcb-95fb-ce0393a2cb38" />

<br>
<br>
<br>

- **Global Wetness Quality**  (WIP tab)  
  Adjust Wetness Quality via Presets. Settings are automatically saved to `comp_settings.toml`

<img width="959" height="203" alt="image" src="https://github.com/user-attachments/assets/8ebf5413-40f3-4d67-bca1-acb2f472ba0b" />

<br>
<br>
<br>

- **Anti Culling** (WIP tab or Rendering tab - Culling Settings)  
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

# Troubleshooting 

### Stuttering
If you notice heavy stuttering, launch the game with the included `_LaunchWithProcessorAffinity_2Cores_GTA4.bat`.  
Doing this will assign 2 cores to GTA4 and the rest to Remix. If you want a 50/50 split, use `_LaunchWithProcessorAffinity_Half_GTA4__Half_Remix.bat`

<br>

----------------

### Broken Normals - Blocky Shadows / Broken Reflections
You should not have this issue if you've installed the custom fork of FusionFix. Please re-run the installer and make sure to install the FF fork.  
If you don't want to use the Fork, make sure to copy shader files from one folder to another:
> **copy** all files **from**  _...\GTAIV\update\common\shaders\ _**win32_30_atidx10** 
> and **paste** them **into** _...\GTAIV\update\common\shaders\ _**win32_30** (overwrite)

<img width="369" height="556" alt="image" src="https://github.com/user-attachments/assets/24f39a06-a2e1-48cc-8605-f25c66c5af95" />
<img width="276" height="556" alt="image" src="https://github.com/user-attachments/assets/6adaae4e-81cb-4986-b800-e1f234fe1966" />

<br>
<br>

----------------

### Wrong Resolution / Hud Scaling incorrect
A) If your game fails to initiate, it might be because the game is choosing a weird resolution.
  - Open `comp_settings.toml`
  - Find `manual_game_resolution_enabled = false` and change it to `true`
  - Find `manual_game_resolution = [ 1920.00, 1080.00 ]` and change it to your desired resolution

B) Incorrect HUD size? -> Make sure to restart your game after changing the resolution. 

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

### Visual C++ Runtime Error
1) Navigate to your `GTAIV/rtx_comp` folder
2) Open `comp_settings.toml` (or `game_settings.toml` on older versions)
3) Find `manual_game_resolution_enabled = false` and change it to `true`
4) Find `manual_game_resolution = [ 1920.00, 1080.00 ]` and change it to your desired resolution

<br>

----------------

### Crash because of clipping software running in the background
Make sure that you disable any clipping software like medal or equivalent that run in the background.  
These are known to cause crashing issues with rtx-remix.

<br>

----------------

### RTX Remix Error: Exception on CS thread: DxvkMemoryAllocator
This likely happens because the game is trying to start with an unsupported resolution.
Please try the steps above: [Visual C++ Runtime Error](https://github.com/xoxor4d/gta4-rtx/wiki/Troubleshooting---Guides#visual-c-runtime-error)

If there is no `comp_settings.toml` file after you've tried to start the game at least once, then you are most likely using the R* launcher version of the game, which prevents new files from being created.

- Create a file called `comp_settings.toml` and add the following:
```
# Make sure this matches the version of the Compatibility Mod you've downloaded
CreatedOnCompVersion = "1.1.7"

manual_game_resolution_enabled = true
manual_game_resolution = [ 1920.00, 1080.00 ]
```

- Or allow full control of the folder:
<img width="589" height="797" alt="image" src="https://github.com/user-attachments/assets/14fbbcc8-611d-4481-8946-b41a0863a230" />


<br>
<br>

----------------

### Invalid Resource detected

1) Remove all FusionFix files manually
2) Reinstall the Compatibility Mod together with the FusionFix fork

<img width="541" height="232" alt="image" src="https://github.com/user-attachments/assets/8a3d3ebf-c517-4d88-98d2-029f5b5b7eef" />

<br>
<br>
<br>

----------------

<br>
<br>

# Known Issues

### Artifacts on Tires
This is likely caused by FrameGeneration paired with a low base framerate. Either Reduce the amount of FrameGen or improve your baseline framerate.

<br>

----------------

### Vehicle Glass
If your vehicles use a custom glass texture, you'll be missing the required remix overrides which make glass actually translucent.  
You'll need to take a scene capture and do that yourself via the Toolkit.  