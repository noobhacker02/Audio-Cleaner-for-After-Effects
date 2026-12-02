# Audio Cleaner for After Effects

An open-source ExtendScript panel for Adobe After Effects that finds the silent parts of your audio and trims or isolates them on a video or still layer. Useful for interviews, voiceovers and tutorials where cutting out long silences by hand is tedious.

Made by EAT (Talha). I built it after studying existing silence-remover tools and ideas, with a simpler interface of my own. Credit to the tools that inspired the concept. This version is for public and educational use.

## Features

- **Silence detection:** converts the comp audio to keyframes using After Effects' built-in "Convert Audio to Keyframes" command (the script tries the menu name in several languages), then reads the amplitude values.
- **Adjustable threshold:** slider from 0 to 10, default 1.0, labelled "Silence Threshold (dB)".
- **Audio padding:** slider from 0 to 60 frames, default 5, to avoid abrupt cuts.
- **Modes**, selected with two checkboxes:
  - Default: keep the sound, remove the silence (segments are re-sequenced so there are no gaps).
  - **Keep Gaps:** cut the layer but do not ripple delete, so timing is preserved.
  - **Invert:** keep the silent parts instead of the sound.
  - Invert and Keep Gaps can be combined.
- Segments are created as duplicated layers named `Segment_N` (or `Silent_Segment_N` in invert mode), and the work is wrapped in one undo group.
- Panel window with instructions, sliders and a single "Start Cleaning" button.

## How to use

1. Download `AudioCleaner_V1_by_EAT.jsx`.
2. Open After Effects and open a composition that contains your video/still layer and an audio layer.
3. Go to `File > Scripts > Run Script File...` and choose the `.jsx` file. The Audio Cleaner window opens (as a palette window).
4. Select the video/still layer you want to trim. If none is selected, the top layer is used.
5. Set the audio padding and silence threshold, and tick Keep Gaps and/or Invert if needed.
6. Click **Start Cleaning**.

If something goes wrong, the script shows an error dialog; check that the comp has an audio layer and that a layer to edit is selected. You can undo the whole run with one Undo.

## Project structure

| File | Purpose |
|---|---|
| `AudioCleaner_V1_by_EAT.jsx` | The complete script: audio analysis, layer cutting and the UI |
| `LICENSE` | MIT |

## Roadmap

Planned ideas from the author: documentation and a quick-start guide, a preview-before-cutting feature, and UI improvements.

## Feedback

Issues and pull requests are welcome. Feel free to fork it, report bugs or suggest features.

## License

MIT, see [LICENSE](LICENSE).

Made by EAT - Talha (more like with AI).
