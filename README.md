<p align="center">
  <img src="images/app-icon.svg" width="88" height="88" alt="">
</p>

<h1 align="center">Nullpoint</h1>

<p align="center">
  <b>Use your speakers in calls without the other side hearing them.</b><br>
  For Windows 10 and 11, and Macs with Apple Silicon and macOS 14.2 or newer.
</p>

<p align="center">
  <a href="https://github.com/Nevectis/Nullpoint-Releases/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#set-up-your-voice-app">Set up your voice app</a> ·
  <a href="#if-something-isnt-right">Help</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/home-dark.png">
    <img src="images/home-light.png" width="820" alt="Nullpoint's Home screen: your speakers and your voice go in, the echo is removed in the middle, and your voice goes out to your apps">
  </picture>
</p>

Without a headset, your microphone picks up everything your speakers play. The people you talk to hear themselves, your game or your music. Nullpoint takes that sound out and passes your voice on to Discord, Zoom, Teams or any other voice app.

It works with the help of a **virtual cable**, a small extra program that acts as a second microphone. Nullpoint cleans up your real microphone and sends the result into the cable, and your voice app listens to the cable.

## Install

### Windows

1. Download the virtual cable [VB-CABLE](https://vb-audio.com/Cable/) (free for personal use), unpack it, run its setup as administrator and restart your PC.
2. Download the file ending in `setup.exe` from the [latest release](https://github.com/Nevectis/Nullpoint-Releases/releases/latest) and run it. Windows may warn you, because the installer isn't signed yet. If you downloaded it from this page, choose **More info**, then **Run anyway**.
3. Follow the setup. It asks for your microphone and the speakers you listen on.

### macOS

1. Download the DMG from the [latest release](https://github.com/Nevectis/Nullpoint-Releases/releases/latest). Your Mac needs Apple Silicon (M1 or newer): Nullpoint doesn't run on Intel Macs.
2. Open it, drag Nullpoint into **Applications** and start it from there.
3. Follow the setup. It helps you install the virtual cable BlackHole (free), which needs your password and a restart.
4. Allow the microphone and system audio recording when macOS asks. Nullpoint needs both: one is your voice, the other is the sound it removes.

## Set up your voice app

In the audio settings of Discord, Zoom or whatever you use, choose:

| Setting | Windows | Mac |
|---|---|---|
| Microphone | **CABLE Output** | **BlackHole 2ch** |
| Speakers | Your normal speakers | Your normal speakers |
| Echo cancellation | Off | Off |

Never choose the cable as your speakers. Then make a test call with some music playing: the other side should hear you, but not the music.

## Use it

Nullpoint works by itself from here. Closing its window keeps it running next to the clock, or in the menu bar on a Mac. By default, your microphone is only open while an app uses it.

| Shortcut | Windows | Mac |
|---|---|---|
| Mute | Ctrl+Alt+M | Control+Option+M |
| Bypass (echo removal off and on) | Ctrl+Alt+N | Control+Option+N |
| Dictate | Ctrl+Win+Space | Shift+Command+Space |

It can do more, if you like:

- **Voice:** reduce background noise and adjust how you sound.
- **Apps:** set the volume and output of each app.
- **Dictation:** hold the shortcut, speak, and your words appear where your cursor is. Speech recognition runs on your computer, after one download of 335 MB. On a Mac it also needs the **Accessibility** permission.

## Updates

Nullpoint tells you when a new version is out, and **Update** installs it. In **Settings → Updates** you can let it update by itself between calls, or turn the check off.

## If something isn't right

- **Nobody hears you.** Check that your voice app uses the cable as its microphone, and that Nullpoint is switched on and not muted.
- **Others still hear your speakers.** Check that Nullpoint has the speakers you really listen on under **Devices**. Sound from other speakers isn't removed.
- **A little echo comes through, or part of a word goes missing.** This can happen in the first seconds of a call, and when you talk over loud speakers. Turning the speakers down a little helps.
- **Your voice sounds dull or cuts out.** Turn off noise suppression in your voice app if you use Nullpoint's, so only one of them runs.
- **On a Mac, Nullpoint hears nothing.** Open **System Settings → Privacy & Security**, allow Nullpoint under **Microphone** and **Screen & System Audio Recording**, then restart it.

Still stuck? [Describe the problem here](https://github.com/Nevectis/Nullpoint-Releases/issues). Anyone can read what you post, so look through logs and diagnostics before you attach them.

## Privacy

Your sound is processed on your computer. Nullpoint never uploads or saves it, and collects no usage data. It goes online only to look for updates and to download what you ask for, such as the speech model.

## Licence

© 2026 Niels Schroeder. Nullpoint is free to use, privately and at work, and you may share the unmodified installer for free. You may not sell or modify it: [the licence](LICENSE) has the details. The open-source work inside Nullpoint and the speech model keep their own licences, and the notices are installed with it. [These recordings](echo-network-credits.txt) helped to train the echo removal: thank you to everyone who shared them.
