---
description: Architecture and artifact rules for the public Copy Meter website deployment repository.
folderDescription: Generated static website assets, public repository documentation, and the GitHub Pages deployment workflow.
trigger: Use when changing the generated website artifact, its repository documentation, or its Pages deployment workflow.
---

# Artifact Boundaries

- This repository owns the public deployment artifact, not the website source. The source of truth is the private `copy-meter/web` repository.
- Treat `index.html`, `assets/`, `screenshots/`, and `favicon.png` as generated output. Make application or content changes in `copy-meter/web` and publish them through its workflow; do not hand-edit generated files.
- Keep the public README and GitHub repository configuration here. Do not add TypeScript/TSX source, source maps, dependency trees, private configuration, or build credentials.
- The Pages workflow must deploy `index.html`, `favicon.png`, `assets/`, `screenshots/`, `privacidad/`, and `terminos/` into the Pages artifact. Preserve `.nojekyll` in both the generated repository and the uploaded Pages artifact so GitHub Pages does not run Jekyll processing. Do not expose this repository's README, `AGENTS.md`, or `.github/` metadata as part of the website artifact.
