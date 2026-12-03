![ABCadabra](media/banner.png)

# ABCadabra

You write music in ABC notation, ABCadabra plays it. Synths, SoundFonts, effects on every track, a master rack, and clean WAV or MIDI exports when you're done. It started as a tool I made for myself to sketch dark little pieces for games. It grew.

It runs in three places, same app every time.

**In your browser** — nothing to install: https://horrorastudio.github.io/abcadabra/

**On Windows** — [ABCadabra-Windows.zip](https://github.com/HorroraStudio/abcadabra/releases/latest/download/ABCadabra-Windows.zip)

**In your DAW, as a VST3** — [ABCadabra-VST3.zip](https://github.com/HorroraStudio/abcadabra/releases/latest/download/ABCadabra-VST3.zip)

## What it does

- Reads ABC 2.1: multiple voices, repeats, chords, tuplets, grace notes. Parse errors point to the exact spot in your text.
- A piano roll that talks both ways: click a note, the editor jumps to it. Move the cursor in the editor, the note lights up.
- A built-in synth (harpsichord, choir, bowed bass, music box, bells, a small kit...) or any .sf2 / .sf3 SoundFont, chosen per track.
- Insert effects per track and a master rack: reverb, delay, chorus, drive, bitcrush, EQ, stereo width.
- A procedural generator when you have no idea where to start: 34 scales, 12 roots, a few ensembles.
- A mood page that writes the prompt for you if you'd rather ask an AI for a first draft.
- WAV export normalised to a LUFS target, with seamless loop points for games. MIDI export, stems, batch export.
- In the VST: follows the DAW transport and tempo, plays through the DAW, and lets you drag the MIDI straight onto a track.
- Five looks: Gothic, Retro 90s, Slasher VHS, Lovecraft, Body Horror.

![Gothic](media/gothic.png)

| | |
|---|---|
| ![Retro 90s](media/retro.png) | ![Lovecraft](media/eldritch.png) |

## Installing

**Windows app.** Unzip, run `ABCadabra.exe`. The app isn't signed, so Windows will probably say it protected your computer. Click *More info*, then *Run anyway*.

**VST3.** Unzip and copy the whole `ABCadabra.vst3` folder into `C:\Program Files\Common Files\VST3`, then rescan your plugins. Windows 64-bit only for now.

## Support

ABCadabra is free. If it ends up in your music, you can buy me a coffee: https://buymeacoffee.com/horrorastudio

---

*En français : ABCadabra lit la notation ABC et la joue. Synthé, SoundFonts, effets, export WAV et MIDI. L'app passe en français avec le bouton FR en haut à droite. Mêmes liens qu'au-dessus.*
