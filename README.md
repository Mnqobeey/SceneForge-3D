# SceneForge 3D

[![CI](https://github.com/Mnqobeey/SceneForge-3D/actions/workflows/ci.yml/badge.svg)](https://github.com/Mnqobeey/SceneForge-3D/actions/workflows/ci.yml)
![Three.js](https://img.shields.io/badge/Three.js-r160-000000?logo=threedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-serverless-000000?logo=vercel&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A browser-based 3D learning studio. Learners describe a prop in plain language and SceneForge resolves it to a curated 3D model. They can also direct a presenter avatar in a virtual classroom, and use a built-in QA lab to test the matching logic.

**Live demo:** [sceneforge-3d.vercel.app](https://sceneforge-3d.vercel.app)

![SceneForge landing](docs/images/landing.png)

## Modes

| Mode | Route | Purpose |
| --- | --- | --- |
| Prop Studio | `/?mode=asset` | Matches a prompt to a curated GLB prop and renders it in Three.js. |
| Avatar Director | `/?mode=avatar` | Runs a classroom scene where typed commands drive a presenter avatar. |
| Match Lab | `/?mode=test` | Tests deterministic prompt-to-prop matching without loading the full viewer. |

![Prop Studio](docs/images/prop-studio.png)

![Avatar Director](docs/images/avatar-director.png)

## Architecture

```text
Browser (Vite SPA)                         Vercel serverless functions
┌────────────────────────────────┐         ┌──────────────────────────────────┐
│ entry.js  ── mode router       │  HTTP   │ /api/model      prompt → match   │
│ main.js   ── Prop Studio       │ ──────► │ /api/model-glb  prompt → GLB     │
│ avatarMode.js ── classroom     │         │ /api/health     liveness check   │
│ test-mode.js  ── Match Lab     │         └──────────────┬───────────────────┘
└────────────────────────────────┘                        │
                                                          ▼
                                        public/assets/library/index.json
                                        (curated GLB catalogue + metadata)
```

### How matching works

Prompt resolution is **deterministic**, so the same prompt always returns the same model and the result can be tested.

1. The prompt is normalised and tokenised, and stop words ("give me a…", "model of…") are removed.
2. Every asset in the catalogue is scored against its label, ID, keywords, category and description. Exact, phrase and token matches carry different weights.
3. The best match above a fixed confidence threshold wins. Otherwise a neutral placeholder is returned.
4. The response includes the confidence score, the keywords that matched and a short reason, so the Match Lab can show *why* a prop was chosen.

SceneForge does not generate new geometry with AI. It picks from a curated asset library, which keeps output quality and loading times predictable.

## Tech stack

Three.js · Vite · Vanilla JavaScript (ES modules) · Vercel serverless functions · glTF / GLB and FBX assets · glTF-Transform

## Getting started

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev        # local development server
npm run build      # production build to dist/
npm run preview    # serve the production build
```

## Asset pipeline

`packages/asset-pipeline` normalises new GLB models before they are added to the library. It rescales a model to a target real-world height so that every prop renders at a consistent size:

```bash
node packages/asset-pipeline/src/prep-glb.mjs <input.glb> <output.glb> [targetHeightMeters]
```

## Project structure

```text
api/                         Serverless handlers (matching, GLB delivery, health)
packages/asset-pipeline/     GLB preparation tooling
public/assets/library/       Curated GLB prop library and catalogue index
public/avatar/               Avatar, student animation and classroom assets
src/                         Three.js scenes, modes and the app router
index.html                   App shell and UI styling
```

## License

Source code is released under the [MIT License](LICENSE). Third-party 3D models and animations in `public/` remain under their original licences.
