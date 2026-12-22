# NOLF Forever

***No One Lives Forever: Game of the Year Edition*, on a modern DirectX 12 renderer that keeps gaining features:** your whole screen, your monitor's frame rate, aiming down the sights and modern controls. Free community add-on, currently in beta.

Made by Ba3on (ba3on.dev@gmail.com).

**[Project page and download](https://ba3on.github.io/NOLF-Forever/)**

> This add-on is not made by or supported by Monolith Productions, or any of its affiliates and subsidiaries. Not affiliated with or endorsed by Warner Bros., Activision, 20th Century Studios, NVIDIA, AMD, Intel or Microsoft. Trademarks belong to their owners.

**You need your own copy of the game.** NOLF Forever contains none of the game's files and does nothing without them. Please don't ask here where to get the game.

## What it does

- **A modern DirectX 12 renderer.** MSAA 4x, ray-traced ambient occlusion and ray-traced shadows of people today; DLSS and ray-traced lighting are in the works, and DLSS 5 follows once NVIDIA releases it for developers. The levels, colours and 1960s style stay as Monolith made them, and the renderer from 2000 is one setting away.
- **Correct timing above 60 frames per second.** The engine counted every frame as at least 0.01 s, so above 100 fps the whole game ran too fast (1.2 times at 120 fps): dialogue overlapped, guards and cutscene cameras hurried. Fixed in the code, not by a frame limit. The mouse now turns the view by exactly its movement in every frame.
- **Any screen up to 32:9.** The game runs at your desktop's resolution in a borderless window. The HUD, menus and cutscenes keep their proportions, and menu text is smooth.
- **Aiming down the sights.** Hold the right mouse button to raise any gun to its sights, with less sway and quiet steps. Scopes open in 0.2 s.
- **Modern controls.** WASD, direct mouse without smoothing or acceleration, and a sensitivity scale you know from today's shooters. Every key can be changed.
- **Field of view** from 90 (original) to 105.
- **Optional HD textures.** Download Akven's free [NOLF ESRGAN Upscale Pack](https://www.moddb.com/mods/no-one-lives-forever-esrgan-upscale-pack/addons) (x2 or x4) and leave it in your Downloads folder: the starter checks it, unpacks it once and switches it on. Off, x2 and x4 are under Options > Display & HUD; the game restarts by itself. NOLF Forever does not include the pack.
- **Checkpoints and a modern menu.** When your objectives change, the game saves a checkpoint by itself as soon as you are safe. Continue, New game and Load game are on the first screen, and the options are grouped by topic.
- **Fixes** such as quiet walking with "Always run" on, a weapon chooser that works, ammo types remembered per gun, and menu and HUD fixes.
- **Hidden engine features switched on:** a borderless window with instant Alt+Tab, 16x anisotropic filtering and 32-bit textures, with the best graphics settings always on.
- **Your installation stays as it is.** NOLF Forever works on its own copy of the game in its own folder. To remove it, delete the folder. On PCs with two graphics chips, one Windows graphics setting stays behind.

## What you need

- Windows 10 or 11
- A graphics card with DirectX 12 (most from 2016 on); the ray-traced features need an NVIDIA RTX, AMD Radeon RX 6000 or newer, or Intel Arc card
- *No One Lives Forever: Game of the Year Edition*, **English**, patched (v1.003), installed on your PC
- About 1.2 GB of free space

Other languages, the original non-GOTY version and multiplayer are not supported.

## How to start

1. Download the zip from **Releases** and unpack it wherever you like, but not in "Program Files".
2. Double-click `NOLF Forever.exe`.

The first start finds your game, copies it and sets everything up. Later starts go straight into the game.

Windows may say it "protected your PC", because the program is new and not signed. Compare the zip's SHA-256 with the one in the release notes first, then click *More info* and *Run anyway*.

## This is a beta

It has been played on one PC only (Windows 11, NVIDIA). **The story has not been tested from start to finish yet**, so keep more than one save. AMD and Intel graphics are untested.

## Reporting a problem

Open an issue, or write to ba3on.dev@gmail.com. Please include:

- what happened, and in which mission
- your graphics card
- your Windows version
- your screen resolution
- the NOLF Forever version (Options > About)
- `starter.log` from the NOLF Forever folder, if the game does not start

`starter.log` contains folder names from your PC, which can include your Windows user name. Remove it before you post the file publicly.

Please don't upload game files or saves to an issue.

## Good to know

- NOLF Forever is free and may not be sold. Provided as is, without warranty. Use at your own risk, as far as the law allows.
- The source code is not published: most of it is Monolith's game code, released for modders under a licence that allows free add-ons under certain conditions but forbids passing the code itself on. The parts written for NOLF Forever could be published separately later.
- Thanks to Elisha Riedlinger for [dinputto8](https://github.com/elishacloud/dinputto8), which makes the game's input work on modern Windows. Its licence is in the package.
