<!-- scaffold:banner -->
# First session pending

This repository was created from the Scaffold template and has not completed its first session. Nothing here describes a product yet.

- **To start or continue the project:** read `scaffold/PLAYBOOK.md` and follow it from the stage it points you to. Do not write product code during the first session.
- **To work on the Scaffold template itself** (only if the owner asked for that): read `scaffold/dev/README.md` instead.
<!-- scaffold:banner-end -->

# Ortelium — Agent Guide

This file is the canonical guide for every coding agent working on Ortelium. Read these before a structural change:

- Product specification, guarantees and data model: `docs/PRODUCT.md`
- Roadmap and issue map: `docs/ROADMAP.md`
- Stack decision: `docs/adr/0001-static-typescript-app-worker-pipeline-vector-scene.md`
- Branch, commit and pull request conventions: `CONTRIBUTING.md`
- Security invariants: `SECURITY.md`

## 1. Architecture and Hard Boundaries

Ortelium is a static web application in TypeScript: every part runs in the user's browser, and the host only serves files. It has four parts. The `world` module generates the world as an ordered pipeline of stages, in a web worker. The renderer turns the world into a vector scene in the worker and draws that scene on a 2D canvas, as SVG, or as a raster image. The React app shell is the interface. Storage keeps the map document in IndexedDB and in world files.

- Do not add a server, a database, an account or an API. A feature that needs one needs a new ADR first.
- The `world` module imports nothing from the page, the canvas, React, the renderer or storage.
- Run no stage and build no scene on the interface's thread. Generation and scene-building belong to the worker.
- The worker owns the working world and the page holds copies. Only the map document store on the page is saved; a component keeps no world data of its own.
- A style draws only what the scene can express: paths, symbols, lettering as glyph outlines, and images. Add no effect that exists only as pixels.
- Draw the screen and every export from the scene, and resolve a click through the scene. Never draw from the world directly.
- Do not use a live SVG document or WebGL as the map surface.
- Do not share memory between threads. Pass typed arrays as transferable buffers; `SharedArrayBuffer` is ruled out.
- Do not add a second language or WebAssembly without a new ADR, and then only behind the worker boundary.
- Use React in the app shell only, and draw the map canvas outside React. Do not add a state-management library or a CSS framework.

## 2. Non-Negotiable Invariants

Each invariant keeps the guarantee of the same number in `docs/PRODUCT.md`.

1. **A stage sees only what came before it.** Write each stage as a function of the earlier layers, the inputs (settings, steering and edits) and its own random stream. Never hand a stage the whole world or a later layer. A regional stage also receives the world map it was made from. Prevents a feature with no cause, and a partial re-run that reads layers left over from the previous run.
2. **The world module has no hidden inputs.** Derive each stage's stream from the seed and the stage's name. Never call `Math.random`, read the clock, or depend on the iteration order of a set or map of objects. A partial re-run must equal a fresh run, and the seed-stability test must pass. Prevents the same inputs giving two different worlds.
3. **A regional map treats what it inherits as fixed.** Regional stages take the world map's coasts, rivers, lakes, settlements, roads and borders as fixed inputs and never move them. An inherited feature is edited on the world map, a change to the world map marks its regional maps out of date, and the agreement test covers every kind of inherited feature. Prevents a regional map that contradicts its world map.
4. **A change to the saved format comes with a migration and a fixture.** Raise the format version, add the migration in the migrations folder, and add a saved file as a test fixture. Code outside that folder knows the current format only. Write every field that is read and read every field that is written, record on each layer the release that generated it, and never regenerate a world on opening. Treat a world file as untrusted input: validate it before using any of it. Prevents a saved map that opens changed, or not at all.
5. **An edit is honoured or reported, and a failure changes nothing.** The stage that makes a kind of feature takes its edits as inputs. Keep an edit it cannot honour and report it as a conflict. Replace the page's world only when a run has succeeded, and tell the user when a save fails. Prevents the silent loss of something the user made.
6. **Nothing leaves the browser.** Make no request to another origin: no analytics, telemetry, hosted fonts, content delivery network or remote API. Ship fonts and symbols with the application, keep the `Content-Security-Policy` meta tag limited to the page's own origin, and keep the request test passing. Prevents a map or usage data leaving the user's machine.

## 3. Stack Discipline

These rules hold for every change to the code.

- **Generated files:** Ortelium generates no code. The stored seed-stability results and the saved-map fixtures are test data. Regenerate the seed-stability results only when a change to a generator is intended, in the same pull request, and say so in its description; never edit them by hand. Never change a fixture of a released format.
- **Migrations:** a merged migration of the saved format is never edited, only followed by a new one.
- **Runtime hygiene:** keep per-cell data in typed arrays, not in an object per cell. Keep a long computation cancellable. Surface every worker error to the user; never swallow one. Release listeners and references when a component closes. Draw only what is in view. Keep generation within the benchmark's pass mark and the cell budget.
- **Verification before pushing:** there are no verification commands yet. The sub-issue "Scaffold the repository, dev environment and CI" in `v0.1.0` establishes them, and this section will list them.

## 4. Git, Branch and Pull Request Workflow

Every change reaches `main` through a pull request that addresses one sub-issue.

- Never push to `main`; the `Protect main` ruleset enforces it.
- All work toward `v1.0.0` sits in one milestone, with one epic per phase and the sub-issues under their epics.
- Each sub-issue owns one branch, named `<type>/<issue-number>-<short-kebab-summary>`. No branch carries work for two issues.
- Each pull request addresses exactly one sub-issue. The pull request that completes it uses `Closes #<number>`; when a sub-issue needs a second pull request, the earlier one uses `Refs #<number>`.
- A branch without an issue number is only for a small maintenance or documentation change that has no sub-issue, and its pull request closes no issue.
- Branch names are lowercase and use a prefix from `CONTRIBUTING.md`. Pull request titles follow Conventional Commits with a type from `CONTRIBUTING.md`. The `PR Conventions` check enforces both.
- Never commit secrets or a real environment file. The secret scan and push protection catch mistakes; they do not replace care.
