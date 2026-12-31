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

**7. The owner's corrections to the first playback (2026-12-30).** The owner annotated passages of the playback; each passage is quoted, followed by the owner's comment, verbatim.

- On "a full globe is simulated, and any region can be drawn as a more detailed map that stays consistent with the world map.":
  > Globes are a roadmap feature. v1.0.0 is concerned with 2D fantasy maps like those found in novels or an atlas.
- On "no accounts and no server-side storage in v1.0.0; a world is its seed, settings and edits, kept in the browser or saved as a file.":
  > Correct. No accounts in v1.0.0. We should have rich export options, though.
- On "desktop browsers are the target; phones need only display a map.":
  > Correct. Desktop is the priority for v1.0.0. We can add native apps for phones and tablets if the product earns that sort of user base. This will probably need to be dependent on user accounts to facilitate cross-platform, which isn't part of v1.0.0 but can also be added to the roadmap.
- On "Earth-like planets only; planet size, tilt and the like are settings, not derived from a star and an orbit.":
  > v1.0.0 is only concerned with 2D fantasy maps, like those found in novels. Star maps and globes can be added to the roadmap. Isometric maps can also be added to the roadmap.
- On "one map style in v1.0.0, an engraved-atlas look in the spirit of the name (Abraham Ortelius)":
  > Yes, one style in v1.0.0 with the wiring to add additional styles as a roadmap feature.
- On "4. Distribution and license. A hosted web app at ortelium.edward-sf.dev, with its source public on GitHub under AGPL-3.0. Assumption: AGPL-3.0-only (version 3 exactly, not "or later"). Assumption: you are the only reviewer, so pull requests need no approvals.":
  > Yes, both assumptions are correct.
- On "deriving the planet from its star and orbit":
  > Add this to the star maps roadmap feature.
- On "an installed desktop app":
  > Possible roadmap feature. Low priority and only if it alone would deliver tools worth delivering.
- On "simulated history (wars, dynasties, a timeline), city-street and dungeon maps, accounts, sharing links and collaboration.":
  > Also a roadmap feature, low priority, and only if a user survey about it returns meaningful interest in the feature.
- The message that carried the annotations:
  > Add another roadmap feature to allow users to add lore content for entities on the map. This should depend on persistence and user accounts.

**8. You said globes are a roadmap feature and v1.0.0 is 2D maps like those in novels or an atlas. What sits behind a v1.0.0 map?** This replaces the answer to question 4.

> Flat world, with zoom for v1.0.0. The user will select `New +` from the collapsible sidebar. This will open a bento box menu where user will then select `Map`, `Isometric Map`, `Globe`, or `Star Map` from a menu, which will launch the appropriate editor.

The option the owner built on read: "Flat world, with zoom: The world is a flat rectangle from the start, with no planet behind it. v1.0.0 draws a 2D world map plus detailed regional maps. A later globe would mean reworking the simulation." Options not chosen: "Planet beneath, flat maps" (a whole planet simulated, drawn flat); "One flat map" (no world map and no zoom in v1.0.0).

**9. The owner's comments on the second playback (2026-12-30).** Each passage is quoted, followed by the owner's comment, verbatim.

- On "Assumption: rich export means images for screen and print, raster and vector, at a chosen size, with layers and labels on or off, plus a world file that reopens the map. It does not mean data for developers (heightmaps, GeoJSON).":
  > This is the correct read.
- On "Assumption: in v1.0.0 the menu offers only Map; the other three entries appear when their editors exist.":
  > Correct.
- On "Assumption: the sidebar lists the maps saved in this browser.":
  > Yes, under a collapsible `Maps` heading.
- On "Earth-like conditions; nothing in v1.0.0 is derived from a planet's size, tilt, star or orbit.":
  > Correct, but we can add these as low-priority roadmap features.
- On "the "why it should exist" assumption (other generators cannot explain why a feature is where it is)":
  > The map-making tools I've used all ignore the layered causality from which we're building through first-order principles. The explanation is a nice feature, but the goal is a more grounded approach to making maps.
- On ""polished side-project" meaning one maintainer, near-zero running cost, and finish over breadth.":
  > This is correct.

## Playback

Third version, presented to the owner on 2026-12-30 after the corrections in questions 7 and 9 and the answer to question 8, and confirmed by the owner the same day. Assumptions are the agent's, made in place of a question; "confirmed" marks an assumption the owner has since confirmed.

