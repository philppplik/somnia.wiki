<!-- Generated from docs/guide by scripts/wiki-sync.mjs. Edit the guide, not this page. -->

# Studios

Somnia is a set of studios in one app. Switch with the studio pill in the header. The AI panel on the side works in every studio.

Status of each studio is **Stable** or **Pre-release** as shown in the release notes of the version you run. When in doubt, check [Releases](https://github.com/philppplik/somnia/releases).

| Studio | Works on | Technical docs |
| --- | --- | --- |
| [Code](Studio-Code) | HTML, CSS, JS, TS and other text files; design, split and code views; live preview | [Live preview](https://github.com/philppplik/somnia/blob/main/docs/live-preview-architecture.md), [Modes](https://github.com/philppplik/somnia/blob/main/docs/studios/MODES.md), [Components](https://github.com/philppplik/somnia/blob/main/docs/features/component-system.md) |
| [Documents](Studio-Documents) | Word-style documents | [Documents rail](https://github.com/philppplik/somnia/blob/main/docs/DOCUMENTS-STUDIO-RAIL.md) |
| [Sheets](Studio-Sheets) | Spreadsheets | [Schema forms](https://github.com/philppplik/somnia/blob/main/docs/SCHEMA-FORMS.md), [Sheets shell](https://github.com/philppplik/somnia/blob/main/docs/concepts/sheets-shell-rail.md) |
| [Slides](Studio-Slides) | Presentations | [Slides packages](https://github.com/philppplik/somnia/blob/main/docs/studios/SLIDES-PACKAGE-1.md), [Slides shell](https://github.com/philppplik/somnia/blob/main/docs/concepts/slides-shell-panels.md) |
| [Sound](Studio-Sound) | Audio | [Sound](https://github.com/philppplik/somnia/blob/main/docs/studios/sound.md), [Sound shell](https://github.com/philppplik/somnia/blob/main/docs/studios/sound-shell.md) |
| [Video](Studio-Video) | Timeline, trim, titles, export | [Video](https://github.com/philppplik/somnia/blob/main/docs/studios/video.md), [Video shell](https://github.com/philppplik/somnia/blob/main/docs/studios/video-shell.md) |
| [Design](Studio-Design) | Artboards, SVG | [Design QA](https://github.com/philppplik/somnia/blob/main/docs/studios/design-qa.md), [Design shell](https://github.com/philppplik/somnia/blob/main/docs/studios/design-shell.md) |
| [Vector](Studio-Vector) | Paths, shapes, layers, pen tool | [Vector studio](https://github.com/philppplik/somnia/blob/main/docs/studios/vector-studio.md), [Vector tools](https://github.com/philppplik/somnia/blob/main/docs/studios/vector-tools.md) |
| [Photos](Studio-Photos) | Non-destructive raster editing | [Photos panels](https://github.com/philppplik/somnia/blob/main/docs/PHOTOS-STUDIO-PANELS.md), [Photos rail](https://github.com/philppplik/somnia/blob/main/docs/PHOTOS-STUDIO-RAIL.md) |
| [Vibe Space](Studio-Vibe-Space) | Autonomous agents with review and a board | [Vibe Space concept](https://github.com/philppplik/somnia/blob/main/docs/concepts/vibespace.md), [Vibe Space UI](https://github.com/philppplik/somnia/blob/main/docs/vibespace/ui.md), [Policy](https://github.com/philppplik/somnia/blob/main/docs/vibespace/policy.md) |
| [3D](Studio-3d) | Models, scenes, materials, rigs, glTF (**In development**, `int/beta5`) | [3D concept](https://github.com/philppplik/somnia/blob/main/docs/concepts/3d-studio.md), [.som3d format](https://github.com/philppplik/somnia/blob/main/docs/concepts/3d-studio-document.md) |
| [Animation](Studio-Animation) | Motion graphics, keyframes, masks, GIF/APNG/WebM export (**In development**, `int/beta5`) | [Animation concept](https://github.com/philppplik/somnia/blob/main/docs/concepts/animation-studio.md) |
| [Interface](Studio-Interface) | Screens, components, prototypes, handoff (**In development**, `int/beta5`) | [Interface concept](https://github.com/philppplik/somnia/blob/main/docs/concepts/interface-design-studio.md) |

## Concepts shared by all studios

- **Smart open.** Opening a file routes it to the matching studio, or asks. [Smart open](https://github.com/philppplik/somnia/blob/main/docs/SMART-OPEN.md).
- **Modes.** Studios can offer Design, Split and Code views. [Modes](https://github.com/philppplik/somnia/blob/main/docs/studios/MODES.md).
- **Blank start.** Every studio can start blank. Blank documents are in memory until saved. [Blank projects](https://github.com/philppplik/somnia/blob/main/docs/studios/blank-projects.md).
- **Shell.** Menus, rails, panels and the header are described per studio as data. [Studio shell](https://github.com/philppplik/somnia/blob/main/docs/concepts/studio-shell.md).
- **Commands.** Every action is a command with an id. [UI commands](https://github.com/philppplik/somnia/blob/main/docs/ui-commands.md).
- **Versions (git).** [Git contract](https://github.com/philppplik/somnia/blob/main/docs/git/CONTRACT.md).
- **Collaboration.** [Live collaboration](https://github.com/philppplik/somnia/blob/main/docs/collaboration.md).

## Boundaries

What each studio is not. Taken from the release-checked wiki baseline of 2026-10-13.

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

### Opening and blank documents

File intake validates content as well as extensions. Manual studio selection can take precedence over automatic routing. Unsupported content should report a limitation rather than silently claim a conversion.

Blank creation adds a uniquely named tab; it does not overwrite a file or replace the project. Code starts with an empty page, office studios with minimal documents, Sound with a silent buffer, and Video with an empty edit list. Export/save before closing. Native dialogs, codecs and worker/WASM behavior need target-desktop verification.

### Modes

Use the **View** menu for Code's Design/Split/Code surfaces. Markdown uses Preview/Split/Source. The documented mode memory is per document and studio for the session. It does not change file contents, undo history or AI approval.
