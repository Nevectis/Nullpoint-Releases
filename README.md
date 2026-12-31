<p align="center">
  <img src="images/app-icon.svg" width="88" height="88" alt="Nullpoint">
</p>

<h1 align="center">Nullpoint</h1>

<p align="center">
  <b>One hub for your desktop audio.</b><br>
  Type with your voice, use speakers in calls with custom state-of-the-art echo cancellation, mix and equalise each app, and shape how you sound — all on your computer.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-4d9bff?style=flat-square" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/macOS-14.2%2B%20Apple%20Silicon-4d9bff?style=flat-square" alt="macOS 14.2 or newer on Apple Silicon">
  <img src="https://img.shields.io/github/v/release/Nevectis/Nullpoint-Releases?label=latest&color=4d9bff&style=flat-square" alt="Latest release">
  <img src="https://img.shields.io/badge/licence-freeware-8fa8cf?style=flat-square" alt="Freeware licence">
</p>

<p align="center">
  <a href="https://github.com/Nevectis/Nullpoint-Releases/releases/latest"><b>Download for Windows</b></a> ·
  <a href="https://github.com/Nevectis/Nullpoint-Releases/releases/latest"><b>Download for Mac</b></a>
</p>

<p align="center">
  <a href="#dictation">Dictation</a> ·
  <a href="#custom-state-of-the-art-echo-cancellation">Echo cancellation</a> ·
  <a href="#app-mixer-and-equaliser">App mixer</a> ·
  <a href="#voice-shaping">Voice</a> ·
  <a href="#install">Install</a> ·
  <a href="#help">Help</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/home-dark.png">
    <img src="images/home-light.png" width="820" alt="Nullpoint's Home screen: speakers and your voice going in, echo removed in decibels in the centre, and clean audio going out to apps">
  </picture>
</p>

<p align="center"><sub>Screenshots use simulated audio and a sample dictation; their readings aren't measurements.</sub></p>

---

Four audio tools in one app, built in Rust for fast, efficient performance in your tray or menu bar:

| | What it does |
|---|---|
| **Dictation** | Hold a shortcut, speak, and text appears at your cursor. Offline, in 14 languages. |
| **Echo cancellation** | Our own state-of-the-art engine: use speakers in Discord, Zoom or Teams without anyone hearing themselves, your game or your music. |
| **App mixer & equaliser** | Set volume, mute, output and tone for each app on Windows and macOS. |
| **Voice shaping** | Optional low-cut, noise suppression, expander, dynamic equaliser, gain and peak limiter. |

## Dictation

Type with your voice in almost any app — no cloud, account or subscription. Turn it on under **Dictation** and download the speech model once (335 MB); after that it works offline.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/dictation.png">
    <img src="images/dictation-light.png" width="820" alt="Nullpoint's Dictation screen after typing a sentence: the ring to hold, global shortcut, last dictation with Copy, test field, speech model picker and options">
  </picture>
</p>

- **Hold to talk, tap for hands-free.** Hold **Ctrl+Win+Space** (**⇧⌘Space** on Mac), speak and let go: text appears at your cursor. Tap for hands-free, press again to finish, or hit **Esc** to cancel.
- **Keeps your speakers out of the text.** Listens after echo removal, so music and callers stay out of your text. Calls using Nullpoint's mic hear silence while you dictate (switchable).
- **14 languages, detected automatically.** Runs on your GPU or CPU; an optional **1.40 GB** model can recognise some speech better.
- **Clean text, minimal bar.** Optional clean-up removes fillers and repetitions, mid-sentence edits avoid duplicate punctuation, and a small bar shows status without stealing focus. Supports Windows administrator apps (opt-in).

<sub>Languages: Arabic, Dutch, English, French, German, Greek, Italian, Japanese, Korean, Mandarin Chinese, Polish, Portuguese, Spanish and Vietnamese.</sub>

## Custom state-of-the-art echo cancellation

Put the headset away and use your speakers in calls. We built our own echo cancellation for Nullpoint: it takes what your speakers play out of your microphone in real time, before your voice app hears it.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/echo.png">
    <img src="images/echo-light.png" width="820" alt="Nullpoint's Echo screen: live waveform before and after echo removal, status verdict, overlap tuning and engine choice">
  </picture>
</p>

- **Three stages, one engine.** A fast adaptive filter subtracts the echo, a second stage keeps learning how your room sounds, and a neural network we trained ourselves clears up most of what is left.
- **Made for talking over your speakers.** The network is trained to tell your voice from the echo, so you can speak while a caller, game or song plays.
- **On your computer.** It runs on your processor, with no cloud and no special graphics card.
- **Low latency, natural voice.** With a 48 kHz microphone, the usual kind, the default engine adds **5 ms** (about **24 ms** end-to-end on our Windows test PC; varies by app on Mac). Remembers your room between calls and passes your mic through untouched when speakers are silent or on headphones.
- **Microphone on demand.** Stays closed until an app listens, you dictate or you record yourself, so your mic indicator shows only while in use.

## App mixer and equaliser

Every app that makes sound, in one list — on Windows and macOS.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/apps.png">
    <img src="images/apps-light.png" width="820" alt="Nullpoint's Apps screen: speaker reference above, and per-app sound bars, mute, volume sliders, equaliser presets and output device pickers below">
  </picture>
</p>

