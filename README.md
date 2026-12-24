# OpenAM-NL3

Clean-room JUCE 8 virtual-analog, deep-FM, and morphing synthesizer plugin (VST3, AU, CLAP, LV2, and Standalone) modeled on the Lead 3 / Rack 3 (OS v1.20) single-slot Program architecture. It comes pre-loaded with 256 programs from Alan Marcero's patch banks and requires no proprietary firmware or ROM dumps.

Independent clean-room project: unaffiliated with and unendorsed by the original hardware manufacturer.

> **OpenAM-NL3 vs. OpenAM-NL3-HW:** OpenAM-NL3 is a clean-room C++ synthesizer with pre-loaded patches, expanded Dual Unison (`NL3 UNISON` + 1-24 voice `UNISON STACK` with front-panel `Spread` and `ANALOG` Unison Model control), and no ROM requirement. For cycle-level emulation running original hardware firmware ROMs on emulated MC68331 + 6x DSP56362 silicon, see [OpenAM-NL3-HW](https://github.com/alanmarcero/OpenAM-NL3-HW).

![OpenAM-NL3 front panel](docs/screenshots/preview.png)

[Download the latest release](https://github.com/alanmarcero/OpenAM-NL3-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins at alanmarcero.com/plugins](https://alanmarcero.com/plugins)

## Beta status

All plugins in this collection are in beta. Behavior and layout can change between releases as the engine improves. Source code is available at [alanmarcero/OpenAM-NL3](https://github.com/alanmarcero/OpenAM-NL3).

## Features

- Dual oscillators supporting Saw, Pulse/PWM, Triangle, Sine with self-feedback, Filtered Noise (128 deterministic seeds), and Dual Sine 2-op/4-op FM across all 7 Dual Sine topologies, plus Osc Sync, Synced Noise, Linear FM (`FM`), Differential/Phase Modulation FM (`DFM`), Filter FM (`FILT`), Distortion (`DIST`), Distortion Modulation (`DM`), continuous AM-to-RM (`RM`), and `Noise3`.
- Six single filters (`LP`, `HP`, `BP` 6 dB Peak EQ, `BR`, `Classic` 24 dB ladder, `Dist LP`) and six multi-filters (`HP-LP` series, `LP+HP`, `LP+BP`, `BP+BP` parallel, `Peak3`, `Notch`) with 6/12/24 dB slopes, keyboard tracking, and Osc 2 bypass.
- Four independent Morph groups (`Velocity`, `Keyboard`, `Aftertouch / Ctrl Pedal`, `Wheel`) mapped across 26 mode-multiplexed destinations with live 15-LED ring tracking and a full 4x26 Morph Matrix in `EDIT View 2`.
- Dual Unison and Chord Memory: `NL3 UNISON` provides the 5-virtual-voice stereo ensemble with zero voice cost, while `UNISON STACK` (`1-24`) stacks up to 24 voices per note across a 576-voice pool with front-panel `Spread` and `ANALOG` Unison Model control (**Analog 60% detune** default, **Analog full detune**, and **Classic**), Unison Vintage circuit variation, Unison Body fundamental steadying, and learnable Chord Memory.
- Arpeggiator with direction, octave, clock-sync, 2/3/4-note sliding-window Sub-Arp, and clickable 16-step variable-length Mask grid, plus smooth asymptotic ADSR and Mod Env release tapers through `-96 dB`.
- Playable 49-key keyboard (`C2-C6`) with a Pitch Stick and Mod Wheel. The click position on a key sets the velocity (44-127).
- Pre-loaded with 256 programs (`Bank 1: NL3 rev3` and `Bank 2: NL2 for NL3`), bit-exact 261-byte OS v1.20 `.syx` import and export, `.mid` import, all 95 hardware MIDI CCs, and right-click Lock Param, MIDI CC Assignment, and Value submenus.

## Formats and installation

Install automatically with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest), or download an archive from [Releases](https://github.com/alanmarcero/OpenAM-NL3-releases/releases/latest) and copy the plugin bundle to your system folder:

| Platform | Formats | Standard plugin location |
|---|---|---|
| Windows | VST3, CLAP, Standalone | `C:\Program Files\Common Files\VST3\` |
| macOS | VST3, AU, CLAP, Standalone | `~/Library/Audio/Plug-Ins/VST3/` and `~/Library/Audio/Plug-Ins/Components/` |
| Linux | VST3, LV2, CLAP, Standalone | `~/.vst3/` and `~/.lv2/` |

User `.oamnl3`, `.syx`, and `.mid` programs load from `Documents/OpenAM-NL3/Programs`.

## License and notice

Released under the Mozilla Public License 2.0 (MPL-2.0). Bundled UI fonts (`Michroma`, `Archivo`, `Jost`, `JetBrains Mono`) use the SIL Open Font License 1.1.
