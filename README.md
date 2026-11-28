# AI-engineered magnetic 3D-cinema clip-on

> A 3.3 g clip-on that snaps polarised 3D-cinema film onto prescription glasses with six hidden magnets, designed without CAD by directing AI agents in Blender.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=tex&logoColor=white) ![Blender](https://img.shields.io/badge/Blender-E87D26?logo=blender&logoColor=white) ![Platform](https://img.shields.io/badge/platform-macOS-blue) ![Status](https://img.shields.io/badge/status-in%20progress-yellow)

<p align="center"><img src="docs/img/page1.png" width="32%"> <img src="docs/img/page2.png" width="32%"> <img src="docs/img/render_3q.jpg" width="32%"></p>

Full report: [`report/AI_Engineered_3D_Clipon_Report.pdf`](report/AI_Engineered_3D_Clipon_Report.pdf), 23 pages, built from LaTeX.

| 21 | 108 | 27 days | 0.002 mm | 97.4 % |
|:-:|:-:|:-:|:-:|:-:|
| design versions | prompts | 1–27 Oct 2026 | modelled median gap, clip to steel | of each lens left clear |

## At a glance

| | |
|---|---|
| **What** | A printed holder that puts flat cinema 3D film in front of prescription glasses |
| **Stack** | AI-directed Blender/Python modelling, LaTeX report, Python scripts |
| **Status** | Prototype: v15.1 is sliced; the dry fit is still pending |
| **Run it** | Read the report PDF; there is no app to run |

## Features

- Six Ø4×1 mm neodymium magnets sit in rear pockets and snap onto a steel frame.
- Film loads from the back into a 0.4 mm slot and stays behind retaining lips.
- v15.1 is 144 mm wide, 3.26 g PLA, sliced for an Ultimaker 2+ at 0.1 mm layers (2 h 9 min).
- 21 versions passed seven analysis gates before a print file was allowed.
- 108 prompts are curated in `prompts/original_prompts.md`; a reusable playbook is in `prompts/PROMPT_PLAYBOOK.md`.
- A separate guide covers plastic, titanium and rimless frames with a mechanical clamp.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| Steel-frame magnetic design (v15.1) | ✅ Done | 144 mm wide, 3.26 g PLA, six magnets |
| Slicing for Ultimaker 2+ | ✅ Done | 0.1 mm layers, 2 h 9 min |
| Report PDF and prompt playbook | ✅ Done | 23-page LaTeX report with charts and figures |
| Printing and dry fit on the real glasses | 🚧 In progress | Section 8 of the report is reserved for it |
| Measured magnet pull and first movie night | ⏳ Planned | The report will be updated after the part arrives |

## Quick start

Prerequisites: a PDF reader for the report. Rebuilding the report needs XeLaTeX with the macOS fonts Charter, Avenir Next and Menlo; the Python scripts need Python 3.

1. Read [`report/AI_Engineered_3D_Clipon_Report.pdf`](report/AI_Engineered_3D_Clipon_Report.pdf) for the problem, method and evidence.
2. To build the report from source, run `make -C report`.
3. To make one for your own glasses, follow Part II of the report, then use [`prompts/PROMPT_PLAYBOOK.md`](prompts/PROMPT_PLAYBOOK.md) and, for non-magnetic frames, [`guide/NON_METAL_FRAMES.md`](guide/NON_METAL_FRAMES.md).
4. Treat the STL and film template in `files/` as reference only: they fit the original glasses.

## Project structure

```text
.
├── report/      # LaTeX source, compiled PDF, charts and figures
├── guide/       # Clamp route for non-magnetic frames
├── prompts/     # Prompt playbook and the original 108 prompts
├── files/       # Example STL and 1:1 film template, reference only
├── scripts/     # Prompt curation, figure collection, charts and gates
└── docs/img/    # Images used in this README
```

## Tech stack

- Blender driven by headless Python scripts, directed by AI coding agents.
- NumPy, SciPy and Matplotlib for geometry checks and charts.
- LaTeX with XeLaTeX for the report.
- PLA printing with 0.1 mm layers and small neodymium magnets.

## Why this repo exists

1. To show how the work was framed, how every confident answer was questioned, and how several AI models were run as one engineering team.
2. To help others build a clip-on for their own glasses, including frames that are not magnetic.

## How it works

The problem: cinema 3D glasses worn over prescription glasses slide, press on the nose and tilt the film. A first attempt cut film from cinema glasses and glued on Coke-can aluminium hooks; super glue fogged the film. That failure set three rules: no CA glue near the film, the film stays flat (it may bow one way, never dome), and the attachment must be repeatable.

The steel frame itself became the fixture. One main AI model wrote Blender/Python and kept the context; other models did reviews and bounded jobs. Photos with a coin and grid paper, plus hand-drawn outlines, supplied scale and shape. Every version had to pass seven analysis gates before a print file existed.

<p align="center"><img src="docs/img/prompt_anatomy.png" width="90%"></p>
<p align="center"><img src="docs/img/version_timeline.png" width="90%"></p>
<p align="center"><img src="docs/img/version_changes.png" width="90%"></p>

## How the AI was questioned

Only one of the 108 prompts stated the goal. 58 (54 %) were checks rather than build steps: 25 asked for verification, 17 corrected a specific defect, often with markup on a screenshot, and 16 challenged a claim. Short examples:

> "why this gap? any reasoning ? you kept it even tho you know thats visible from your analysis ?" — the clip back was rebuilt from the true steel surface; final median gap is 0.002 mm.

> "the magnet hol is like slanty cylinder i dont think whats how a magnet hole should be ??" — the pockets were made square to the steel and blind from the front.

> "are you sure? … the magnets i bought felt not that strong" — the hold model was rebuilt, 20 magnets were stuck on the real rims to test, and the design moved to six.

Every prompt, lightly curated: [`prompts/original_prompts.md`](prompts/original_prompts.md).

## Evidence

The report records the true-scale campaign with grid paper, a coin and retailer sizes; 3 of 4 sources agree on ×1.011. Hand-cut film lines were smoothed after a prompt objected to making the user cut photo-trace wiggles. The report also shows margins, fit overlays and version-by-version changes.

<p align="center"><img src="docs/img/margins.png" width="80%"> <img src="docs/img/scale_evidence.png" width="80%"></p>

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
