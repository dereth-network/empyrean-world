# Empyrean world: Dereth

Retail's own lineage of Dereth, for [Empyrean](https://github.com/dereth-network/dereth) to serve and
[Dereth](https://github.com/dereth-network/dereth) to play: the world of Asheron's Call as it stood
at launch, and then patch by patch.

**Status: v0 in progress.** The base is written, and `empyrean-import world` checks and builds every
layer; the format may still change until v0.

## What it is

- **The base is the game just before the first monthly patch, Sudden Season.** It is the Launch world,
  [empyrean-world-launch](https://github.com/dereth-network/empyrean-world-launch), converted from
  [ac1999](https://gitlab.com/adamplumb/ac1999), whose target is the game of November 23, 1999.
- **Each later patch is the game just before the next monthly patch.** Sudden Season's layer is the game
  just before Dark Thaw, and so on. A layer takes in what that month brought, its quality-of-life changes
  and its hotfixes, without recreating every patch and slip of the original game.
- **The land** is retail's own files of the time (`world.toml`, `[land]`), which this repository never
  carries.
- **The calendar** is AC1's, as retail ran it.
- **The rules** are AC1's, as Empyrean serves them for the era.

## How it's laid out

| Path | What |
|---|---|
| `world.toml` | The era, its calendar, the land's files and hashes, the base's pins, the world's own ids, and the lineage: the patches, in order |
| `base/` | Layer 0, written by a tool and never edited by hand: the base's rows, one file per key |
| `patches/<yyyy-mm>-<name>/` | One patch, from 1999-12, Sudden Season, to 2014-05, the May Patch: its `patch.toml`, its `NOTES.md` (a summary and links to its patch notes) and its packs of rows |
| `PATCHES.toml` | Every layer in order, for tools: its dates, status, links to the wiki's patch notes, and its data files' known iterations |
| `FEATURES.toml` | The era systems (trade, housing, tinkering, Aetheria, ...): the patch each arrived or left in, and the evidence |
| `PROGRESS.md` | What is filled, what is planned, and what is still open |
| `FORMAT.md` | The patch-layer format and the rows |
| `PROVENANCE.md` | Where every source comes from and under what terms |

The world at a patch is the base plus every patch up to it, folded in order, field by field. A later patch
only says what it changes.

`empyrean-import world check --world world.toml [--dats <folder>]` checks every layer: what each one's
fold finds, the references to nothing it makes, its loot and, given the data files, the records it names
that they lack. `empyrean-import world build --world world.toml [--layer <id>] --out
world.pack [--sql <folder>]` builds the world at a layer into Empyrean's pack and, with `--sql`, ACE's
world SQL. FORMAT.md says what each does.

## Releases

Every push to `main` that changes a layer's world gets a release, `v<major>.<minor>.<patch>`. A maintainer
checks the world, builds the release with the builder `release.toml` pins (`empyrean-import world release`),
and makes its tag, its message naming the SHA-256 of the release's `manifest.json`, on the forge this
repository is kept on. `.github/workflows/release.yml` builds the same release from the tag and publishes it
only when its `manifest.json` is that one. A release carries the pack and the world SQL of each written layer
(the base, the checkpoints, and any patch whose `patch.toml` says `status = "written"`) whose world no earlier
release holds; `manifest.json`, which names every layer with its digest (what it is made of, the same whatever
builds it), its version (the release it last changed in), its world's dataset id and era, and the release and
asset holding its pack; and `SHA256SUMS`. One manifest, the newest, says where each layer's world is. Old
releases are never deleted, since later manifests name their packs.

The version moves by one rule from the release before: the world's `format_version` grew, the major number; a
layer added, taken away, moved, or newly written or unwritten, the minor; any other change to a value in a
layer's files (a comment alone changes nothing), or to the land's recipe, the patch. A release whose version
isn't the rule's, or whose changed pack kept its version, is refused. Dereth's
`docs/formats/51-world-release.md` is the manifest's format.

`CHANGES.md` says what each release brings, in a line or two a player reads. A change goes under `## Unreleased`;
the release dates that section as its own, `## <version> (<date>)`, in a commit on `main` before its tag
(`.github/workflows/release-check.py roll`). The release's notes carry that section, then name the layers it
re-packs and the others whose own files changed, and count those that moved only because a layer below them did.
