# Prompt for AI: set up Nebula

You are helping someone install Nebula, a live wallpaper. Work through this in order, say what you are doing in plain words, and ask before anything that isn't listed here.

Both installers are on this project's Releases page.

1. Check the computer. Mac: it must be Apple silicon (`uname -m` prints `arm64`) with macOS 14 or newer (`sw_vers`). If not, stop and explain. Windows: it must be Windows 11. Run `Nebula-Setup-2.1.exe` as the normal user, never as administrator. If SmartScreen appears, let the person decide; never turn it off. Then skip to step 5: on Windows, Nebula sits by the clock.
2. If `/Applications/Nebula.app` exists, ask whether to replace it. If yes, have the person quit Nebula from its menu bar icon first.
3. Open `Nebula-1.0.dmg`, copy `Nebula.app` to `/Applications`, and eject the disk image. Never use `sudo`.
4. Open the app. If macOS blocks it, do not turn Gatekeeper off or remove its warning yourself. Tell the person to go to System Settings > Privacy & Security and click Open Anyway.
5. Check that it works: the process `Nebula` is running and the person sees the moving sky and a sparkles icon in the menu bar.
6. Ask whether it should open at login. The switch is in Nebula's own settings window; the person ticks it.

Good to know
- It needs no special permissions, passwords or internet connection. If something asks for them in Nebula's name, stop.
- Settings and the remembered sky are in `~/Library/Application Support/Nebula`.
- Slow computer: in Settings choose 10k stars and 30 frames per second, and leave "Rest behind windows" on.
