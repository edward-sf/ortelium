# Ortelium

A fantasy map generator that derives a 2D world from layered causes, in the browser.

> **Status:** pre-release, with no code yet. The direction, the stack and the roadmap are decided, and `v0.1.0` is the next phase. None of the capabilities below is available yet.

## Why Ortelium?

Most fantasy map tools assemble a world: terrain comes from a template or a brush, and rivers, towns and borders are laid on top. The result can look right and still not hold together, because nothing in it follows from anything else.

Ortelium starts from causes. Plates raise the land; winds and currents set the climate; rain carves the rivers; climate and water decide what grows; and people settle, build roads and draw borders where the land leads them. It is for writers, game masters and hobby worldbuilders who want a 2D map, like those in a novel or an atlas, of a world that holds together.

## Architecture

Ortelium will be a static web application: every part runs in the browser, and the host only serves files.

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

A web worker generates the world as an ordered pipeline of stages and turns it into a vector scene. The screen and every export are drawn from that one scene. The data model is in [docs/PRODUCT.md](docs/PRODUCT.md).

## Core Capabilities (`v1.0.0` Scope)

These are what `v1.0.0` will do. None exists yet.

- **Generate:** a worldbuilder will get a finished, labelled 2D world map from a seed and a few settings, with land, climate, water, biomes and people derived in that order.
- **Steer:** they will place continents or plates, set the sea level and choose how many realms, and regenerate only what follows from the change.
- **Zoom:** they will pick any region and get a more detailed regional map that agrees with the world map.
- **Hand-edit:** they will move a city, rename a river or redraw a border, undo and redo, and keep any generated feature they like.
- **Export:** they will export the map as a vector or raster image at a chosen size, with layers and labels switched on or off, and as a world file that reopens it exactly.

The map will have one style, an engraved-atlas look in the spirit of Abraham Ortelius. Globes, isometric maps, star maps, accounts and lore come after `v1.0.0`; the [roadmap](docs/ROADMAP.md) lists them.

## Tech Stack

TypeScript in strict mode, built with Vite. Generation will run in a web worker over a polygon mesh; drawing will be a vector scene on a 2D canvas, exported as SVG and PNG; the interface will be React; maps will be kept in the browser's IndexedDB and in downloadable world files; and the site will be served as static files by a Cloudflare Worker at `ortelium.edward-sf.dev`. There is no server. The reasons are in [ADR-0001](docs/adr/0001-static-typescript-app-worker-pipeline-vector-scene.md).

## Documentation

- [Product specification](docs/PRODUCT.md)
- [Roadmap to `v1.0.0`](docs/ROADMAP.md)
- [Stack decision](docs/adr/0001-static-typescript-app-worker-pipeline-vector-scene.md)
- [Agent guide](AGENTS.md)
- [Contributing](CONTRIBUTING.md) and [security policy](SECURITY.md)

## License

AGPL-3.0-only. See [LICENSE](LICENSE). The licence covers Ortelium's code; a map made with Ortelium belongs to the person who made it.
