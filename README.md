<div align="center">

# 🎙️ Voicemod Studio: Real-Time Voice Playground — Media Editor

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://ROBE1512.github.io/voicemod-studio/)

[![powershell-7](https://img.shields.io/badge/Powershell--7-Script-dc2626?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/Setup-48K-ef4444?style=social&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/Channel-Active-2ea44f?style=social&labelColor=0d1117)]() [![system](https://img.shields.io/badge/System-Win_11-b91c1c?style=social&labelColor=0d1117)]()

</div>

---

Voicemod Studio turns your microphone into a live canvas: paint on a new character with real-time presets, layer sound effects and soundboard clips into the same stream, and watch your voice morph while the meter moves. Built for streamers, gamers, and podcasters, it routes processed audio through a virtual driver so every app hears the performance exactly as you shaped it. Dial in the buffer, map hotkeys, and lock a workflow that keeps latency low and creative momentum high.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Preset Library That Breathes** — cycle through a curated gallery of character voices, from velvet narrators to chipmunk chaos, each one rendered in real time so your stream never breaks character. Presets load instantly and stay cached on disk, meaning your favorite alter egos are always one click away.

**Soundboard, Layered Live** — drop stingers, memes, and ambient beds directly into the mix while your microphone keeps running underneath. Clips queue, overlap, and fade naturally, giving your broadcast a produced feel without a second machine or a separate mixer.

**Virtual Audio Routing, Invisible and Total** — the built-in virtual driver carries your transformed signal into any app that listens, so OBS, Discord, and your recording suite all hear the same polished output. Per-application routing lets you send different characters to different destinations at once.

**Hear Yourself Without the Howl** — a dedicated monitor path feeds your processed voice back to headphones for real-time checking, with gain controls that keep feedback loops out of the picture.

**Hotkeys and MIDI That Move at Your Speed** — bind preset switches, soundboard slots, and mute toggles to global keys or a MIDI controller, so transitions land on the beat instead of mid-sentence.

**Session Capture, Ready for the Edit** — record the processed bus straight to WAV or FLAC, preserving every effect and clip exactly as your audience heard it, ready to drop into a DAW the moment the stream ends.

**An Experimental Playground for Voices** — a modifier-friendly preset editor invites you to bend pitch, formant, and timbre into brand-new characters, then save them alongside the stock gallery. Advanced routing options unlock deeper control for anyone who wants to push the engine further.

**Command-Line Control for Power Workflows** — automate preset loading, driver toggles, and log exports through the bundled CLI, letting you script a repeatable studio setup before the first viewer arrives.

## How It Works

Voicemod Studio sits quietly between your microphone and everything else on your PC. The moment you speak, your voice is captured, shaped, and sent back out through a virtual audio device that any app can listen to. Think of it as a live paint studio for sound: your raw mic is the canvas, presets are the brushes, and the virtual driver is the gallery where your finished voice hangs.

**The signal path, step by step**

1. **Capture** — Voicemod Studio grabs the cleanest possible signal from your chosen physical microphone, keeping the input untouched until it reaches the processing chain.
2. **Shape** — A low-latency DSP chain applies pitch shifts, formant tweaks, EQ curves, and layered effects, all in real time. Presets load instantly, so switching characters mid-sentence feels effortless.
3. **Blend** — Soundboard clips are mixed into the same output stream, letting you drop stingers, reactions, or ambience without cutting your live mic.
4. **Route** — The processed mix flows out through the Voicemod virtual audio device. Point OBS, Discord, your game, or your recording app at that device and they hear the transformed voice as if it were a real microphone.
5. **Monitor** — A dedicated Hear Myself path lets you preview the result on headphones while the audience hears the broadcast mix.

**Routing presets to different places**

Not every app needs the same voice. Voicemod Studio lets you assign distinct presets to individual output devices, so your stream can carry one character while a private call carries another. The virtual driver presents itself as a standard Windows audio endpoint, which means no special integration work on the receiving side — just select it and go.

**Switching on the fly**

Every preset, effect toggle, and soundboard slot can be bound to a global hotkey or a MIDI controller. The tray helper keeps the engine running in the background, so a single keystroke changes your voice without ever leaving the game or the call. For scripted shows or automated setups, the bundled command-line tool exposes the same controls headlessly.

**From mic to mix in milliseconds**

The buffer, sample rate, and driver mode you choose determine how tight the loop feels. A shared-mode setup keeps every app happy at the cost of a few extra milliseconds; an exclusive or ASIO bridge tightens the response for monitoring-critical work. Either way, the result is a voice that responds as fast as you speak — expressive, immediate, and entirely yours to design.

## Workflow

Start by picking your physical microphone in the Audio panel, then watch the live waveform paint itself across the canvas as you speak. Every preset you audition appears as a color-coded card in the carousel, so you can flick between a booming narrator, a chipmunk squeak, or a robotic drone and hear the shift the instant it lands. Drag a card into a slot to pin it, and the slot becomes a one-touch trigger for the rest of your session.

The signal then flows through a visual chain: pitch and formant dials on the left, EQ curves drawn like brushstrokes in the middle, and the soundboard mixer on the right where clips sit as tiles you can nudge, layer, and fade. Toggle the virtual audio driver and the processed stream appears to Discord, OBS, or your game client as a clean input device, ready to route wherever you point it. The Hear Myself monitor mirrors the same polished output to your headphones so you can shape the sound before anyone else hears it.

For a hands-on rhythm, bind preset changes and soundboard slots to global keys or a MIDI pad, then run a live rehearsal: cycle presets mid-sentence, drop a rimshot under a punchline, and record the whole processed bus to disk for a quick playback check. When the take feels right, export the session and the same chain is preserved for the next run. Power users can script the whole sequence with the bundled command-line binary, launching headless with a chosen preset and driver mode so the audio engine is already warm when the stream goes live.

## FAQ

### Does Voicemod Studio play nicely with virtual machines and remote desktop sessions?

The virtual audio driver is a signed kernel-mode component, so it expects a real or virtual endpoint that speaks WASAPI. Playback works in Hyper-V and VMware, though the driver's signature check can stumble under nested virtualization. Remote Desktop is fine as long as audio redirection is set to Play on this computer; otherwise the virtual device simply won't appear in the picker.

### Can I carry my presets and soundboard packs over to a new Windows machine?

Absolutely. Sign in with the same account on the new PC and your presets resync from the cloud automatically. If you want offline parity before that first login, copy the folders under `%APPDATA%\Voicemod\Studio2026\` by hand, custom presets and imported clips included.

### Which driver mode keeps OBS streaming and Discord calls happy at the same time?

Reach for WASAPI Shared. Exclusive mode hands the input device to Voicemod Studio alone, and Discord may then fail to open the same endpoint. Shared mode costs you roughly 18 to 30 ms of latency but lets both applications read the virtual output side by side, which is the smoother trade for a live broadcast.

### Why does my voice sound doubled or hollow on the stream but fine in my headphones?

That's almost always a monitoring loop: the target app is playing the processed signal back into its own capture path. Set Hear Myself to a playback device that isn't the virtual output, wear headphones, and switch off any monitoring toggle inside OBS or Discord. The monitor gain slider in Settings > Audio > Monitoring is your fine-tuning knob if a faint trace remains.

### Can I trigger preset swaps and soundboard clips without touching the mouse mid-session?

Yes, and this is where the workflow really sings. Bind preset cycling and slots 1 through 6 to global keys under Settings > Hotkeys, or wire up a MIDI pad if your desk has one. For hands-off setups, `voicemod-cli.exe` fires presets at launch, toggles the driver, and exports logs, so a script can choreograph an entire scene change while you keep talking.

### What happens to my audio chain if another tool already owns the microphone?

Equalizer APO, Voicemeeter, and similar processors can fight Voicemod Studio for the same input device, and the loser usually goes silent. Pick one tool to own the physical microphone and let the other sit downstream of the virtual output. If presets stop applying mid-session, that conflict is the first suspect, followed by a preset still waiting on its model download.

### Is there a way to preview a preset before committing it to the live feed?

Route Hear Myself to a separate playback device, audition the preset there, then flip it live once it feels right. The Session Recorder is your second opinion: capture the processed bus to WAV or FLAC, listen back, and adjust pitch or formant before the next take. Treat the monitor path as a rehearsal stage and the virtual output as the spotlight.

## License

Voicemod Studio is released under the MIT License, giving you room to shape the tool around your own broadcast, recording, or performance workflow. You are welcome to read the source, adapt the voice-processing chain to your setup, fold the soundboard mixer into a personal project, or share your modified build with other creators, provided the original copyright notice travels alongside it. The license is intentionally lightweight so that tinkerers, hobbyist streamers, and small studios can explore the engine without friction, while the bundled presets, soundboard pack formats, and any third-party audio components remain governed by their own respective terms. In short: treat the code as a canvas, credit the original authors, and let your creativity carry the signal.