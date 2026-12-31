# Brief

## The brief, verbatim

**From the owner's first message (2026-12-30):**

> Let's start working on Ortelium, the first-principle fantasy map generator.

**From the README:** nothing. `README.md` begins with `<!-- scaffold:template-readme -->`, so it is Scaffold's own and not part of the brief.

## Questions and answers

Questions 1 to 4 and 6 were asked as multiple choice with a free-text option. Where the owner chose an option, the answer is the option's label and its text as shown to them. Question 5 was answered in the owner's own words.

**1. What does "first-principle" mean for Ortelium — what should the map be derived from?**

> Physical + human

The option read: "The natural world as above, and then people follow from it too: settlements, roads, borders, cultures and names emerge from the geography instead of being scattered on top." ("As above" referred to the option "Physical geography": "Land follows from causes: plate tectonics raise mountains, erosion and rainfall carve rivers, winds and currents set climate, climate sets biomes.")

Options not chosen: "Physical geography" (stops at the natural world); "Planet upward" (star, orbit, axial tilt, planet size and rotation as the inputs); "Not simulation".

**2. Who is Ortelium for, and what do they walk away with?**

> Worldbuilders, a map

The option read: "Writers, game masters and hobby worldbuilders who want a believable, good-looking map of their world to look at, print and share. The finished map image is the product."

Options not chosen: "Worldbuilders, a world" (a world to explore and inspect); "Developers, data" (a library or command-line tool); "Mostly me".

**3. What must be true for you to call Ortelium v1.0.0, i.e. generally available?**

> Editable result

The option read: "As above, and they can also hand-edit the outcome — move a city, rename a river, redraw a border — before exporting." "As above" referred to the two options before it: "Someone picks a seed and a few settings and gets a finished, labelled map — terrain, rivers, climate, biomes, towns, roads, borders, names — exported as an image good enough to print", and "they can steer the causes — for example place continents or plates, set sea level, choose how many realms — and regenerate until the world is theirs."

**4. What does one Ortelium map cover?**

> World, then zoom

The option read: "A full globe is simulated, and the user can pick any region of it and get a more detailed regional map that stays consistent with the world map."

Options not chosen: "Whole world" (world map only, regions are crops); "One continent".

**5. Is anything already fixed about where Ortelium runs or what it is built with?**

> Runs in a browser as a polished side-project hosted at `ortelium.edward-sf.dev`.

**6. How is Ortelium licensed? (With the stated assumption that the owner is the only reviewer of pull requests.)**

> AGPL-3.0

The option read: "Copyleft: anyone may use and change it, but whoever hosts a modified version must publish their changes. Discourages closed forks of a hosted tool." The owner did not contradict the sole-reviewer assumption.

## Playback

Presented to the owner on 2026-12-30. Assumptions are the agent's, made in place of a question.

1. **Product statement.** Ortelium is a fantasy map generator that runs in the browser and derives a world from causes instead of drawing one from noise. Plate tectonics raise the mountains, erosion and rainfall carve the rivers, winds and currents set the climate, and climate sets the biomes; then people follow from the land, so that settlements, roads, borders, cultures and names emerge from the geography instead of being scattered on top. It is for writers, game masters and hobby worldbuilders who want a believable, good-looking map of their world to look at, print and share. A full globe is simulated, and any region of it can be drawn as a more detailed map that stays consistent with the world map.
   - *Assumption:* why it should exist. Today's generators place features by noise and scatter, so a map looks right at a glance but cannot answer "why is this desert, river or city here?". On an Ortelium map every feature has a cause.
2. **What `v1.0.0` means.** A worldbuilder opens `ortelium.edward-sf.dev`, picks a seed and a few settings, and gets a finished, labelled world map: terrain, rivers, climate, biomes, towns, roads, borders, names. They can steer the causes (for example place continents or plates, set sea level, choose how many realms) and regenerate; pick any region of the globe and get a more detailed regional map consistent with the world map; hand-edit the outcome (move a city, rename a river, redraw a border); and export an image good enough to print.
3. **Constraints.**
   - Fixed, in the owner's words: it "runs in a browser", is "a polished side-project", and is "hosted at `ortelium.edward-sf.dev`".
   - Open: the language, the rendering technology, whether generation runs on the user's machine or on a server, storage, and the hosting provider behind the domain.
   - *Assumption:* "polished side-project" means one maintainer, near-zero running cost, and finish valued over breadth.
   - *Assumption:* no accounts and no server-side storage in `v1.0.0`; a world is its seed, settings and edits, kept in the browser or saved as a file.
   - *Assumption:* desktop browsers are the target; phones need only display a map.
   - *Assumption:* Earth-like planets only. Planet size, tilt and the like are settings, not derived from a star and an orbit.
   - *Assumption:* one map style in `v1.0.0`, an engraved-atlas look in the spirit of the name (Abraham Ortelius).
4. **Distribution and license.** A hosted web app at `ortelium.edward-sf.dev`, with its source public on GitHub under AGPL-3.0.
   - *Assumption:* AGPL-3.0-only, version 3 exactly, as the owner said; not "or later".
   - *Assumption:* the owner is the only reviewer, so pull requests need no approvals.
5. **Non-goals.** The owner named none outright; these follow from the options they did not choose: deriving the planet from its star and orbit; a library, command-line tool or data export for developers; an installed desktop app.
   - *Assumption:* also not in `v1.0.0`: simulated history (wars, dynasties, a timeline; the map is one present-day snapshot), city-street and dungeon maps, accounts, sharing links and collaboration.
