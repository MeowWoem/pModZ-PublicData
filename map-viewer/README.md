# pModZ Viewer Data

pModZ reads these files for the Maps page Viewer tab: map labels (city, place and water names) and points of interest (POIs), without updating the app.

## Files

- `maps-versions.json`: the list of maps that have data, along with their version.
- `<key>-data.json`: data for a map. `muldraugh` is the vanilla map (all vanilla POIs, across all cities); it is always loaded.
- `<key>-streets.xml` (optional): streets and railways added to that map, in the game's `streets.xml` format (see below). It uses the same version as `<key>-data.json` in `maps-versions.json`.

```json
{
  "muldraugh": "0.0.1",
  "WheatfieldTown": "0.0.1"
}
```

For a modded map, the key is the mod ID or the map folder name (`media/maps/<folder>`), case-insensitive. The file is only loaded if that mod is enabled in the profile and its map is active.

## Updating

Edit the `<key>-data.json` (or `<key>-streets.xml`) file, then **change its version** in `maps-versions.json` (any different value). pModZ checks `maps-versions.json` at most every 30 minutes and only downloads files whose version has changed or that it does not have yet. Offline, it keeps the last copy (`%APPDATA%\pmodz\cache\map-viewer\`).

To test before publishing: place the file in `%APPDATA%\pmodz\map-viewer.local\<key>-data.json` (and `<key>-streets.xml`). It takes precedence over the repository file, with no version needed.

## Data shipped by a mod

A mod can ship its own data in `<version folder>/pmodz/map-data.json` (the folder that holds the `mod.info` pModZ uses, such as `42`), or else in `common/pmodz/map-data.json`. Same format as `<key>-data.json`, plus an optional `version` field:

```json
{
  "version": "1.2.0",
  "pois": []
}
```

pModZ reads it when the mod is enabled in the profile (and, for a map mod, when one of its maps is active). Positions are those of the mod's own map: pModZ applies the offset if the map was moved. A mod without maps can ship one too, to add points of interest or to invalidate some, with world positions.

When the repository also has data for that mod, the higher version wins: the mod's `version` is compared with the one in `maps-versions.json`, number by number (`0.0.10` is higher than `0.0.9`). On a tie, or when the mod's file has no `version`, the repository file wins. A file in `map-viewer.local` always wins.

## `<key>-data.json` Format

```json
{
  "name": "Wheatfield Town",
  "hide-name": false,
  "labels": [
    { "name": "Alton", "style": "town", "position": [15549, 10000] },
    { "name": "Shadyside Lake", "style": "water-small", "position": [5781, 10071], "scale": 0.95 }
  ],
  "pois": [
    {
      "id": "muldraugh:rosewood-fire-department",
      "name": { "en": "Rosewood Fire Department", "fr": "Caserne de pompiers de Rosewood" },
      "type": "FireDepartment",
      "position": [8138, 11735],
      "description": { "en": "<p>…</p>", "fr": "<p>…</p>" },
      "custom-icon": false
    }
  ],
  "invalidate-pois": ["muldraugh:west-point-train-station"]
}
```

- `name` (optional): overrides the city names for this map (city labels from its `worldmap-annotations.lua` or `map.info`). Has no effect for `muldraugh`.
- `hide-streets` (optional): `true` hides the streets and railways of every other map (vanilla included) on the cells of this map, cut exactly at the cell borders. Without it, pModZ already does what the game does: the streets of a map are cut where a map loaded before it (higher in the map order) has cells. `hide-streets` goes further and also hides the streets of maps loaded before this one. The map's own streets and every `<key>-streets.xml` are always kept. Has no effect for `muldraugh`.
- `invalidate-streets` (optional): streets of this map's own `streets.xml` not to display, for maps whose streets are wrong. `true` hides all of them; a list of names (`["Ivy Road", "Cedar Avenue"]`, case-insensitive) hides only those. Redraw the right ones in `<key>-streets.xml`, which is never affected. Also applied in the game by the `pModZ - Streets` mod.
- `hide-name` (optional): `true` hides every city name the app found for this map (from its `worldmap-annotations.lua` or `map.info`). `name` then has no effect. Use it with `labels` to replace wrong or duplicated names.
- `labels` (optional): names to write on the map, like the labels of the in-game map (`worldmap-annotations.lua`). They are displayed like the map's own labels, with or without `hide-name`. A label that is invalid (no name, unknown style, bad position) is skipped.
  - `name`: the text. Use `\n` for a line break. Write it in normal case (`Shadyside Lake`): a name written entirely in capitals is shown in title case (`DEERHEAD LAKE` → `Deerhead Lake`), like the game's own labels.
  - `style`: the kind of label, which decides how it is drawn, when it is shown and which Viewer switch controls it. Same names as the game, with or without `text-`:

    | `style` | Used for | Default `scale` | Shown at game map zoom |
    |---|---|---|---|
    | `town` | towns and cities | 4.5 | 0 to 13 (from afar) |
    | `place` | places (parks, camps, trailer parks…) | 0.6 | 13.5 to 16.5 (up close) |
    | `forest` | forests | 5 | 0 to 13 (from afar) |
    | `water` | water | 0.666 | 0 to 24 |
    | `water-small` | small lakes and ponds | 0.6 | 0 to 24 |
    | `water-medium` | large lakes | 3.05 | 0 to 14.5 |
    | `water-nofade` | rivers | 3 | 0 to 24 |

    `building` labels from the game are not shown by the Viewer, so they are not accepted.
  - `position`: `[x, y]` (or `{ "x": …, "y": … }`) in tiles, using the game's coordinates (original position for a modded map, like POIs). To write the same name in several places (a long river), give a list of positions instead: `[[5624, 10047], [5480, 10190]]`. If one of them is invalid, the whole label is skipped.
  - `scale` (optional, greater than 0): text size, like `setScale` in `worldmap-annotations.lua`. The style alone does not set the size in the game (Ohio River is 3, Salt River 0.666, both `water-nofade`), so set it to match the importance of the name. Vanilla values: Louisville 10, other towns 4 to 4.5, Ohio River 3, Dark Wallow Lake 3.05, Wadsworth Lake 0.95, other lakes and Salt River 0.6 to 0.666, forests 5 to 5.1, places 0.6. The Viewer keeps the order but narrows the range (towns 13 to 18 px, forests 12 to 17 px, water 11 to 18 px, places always 12 px).

- `pois`: points of interest.
  - `id`: unique identifier in the form `<key>:<lowercase-name-with-hyphens>` (`muldraugh:west-point-fire-department`). It must never change once published, even if the name changes: other files use it to invalidate POIs. A POI without an `id` is displayed but cannot be invalidated.
  - `name`: name shown on hover and on the card. Object per language (`en`, `fr`, …) or plain string (treated as `en`).
  - `type` (optional): category, which selects the icon, its color, and the translated label. Recognized types (ignoring case, hyphens, and spaces): `FireDepartment`, `Police`, `Hospital`, `Pharmacy`, `GroceryStore`, `Restaurant`, `Cafe`, `Bar`, `GasStation`, `GunStore`, `Hardware`, `Mechanic`, `Clothing`, `Bookstore`, `Library`, `Hotel`, `School`, `Bank`, `Church`, `Warehouse`, `Military`, `Motel`, `TrailerPark`, `Farm`, `Prison`, `Office`, `PostOffice`, `ElectronicsStore`, `SportsStore`, `Mall`, `Museum`, `TrainStation`, `Airport`, `Boat`, `Camping`, `Lumberjacks`, `GatedCommunity`, `HorseRanch`, `Race`, `Stadium`, `Park`, `Shop`, `Factory`, `Government`, `Cemetery`, `Theater`, `Media`, `Gym`, `Brewery`, `Utility`, `Abandoned`, `Entertainment`, `CommunityCenter`, `Other`, and some synonyms (`FireStation`, `Clinic`, `Supermarket`, `Garage`, `Jail`, `Ranch`, `Store`, `TownHall`, `Cinema`, `Distillery`, …). An unknown type keeps a generic icon and is displayed as-is (`GolfCourse` → "Golf Course").
  - `position`: `[x, y]` (or `{ "x": …, "y": … }`), in tiles, using the game's coordinates (for a modded map, its original position: pModZ applies the offset itself if the map was moved).
  - `description` (optional): card text, per language or plain string. Limited HTML: `p`, `br`, `b`, `strong`, `i`, `em`, `u`, `s`, `small`, `span`, `ul`, `ol`, `li`, `h3`, `h4`, `blockquote`, `hr`. Other tags are reduced to their text (links, images, and scripts removed), and all attributes are ignored.
  - `custom-icon` (optional): `false`, or the name of a type to use its icon without changing the displayed category.

- `invalidate-pois` (optional): list of POI `id`s not to display, regardless of which map declares them. Used when a modded map removes or moves a location (vanilla or from another mod). Only applies if the file is loaded (mod enabled, map active). A moved location is invalidated here and then redeclared in `pois` with a new `id` (`<mod key>:…`).

Language: the app's language, otherwise `en`, otherwise the first available one.

A place name (`place` style, from `worldmap-annotations.lua` or `labels`) that has a POI with the same name (in any language) within 400 tiles is written under that POI's icon instead of at its own position, and is not listed twice in the search. If the POI is hidden (its category is filtered out), the name goes back to its own position.

## `<key>-streets.xml` Format

Same format as the game's `media/maps/<map>/streets.xml`, so the file can be copied as is into a mod:

```xml
<streets version="1">
    <street name="Ellroy Rd" width="8">
        <points>
            <point x="5402.0" y="10268.0"/>
            <point x="5480.5" y="10268.0"/>
        </points>
    </street>
</streets>
```

- Coordinates in tiles, using the game's coordinates (original position for a modded map, like POIs).
- `width` in tiles: 9 and more is drawn as a major road. Vanilla values go from 3 (railways, trails) to 17 (highways); most streets are 5 to 8.
- A name containing `Railroad` or `Branch Line` is drawn as a railway.

The easiest way to write it is the street editor of the Viewer (Tools > Edit streets): it saves `<key>-streets.xml` and `<key>-data.json` (with `hide-streets`) in `%APPDATA%\pmodz\map-viewer.local\`, ready to be copied here. A mod can also ship `pmodz/streets.xml` next to its `pmodz/map-data.json`.

The editor starts from the newest data it knows for that map: its local copy if there is one, otherwise the repository file or the mod's own `pmodz/` files (the newer version wins, as above). It records where it started in a `based-on` field of `<key>-data.json` (source, version and a fingerprint of the content). pModZ ignores this field everywhere else, so it can stay in a published file. When the repository or the mod later changes, the Viewer warns that the local copy hides newer data and lets you compare both, then keep your edits or take the new data.

## In the game

The street editor has a "Use in the game" switch per profile. When on, pModZ writes a `pModZ - Streets` mod (`Zomboid\mods\pModZ_Streets`) and adds it to the profile:

- the added streets (`<key>-streets.xml`, `pmodz/streets.xml`) appear on the in-game map;
- the `streets.xml` of each map whose streets are cut are replaced, for the map display only, by copies cut by pModZ. The game cuts them on its own, but on its old 300-tile grid, and it still draws a street when it is entirely covered.

The mod only acts when the game runs with the exact list of maps it was built for; otherwise the game behaves as usual. pModZ rebuilds it when the profile is applied. Navigation zones built from the streets (random car crashes, survivors in hordes) are not changed yet.
