# Sphere Studio — SFX Integration Demo v1.0

A separate demo build extending the current Sphere Studio v2.8.0 Phase 3 project with an editable sound-effects track powered by the Wyzowl SFX Kit.

## What's included

- Selectable SFX sample library: whoosh, riser, shimmer, impact, materialise, and UI click.
- Timeline cue placement using each sound's `sync.at` metadata.
- Cue list with event time, calculated start time, sync semantics, gain, playback-rate controls within each sound's permitted adaptation range, and voiceover-level guidance.
- Automatic sample cue builder for photo reveals and scene transitions.
- Individual sound preview and SFX-track preview.
- Web Audio scheduling against the same timeline clock used by slideshow playback.
- Mixed MP4 export path that combines the existing background soundtrack with SFX into one audio stream.
- SFX clip persistence in the editable Sphere Studio project JSON.

## Run it

1. Open `Sphere_Studio_SFX_Demo_v1.0.html` in a modern desktop browser.
2. Add two or more photographs.
3. Open **Make a video** and use the scene timeline.
4. Under **Sound effects · SFX Kit**, choose **Build demo cues** or add an effect at the current timeline event time.
5. Adjust clip gain and playback rate where the selected sound allows it.
6. Use the per-cue play button or **Preview SFX track**.
7. Export with **Create MP4 video**. The browser must support `MediaRecorder`, canvas `captureStream()`, Web Audio, and MP4/H.264 recording.

## Sound assets and licence

This demo references six verified sound IDs and file paths from [wyzowl/sfx-kit](https://github.com/wyzowl/sfx-kit). The source repository declares the sound library and metadata under **CC0 1.0 Universal**. The WAV files are fetched lazily from `raw.githubusercontent.com` when first previewed or exported; an internet connection is required for SFX playback/export. The full 320-sound library is not bundled.

The selected cue metadata is recorded in `SFX_KIT_MANIFEST.json`. The repository's `sounds.json` and `GUIDE.md` remain the source of truth.

## Sync and mixing model

For a visual event at time `T`, the effect's start is calculated from its metadata:

```text
start = T - sync.at
```

Playback-rate changes scale the sync offset as well as the audio duration. The cue list also shows `under_voiceover_db` as guidance. This demo does **not** perform automatic speech detection or automatic voiceover ducking because the existing Sphere Studio project has no voiceover track.

## Project compatibility and scope

- This is a new demo file. The existing `Sphere_Studio_v2.8.0.html` is not overwritten.
- It is based on the current Library copy of Sphere Studio v2.8.0, which includes the Phase 3 timeline, soundtrack synchronization, Sphere Reveal insertion, and guarded MP4 export.
- Saved project JSON stores SFX cue metadata, not downloaded WAV binaries. Reloading a project still requires internet access for SFX assets.
- MP4 export availability depends on browser codec support. The demo stops rather than silently exporting a WebM file with an `.mp4` extension.

## Validation status

- JavaScript syntax check: passed.
- SFX IDs, sync points, file paths, and selected asset paths: checked against the public repository metadata and directory listings.
- Full interactive audio playback and MP4 render: not yet verified in a real browser session. Perform the checks above before production use.
