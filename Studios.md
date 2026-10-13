# Studios

A studio selects the workspace and tools for a document. A view mode selects a surface inside that studio. Switching studios or modes is not a save or file conversion.

The source registry contains Code, Documents, Sheets, Slides, Sound, Video, Design, Vector and Photos. The alpha line also adds the Vibespace agent workspace. PDF editing is a document/media workflow; do not assume that every file format has a separate registered studio.

| Workspace | Main workflow | Important boundary |
| --- | --- | --- |
| Code | HTML/CSS and text/code files; Design, Split, Code | Visual editing is not a universal JSX/TSX renderer |
| Documents | DOCX pages and supported text editing | Arbitrary Word layout/formatting fidelity is not guaranteed; save a copy |
| Sheets | XLSX cell/formula workflow | Not a claim of complete Excel compatibility |
| Slides | PPTX preview and supported text-run editing | Not a general slide-layout, notes or rich-text editor |
| Sound | Audio waveform, selection, processing and WAV copy export | Not a multitrack recording/mixer session |
| Video | Clip timeline, trim/split/reorder, supported titles/transitions and export | Codec support is platform-dependent; export is a rendered video, not a saved edit list |
| Design | Artboard and layer workspace (`.somdesign`) | Separate from the SVG/Vector document model |
| Vector | SVG shapes, paths, nodes and supported SVG/PNG export | Import/export is bounded, not arbitrary SVG feature preservation |
| Photos | Raster editing and experimental JPEG/PNG development | RAW development and durable Lightroom-style sidecars are not established |
| Vibespace (alpha) | Consent-gated local agent work | Computer use is preparation only, unavailable in the checked alpha |

## Opening and blank documents

File intake validates content as well as extensions. Manual studio selection can take precedence over automatic routing. Unsupported content should report a limitation rather than silently claim a conversion.

Blank creation adds a uniquely named tab; it does not overwrite a file or replace the project. Code starts with an empty page, office studios with minimal documents, Sound with a silent buffer, and Video with an empty edit list. Export/save before closing. Native dialogs, codecs and worker/WASM behavior need target-desktop verification.

## Modes

Use the **View** menu for Code's Design/Split/Code surfaces. Markdown uses Preview/Split/Source. The documented mode memory is per document and studio for the session. It does not change file contents, undo history or AI approval.

## Technical guides

[Studio modes](https://github.com/philppplik/somnia/blob/main/docs/studios/MODES.md) · [Blank projects](https://github.com/philppplik/somnia/blob/main/docs/studios/blank-projects.md) · [Studio source registry](https://github.com/philppplik/somnia/tree/main/phase1/src/lib/studios) · [Video](https://github.com/philppplik/somnia/blob/main/docs/studios/video.md) · [Sound](https://github.com/philppplik/somnia/blob/main/docs/studios/sound.md)

Read each guide's baseline/status. Older notes can predate later integration. For alpha runtime changes, use the release-specific notes linked in [[Roadmap and Releases]].