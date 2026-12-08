# pModZ Auto-Categorization Rules

pModZ downloads `mods-autocat.json` from this repository when you click "Auto-categorize" on the Mods page.
If the download fails, it uses the last saved copy (`%APPDATA%\pmodz\mods-autocat.json`).

## Format

```json
{
    "format": "pmodz-autocat",
    "version": 1,
    "categories": [ { "path": "Vehicles/KI5", "collapsed": true } ],
    "rules": [
        { "category": "Vehicles/KI5", "match": { "author": "KI5" } }
    ]
}
```

- `category`: group path, with levels separated by `/` (up to 8 levels). Groups are created as needed.
- `match`: criteria. **All** given criteria must match. For a criterion, a list means "any of these values".
  - `modId`, `workshopId`, `name` (display name), `author`, `tag` (Workshop tags), `source` (`workshop`, `local`, or `dev`).
  - For `author`, pModZ checks the full author string and each name separated by `,`, `;`, `&`, `+`, `/`, or `and`.
- `not` (optional): same criteria; if the mod matches it, the rule is skipped.
- `priority` (optional, default `0`): higher-priority rules run first. For equal priority, file order matters. **The first matching rule wins.**
- `categories` (optional): settings for created groups. `collapsed: true` creates them collapsed.

Criterion values:

- plain text: case-insensitive equality (`"KI5"`);
- `*` and `?`: wildcards (`"*Lib"`, `"Tsar*"`);
- `/…/`: regular expression, case-insensitive (`"/^\\[UI\\]/"`).

You can also write criteria directly on the rule without `match`: `{ "category": "Maps", "tag": "Map" }`.

## Local Testing

A `%APPDATA%\pmodz\mods-autocat.local.json` file (same format) is read in addition to the online file; its rules run first at equal priority.

## Load Order

pModZ never breaks an already-satisfied rule (require, load after, load before). If moving a mod into its category would break one, it stays in place outside any group, and pModZ indicates this.