- **Volume, mute and output.** Set levels, mute or route apps, with moving bars showing what plays now. Choices stay remembered across restarts and updates. Apps that choose their own output (such as Discord) are marked.
- **Per-app equaliser.** Seven presets (**Voice clarity**, **Bass boost**, **Warm**, **Pop**, **Rock**, **Concert hall**, **Late night**) or a custom curve. Presets change tone without boosting loudness, and **Compare** plays the original. Each output keeps its own, so your headphones never play the curve you chose for your speakers. *(Windows needs a spare playback device below the list.)*
- **Unified Mac volume keys.** Volume keys adjust every active output together while keeping their balance. *On Mac, adjusted apps play about 0.08 s later with macOS's purple recording dot; apps using your mic keep their own volume.*

## Voice shaping

Optional microphone processing after echo removal — never affects cancellation, and every stage starts off.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/voice.png">
    <img src="images/voice-light.png" width="820" alt="Nullpoint's Voice screen with the equaliser open over a live spectrum">
  </picture>
</p>

- **Low-cut filter** removes desk rumble and hum.
- **Noise suppression** lowers steady background noise with RNNoise, or NVIDIA RTX on supported Windows PCs (NVIDIA Audio Effects runtime installed separately).
- **Expander** quiets room noise between words.
- **Equaliser** gives up to 10 bands over a live spectrum. Peaks and shelves can stay fixed or move dynamically, for example to soften sharp “s” sounds. High cuts roll off the treble.
- **Gain & peak limiter** set the level apps receive and hold it below a ceiling.

## Install

To send clean voice into voice apps, Nullpoint uses a free **virtual audio cable** acting as a second microphone.

### Windows

1. Download [VB-CABLE](https://vb-audio.com/Cable/) (free for personal use), unpack it, run setup as administrator and restart Windows.
2. Run the file ending in `setup.exe` from the [latest release](https://github.com/Nevectis/Nullpoint-Releases/releases/latest). The installer isn't signed yet; if you downloaded it from this page, choose **More info → Run anyway**.
3. Follow setup to pick your microphone and speakers.

### macOS

1. Download the DMG from the [latest release](https://github.com/Nevectis/Nullpoint-Releases/releases/latest) (**macOS 14.2+** on **Apple Silicon**; no Intel Macs).
2. Drag **Nullpoint** to **Applications** and open it (signed and notarised by Apple).
3. Follow setup — Nullpoint can download, verify and open [BlackHole 2ch](https://existential.audio/blackhole/) for you (needs your password and a restart).
4. Allow **Microphone**, **Screen & System Audio Recording**, and **Accessibility** (for dictation and Mac volume keys).

### Set up your voice app

In your voice app's audio settings (**Devices** has checklists for Discord, Zoom and microphone software):

| Setting | Windows | Mac |
|---|---|---|
| Microphone | **CABLE Output** | **BlackHole 2ch** |
| Speakers | Your normal speakers | Your normal speakers |
| Echo cancellation | Off | Off |
| Noise suppression (e.g. Krisp) | Off while Nullpoint's is on | Off while Nullpoint's is on |

Never choose the virtual cable as your speakers.

## Shortcuts and updates

Closing the window leaves Nullpoint in your tray or menu bar; **Quit** in its menu stops it. Change shortcuts in **Settings → Shortcuts**.

| Action | Windows | Mac |
|---|---|---|
| Dictate (hold or tap) | `Ctrl` + `Win` + `Space` | `⇧` + `⌘` + `Space` |
| Mute microphone | `Ctrl` + `Alt` + `M` | `⌃` + `⌥` + `M` |
| Bypass echo removal | `Ctrl` + `Alt` + `N` | `⌃` + `⌥` + `N` |

Nullpoint notifies you when a signed update is ready; **Settings → Updates** can switch to automatic updates between calls or off.

## Help

Found a problem? **Settings → About → Report a problem** opens the [issues page](https://github.com/Nevectis/Nullpoint-Releases/issues).

- **Nobody hears you.** Check your voice app uses the virtual cable as its microphone and Nullpoint is on and unmuted.
- **Others still hear your speakers.** Check under **Devices** that Nullpoint listens to the speakers you actually hear.
- **Slight echo or clipped word starts.** Can happen in the first moments of a call or over loud speakers; turning speakers down helps.
- **Voice sounds dull or cuts out.** Turn off your voice app's noise suppression while Nullpoint's is on.
- **Mac hears nothing or doesn't type.** Allow Nullpoint under **System Settings → Privacy & Security** (**Microphone**, **Screen & System Audio Recording**, **Accessibility**), then restart it.

Still stuck? [Open an issue](https://github.com/Nevectis/Nullpoint-Releases/issues) (public — review logs and diagnostics before attaching them).

## Privacy and licence

Everything runs on your computer. Nullpoint never uploads or saves audio, keeps no dictated text on disk, and collects no telemetry; it goes online only for signed updates and downloads you ask for (speech models or BlackHole 2ch).

© 2026 Niels Schroeder. Freeware for personal and commercial use; you may share the unmodified installer for free, but not sell or modify it ([full licence](LICENSE)). Third-party components and speech models keep their own licences; component notices are installed with the app. [Recordings that helped train echo removal](echo-network-credits.txt).

Nullpoint is free. If it solved a problem for you, a contribution on [Ko-fi](https://ko-fi.com/nevectis) helps keep it going.
