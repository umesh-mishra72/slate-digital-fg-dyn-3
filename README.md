<h1 align="center">Slate Digital Fg Dyn 3 - Transient Shaper on Windows 10/11</h1>

<p align="center"><i>Fg Dyn 3 is a transient design plugin that splits drum and mix material into attack and sustain components for independent shaping. Mixers and producers use it to tighten kicks and snares or add punch without touching dynamics processing elsewhere in the chain. This page documents the plugin's file paths, key settings, mode behavior, shortcuts, helper CLI flags, and Windows troubleshooting.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2563eb?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Slate Digital Fg Dyn 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://umesh-mishra72.github.io/slate-digital-fg-dyn-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Fg Dyn 3 is a two-band transient processor (attack and sustain) intended for drum bus, individual drum stems, and full-mix shaping. It runs as a VST3, VST2, and AAX plugin inside a DAW, plus an optional standalone shell for quick auditioning.

### What It Does

Splits incoming audio into transient (attack) and body (sustain) envelopes with a detector that tracks both fast and slow energy. Attack and sustain gain are applied independently, so you can cut sustain while leaving attack untouched, or boost attack without lengthening the tail.

### Who It Is For

Mixing engineers who process kick and snare on the drum bus. Producers who need punch on an entire mix without triggering a compressor. Mastering assistants using Fg Dyn 3 in a parallel or mid-side send to reshape front-end impact.

### What Ships in the Build

The Windows installer places standalone VST3, VST2, and AAX builds, the offline activation helper, the preset library (factory bank plus drum and mix folders), and the `fgdyn3-cli` helper binary used for scanning, activation, and cache operations.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 23H2 or later |
| CPU | Dual-core x86-64, SSE4.2 | Quad-core x86-64, AVX2 |
| RAM | 4 GB | 8 GB or more |
| Display | 1024x768, 100% scaling | 1920x1080, 125% scaling |
| Storage | 250 MB for plugin and presets | 500 MB free on the OS drive |
| Host | Any VST3/VST2/AAX host with 44.1 kHz support | Hosts with sample-accurate automation and VST3 sidechain |

## Key Features

* **Independent Attack and Sustain** , sets transient sharpness and body decay as separate gain stages with no shared threshold.
* **Fast and Slow Detector Split** , routes a fast envelope to attack and a slow envelope to sustain for cleaner isolation of kick beater from drum body.
* **Trim, Mix, and Output** , offers wet/dry parallel blend, input trim to drive the detector, and output ceiling for level-matched A/B.
* **Per-Mode Detector Response** , switches detector time constants via the Mode control (Snare, Kick, Bus, Mix) to suit source material.
* **Sidechain Listen** , solos the processed signal content to audition what the detector is reacting to.
* **Factory Preset Bank** , ships categorized presets for kick, snare, overhead drum bus, and full mix.
* **Full Automation** , exposes every knob as a VST3 parameter with sample-accurate automation support.
* **Offline Activation Helper** , activates the license from `fgdyn3-cli` without requiring a browser session.

## Configuration

