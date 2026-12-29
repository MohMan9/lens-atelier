<h1 align="center">lens-atelier</h1>

<p align="center">
  <a href="https://github.com/MohMan9/lens-atelier"><img src="https://img.shields.io/github/stars/MohMan9/lens-atelier?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/MohMan9/lens-atelier"><img src="https://img.shields.io/github/last-commit/MohMan9/lens-atelier" alt="Last commit"></a>
  <a href="https://github.com/MohMan9/lens-atelier/issues"><img src="https://img.shields.io/github/issues/MohMan9/lens-atelier" alt="Open issues"></a>
  <a href="https://github.com/MohMan9/lens-atelier"><img src="https://img.shields.io/github/languages/top/MohMan9/lens-atelier" alt="Top language"></a>
</p>

<p align="center">A cinematic storyboard and video-prompt planning Agent Skill that turns a story, a character, or a reference image into shot plans, complete Chinese video prompts, and a local HTML workspace.</p>

---

## Table of contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

`lens-atelier` is a repository that mirrors the **CINEMA DNA** project (also shipped as the `cinema-dna-21x9x3` skill, version 3.2.3). It is an Agent Skill for planning cinematic image generation, storyboards, AI directing, and video generation. It focuses on the work that comes before a model is run: deciding where the camera stands, what each shot must tell the viewer, how the look stays consistent across shots, and how the final prompt is written.

The skill does not ship its own image or video model, API keys, or paid generation service. Actual image and video output depends on the backend available in your environment.

## What it does

Given a sentence of story, a character, a location, or a reference image, the skill:

1. Clarifies the event and what must stay continuous (look, identity, prop ownership, space).
2. Plans shots as single frames, triptychs, or nine-shot storyboards.
3. Produces a full Chinese video prompt for each segment, with the fixed nine-section layout.
4. Delivers TXT files and an HTML workspace that shows storyboards and prompts together.

Image or video generation is done by whatever model the environment provides. If you only want prompts, you can say so and no media is generated.

## Features

| Capability | Details |
| --- | --- |
| Output modes | Single frame (1 wide frame), triptych (3 frames + 1 vertical strip), nine-shot (9 frames + 3 triptychs + 1 3×3 overview) |
| Aspect target | Cinematic widescreen, default about 2.39:1; exact 21:9 or pixel sizes must be specified by the user |
| Fixed Chinese prompt | Nine sections: segment task, asset binding, scene and start state, shot timeline, camera and focus, performance and physical feedback, light and look, sound and dialogue, end state and limits |
| Structure check | `scripts/check_prompt_template.py` checks structure and language, not video quality |
| Continuity | Separates style, identity, and per-shot state; records prop ownership and spatial basis |
| Camera vocabulary | Distinguishes camera movement, pan, tilt, zoom, and focus pull |
| Video target | Written with Seedance 2.5 as the primary profile; other backends are adapted to their actual inputs |
| HTML workspace | Offline page showing shots, reference roles, and prompts, with copy and TXT download |
| Storyboard rehearsal | Browser-based rehearsal tool for arranging images, asset folders, and generation groups |
| Nine-shot compositing | Python + Pillow backend, plus a PowerShell entry point on Windows |
| Case material | Example triptychs and a racing short-film case under `cases/` |

## Quick start / Installation

Clone the repository:

```bash
git clone https://github.com/MohMan9/lens-atelier.git
cd lens-atelier
```

Install the optional Python dependencies used by the storyboard scripts:

```bash
pip install -r scripts/requirements-storyboard.txt
```

To use the skill with an Agent that supports skill folders, copy or link the skill files into that agent's skill location according to its own rules. The installed skill identifier is `cinema-dna-21x9x3`.

After installation, you can invoke it in a session:

```text
使用 $cinema-dna-21x9x3。
把“清晨，一位旅人隔着车窗看见即将离开的家乡”设计成三个连续电影镜头。
先给完整中文提示词，写清导演构图、运镜、光线、胶片质感与镜头衔接。
```

