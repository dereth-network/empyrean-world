# Provenance

| Source | What it gives | Terms |
|---|---|---|
| [ac1999](https://gitlab.com/adamplumb/ac1999) at `7d85b756dc64903c5a30c6aebd1788c4918d1e28` | The world base and its treasure tables (the loot until Flesh and Blood, drafted creatures' and chests' included, and its creatures' tiers until The Madness of Men), through [empyrean-world-launch](https://github.com/dereth-network/empyrean-world-launch)'s converter | GNU AGPL 3.0; see NOTICE |
| [ACE](https://github.com/ACEmulator/ACE)'s world schema, `Database/Base/WorldBase.sql` at `47edade3bd3f6044b676d4eb877c4965c7eda62b` | The tables and fields the rows are written in | GNU AGPL 3.0; see NOTICE |
| [ACE-World-16PY](https://github.com/ACEmulator/ACE-World-16PY) v0.8.8 | The Infiltration checkpoint, and the drafted rows of the patches before it, each dated into the patch it came in (see PROGRESS.md); its death treasure and its chests' and generators' treasure, the loot from Flesh and Blood on, and its creatures' tiers from The Madness of Men | GNU AGPL 3.0; see NOTICE |
| [ACE-World-16PY-Patches](https://github.com/ACEmulator/ACE-World-16PY-Patches) v0.9.296 (ACE-World-Database) | The May 2014 checkpoint, the game at the shutdown | GNU AGPL 3.0; see NOTICE |
| Retail's data files, the player's or server owner's own copy | The land, the models and the client data | Never carried here |
| The [Asheron's Call wiki](https://wiki.dereth.network/wiki/Patches)'s patch list | The patches' names, months and dates, and the links in `NOTES.md` and `PATCHES.toml`; the names its patch pages list as new, which date the drafted rows | Linked, never copied |
| Archived and installed retail data files ([ACCPP](https://accpp.net)'s archive, and two retail installs) | The iterations, capture dates and folder names in `PATCHES.toml`, read from each file's header | Only those numbers and names are kept here |
| This repository's own rows | Everything authored here | See LICENSE |

`base/` was written by `empyrean-world-db rows` at dereth `d201a9a256f86fac0c8e69276813c5c42b00ad2c` from the Launch world converted by
`empyrean-import ac1999` at dereth `d201a9a256f86fac0c8e69276813c5c42b00ad2c`, pack SHA-256 `4588d80bbedaaafbdc6419be1346d64a6de2a15d469cd52aab5d964d24008887`. Every row ac1999's world became
through the conversion is as the converter's `changes.json` and `empyrean-changes.json` name it; see
empyrean-world-launch's PROVENANCE.md for what the conversion changes.

That pack is, byte for byte, the `world.pack` of
[empyrean-world-launch](https://github.com/dereth-network/empyrean-world-launch)'s release v0.5.0. The rows writer
at the commit above writes the same rows from it; only `base/pack.toml`'s header is written by hand.

The checkpoints' rows are never stored here: each `checkpoint.toml` pins its release's zip by URL and SHA-256, and
the dump inside it by its dataset id, and a build converts them from that dump.

Every row taken from ac1999 or ACE-World-16PY is a modified copy: converted to this repository's rows, and for
the drafted patches dated into the patch it came in, with the changes its `prov` names.

Any row taken from another world database names its source and keeps that source's notice.
