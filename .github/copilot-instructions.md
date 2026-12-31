Follow `AGENTS.md` at the repository root. It is the canonical guide for every coding agent in this repository.

## Quick reference

- Product specification: `docs/PRODUCT.md`; roadmap: `docs/ROADMAP.md`; stack decision: `docs/adr/0001-static-typescript-app-worker-pipeline-vector-scene.md`.
- A static TypeScript web application: the `world` module generates in a web worker, a vector scene is drawn on a 2D canvas and exported, React is the app shell only. No server, no second language or WebAssembly, no shared memory, no WebGL or live SVG map, without a new ADR.
- Invariants, in full in `AGENTS.md`: 1. a stage sees only what came before it; 2. the world module has no hidden inputs; 3. a regional map treats what it inherits as fixed; 4. a change to the saved format comes with a migration and a fixture; 5. an edit is honoured or reported, and a failure changes nothing; 6. nothing leaves the browser.
- Branches: `<type>/<issue-number>-<short-kebab-summary>`. Pull request titles: Conventional Commits.
- Each pull request addresses one sub-issue: `Closes #<number>` from the one that completes it, `Refs #<number>` from an earlier one.
- Verification commands: none yet; the sub-issue "Scaffold the repository, dev environment and CI" in `v0.1.0` establishes them.
