<p align="center">
  <img src="images/app-icon.svg" width="96" height="96" alt="">
</p>

<h1 align="center">Nullpoint</h1>

<p align="center">
  <b>Use your speakers in calls without the other side hearing them.</b><br>
  Nullpoint removes what your speakers play from your microphone before Discord, Zoom or Teams receive it.<br>
  It runs on your computer, in real time.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-4d9bff?style=flat-square" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/macOS-14.2%2B-4d9bff?style=flat-square" alt="macOS 14.2 or newer">
  <img src="https://img.shields.io/badge/licence-MIT-8fa8cf?style=flat-square" alt="MIT licence">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/home-dark.png">
    <img src="images/home-light.png" width="820" alt="Nullpoint's Home screen: speakers and voice going in, the echo removed in decibels in the centre, your voice going out to apps, with Bypass and Mute below">
  </picture>
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#install-and-set-up">Install</a> ·
  <a href="#using-nullpoint">Using it</a> ·
  <a href="#dictation">Dictation</a> ·
  <a href="#good-to-know">Good to know</a>
</p>

---

With speakers instead of a headset, your microphone hears everything they play: the people you talk to hear themselves, your game or your music coming back. Nullpoint sits between your microphone and your voice apps and takes that echo out, while your voice passes through.

## How it works

<p align="center">
  <img src="images/how-it-works.svg" width="100%" alt="Diagram: the speakers' loopback copy is aligned and used as the reference to remove the echo from the raw microphone; after optional voice processing the clean signal goes through a virtual cable to the voice app, which uses it as its microphone">
</p>

1. **It listens to your speakers.** A copy of what the selected speakers play (WASAPI loopback on Windows, a Core Audio process tap on macOS) is the reference: everything that could come back as echo.
2. **It lines the two up.** Speakers and microphone run on separate clocks and buffers. Nullpoint finds where the echo sits relative to the reference and follows the drift between the devices by adjusting the speaker signal, never your microphone.
3. **It removes the echo.** A fast adaptive filter, and a solver that keeps measuring how your room sounds, subtract the echo. A small neural network on your processor then takes out what is left and tells it apart from your voice, also while both sides talk.
4. **It hands your voice on.** After optional voice processing, the result goes into a virtual audio cable, and your voice app records from the cable's other end as its microphone.

When the speakers are silent, in bypass, on headphones or without a speaker signal, the processing passes your microphone's samples through unchanged. On the way out they still cross into the cable's clock through a resampler.

## Highlights

- **Low latency.** The default engine, Nullpoint LL, adds 5 ms at 48 kHz with the usual 10 ms device periods; the Echo page shows the figure for your devices. WebRTC AEC3 (9 ms) and Passthrough are alternatives, as is Windows Voice Clarity on devices that support it.
- **The microphone is open only during calls.** By default Nullpoint keeps the microphone closed until an app records from the virtual cable, opens it within a fraction of a second, and closes it 5 s after the call. The system's microphone indicator shows only while you are in a call.
- **Calls start learned.** When an app opens the microphone while your speakers play, Nullpoint holds the first 0.5 s back, learns the echo from it and then plays it, so your first words get through while the other side talks. It does the same, without holding anything back, when the speakers play again after a pause and the echo has moved. What it learned about your devices and your room is kept between calls and used where it still fits.
- **Optional voice processing.** Low-cut filter, RNNoise or NVIDIA RTX noise suppression, expander, equaliser and gain run after echo removal and never change it. All are off by default.
- **Changes are smooth.** Engines and voice processing switch during a call with short crossfades, timed for a pause in your speech where possible.
- **Each app at its own volume (Windows).** Turn an app down, mute it or send it to another output without leaving Nullpoint. Echo removal keeps working, because it hears what the speakers really play.
- **Dictation.** Hold a shortcut, speak, and the text appears where your cursor is. Speech recognition runs on your computer, hears your voice after echo removal, and your call hears silence meanwhile.
- **Out of your way.** It lives in the tray (the menu bar on macOS), with global shortcuts for bypass and mute, start at login, notifications and light and dark themes.
- **Private.** Everything runs locally. There is no telemetry and no audio upload, and the app never saves audio.
- **Signed updates.** If you choose, Nullpoint installs new versions by itself between calls. It installs only versions signed with its release key and never goes back to an older one.

## Install and set up

