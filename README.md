# blindgaming-registry

[![Registry validation](https://github.com/distantorigin/blindgaming-registry/actions/workflows/validate.yml/badge.svg)](https://github.com/distantorigin/blindgaming-registry/actions/workflows/validate.yml)
![Games](https://img.shields.io/github/directory-file-count/distantorigin/blindgaming-registry/registry/games?type=file&extension=json&label=games&color=2f6f6f)
![Mods](https://img.shields.io/github/directory-file-count/distantorigin/blindgaming-registry/registry/mods?type=file&extension=json&label=mods&color=6f4f8f)
![Schema](https://img.shields.io/badge/schema-v1-555555)

The public data registry for [Blind Gaming Database](https://blindgaming.net).
It contains game, accessibility mod, and creator records, guides, JSON schemas, and a validator.

A game is represented by one file in [registry/games](registry/games). An accessibility mod is
one file in [registry/mods](registry/mods). The website imports updates from this repository.

Contributions are welcome. Include links to accessibility documentation or player
reports when available.

## Contributing

For a new playable game or accessibility mod, start with the
[submission tool](https://blindgaming.net/submit). It helps you find store pages
and create the JSON records.

To edit locally, install Python 3.12 or later and uv, then clone the repository:

```sh
git clone https://github.com/distantorigin/blindgaming-registry.git
cd blindgaming-registry
uv sync --locked --extra test
```

Save game records in `registry/games`, mod records in `registry/mods`, creator
records in `registry/creators`, emulator and port records in
`registry/projects`, and Markdown guides in `registry/guides`.
You can create or edit these files by hand.

Include the records needed to explain how the game is accessible:

- If the game is accessible on its own, submit the game record.
- If the game is accessible because of a mod, submit the game and mod together.
- If the game already exists, the mod record can point at that game ID.
- If the mod already exists, the game record can point at that mod ID. For
  example, some Ren'Py games share one Ren'Py accessibility mod.

A game that requires a mod sets `accessibility.accessVia` to `"mod"` and
`primaryModId` to the mod ID. The mod lists each supported game in `gameIds`.
Both records must reference each other before the pull request is merged.

Before opening a pull request, format and validate the checkout:

```sh
uv run blindgaming-registry format
uv run blindgaming-registry validate
```

For record-only changes, those two commands are usually enough. If you change
schemas, validator code, workflow files, or documentation examples, run the
validator tests too:

```sh
uv run python -m pytest validator/tests -q
```

Keep pull requests focused. A PR that adds a mod-based accessibility path should
include the game record, the mod record, and the cross-links between them.

If editing records is impractical, open an issue with the game or mod name and
the change you want. A maintainer can turn it into a record.

For a game played in an emulator or through a port, read the listing rule in
[Emulation and ports](#emulation-and-ports) first. The player brings their own
copy, and no record links to a download that contains the game. The submission
tool does not create these records yet, so write them by hand.

## Record rules

The [JSON schemas](schemas/v1) define the complete record format:

- `schemaVersion` is the registry format version. Current value: 1.
- `id` matches the filename without .json.
- IDs and filenames are permanent after publication.
- Unknown fields are rejected.

```text
registry/games/example-game.json -> "id": "example-game"
registry/mods/example-accessibility-mod.json -> "id": "example-accessibility-mod"
registry/projects/example-emulator.json -> "id": "example-emulator"
```

Do not delete a published game, mod, or project record to fix or remove it.
Archive it instead. To remove a creator, first remove its media references from active and
archived games.

## Record format

### Game records

Game files live in `registry/games/<id>.json`.

Required fields:

- `schemaVersion`: always 1
- `id`: lowercase record ID, matching the filename
- `status`: active or archived
- `name`: the game title
- `stores`: store pages for the game, or an empty list for a game with no
  store that has a play method
- `accessibility`: what we know about blind accessibility

Optional fields you will see often:

- `playMethods`: how to play the game in an emulator or through a port; see
  [Emulation and ports](#emulation-and-ports)
- `resources`: links about the game or its accessibility
- `media`: recordings with creator attribution and optional context
- `releaseYear`: four-digit year

### Store links

Use `stores` for places someone can get the game. Each entry has:

- `store`: steam, gog, humble, battlenet, psn, xbox, switch, appstore, or googleplay
- `url`: the store page
- `primary`: only on the main listing, always true
- `playAccess`: only on games with play methods; see
  [Emulation and ports](#emulation-and-ports)

A game needs at least one store or at least one play method. A game with no
store uses `"stores": []` and has no primary store. When a game lists stores,
use exactly one primary store. If the game has a Steam page, use Steam as the
primary store unless another listing is the better canonical source. For
GOG-only, Humble-only, or console-only games, use the best available listing.
The primary store controls display order and price checking priority.

Battle.net uses `battlenet`, with a product page such as
`https://shop.battle.net/en-us/product/hearthstone`.

Store links belong only in `stores`, never in `resources`. Omit storefronts
that are not supported as store entries, including Fanatical and itch.io.

```json
"stores": [
  {
    "store": "steam",
    "primary": true,
    "url": "https://store.steampowered.com/app/1234560/Example_Game/"
  },
  {
    "store": "gog",
    "url": "https://www.gog.com/game/example_game"
  }
]
```

Do not add store identity fields to records. The validator derives them from the URL:

- `https://store.steampowered.com/app/1234560/Example_Game/` becomes
  `steam:1234560`
- `https://store.playstation.com/en-us/concept/10006418` becomes
  `psn:concept/10006418`
- `https://apps.apple.com/us/app/example-game/id1234567890` becomes
  `appstore:id1234567890`
- `https://play.google.com/store/apps/details?id=com.example.game` becomes
  `googleplay:com.example.game`

Those derived identities prevent duplicate records from claiming the same store
page.

### Platforms

Each store belongs to one browsing category: steam, gog, humble, and battlenet are
`pc`; psn, xbox, and switch are `console`; appstore and googleplay are
`mobile`. The category decides which site page shows the listing. It does
not describe operating systems. Steam covers Windows, Mac, and Linux and is
still `pc`. An App Store listing means the iOS build; Mac App Store pages
are rejected. App Store URLs must include the two-letter country segment,
for example `https://apps.apple.com/us/app/example-game/id1234567890`; the
country-less form is rejected.

Google Play listings are the only store URLs that carry a query string, and
it must be exactly `?id=<package>`.

An active game whose accessibility comes from a mod (`accessVia: mod`) may
list only `pc` stores. The registry currently supports mod-based accessibility only
on PC; console and mobile store links would imply support that these records
do not establish. A game with play methods is the exception: it may use mod
access whatever stores it lists, but its console and mobile listings must set
`playAccess` to `original-only`.

### Accessibility

The `accessibility` object may be empty when details are unknown. When available,
describe the features that make the game playable and any known limitations.

Common accessibility fields:

- `description`: one to a few plain sentences about what works and what does
  not
- `coverage`: full, mostly, partial, or none
- `confidence`: verified if someone checked it, reported if it has not
  been directly verified
- `accessVia`: native or mod
- `primaryModId`: required when accessVia is mod
- `tags`: `blind` or `audio-description`; these tags may be deprecated in a
  future update
- `wikiRatingUrl`: the Accessible Gaming Wiki rating page, if there is one

The website also uses `iap:appstore` and `iap:googleplay` tags to indicate
in-app purchases. It maintains these automatically from store pages during
price updates; do not include them in registry records.

Keep ratings and articles separate. `wikiRatingUrl` is for the rating page the
site uses. A normal Accessible Gaming Wiki article link goes in `resources`.

### Resources

Resources are named links to supporting information:

```json
"resources": [
  {
    "name": "Accessibility notes",
    "url": "https://example.com/example-game-accessibility"
  }
]
```

Use the name to say where the link goes. Resources accept only `name` and `url`.

### Media

Put recordings in the game's optional `media` array. When present, it contains
1 to 32 entries. Each requires `name`, `url`, `creatorId`,
`creatorProfileUrl`, and `mediaType`. Names contain at most 120 characters.
`creatorId` references a creator record; `creatorProfileUrl` must exactly match
one of that creator's profile URLs. Formats are `video`, `playlist`, `audio`,
`highlight`, and `vod`. Use `vod` for an archived stream on any platform.
`startUrl` optionally links to a selected episode or starting point. `note` is
optional public context (1 to 600 characters), such as sighted assistance or an
older mod version. Unknown fields are rejected. References are checked on active
and archived games.

Each exact URL must be unique across a game's resources and media. The same URL
may appear on different games, with each game owning its start link and note.

Recording URLs and start links use the ordinary HTTPS policy with a narrow
YouTube exception: `https://www.youtube.com/watch?v=<id>` and
`https://www.youtube.com/playlist?list=<id>`. A start link may also use
`https://www.youtube.com/watch?v=<id>&t=<seconds>`. IDs contain 1 to 128 ASCII
letters, digits, underscores, or hyphens; seconds are a nonnegative integer
without leading zeros. Parameter order is fixed. Extra parameters, encoded
parameter names, fragments, and timestamps on primary URLs are rejected.
Ordinary resource URLs and creator profile URLs keep the existing URL policy.

### Example game

<!-- registry-example: game -->
```json
{
  "schemaVersion": 1,
  "id": "example-game",
  "status": "active",
  "name": "Example Game",
  "stores": [
    {
      "store": "steam",
      "primary": true,
      "url": "https://store.steampowered.com/app/1234560/Example_Game/"
    }
  ],
  "accessibility": {
    "description": "Accessible with the Example Accessibility Mod.",
    "coverage": "full",
    "confidence": "verified",
    "accessVia": "mod",
    "tags": [
      "blind"
    ],
    "wikiRatingUrl": "https://accessiblegaming.wiki/AccessibilityRating/ExampleGame/Blind",
    "primaryModId": "example-accessibility-mod"
  },
  "resources": [
    {
      "name": "Accessibility notes",
      "url": "https://example.com/example-game-accessibility"
    }
  ],
  "media": [
    {
      "name": "Example playthrough",
      "url": "https://www.youtube.com/playlist?list=PLExamplePlaylist",
      "creatorId": "example-creator",
      "creatorProfileUrl": "https://www.youtube.com/@example",
      "mediaType": "playlist",
      "startUrl": "https://www.youtube.com/watch?v=first",
      "note": "Historical release; controls may differ."
    }
  ],
  "releaseYear": "2026"
}
```

### Emulation and ports

A game can record play methods outside a store: in an emulator, or through a
community port. Recompilations and engine reimplementations count as ports.

#### What may be listed

We list something if the player has to bring their own copy of the game, and we
never link to the game itself.

| Case | Listed |
|---|---|
| A mod used with an emulator | Yes: link the mod and emulator |
| A port or recompilation built from the player's own ROM or disc | Yes: link the project |
| A ROM hack or fan translation shared as a patch | Yes: link the patch |
| A download with the game's files inside, including pre-patched ROMs | No |
| A fan re-release of an unavailable game with its files included | No |

This applies to every link in a record, including resources and mod downloads.
Curators enforce it on review. The validator cannot detect it.

#### Play methods

`playMethods` is an optional list of up to 8 entries. A game can have several,
for example one mod used in an emulator and another used with a recompilation.
Entries keep the order you write them in. Each has:

- `method`: `emulator` or `port`
- `system`: the original system, from the list below
- `projectId`: the ID of the emulator or port it runs in, from the project
  records; required for a port, optional for an emulator. Leave it out of an
  emulator entry when any emulator for the system will do. The project's `kind`
  must match `method`.
- `patch`: optional `name` and `url` of a patch, for ROM hacks and translations
- `modIds`: optional IDs of the mods that work with this play method, from
  1 to 32 with no repeats. Leave the field out rather than writing an empty
  list. Each mod must list the game in its `gameIds`, and on an active game
  each mod must be active.

Two entries may not share the same method, system, project, and patch URL.
Entries that differ only in their mods or link names are duplicates, so list
all the mods for one play method in a single entry.

Coverage and the accessibility description stay one per game and reflect the
best play method. Use the description to explain differences. Use
`accessVia: native` for a port with screen reader support built in, or a game
that is playable without a mod.

#### Stores on these games

A game with a play method may have no store at all: `"stores": []`. An archived
game with no store needs no `reservedStores`.

When it does list stores, every listing sets `playAccess`:

- `as-sold`: the version sold by this store is accessible
- `files-only`: a play method uses the files from this purchase, such as a
  Steam copy feeding an open source engine
- `original-only`: the listing is only a link to the original. Buying it there
  does not give you the accessible version, so the site shows no prices or
  sales for it.

Use `original-only` unless you know one of the others is true. On a game that
uses mod access, console and mobile stores must use `original-only`.

Adding `playMethods` to a game that already lists stores means setting
`playAccess` on each of them. Use `as-sold` for a listing that still works as
it did, or its prices and sales stop showing.

#### Project records

Project files live in `registry/projects/<id>.json`. A project is an emulator
or a port that games are played in. Many games can share one project, so its
name and link are written once.

- `name`: the project's name
- `kind`: `emulator` or `port`
- `homeUrl`: the project's page

A project is archived like a game or mod. An active game cannot use an
archived project.

<!-- registry-example: project -->
```json
{
  "schemaVersion": 1,
  "id": "example-emulator",
  "status": "active",
  "name": "Example Emulator",
  "kind": "emulator",
  "homeUrl": "https://example.com/example-emulator"
}
```

<!-- registry-example: project -->
```json
{
  "schemaVersion": 1,
  "id": "example-port",
  "status": "active",
  "name": "Example Port",
  "kind": "port",
  "homeUrl": "https://example.com/example-port"
}
```

#### System IDs

| ID | System |
|---|---|
| `nes` | NES |
| `snes` | Super Nintendo |
| `n64` | Nintendo 64 |
| `gamecube` | GameCube |
| `wii` | Wii |
| `wii-u` | Wii U |
| `switch` | Nintendo Switch |
| `game-boy` | Game Boy |
| `game-boy-color` | Game Boy Color |
| `game-boy-advance` | Game Boy Advance |
| `ds` | Nintendo DS |
| `3ds` | Nintendo 3DS |
| `ps1` | PlayStation |
| `ps2` | PlayStation 2 |
| `ps3` | PlayStation 3 |
| `psp` | PSP |
| `ps-vita` | PS Vita |
| `xbox` | Xbox |
| `xbox-360` | Xbox 360 |
| `genesis` | Sega Genesis |
| `saturn` | Sega Saturn |
| `dreamcast` | Dreamcast |
| `atari-2600` | Atari 2600 |
| `arcade` | Arcade |
| `dos` | DOS |
| `windows` | Windows |
| `ios` | iOS |
| `android` | Android |

#### What counts as one game

- Titles sold separately get separate records, including paired versions (Ruby
  and Sapphire) and remakes. A community list entry such as "all GBA Pokemon
  games" becomes one record for each game.
- Regional releases and translations are play methods of the original.
- A ROM hack with its own title and substantial new content gets its own
  record, with the patch on its play method. Smaller patches are a play method
  of the base game.

#### Example emulated game

<!-- registry-example: game -->
```json
{
  "schemaVersion": 1,
  "id": "example-emulated-game",
  "status": "active",
  "name": "Example Emulated Game",
  "stores": [],
  "playMethods": [
    {
      "method": "emulator",
      "system": "game-boy-advance",
      "projectId": "example-emulator",
      "modIds": [
        "example-accessibility-mod"
      ]
    },
    {
      "method": "port",
      "system": "game-boy-advance",
      "projectId": "example-port",
      "patch": {
        "name": "Example translation patch",
        "url": "https://example.com/example-translation-patch"
      }
    }
  ],
  "accessibility": {
    "description": "Accessible in the emulator with the Example Accessibility Mod. The port has no screen reader support yet.",
    "coverage": "mostly",
    "confidence": "reported",
    "accessVia": "mod",
    "primaryModId": "example-accessibility-mod"
  },
  "releaseYear": "2004"
}
```

### Creator records

Creator files live in `registry/creators/<id>.json`. Each record requires
`schemaVersion`, `id`, `name`, and at least one profile. Profiles require a
`platform` (`youtube`, `twitch`, `audiopub`, or `website`) and a public HTTPS
`url`. Profile URLs must be unique within the creator record. An optional
profile `name` distinguishes channels; otherwise the creator name is used.
When a platform repeats, every profile on that platform needs a name that is
distinct after whitespace normalization and case folding.

Use the creator's public channel branding for `name`. Optional `aliases` are
self-published handles useful for recognition. Do not copy inferred personal
identities, research notes, or biographies into public names or aliases.
Creators can be listed before any game recordings are published.

<!-- registry-example: creator -->
```json
{
  "schemaVersion": 1,
  "id": "example-creator",
  "name": "Example Creator",
  "aliases": [
    "ExampleHandle"
  ],
  "profiles": [
    {
      "platform": "youtube",
      "url": "https://www.youtube.com/@example"
    }
  ]
}
```

The formatter sorts aliases by text and profiles by platform, then URL.
Creator files are included in the snapshot digest. Snapshots without creator
files keep their previous digest.

### Mod records

Mod files live in `registry/mods/<id>.json`.

Required fields:

- `schemaVersion`: always 1
- `id`: lowercase record ID, matching the filename
- `status`: active or archived
- `gameIds`: games this mod makes accessible
- `name`: mod name
- `homeUrl`: project page
- `links`: download, discussion, or funding links

Common optional fields:

- `framework`: short implementation note, such as Python mod
- `releaseSource`: a GitHub repository (kind github) or a Nexus Mods mod page
  (kind nexus); BlindGaming.net scans it for updates and new releases
- `releaseSource.tagFilter`: only for a GitHub repository that holds releases
  for several mods. Write the mod's tag with one `*` in place of the version,
  such as `hearthstone-maccess-*` for `hearthstone-maccess-v37.2`. The version
  must start with a digit, or `v` and a digit. Leave it out for a repository
  with one mod.

Every mod link has requiresPayment. Use true only when the linked download
requires payment before someone can get the mod. Use false for free downloads,
discussions, source repositories, and funding pages. Only download links can
set it to true.

### Example mod

<!-- registry-example: mod -->
```json
{
  "schemaVersion": 1,
  "id": "example-accessibility-mod",
  "status": "active",
  "gameIds": [
    "example-emulated-game",
    "example-game"
  ],
  "name": "Example Accessibility Mod",
  "framework": "Screen reader mod",
  "homeUrl": "https://github.com/blindgaming-example/example-accessibility-mod",
  "releaseSource": {
    "kind": "github",
    "repositoryUrl": "https://github.com/blindgaming-example/example-accessibility-mod"
  },
  "links": [
    {
      "kind": "download",
      "label": "Latest release",
      "url": "https://github.com/blindgaming-example/example-accessibility-mod/releases",
      "requiresPayment": false
    }
  ]
}
```

### Archiving

Do not delete published records. To retire a record:

1. Keep the file.
2. Set `status` to `archived`.
3. Add `archivedAt`.
4. Add `archiveReason`.
5. Add `replacedBy` only if there is an active replacement record of the same
   kind.

Archived games with stores also need `reservedStores`. This preserves store
identities that belonged to the archived game, so a later record cannot
accidentally claim the same Steam app, PSN concept, Xbox product, and so on.

### Guide records

A guide is a standalone accessibility guide or walkthrough, not tied to any
particular game or mod. Unlike games and mods, a guide has no permanent ID
beyond its filename and no archive lifecycle: editing or deleting the file
is how you update or retire it. Use `draft: true`
to keep an unfinished guide out of the website. Drafts remain visible in this
public repository.

Guide files live in `registry/guides/<id>.md`. Each file starts with a
frontmatter block:

```text
---
title: Getting started with a screen reader
author: Jane Doe
lastModified: 2026-08-01
---

Body Markdown starts here, after exactly one blank line.
```

A draft adds one more line at the end of the frontmatter:

```text
---
title: Getting started with a screen reader
author: Jane Doe
lastModified: 2026-08-01
draft: true
---
```

- `title` is required. `author`, `lastModified`, and `draft` are optional. Omit the
  line entirely rather than leaving it blank.
- `lastModified` uses `YYYY-MM-DD`.
- `draft: true` keeps the guide in the repository without publishing it. The
  site skips drafts on import, so the guide has no page until the line is
  removed. It is the only accepted value; leave the line out to publish.
- The guide ID comes from its filename without `.md`, using lowercase words
  separated by hyphens. Do not add an `id` field to the frontmatter.
- The body is plain Markdown: headings, paragraphs, emphasis, links, lists,
  blockquotes, and code blocks. Raw HTML is not supported.
- Like JSON records, a guide file has one canonical form. The
  `blindgaming-registry format` command formats guides as well as JSON records.

## Validation

Pull requests run validation automatically. For ordinary record edits, that is
usually all you need.

The validator checks schema shape, canonical JSON output, duplicate store
identities, archive rules, URL policy, and cross-links between games and mods.

To run the local validator against your checkout:

```sh
uv sync --locked --extra test
uv run blindgaming-registry validate
uv run blindgaming-registry format --check
```

In a git checkout, `validate` compares your changes against the merge base with
`upstream/main` or `origin/main` (or `HEAD` when neither exists), like CI does, so
archive and history rules apply. Use `--base-ref <ref>` to pick another commit,
`--base <dir>` for an extracted copy, or `--no-base` to skip history checks.

For schema, validator, or large registry changes, see the
[maintainer checks](.github/MAINTAINING.md). Routine updates may change up to
`max(100, ceil(existing game and mod records * 0.10))` records. Larger changes
require a maintainer to apply the `registry-mass-change-approved` label.

The validator emits one line per result: `LEVEL path JSON-Pointer: message`.
Warnings do not fail validation. Validation errors exit with status 1;
command-line usage and filesystem errors exit with status 2.

Merged changes become available to Blind Gaming Database on its next successful
registry import.

## License

This repository uses the [MIT License](LICENSE). Third-party names, marks, and
material remain their owners' property; this repository does not grant rights it
does not hold.
