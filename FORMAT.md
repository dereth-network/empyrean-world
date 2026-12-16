# The patch-layer format

What `empyrean-world-db` reads: the shared pack format's lineage (dereth-pack), with Empyrean's rows for
AC1, in ACE's world tables and names.

## Layers

- **The base** (`base/`, the pack `world.toml` lists in `packs`) is a whole known world, written by a tool.
  A patch never edits it; it changes the world on top of it.
- **A patch** (`patches/<yyyy-mm>-<name>/`) is a delta on the layer before it (`after` in its `patch.toml`).
  Its folder is the month it is the game of, and its name in lowercase letters, digits and hyphens.
- **The lineage** (`lineage` in `world.toml`) lists every patch, oldest first.
- **A checkpoint** is a patch with a `checkpoint.toml`: a whole known world pinned to the release it comes
  from, converted to rows when a build needs them and never stored here. What it changes is computed: what
  its release changed since the snapshot before it (the base's, or the previous checkpoint's), field by
  field. Where the two snapshots agree, the layers below stand; where its release changed a field, the
  release's value takes it. Then every field where the world folded so far and the release disagree is
  drift, and must be acknowledged in its `drift.toml` (`keep` the folded world's value, or take the
  `snapshot`'s), or the build stops. With no patch between two checkpoints filled in, there is none.

The world at patch N is the base with each patch up to N folded in order, field by field. Each field keeps
its own provenance and the layer that set it.

**What a layer stands for, in this world:** the base is Launch, the game just before the first monthly
patch (Sudden Season, 1999-12), and each patch is the game just before the next monthly patch. A layer is the month as
it settled, its fixes and quality-of-life changes in, rather than every patch and slip along the way.

```text
world.toml                                packs = ["base"], lineage, [base] date, [ids] classes
world.lock                                the world builder's ids for its records and cells, generated
restore.toml                              the base's month: its data files, built over [land]'s pair from captures
base/pack.toml, base/world-db.toml        the base's header and source; its rows' format, era and stamp
base/<kind>/...                           its rows
patches/<yyyy-mm>-<name>/patch.toml       id, title, date, after, packs, status, <dat>_iteration
patches/<yyyy-mm>-<name>/NOTES.md         a summary of the patch, and links to its notes
patches/<yyyy-mm>-<name>/features.toml    the era systems it turns on or off: features_on, features_off
patches/<yyyy-mm>-<name>/migrations.toml  what becomes of things characters hold that it removes or renames
patches/<yyyy-mm>-<name>/restore.toml     how its month's data files are built: a base pair and captures, generated
patches/<yyyy-mm>-<name>/packs/<pack>/    its packs of rows, in the order patch.toml lists them
patches/<yyyy-mm>-<name>/checkpoint.toml  a checkpoint's pin: world line, source, revision, url, sha256, dataset_id, era
patches/<yyyy-mm>-<name>/keys.toml        a checkpoint's placements' keys, generated
patches/<yyyy-mm>-<name>/drift.toml       a checkpoint's acknowledged drift
```

A pack's rows live at its root, a folder per kind. A world builder (Lyceum) may keep its own folders
beside them, `records/` (its records of the client's files), `edits/` (its edits of the land) and `art/`
(its pictures); they hold no rows, and the server's tools pass over them. No other folder may.

A pack's name is its own across the world, since the world builder names what it makes by its pack; a
patch's pack is named for the patch (`patches/2027-01-fixes/packs/fixes/`). The ids the world builder gives
its records and cells are in `world.lock`, beside `world.toml`, and are committed with them. Two branches
that both gave ids conflict there: regenerate it, never by hand (`lyceum lock world.toml --dats <client
folder>`), which keeps every id and numbers again what both gave one id, with the rows that name it.

## Rows

A file holds `[[<kind>]]` rows. Each row sets one **item**, named from its stable key:

| Folder | One file per | Rows | Item |
|---|---|---|---|
| `weenie/` | class (`00509.toml`) | `[[weenie]]` | `weenie 509` |
| `landblock/` | landblock (`A9B4.toml`) | `[[placement]]` | `spawn 0x7A9B400A` (its guid) |
| `encounter/` | column of landblocks (`A9xx.toml`) | `[[encounter]]` | `encounter A9A0 2,0` |
| `cook_book/` | source and target (`00175-00152.toml`) | `[[cook_book]]` | `cook-book 854 175 152` (recipe, source, target: one pair can make two recipes) |
| `recipe/`, `recipe_vital/`, `spell/` | id | `[[recipe]]` ... | `recipe 5`, `recipe-vital 5`, `spell 5` |
| `quest/`, `event/`, `poi/` | name | `[[quest]]` ... | `quest <name>`, the name in lower case |
| `treasure_death/`, `grouped_treasure/`, `treasure_wielded/` | treasure type | | `death-treasure 3`, `grouped-treasure 3`, `wielded-treasure 364` |
| `treasure_gem_count.toml`, `treasure_material_*.toml` | the table | | `gem-count <gem> <tier> <count>`, `material-base <code> <tier> <material>`, `material-color <material> <color> <palette>`, `material-group <group> <tier>` (its materials in order, one list: a group may list one twice) |
| `loot_policy.toml`, `version.toml` | the table | | `loot-policy`, `version` |
| `rules.toml` | the table | `[[rules]]` | `rules`: the world's own rules over its era's (its loot rules, systems, start, ...) |

A file's name is only where the row lives; a reader takes the key from the row. Names a file name spells
alike share a file.

A weenie's row, in ACE's names:

```toml
[[weenie]]
class = 509
class_name = "lifestone"
type = "LifeStone"

[weenie.int]
ItemType = 268435456
PhysicsState = 1040

[weenie.did]
Setup = 0x020002EE

[weenie.position]
Location = { cell = 0xA9B40011, at = [0.17, -12.5, 94.0], rotation = [0.746783, 0.0, 0.0, -0.665067] }

[[weenie.emote]]
category = "Use"
probability = 1.0

[[weenie.emote.action]]
type = "Tell"
message = "Hello"
```

- Its property tables (`int`, `int64`, `bool`, `float`, `string`, `did`, `iid`, `position`, `attribute`,
  `vital`, `skill`, `body_part`, `spell_book`, `book`) merge by key: each key is a field of its own
  (`int.ItemType`). A type with no name is its number.
- Every list (`create_list`, `emote`, `generator`, `palette`, ... a recipe's `mod`s, a wielded type's
  `entry`s) is one field, replaced whole; its order is kept.
- A field at its default is left out; so is `last_modified` when it is the stamp `world-db.toml` names.
- Ids a dump numbers freely (a property row's own id, a child's parent's) are never written. Reading numbers
  them by one rule, so the same rows always build the same pack.
- Ids are written in hexadecimal (`0x020002EE`), the rest as the server holds them.

## What a patch's row can do

```toml
[[weenie]]
class = 509
int = { Value = 25 }                       # set one property; the rest stay as below
remove_fields = ["int.ItemUseable"]        # unset fields
prov = { from = "authored", by = "a-builder" }

[[remove]]
items = ["spawn 0x7A9B400A"]              # take items away
```

- **Add** an item with a new key: a weenie the base doesn't have takes one of this world's own classes,
  `[ids] classes` in `world.toml` (Dereth's are 1,000,000 to 1,999,999). A weenie taken from another
  world's rows, its row saying so (`prov = { from = "source", ... }`), keeps that world's class: retail's
  own content, put in the patch it came in.
- **Change** an item: only the fields the row names.
- **Remove** an item, or a field of one. A patch's `[[remove]]` rows are kept in one file of its pack,
  `remove.toml`, so what a patch takes away is read in one place.

A row that says nothing of where it came from came from where its pack's `pack.toml` says (`prov`), or
was written by a person when that says nothing either. The base's rows say nothing; its `pack.toml` names
the snapshot (`from = "source"`, ac1999 at its commit).

## Checking and building

```text
empyrean-import world check --world world.toml [--dumps <folder>] [--dats <folder>]...
empyrean-import world build --world world.toml [--layer <id>] --out world.pack [--sql <folder>] [--dumps <folder>] [--dats <folder>]...
```

- **`world check`** folds every layer and lists, layer by layer, what the fold finds (two packs setting a
  field differently, a removal of what nothing sets, drift at a checkpoint, a change to the value already
  below, an edit a later layer hides) and the references to nothing a layer makes: a placement, create
  list, generator, emote or wielded treasure naming a class no weenie has, a cook book naming no recipe,
  a spell no spell row has, a link to no placement, a creature's death treasure type in neither treasure
  table. It fails on any error. A reference to nothing that a snapshot brings (the base's, a
  checkpoint's) is its source's own: a warning, said once, where it comes in.
- **The loot swap.** A world's loot is the source's (a `loot-policy` and `grouped-treasure` rows) or
  ACE's (no `loot-policy`, `treasure_death` rows). The layer where it becomes ACE's does three things at
  once: it removes `loot-policy` and every `grouped-treasure <type>`, and adds `[[treasure_death]]` rows
  for the types its creatures name. Each part alone is an error, and so is a treasure type in both
  tables. A checkpoint whose source's loot is ACE's, over a world whose loot was the source's, is the
  swap: the check reports it there. A swap in an era whose rules roll the source's loot (Launch's) also
  sets the world's `rules` (`loot_rules`, `loot`), so the server rolls ACE's tables from that layer on.
- **Closure**, with `--dats`: every record a layer's world names (a weenie's setup, motion table, sound
  table, icons, palettes, textures and parts; every cell a placement, an encounter, a position, a
  generator or an emote names) is looked up in the data files that layer serves. A patch names them in
  `patch.toml` (`portal_iteration`, `cell_iteration`, `highres_iteration`), and the base in `world.toml`'s
  `[land]`. The base's month is restored over that pair (`restore.toml`): its files are built from the pair
  and the captures it names, each in a folder of its id under `--captures`, and looked up as the month's.
  `--dats` names folders of data files, each file known by its header and its iteration, so a
  folder of captures from many months serves every layer it holds files for (of two of one iteration,
  the one holding more records). A room is there when its landblock's info claims it. A cell file a
  player's client saved is partial, and serves too: what it lacks says nothing, but what it holds is
  whole, so a landblock info in it dates its rooms going. A record the layer's files lack is an error
  where the layer's own rows name it or the files below it held it; a warning where the world below
  named it and no files were checked for it there, or where only the destinations of portals nothing
  places name it; and at a snapshot, its source's own. A layer whose files aren't among those given
  says so in a line and isn't checked.
- **Rooms that change under the world**, with `--dats`: where a layer's files give a room the world
  names another shape or place than the files below did, every point the world names in it is tested
  against the room's walls now. A placed portal's destination outside its room is an error; the
  destination of a portal nothing places, a warning; and each landblock with changed rooms is reported,
  with how many points are in them and how many of those are outside their room now.
- **Written and unwritten patches.** A patch is unwritten until its `patch.toml` says
  `status = "written"`: what closure and the rooms find there is listed as warnings and doesn't stop a
  build. Once a patch is written, they are its errors. The base and the checkpoints are always written.
  A writer marks a patch written when its rows hold everything that month changed, the rows its data
  files call for among them; no patch here is written yet.
- **`world build`** folds the world up to `--layer` (the last, when left out), refuses it when the check
  finds an error in any layer up to it, and writes Empyrean's pack, the same bytes for the same rows.
  `--sql` also writes the layer's world as ACE's SQL: `world.sql`, ACE's world schema (WorldBase.sql at
  `47edade3`, an emote action's `motion` unsigned as ACE's world releases have it) with every row as ACE's
  own writers write it; and `empyrean.sql`, applied after it, what stock ACE has no table for (recipes
  with current-vital preconditions, source loot). Loaded into an empty database in that order they are
  the world, and `empyrean-import --sql <an empty file> --patches world.sql --patches empyrean.sql` builds
  the same pack from them.
- **`--dumps`** names the folder a checkpoint's pinned dump is read from; without it, the folder
  `EMPYREAN_WORLD_DUMPS` names, else the per-user cache `empyrean-import fetch` fills.

## Per patch

- `patch.toml`: its id, title, date, the layer before it, its packs, whether it is written
  (`status = "written"`, left out until it is) and its client data's iterations.
- `NOTES.md`: what the patch brought, in a line or two, and links to its patch notes and announcements on
  the wiki. The notes themselves are the original game's text and are not copied here.
- `features.toml`, when the patch turns any of the era systems on or off: `features_on` and
  `features_off`, the systems' names as the era tables spell them. `FEATURES.toml` at the root has each
  one's evidence, and the systems the base has. They sit beside `patch.toml` because its reader takes no
  other keys yet.
- `packs/`: its rows.
- `migrations.toml`, when a patch removes or renames a weenie characters may carry or a spell: what each
  becomes. Each `[[migrate]]` names its `item` (`weenie <class>` or `spell <id>`), then `to`, another of the
  same kind, or `remove = true` with an optional `refund = { pyreals = N }` for each one of a stack, and a
  `reason` the player is told. The check makes a removal of such a thing with no entry an error once the
  layer is written; the pack carries every layer's, and a character entering the world has each applied once.
- `restore.toml`, when the patch's month's data files aren't a pair the game shipped whole: how they are
  built (format 2). Each file it restores, `[portal]` or `[cell]`, names the pair's iteration it starts
  from (`base`) and its `steps`, in order, each naming a capture by its id in the community archive's list:
  - `{ whole = "<capture>", removes = true }`: the month's records are the capture's; with `removes`,
    what the capture lacks is gone;
  - `{ partial = "<capture>" }`: what one player's client was sent, laid over the month's records (a
    version the files already moved past is skipped);
  - `{ adds = "<capture>" }`: the records a later capture adds, where the month has no capture of its
    own; a landblock's outdoor objects wait for their own capture;
  - `{ up_to = <iteration>, held = ["<capture>", ...] }`: each record at its newest version no later
    than the iteration, among the pair's and the captures'.
  - `{ records = [<record id>, ...], from = "<capture>" }`: the named records as that capture holds
    them, whatever their version: a season the month's own captures don't hold (winter's Region, autumn's
    textures), from the nearest capture that does.

  A month's files are the base pair's with those records over them, which a host builds from the files
  its Library fetches; they are never in this repository or a release. The patch's data file iterations
  are then the restore's bases. The recipes from Sudden Season to Infiltration are built on the February
  2005 pair (portal 2112, cell 1593) from the captures of each month, and the months with none take the
  month before's with what the next capture adds. From Throne of Destiny on they are built on the
  end-of-retail pair (portal 2072, cell 982) by entry iteration, up to the last iteration before the next
  patch, holding the fewest captures that hold every record's version of the month; the last patch, May
  2014, is the end-of-retail pair as it is. Winter and autumn are on in the months the evidence shows retail had
  them, and where no capture of the month holds the season, a `records` step brings it. They are generated from the research behind them: regenerate
  them, never edit them by hand.

## Per checkpoint

- `checkpoint.toml`: the pin. `world` is the release's world line, as `empyrean-import fetch --world`
  names it (`16py`, `patches`); `source` the project, as its rows' provenance says (`from = "source"`);
  `revision` the release; `url` and `sha256` the release's zip; `dataset_id` the dump inside it (the first
  16 bytes of its BLAKE3), which a build checks. The dump is read from the folder a command is given
  (`--dumps <folder>`, or the `EMPYREAN_WORLD_DUMPS` variable), else from the per-user cache
  `empyrean-import fetch` fills; the pin never names a folder.
  `era`, when it names one (`launch`, `infiltration`, `eor`, `newdereth`), is the era the world is in
  from this checkpoint on: the checkpoint and every layer above it, until the next checkpoint that names
  one, fold and build in it, and its pack records it. A checkpoint that names none keeps the era of the
  layer below; the base's is its `world-db.toml`'s. Dereth's base is Launch, Infiltration names
  `infiltration` and the May 2014 patch `eor`.
- `keys.toml`: the lineage's key for each of the release's placements whose guid it doesn't keep, written
  by `empyrean-world-db checkpoints <world.toml> --keys`. A guid means different things in two projects'
  worlds, so each placement is matched to the world before it: the same guid, class and cell within 0.5 m
  is the same placement; else the nearest of the same class in the same cell within 2 m, nearest first;
  else it is new, keeping its guid when the lineage has never used it, or taking a free guid of its
  landblock, counted down from the top. Links follow their placements' keys.
- `drift.toml`: `[[drift]] item, field (or none: the whole item), take = "keep" | "snapshot", note`.

`empyrean-world-db checkpoints <world.toml>` prints, for each checkpoint, how its placements were keyed,
what it changed of the snapshot before it, kind by kind, and what the fold finds.
