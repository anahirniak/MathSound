# MathSound

Equations you can hear. Type a formula where x is time and y is the note, and listen to it.

Songs can have up to 10,000 formulas, each with any note or any exact frequency: `hz(440)`. Load a WAV recording of your voice and MathSound turns it into formulas that speak.

## Windows

Download [MathSound-Setup.exe](https://github.com/anahirniak/MathSound/releases/latest/download/MathSound-Setup.exe), or paste this into PowerShell:

```powershell
irm https://github.com/anahirniak/MathSound/releases/latest/download/install.ps1 | iex
```

To remove it, go to Settings > Apps.

## Linux

```sh
curl -fsSL https://github.com/anahirniak/MathSound/releases/latest/download/install.sh | sh
```

Works on Ubuntu 22.04, Debian 12, Fedora 36 and newer, on Intel and AMD computers. To remove it:

```sh
sh ~/.local/share/mathsound/uninstall.sh
```

Run the same command again to update. Songs you saved are kept.

## Android

Download [mathsound-android.apk](https://github.com/anahirniak/MathSound/releases/latest/download/mathsound-android.apk) on your phone and tap it. Android asks you to allow installing from your browser, because the app isn't from the Play Store.

Works on Android 9 and newer, on phones with a 64-bit ARM processor. To update, install the new file over the old one. Your song is kept.

## Skill for Claude

With [mathsound-skill.zip](https://github.com/anahirniak/MathSound/releases/latest/download/mathsound-skill.zip), Claude can write, change and check MathSound songs for you. It knows every setting: formulas, sounds, knobs, sliders and colors. Then just ask, for example "Make me a calm MathSound song with a music box".

- Claude app: add the zip as a skill in the settings.
- Claude Code: unzip it into `~/.claude/skills`.

Claude gives you a `.json` file. Load it in MathSound with Load. If MathSound is on the same computer, Claude can also put it into the song menu.
