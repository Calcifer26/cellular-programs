# Cellular Programs: animated paper explainers

Short animated films that explain research papers from the **Cellular Programs** course.

Author: **Mahmud Hossain Shanto**. Copyright (C) 2026 Mahmud Hossain Shanto. All rights reserved (see [LICENSE](LICENSE)).

## Films

| Film | Paper | Length | Watch |
|---|---|---|---|
| **Cell tumbling** | Ayushman M. et al., "Cell tumbling enhances stem cell differentiation in hydrogels via nuclear mechanotransduction", *Nature Materials* **24**, 312–322 (2025). [doi:10.1038/s41563-024-02038-0](https://doi.org/10.1038/s41563-024-02038-0) | 7:31 | [▶ play](https://calcifer26.github.io/cellular-programs/visualizations/cell-tumbling.html) · [▶ play (htmlpreview)](https://htmlpreview.github.io/?https://github.com/Calcifer26/cellular-programs/blob/main/visualizations/cell-tumbling.html) |

Each film has a voice-over and captions, so it can also be watched without sound.
On a phone, the "critical window" scene is easiest to read with the phone turned sideways; the film shows a hint at that point.
Keys on a laptop: Space plays and pauses, right/left arrow jump to the next/previous scene,
M switches the voice on and off, F switches to full screen.

## Why one HTML file?

Each film is a **single, self-contained HTML file**: the animation code, the 3D engine (three.js),
the fonts and the narration are all embedded in it. That means:

- it can be **sent as one file** (for example as an e-mail attachment) and opened in any browser;
- it **plays offline**, on a laptop or a phone, with nothing to install;
- the play link **cannot break** because of a missing extra file.

## Cell tumbling: what the film covers

1. **Two gels**: the same stem cells in a conventional hydrogel (CG, fixed crosslinks) and a sliding hydrogel (SG, crosslinks on sliding cyclodextrin rings); same bulk stiffness, but SG is softer at the scale of a cell.
2. **The tumble**: in SG the cell rocks and turns within minutes, driven by actomyosin contractility, ezrin and the LINC complex (RGD adhesion is not needed).
3. **The nucleus**: tumbling loads and stretches the nucleus: lamin A/C goes up, the PLA2 → arachidonic acid (ARA) signal is switched on, and chromatin gets packed (H3K9me3 and H3K27me3 up, less open chromatin in ATAC-seq).
4. **Days to weeks**: tumbling matters in days 0–3; blocking it then, or blocking the repressive marks, gives less cartilage by day 21; extra ARA gives more.
5. **Big picture**: the four timescales, the link to the lectures on differentiation and epigenetics, and what the study does not show yet.

Every scene shows its source on screen (figure numbers of the paper, or the lecture it connects to).
Lecture material referred to: *Cellular differentiation during development* (Lecture 7) and
*Cellular differentiation – epigenetics* (Lecture 8) of the Cellular Programs course.
The paper and the lecture slides are not included here; please use the links above.

## How the films are made

- **Animation**: [three.js](https://threejs.org/) (3D in the browser), with scenes, camera moves, labels and captions
  written in JavaScript. Separate layouts for laptop, phone upright and phone sideways.
- **Voice**: generated with the open-source text-to-speech model
  [Ming-3.0-TTS (0.5B)](https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5b) by inclusionAI (MIT licence),
  using its built-in voice **UK_George**, on a normal CPU. No model was trained or fine-tuned:
  the script is written with phonetic spellings where needed ("Meh-sen-kih-mal", "acto-myosin", "R, G, D"),
  several takes of each line are generated, and the take that speech recognition
  ([faster-whisper](https://github.com/SYSTRAN/faster-whisper)) understands best is kept.
- **Captions**: the same script, highlighted word by word in time with the voice.

The source files (animation code, narration script, voice and build scripts) are kept private.
If you are interested in them, please contact the author (GitHub: [Calcifer26](https://github.com/Calcifer26)).

## Credits and licences

- Animation: Mahmud Hossain Shanto. Narration: synthetic voice (Ming-3.0-TTS, UK_George).
- Embedded third-party parts keep their own licences: three.js (MIT), Archivo and IBM Plex Mono fonts (SIL Open Font License 1.1),
  Ming-3.0-TTS (MIT, © inclusionAI).
- All scientific content is based on the paper cited above. This is an unofficial student project and is not
  affiliated with the paper's authors or *Nature Materials*.
