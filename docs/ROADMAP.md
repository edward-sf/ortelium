# `Ortelium` — Roadmap to `v1.0.0`

All work toward General Availability is tracked under the single [**`v1.0.0` GitHub Milestone**](https://github.com/edward-sf/ortelium/milestone/1), organized into **9 vertical phases** (`v0.1.0` → `v1.0.0`) using GitHub Parent Issues (`epic`) and native Sub-Issues.

Each phase ships runnable, tested, documented software rather than disconnected horizontal layers.

```mermaid
flowchart LR
    M1["v0.1.0 (#3)\nLand on screen"] --> M2["v0.2.0 (#11)\nClimate and water"]
    M2 --> M3["v0.3.0 (#19)\nRegional maps"]
    M3 --> M4["v0.4.0 (#23)\nMaps that stay"]
    M4 --> M5["v0.5.0 (#28)\nPeople"]
    M5 --> M6["v0.6.0 (#35)\nThe engraved atlas"]
    M6 --> M7["v0.7.0 (#41)\nHand-editing"]
    M7 --> M8["v0.8.0 (#49)\nExport"]
    M8 --> M9["v1.0.0 (#53)\nRelease"]
```

---

## Phase 1 — `v0.1.0`: Land on screen ([#3](https://github.com/edward-sf/ortelium/issues/3))

**Goal:** A visitor opens the site, chooses `New +` and then `Map`, and sees land raised by plates from a seed.

### Sub-Issues
- [#4](https://github.com/edward-sf/ortelium/issues/4) — Scaffold the repository, dev environment and CI
- [#5](https://github.com/edward-sf/ortelium/issues/5) — Publish the site to ortelium.edward-sf.dev
- [#6](https://github.com/edward-sf/ortelium/issues/6) — Run generation as a pipeline of stages in a worker
- [#7](https://github.com/edward-sf/ortelium/issues/7) — Build the world's mesh
- [#8](https://github.com/edward-sf/ortelium/issues/8) — Raise the land from plates
- [#9](https://github.com/edward-sf/ortelium/issues/9) — Draw the world from a vector scene
- [#10](https://github.com/edward-sf/ortelium/issues/10) — Open a new map from the workspace

### Exit Criteria
- At `ortelium.edward-sf.dev`, choosing `New +` and then `Map` shows land and sea generated from a seed.
- Entering the same seed again shows the same land.
- The interface answers input while a world generates, and a running generation can be cancelled.
- A test shows that the page requests nothing from another origin (guarantee 6).
- The CI checks are required on `main`.

---

## Phase 2 — `v0.2.0`: Climate and water ([#11](https://github.com/edward-sf/ortelium/issues/11))

**Goal:** A worldbuilder sees rivers, lakes, coasts and biomes that follow from the land and the rain, and steers the causes.

### Sub-Issues
- [#12](https://github.com/edward-sf/ortelium/issues/12) — Compute winds, temperature and rain
- [#13](https://github.com/edward-sf/ortelium/issues/13) — Carve the land with rain
- [#14](https://github.com/edward-sf/ortelium/issues/14) — Trace rivers and lakes
- [#15](https://github.com/edward-sf/ortelium/issues/15) — Derive biomes from climate and water
- [#16](https://github.com/edward-sf/ortelium/issues/16) — Draw water, coast and biomes
- [#17](https://github.com/edward-sf/ortelium/issues/17) — Steer the physical causes
- [#18](https://github.com/edward-sf/ortelium/issues/18) — Benchmark generation and set its budget

### Exit Criteria
- A generated map shows rivers that run downhill to a lake or the sea, and dry land in the lee of mountains.
- Changing the sea level re-runs the water stage and the stages after it, and the result equals a fresh generation.
- A world of the budgeted size generates within the benchmark's pass mark, and a pull request that exceeds it fails.
- The decision to stay in TypeScript, or to move a named stage to WebAssembly by a new ADR, is recorded.

---

## Phase 3 — `v0.3.0`: Regional maps ([#19](https://github.com/edward-sf/ortelium/issues/19))

**Goal:** A game master picks a region of the world map and gets a more detailed map that agrees with it.

### Sub-Issues
- [#20](https://github.com/edward-sf/ortelium/issues/20) — Create and open regional maps
- [#21](https://github.com/edward-sf/ortelium/issues/21) — Generate a regional map from its world map
- [#22](https://github.com/edward-sf/ortelium/issues/22) — Keep a regional map in agreement with its world map

### Exit Criteria
- Selecting a rectangle on a world map produces a regional map with a finer mesh and more detail.
- A test shows every coast, river and lake of the world map inside the region lying within one world-map cell of the same place on the regional map (guarantee 3).
- Changing the world map marks its regional maps out of date, and refreshing one restores agreement.

---

## Phase 4 — `v0.4.0`: Maps that stay ([#23](https://github.com/edward-sf/ortelium/issues/23))

**Goal:** A worldbuilder finds their maps in the sidebar, downloads a world file, and reopens it exactly.

### Sub-Issues
- [#24](https://github.com/edward-sf/ortelium/issues/24) — Define the saved map format
- [#25](https://github.com/edward-sf/ortelium/issues/25) — Save maps in the browser
- [#26](https://github.com/edward-sf/ortelium/issues/26) — Download and open world files
- [#27](https://github.com/edward-sf/ortelium/issues/27) — Open maps saved by older releases

### Exit Criteria
- A map closed and reopened from the `Maps` list has the same world, without being regenerated.
- A downloaded world file opens in another browser profile with the same world and its regional maps.
- A world file in an older format opens through a migration, and a fixture test proves it (guarantee 4).
- A save that fails is reported to the user (guarantee 5).

---

## Phase 5 — `v0.5.0`: People ([#28](https://github.com/edward-sf/ortelium/issues/28))

**Goal:** A worldbuilder sees settlements, roads, realms and names that follow from the land.

### Sub-Issues
- [#29](https://github.com/edward-sf/ortelium/issues/29) — Place settlements where the land supports them
- [#30](https://github.com/edward-sf/ortelium/issues/30) — Route roads between settlements
- [#31](https://github.com/edward-sf/ortelium/issues/31) — Grow realms and their borders
- [#32](https://github.com/edward-sf/ortelium/issues/32) — Derive cultures and name the map
- [#33](https://github.com/edward-sf/ortelium/issues/33) — Draw settlements, roads, borders and names
- [#34](https://github.com/edward-sf/ortelium/issues/34) — Carry people into regional maps

### Exit Criteria
- A generated map shows settlements on habitable land, roads between them, realms with borders, and a name on each.
- Changing the number of realms re-runs only the people stages.
- A regional map shows the world map's settlements, roads and borders within one world-map cell of the same place, and adds smaller ones (guarantee 3).

---

## Phase 6 — `v0.6.0`: The engraved atlas ([#35](https://github.com/edward-sf/ortelium/issues/35))

**Goal:** A worldbuilder sees the map as a finished plate from an old atlas, with its lettering.

### Sub-Issues
- [#36](https://github.com/edward-sf/ortelium/issues/36) — Make styles pluggable
- [#37](https://github.com/edward-sf/ortelium/issues/37) — Choose and license the fonts and symbols
- [#38](https://github.com/edward-sf/ortelium/issues/38) — Letter the map with glyph outlines
- [#39](https://github.com/edward-sf/ortelium/issues/39) — Engrave relief, coast and water
- [#40](https://github.com/edward-sf/ortelium/issues/40) — Draw settlements, roads, borders and biomes as engraved symbols

### Exit Criteria
- A generated map is drawn in the engraved-atlas style, with every placed label clear of every other.
- The fonts and symbols in use have recorded licences that let users publish their exported maps.
- Switching a layer or the labels off removes them from the map.
- A test registers a second style without changing the world module.

---

## Phase 7 — `v0.7.0`: Hand-editing ([#41](https://github.com/edward-sf/ortelium/issues/41))

**Goal:** A writer moves a city, renames a river and redraws a border, and nothing they changed is lost.

### Sub-Issues
- [#42](https://github.com/edward-sf/ortelium/issues/42) — Record edits as outcomes the stages honour
- [#43](https://github.com/edward-sf/ortelium/issues/43) — Select a feature by clicking it
- [#44](https://github.com/edward-sf/ortelium/issues/44) — Move, add, remove and rename settlements
- [#45](https://github.com/edward-sf/ortelium/issues/45) — Rename any named feature
- [#46](https://github.com/edward-sf/ortelium/issues/46) — Redraw a border
- [#47](https://github.com/edward-sf/ortelium/issues/47) — Keep a generated feature
- [#48](https://github.com/edward-sf/ortelium/issues/48) — Undo and redo edits and steering

### Exit Criteria
- Moving a settlement reroutes its roads, and the move survives regenerating an earlier stage.
- An edit that can no longer be honoured, such as a city now under the sea, is reported as a conflict and kept (guarantee 5).
- Every edit and every steering change can be undone and redone.
- A kept feature is unchanged after regeneration.

---

## Phase 8 — `v0.8.0`: Export ([#49](https://github.com/edward-sf/ortelium/issues/49))

**Goal:** A writer exports the map as a vector or raster image at a chosen size, sharp enough to print.

### Sub-Issues
- [#50](https://github.com/edward-sf/ortelium/issues/50) — Export the map as SVG
- [#51](https://github.com/edward-sf/ortelium/issues/51) — Export the map as PNG or JPEG
- [#52](https://github.com/edward-sf/ortelium/issues/52) — Choose what to export

### Exit Criteria
- An exported SVG opens in a browser showing the same map as the screen, with no font installed.
- An exported PNG at the stated maximum size is complete in Chromium, Firefox and WebKit.
- A test writes one fixture scene as SVG and as PNG and finds them in agreement.

---

## Phase 9 — `v1.0.0`: Release ([#53](https://github.com/edward-sf/ortelium/issues/53))

**Goal:** A worldbuilder who has never seen Ortelium can rely on it to make, keep and print a map.

### Sub-Issues
- [#54](https://github.com/edward-sf/ortelium/issues/54) — Write the user guide
- [#55](https://github.com/edward-sf/ortelium/issues/55) — Review browser support and accessibility
- [#56](https://github.com/edward-sf/ortelium/issues/56) — Review the six guarantees
- [#57](https://github.com/edward-sf/ortelium/issues/57) — Publish v1.0.0

### Exit Criteria
- Every item of the release checklist is ticked.
- A worldbuilder who has never seen Ortelium makes, edits and exports a map using only the published guide.

### `v1.0.0` GA Release Checklist
- [ ] The tests behind all six guarantees pass on `main`.
- [ ] The generation benchmark is within its pass mark.
- [ ] A world file saved by the release candidate is among the migration fixtures.
- [ ] No open bug breaks a guarantee.
- [ ] The site at `ortelium.edward-sf.dev` serves the tagged build over HTTPS.
- [ ] Every font and symbol that ships has a recorded licence that leaves exported maps free to publish.
- [ ] The user guide is published with the site.
- [ ] Ortelium is tested in current Chrome, Firefox and Safari on desktop.

---

## Post-`v1.0.0` Horizons (Future)
- Persistence and user accounts.
- Lore content for entities on the map; depends on persistence and user accounts.
- Additional map styles, on the wiring `v1.0.0` ships.
- The `Isometric Map` editor.
- The `Globe` editor.
- The `Star Map` editor; within it, at low priority, deriving the planet from its star and orbit.
- Deriving a world from its planet's size and tilt; low priority.
- Native apps for phones and tablets, if the product earns that sort of user base; depends on user accounts.
- An installed desktop app; low priority, and only if it alone would deliver tools worth delivering.
- Simulated history (wars, dynasties, a timeline); low priority, and only if a user survey shows meaningful interest.
- City-street and dungeon maps; low priority, and only if a user survey shows meaningful interest.
- Sharing links and collaboration; low priority, and only if a user survey shows meaningful interest.
- Working offline as an installed web app, as Fantasy Map Generator offers; not yet requested.
