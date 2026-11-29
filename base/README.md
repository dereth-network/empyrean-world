# Base

Layer 0: **Launch**, the game as it opened on November 23, 1999 and stood until the first monthly patch,
Sudden Season. A whole known world, its rows written by `empyrean-world-db rows` from the Launch world's
pack and never edited by hand. A patch changes the world on top of it; it never changes these files.

`pack.toml` says where a row came from when it says nothing (`prov`, ac1999 at its commit);
`world-db.toml` says the rows' format and era and the time a row carries when it names none.

To write it again, from a dereth checkout at the rows writer's commit (`world.toml`, `[base]`):

```text
cargo build --release -p empyrean-import -p empyrean-world-db
empyrean-import ac1999 --revision 7d85b756dc64903c5a30c6aebd1788c4918d1e28 --allow-incomplete --out <bundle>
empyrean-world-db rows <bundle>/world.pack <empty folder> --source ac1999 --revision 7d85b756dc64903c5a30c6aebd1788c4918d1e28
```

`world.pack` must be `4588d80bbedaaafb…` (`[base] pack_sha256`); then replace everything here but
this file with the new folder. The same pack always writes the same bytes.

`empyrean-world-db check world.toml <bundle>/world.pack` folds the world and lists every record of the pack
the rows don't rebuild, field for field, ids aside: none.
