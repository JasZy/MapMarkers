Map Markers 0.2
===============

For Baldur's Gate: Enhanced Edition and Baldur's Gate II: Enhanced Edition
(Shadows of Amn, Throne of Bhaal and the Enhanced Edition characters' quests).

Map Markers adds notes to the area maps, so you can see where things are:
exits, quest items, quest enemies, hidden caches, treasure, joinable NPCs,
merchants and named characters. Hover a marker on the area map to read it.

Every kind of marker is a separate question in the installer, so you choose
which ones you want.


Installing
----------

Put the map_markers folder and setup-map_markers.exe in your game folder and
run setup-map_markers.exe. It asks a question for each kind of marker:

  Exits (green)                 every door, stair and cave entrance to
                                another area, named after where it leads:
                                "Friendly Arm Inn", "Exit to Beregost",
                                "Stairs up", "Down a level",
                                "Secret door: To Entrance to Dungeon"
  Secret doors (light gray)
  Quest items in containers     an item a quest asks for:
  (violet)                      "Quest item: Joseph's Greenstone Ring"
  Hidden caches (orange)        invisible containers you only find by
                                searching: "Treasure"
  Treasure in the wilderness    containers in outdoor areas outside towns
  (orange)                      that hold something of value: an item
                                worth 50 gold or more, not just coins
  Quest enemies (red)           "Gnoll (carries Perdue's Short Sword)"
  Joinable NPCs (dark blue)     "Khalid and Jaheira (joinable)"
  Merchants, temples and inns   "Bentley Mirrorshade (inn)"
  (gray)
  Named NPCs (blue)             characters with a name of their own and
                                something to say

No double markers: markers come in three groups, passages (exits, secret
doors), items (quest items, caches, treasure) and creatures (enemies, NPCs,
merchants). A marker is not added where the map already has a note of the
same group close by; the game's own labels and notes from other mods count
as passages unless their color says otherwise. So an innkeeper standing next
to an exit gets a marker, but an innkeeper gets one marker, not two. Within
a group, the order above decides which one wins a shared spot.

Markers of Map Markers' own that land together share one note: names that
start the same are combined ("Voice of the East/West/South/North"), and
people standing together are listed in one marker ("Laerta, Louise"), up to
four names. The game's own labels and other mods' notes are never changed.


Please note
-----------

* NPCs and creatures: a marker shows where they start. They walk around, so
  you may find them somewhere else. And some characters only appear later in
  the story (Elminster, for example), but their marker is there from the
  start of the game.

* Building names: a door is named after the label the game puts on the
  building. A house with no label is named after the named characters who
  live there: one ("Arkion's Home", or "Maltz's Shop" when they sell things)
  or two ("Laerta and Louise's Home"). Upper floors take the ground floor's
  name. A house with nobody like that, or with more than two, says
  "Entrance".

* Exits along the map's edge: their markers stay a little inside the map,
  and below the World Map button at the top, so the area map shows them.

* Saved games: a save keeps its own copy of every area you have already
  visited, and that copy does not get the new markers. Areas you have not
  been to yet show them. A new game shows them everywhere.

* Other mods: the installer reads the game as it is when you install, so
  install Map Markers after mods that add or change areas, quests or NPCs.

* Quest items and enemies are found from the dialogs: an item counts when a
  dialog asks the party for it or takes it, unless a store sells it or it
  turns up in more than three places (wolf pelts, bandit scalps).

* Language: the names of places, people and items come from the game, in
  the language you install the mod in. The mod's own words ("Exit to",
  "Treasure", "joinable") are English. The notes go into the language
  WeiDU installs to: if you play in a different language than the one you
  chose for your mods, the notes show up empty.


Settings
--------

The top of map_markers/setup-map_markers.tp2 has a few settings: how close
two notes may be, how far exit markers stay from the map's edges, what an
item must be worth to count as treasure, areas to leave alone (BG2's
tutorial), names for areas the game data cannot name (Baldur's Gate's
districts and sewers), and names that are a job rather than a person
("Town Crier"), which get no Named NPC marker.


Uninstalling
------------

Run setup-map_markers.exe again and choose to uninstall.
