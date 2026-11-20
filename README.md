# Dither Boy Linux Setup Guide
#### Unofficial setup guide for running Dither Boy on Linux using Bottles (Wine)

![Dither Boy running in Bottles on Linux](images/dither-boy-running.png)

Dither Boy: https://ditherboy.com (by Studio AAA, https://studioaaa.com)

Flathub setup: https://flathub.org/setup

Bottles: https://usebottles.com/

Bottles on Flathub: https://flathub.org/apps/com.usebottles.bottles

Dither Boy only ships for Windows and macOS. It runs well under Wine, but a default Bottles setup gets stuck in several places. This guide goes through the fixes one by one.

## Tested with
- Dither Boy 6.6.6 (`Dither Boy Setup 6.6.6.exe`)
- Bottles 67.7 from Flathub
- Runner `sys-wine-11.0` (the Wine build that ships inside the Bottles Flatpak)
- Fedora 45, KDE Plasma on Wayland, AMD GPU

Tested in November 2026. Other versions may behave differently.

## Short version
If you already know your way around Bottles, these are the changes compared to a default bottle:

| Problem | What you see | Fix |
|---|---|---|
| Installer quits | Installer closes without installing anything | DLL override `powershell.exe` = **Disabled** |
| App crashes on start | No window, crash right after the license check | Runner **`sys-wine-…`** instead of Soda |
| App starts but stays invisible | No window, nothing happens | Launch options **`%command% >/dev/null 2>&1`** |
| Clicks land too low | Thick white bar at the top, you have to click above buttons | **Window Manager Decorations** off |
| ASCII fonts / FFmpeg won't install | Error after the in-app download | [Install them by hand](#in-app-downloads-ascii-fonts-and-ffmpeg) |