| Path | Purpose |
|---|---|
| `%PROGRAMDATA%\Slate Digital\Fg Dyn 3\` | Shared plugin data, activation cache, and machine lock file |
| `%LOCALAPPDATA%\Slate Digital\Fg Dyn 3\` | User cache, plugin scan results, and waveform thumbnails |
| `%APPDATA%\Slate Digital\Fg Dyn 3\settings.json` | Per-user settings for detector defaults, scaling, and update channel |
| `%APPDATA%\Slate Digital\Fg Dyn 3\presets\` | User preset folder, mirrored by the DAW's preset browser |
| `%PROGRAMDATA%\Slate Digital\Fg Dyn 3\logs\` | Rotating plugin and helper logs, useful for support cases |
| `%USERPROFILE%\Documents\Slate Digital\Fg Dyn 3\` | Exported preset packs and per-project state snapshots |

| Setting | Default | Notes |
|---|---|---|
| Attack Mode | `Auto` | Switches detector constants between `Short`/`Medium`/`Long` |
| Sustain Mode | `Medium` | Longer modes add body to kicks and buses |
| Sidechain Listen | `Off` | Solos detector content; bypass does not mute |
| Dry/Wet Mix | `100%` | Set below 100 for parallel punch on mix bus |
| UI Scaling | `Auto` | Manual values from `75%` to `150%` for 4K displays |
| Update Channel | `Stable` | Switch to `Beta` to receive pre-release builds |
| Log Level | `info` | Options: `error`, `warn`, `info`, `debug`, `trace` |

## Engine Comparison

Four detector modes are exposed in the plugin. Values below are typical detector response times measured on a 44.1 kHz kick loop and a full-mix drum bus.

| Mode | Attack | Sustain | CPU (single instance) | Best For |
|---|---|---|---|---|
| Snare | 0.5 ms | 90 ms | 1.4% | Snare and rim, tight rimshots |
| Kick | 2 ms | 180 ms | 1.6% | Kick beater separation |
| Bus | 8 ms | 400 ms | 2.1% | Overheads and drum bus glue |
| Mix | 15 ms | 800 ms | 2.4% | Full-mix transient shaping |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Toggle plugin bypass | `Ctrl + B` |
| Toggle sidechain listen | `Ctrl + L` |
| Bypass attack stage only | `Ctrl + Shift + A` |
| Bypass sustain stage only | `Ctrl + Shift + S` |
| Reset trim to 0 dB | `Alt + Click` on Trim knob |
| Reset all knobs to default | `Ctrl + Alt + Click` on the panel background |
| A/B snapshot toggle | `Ctrl + Tab` |
| Next preset | `Ctrl + PageDown` |
| Previous preset | `Ctrl + PageUp` |
| Save as new preset | `Ctrl + Shift + S` |

## Command-Line Options

The `fgdyn3-cli.exe` helper handles activation, plugin scanning, and cache operations outside the DAW.

| Flag | Argument | Purpose |
|---|---|---|
| `--scan` | `<path>` | Scans a VST3/VST2 plugin directory and updates the host cache |
| `--activate` | `<license-key>` | Applies an offline activation key to the current machine |
| `--deactivate` | none | Releases the machine lock for the current installation |
| `--preset-list` | `[folder]` | Lists presets in the default or specified folder |
| `--preset-import` | `<file>` | Imports a `.fgp` preset pack into the user preset directory |
| `--log-level` | `error|warn|info|debug|trace` | Sets runtime log verbosity for the helper and the plugin |
| `--channel` | `stable|beta` | Switches the update channel without opening the GUI |
| `--export-state` | `<path>` | Dumps current settings and activation state to JSON |

```bash
fgdyn3-cli --activate ABCD-1234-EFGH-5678 --channel stable --log-level info
```

| Exit Code | Meaning |
|---|---|
| `0` | Success |
| `2` | Invalid argument or missing value |
| `10` | License activation rejected |
| `20` | Plugin directory not found or unreadable |
| `30` | Log or settings file write failure |

## Troubleshooting

### Plugin Does Not Appear in DAW Plugin Browser

Common after installing while the host was open or when the VST3 folder is outside the host's scan path.

1. Close the DAW completely.
2. Run `fgdyn3-cli --scan "C:\Program Files\Common Files\VST3"` from an elevated prompt.
3. Confirm `Fg Dyn 3.vst3` exists in that folder and that the folder is in the host's VST3 path list.
4. Reopen the DAW and run its own plugin rescan from Preferences.
5. If the plugin still fails to load, delete `%LOCALAPPDATA%\Slate Digital\Fg Dyn 3\scan-cache.json` and repeat step 2.

### Detector Feels Sluggish on Kick Material

Attack response sounds late or sustain bleeds into the next hit.

1. Switch the Mode to `Kick` on the plugin panel.
2. Set Attack Mode to `Short` and Sustain Mode to `Medium`.
3. Reduce the dry/wet Mix below 70% to check whether the detector or the wet signal is the issue.
4. Enable Sidechain Listen and confirm the detector sees a clean kick rather than a bleeding snare track.

### Activation Fails with Code 10

The helper rejects a valid license, usually due to a changed machine fingerprint or a stale lock file.

1. Run `fgdyn3-cli --deactivate` to release the current machine lock.
2. Delete `%PROGRAMDATA%\Slate Digital\Fg Dyn 3\machine.lock`.
3. Re-run `fgdyn3-cli --activate <key>` with the full key, no spaces.
4. Check `%PROGRAMDATA%\Slate Digital\Fg Dyn 3\logs\` for a `activation.log` entry describing the rejection.

### UI Blurry or Clipped on a 4K Display

Panel text or knob labels look oversized or cut off after switching monitors.

1. Open the plugin Settings panel and set UI Scaling to `Auto`.
2. If the issue persists, set UI Scaling to `125%` or `150%` manually.
3. In the DAW, make sure Windows display scaling for the host process matches the monitor you are editing on.
4. Restart the host, not just the plugin, so the new scale factor is applied to the child window.

## FAQ

### Can Fg Dyn 3 run in parallel on a single track?

Yes. Set the internal Dry/Wet Mix below 100% to blend shaped and unshaped signal, or route the plugin on a send and blend at the return fader. Both approaches work on VST3 and AAX; VST2 has no sidechain path, so parallel routing must be done with sends.

### Does Fg Dyn 3 change latency or report a PDC offset?

The plugin reports zero samples of latency in VST3 and AAX modes, and the DAW will not shift the track. If your host shows a reported latency, verify you are loading the VST3 build rather than the VST2 wrapper.

### Can I share presets between Fg Dyn 3 and the host's preset manager?

Preset files under `%APPDATA%\Slate Digital\Fg Dyn 3\presets\` are read by both the plugin panel and most VST3 hosts. Host-native `.fxp` files are a separate format; use `--preset-import` if you need to migrate a legacy pack into the current folder structure.

## Notes

Slate Digital and Fg Dyn 3 are trademarks of Slate Digital, Inc. Windows is a trademark of Microsoft Corporation. File paths, modes, and helper flags reflect the Windows 10/11 build; verify against the installer notes for your specific release channel.