1. **Product statement.** Ortelium is a fantasy map generator that runs in the browser and derives a world from causes instead of drawing one from noise. Plate tectonics raise the mountains, erosion and rainfall carve the rivers, winds and currents set the climate, and climate sets the biomes; then people follow from the land, so that settlements, roads, borders, cultures and names emerge from the geography instead of being scattered on top. It is for writers, game masters and hobby worldbuilders who want a believable, good-looking 2D map of their world, like those found in novels or an atlas, to look at, print and share. Ortelium is a workspace of editors: `New +` in a collapsible sidebar opens a bento box menu of `Map`, `Isometric Map`, `Globe` and `Star Map`, each of which launches its own editor. `v1.0.0` ships the `Map` editor.
   - Why it should exist, from the owner's words: the map-making tools the owner has used "all ignore the layered causality" of a world. The goal is "a more grounded approach to making maps", in which each layer is built from the one beneath it. That a map can then explain why a feature is where it is "is a nice feature", not the goal.
2. **What `v1.0.0` means.** A worldbuilder opens `ortelium.edward-sf.dev` in a desktop browser, selects `New +` and then `Map`, picks a seed and a few settings, and gets a finished, labelled 2D world map: terrain, rivers, climate, biomes, towns, roads, borders, names. The world is a flat rectangle with no planet behind it. They can steer the causes (for example place continents or plates, set sea level, choose how many realms) and regenerate; pick any region and get a more detailed regional map consistent with the world map; hand-edit the outcome (move a city, rename a river, redraw a border); and export it through rich export options.
   - *Assumption, confirmed:* "rich export options" means images for screen and for print, raster and vector, at a chosen size, with layers and labels switched on or off, plus a world file that reopens the map for editing. It does not mean data for developers (heightmaps, GeoJSON).
   - *Assumption, confirmed:* in `v1.0.0` the menu offers only `Map`; the other three entries appear when their editors exist.
   - *Assumption, confirmed:* the sidebar lists the maps saved in this browser, "under a collapsible `Maps` heading".
3. **Constraints.**
   - Fixed, in the owner's words: it "runs in a browser", is "a polished side-project", and is "hosted at `ortelium.edward-sf.dev`". "Desktop is the priority for v1.0.0." "No accounts in v1.0.0." One style in `v1.0.0`, "with the wiring to add additional styles".
   - Open: the language, the rendering technology, whether generation runs on the user's machine or on a server, storage, and the hosting provider behind the domain.
   - *Assumption, confirmed:* "polished side-project" means one maintainer, near-zero running cost, and finish valued over breadth.
   - *Assumption, confirmed:* no server-side storage in `v1.0.0`; a world is its seed, settings and edits, kept in the browser or saved as a file.
   - *Assumption, confirmed:* the one style in `v1.0.0` is an engraved-atlas look in the spirit of the name (Abraham Ortelius).
   - *Assumption, confirmed:* Earth-like conditions. Nothing in `v1.0.0` is derived from a planet's size, tilt, star or orbit.
4. **Distribution and license.** A hosted web app at `ortelium.edward-sf.dev`, with its source public on GitHub under AGPL-3.0.
   - *Assumption, confirmed:* AGPL-3.0-only, version 3 exactly; not "or later".
   - *Assumption, confirmed:* the owner is the only reviewer, so pull requests need no approvals.
5. **Non-goals for `v1.0.0`.** Everything in part 6, and a library, command-line tool or data export for developers, which is not on the roadmap either.
6. **On the roadmap after `v1.0.0`.** The owner's list; conditions are the owner's words.
   - Persistence and user accounts.
   - Lore content for entities on the map; depends on persistence and user accounts.
   - Additional map styles, on the wiring `v1.0.0` ships.
   - The `Isometric Map` editor.
   - The `Globe` editor.
   - The `Star Map` editor, including deriving the planet from its star and orbit; the derivation is low priority.
   - Deriving a world from its planet's size and tilt: low priority.
     - *Assumption, confirmed:* "low-priority" applies to these derivations, not to the `Star Map` editor itself.
   - Native apps for phones and tablets, "if the product earns that sort of user base"; depends on user accounts.
   - An installed desktop app: "Low priority and only if it alone would deliver tools worth delivering."
   - Simulated history (wars, dynasties, a timeline), city-street and dungeon maps, sharing links and collaboration: "low priority, and only if a user survey about it returns meaningful interest in the feature."
     - *Assumption, confirmed:* the survey condition applies to each of these separately, and not to accounts, which the owner put on the roadmap unconditionally as what lore and the native apps depend on.

## Confirmation

Asked on 2026-12-30: "Do you confirm the Ortelium playback as it now stands? It includes the rewritten reason to exist (a more grounded, layered-causality approach to making maps), the `Maps` sidebar heading, the two low-priority planet derivations on the roadmap, and my two remaining readings: low priority applies to the derivations and not the Star Map editor, and the user-survey condition does not apply to accounts. Research into comparable projects starts once you confirm."

The owner's answer:

> Confirmed

The owner chose it from two options; it read: "The playback is right, including both remaining readings. Record this as my confirmation and start the research." The other option was "Needs a change".
