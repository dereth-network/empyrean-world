# Provenance

| Source | What it gives | Terms |
|---|---|---|
| [ac1999](https://gitlab.com/adamplumb/ac1999) at `e1c1d67bf8f7bd705ba8306bc67d2be4c97d24c0` | The world base and its treasure tables (the loot until Flesh and Blood, drafted creatures' and chests' included, and its creatures' tiers until The Madness of Men), through [empyrean-world-launch](https://github.com/dereth-network/empyrean-world-launch)'s converter | GNU AGPL 3.0; see NOTICE |
| [ac1999](https://gitlab.com/adamplumb/ac1999/-/tree/e6b9c90bc5826475dd84c909e020cc46acb9125d) at `e6b9c90bc5826475dd84c909e020cc46acb9125d` | Selected winter quests, creatures, recipes, merchandise, town criers and encounters, converted through `empyrean-import ac1999` and `empyrean-world-db rows` | GNU AGPL 3.0, see NOTICE |
| [ac1999](https://gitlab.com/adamplumb/ac1999/-/tree/4dd6d8173080253db9fe031c97bd68bd8a7e417b) at `4dd6d8173080253db9fe031c97bd68bd8a7e417b` | Its later corrections of Launch that `base-corrections/` takes, converted the same way | GNU AGPL 3.0; see NOTICE |
| [ACE](https://github.com/ACEmulator/ACE)'s world schema, `Database/Base/WorldBase.sql` at `47edade3bd3f6044b676d4eb877c4965c7eda62b` | The tables and fields the rows are written in | GNU AGPL 3.0; see NOTICE |
| [ACE-World-16PY](https://github.com/ACEmulator/ACE-World-16PY) v0.8.8 | The Infiltration checkpoint, and the drafted rows of the patches before it, each dated into the patch it came in (see PROGRESS.md); its death treasure and its chests' and generators' treasure, the loot from Flesh and Blood on, and its creatures' tiers from The Madness of Men | GNU AGPL 3.0; see NOTICE |
| [ACE-World-16PY-Patches](https://github.com/ACEmulator/ACE-World-16PY-Patches) v0.9.296 (ACE-World-Database) | The May 2014 checkpoint, the game at the shutdown, and the spelling of the named places of the months before it | GNU AGPL 3.0; see NOTICE |
| Retail's data files, the player's or server owner's own copy | The land, the models and the client data | Never carried here |
| The [Asheron's Call wiki](https://wiki.dereth.network/wiki/Patches)'s patch list | The patches' names, months and dates, and the links in `NOTES.md` and `PATCHES.toml`; the names its patch pages list as new, which date the drafted rows | Linked, never copied |
| Archived and installed retail data files ([ACCPP](https://accpp.net)'s archive, and two retail installs) | The dates and iterations in `PATCHES.toml`, the capture names, iteration limits and record selections in the restore recipes | No game files are included |
| This repository's own rows | Everything authored here | See LICENSE |

`base/` was written by `empyrean-world-db rows` at dereth `8810ad2591d95706a42d727eb2ff9f0741a01a46` from the Launch world converted by
`empyrean-import ac1999` at dereth `8810ad2591d95706a42d727eb2ff9f0741a01a46`, pack SHA-256 `7e8d1de8d6c96fe75e246756b15dc46391ab94284e11e225e4d8cfb5cb58e0fb`. Every row ac1999's world became
through the conversion is as the converter's `changes.json` and `empyrean-changes.json` name it; see
empyrean-world-launch's PROVENANCE.md for what the conversion changes.

`base-corrections/` is written by people: the rows it takes from the later ac1999, each naming that commit, and this
repository's own. `base/README.md` says what to do with them when the base is written again.

No release of [empyrean-world-launch](https://github.com/dereth-network/empyrean-world-launch) holds that pack
yet. The rows writer at the commit above writes the same rows from it every time; only `base/pack.toml`'s header
is written by hand.

The checkpoints' rows are never stored here: each `checkpoint.toml` pins its release's zip by URL and SHA-256, and
the dump inside it by its dataset id, and a build converts them from that dump.

Every row taken from ac1999 or ACE-World-16PY is a modified copy: converted to this repository's rows, and for
the drafted patches dated into the patch it came in, with the changes its `prov` names.

Any row taken from another world database names its source and keeps that source's notice.

The winter packs apply selected changes to the drafts. A row can take its original values
from ac1999, follow a later ACE release for a hand-in or placement and keep the rest of
Launch. Only the fields it changes carry its provenance. The notes for
[Sudden Season](patches/1999-12-sudden-season/NOTES.md) and
[Dark Thaw](patches/2000-01-dark-thaw/NOTES.md) describe the estimates and the differences
between the event and the quest players could do afterward. The links to accounts of the
event and the build notes give the basis for those choices. The client data stays with the host.

The `-links` packs take their generators and links from the Infiltration
checkpoint. The dates follow the individual children in the earlier drafts.
Where the Mire Witch's Loincloth has two candidate generators, the draft uses
the nearby item generator alone.

The training and travel packs use selected rows from the two pinned releases.
The academy copies, earlier vendor inventories and appearances, starter items
and tower routes are reconstructions. The patch notes here describe how they
were matched. The retired Teleportation Device uses the Launch Orb and
[documented properties](https://www.drunkenfell.com/index.php?title=Teleportation_Device).
Its class is missing from the closing database. The last checkpoint explicitly
keeps it for characters carrying one.
