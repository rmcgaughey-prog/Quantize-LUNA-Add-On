# Quantize for LUNA

**Make audio loops and MIDI parts share the same groove.**

Capture timing from an audio or MIDI clip, apply it to selected clips and notes, and dial in timing, swing and MIDI accents. Save grooves to use again in your next session.

**R-McG · Version 0.5.0 · Editing / MIDI / Workflow**

## What it adds to LUNA

LUNA already provides grid quantize, swing, strength and range controls. Quantize adds groove capture from audio or MIDI, a reusable groove library, supported groove-file imports, and independent timing and MIDI velocity amounts. Apply the same groove across selected audio clips and MIDI notes, with a preview before you commit the edit.

Includes 12 original grooves and a compact interface built with the official LUNA UI kit. Imported and captured grooves stay in **My Grooves** for your next session.

## Install

Requires LUNA 3.1.2 or later. Tested on macOS; Windows has not been verified.

1. Choose **Install in LUNA** on the [Quantize page in UA Universe](https://universe.uaudio.com/discover/gh_com.rmcg.quantize), or [download Quantize 0.5.0](https://github.com/rmcgaughey-prog/Quantize-LUNA-Add-On/releases/download/v0.5.0/Quantize-LUNA-0.5.0.lunaaddon) and open the `.lunaaddon` file in LUNA.
2. Complete LUNA’s install or update prompt. Save important grooves separately before replacing an existing installation; LUNA may reset Add On storage during replacement.
3. Open a session, then choose **Add Ons → Windows → Quantize**. If the new version is not shown, save and close your session, then relaunch LUNA.

No Node.js installation, API key or additional plug-in is required.

## First groove transfer

1. Select a short reference phrase on one audio track, or select reference MIDI notes.
2. Choose **Capture Audio Groove** for audio or **Capture Groove** for MIDI. Review the detected hits, choose the base grid, name the groove and save it.
3. Select a destination timeline range across the audio and instrument tracks you want to tighten. Choose **Apply to Selection…**.
4. Review each audio clip’s hits, choose its LUNA algorithm and set **Timing**. A partial amount can retain more of the original feel.
5. Stop playback and recording, then choose **Apply to Selection**. Compare the result; the whole audio/MIDI operation is one LUNA Undo step.

The main window’s bottom **Apply Groove / Apply Quantize** button applies MIDI only. Use **Apply to Selection…** for audio or a mixed selection.

Audio can use Polyphonic, Monophonic, LUNA Razor Blade, LUNA Polyphonic or Varispeed. Varispeed intentionally changes pitch with timing; the other choices preserve the pitch of the prepared audio.

## Use a groove

1. Choose a library groove, or select **Straight** or **Swing** and a grid.
2. Select a timeline range across the audio and instrument tracks to tighten. Click **Apply to Selection…**.
3. Review each audio clip’s detected hits. Adjust **Sensitivity**, edit hit times, or use **Add Hit**. Unchecking a hit locks its position where native marker spacing permits.
4. Adjust **Timing**, **Safe Range**, **Max Move** and **Anchor**, and choose the audio algorithm. The panel shows proposed changes and the largest audio move in milliseconds.
5. Stop playback and recording, then click **Apply to Selection**. The complete operation is one LUNA Undo step. The main window’s **Apply Groove / Apply Quantize** button applies its MIDI preview only.

**Timing** controls how far events move toward the groove. **Velocity** transfers MIDI accents independently when the groove contains them. **Safe Range** protects events already close to their target; **Max Move** limits displacement. Both use a percentage of a grid step. **Session bars** keeps a shared musical phase; **Clip start** restarts the pattern for each clip.

## Capture and import

For MIDI, select reference notes and choose **Capture Groove**. For audio, select a continuous mono or stereo phrase on one track and choose **Capture Audio Groove**. Review the hits, choose the base grid, name the groove, and save it. The selection start defines the audio groove’s phase. Capture reads the current clip playback, including tempo conform, existing warps and pitch processing.

**Find Installed Grooves** scans folders you choose or approve. Supported DigiGroove `.grv` and groove JSON files are imported directly. MIDI files prompt for a track and base grid. Formats needing conversion, including Ableton `.agr` and FL Studio `.fsc`, must first be exported as MIDI in their source application. Once imported, grooves remain in **My Grooves** without rescanning. No third-party DAW groove library is included.

## Audio handling and limits

Affected audio tracks receive duplicate playlists, leaving their original versions editable. Existing processing is preserved in a working audio print before the new editable warp map is applied. Use LUNA’s track versions to compare results. Previously warped clips can be processed again. Clip gain and plain fades are preserved; track inserts and mixer processing remain separate.

Audio analysis supports mono/stereo PCM WAV or AIFF playback, phrases up to two minutes within one time signature, and a 256 MiB source/batch budget. LUNA’s 30 ms anchor-spacing constraint means close hits can share anchors. Complex comps, crossfades and licensed ARA/clip-effect combinations have limited coverage and may be rejected. Review detections on musical material.

Stereo channels use one timing map. Separate clips use independently detected hits; this is not a shared phase-coherent workflow for multi-microphone drums.

## Privacy

Quantize runs locally. It has no analytics, cloud processing, external network services or embedded credentials. It reads selected clip audio and approved groove folders, edits the selected session when Apply is used, and stores grooves, favorites and approved folder paths in the Add On’s local storage. Local library data is not included in this repository or sent to a server. Back up important grooves separately before reinstalling or replacing an Add On.

## License

Quantize is provided by R-McG under `LICENSE.txt`. The included LUNA Builder SDK retains its own terms in `THIRD-PARTY-NOTICES.txt`. Imported third-party groove files remain subject to their owners’ terms.