Open the HTML workspace without a server. Download the repository as a ZIP, extract it completely, and open:

```text
examples/分镜与提示词.html
```

GitHub's file view shows source code only; the page works after the ZIP is extracted.

## Usage

### Example requests

Three shots from one event:

```text
使用 $cinema-dna-21x9x3。
清晨的老公寓，一家人已经开始吃饭，一个人却迟迟没有入座。
生成三个连续镜头，暖色自然光，人物始终在做事。
三个镜头要有不同的观看位置，保留独立源图，再拼成纵向三联。
```

Prompts only, no image generation:

```text
使用 $cinema-dna-21x9x3。
设计一组雨中赛车的三联镜头，强调速度、视线阻挡和赛场压力。
只给精简的中文镜头说明与完整中文提示词，不生成图片。
```

Repair a single failed shot:

```text
第 5 镜的人物服装和第 1 镜不一致。
只修第 5 镜，保留它原有的剧情功能、动作、机位和光线。
其他镜头不重做，替换完成后重新拼版。
```

### Build the HTML workspace

Maintainers can generate the workspace from an existing shot list and TXT prompts:

```bash
python scripts/build_prompt_html.py 任务目录/交付清单.json
```

The delivery list format and path rules are described in [references/delivery-contract.md](references/delivery-contract.md).

### Check a prompt

```bash
python scripts/check_prompt_template.py <your-prompt>.txt
```

The checker reports missing or empty sections, leftover placeholders, and English text in the prompt body.

### Compose a nine-shot storyboard

Python (Pillow backend, works on macOS and Linux):

```bash
python scripts/compose_nine_shot_storyboard.py
```

Windows (PowerShell entry point):

```powershell
.\scripts\compose-nine-shot-storyboard.ps1
```

See [references/九镜拼版使用说明.md](references/九镜拼版使用说明.md) for the Chinese run notes.

### Storyboard rehearsal

Build the rehearsal page from its template:

```bash
python scripts/build_rehearsal_html.py
```

Then open `分镜预演台/分镜预演台.html` in a browser. The rehearsal tool stores its project locally in the browser, so export a project JSON before moving to another device.

<details>
<summary>Output modes at a glance</summary>

| Mode | Use it for | Delivery |
| --- | --- | --- |
| Single frame | One visual direction or key moment | 1 wide frame |
| Triptych | Three information changes within one event | 3 frames + 1 vertical strip |
| Nine-shot | A continuous action, relationship, or short scene | 9 frames + 3 triptychs + 1 3×3 overview |

If no count is given, the skill uses a triptych. Nine-shot is used only when requested. Explicit counts and formats from the user take priority.

</details>

## Configuration

No configuration file is documented in the tracked files. Behaviour is controlled by the request itself: output mode, number of segments, reference roles, backend, and whether to generate media or only prompts. The fixed prompt layout is defined in [references/中文固定模板规范.md](references/中文固定模板规范.md).

## Project structure

```text
lens-atelier/
├── SKILL.md                    # Skill rules and entry point
├── README.md / README_EN.md    # Documentation (Chinese / English)
├── agents/openai.yaml          # Agent metadata
├── assets/
│   ├── fantasy-brand/          # Brand spec and logo
│   ├── prompt-workspace/       # HTML workspace template
│   ├── storyboard-rehearsal/   # Rehearsal tool source (HTML, CSS, JS)
│   └── 提示词模板/              # Blank full video prompt template
├── cases/
│   └── 赛车短片实战案例/         # Racing short-film case with previews
├── examples/                   # Triptych images, sample workspace and prompts
├── jimeng/                     # Jimeng-edition skill files
├── references/                 # Specs, protocols, testing and research notes
├── scripts/                    # Builders, checkers, compositing, tests
├── tests/regression-cases.txt  # Regression case list
├── 分镜预演台/                  # Rehearsal tool docs and page
└── .github/workflows/storyboard.yml
```

## Development

Scripts use the Python