Nullpoint needs a virtual audio cable: [VB-CABLE](https://vb-audio.com/Cable/) on Windows, BlackHole 2ch or VB-CABLE for macOS on a Mac. Neither is bundled. Installers are published on the [Releases page](https://github.com/Nevectis/Nullpoint-Releases/releases).

### Windows

1. **Install VB-CABLE.** Extract the [VB-CABLE download](https://vb-audio.com/Cable/), run its setup as administrator and restart Windows.
2. **Install Nullpoint.** Run `Nullpoint_<version>_x64-setup.exe`; it installs for your Windows user. The installer is unsigned, so Windows may warn you; only use an installer from a source you trust.
3. **Pick your devices.** Setup asks for your physical microphone and the speakers you listen on, and uses **CABLE Input** as the virtual microphone; **Devices** changes all three. If the cable's endpoints are disabled, enable them in Windows sound settings.
4. **Point your voice app at the cable.** Nullpoint writes to **CABLE Input**; your voice app records from **CABLE Output**:

   | In your voice app | Choose |
   |---|---|
   | Microphone (input device) | **CABLE Output** |
   | Speakers (output device) | the speakers Nullpoint listens to, never CABLE Input |
   | Echo cancellation | Off |
   | Noise suppression (Discord's Krisp) | Off while Nullpoint's noise suppression is on |

5. **Try it.** In a call or your voice app's microphone test, at your normal listening volume, the other side should hear you but not what your speakers play.

Closing the window leaves Nullpoint in the tray; **Quit** in the tray menu stops it. **Ctrl+Alt+N** toggles bypass and **Ctrl+Alt+M** mute; both can be changed in Settings. With [dictation](#dictation) on, **Ctrl+Win+Space** dictates. **Start at login** can wait up to 300 s for audio devices that appear late. Nullpoint updates itself as described under [Updates](#updates); running a newer installer over the old one also works, and your settings stay.

### macOS

Nullpoint needs macOS 14.2 or newer, on Apple Silicon or Intel.

1. **Download the DMG** for your Mac: **aarch64** for Apple Silicon (M-series), **x64** for Intel. Drag **Nullpoint.app** to **Applications** before opening it.
2. **Open it.** Releases are signed with an Apple Developer ID and notarised by Apple. macOS asks once whether to open an app from the internet: choose **Open**.
3. **Install a virtual cable.** When Nullpoint finds none, its setup, **Devices** screen and warning offer **Install BlackHole 2ch**: Nullpoint downloads Existential Audio's official [BlackHole 2ch](https://existential.audio/blackhole/) 0.7.1 installer, checks its SHA-256 checksum and Developer ID signature, and opens it in macOS Installer, which asks for your administrator password and then for a restart. If the download or a check fails, Nullpoint offers BlackHole's website instead. You can also install BlackHole 2ch or [VB-CABLE for macOS](https://vb-audio.com/Cable/) yourself. Keep macOS's and your voice app's playback on your physical speakers, never on the cable.
4. **Pick your devices.** In Nullpoint, select your physical microphone, the speakers you listen on, and the cable as the virtual microphone. In your voice app, select the same cable as the microphone (BlackHole uses **BlackHole 2ch** for both ends).
5. **Allow access.** Allow microphone and system-audio recording when macOS asks. If either was denied, Nullpoint shows **Open privacy settings**: allow Nullpoint under **Microphone** or **Screen & System Audio Recording**, then quit and reopen it. For RNNoise, set the microphone to **48000 Hz** in **Audio MIDI Setup**; Nullpoint never changes device formats itself.

**On a Mac,** the shortcuts are **Control+Option+N** (bypass), **Control+Option+M** (mute) and **⇧⌘Space** (dictation). Dictation needs **Accessibility** permission to type into other apps (System Settings → Privacy & Security → Accessibility); the Dictation screen asks while it is missing. The volume keys need it too. Nullpoint has a Dock icon only while its window is open; closing the window leaves it in the menu bar, whose icon shows the status colour. **Start at login** registers the copy in Applications; run from the DMG or from a quarantined download, Nullpoint asks you to move the app first. Settings and logs live in `~/Library/Application Support/Nullpoint/`.

**What differs from Windows**

- Windows Voice Clarity, NVIDIA noise removal, Wave Link advice and the administrator override for dictation depend on Windows and aren't available.
- While it waits for a call, Nullpoint doesn't listen to the speakers, because macOS would show its purple recording dot the whole time ([Apple](https://support.apple.com/en-bn/guide/mac-help/mchl50f94f8f/mac)). A call that opens while the speakers play stays silent until the first echo of sound Nullpoint has heard can arrive: for 0.06 s, or longer if your speakers' delay is longer (at most 0.25 s).
- After you change the speaker volume, Nullpoint may need a moment to readapt, because macOS hands it the sound before the volume control.
- The level meter in **System Settings → Sound** doesn't open your microphone. It moves only while an app records from the virtual cable.
- If you change the Mac's input during a call, macOS can go on naming the virtual cable for that app. The microphone then closes when the call ends.
- Dictation types into text fields through Accessibility, or pastes with ⌘V where that isn't possible. It refuses to type while an app has turned on secure keyboard entry (Terminal and iTerm2 do at a password prompt, or for good when you choose **Secure Keyboard Entry**).
- Echo removal has run on one Mac so far (MacBook Air M2, macOS 15.7.4, built-in speakers and microphone, noise at a low volume), not in a real call. Bluetooth hasn't been tried. The figures in this README come from Windows unless they say otherwise. Protected audio may not be capturable; Nullpoint leaves an app alone until it has heard it once.

### Updates

Setup asks whether Nullpoint should update itself; **Settings → Updates** changes the choice at any time:

- **Automatic.** Nullpoint looks for a new version 15 s after it starts and then every 24 h (30 min after a failed attempt), downloads it and checks it. It installs it while no app records from the virtual microphone (Home shows **Standby**), no dictation or speech model download runs and its window is closed, or when you quit Nullpoint. Calls, dictations and model downloads are never interrupted. On Windows the installer runs without a window and without an administrator prompt, Nullpoint restarts in the tray without waiting for its startup delay, and, with notifications on, a notification names the new version. With **Use the microphone only while an app listens** off, Nullpoint is never on Standby, so it installs updates when you quit it. A card in the bottom right corner offers **Restart now** while an update waits.
- **Notify me** (the default). Nullpoint looks for new versions in the same rhythm and shows a card in the bottom right corner of its window. **Update** installs at once: Nullpoint restarts and your microphone pauses for a few seconds. **Later** hides the card until Nullpoint starts again; Settings still offers the update.
- **Off.** Nullpoint never looks for updates by itself. **Check now** in Settings looks once.

How updates stay safe:

- Nullpoint reads only `https://github.com/Nevectis/Nullpoint-Releases/releases/latest/download/latest.json` and downloads only from that repository's release of the announced version, over HTTPS at every step, redirects included. Any other address is refused.
- Every download must carry an Ed25519 (minisign) signature from Nullpoint's release key, whose public half is built into the app, and the signature must name the version being installed. Nullpoint installs only versions strictly newer than its own: never an older or equal one, and never a prerelease over a stable release. Downloads larger than 256 MiB are refused. Anything that fails a check is discarded and nothing is installed.
- The check sends no version, device or account information: GitHub sees your IP address and the generic user agent `tauri-plugin-updater/<version>`. The window itself can't reach the network or the updater; the app's own process does all of it.
- The simulator (`--sim`) and development builds never look for updates, and a build without the release public key can't update itself; Settings says which applies.
- The update check reads the latest public release without signing in.

On a Mac, macOS ties the microphone, Screen & System Audio Recording and Accessibility permissions to Nullpoint's Developer ID, so a release updates in place like on Windows. The first signed version asks for these permissions once more if you used an earlier build. A copy you built yourself has no Developer ID and would lose its permissions without warning if it replaced itself. It downloads the release's disk image (DMG) instead, checks its signature like any other update and opens it; you drag Nullpoint into Applications. So does a copy that runs from outside a permanent folder.

## Using Nullpoint

The title bar switches between seven screens and always shows the status, the added latency and the switch that turns Nullpoint on and off. The screens say little: rest the pointer on something, or reach it with the keyboard, to see what it does. The ring and the graphs show your own sound as it is measured, and everything rests while audio is closed.

- **Home** is one picture of the signal: what the speakers play and your voice going in, your voice going out, and how much echo is being removed. Anything that needs your attention appears at the top, one item at a time, with its fix.
- **Devices** shows the way from your microphone and speakers through Nullpoint into your voice app, with live levels; click a device to choose another. Below are the settings your voice app needs and the state of the virtual cable.
- **Apps** lists the apps with sound: their volume, mute and output (see [App volumes and outputs](#app-volumes-and-outputs)).
- **Echo** says whether others hear your speakers, shows the last seconds before and after echo removal, and picks and tunes the canceller.
- **Voice** holds the voice processing chain in signal order. Changes apply as you adjust.
- **Dictation** shows whether dictation is ready or listening, your shortcut, the last dictation with **Copy**, a field to try it in, the speech model and all options. Hold the ring to talk without the shortcut.
- **Settings** holds the theme, start-up, shortcuts, the volume keys on a Mac, privacy options, diagnostics export and updates.

<table>
  <tr>
    <td width="50%"><img src="images/setup.png" alt="First-run setup: the virtual cable step"></td>
    <td width="50%"><img src="images/devices.png" alt="Devices screen: speakers and microphone lead into the ring, the virtual microphone and the voice app follow, with recommended settings and cable checks below"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Setup</b> walks you through the cable, your devices, your voice apps and updates</sub></td>
    <td align="center"><sub><b>Devices</b> shows what runs where, and what to pick in your voice app</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/echo.png" alt="Echo screen: the last seconds of the microphone above and of what apps received below, whether others hear the speakers, and the engine choice"></td>
    <td width="50%"><img src="images/voice.png" alt="Voice screen: the chain from low-cut to gain with the equaliser open over the live spectrum"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Echo</b>: what went in, what came out, engine and tuning</sub></td>
    <td align="center"><sub><b>Voice</b>: processing after the canceller, in signal order</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/dictation.png" alt="Dictation screen while listening: the ring to hold, the shortcut, the last dictation with Copy, a field to try it in, the speech model and the options"></td>
    <td width="50%"><img src="images/settings.png" alt="Settings screen: pages along the ring, with the theme, the language and notifications open"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Dictation</b> types what you say into the app in front</sub></td>
    <td align="center"><sub><b>Settings</b>: theme, start-up, shortcuts, privacy and updates</sub></td>
  </tr>
</table>

<sub>The screenshots show the interface running on simulated audio, with a sample dictation; the readings in them are not measurements.</sub>

### App volumes and outputs

**Apps** shows every app that has sound open, those that are playing first, and below them the ones you adjusted that aren't running. You can set each app's volume, mute it and choose its output, on Windows and on a Mac. An app you don't adjust is never touched.

- **On Windows it is Windows' own volume.** The slider is the one in Windows' volume mixer, so it adds no delay, and a change made there shows here too. Nullpoint also remembers it, because Windows forgets it when an app updates into a new folder or moves to another output. Volumes and outputs stay when you quit Nullpoint.
- **On a Mac, Nullpoint plays the app for you.** macOS has no volume per app, so Nullpoint silences the app and plays its sound again, at your volume and on your output. That sound arrives about 0.08 s later, or 0.06 s on wired headphones, and macOS shows its purple recording dot while it plays. A muted app costs neither. When Nullpoint quits, every app is back to normal within a moment.
- **On a Mac, an app that uses the microphone plays at its own volume.** Otherwise its own echo removal would fail. Its volume returns at the next pause after the call. While macOS records the screen, all apps play at their own volume, or the recording would hold them twice.
- **On a Mac, the volume keys turn all of it.** While something plays on more than your Mac's usual output, one press moves every output that plays, and the usual one with them. They keep their balance, reach silence together, and a small display shows each of them. While only the usual output plays, macOS handles the keys as always. Nullpoint needs **Accessibility** permission for this; the switch is in **Settings → Shortcuts**. Most monitors don't let macOS change their volume. There the keys turn the apps you adjust in Nullpoint, for example those you sent to that monitor; other apps on it keep their volume.
- **Not every app moves on Windows.** Windows only tells an app that its output changed. Some move at once, some after a restart, and apps with an output setting of their own, such as Discord, keep that. The row says which.
- **Other speakers can cause echo.** Nullpoint listens to one output. An app that plays on other speakers is marked, and a warning offers to move it back or to listen there instead. Headphones are no problem.
- **An app can't be sent to the virtual cable,** because everyone in your call would hear it. That includes **Default** while the cable is Windows' default output.
- **An unplugged output** is shown as missing. The app plays on the default output until it is back.
- **Limits:** programs that take a device for themselves (exclusive mode) ignore the volume. All tabs of a browser share one volume, and so do all programs that run inside a shared host such as WebView2 or Java.
- **Reset** undoes what Nullpoint adjusted: 100 %, not muted, the default output. What you chose in Windows yourself stays. Uninstalling Nullpoint also removes its mutes and outputs, but leaves the volumes. An app that is closed at that moment may keep its output until Windows restarts.

### Voice processing

**Voice** shapes your voice after echo removal. Everything is off by default. None of it feeds back into the canceller, its reference or the gate, so echo removal is the same with it on or off; simulator tests check that bit for bit.

```text
echo removal ─► low-cut ─► noise suppression ─► expander ─► equaliser ─► gain ─► apps
```

| Stage | Added delay | What it does |
|---|---|---|
| Low-cut filter | none | Butterworth high-pass, 20–400 Hz, 12 or 24 dB per octave |
| Noise suppression: RNNoise | 10 ms (20 ms when the capture period isn't a multiple of 10 ms) | Runs on the processor; removes steady noise such as fans, but little broadband hiss |
| Noise suppression: NVIDIA RTX | 10 ms hand-off plus the model's own delay, shown on Voice | Runs on an NVIDIA RTX graphics card; removes far more noise than RNNoise |
| Expander | none | Turns quiet sounds below a threshold down further, with peak or RMS detection (RMS works like OBS's expander) |
| Equaliser | none | 1 to 10 bands, each a peak, low shelf or high shelf, −18 to +18 dB |
| Gain | none | −24 to +24 dB |

- Both noise suppressors need a 48 kHz microphone, because Nullpoint never resamples the microphone. NVIDIA's needs NVIDIA's Audio Effects runtime, which you install yourself from [NVIDIA's Broadcast SDK resources page](https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-sdk/resources/); Nullpoint ships no NVIDIA files. If its results keep arriving late or the runtime fails, Nullpoint switches it off, tells you and offers **Try again**.
- Turn off your voice app's noise suppression (Discord's Krisp) while Nullpoint's is on, so two suppressors don't run one after the other.
- Boosts can push your voice towards full scale. **Gain** shows the output's loudest moments and counts samples over full scale, and the equaliser warns when a boost brings your voice close to it. There is no automatic limiter.
- Click the value next to any slider to type one, and double-click a slider to bring its usual value back. Either `.` or `,` works as the decimal separator; the equaliser takes `1.21k`, and the ratio takes OBS's `3.5:1`.

### Dictation

**Dictation** types what you say into the app in front. Speech recognition runs locally on your computer with [Cohere Transcribe 2 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) (`Q4_K_M`, 335 MB, default) or [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) (`Q4_K_M`, 1.40 GB, accuracy varies by language), running natively through [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) and [ggml](https://github.com/ggml-org/ggml) with no Python or CUDA required. Both models detect 14 languages (Arabic, Dutch, English, French, German, Greek, Italian, Japanese, Korean, Mandarin Chinese, Polish, Portuguese, Spanish and Vietnamese) and run on Vulkan (Windows GPUs), Metal (Apple Silicon) or CPU (Windows and Intel Macs), falling back to CPU automatically if GPU initialisation fails.

Turn dictation on in **Dictation**, choose a speech model, and download it once from Hugging Face. Nullpoint verifies its SHA-256 checksum. Speech recognition uses local audio only. Finish or cancel the current dictation and wait for any model download or check before switching models. The bin next to the selected model deletes only that model's files.

- **Hold to talk, tap for hands-free.** Hold **Ctrl+Win+Space** (**⇧⌘Space** on a Mac) while you speak and let go: the text appears where your cursor is. A press shorter than 300 ms starts hands-free dictation instead; press the shortcut again to finish. **Esc** cancels. A dictation stops after 10 minutes. Holding or tapping the ring on the Dictation screen does the same and types into the field below it. Click the shortcut to record another; **Backspace** while recording brings the usual one back.
- **What it hears.** Your microphone after echo removal, also in bypass, so what your speakers play stays out of the text. Dictation opens the microphone when you press the shortcut, from standby too.
- **The dictation bar.** A small bar at the bottom or top of the screen under the pointer shows when Nullpoint listens and recognises. It never takes focus and disappears before the text is typed. Even with the main window closed, the bar stays loaded for the next shortcut. Its animations stop while it is hidden.
- **Your call hears silence.** Apps that record from Nullpoint's virtual microphone hear silence from the press until the recording ends; your speakers keep playing. Apps that record your physical microphone directly still hear you. **Silence apps while dictating** switches this off.
- **Clean up text.** Asks the speech model to remove fillers and repetitions. Turn this off for a verbatim transcript. **Continue sentences when inserting mid-text** leaves a full stop, question mark or exclamation mark off the end of the dictation when the text after the cursor already starts with the same mark.
- **The shortcut.** Modifiers and one key, or a function key alone. Shift can't be the only modifier, since that would take the key away from typing. On Windows, recording stores the key your keyboard layout gives, so the shortcut is the key you pressed on any layout.
- **Administrator apps on Windows.** The override starts off. On the **Dictation** screen, turn on **Dictate into administrator apps**, choose **Enable override**, then approve the Windows prompt. Only a separate shortcut and typing helper runs as administrator. Cancelling either prompt leaves the override off. Turning the switch or dictation off, or quitting Nullpoint, ends the override. Closing the window to the tray keeps it on. macOS uses Accessibility permission instead.
- **Typing with the override.** Use the physical shortcut in the administrator app and keep the same text field focused. The helper checks the field again before typing. It types Unicode text directly, replaces line breaks with spaces and never pastes into an administrator app. Some apps ignore this kind of typing or cannot identify the focused field. Nullpoint will ask you to copy the text if it can’t verify the destination. Check the text before pressing Enter, especially in a terminal.
- **Check the destination.** Keep the same field focused until typing finishes. Nullpoint refuses known password fields, secure Windows prompts and a missing target snapshot. Apps differ in what they expose to Accessibility or UI Automation. A field recreated during recognition can require **Copy** even if it looks unchanged. In a recognised terminal, Nullpoint replaces line breaks and control characters with spaces. Check the result before pressing Enter, particularly in embedded terminals that look like editors to the operating system.
- **Copy and paste.** Use **Copy** on the Dictation screen or **Copy last dictation** in the tray or menu bar if insertion fails. Check for partial text before retrying. Very quiet short replies with some evidence of speech are offered for review and copying. Sounds such as sneezes can produce words. Windows normally types up to 64 UTF-16 code units directly. Longer text and some applications use a temporary paste. macOS prefers Accessibility where supported. A paste needs a restorable clipboard or pasteboard snapshot of at most 32 MiB. Nullpoint requests transient handling and attempts to restore the previous contents after 800–1,000 ms if they still belong to that paste. During this interval other apps may read the text. A new copy takes priority. Clipboard managers and slow applications can affect the result.
- **Memory and speed.** At startup Nullpoint loads and warms the selected model. If unused, it releases the weights after warm-up. With a three-key shortcut, pressing both modifiers can start reloading the model. Only the full shortcut starts dictation. If you release the modifiers or leave the shortcut unfinished for 2 s, Nullpoint releases a model loaded just for that shortcut as soon as the load finishes. After dictation, the model unloads after 2 min idle. Driver caches, available memory and other GPU activity affect the delay. Short dictations under 15 s normally use one pass without word timestamps. For longer speech, Nullpoint processes overlapping 15 s windows. When alignment becomes unreliable it can decode completed sections again while you speak. A late problem or a busy decoder can still leave more work after release. Set `NULLPOINT_NANO_BACKEND=cpu` before starting Nullpoint to force the processor.
- **Music when dictation starts.** A dictation that opens audio from standby gets your voice at once, so the echo canceller starts largely unlearned and learns from the first 0.5 s while you already speak. In replays of the development PC's recordings (`np-cli transcribe`), neither far-end speech nor music reached the text, also when audio opened during playback. Very loud music masked the speaker's own words in the raw microphone as much as after echo removal, so dictation misheard or missed them either way.

## Good to know

- **No echo canceller is perfect.** While both sides talk, a little echo can pass or a little of your voice can be lost. Gated microphones, strong speaker coupling, distortion, reverberation and sudden level changes are the hard cases. Check with a call or a recording on your own setup.
- **The first moments of a call.** With the microphone on demand, every call opens audio afresh. If the speakers are playing then, Nullpoint holds the first 0.5 s back and learns from it before the other side hears anything. That delay is made up in your pauses, within 12 s at most. In replays of the development PC's recordings, a voice talking from the first word lost 1.1 dB over its first 0.5 s, against 3.4 dB in version 0.7.0, and 0.1 dB when it started 0.3 s in. In bypass and with Nullpoint switched off nothing is held back. While no app has the speakers open, nothing is held back on Windows. If an app keeps them open without playing anything, and always on a Mac, Nullpoint first listens for up to 0.06 s whether they play. When the speakers are much louder than in earlier calls, a little echo can still pass or the start of a word can be trimmed in the first seconds.
- **Feed Nullpoint your physical microphone**, not a mix with game or system audio. Compression, expanders or noise removal before Nullpoint make the echo harder to tell apart from your voice; apply them after it (its own voice processing already runs after the canceller).
- **Wave Link users:** add **CABLE Output** as an input, apply your effects there, send only that input to a dedicated mix and select that mix in your voice app. Never send a mix containing your microphone to the speakers Nullpoint listens to. Nullpoint reads Wave Link's settings for advice and never edits them.
- **Apps that always record from the cable**, such as Wave Link with CABLE Output as an input or OBS with it as a source, keep the microphone open. So does anything Nullpoint can't see, such as no virtual cable being selected or a system that doesn't say who records. **Settings → Privacy → Use the microphone only while an app listens** switches the on-demand behaviour off, and with it remembering the room between calls.
- **On Windows, Nullpoint listens to the speakers, never the microphone, while it waits for a call.** That lets a call start already knowing what just played. On the development PC, 10 s of it left no entry in Windows' record of which apps used the microphone.
- **If echo removal fails, others hear less of you, not your speakers.** An independent suppressor takes over at once and turns your voice down while the speakers play. Nullpoint rebuilds the echo engine from the last seconds of audio, usually within a second, and keeps trying if that fails. If it loses the speakers' sound, it turns your microphone down and reconnects. After 2 s without that sound it lets your voice through and warns you, because an echo can pass from then on.
- **One output is the reference.** Nullpoint removes what the selected speakers play; sound sent to another output isn't removed. If an app keeps playing on other speakers, Home names the app and the output. Mixers such as Wave Link and headphones don't count. On a Mac, Nullpoint listens to that output for a moment first, because macOS doesn't say whether an app is audible. **Pass through when the output is headphones** skips echo removal on headphones.
- **Mute** sends silence from the next audio block (about 10 ms), also in place of audio Nullpoint has still queued; only what the virtual microphone's device has already taken still plays.
- **Added latency** in the title bar and on Echo is an estimate up to the virtual microphone's queue. The cable and your voice app add their own buffering. It is up to 0.5 s higher in the first seconds of a call that opens while the speakers play. On a Mac it depends on what plays through your speakers, because macOS hands some apps' sound over late and your voice has to wait for it: about 21 ms with most apps, 31 ms with Chrome and up to 100 ms with Safari.
- **A clipping microphone** is reported on Home and Devices when it keeps reaching full scale. Only less gain on the microphone helps; Nullpoint has no limiter, which would add delay and change your voice.

## Privacy and files

Processing stays on your computer. There is no telemetry and no audio upload, and the app never saves audio. Nullpoint connects to the network to look for and download [updates](#updates) as chosen in Settings, and to download the speech model or, on a Mac, BlackHole 2ch when you ask. A diagnostics export (Settings → Privacy → Export diagnostics) contains settings, device information, the live state, timing and logs, and no audio or dictated text; review it before sharing it.

Nullpoint keeps its files in `%APPDATA%\Nullpoint` on Windows and `~/Library/Application Support/Nullpoint` on macOS:

| File | Contents |
|---|---|
| `config.json` | Devices, engine, per-microphone profiles and app preferences |
| `clock-steps.json` | Steps found in each device's timestamps, so audio that opens again starts with them |
| `mixer-ledger.json` | Windows: what Nullpoint changed for the apps you adjusted, with their paths, so a reset or uninstalling can undo it. Never part of a diagnostics export |
| `mixer-proven.txt` | macOS: which of the apps you adjusted Nullpoint has been able to hear, so it can silence them before their first sound. Never part of a diagnostics export |
| `warm-start.json` | Per microphone and speakers: the reference margin and how loud the echo gets, so a call doesn't start from nothing |
| `echo-memory/` | With **Use the microphone only while an app listens** on: one file of about 120 KB per microphone, channel and speakers, holding the echo path and the levels learned on top of it; no audio. Deleted when the setting is switched off, and nothing is kept while it is off |
| `logs/` | Logs cover up to seven UTC days, 16 MiB per file and 64 MiB in total. They record starts, stops, device changes, audio openings and closings, and problems such as dropouts or late speaker audio |
| `diagnostics/` | Exported diagnostics ZIP files |

The speech models are kept under `%LOCALAPPDATA%\Nullpoint\models\` on Windows and `~/Library/Application Support/Nullpoint/models/` on macOS (`cohere-transcribe-2.0-nano-q4km/`, 335 MB, and `cohere-transcribe-2.0-q4km/`, 1.40 GB). Dictation keeps no audio and no text on disk. The last dictation stays in memory until Nullpoint quits.

Earlier versions kept an Echo Test history (`echo-tests.json`) and recordings (`recordings/`), and dictated with NVIDIA's Parakeet, whose `parakeet-unified-en-0.6b-int8` folder (663 MB) sits beside the speech model's. This version neither reads nor writes them; delete them if they are still there.

### Reading a dictation log

Open the latest `nullpoint.YYYY-MM-DD.log` in `%APPDATA%\Nullpoint\logs\` on Windows or `~/Library/Application Support/Nullpoint/logs/` on macOS. When a day spans several files, the next is `nullpoint.YYYY-MM-DD.00000001.log` and the highest number is the newest. Find the `dictation outcome=` line by its UTC timestamp, then search for its full `dictation_id` to see the phases together. Overlapping dictations have separate, fixed-width IDs. Diagnostics include these logs, which can name the receiving app and record character counts, clipboard format numbers and sizes. They exclude audio, dictated words, field contents and clipboard contents.

- **Missing start or result.** Find `phase="input"` near the shortcut press. If the worker could not take the request, `input-ignored` gives the reason before an ID is assigned. If dictation stops during a session, look for `abandoned` and its cause, such as a model load failure or dictation being switched off.
- **Recording.** Follow the shortcut press or start command, first audio, speech detection, release and capture end. The speech timings estimate activity from the signal level in 20 ms frames. Pauses are excluded from `speech_ms`. A quiet voice may fall below the threshold and other sounds may cross it. On worker events, `lag_us` measures the delay from the event to the log in microseconds.
- **Recognition.** Check the model state and match each queued job to its start and end by `seq`. Jobs can run while you speak. The summary's `decode_ms` adds up decoding across jobs. Use `recognition_after_release_ms` for the wait after you finish, including the microphone tail and time spent in the queue.
- **Insertion.** Check the target, inspection time and `insert-attempt` policy. A change of method produces `insert-fallback` with the failed method, cause, elapsed time and next method, even if the retry succeeds. For example, `snapshot-size-limit` means saving the previous clipboard would exceed 32 MiB. Look for `insert-failed` if a method or focus check stopped insertion. The service records its result in `insert-end`. A successful paste can have a later `clipboard-restore` line after the outcome.
- **Windows.** Short text can go straight to typing. For long text, check `restore_wait_us` and `open_us` separately, then the snapshot time. If Nullpoint types in batches, `typing-end` separates focus checks from sending keys. Administrator windows use typing only. For those, the main app times the helper's replies from the start of the attempt to `admin-typing` and to `insert-sent` or `insert-failed`. The helper's internal batch timings stay outside the log.
- **Visible delay.** `typing_ms` includes the insertion attempts and `release_to_inserted_ms` measures the total wait until Nullpoint finishes sending input. The receiving app can take longer to display it. Nullpoint cannot time that last step.

## Licence

[MIT](LICENSE) © 2026 Niels Schroeder.

Noise suppression includes RNNoise (Xiph.Org Foundation, Jean-Marc Valin, Mozilla), ported from [nnnoiseless](https://github.com/jneem/nnnoiseless) by Joe Neeman, under the BSD 3-Clause licence. Its notice, like every other, is in the `THIRD-PARTY-NOTICES.txt` installed with Nullpoint. The WebRTC AEC3 engine is [sonora](https://github.com/dignifiedquire/sonora) (The WebRTC Project Authors, Arun Raghavan, dignifiedquire), also under the BSD 3-Clause licence. Titles and readings in the interface use the Sora typeface (The Sora Project Authors) under the SIL Open Font License 1.1, bundled from the `@fontsource-variable/sora` package. The NVIDIA Audio Effects runtime is NVIDIA's software under NVIDIA's licence terms; Nullpoint doesn't distribute it.

The echo removal's network was trained on the [CSTR VCTK Corpus](https://doi.org/10.7488/ds/2645) and [LibriTTS-R](https://www.openslr.org/141/) (both CC BY 4.0) and on 1,328 recordings from the [Free Music Archive](https://freemusicarchive.org) (CC BY and CC0), collected in the [FMA dataset](https://arxiv.org/abs/1612.01840). For the training they were cut, resampled and mixed, and none of them is part of the app. [`echo-network-credits.txt`](echo-network-credits.txt) credits every recording.

Dictation uses [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp), [ggml](https://github.com/ggml-org/ggml), miniz and Silero VAD (MIT; bundled notices under `transcribe/licenses/`) for [Cohere Transcribe 2 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) (Apache License 2.0, quantised GGUF from [handy-computer/cohere-transcribe-2.0-nano-gguf](https://huggingface.co/handy-computer/cohere-transcribe-2.0-nano-gguf)). The larger [Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) is also available as [quantised GGUF](https://huggingface.co/handy-computer/cohere-transcribe-2.0-gguf). Nullpoint downloads the weights during setup.
