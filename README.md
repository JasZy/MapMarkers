# Map Markers

A WeiDU mod for Baldur's Gate: Enhanced Edition and Baldur's Gate II: Enhanced Edition that adds notes to the area maps, so you can see where things are: exits, quest items, quest enemies, hidden caches, treasure, joinable NPCs, merchants and named characters. Hover a marker on the area map to read it.

Every kind of marker is a separate component, so you pick the ones you want. Markers come in three groups, passages (exits, secret doors), items and creatures, and a marker is never added where the map already has a note of the same group close by, whether the game's own or one from another mod. So an innkeeper next to an exit gets a marker, but an innkeeper gets one marker, not two.

Markers of Map Markers' own that land together share one note: names that start the same are combined ("Voice of the East/West/South/North", "Quest item: Kiel Wardstone/Fuernebol Wardstone"), and people standing together are listed in one marker ("Laerta, Louise"), up to four names. The game's own labels and notes from other mods are never changed.

The installer finds everything in the game's own data (areas, scripts, dialogs, stores), so it also marks what other mods add, as long as Map Markers is installed after them.

## Requirements

- Baldur's Gate: Enhanced Edition, or
- Baldur's Gate II: Enhanced Edition (Shadows of Amn, Throne of Bhaal and the Enhanced Edition characters' quests)

Siege of Dragonspear isn't supported yet.

## Installation

1. Extract this mod so that the `map_markers` folder and `setup-map_markers.exe` are in your game folder.
2. Run `setup-map_markers.exe` and answer the question for each kind of marker.

Install it after mods that add or change areas, quests or NPCs.

## Components

| Component | Color | Example |
|---|---|---|
| Exits: every door, stair and cave entrance to another area, named after where it leads | green | "Friendly Arm Inn", "Exit to Beregost", "Stairs up", "Down a level", "Secret door: To Entrance to Dungeon" |
| Secret doors | light gray | "Secret door" |
| Quest items in containers | violet | "Quest item: Joseph's Greenstone Ring" |
| Hidden caches: invisible containers you only find by searching | orange | "Treasure" |
| Treasure in the wilderness: containers outside towns with an item worth 50 gold or more (not just coins) | orange | "Treasure" |
| Quest enemies: hostile creatures that carry a quest item, or whose death a quest checks | red | "Gnoll (carries Perdue's Short Sword)" |
| Joinable NPCs | dark blue | "Khalid and Jaheira (joinable)" |
| Merchants, temples and inns | gray | "Bentley Mirrorshade (inn)" |
| Named NPCs: characters with a name of their own and something to say | blue | "Landrin" |

When two markers of the same group would land on the same spot, the one higher in this list wins.

## Good to know

- **NPCs and creatures:** a marker shows where they start. They walk around, so you may find them somewhere else. Some characters only appear later in the story (Elminster, for example), but their marker is there from the start of the game.
- **Saved games:** a save keeps its own copy of every area you have already visited, and that copy doesn't get the new markers. Areas you haven't been to yet show them, and a new game shows them everywhere.
- **Building names:** a door is named after the label the game puts on the building. A house with no label is named after the named characters who live there: one ("Arkion's Home", or "Maltz's Shop" when they sell things) or two ("Laerta and Louise's Home"). A house with nobody like that, or with more than two, stays "Entrance".
- **Quest items and quest enemies** come from the dialogs: an item counts when a dialog asks the party for it or takes it, unless a store sells it or it turns up in more than three places (wolf pelts, bandit scalps).
- **Language:** names of places, people and items come from the game, in the language you install the mod in. The mod's own words ("Exit to", "Treasure", "joinable") are English. The notes go into the language WeiDU installs to: if you play in another language than the one you chose for your mods, the notes show up empty.

## Settings

The top of `map_markers/setup-map_markers.tp2` has a few settings: how close two notes may be, how far exit markers stay from the map's edges, what an item must be worth to count as treasure, areas to leave alone (BG2's tutorial), names for areas the game data can't name (the Baldur's Gate districts and the sewers), and names that are a job rather than a person ("Town Crier"), which get no Named NPC marker.

## Uninstalling

Run `setup-map_markers.exe` again and choose to uninstall.
