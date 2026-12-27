# TFPlayer
TFPlayer is a native Windows music player built in Rust. Play your local library through a chain of 12 DSP modules: dual-mono sculpting EQ, per-ear hearing calibration, saturation, dynamics and space. Sound profiles bind to folders, albums, playlists, single tracks and output devices. Buy only the modules you need — no subscription.
<div align="center">

# TFPlayer

### Your music, through your own chain.

A native Windows music player built in Rust. Play your local library through a chain of
12 DSP modules: dual-mono sculpting EQ, per-ear hearing calibration, saturation, dynamics
and space. Sound profiles bind to folders, albums, playlists, single tracks and output
devices. Buy only the modules you need — no subscription.

![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-19e3ff?style=flat-square&labelColor=10161e)
![Rust](https://img.shields.io/badge/built%20with-Rust-a06bff?style=flat-square&labelColor=10161e)
![Native](https://img.shields.io/badge/native-no%20Electron-7cf5d0?style=flat-square&labelColor=10161e)
![Modules](https://img.shields.io/badge/DSP%20modules-12-b6ff3d?style=flat-square&labelColor=10161e)
![Local](https://img.shields.io/badge/audio-local%20only-ffc857?style=flat-square&labelColor=10161e)
![UI](https://img.shields.io/badge/UI-EN%20%2F%20UA-4fa8ff?style=flat-square&labelColor=10161e)
![License](https://img.shields.io/badge/licence-commercial-ff5470?style=flat-square&labelColor=10161e)

**[Store](https://tfplayer.pp.ua/pricing.html)** ·
**[My cabinet](https://tfplayer.pp.ua/cabinet.html)** ·
**[Browser lab](https://tfplayer.pp.ua/lab.html)** ·
**[Website](https://tfplayer.pp.ua/)** ·
**[Support](mailto:dellasorte@proton.me)**

</div>

---

## Contents

- [What it is](#what-it-is)
- [Screenshots](#screenshots)
- [The twelve modules](#the-twelve-modules)
- [PARA EQ — draw the curve, per ear](#para-eq--draw-the-curve-per-ear)
- [TFEarPrint — per-ear calibration](#tfearprint--per-ear-calibration)
- [Library and playlists](#library-and-playlists)
- [The chain](#the-chain)
- [Sound bound to scope and device](#sound-bound-to-scope-and-device)
- [How the store works](#how-the-store-works)
- [Editions and locked modules](#editions-and-locked-modules)
- [Portable mode and your session](#portable-mode-and-your-session)
- [Keyboard](#keyboard)
- [Formats and system](#formats-and-system)
- [FAQ](#faq)
- [This repository](#this-repository)

---

## What it is

One native executable. No Electron, no web view, no account required to listen. Audio is
decoded and processed on your machine and goes straight to your output device through
WASAPI. The interface and the DSP are the same compiled binary — sample-rate conversion,
filtering and limiting all run in the audio callback, not in a script layer.

Nothing is uploaded. The library is a list of paths on your disk. Session, playlists,
chains and hearing profiles live in one readable JSON file you can back up or carry on a
flash drive.

> **What it does not claim.** Losses in MP3 and AAC are irreversible. TFPlayer does not
> promise to restore data the encoder threw away. It reshapes what survives — clears a
> muddy build-up, returns the attack of drums, synthesises upper harmonics where the top
> was rolled off. That is correction, not resurrection, and the difference is audible
> honesty.

---

## Screenshots

Captures live in `shots/`. Until the files are added, this table is the shooting list —
each row says exactly what to frame.

| File | What to capture |
| --- | --- |
| `shots/01-library.png` | Library view. Sources on the left with playlist strips beneath, track table grouped by album, transport on top, status bar visible. Also the social preview image. |
| `shots/02-chain.png` | Chain view. Several modules in the flow strip with activity meters, one card expanded, the power button at the right end of the strip. |
| `shots/03-paraeq.png` | PARA EQ card. Both L and R curves visible, brush band under the cursor, frequency/dB readout in the corner. |
| `shots/04-paraeq-window.png` | The same PARA EQ opened as a separate native window at full height. |
| `shots/05-space.png` | SPACE 5.1 room editor with source positions and the spread cone. |
| `shots/06-tfearprint.png` | TFEarPrint measurement grid with per-ear thresholds and the profile list bound to devices. |
| `shots/07-playlist.png` | A playlist open in the main window: order numbers, play buttons, reorder arrows, m3u actions. |
| `shots/08-bindings.png` | Right-hand panel: scope ladder, current output device, the governing binding. |
| `shots/09-look.png` | Look page: theme presets, accent picker, live preview. |
| `shots/10-about.png` | About window: version, edition, module list, serial. Blur the serial if you prefer. |

**Shooting settings:** dark theme, default preset, UI scale 1.0, window 1600 × 1000, PNG
(not JPEG — the UI has 1 px rules and small monospace text). Play something with real
dynamics so the meters and spectrum are alive.

<!--
  GALLERY — remove this comment wrapper once the PNGs are in shots/.

  <p align="center">
    <img src="shots/01-library.png" alt="TFPlayer library" width="100%">
  </p>

  | | |
  | --- | --- |
  | ![Chain](shots/02-chain.png) | ![PARA EQ](shots/03-paraeq.png) |
  | ![PARA EQ window](shots/04-paraeq-window.png) | ![SPACE 5.1](shots/05-space.png) |
  | ![TFEarPrint](shots/06-tfearprint.png) | ![Playlist](shots/07-playlist.png) |
  | ![Bindings](shots/08-bindings.png) | ![Look](shots/09-look.png) |
-->

---

## The twelve modules

Every module is a separate core. Add it from the rack, drag it anywhere in the chain,
bypass it, duplicate it, or open it in its own native window.

| Module | What it does |
| --- | --- |
| **SUB** | Cuts the infra-low content that eats headroom without being heard. One control, in Hz — set the corner and the rumble below it is gone. |
| **PARA EQ** | Dual-mono sculpting equaliser. Draw the response with the pointer, left and right independently, over the real biquad curve. |
| **TONE** | Broad tonal balance — the coarse move you make before the surgical one. |
| **TILT** | Tilts the whole spectrum around a pivot: more weight one way, more openness the other, without redrawing a curve. |
| **MUD** | Dynamic reduction of the low-mid build-up that makes a transfer sound boxy. It acts when the region is dense, not all the time. |
| **AIR** | Synthesises upper harmonics instead of boosting what is already there — openness where the top was rolled off. |
| **WARM** | Soft saturation. Adds the harmonics that give a thin digital source a body. |
| **PUNCH** | Brings back the attack of drums without lifting the sustain. |
| **FIELD** | Stage width, with the low end kept mono so real speakers stay coherent. |
| **SPACE 5.1** | A room you place sources in, with a visual editor — position and spread drawn rather than typed. |
| **GLUE** | Slow bus compression that makes a chain of separate modules feel like one device. |
| **LIMIT** | The output ceiling. The last stage, so the whole chain can be driven without clipping what reaches the device. |

Two features ship alongside the modules:

- **TFEarPrint** — per-ear hearing calibration, bound to output devices.
- **Scrobbling** — Last.fm and ListenBrainz, each with its own consent switch. Both read
  the engine directly, so a track that changes while the window is hidden still counts.

---

## PARA EQ — draw the curve, per ear

Not a row of sliders. A frequency canvas where you sculpt the response with the pointer.
Both curves are always drawn; the channel selector decides which one the brush touches.
What you see is the real biquad response, not a decorative line.

### Pointer

| Action | Result |
| --- | --- |
| **Left button, drag** | Sculpt. Up/down lifts or cuts, sideways moves along the spectrum. |
| **Right button, drag** | Erase back towards flat under the brush. |
| **Shift + wheel** | Precise nudge at the cursor frequency. |
| **Double click** | Flatten the region under the brush. |

### Controls

| Control | Range | Step | Default |
| --- | --- | --- | --- |
| Brush width | 0.12 – 1.60 oct | 0.02 | 0.45 oct |
| Strength | 0.02 – 0.60 dB/px | 0.01 | 0.14 dB/px |
| Output | −24.0 … +24.0 dB | 0.1 | 0.0 dB |
| Channels | Both / Left only / Right only | — | Both |

Canvas spans 30 Hz – 18 kHz with a ±24 dB grid. Live readout shows the frequency and gain
under the cursor, plus the active point count per side. Left is cyan, right is magenta.

### Starting shapes

`Flat` · `Smooth` · `Invert` · `L → R` · `R → L` · `Tilt` · `Smile` · `Vocal` · `Air` · `Body`

Sculpt from there. Copy one side to the other when you want them matched.

> You can put more than one PARA EQ in the chain. Each keeps its own curve, its own
> channel selector and its own window — they do not share state.

---

## TFEarPrint — per-ear calibration

Two ears are never identical. TFEarPrint walks you through a threshold sweep, records the
quietest level you actually hear at each band for each side, and applies the inverse —
quietly, underneath whatever preset you are using.

1. **Measure.** A guided tone ramp per band, per channel. Press when you hear it, or skip
   a band you cannot. The ramp rate is adjustable, so you can go slow and careful.
2. **Apply.** The profile becomes a per-channel correction with its own pre-amp so the
   lift never clips. It sits after the module chain, so it corrects your hearing, not the
   mix.
3. **Bind to a device.** Each profile belongs to an output device. Switch from headphones
   to speakers and the matching profile is raised automatically.

Profiles export and import as JSON, so a careful measurement can be kept and reused.

> **Not a medical test.** This is a self-administered listening sweep on your own
> equipment. It is a comfort correction, not an audiogram and not a diagnosis.

---

## Library and playlists

Drop a folder or a handful of files onto the window. Sources stay in the left panel;
individual tracks never leak into it, so playing a song cannot rearrange your navigation.

### Finding and organising

- **Sources** — folders and single files, each with a track count and a delete button.
- **Search** across title, artist and album.
- **Group** by artist, album or folder. **Sort** by title, artist, album, duration or
  type. Both are remembered between launches.
- **Multi-select** with Ctrl and Shift, then add the whole selection to a playlist or
  enable/disable it in one action.
- **Per-track switch** — turn a track off without removing it. The play queue follows what
  the table actually shows.
- **Album art**, waveform seek bar, real durations read from tags.

### Playlists

- **Playlist strips** sit under your sources. Click one and its tracks open in the main
  window.
- **Reorder by drag** or by arrows — the play order follows immediately.
- **File a whole folder** or the entire library into a playlist from the context menu.
  Duplicates are skipped.
- **M3U / M3U8 import and export** with real durations and tags. Importing adds files the
  library does not have yet.

### Long files

- **CUE sheets** — an image is presented as its individual tracks.
- **Silence analysis** can split one long recording into tracks at the pauses, with the
  policy under your control.

### Playback

| Feature | Behaviour |
| --- | --- |
| **Four modes** | In order (stops after the last track), Shuffle within the current queue, One track on repeat, Repeat list. |
| **Dead air trimmed** | Encoder padding and silent tails are found and skipped. The amount removed is shown, so you can verify it. |
| **ReplayGain** | Album pair in sequential playback, track pair in shuffle. Switchable, with a measured fallback and an unconditional peak cap. |
| **Channel monitor** | Solo left or right at the very end of the path, so you hear the real result of every module. Never saved to disk. |
| **Sleep timer** | Stop after a number of minutes, or after the current track. |

---

## The chain

- **Flow strip** — the compact signal path. Double-click a chip for an instant A/B of that
  one module. Single click only selects, so browsing never changes the sound by accident.
- **Power button** at the right end of the strip bypasses the whole chain. It drives the
  same A/B stage as the master panel and the `B` key — one state, three ways to reach it.
  While the chain is bypassed every chip goes dark and the activity percentages disappear.
- **Drag to reorder**, duplicate, remove with an undo toast.
- **Per-module native windows** with remembered size and position.
- **Presets** — factory chains plus your own, saved under the name you type. Saving the
  same name again overwrites that preset instead of piling up duplicates.
- **Export / import** a chain as JSON. Randomise. Reset. Clear with confirmation.

A factory preset is a recipe: if it needs a module your build does not carry, it is shown
locked and **names the missing modules**. It is never applied half-way.

### Master stage

Volume, mute, wet/dry mix, input trim, output ceiling, mono, A/B. Oversampling can be
switched off when you want the lowest latency. The right panel carries a before/after
spectrum, peak meters and per-module activity.

---

## Sound bound to scope and device

This is the part most players do not have. A chain is not one global setting. It is
remembered against a scope, and separately for every output device, because every device
has its own response. The most specific binding wins.

| Priority | Scope | Meaning |
| --- | --- | --- |
| 5 | **Track** | One file. The narrowest binding — a specific transfer that needs its own correction. |
| 4 | **Playlist** | A curated set. Useful when a mix you assembled needs one consistent treatment. |
| 3 | **Album** | One release. The same album in two folders shares one binding. |
| 2 | **Folder** | A source. Everything you dropped in from that directory. |
| 1 | **Whole library** | The fallback. What plays when nothing more specific applies. |

- Only bindings for the **current output device** are considered. Plug in different
  headphones and their chain is raised automatically.
- An automatic save updates the binding that **actually governs** right now — so a tweak
  can never be shadowed by an older, narrower snapshot.
- Tracks with a binding carry a marker in the library, so you can see at a glance what is
  already tuned.
- Bindings can be forgotten individually, with confirmation.

---

## How the store works

You are not buying an installer that unlocks things later. You are buying a build compiled
for you, with a key minted for that build.

1. **Choose your modules.** On the [store page](https://tfplayer.pp.ua/pricing.html), pick
   the cores you want — individually or as a bundle. Nothing is charged for a module you
   did not select.
2. **Pay on the rail you prefer.** Checkout offers a card payment in hryvnia or a Bitcoin
   payment. Each order gets its own reference code, so a payment is matched to your order
   automatically rather than by hand.
3. **Your key is minted.** Once the payment is recognised, a licence key is issued for
   your order. It carries the exact set of modules you bought and the version it was
   issued for.
4. **A build is compiled for you.** A build worker takes the order and compiles the player
   with your cores and your identity inside it. Your email and serial appear in the status
   bar of your copy — that is how you know the binary is yours.
5. **Collect it.** The download link and the key arrive by email, and both are always
   available in your [cabinet](https://tfplayer.pp.ua/cabinet.html). You do not have to
   keep the email.
6. **Lost the key?** Recovery is done with the recovery code issued alongside it — no
   support ticket, no waiting. Your cabinet keeps every build you have paid for.
7. **Changed your mind?** A refund window is stated at checkout and applies to your order.
   If a build fails to compile, the order goes to a human with the log rather than
   delivering something broken.
8. **Upgrade later.** Buy another module when you need it. Locked modules stay visible in
   your chain with their stored settings, so nothing you tuned is lost.

---

## Editions and locked modules

Every build can play your library. What your edition adds is editing and the cores you
bought.

- A module your build does not carry stays **fully visible**: its name, its stored values,
  its place in the chain.
- Only interaction is refused — grey rails, read-only switches, no rack entry, no
  reordering.
- Presets that need a missing core are shown locked and **name the gap**.
- After an upgrade everything returns by itself, because the settings were never deleted.

---

## Portable mode and your session

By default the session lives in `%APPDATA%\TFPlayer`. Put a marker file next to the
executable and the whole configuration travels with the folder instead — on a flash drive,
or between machines.

```
portable.txt
```

- Switching modes **copies the session both ways** and keeps a `.before-move` copy of
  whatever it overwrites, so a mode change cannot eat hand-made work.
- A previous-session backup is kept, and a malformed session is repaired section by
  section rather than discarded.
- Library, playlists, chains, bindings, window geometry, hearing profiles and appearance
  all live in that one readable file.

### Appearance

Theme presets, accent colour, background hue and lightness, text contrast, row striping,
UI scale, corner rounding, spectrum height. Applied live. Interface in English and
Ukrainian.

---

## Keyboard

| Key | Action |
| --- | --- |
| `Space` | Play / pause |
| `B` | A/B — bypass the whole chain and hear the clean file |
| `M` | Mute |
| `H` | TFEarPrint on / off |
| `1` … `9` | Bypass module by position in the chain |
| `Ctrl` + click | Add a track to the selection |
| `Shift` + click | Select a range |
| Double click | Play a track · flip a module's bypass on the strip |
| Right click | Context menu — acts on the whole selection |
| Media keys | Play / pause, stop, next, previous |

---

## Formats and system

| | |
| --- | --- |
| **Decodes** | MP3, WAV, FLAC, OGG, M4A, AAC, MP4 audio |
| **Sheets** | CUE images presented as individual tracks |
| **Playlists** | M3U, M3U8 — import and export |
| **Not supported** | APE, WavPack, Opus — the file picker will not offer them, because the player cannot open them |

| | |
| --- | --- |
| **OS** | Windows 10 / 11, 64-bit |
| **Output** | WASAPI. Any output device can be selected; devices can be hidden from the list |
| **Install** | A single executable. Optional portable mode |
| **Network** | Not required to play. Only scrobbling, if you enable it, talks to the network |
| **Interface** | English and Ukrainian, switchable |

---

## FAQ

<details open>
<summary><b>Can it restore quality lost in an MP3?</b></summary>

No. What a lossy encoder discarded is gone. TFPlayer reshapes what survives: it clears a
muddy build-up, returns the attack of drums, synthesises upper harmonics where the top was
rolled off. That is a real, audible improvement — but it is correction, not recovery, and
any product promising recovery is overselling.
</details>

<details>
<summary><b>Does it process Spotify, YouTube or Netflix?</b></summary>

The player itself works on your local files. Browser audio is a separate product — a
browser extension with its own chain. The two are not the same algorithms, so do not
expect identical results from them.
</details>

<details>
<summary><b>Is there a subscription?</b></summary>

No. You buy modules once and a build is compiled for you. Later you can add another
module; what you already tuned is preserved.
</details>

<details>
<summary><b>What exactly is bound to my copy?</b></summary>

Your email and serial are compiled into the binary and shown in the centre of the status
bar. The About window shows the version, the edition and the module list — that is the
screenshot to send if you need help.
</details>

<details>
<summary><b>Where are my settings, and can I move them?</b></summary>

In one JSON session file. By default under `%APPDATA%\TFPlayer`; with a `portable.txt`
marker next to the executable, beside the executable instead. Switching copies the session
and keeps a backup of what it overwrote.
</details>

<details>
<summary><b>Does it host VST plugins?</b></summary>

No. The chain is built from TFPlayer's own cores. That is what lets a chain be stored per
album, per device and per track, and compiled into a build that contains only what you
bought.
</details>

<details>
<summary><b>Why is a locked module still shown in my chain?</b></summary>

Because deleting it would delete your work. Its name, values and position stay; only
interaction is refused. Upgrade and it comes back exactly as you left it.
</details>

<details>
<summary><b>Something failed to build after I paid.</b></summary>

A failed build is retried, and if it still fails the order goes to a human with the build
log. You are never sent a broken executable. Write to
[support](mailto:dellasorte@proton.me) with your key or recovery code.
</details>

---

## This repository

This repo holds the **promotional page**, not the player source. TFPlayer is a commercial
product; builds are compiled per order and delivered through the store.

```
.
├── index.html      # the landing page — one self-contained file, no build step
├── shots/          # screenshots referenced by the page and by this README
└── README.md
```

### Deploy to GitHub Pages

1. Put `index.html` at the repository root, or in `/docs`.
2. Create `shots/` beside it and drop the PNGs in using the filenames from the
   [Screenshots](#screenshots) table.
3. **Settings → Pages →** source: your branch, folder `/` or `/docs`.
4. No dependencies to install, no build command. The page is one file.

Until an image exists, the page renders a styled slot showing its filename, target size
and what to capture — so it never looks broken while you are still shooting.

---

<div align="center">

**[Store](https://tfplayer.pp.ua/pricing.html)** ·
**[Cabinet](https://tfplayer.pp.ua/cabinet.html)** ·
**[Browser lab](https://tfplayer.pp.ua/lab.html)** ·
**[dellasorte@proton.me](mailto:dellasorte@proton.me)**

TFPlayer — native music player with a ToneForge processing chain.
Local files, local processing. Lossy losses are irreversible and are not promised back.

</div>
