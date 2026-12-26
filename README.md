# Salt and Sacrifice on PS Vita
### Unofficial Native PS Vita Port
Play your own copy of **Salt and Sacrifice** on a PS Vita.
This project brings Salt and Sacrifice to the PS Vita with native ARM execution, customizable touchscreen controls, configurable button combinations, quick-access consumable slots, adjustable frame-rate limits and numerous performance optimizations designed specifically for the Vita. Version 1.0 runs close to 60 FPS most of the time on the test Vita.
A Windows tool prepares the necessary game files from your own installation.
> [!IMPORTANT]
> You must own a legitimate copy of Salt and Sacrifice to use this port.
>
> This is an unofficial fan-made project and is not affiliated with or endorsed by Ska Studios or the game's publisher.
---
## Features
- 
Native PS Vita execution
- 
Native 960 × 544 display resolution
- 
Dedicated Vita Controls settings menu
- 
Customizable front touchscreen and rear touchpad controls
- 
Customizable shoulder-button combinations
- 
Three configurable quick-access consumable slots
- 
Optional touchscreen item display
- 
Touchscreen menu navigation and interaction
- 
Adjustable FPS caps from 10 to 60 FPS
- 
Dynamic button prompts
- 
Restored mage-hunting visual trails
- 
Corrected texture colors
- 
Optimized graphics, memory usage and audio playback
- 
Offline single-player gameplay
- 
Persistent control and graphics settings
---
## What you need
### PS Vita
- 
A PS Vita or PS TV with HENkaku or h-encore
- 
**Enable unsafe homebrew** turned on in HENkaku Settings
- 
`libshacccg.suprx` installed (ShaRKBR33D can install it)
- 
VitaShell
- 
At least 512 MB of free storage on `ux0:`
### PC
- 
A 64-bit Windows 10 or Windows 11 PC
- 
A legitimate installation of Salt and Sacrifice
- 
An internet connection for the initial tool setup
- 
8 GB of memory and 3 GB of free space
---
## Installation
### 1. Install the Vita application
Download `SaltVita.vpk` from the Releases section.
Copy it to your Vita, install it using VitaShell and launch it once.
The application creates the following directory and shows you what to do next.
```text
ux0:data/saltvita/
```
### 2. Build your game files
Download `SaltVita-PC-Tool.zip` and extract it somewhere outside your Steam game directory.
Double-click:
```text
Build Vita data.cmd
```
The tool will locate your Steam installation and prepare the required Vita-compatible files. This takes about 5 to 20 minutes and keeps the PC busy.
If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway**. The tool is not signed.
The first run downloads approximately 145 MB of dependencies.
Your original Steam installation is only read and remains unchanged.
Once finished, you should have a folder named `saltvita`.
### 3. Transfer your game files
Open VitaShell and press **SELECT** to connect your Vita to your PC over USB.
Copy the generated `saltvita` folder into the `data` directory on your Vita. If Windows asks, replace the files.
Your directory structure should look similar to this.
```text
ux0:
└── data/
    
└── saltvita/
        
├── code/
        
├── game/
        
│   ├── Character/
        
│   ├── Content/
        
│   ├── Dialog/
        
│   ├── Hud/
        
│   ├── Loot/
        
│   ├── Map/
        
│   ├── Missions/
        
│   ├── Monsters/
        
│   ├── Sfx/
        
│   ├── SkillTree/
        
│   └── UIFormat/
        
├── save/
        
├── files.txt
        
├── occluders.txt
        
└── vita_settings.txt
```
Some files and folders are created automatically when the game launches.
> [!WARNING]
> If you already have an existing installation, back up your save folder before updating. Never overwrite your existing saves with an empty save directory.
### 4. Play
Safely disconnect your Vita and launch Salt and Sacrifice from the LiveArea.
The screen may remain black for a few seconds during startup while the game initializes.
> [!NOTE]
> Please do not redistribute your generated `saltvita` folder. It contains files prepared from your own copy of the game.
### Updating from the beta
Version 1.0 needs new game files. The ones made by the beta's PC tool do not work with it.
1. 
Install the new `SaltVita.vpk` over the old one.
2. 
Run the **new** PC tool.
3. 
Copy its `saltvita` folder over the old one and replace the files.
Your saves and settings stay. If your FPS cap is set to 30, change it to 60 in **Settings → Graphics → FPS cap**.
---
# Vita Controls and Customization
One of the main goals of this port is to make the game comfortable to play on the Vita while giving players the freedom to choose their own control layout.
A dedicated **Vita Controls** menu has been added directly to the game's settings.
Navigate to **Settings → Vita Controls** to customize your experience.
## Default physical controls
| Button | Action |
|:---|:---|
| Left Analog Stick | Move |
| Right Analog Stick | Look around |
| Cross (✕) | Jump / Confirm |
| Square (□) | Attack |
| Triangle (△) | Strong attack |
| Circle (○) | Interact / Cancel |
| L Trigger | Block |
| R Trigger | Dodge |
| D-Pad Up | Swap weapon |
| D-Pad Down | Gestures |
| D-Pad Left | Previous item |
| D-Pad Right | Next item |
| START | Menu |
| SELECT | Inventory |
## Default touch controls
| Touch area | Default action | Abbreviation |
|:---|:---|:---:|
| Front lower left | Ranged attack | FL |
| Front lower right | Use consumable | FR |
| Rear left half | Sprint | RL |
| Rear right half | Disabled | RR |
The front touchscreen uses the two lower corners, leaving the center of the screen available for gameplay and interaction.
The rear touchpad is divided into two large regions to make it easier to use without accidentally activating multiple actions.
Every touch region can be reassigned or disabled independently.
---
## Fully customizable touch controls
You can assign any of the following actions to supported touchscreen regions, rear touchpad regions and button combinations.
| Combat | Movement | Items and menus | Camera |
|:---|:---|:---|:---|
| Attack | Sprint | Use item | Look left |
| Strong attack | Jump | Previous item | Look right |
| Ranged attack | Dodge | Next item | Look up |
| Block | Move left | Inventory | Look down |
| Swap weapon | Move right | Interact | |
| | Move up | Gestures | |
| | Move down | | |
Every customizable input also has an **Off** option.
Touch controls have also been integrated into the game's button-remapping screen. When prompted to assign a button, you can tap a supported touch region instead.
### Dynamic button prompts
The ranged attack and consumable prompts now reflect your configured bindings.
For example, assigning ranged attacks to the front lower-left touchscreen region will allow the game to display **FL** instead of an unavailable L2 trigger.
| Prompt | Meaning |
|:---:|:---|
| FL | Front lower left |
| FR | Front lower right |
| RL | Rear left |
| RR | Rear right |
| L + ✕ | Hold L and press Cross |
| L + □ | Hold L and press Square |
| L + △ | Hold L and press Triangle |
| L + ○ | Hold L and press Circle |
---
## Custom button combinations
For players who prefer physical buttons, four additional customizable shortcuts are available.
- 
**L + Cross**
- 
**L + Square**
- 
**L + Triangle**
- 
**L + Circle**
Hold the L trigger before pressing the assigned face button to activate the shortcut.
The normal face-button action is suppressed while the assigned combination is active, preventing accidental attacks or jumps.
All four combinations are disabled by default.
### Example layout without touch controls
| Combination | Suggested action |
|:---|:---|
| L + Cross | Use consumable |
| L + Square | Ranged attack |
| L + Triangle | Swap weapon |
| L + Circle | Sprint |
This is an optional example. You can configure these shortcuts however you prefer.
> [!TIP]
> If you dislike using the rear touchpad, disable both rear touch regions and assign their actions to button combinations instead.
---
## Customizable quick-access consumables
Up to three interactive consumable slots can be displayed directly on the touchscreen.
These allow you to use equipped consumables without constantly cycling through your inventory during combat.
Navigate to **Settings → Vita Controls**.
| Setting | Function |
|:---|:---|
| Show item | Enables or disables the touchscreen item display |
| Slot 1 | Bottom consumable slot |
| Slot 2 | Middle consumable slot |
| Slot 3 | Top consumable slot |
Each slot can be configured independently.
### Available slot options
- 
**Selected** — Automatically follows your currently selected consumable.
- 
**Equipped item** — Assign a specific equipped consumable to the slot.
- 
**Off** — Disables the individual slot.
### Example setup
| Slot | Assigned item |
|:---|:---|
| Slot 3 | Weapon buff |
| Slot 2 | Stamina recovery item |
| Slot 1 | Healing flask |
Simply tap the corresponding square during gameplay to use that item.
Quick-access slots also support:
- 
Individual item icons
- 
Visual highlighting of the selected item
- 
Dimming of unavailable or depleted items
- 
Hold-and-release behavior for supported items
- 
Persistent slot assignments
- 
Automatic tracking of the currently selected item
- 
Left or right placement through the **Use item** touch binding
By default, Slot 1 follows the currently selected item, while Slots 2 and 3 are disabled.
> [!TIP]
> Assign **Use item** to the front lower-left region if you prefer the consumable display on the left side of the screen.
### Hiding the consumable display
If you prefer a cleaner HUD, navigate to:
**Settings → Vita Controls → Show item → Off**
This hides the additional touchscreen item display while retaining your configured control bindings.
---
## Touchscreen interaction
The front touchscreen also supports additional interactions outside the customizable combat controls.
- 
Tap supported menu options.
- 
Select supported interface elements.
- 
Tap visible interaction prompts during gameplay.
- 
Use assigned quick-access consumables.
Physical controls remain available alongside touchscreen input.
Some menus and interactions may still require physical buttons.
---
# Graphics and Performance
## Adjustable FPS cap
A functional frame-rate limiter has been implemented specifically for the PS Vita.
Navigate to **Settings → Graphics → FPS cap**.
| FPS cap | Frame time | Recommended use |
|:---:|:---:|:---|
| 10 FPS | 100 ms | Testing |
| 20 FPS | 50 ms | Lower performance targets |
| 30 FPS | 33.3 ms | Lower, steady frame rate |
| 40 FPS | 25 ms | Higher responsiveness |
| 50 FPS | 20 ms | Less demanding areas |
| 60 FPS | 16.7 ms | Recommended |
The frame-rate limiter uses actual frame timing and delays to regulate rendering.
Your selected frame-rate cap is saved and restored between launches.
> [!NOTE]
> An FPS cap determines the maximum frame rate. Selecting 60 FPS does not guarantee that the Vita can maintain 60 FPS in every area.
## Expected performance
Performance varies depending on the current location, number of enemies, particle effects and environmental complexity.
On the test Vita, version 1.0 runs **close to 60 FPS most of the time**. That Vita is overclocked (CPU 500 MHz), so a Vita at normal speed may be a bit slower.
| Situation | What to expect |
|:---|:---|
| Normal play | Close to 60 FPS |
| Busy moments | Short drops are possible |
| Loading a new area | A pause of about a second or two |
| After choosing your character | One pause of about 3 seconds |
The recommended starting point is a **60 FPS cap**. If you prefer a lower but steadier frame rate, choose 30.
---
## Advanced graphics settings
Additional Vita-specific settings can be adjusted through the following file.
```text
ux0:data/saltvita/vita_settings.txt
```
Close the game completely before editing this file and restart it afterward.
| Setting | Description |
|:---|:---|
| `renderscale` | Internal rendering resolution |
| `particles` | Particle effects |
| `particlecap` | Particle budget |
| `magefx` | Mage-related visual effects |
| `glow` | Additional glow effects |
| `weather` | Weather effects |
| `fog` | Environmental fog |
| `bloom` | Bloom post-processing |
| `light` | Additional lighting effects |
| `ambient` | Ambient lighting adjustment |
| `shake` | Camera shake multiplier |
| `occluders` | Skips scenery hidden behind other scenery (on unless set to `0`) |
| `itemhud` | Enables the touchscreen item HUD system |
| `profile` | Developer performance profiling |
Most effect toggles use `0` for disabled and `1` for enabled.
### Rendering resolution
| Render scale | Internal resolution |
|:---:|:---:|
| `1.0` | 960 × 544 |
| `0.75` | 720 × 408 |
| `0.50` | 480 × 272 |
The default configuration targets native **960 × 544** rendering.
Lowering the internal resolution may improve performance in some situations at the cost of image clarity.
> [!WARNING]
> Advanced settings are experimental. Enabling additional lighting, bloom, weather or particle effects may reduce performance, increase memory usage or cause graphical issues.
>
> Keep `profile=0` during normal gameplay. Developer profiling adds significant overhead.
---
## Vita-specific optimizations
Numerous changes have been made to accommodate the Vita's CPU, GPU and limited memory.
### Processor
- 
The game code is compiled ahead of time to native ARM code through C++, instead of running on the Mono runtime
### Rendering
- 
Simpler scenery shaders
- 
Hidden scenery is skipped
- 
VitaGL rendering integration
- 
GPU-compatible texture compression
- 
Reduced texture memory usage
- 
Corrected red and blue color channels
- 
Reduced unnecessary full-screen rendering passes
- 
Improved off-screen object culling
- 
Reduced redundant rendering operations
- 
Optimized environmental detail
- 
Selective particle rendering
- 
Animation update optimizations
### Gameplay and visual effects
- 
Restored mage-hunting directional dust trails
- 
Improved mage-related visual effects
- 
Improved color accuracy
- 
Improved touchscreen responsiveness
- 
Custom Vita-specific HUD elements
- 
Improved controller prompts
### Audio
- 
Compressed sound effects
- 
Optimized music streaming
- 
Reduced repeated music initialization
- 
Improved audio channel management
- 
Reduced audio memory consumption
### Memory and stability
- 
Improved memory management
- 
Reduced unnecessary allocations
- 
Improved map transitions
- 
Improved graphics resource cleanup
- 
Reduced loading-related stalls
- 
Improved stability during extended gameplay sessions
Further optimization work is ongoing.
---
# Save files
Your character saves are stored separately from the game assets.
| Data | Location |
|:---|:---|
| Game data | `ux0:data/saltvita/game/` |
| Save directory | `ux0:data/saltvita/save/` |
| Character saves | `ux0:data/saltvita/save/savedata/` |
| In-game configuration | `ux0:data/saltvita/save/config/` |
| Advanced Vita settings | `ux0:data/saltvita/vita_settings.txt` |
## PC save compatibility
Character saves have been transferred successfully between the tested PC and Vita development builds.
Manual save transfers may allow you to continue your character across both platforms when the save formats are compatible.
> [!WARNING]
> Always back up both sets of saves before transferring characters.
>
> Close the game on both devices before replacing any save files. Be careful when using Steam Cloud, as synchronization conflicts may overwrite newer progress.
Automatic cross-platform cloud synchronization is not included.
---
# Known limitations
This port is still under active development.
- 
Online multiplayer and crossplay are unavailable.
- 
Performance varies between environments.
- 
Large enemy groups and multiple simultaneous mage encounters can cause FPS drops.
- 
Some graphical effects are simplified compared with the PC version.
- 
Loading a new area pauses the game for a second or two, and a short freeze can happen now and then.
- 
Some touchscreen interactions are incomplete.
- 
Certain visual effects may still require further work.
- 
Stability issues and crashes may occur.
- 
PS TV users may need to configure physical button combinations in place of touch controls.
- 
Steam updates may require an updated version of the PC preparation tool.
Please keep regular backups of your save files.
---
# Troubleshooting
<details>
<summary><b>The game displays a missing game files message</b></summary>
The message says what is missing. Make sure you have completed the PC preparation process with the PC tool from the same release as the app, and copied the generated files to the correct directory.
Check that the following directory exists.
```text
ux0:data/saltvita/game/Content/
```
Make sure you have not accidentally created a duplicate folder structure such as:
```text
ux0:data/saltvita/saltvita/game/
```
</details>
<details>
<summary><b>The game stays on a black screen or the vitaGL loading screen</b></summary>
- 
Allow sufficient time for the game to initialize.
- 
Confirm that `libshacccg.suprx` is installed.
- 
Check that all required game files were transferred.
- 
Confirm that the VPK and PC preparation tool belong to the same release.
- 
Restart your Vita and try again.
</details>
<details>
<summary><b>My FPS is lower than expected</b></summary>
- 
Check that **Settings → Graphics → FPS cap** is set to 60.
- 
Make sure developer profiling is disabled.
- 
Restore the recommended graphics settings.
- 
Disable additional experimental graphics effects.
- 
Try reducing the rendering scale if necessary.
- 
If the frame rate goes up and down too much for you, try a cap of 30.
</details>
<details>
<summary><b>My consumable squares are missing</b></summary>
Check the following settings.
- 
**Vita Controls → Show item → On**
- 
Assign **Use item** to a front touchscreen region.
- 
Make sure at least one quick-access slot is enabled.
- 
Make sure the assigned item is equipped.
- 
Check that `itemhud=1` is enabled in the advanced settings.
</details>
<details>
<summary><b>I do not want to use the rear touchpad</b></summary>
Open **Settings → Vita Controls**.
Set both rear touchpad regions to **Off** and assign the desired actions to any of the four available L-trigger combinations.
</details>
<details>
<summary><b>The PC tool reports an unsupported game version</b></summary>
Make sure you are using the supported Steam version of Salt and Sacrifice.
Updates to the original game may require changes to the preparation tool.
Modified game files may also cause validation errors.
</details>
<details>
<summary><b>The game crashes</b></summary>
Check any error message displayed on screen.
The log is here:
```text
ux0:data/saltvita/log/log.txt
```
When submitting a bug report, include the relevant error message, the area you were in and what you were doing immediately before the crash.
Remove personal information before sharing logs.
</details>
---
# How it works
Salt and Sacrifice is a .NET game built using MonoGame.
The app you install contains no game code, art or sound. It checks your game files, loads the game code from them and starts it.
The Windows tool makes those files from your own copy:
1. 
It reads the game's code from your Steam copy and applies the Vita changes.
2. 
It turns that code into C++ with dn2cpp and compiles it for the Vita's ARM processor.
3. 
It converts the graphics and sound into formats suitable for the Vita.
On the Vita, the game uses a modified MonoGame, vitaGL for graphics and OpenAL Soft for sound.
---
# Development roadmap
The following improvements are being investigated for future updates.
- 
[x] Reach close to 60 FPS in normal play
- 
[ ] Improve performance during large battles
- 
[ ] Reduce frame drops during multiple mage encounters
- 
[ ] Shorten the pause after choosing a character
- 
[ ] Reduce saving and loading delays
- 
[ ] Improve frame-time consistency
- 
[ ] Improve memory management during portal transitions
- 
[ ] Restore additional graphical effects
- 
[ ] Improve touchscreen menu support
- 
[ ] Expand control customization
- 
[ ] Improve overall stability
- 
[ ] Investigate additional multiplayer possibilities
These are development goals and are subject to change.
---
# Bug reports and feedback
Feedback from the Vita community is welcome and helps guide future updates.
When reporting an issue, please include:
- 
PS Vita model
- 
Firmware version
- 
Port release version
- 
Selected FPS cap
- 
Graphics settings
- 
Location in the game
- 
Steps required to reproduce the issue
- 
Relevant error messages
- 
Screenshots or performance information, if available
Please do not upload copyrighted game files, generated game data or personal save files to public issues.
Suggestions for additional features, control layouts and performance improvements are welcome.
---
# Credits
Special thanks to the developers and contributors behind the tools and libraries that make this project possible.
- 
**Ska Studios** — Original game development
- 
**[VitaSDK](https://github.com/vitasdk)** — PS Vita development toolchain
- 
**[vitaGL](https://github.com/Rinnegatamante/vitaGL)** — OpenGL implementation for PS Vita
- 
**vitaShaRK** — Runtime shader compilation support
- 
**[MonoGame](https://github.com/MonoGame/MonoGame)** — Game framework
- 
**[dn2cpp](https://github.com/takuma-komatsu/dn2cpp)** — C# to C++ compiler and runtime
- 
**[Radical](https://github.com/xob0t/radical)** by **xob0t** — Vita support for dn2cpp. Special thanks to xob0t, whose work helped make this port run so much faster!
- 
**[Zig](https://ziglang.org)** — C++ compiler used by the PC tool
- 
**[OpenAL Soft](https://github.com/kcat/openal-soft)** — Audio playback
- 
**[psp2-tooling](https://github.com/Grarak/psp2-tooling)** — Vita development and debugging tools
- 
**The PS Vita homebrew community** — Testing, feedback, suggestions and continued support
---
# Licenses
This project uses several third-party open-source libraries.
The licenses are in `licenses.txt`, inside both the app and the PC tool ZIP.
To use your own build of a library such as vitaGL, vitaShaRK or OpenAL Soft, replace its `.a` file in the PC tool's `files/tools/lib` folder and run the tool again.
All rights to Salt and Sacrifice, its artwork, characters, music and original game content belong to their respective owners.
---
**Thank you for supporting the PS Vita homebrew community and helping keep the Vita alive!**
## AI disclosure
This port was made with the help of AI coding assistants. They wrote much of the port's code and helped with debugging and performance. I directed the project and tested it on a real PS Vita.