Details on why each one happens are in [Why these fixes are needed](#why-these-fixes-are-needed).

## Install Bottles
Install Bottles from Flathub, either from your software center or with:

```sh
flatpak install flathub com.usebottles.bottles
```

## Create the bottle
1. Click **Create New Bottle…**
2. Name it `Dither Boy` and choose the **Application** environment.
3. Under **Runner**, pick the `sys-wine-…` entry (for me `sys-wine-11.0`), **not** the default Soda runner.
4. Click **Create**.

If you already have a bottle with a different runner, you can change it later under **Settings → Components → Runner**.

## Disable PowerShell (before installing)
In the bottle, open **Settings**, scroll down to **Compatibility** and open **DLL Overrides**.

1. Type `powershell.exe` into **New Override** and press Enter (or click the ✓ button).
2. Change the dropdown of the new entry from "Native, then Builtin" to **Disabled**.

You can leave this in place. Dither Boy runs fine with it, and you need it again for every update.

## Install Dither Boy
1. Download Dither Boy from Studio AAA and unzip it. You get a folder with `Dither Boy Setup 6.6.6.exe` in it.
2. In the bottle, click **Run Executable…** and pick the setup `.exe`.
3. Go through the installer.

It installs to `C:\Program Files\Dither Boy`. Afterwards **Dither Boy** shows up in the bottle's **Programs** list, picked up from the Start Menu shortcut the installer creates. If it doesn't, go back to the main Bottles list and into the bottle again. As a last resort, use **Add Shortcuts…** and pick `C:\Program Files\Dither Boy\Dither Boy.exe`.

## Set the launch options
Click the **⋮** menu next to Dither Boy in the Programs list and choose **Change Launch Options…**. Under **Command Arguments** enter:

```
%command% >/dev/null 2>&1
```

and click **Save**.

## Turn off window decorations
In the bottle's **Settings**, under **Display**, open **Advanced Display Settings**, switch **Window Manager Decorations** off, then click **Save**.

Dither Boy then draws its own title bar with File / Edit / View / Help and its own minimize, maximize and close buttons, like it does on Windows.

## First run
Start Dither Boy with the ▶ button next to it. You should get the "Welcome to Dither Boy" screen. Click **Activate** and enter your license details.

Use the **email address you bought Dither Boy with**. With a different address, activation fails with either `Unexpected token '<', "<!doctype "... is not valid JSON` or "invalid license key". Both just mean the license server didn't find a license for that email and key.

## Getting your files in
Bottles runs as a Flatpak and only sees its own folders. Inside Dither Boy's open and save dialogs, your home folder (`Z:\home\<you>`) looks almost empty. Give Bottles access to your Pictures folder:

```sh
flatpak override --user --filesystem=xdg-pictures com.usebottles.bottles
```

You can also do this in [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal) by adding the Filesystem entry `xdg-pictures` for Bottles. Use `xdg-videos` or `xdg-download` the same way if you want those folders too.

The new permission only applies once Bottles fully restarts. Close Dither Boy and Bottles, or run `flatpak kill com.usebottles.bottles` to be sure, then start it again. Your pictures are now under `Z:\home\<you>\Pictures`, and exports can be saved there too.

Optionally, point the bottle's Windows Pictures folder at your real one, so `C:\users\<you>\Pictures` shows your pictures as well:

```sh
cd ~/.var/app/com.usebottles.bottles/data/bottles/bottles/Dither-Boy/drive_c/users/$USER
rmdir Pictures/Screenshots Pictures   # only removes them if they are empty
ln -s "$(xdg-user-dir PICTURES)" Pictures
```

## In-app downloads: ASCII fonts and FFmpeg
Dither Boy downloads two extras when you first need them: the Cascadia Code font for the ASCII mode ("Install ASCII fonts") and FFmpeg for video. On Windows it unpacks both with PowerShell's `Expand-Archive`. Wine doesn't have that, so both installs fail after the download.

The app only checks that the files are in its data folder, so you can put them there yourself. These are the same downloads Dither Boy 6.6.6 uses (newer versions may use different ones). Dither Boy can stay open while you run this:

```sh
APPDIR="$HOME/.var/app/com.usebottles.bottles/data/bottles/bottles/Dither-Boy/drive_c/users/$USER/AppData/Local/Studio AAA/Dither Boy"
cd "$(mktemp -d)"

# ASCII fonts: Cascadia Code from Microsoft
curl -fLO https://github.com/microsoft/cascadia-code/releases/download/v2407.24/CascadiaCode-2407.24.zip
mkdir -p "$APPDIR/fonts/cascadia-code"
unzip -j CascadiaCode-2407.24.zip ttf/static/CascadiaCode-Regular.ttf ttf/static/CascadiaCode-Bold.ttf \
  ttf/static/CascadiaCode-Italic.ttf ttf/static/CascadiaCode-BoldItalic.ttf -d "$APPDIR/fonts/cascadia-code"

# FFmpeg: the build Dither Boy downloads, plus its license file
curl -fLO https://github.com/dannyvoid/dither-boy-ffmpeg/releases/download/ffmpeg-v1.0.0/ffmpeg-win64.zip
sha256sum ffmpeg-win64.zip   # should be 34931ab146b17a650be92a1de4ed2d48ea1755402b0f3d9a9f335539379add2d
mkdir -p "$APPDIR/ffmpeg"
unzip -j ffmpeg-win64.zip ffmpeg.exe -d "$APPDIR/ffmpeg"
curl -fL -o "$APPDIR/ffmpeg/COPYING.GPLv2" https://raw.githubusercontent.com/FFmpeg/FFmpeg/master/COPYING.GPLv2
```

`Dither-Boy` is the bottle's folder name. Bottles replaces spaces with dashes, so change it if you named your bottle differently. Inside the bottle, the Windows user has the same name as your Linux user, hence `$USER`.

Afterwards, open the ASCII mode or the video features again. If Dither Boy still offers to install them, restart it once.

## Updating
Close Dither Boy, make sure the `powershell.exe` override is still set to Disabled, then run the new installer with **Run Executable…** like the first time.

## Why these fixes are needed

#### Installer: PowerShell
The installer was made with electron-builder. Before installing, it uses PowerShell (`Get-CimInstance Win32_Process`) to check whether Dither Boy is already running. Wine's `powershell.exe` is only a stub that always reports success. So the installer thinks Dither Boy is running, fails to close it, and gives up (exit code 2 in silent mode). With PowerShell disabled, the installer falls back to `tasklist`, which works in Wine.

#### Crash on start: Soda runner
With Soda 11.0-10 (the Bottles default when I tested), the app's main process dies with a stack overflow inside Wine the moment it creates its window. The usual Chromium flags (`--disable-gpu`, `--no-sandbox`, `--in-process-gpu`, `--disable-direct-composition`), the Wine Wayland driver and a virtual desktop don't help. The `sys-wine` runner (plain Wine 11.0) doesn't have the problem.

#### No window: launch options
Bottles starts programs with their output connected to a pipe. Dither Boy is an Electron app, and its Node.js side can't open that pipe under Wine. So the app's first log message throws an error (`open EBADF`) during startup. The process keeps running but never opens a window. Redirecting the output to `/dev/null` gives it a normal file instead.

#### Click offset: window decorations
On Windows, Dither Boy hides the normal title bar and draws its own (Electron's `titleBarOverlay`). When Wine also asks your window manager for a title bar, the two disagree about where the window content starts. You get an empty white bar at the top, and every click lands lower than where you point. Without window manager decorations, the window looks and behaves like it does on Windows.

#### Why not run it natively?
Dither Boy is an Electron app, so in theory you could run its app files with the Linux build of the same Electron version. That doesn't work: most of the app, including the license manager, is shipped as precompiled V8 bytecode, and the Linux build rejects bytecode compiled by the Windows build.

## Command-line version
Every step above can also be done with `bottles-cli`, which ships inside the Flatpak. These are the commands I actually used. Run them with Bottles closed.

```sh
alias bottles-cli='flatpak run --command=bottles-cli com.usebottles.bottles'
BOTTLE=~/.var/app/com.usebottles.bottles/data/bottles/bottles/Dither-Boy

# See which sys-wine runner your Bottles version has
bottles-cli list components

# Create the bottle
bottles-cli new --bottle-name "Dither Boy" --environment application --arch win64 --runner sys-wine-11.0

# Disable PowerShell (bottles-cli has no command for DLL overrides, so edit the config of the fresh bottle)
sed -i 's/^DLL_Overrides: {}$/DLL_Overrides:\n    powershell.exe: d/' "$BOTTLE/bottle.yml"

# The Bottles sandbox can't see ~/Downloads, so copy the installer into the bottle first
mkdir -p "$BOTTLE/drive_c/installers"
cp ~/Downloads/DITHER-BOY_6-6-6_WIN_STUDIOAAA/"Dither Boy Setup 6.6.6.exe" "$BOTTLE/drive_c/installers/"

# Silent install. The command returns before the installer is done, so give it a minute
bottles-cli run -b "Dither Boy" -e "$BOTTLE/drive_c/installers/Dither Boy Setup 6.6.6.exe" -- /S

# Add the program with its launch options
bottles-cli add -b "Dither Boy" -n "Dither Boy" -p "$BOTTLE/drive_c/Program Files/Dither Boy/Dither Boy.exe" -l '%command% >/dev/null 2>&1'

# Turn off window decorations (the edit only updates the config, the reg command makes the actual change)
bottles-cli edit -b "Dither Boy" --params decorated:false
bottles-cli reg add -b "Dither Boy" -k 'HKEY_CURRENT_USER\Software\Wine\X11 Driver' -v Decorated -d N -t REG_SZ

# Start it
bottles-cli run -b "Dither Boy" -p "Dither Boy"
```

## Known issues
- **Thin white lines on the right and bottom edge of the window.** These come from a resize border about 4 pixels wide that Electron keeps around the window. On Windows that border is invisible; Wine draws it in its light default colours. The lines are purely cosmetic and I haven't found a clean fix. Changing the bottle's Wine colours to dark ones made the frame dark, but the file dialogs became hard to use. Turning off Wine's light theme on top of that added an extra white gap. Both made things worse, so I recommend leaving them as they are.

## Troubleshooting
- **The installer does nothing.** The `powershell.exe` override is missing or not set to Disabled.
- **The app never shows a window.** Check that the runner is `sys-wine-…` and that the launch options are set exactly as above.
- **"Install ASCII fonts" or the FFmpeg download fails.** See [In-app downloads](#in-app-downloads-ascii-fonts-and-ffmpeg).
- **Your files don't show up in the open dialog.** See [Getting your files in](#getting-your-files-in).
- **The app logs** are in the bottle under `drive_c/users/<your user>/AppData/Local/Studio AAA/Dither Boy/logs/`. Open the bottle's C: drive with **Browse** on the bottle page.
- **Processes left over** after testing: `flatpak kill com.usebottles.bottles` stops everything Bottles started.
- **Don't start two copies of Bottles or `flatpak run` against the same bottle at the same time.** Each Flatpak instance runs its own Wine server, and two of them on one bottle can corrupt it.

## Other
This guide is not affiliated with or supported by Studio AAA. Dither Boy is not officially supported on Linux, so some features may not work. Please buy Dither Boy and use your own license; this repo contains no part of the app.

If you have corrections, tips or results with other versions, issues and pull requests are welcome.
