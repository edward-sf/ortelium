# ADR-0001: A static TypeScript app with a worker pipeline and a vector scene

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision makers:** `edward-sf` (owner)

## Context

The brief was one line: "Let's start working on Ortelium, the first-principle fantasy map generator." It proposed no stack.

The owner fixed these constraints, and they are recorded here as decisions, not argued for:

- Ortelium "runs in a browser" and is "hosted at `ortelium.edward-sf.dev`".
- It is "a polished side-project": one maintainer, near-zero running cost, finish valued over breadth.
- `v1.0.0` is a 2D map of a flat world, with detailed regional maps consistent with the world map; desktop browsers are the priority.
- "No accounts in v1.0.0", and no server-side storage.
- One map style in `v1.0.0`, "with the wiring to add additional styles".
- Export is rich: raster and vector images, at a chosen size, plus a world file.
- The source is public under AGPL-3.0-only, and the owner is the only reviewer.

Left open: the language, how the map is drawn, whether generation runs on the user's machine or on a server, storage, and the hosting provider behind the domain.

Five comparable projects were read at the commits linked; their sources were opened on 2026-12-30.

| Peer | Link | Stack | What it tells us |
| :--- | :--- | :--- | :--- |
| Fantasy Map Generator | [Azgaar/Fantasy-Map-Generator](https://github.com/Azgaar/Fantasy-Map-Generator/blob/6aaaa7789c/docs/architecture/architecture.md) | TypeScript, Vite, SVG with WebGL2 layers, static site on GitHub Pages | The reference tool. A fixed, ordered pipeline; a live SVG document is "the usual bottleneck"; generation on the main thread; saves are a contract with migrations. Its architecture document describes where it is migrating to, not all of what it does today. Its terrain comes from templates, not causes. |
| Nortantis | [jeheydorn/nortantis](https://github.com/jeheydorn/nortantis/blob/a8809b4b2d/README.md) | Java, Swing, raster drawing on the CPU, desktop installers | Plates on a polygon mesh, then hand-editing. Drawing built on pixels could not be given vector export afterwards ([issue 38](https://github.com/jeheydorn/nortantis/issues/38)). |
| WorldEngine | [Mindwerks/worldengine](https://github.com/Mindwerks/worldengine/blob/acf186ec9e/worldengine/generation.py) | Python, NumPy, Numba, a native plate library, command line | Plates, then a fixed sequence of simulations on a raster grid, each with its own seed. Seeds are kept stable across releases. Speed came from native and compiled code. |
| mapgen4 | [redblobgames/mapgen4](https://github.com/redblobgames/mapgen4/blob/860a3ae1c3/README.org) | TypeScript, esbuild, WebGL2, a web worker, static files | Elevation, rainfall and rivers computed in a worker fast enough to repaint as the user draws, at about 25,000 cells; typed arrays passed as transferables. It has no plates and no erosion. Marked unmaintained by its author. |
| Undiscovered Worlds | [JonathanCRH/Undiscovered_Worlds_Classic](https://github.com/JonathanCRH/Undiscovered_Worlds_Classic/blob/b31f2ed125/README.md) | C++, SFML, desktop | A world map with regional maps generated on demand. Its move from flat maps to globes became a separate codebase that lost regional maps, saving and reproducible seeds ([README](https://github.com/JonathanCRH/Undiscovered_Worlds/blob/fdc3921a39/README.md)). Not active since 2024. |

The peers converge on four things: everything runs on the user's machine; generation is a fixed pipeline of layers, each calculated once from the ones before it; a seed reproduces the world, with a separate random stream for each stage; and world data lives in arrays, apart from drawing. Three of them make a finer map of a chosen area from its parent.

The brief proposed no stack, so there is no proposal to fault. Two of the owner's requirements are stricter than any peer meets, and they shape the decision: raster and vector export from one map, and causal terrain together with causal people in a browser.

## Decision

Ortelium is a static web application written in TypeScript. A web worker generates the world as an ordered pipeline and turns it into a vector scene, from which the screen and every export are drawn.

- **Language and build: TypeScript in strict mode, built with Vite, with npm and a Node.js LTS release for tooling only.** Both browser peers are TypeScript, and Fantasy Map Generator is paying to migrate to it from untyped JavaScript. Type checking is a build step, not left to the editor as in mapgen4.
- **Where it runs: entirely in the browser, as static files.** No peer has a server, the owner wants near-zero running cost and no accounts, and guarantee 6 forbids sending maps anywhere. Ortelium is one page, and any address inside it lives in the URL fragment, so the host needs no rewrite rules.
- **Generation: a `world` module of pure TypeScript, run in a dedicated web worker.** It is a fixed list of stages run in causal order over a polygon mesh built with Delaunator, with each layer held in typed arrays. Each stage is a function that is passed only the earlier layers, the inputs and its own random stream; it never sees the whole world, so it cannot read a later layer (guarantee 1). A change re-runs the stages after the one it touches. Fantasy Map Generator's rule goes further, to targeted re-runs of a single feature, and a stage may adopt that where it can.
- **The worker owns the working world; the page holds copies.** The worker keeps the layers it needs to re-run a stage and sends the page a copy of each finished layer for saving and the finished scene for drawing, as transferable buffers. Opening a saved map sends its world to the worker. Cancelling a run terminates the worker and starts a new one from the page's copy. A rebuild replaces the page's world only when it has succeeded (guarantee 5).
- **Randomness: one seeded stream per stage,** derived from the seed and the stage's name, as in Fantasy Map Generator. Stages never call `Math.random` or read the clock, and never depend on the iteration order of a set or map of objects, which is the fault Nortantis had to fix. This gives guarantee 2 within one release and one browser.
- **The flat world: a rectangle with a place on a notional globe.** Its span between pole and equator sets temperature and wind belts, as in Fantasy Map Generator, so climate has a cause without a sphere.
- **Regional maps: a finer mesh over the chosen rectangle, generated with the world map as an input.** It starts by resampling the world map's layers, as Fantasy Map Generator does, and takes the world map's coasts, rivers, settlements, roads and borders as fixed inputs while its stages add detail. Inherited features are locked on the regional map and changed on the world map; the regional map records the revision of the world map it was made from and is marked out of date when that changes (guarantee 3).
- **Drawing: a style is a function from the world to a vector scene, run in the worker.** The scene is plain data: layers of paths, symbols, lettering and images, each naming the world feature it depicts. The screen draws it on a 2D canvas; vector export writes it as SVG; raster export draws it on an offscreen canvas. A click is resolved against the scene. A second style is a second function, which is the wiring the owner asked for.
- **Lettering: glyph outlines taken from the font files Ortelium ships,** on screen and in every export. A name then looks the same everywhere, follows a curve where the map needs it, and an exported SVG needs no font installed. It costs a font parser as a dependency, and lettering that cannot be retyped in the exported file.
- **Raster export has a stated maximum size.** A canvas has a maximum size that "depends on the browser and environment", and beyond it "drawing commands will not work" ([MDN, canvas](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/canvas)). Large images are drawn in bands below that limit and joined, and beyond the stated maximum the vector export is the print path. Fantasy Map Generator meets the same limit with tiles.
- **Interface: React for the app shell only.** The sidebar, menus, panels and dialogs are React components. The map canvas is drawn directly, outside React, and the map document is a plain TypeScript store that components subscribe to with React's `useSyncExternalStore`. Styling is plain CSS, scoped with the CSS Modules that Vite supports.
- **Storage: the browser's IndexedDB for the `Maps` list and autosaves, and a world file the user downloads.** Both hold one versioned format: inputs, generated world, edits and style settings, for a world map together with its regional maps, written in one transaction. Each layer records the release that generated it. Code that understands an older format lives in one migrations folder, and files saved by each release are kept as test fixtures (guarantee 4). Ortelium asks the browser for persistent storage, shows on each map whether it has changed since its last download, lets one tab at a time edit a map, and reports an autosave that fails (guarantee 5).
- **Hosting: a Cloudflare Worker that serves static assets only, published by a GitHub Actions workflow, on the custom domain.** The owner's `edward-sf.dev` is already on Cloudflare, so it adds no account, and its documentation says "Requests to static assets are free and unlimited" ([billing](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/)), within 20,000 files of 25 MiB each ([limits](https://developers.cloudflare.com/workers/platform/limits/)). The Worker has no script: it is the built files and a `_headers` file, whose rules "will be applied to static asset responses" ([headers](https://developers.cloudflare.com/workers/static-assets/headers/)). Attaching the subdomain as a Custom Domain has Cloudflare "create DNS records and issue necessary certificates" ([custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)). The workflow deploys with Cloudflare's `wrangler-action` and an API token made from the "Edit Cloudflare Workers" template ([GitHub Actions](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)); the token is a secret of a GitHub environment that only `main` can use.
- **Nothing leaves the browser.** Every file is served with a `Content-Security-Policy` header that allows only the site's own origin, and fonts and symbols ship with the application (guarantee 6). The policy is a header, not a meta tag on the page, because workers are "in general, not governed by the content security policy of the document (or parent worker) that created them" ([MDN, using web workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers)): the worker that generates the world takes its policy from the header on its own script.
- **Quality gates.** From the peers' CI: Biome for formatting and linting; `tsc` in strict mode with `noUnusedLocals` and `noUnusedParameters`; Vitest for unit tests; Playwright for end-to-end tests; a generation benchmark on pull requests. Added for the guarantees: a seed-stability test that compares worlds from fixed seeds with stored results, and checks that a partial re-run equals a fresh run (1, 2); fixtures of older world files that must still open (4); an export test that writes one fixture scene as SVG and as PNG and compares them; and a test that fails on any request to another origin (6). For the ecosystem: `npm audit` on runtime dependencies, Dependabot, and the CodeQL workflow the repository already has.

What the decision rules out:

- **No server, database, account or API.** Persistence, accounts and lore are on the roadmap after `v1.0.0` and will need their own ADR.
- **No analytics, telemetry, hosted fonts or any other third-party request** (guarantee 6).
- **No generation or scene-building on the interface's thread, and no page, canvas or React import in the `world` module.** A long computation never freezes input, which is the peers' rule.
- **No drawing that exists only as pixels.** A style draws nothing the scene cannot express. This rules out the convolution effects Nortantis relies on.
- **No live SVG document and no WebGL as the map surface in `v1.0.0`.**
- **No shared memory between threads.** It needs the page to be "cross-origin isolated" ([MDN, SharedArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer)), and nothing in `v1.0.0` needs it: one worker owns the working world, and finished layers reach the page as transferable buffers.
- **No second language and no WebAssembly** until the benchmark shows a stage needs it, and then only behind the worker boundary, by a new ADR.
- **No state-management library and no CSS framework.**

## Alternatives Considered

The brief proposed no stack. These are the strongest alternatives the peers and the design suggest.

- **Generation in Rust or C++ compiled to WebAssembly.** WorldEngine and Undiscovered Worlds both rely on native code for plates and erosion. Not chosen for now: it gives one maintainer two languages and two toolchains. The evidence for TypeScript is partial: mapgen4 is interactive at about 25,000 cells but has neither plates nor erosion. The worker boundary keeps this open, and the first generation work settles it.
- **Generation on a server.** Not chosen: no peer does it, it costs money to run, and it would send maps off the user's machine (guarantee 6).
- **A live SVG document as the map**, as in Fantasy Map Generator. Not chosen: that project calls it "the usual bottleneck" and moves its heaviest layers to canvas. SVG remains an export format.
- **WebGL for the map**, as in mapgen4. Not chosen: it would be a third drawer to write and keep in step with the canvas and the SVG writer, and engraved line work does not need a GPU.
- **A raster grid for the world**, as in WorldEngine and Undiscovered Worlds, the two peers that simulate erosion. Not chosen: the three peers that support editing use a polygon mesh, and outlines for a vector scene come directly from one. No peer runs erosion on a mesh; a finished, unmaintained generator does so in JavaScript ([mewo2/terrain](https://github.com/mewo2/terrain/blob/a2511d6b67/terrain.js)), which shows it can be done, not that it will be fast.
- **No interface framework**, as in both browser peers. Not chosen: Fantasy Map Generator documents the cost in a long-lived page, namely leaked listeners, a fragile shared `index.html` and ambient globals, and Ortelium's workspace of editors has more interface than either peer.
- **Svelte or Solid instead of React.** Either would work. React was chosen because it is the most widely known; the peers give no evidence either way, so this is the choice in the ADR with the least behind it. The owner accepted it at Gate 1.
- **Saving only the seed, settings and edits**, as the confirmed brief described a world. Not chosen: every release that improved a generator would then change maps people had already made, unless generators were frozen for ever, as WorldEngine has had to do with its seeds. The owner confirmed this departure at Gate 1.
- **The same world from the same seed in every browser and every release.** Not chosen: no peer in the notes promises it across browsers, and the owner did not ask for it. Across browsers it would need the repository's own versions of functions such as sine, because the built-in ones have "a precision that's implementation-dependent" ([MDN, Math](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math)), and a test job in every engine. Across releases it would freeze the generators. A saved world file gives the same result without either.
- **Lettering as SVG text with an embedded font.** Not chosen: its layout would depend on whatever program opens the file, and the canvas has no text on a path to match it.
- **GitHub Pages**, which Fantasy Map Generator uses and which this ADR chose when it was accepted. Not chosen: the GitHub Pages documentation offers no way to set a response header, and the content policy has to reach the worker as one. It would have needed no deploy credential and put no proxy in front of the site. The files are plain static output and can move back; the address would not change, so maps saved in a visitor's browser would stay.

## Consequences

The decision trades raw speed and some visual effects for a product one person can run for nothing and keep correct.

### Positive

- Nothing to operate: no server, no database, no bill.
- One language from the simulation to the interface.
- The screen, the vector export and the raster export are drawn from one scene and differ only in what draws it.
- Each guarantee has something that enforces it and a test that checks it: the stage signature and the re-run test (1), seeded streams and the seed-stability test (2), the saved world, the migrations and the fixtures (4), edits as stage inputs and swap-on-success (5), and the content policy and the request test (6). Guarantee 3 is the exception, below.

### Trade-offs

- **Guarantee 3 is designed, not proven.** No peer holds a parent's features fixed while refining a region, and the sources opened do not say how Undiscovered Worlds derives its regional maps. Mitigation: the roadmap builds a regional map early, before the people layers depend on it.
- **TypeScript may be too slow for plates and erosion,** and erosion on a mesh has no maintained precedent. Mitigation: plates and erosion are built first; the benchmark gets a pass mark in seconds then, and a pull request that exceeds it fails; the cell budget for a world and for a region is set from those measurements; a slow stage can move to WebAssembly behind the worker boundary by a new ADR.
- **A seed is not a permanent address for a world.** A later release, or another browser, may generate a different world from it. The world file is. This is weaker than WorldEngine, which keeps seeds stable across releases.
- **A map regenerated after an upgrade is a blend.** Its untouched layers come from the release that made them and the re-run ones from the current release. Ortelium says so before regenerating (guarantee 4), and each layer records its release.
- **The world is held twice,** in the worker and on the page, and three times while a rebuild is pending. Mitigation: peak memory is measured with the cell budget.
- **A 2D canvas may redraw dense engraving too slowly when zoomed.** Mitigation: draw only what is in view and cache what does not change. Revisit WebGL for the screen only, keeping the scene, if measurements demand it.
- **A vector-only scene limits the look.** Effects that need pixel processing are out. The engraved-atlas style is line work, which suits vectors; images such as a paper texture are allowed as scene elements.
- **The fonts and symbols Ortelium ships end up inside exported maps.** They must be licensed so that an exported map is the user's to publish. This is a decision for the owner before the style is drawn.
- **Saved maps are larger,** because they hold the world. Mitigation: typed arrays compress well, and the browser can gzip the file itself.
- **The browser can clear its database,** even after being asked not to. Mitigation: the world file is the durable copy, and the interface shows which maps exist only in the browser.
- **Cloudflare stands between the visitor and the files.** It processes every request, and its privacy policy says that for visitors to a customer's site this "may include but is not limited to IP addresses" ([privacy policy](https://www.cloudflare.com/privacypolicy/)). It can also inject the script of its Web Analytics into the HTML of a proxied site ([Web Analytics](https://developers.cloudflare.com/web-analytics/get-started/)), which would break guarantee 6. Mitigation: the owner keeps Web Analytics off for the hostname, and the deploy workflow fails if the published page differs from the built one.
- **Publishing needs a credential, and a Worker can run code.** GitHub Pages needed no secret and could not run a server. Mitigation: the token is limited as described under hosting, and the Worker keeps no script, which also matters because `_headers` rules "are not applied to responses generated by your Worker code" ([headers](https://developers.cloudflare.com/workers/static-assets/headers/)).
- **The flat world is built in.** The mesh and the climate stage assume a rectangle, so the `Globe` editor will need its own mesh and its own versions of some stages. The owner accepted this; Undiscovered Worlds shows what the move costs.
- **Accounts, persistence and lore have no home in this stack.** They need a server, and therefore a new ADR. The map document and the storage boundary are where they will attach.
- **Not verified:** the canvas size limits of each browser, how desktop vector editors treat the exported SVG, and how readily browsers evict a site's database were not measured or sourced beyond the pages linked. One source would not open: the notes behind mewo2's generator returned "404 Not Found", so only its code is cited.

## Review Notes

A fresh agent ran the challenge pass against the ten questions below and was asked to reject the decision. It judged the stack sound and the draft's claim that every guarantee was enforced untrue. What changed:

- **Guarantee 3** was reworded from "is in the same place" to agreement within one world-map cell as of the last refresh, with inherited features locked on the regional map, the parent's revision recorded and the world map named as an input in guarantee 1. The draft held features fixed only at the moment of generation and said nothing about later edits to either map. It is now listed as unproven.
- **Guarantee 4** was narrowed to world files from `v1.0.0` onwards and now says what happens when an older map is regenerated; the draft's "never changes a map that was already saved" was false from the first edit after an upgrade.
- **The departure from the brief** ("a world is its seed, settings and edits") was unstated; it is now in the alternatives and put to the owner.
- **Guarantee 2** was cut back to one release and one browser, and the repository's own maths library, its lint rule and the three-engine test were removed. The reviewer showed that the cross-browser promise was the only thing requiring them, that no peer makes it, and that the tests proposed could not have proven it.
- **Edits** changed from "addressed by position" to outcomes that stages take as inputs: a renamed river addressed only by a point would attach its name to a different river after the sea level moved.
- **The worker boundary** now says who holds the world, how a run is cancelled and where the scene is built; the draft left all three undefined.
- **Storage** gained persistent-storage, changed-since-download, one editing tab, failed-autosave reporting, and one file for a world with its regional maps.
- **Guarantee 6** was reworded, because a static host still sees requests, and gained a content policy and a test.
- **Raster export** gained a stated maximum, and **lettering** was decided as glyph outlines; the draft's "cannot disagree" depended on both.
- **Four claims were corrected** to what the notes support: mapgen4's speed, how many peers resample, Fantasy Map Generator's re-run rule, and the dismissal of raster grids. React's justification was cut to what is true of it, `npm audit` was limited to runtime dependencies, and `noUncheckedIndexedAccess` was left to the code scaffold.
- **Undo, redo and keeping a generated feature** were missing and were added to the product specification.

The questions tested: two runtimes or concurrency models; operations that need two writes to be durable; infrastructure the peers do without; vendor lock-in; whether the user and the maintainer can operate it; entities with contradictory requirements; what the road to `v1.0.0` needs that the stack makes hard; whether each guarantee is enforced and testable; claims stronger than the evidence; and anything decided that nobody asked for. The decision held on runtimes, added infrastructure and vendor lock-in: one language and one kind of engine, each component with a precedent among the peers, and static files that can move to any host.

### Hosting changed on 2026-12-31

The ADR as accepted chose GitHub Pages, with the content policy in a meta tag on the page. Before it was merged the owner asked: "I already have `edward-sf.dev` hosted on Cloudflare Workers. Should we still have Ortelium hosted on GitHub Pages for our first release?" Answering found a fault in the accepted text: a meta tag on the page does not govern the worker, and GitHub Pages cannot send the header that does. The owner decided: "Yes, go ahead and make the switch to Cloudflare Workers for hosting."

The entries for hosting, the content policy and shared memory, the alternative host and the host's trade-offs were rewritten to match. The Cloudflare and MDN pages cited for them were opened on 2026-12-31. Not verified: whether Web Analytics is on for the owner's zone, and whether its injected script reaches a site served from a Worker's static assets, which Cloudflare's documentation does not say.
