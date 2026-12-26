# Base

Layer 0: **Launch**, the game as it opened on November 23, 1999 and stood until the first monthly patch,
Sudden Season. A whole known world, its rows written by `empyrean-world-db rows` from the Launch world's
pack and never edited by hand. A patch changes the world on top of it; it never changes these files.

What Launch has otherwise is in the base's second pack, [`base-corrections/`](../base-corrections/), which
`world.toml` lists after this one. Its rows go over these, so writing these again loses none of them. The
third, [`base-names/`](../base-names/), names Launch's places by portal classes of these rows.

`pack.toml` says where a row came from when it says nothing (`prov`, ac1999 at its commit);
`world-db.toml` says the rows' format and era and the time a row carries when it names none.

To write it again, from a dereth checkout at the rows writer's commit (`world.toml`, `[base]`):

```text
cargo build --release -p empyrean-import -p empyrean-world-db
empyrean-import ac1999 --revision e1c1d67bf8f7bd705ba8306bc67d2be4c97d24c0 --allow-incomplete --out <bundle>
empyrean-world-db rows <bundle>/world.pack <empty folder> --source ac1999 --revision e1c1d67bf8f7bd705ba8306bc67d2be4c97d24c0
```

`world.pack` must be `7e8d1de8d6c96fe7…` (`[base] pack_sha256`); then replace everything here but
this file with the new folder. The same pack always writes the same bytes.

`empyrean-world-db check world.toml <bundle>/world.pack` folds the world and lists every record of the pack
the rows don't rebuild, field for field, ids aside: none but what `base-corrections/` changes and
`base-names/` adds.

When a newer commit of ac1999 is taken in:

- Drop the rows of `base-corrections/` whose `prov` names ac1999 at a commit the new base holds: the base
  has them itself then.
- Check the others against the new base. Each corrected spawn says in a comment which class and cell the
  base has under its number (`# base has class 193, cell 0x01560160`), since ac1999 may number a landblock's
  spawns anew. Where the base has something else, find the spawn it was and correct that one, or drop the row.
