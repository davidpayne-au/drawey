# Project Guidelines

## Code Style

- Preserve existing style and patterns in each area of the codebase instead of introducing new frameworks or large stylistic rewrites.
- Edit source files, not generated bundles. Do not hand-edit minified outputs such as src/main/webapp/js/app.min.js, src/main/webapp/js/viewer.min.js, src/main/webapp/js/extensions.min.js, or src/main/webapp/js/integrate.min.js.
- For dialog-related UI work, follow [DIALOG_STYLE_GUIDE.md](../DIALOG_STYLE_GUIDE.md).
- For VSDX import/export changes, follow local guidance in [src/main/webapp/js/diagramly/vsdx/CLAUDE.md](../src/main/webapp/js/diagramly/vsdx/CLAUDE.md).

## Architecture

- Frontend editor core is under src/main/webapp/js/grapheditor.
- Application-level behavior and integrations are under src/main/webapp/js/diagramly.
- Shape/stencil content is under src/main/webapp/shapes and src/main/webapp/stencils.
- Java servlet backend endpoints are under src/main/java/com/mxgraph/online.
- Primary web entry point is src/main/webapp/index.html.

## Build and Test

- Main release build: run `cd etc/build && ant war`.
- JavaScript-focused build: run `cd etc/build && ant app`.
- Local preview server: run `python3 -m http.server 8765` from repo root, then open src/main/webapp/index.html.
- There is no standard automated unit test suite in this repository. For functional changes, perform focused manual smoke checks in the editor and affected flows.

## Conventions

- Use [docs/code-review.md](../docs/code-review.md) as the review checklist for functionality, readability, structure, performance, error handling, security, testing, dependencies, and documentation.
- Respect product scope and contribution constraints documented in [README.md](../README.md) before proposing broad changes.
- Keep changes targeted. Avoid broad reformatting in legacy files unless required for the task.
- Prefer linking existing docs over duplicating process details in code comments or new markdown files.