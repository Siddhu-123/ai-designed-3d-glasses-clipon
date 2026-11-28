<a id="readme-top"></a>

<div align="center">

<h1>AI-engineered magnetic 3D-cinema clip-on</h1>

<p><b>A 3.3 g clip-on that snaps polarised 3D-cinema film onto prescription glasses with six hidden magnets.</b><br/>
Designed without CAD by directing AI agents in Blender: 21 versions, 108 prompts and a final 0.002 mm modelled median gap to the steel.</p>

<p>
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=tex&logoColor=white) ![Blender](https://img.shields.io/badge/Blender-E87D26?logo=blender&logoColor=white) ![Platform](https://img.shields.io/badge/platform-macOS-blue) ![Status](https://img.shields.io/badge/status-in%20progress-yellow)

</div>

<p align="center"><img src="docs/img/render_3q.jpg" alt="Three-quarter render of the magnetic clip-on" width="900" /></p>

Full report: [`report/AI_Engineered_3D_Clipon_Report.pdf`](report/AI_Engineered_3D_Clipon_Report.pdf), 23 pages, built from LaTeX.

| 21 | 108 | 27 days | 0.002 mm | 97.4 % |
|:-:|:-:|:-:|:-:|:-:|
| design versions | prompts | 1–27 Oct 2026 | modelled median gap, clip to steel | of each lens left clear |

## Highlights

- **No CAD.** Blender was driven by headless Python scripts written and reviewed by AI coding agents.
- **Measured, not guessed.** A coin-and-grid campaign set scale, with 3 of 4 sources agreeing on ×1.011.
- **Seven gates per version.** 21 versions were analysed before a print file was allowed.
- **A questioned process.** 58 of the 108 prompts (54 %) were checks rather than build steps.
- **Documented for reuse.** A 23-page LaTeX report and prompt playbook cover the magnetic route and non-magnetic frames.

## Features

- **Six hidden magnets.** Ø4×1 mm neodymium discs sit in rear pockets and snap onto a steel frame.
- **Rear film loading.** Film loads from the back into a 0.4 mm slot and stays behind retaining lips.
- **A ready-to-slice version.** v15.1 is 144 mm wide, 3.26 g PLA, sliced for an Ultimaker 2+ at 0.1 mm layers (2 h 9 min).
- **Gated design.** 21 versions passed seven analysis gates before a print file was allowed.
- **108 curated prompts.** Stored in `prompts/original_prompts.md`, with a reusable playbook in `prompts/PROMPT_PLAYBOOK.md`.
- **A route for other frames.** A separate guide covers plastic, titanium and rimless frames with a mechanical clamp.

<table>
<tr>
<td align="center"><img src="docs/img/page1.png" width="100%" alt="First page of the report" /></td>
<td align="center"><img src="docs/img/page2.png" width="100%" alt="Second page of the report" /></td>
</tr>
<tr>
<td align="center"><i>Report page 1</i></td>
<td align="center"><i>Report page 2</i></td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
  A["Photos with coin and grid paper"] --> B["Scale and outline from agent review"]
  B --> C["AI-directed Blender Python model"]
  C --> D["Seven analysis gates"]
  D --> E["Next version"]
  E --> C
  D --> F["Sliced STL for Ultimaker 2+"]
  G["108 curated prompts"] --> C
```

Cinema 3D glasses worn over prescription glasses slide, press on the nose and tilt the film. A first attempt cut film from cinema glasses and glued on Coke-can aluminium hooks; super glue fogged the film. That failure set three rules: no CA glue near the film, the film stays flat (it may bow one way, never dome), and the attachment must be repeatable. The steel frame became the fixture: one main AI model wrote Blender/Python and kept the context, other models did reviews and bounded jobs, and photos with a coin and grid paper plus hand-drawn outlines supplied scale and shape. Every version had to pass seven analysis gates before a print file existed.

<p align="center"><img src="docs/img/prompt_anatomy.png" width="90%" alt="Anatomy of a prompt used to direct the design" /></p>
<p align="center"><img src="docs/img/version_timeline.png" width="90%" alt="Timeline of the 21 design versions" /></p>
<p align="center"><img src="docs/img/version_changes.png" width="90%" alt="Changes made at each design version" /></p>

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| Steel-frame magnetic design (v15.1) | ✅ Done | 144 mm wide, 3.26 g PLA, six magnets |
| Slicing for Ultimaker 2+ | ✅ Done | 0.1 mm layers, 2 h 9 min |
| Report PDF and prompt playbook | ✅ Done | 23-page LaTeX report with charts and figures |
| Printing and dry fit on the real glasses | 🚧 In progress | Section 8 of the report is reserved for it |
| Measured magnet pull and first movie night | ⏳ Planned | The report will be updated after the part arrives |

## Quick start

Prerequisites: a PDF reader for the report. Rebuilding the report needs XeLaTeX with the macOS fonts Charter, Avenir Next and Menlo; the Python scripts need Python 3. There is no app to run.

1. Read [`report/AI_Engineered_3D_Clipon_Report.pdf`](report/AI_Engineered_3D_Clipon_Report.pdf) for the problem, method and evidence.
2. To build the report from source, run:

   ```sh
   make -C report
   ```

3. To make one for your own glasses, follow Part II of the report, then use [`prompts/PROMPT_PLAYBOOK.md`](prompts/PROMPT_PLAYBOOK.md) and, for non-magnetic frames, [`guide/NON_METAL_FRAMES.md`](guide/NON_METAL_FRAMES.md).
4. Treat the STL and film template in `files/` as reference only: they fit the original glasses.

## Project structure

<details>
<summary><b>Project structure</b></summary>

```text
.
├── report/      # LaTeX source, compiled PDF, charts and figures
├── guide/       # Clamp route for non-magnetic frames
├── prompts/     # Prompt playbook and the original 108 prompts
├── files/       # Example STL and 1:1 film template, reference only
├── scripts/     # Prompt curation, figure collection, charts and gates
└── docs/img/    # Images used in this README
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| Modelling | Blender driven by headless Python scripts, directed by AI coding agents |
| Analysis and charts | NumPy, SciPy and Matplotlib for geometry checks and charts |
| Report | LaTeX with XeLaTeX |
| Hardware | PLA printing at 0.1 mm layers and small neodymium magnets |

## Why this repo exists

1. To show how the work was framed, how every confident answer was questioned, and how several AI models were run as one engineering team.
2. To help others build a clip-on for their own glasses, including frames that are not magnetic.

## How the AI was questioned

Only one of the 108 prompts stated the goal. 58 (54 %) were checks rather than build steps: 25 asked for verification, 17 corrected a specific defect, often with markup on a screenshot, and 16 challenged a claim. Short examples:

> "why this gap? any reasoning ? you kept it even tho you know thats visible from your analysis ?" — the clip back was rebuilt from the true steel surface; final median gap is 0.002 mm.

> "the magnet hol is like slanty cylinder i dont think whats how a magnet hole should be ??" — the pockets were made square to the steel and blind from the front.

> "are you sure? … the magnets i bought felt not that strong" — the hold model was rebuilt, 20 magnets were stuck on the real rims to test, and the design moved to six.

Every prompt, lightly curated: [`prompts/original_prompts.md`](prompts/original_prompts.md).

## Evidence

The report records the true-scale campaign with grid paper, a coin and retailer sizes; 3 of 4 sources agree on ×1.011. Hand-cut film lines were smoothed after a prompt objected to making the user cut photo-trace wiggles. The report also shows margins, fit overlays and version-by-version changes.

<table>
<tr>
<td align="center"><img src="docs/img/margins.png" width="100%" alt="Margin measurements in the report" /></td>
<td align="center"><img src="docs/img/scale_evidence.png" width="100%" alt="Scale evidence from the coin and grid campaign" /></td>
</tr>
<tr>
<td align="center"><i>Margins</i></td>
<td align="center"><i>Scale evidence</i></td>
</tr>
</table>

## Build one for your glasses

| Case | Route |
|---|---|
| **Steel frame** (a fridge magnet sticks) | Follow Part II of the report: prerequisites, 10-step procedure and prompt pack. |
| **Plastic / titanium / rimless** | Use a clamp that grips from all sides: top hooks, bottom lips and side tabs. See [`guide/NON_METAL_FRAMES.md`](guide/NON_METAL_FRAMES.md). |
| **Copy-paste prompts** | [`prompts/PROMPT_PLAYBOOK.md`](prompts/PROMPT_PLAYBOOK.md) |
| **Example files** | [`files/`](files/): final clip as a light STL and a 1:1 film template. They fit the original glasses only. |

Prerequisites in short: your glasses, passive polarised cinema 3D glasses, a phone camera, grid paper and a coin, Blender plus an AI coding agent that can run it, a 3D printer (0.1 mm layers), calipers or a ruler, and 2-part epoxy. The magnetic route also needs about 10 Ø4×1 mm N52 discs. The example STL is a light copy (25,000 triangles, within 0.019 mm of the print file); print the film template at 100 % and check that its 50 mm bar measures 50 mm.

**Safety:** never use super glue near the film, because its fumes fog it. Never walk around or drive wearing 3D film. Stop if the clip presses on your nose or cheeks.

## Credits

B S Siddhartha, October 2026. The design workspace (Blender scenes, every version and all analyses) is kept private; this repo carries the story, method and playbook.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
