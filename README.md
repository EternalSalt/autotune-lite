# AutoTune Lite  v0.2  (VST3 pitch correction with a piano-roll editor)

Real-time monophonic pitch correction for vocals with two ways of working that share one engine:

* **Live mode**: pick a key and scale and the voice snaps to the nearest allowed note as it arrives.
  Works on live input and on recorded tracks, exactly like v0.1.
* **Edit mode**: a piano roll. The plugin remembers the pitch of your vocal, turns it into notes, and you
  drag notes to other pitches, split/merge them, or switch correction off per note. Playback applies your edits.

You can sing live through it **and** edit afterwards. Nothing about Live mode was removed.

## Windows installer (64-bit, for FL Studio)

The project can produce a normal `AutoTuneLite-Setup-0.2.0.exe` that installs the plugin to
`C:\Program Files\Common Files\VST3\` (where FL Studio looks), adds an Uninstall entry, and optionally installs a
Standalone test app. Two ways to get that installer:

**Option 1: build it on your own PC (one double-click).** Install Visual Studio 2022 ("Desktop development with
C++"), CMake, Git and [Inno Setup 6.3+](https://jrsoftware.org/isdl.php), then double-click `build_installer.bat`.
The installer appears in `installer\Output\`.

**Option 2: let GitHub build it for you (no Visual Studio needed).** Create a free GitHub account and a new
repository, upload the contents of this folder (including the hidden-looking `.github` folder), open the
**Actions** tab, choose **Build Windows installer**, click **Run workflow**, and after about 10-15 minutes download
`AutoTuneLite-Windows-Installer` from the finished run. If the workflow does not show up, use *Add file > Create new
file*, name it `.github/workflows/build-windows.yml`, and paste in the file of that name from this project.

Installing: close FL Studio, run the installer (click Yes at the administrator prompt), then in FL Studio use
**Options > Manage plugins > Find installed plugins**. The installer is not code-signed, so Windows SmartScreen may
say "Windows protected your PC": click **More info > Run anyway**.

Before you publish or share it, replace `YourName` in `CMakeLists.txt` (COMPANY_NAME) and
`installer/AutoTuneLite.iss` (MyPublisher).

## Build manually (Windows, without the installer)

1. Install **Visual Studio 2022 Community** ("Desktop development with C++"), **CMake** and **Git**.
2. In a *Developer PowerShell for VS 2022*, inside this folder:

```
cmake -B build -G "Visual Studio 17 2022"
cmake --build build --config Release
```

3. Copy `build\AutoTuneLite_artefacts\Release\VST3\AutoTune Lite.vst3` to
   `C:\Program Files\Common Files\VST3\` (needs admin).
4. FL Studio: **Options > Manage plugins > Find installed plugins**, then load **AutoTune Lite** on a mixer insert.

## Workflow

**A. You already have a recorded vocal**
1. Put the plugin on the vocal track (mixer insert in FL Studio, audio effect on the track in Ableton).
   Set Key/Scale = your song.
2. Click **Capture** (it turns red). Capture switches to Live mode if needed, then play the project from
   before the vocal to after it. The plugin tunes live while it listens, and notes appear in the piano roll
   as the vocal is captured.
3. Stop. Switch **Mode to Edit**, or simply drag a note: editing a note switches to Edit automatically.
   Press play and adjust notes. Your edits are what you hear.

**B. You are recording a new vocal**
Click **Capture** and record as usual. Capture switches to Live mode if needed: you hear the live tuning, and
notes appear in the piano roll during the pass. Afterwards drag a note (this switches to Edit mode) to polish.
If capture is stopped by a host that does not call the plugin while stopped, notes already captured are still
shown.

**C. You have no usable capture (or want to write the pitch curve by hand)**
Switch Mode to Edit, then double-click an empty spot in the piano roll to add a note. Drag it up/down to set
the pitch, drag its right edge to change its length, and play the project. Inside a drawn note the voice is
forced to the drawn pitch, whatever was sung there.

**D. Just want live tuning**
Leave Mode on Live. Ignore the piano roll (the red dot on its keyboard shows the pitch you are singing right now).

Edits are tied to the **host timeline**. If you move the audio clip in the playlist afterwards, the notes no
longer line up: re-capture (Mode = Live, Capture on, play it through again). Capture is intentionally paused
while Mode = Edit so playing back can never overwrite your edits.

## The piano roll

| Action | How |
|---|---|
| Add a note | Double-click empty space. The note starts and ends on the time grid. A drawn note forces the voice to its pitch. |
| Move a note's pitch | Drag it up/down. Pick *Drag snaps: Semitone / Scale / Free (cents)* in the top bar. You hear it while dragging. Editing a note switches to Edit mode. |
| Change a note's length | Drag its right edge left or right. It stops at the next note. |
| Fine nudge | Select, then Up/Down arrows (1 semitone), Shift+Up/Down (10 cents) |
| Select | Click; Shift/Ctrl+click to add; drag on empty space for a box; Ctrl+A for all |
| Correction on/off for a note | Double-click it. Grey notes are left exactly as sung. |
| Delete notes | Select, then Delete or Backspace, or use the right-click menu |
| Split / merge / snap / reset | Right-click a note |
| Undo / redo | Ctrl+Z, Ctrl+Y (or the buttons). A whole drag is one step. |
| Zoom / scroll | Wheel = scroll time, Ctrl+wheel = zoom time, Shift+wheel = scroll pitch, Alt+wheel = zoom pitch, **Fit** button |
| Playhead | Red line; **Follow playhead** keeps it in view |

How to read a note: the solid block sits at the pitch it **will** be (target). A faint outline marks where it was
actually sung. A drawn note has no outline. The thin blue line is the captured pitch curve.

Adding a drawn note over another note trims or splits the old note so notes never overlap.

Buttons: **Detect Notes** rebuilds all notes from the captured pitch (throws away your edits; Undo brings them
back). **Snap All To Scale** moves every target to the nearest note of the Key/Scale.

## Controls

| Control | What it does |
|---|---|
| **Mode** | Live (scale snapping) or Edit (your notes). In Edit mode, anywhere without a note, or when the transport is stopped, the plugin falls back to Live tuning. Dragging or adding a note switches to Edit automatically. |
| **Key / Scale** | Notes allowed in Live mode, and the starting targets when notes are detected. |
| **Retune** | Speed of pitch changes. `0 ms` = instant robotic effect, `15-40 ms` = pop, `100+` = subtle. In Edit mode it smooths the jumps between notes. |
| **Amount** | 100 % full correction, 0 % none. |
| **Drift corr.** | Edit mode: 100 % flattens wobble inside a note (clean), 0 % keeps your natural drift and vibrato and only moves the note as a whole. |
| **Transpose** | Extra shift in semitones (+-12). |

## Limits

* Monophonic: one voice per instance.
* Latency about 35 ms (reported to FL Studio so recorded tracks line up). For live singing use direct monitoring;
  to reduce it raise `kMinPitchHz` at the top of `Source/AutoTuneCore.h`.
* Tracks about 85 Hz - 1 kHz. Capture holds up to 20 minutes per instance.
* Edits line up with the host timeline. If the host gives no playback position (for example the Standalone
  app), the plugin uses its own local clock from the moment audio starts. Capture and Edit then work, but
  notes line up only within that run, not with a host project timeline.
* Edits are saved inside the FL project (notes and the captured pitch), and restored when you reopen it.
  The Capture button is deliberately not saved: it always starts off.
* Corrections larger than about 7 semitones start to sound artificial. No formant control.

## What was and wasn't verified

Verified by compiling and running tests (`tests/`, no JUCE needed):
* Live engine: pitch accuracy ~0.1 cent, vibrato flattening, scales, loudness, no clicks, noise passthrough,
  any block size, 44.1/48/96 kHz (`offline_test.cpp`).
* Piano roll model and edit playback (`edit_test.cpp`): note detection (legato splits, dropouts bridged,
  blips ignored), split/merge, re-detecting only a changed region while keeping edits elsewhere, notes keyed to a
  host timeline that does not start at zero, dragging a note moves the output to the new pitch (within 1 cent),
  bypassed notes are untouched, drift correction 100 % vs 0 %, fallbacks to live tuning, block-size independence.
* Processor logic (undo/redo, auto-detect, sample-rate change) was exercised against a small stand-in for JUCE.

**Also checked:** the processor, editor and piano-roll sources (`PluginProcessor.cpp`, `PluginEditor.cpp`,
`PianoRollComponent.cpp`) compile against real JUCE 8.0.4 on Linux. The full VST3 was not linked or loaded in FL
Studio or Ableton here, and the mouse feel/layout was not viewed. Some first-build issues on Windows are still
possible.

Run the engine tests any time:
```
g++ -O2 -std=c++17 -ISource tests/offline_test.cpp -o offline_test && ./offline_test
g++ -O2 -std=c++17 -ISource tests/edit_test.cpp    -o edit_test    && ./edit_test
```
