# The patch-layer format

What `empyrean-world-db` reads: the shared pack format's lineage (dereth-pack), with Empyrean's rows for
AC1, in ACE's world tables and names.

## Layers

- **The base** (the packs `world.toml` lists in `packs`) is a whole known world: `base/`, written by a tool, and
  over it `base-corrections/`, people's corrections to it, and `base-names/`, the names of its places. A patch
  never edits them; it changes the world on top of them.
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
world.toml                                packs (the base's), lineage, [base] date, [ids] classes
world.lock                                the world builder's ids for its records and cells, generated
restore.toml                              the base's month: its data files, built over [land]'s pair from captures
base/pack.toml, base/world-db.toml        the base's header and source; its rows' format, era and stamp
base/<kind>/...                           its rows
base-corrections/                         the base's second pack: people's corrections to those rows
base-names/                               the base's third pack: its named places
patches/<yyyy-mm>-<name>/patch.toml       id, title, date, after, packs, status, <dat>_iteration
patches/<yyyy-mm>-<name>/NOTES.md         a summary of the patch, and links to its notes
patches/<yyyy-mm>-<name>/features.toml    the era systems it turns on or off: features_on, features_off
patches/<yyyy-mm>-<name>/migrations.toml  changes to items, spells, training and saved locations
patches/<yyyy-mm>-<name>/restore.toml     how its month's data files are built: a base pair and captures, generated
patches/<yyyy-mm>-<name>/packs/<pack>/    its packs of rows, in the order patch.toml lists them
patches/<yyyy-mm>-<name>/checkpoint.toml  a checkpoint's pin: world line, source, revision, url, sha256, dataset_id, era
patches/<yyyy-mm>-<name>/keys.toml        a checkpoint's placements' keys, generated
patches/<yyyy-mm>-<name>/drift.toml       a checkpoint's acknowledged drift
proposed/<name>/                          rows that nothing reads, laid out as the world is (CONTRIBUTING.md)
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
- A Launch loot policy merges `pools` by name and `tiers` by number. A patch that sets
  `pools.armor` supplies the entire armor list. One that sets `tiers.4` supplies the entire
  tier four profile. Other pools and tiers keep their earlier values. The revision and
  file hashes identify the original import. Later changes carry their own provenance.
- Every list (`create_list`, `emote`, `generator`, `palette`, ... a recipe's `mod`s, a wielded type's
  `entry`s) is one field, replaced whole; its order is kept.
- A field at its default is left out; so is `last_modified` when it is the stamp `world-db.toml` names.
- Ids a dump numbers freely (a property row's own id, a child's parent's) are never written. Reading numbers
  them by one rule, so the same rows always build the same pack.
- Ids are written in hexadecimal (`0x020002EE`), the rest as the server holds them.

A named place (`[[poi]]`) is a name an admin can travel to with `@telepoi`, and the portal class whose destination it
is. A month's names are spelled as May 2014's. A name comes in the month that has both the place and a portal class
that leads there (`<patch>-names`), and takes another class when a later one leads into the town and the first doesn't.

## What a patch's row can do

In a `[[rules]]` row, `one_time_drops = [5878]` makes class 5878 a trophy that can drop
once per shard. The list accepts distinct nonzero class ids. The server records the first
successful roll from a creature's create list in the shard database. The claim survives
restarts, even if nobody picks up the trophy. A missed roll leaves the trophy available.
Other sources of items such as a vendor or a chest have their own rules. A later row can
clear the list with `remove_fields = ["one_time_drops"]`. Existing items and the record of
the drop remain. See the two Frore packs for a working example.

A quest can belong to the whole server. `server = "first"` lets only the first `max_solves` players have it; a script
claims it with `UpdateQuest`, never with `StampQuest`. `server = "total"` adds everyone's solves up to one count. An event
with `remembered = "until_changed"` or `remembered = "for_good"` keeps its state over a restart. `"until_changed"` needs a
later month that changes its row or removes it. See the pack `shattered-lines-nodes` for both.

A `[[rules]]` row can set the world's defaults for the server's settings in `[rules.properties]`: a
switch, a whole number, a decimal number or text. Write a decimal setting with its point, `0.0` and not
`0`: the server ignores a value of the wrong kind and logs a warning. A value the operator has set wins.

It can also say which classes a rare of each tier, 1 to 6, is picked from:

```toml
[[rules]]
[rules.properties]
rares_real_time = false
[rules.rares]
3 = [30250, 30251, 30252, 30258, 52034]
```

A tier the world leaves out rolls the server's own list, and an empty list drops nothing. Each tier is a
field of its own, so a later patch replaces the tiers it names and can hand one back to the server with
`remove_fields = ["rares.3"]`. A class is in one tier only. Rares also need the system
`pre_order_items_and_rares`, which is on from Throne of Destiny.

A world can change the supplies new characters receive. For example, this row
gives everyone 500 pyreals and gives an Aluvian a Letter From Home as well.

```toml
[[rules]]
starter_items = [
    { skill = "Jump", class = 273, count = 500 },
    { skill = "Jump", heritage = "Aluvian", class = 30988 },
]
prov = { from = "authored", by = "a-builder" }
```

Use a skill name, an optional heritage name, an item class and a positive count
(default 1). For each trained or specialized skill, the rows that match the
character replace that skill's usual items. The common supplies use `Jump`,
which Launch grants even without checking its training. A skill with no matching
rows keeps its usual items. Spells and account-specific supplies keep their own
rules. Existing characters keep their possessions.

Each new `starter_items` list replaces the entire previous list. Use
`remove_fields = ["starter_items"]` to return to the profile's grants, as in
Master of Arms. See the Throne of Destiny pack for a complete example.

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
  `remove.toml`, so what a patch takes away is read in one place. Taking away what an earlier layer took
  away already changes nothing; the check reports it and doesn't fail.

Two packs of one patch may say different things of one item. An `[[override]]` in its `patch.toml` says
which of them stands, for the items it names or, with none, for all:

```toml
[[override]]
pack = "sudden-season-edits"              # this pack's word stands
over = "sudden-season-dated"              # over this one's
```

It settles a field both set, and an item one sets and the other takes away: with `pack` setting the item
and `over` removing it, the item stays. Without an override the first is an error, and the item of the
second is gone, since a layer's removals come last.

**People's changes to a month** go in a pack of their own, the last of the patch's `packs`, named for the
patch without its date: `sudden-season-edits`. Its patch has an `[[override]]` for it, naming no items,
over each pack it disagrees with. The packs a tool writes are then left as that tool makes them,
so making them again loses nobody's work, and one file history shows what people changed. Such a pack
gives way to a checkpoint's snapshot, unless the change is meant to last past it (see *Per checkpoint*).

A row that says nothing of where it came from came from where its pack's `pack.toml` says (`prov`), or
was written by a person when that says nothing either. The rows of `base/` say nothing; its `pack.toml` names
the snapshot (`from = "source"`, ac1999 at its commit).

## Checking and building

```text
empyrean-import world check --world world.toml [--dumps <folder>] [--dats <folder>]...
empyrean-import world build --world world.toml [--layer <id>] --out world.pack [--sql <folder>] [--dumps <folder>] [--dats <folder>]...
```

- **`world check`** folds every layer and lists, layer by layer, what the fold finds (two packs setting a
  field differently, a removal of what nothing sets, a removal of what an earlier layer took away already,
  drift at a checkpoint, a change to the value already below, an edit a later layer hides) and the
  references to nothing a layer makes: a placement, create list, generator, emote or wielded treasure
  naming a class no weenie has, a cook book naming no recipe, a spell no spell row has, a link to no
  placement, a creature's death treasure type in neither treasure table. It fails on any error. A reference to nothing that a snapshot brings (the base's, a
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
  A patch is marked written when its rows hold what the dated sources give of that month, the rows its
  data files call for among them, and the month can be played. What the sources leave out is added by
  hand later. Every patch here is written.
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
- `migrations.toml` changes a returning character at login. The pack carries every
  earlier layer's entries too. Each `[[migrate]]` gives the player a `reason` for
  the change. The shard applies each entry to a character once, in lineage order, and
  remembers it by its layer and `item`. So entries can be reordered or removed, and one
  added later to a layer a character has already had still reaches it, on everything it
  holds by then. Changing an entry's `to` or `refund` doesn't: the next layer needs an
  entry of its own. A later room move is the exception. It applies only to a place whose
  room is gone from the world, because any other was saved in the new rooms.
  - For an `item` of `weenie <class>` or `spell <id>`, name a replacement of the
    same kind with `to`, or set `remove = true` with an optional
    `refund = { pyreals = N }` per copy. Once a layer is written the check
    requires an entry for every removed spell and every removed class a
    character could carry.
  - For an `item` of `quest <name>` or `event <name>`, `forget = true` ends what the server remembers of it. A month
    that still has a remembered event remembers it anew, so remove the event as well.
  - For training, each pair below is optional and can appear once in a lineage,
    in the layer making the indicated change in `features.toml`. Characters
    created with the new rules skip the conversion. The server accounts for
    credits and experience, so these entries accept only `item`, `to` and `reason`.

    | `item` | `to` | Feature change |
    |---|---|---|
    | `skills appraisal` | `skills tinkering` | Turn on `tinkering` |
    | `skills specialization-xp` | `skills specialization-ranks` | Turn off `creation_skill_bonus_as_experience` |
    | `skills without-salvaging` | `skills salvaging` | Turn on `salvaging` |
    | `skills individual` | `skills consolidated` | Turn on `consolidated_weapon_skills` |

  - For a saved location, name one room or an inclusive range of rooms in one
    landblock. Each cell is eight hexadecimal digits. The low four digits
    must be in `0100` through `FFFD`. Give an equal number of destination
    rooms. A move keeps the player's offset and facing. An optional `shift`
    adds an offset in whole meters, in X, Y, Z order. For example,

    ```toml
    [[migrate]]
    item = "rooms 00070110-00070114"
    to = "rooms 00070110-00070114 shift 0 -20 0"
    reason = "The Night Club has a new dance floor."
    ```

    If the rooms disappeared, a single landing such as
    `to = "rooms 000701FC at 110 -30 12"` replaces the coordinates for
    the whole source range. Each coordinate must fit in a signed 16-bit
    integer. Moves keep the player's facing even at a landing.

    Save points, recalls and the logout position move independently.
    A position moves at most once per patch. Two dungeons can trade places.
    Source ranges must be disjoint in the same patch. A room move needs a
    destination and accepts no refund. Include the month's data files when
    checking the world to check the destination rooms too.

- `restore.toml`, when the patch's month's data files aren't a pair the game shipped whole: how they are
  built (format 2). Each file it restores, `[portal]`, `[cell]` or `[local]` (the language file, which holds
  the interface's layouts), names the iteration of the pair's it starts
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
    them, including a season or a changed dungeon missing from the month's own captures.
  - `{ base_records = [<record id>, ...] }`: the named records as the base pair has them, however late,
    for what a later patch sent again and no capture holds as it was.
  - A cell step `{ landblocks = [0x7200, 0x7300], from = "<capture>" }`
    takes each named block's terrain, header and rooms together. Use distinct
    16-bit block numbers and a capture of the same file era. Missing rooms
    fail the build. The step removes any surplus rooms in these blocks.
  - A cell step `{ swaps = [[0x01002866, 0x01001777]], blocks = [0x905C] }` has the named blocks show
    the second model, room surface or room shape of each pair where the month so far has the first:
    a state no capture of those blocks holds, but one of another block shows. Every block must have
    something a pair names, and every pair something in the blocks.
  - A modern portal step `{ add_spells = [5175], from = "<capture>" }` adds just the
    named spells to the current spell table. List each missing id once. Each spell must
    exist in the source and any icon it uses must already be available. Existing spells
    and spell sets keep their current values.
  - A portal step `{ take_spells = [47, 2644], from = "<capture>" }` takes the named spells as the
    capture has them, whether the month lacks them or has them differently. The rest of the month's
    spell table stays as it is, its spell sets with it.
  - A modern portal step `{ take_sets = [84, 85], from = "<capture>" }` takes the named spell sets
    the same way. The month must have every spell in them, so it follows the step that takes those.
  - A classic portal step `{ terrain_palettes = [0, 1, 3, 9, 21], from = "<capture>" }`
    copies just those terrain colors from the capture's Region. The month's own sky, scenes
    and other terrain stay in place. Supply any missing palettes in an earlier step.
  - A classic portal step `{ terrain_textures = [0, 1, 3, 9, 21], from = "<capture>" }` does the
    same in the file's second Region, `0x130F0000`, which the game draws with 3D hardware: it
    copies just those terrain types' textures. A season needs both steps. Supply any missing
    textures in an earlier step.
  - A classic portal step `{ swaps = [[0x120000D5, 0x120001F5], [0x0500145D, 0x05001464]] }` has the
    file's Regions name the second scenery, terrain texture or terrain palette of each pair wherever
    the month so far names the first: a season no capture holds. The month must have the second, and
    a Region must name the first.
  - A `[local]` step `{ layout = <layout id>, picture = <picture id>, becomes = <picture id> }` has a
    layout show another picture, such as the month's own login picture. The layout must name the first
    picture once, and the month's portal must have the second.
  - A portal step `{ image = <picture id>, url = "https://...", sha256 = "...", or = <picture id> }`
    makes a picture no capture has from a JPEG at that address. `cut = [<left>, <top>, <width>,
    <height>]` takes that part of it. A host fetches the file once and checks its SHA-256. Without it,
    the month shows the picture `or`, which the month must have. The file is never in this repository.

  A month's files are the base pair's with those records over them, which a host builds from the files
  its Library fetches; they are never in this repository or a release. The patch's data file iterations
  are then the restore's bases. The recipes from Sudden Season to Infiltration are built on the February
  2005 pair (portal 2112, cell 1593) from the captures of each month, and the months with none take the
  month before's with what the next capture adds. From Throne of Destiny on they are built on the
  end-of-retail pair (portal 2072, cell 982) by entry iteration, up to the last iteration before the next
  patch. Capture order matters when two copies of the same iteration differ. The last patch,
  May 2014, uses the end-of-retail pair as it is. Extra steps supply any missing season.
  Regenerate the recipes from their sources, never edit them by hand.

  On an existing shard, pass the last served overlay to `empyrean-import restore` with
  `--previous` and write the result to a new directory. Keep the same world key and base pair.
  Clients then receive new revisions for changed records, including a return to the base
  version. A change of base pair starts a separate overlay history.
  When the next layer uses both base files unchanged, as May 2014 does, use
  `empyrean-import world build --stage` with `--previous`. The layer names both iterations
  in `patch.toml`. Its new overlay restores the original records and removes additions from
  earlier months, even though the layer has no `restore.toml`.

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
- `drift.toml`: `[[drift]]` rows, each with `take = "keep" | "snapshot"`, an optional `note`, and what it is
  about, one of
  - `item`, with a `field` or, for the whole item, none;
  - `pack`, the name of a pack of an earlier layer: every drift that pack's rows made;
  - `layer`, the id of an earlier layer: every drift its rows made.

  Where several fit one drift, the item's own field comes first, then the item, the pack and the layer. A
  pack or a layer made a drift when its row set the field, unset it or took the item away, or set a field
  of an item the snapshot doesn't have. So a pack of people's changes gives way to the snapshot with one
  row, and a change that is to last past the checkpoint has a `keep` of its own beside it:

  ```toml
  [[drift]]
  pack = "sudden-season-edits"
  take = "snapshot"

  [[drift]]
  item = "weenie 509"
  field = "int.Value"
  take = "keep"
  note = "the price was never changed back"
  ```

  A `keep` holds only where the snapshot's own value is the one of the checkpoint before. A field the two
  snapshots give different values is a change of the checkpoint, not drift, and so is every field of an item
  that only the later one has: it is set whatever `drift.toml` says, and no check mentions it. To keep
  another value there, set it in a row of the checkpoint's own layer.

`empyrean-world-db checkpoints <world.toml>` prints, for each checkpoint, how its placements were keyed,
what it changed of the snapshot before it, kind by kind, and what the fold finds.
