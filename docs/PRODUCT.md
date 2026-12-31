# Ortelium — Product Specification

Ortelium is a fantasy map generator that runs in the browser and derives a 2D map of an invented world from layered causes, land first and people last, for writers, game masters and hobby worldbuilders who want a map that holds together.

## The Problem

The owner's reason for building it: "The map-making tools I've used all ignore the layered causality from which we're building through first-order principles." The goal is "a more grounded approach to making maps". That a map can then explain why a feature is where it is "is a nice feature", not the goal.

The pains below make that concrete. The first is the owner's; the others are drawn from what comparable projects document about themselves, and the owner confirmed them at Gate 1.

- **The land is assembled, not caused.** The reference tool for worldbuilders builds its terrain from a template of hills, pits, ranges and troughs ([Fantasy Map Generator, heightmap template editor](https://github.com/Azgaar/Fantasy-Map-Generator/blob/6aaaa7789c/docs/wiki/Heightmap-template-editor.md)), and another is designed to "look pretty instead of generating realistic terrain" ([mapgen4 README](https://github.com/redblobgames/mapgen4/blob/860a3ae1c3/README.org)). Everything placed afterwards, from rivers to capitals, inherits a base that nothing explains.
- **Tools that do work from causes stop before the map a worldbuilder wants.** One is a command-line program that writes images and leaves people to a separate project ([WorldEngine README](https://github.com/Mindwerks/worldengine/blob/acf186ec9e/README.md)); another leaves out "towns, forests, names, roads, and nations" ([mapgen4 README](https://github.com/redblobgames/mapgen4/blob/860a3ae1c3/README.org)).
- **A big map makes the tool crawl.** Users are advised to shrink the browser window to "about 900 x 560 pixels" and lower the map's detail to keep it usable ([Fantasy Map Generator Q&A](https://github.com/Azgaar/Fantasy-Map-Generator/blob/6aaaa7789c/docs/wiki/Q%26A.md)).
- **A map for print has to be a huge bitmap.** An author-focused tool exports only PNG and JPEG, and its maintainer explained that vector export "would probably mean rewriting all of the drawing code" ([Nortantis, issue 38](https://github.com/jeheydorn/nortantis/issues/38)).
- **A map kept in the browser can vanish.** "Browser storage can be accidentally cleared" ([Fantasy Map Generator Q&A](https://github.com/Azgaar/Fantasy-Map-Generator/blob/6aaaa7789c/docs/wiki/Q%26A.md)).

## Target Users

- **Writers** want the map at the front of the book. They need to bend the generated world to the story (move a city, rename a river, redraw a border) and to export it sharp enough to print.
- **Game masters** want a world map and closer maps of where the campaign happens. They need a regional map that agrees with the world map their players have already seen.
- **Hobby worldbuilders** want a world that is believable because it follows from something. They need to steer the causes (plates, sea level, how many realms) and watch the consequences.

All three work at a desk: desktop browsers are the target for `v1.0.0`.

## Product Model and Scope

Ortelium is a workspace of editors. `New +` in a collapsible sidebar opens a bento box menu of editors, and each launches its own editor. `v1.0.0` ships one, `Map`; `Isometric Map`, `Globe` and `Star Map` join the menu when they exist. The sidebar lists the maps saved in this browser under a collapsible `Maps` heading.

Ortelium is free, has no accounts, and its source is public under AGPL-3.0-only. There are no editions and no business model.

### What `v1.0.0` includes

A worldbuilder opens `ortelium.edward-sf.dev` in a desktop browser, selects `New +` and then `Map`, and can:

- **Generate** a finished, labelled 2D world map from a seed and a few settings. The world is a flat rectangle with no planet behind it, and its layers are derived in causal order:

  | Layer | Derived from |
  | :--- | :--- |
  | Land: plates and the relief they raise | the seed, and the plate settings |
  | Climate: winds, currents, temperature, rain | the raised relief, and the map's place between pole and equator |
  | Water: erosion, the final relief and coast, rivers, lakes | the raised relief, the rain, and the sea-level setting |
  | Life: biomes | climate and water |
  | People: settlements, roads, realms and borders, cultures, names | all of the above |

- **Steer the causes** (for example place continents or plates, set sea level, choose how many realms) and regenerate.
- **Zoom**: pick any region and get a more detailed regional map that agrees with the world map. What the regional map inherits from the world map is changed on the world map; what it adds is changed on the regional map.
- **Hand-edit** the outcome: move a city, rename a river, redraw a border. An edit is a cause the user adds, so what depends on it follows: move a city, and its roads are rerouted.
- **Export** through rich options: images for screen and for print, raster and vector, at a chosen size, with layers and labels switched on or off, and a world file that reopens the map for editing.

It has one map style, an engraved-atlas look in the spirit of Abraham Ortelius, built so that further styles can be added without changing the world behind them.

### Decisions confirmed at Gate 1

These came from the research and the design, not from the brief, and the owner approved them with the stack decision.

- **Each layer is calculated once from its causes.** Ortelium does not run weather or geology forward through time. This is how the comparable tools that work from causes do it.
- **A world file holds the generated world, not only its seed, settings and edits.** This departs from the confirmed brief, which said "a world is its seed, settings and edits". It is what lets a later release improve a generator without changing a map someone already made. The cost is a larger file.
- **A seed reproduces a world within one release and one browser.** A later release may generate a different world from the same seed, and another browser may differ in fine detail. The world file is how a map is kept or passed on.
- **Undo and redo** of edits and steering, and **keep**: any generated feature the user likes, such as a town or a name, can be kept so that regenerating leaves it alone.
- **A map made with Ortelium belongs to the person who made it.** The licence covers Ortelium's code.

### What comes later

Deferred, not rejected. Conditions are the owner's.

- Persistence and user accounts.
- Lore content for entities on the map; depends on persistence and user accounts.
- Additional map styles.
- The `Isometric Map` editor.
- The `Globe` editor.
- The `Star Map` editor; within it, at low priority, deriving the planet from its star and orbit.
- Deriving a world from its planet's size and tilt: low priority.
- Native apps for phones and tablets, "if the product earns that sort of user base"; depends on user accounts.
- An installed desktop app: "Low priority and only if it alone would deliver tools worth delivering."
- Simulated history (wars, dynasties, a timeline), city-street and dungeon maps, sharing links and collaboration: each "low priority, and only if a user survey about it returns meaningful interest in the feature."

## Guarantees

1. **Every layer has a cause.** A generation stage computes its layer only from the layers of earlier stages, the user's settings and edits, and its own seeded variation. No stage reads a later layer. For a regional map, the world map it was made from is one of its inputs.
2. **The same inputs give the same world.** Within one release and one browser, the same seed, settings, steering and edits produce the same world every time, and regenerating part of a map gives what generating all of it would.
3. **A regional map agrees with its world map.** Every coast, river, settlement, road and border that the world map showed inside the region, when the regional map was made or last refreshed, lies within one world-map cell of the same place on the regional map. When the world map changes afterwards, the regional map is marked out of date until it is refreshed.
4. **A saved map reopens exactly.** A world file saved by `v1.0.0` or any later release opens in every later release with the same world and every edit, and stays that way until the user changes it. Before it regenerates any part of a map made by an older release, Ortelium says that the current generators will be used.
5. **No edit is lost silently.** Regenerating honours each hand edit or reports it as in conflict; an operation that fails leaves the map as it was; and Ortelium says so when a map could not be saved.
6. **Maps stay with the user.** Ortelium requests only its own files from its own host. No map data and no usage data leave the browser.

Guarantee 4 covers the world, the names and the edits, not every stroke: a later release may draw the same world better.

## Architecture and Data Model

Ortelium is a static web application: every part runs in the user's browser, and the host only serves files.

```mermaid
flowchart LR
    User --> Shell["App shell<br/>sidebar, menus, editor panels"]
    Shell --> Doc["Map document<br/>inputs, edits, style settings,<br/>latest world"]
    Doc -- "inputs and edits" --> Worker["Worker<br/>pipeline of stages,<br/>then the style"]
    Worker -- "world layers and vector scene" --> Doc
    Doc --> Screen["Screen"]
    Doc --> Export["Export<br/>vector and raster images"]
    Doc <--> Storage[("Browser database<br/>and world file")]
```

- **The app shell** owns the interface: the sidebar and its `Maps` list, the `New +` menu, and each editor's panels and tools. It holds no world data of its own.
- **The map document** is the record of one map on the page: its inputs, its edits, its style settings, and the latest world and scene the worker sent. It is what gets saved.
- **The worker** does all the heavy work off the interface's thread. It holds the working world, runs the stages in causal order, and re-runs only the stages after the one a change touches. Each stage is given the earlier layers, the inputs and its own random stream, and nothing else, so it cannot read a later layer or the page (guarantee 1). The worker then runs the style.
- **The style** turns the world into a vector scene: layers of outlines, symbols and lettering, each naming the world feature it depicts. The screen and every export are drawn from that one scene, and a click on the map is resolved against it.
- **Storage** keeps maps in the browser's database and reads and writes world files. The world file is the copy the user owns, and each map shows whether it has changed since it was last downloaded.

The main entities:

- **Map**: a world map together with its regional maps, saved as one document with a format version. A regional map records its rectangle on the world map and which revision of the world map it was made from (guarantee 3).
- **Inputs**: the seed, the settings, and the steering the user has placed. Each stage draws its variation from its own stream, derived from the seed and the stage's name, so a change to one stage does not reshuffle the others (guarantee 2).
- **World**: a mesh of cells and, for each stage, the layer it produced, stored as arrays of numbers per cell, with the features built on them: rivers, settlements, roads, realms, cultures and their names. Each layer records the release that generated it (guarantee 4).
- **Edits**: an ordered list of the user's changes. Each states an outcome at a place: "a settlement named N stands at P", "the river through P is named N", "this line is a border". The stage that makes that kind of feature takes the edit as an input, and reports a conflict when it cannot honour it, for example a city now under the sea (guarantee 5).
- **Style settings**: which style, and which layers and labels are shown.

## Non-Goals for `v1.0.0`

- Globes, isometric maps and star maps, and worlds derived from a planet's size, tilt, star or orbit. A `v1.0.0` world is Earth-like and flat.
- Accounts, server-side storage, sharing links, collaboration and lore.
- Editing on phones and tablets, native apps, and an installed desktop app.
- Data for developers: no heightmap or GeoJSON export, no library, no command-line tool. This is not on the roadmap either.
- Simulated history, and city-street or dungeon maps.
- More than one map style.
- Physics run forward through time: no weather simulation and no geological ages.
- Working offline as an installed app.
- The same world from the same seed in a different release or a different browser.
