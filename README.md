# Empyrean world: Dereth

The world of Asheron's Call as retail ran it, from launch to the end, for
[Empyrean](https://github.com/dereth-network/dereth) to serve and [Dereth](https://github.com/dereth-network/dereth)
to play.

It starts at **Launch**, the game of November 23, 1999, and adds every monthly patch after it, up to the May 2014
patch. Three of its layers are whole worlds a server hosts today:

- **Launch**, the base: the game just before the first monthly patch, Sudden Season.
- **Infiltration**, February 2005.
- **The end of retail**, the May 2014 patch: the game as it stood at the shutdown.

The patches in between are being filled in (PROGRESS.md says how far). Each is the game just before the next
monthly patch: what that month brought, fixes included, rather than every patch and slip along the way. The
land is retail's own data files of the time, which this repository never carries. The calendar is AC1's, as
retail ran it, and the rules are each era's, as Empyrean serves them.

## Playing and hosting it

**With the Dereth Network launcher.** Make a world on the Empyrean page and choose its era (Launch, Infiltration
or End of Retail) in its Settings; **Get world database** downloads that era's world from this repository's
releases. From then on the world follows the releases:

- It takes its layer from the newest release. A world that updates by itself (the default) counts down for its
  players and restarts into it; otherwise the update waits for you to take it. **Undo** puts the world back.
- A release whose world needs a newer Empyrean (its pack's `min_empyrean`) waits until the world's Empyrean
  updates.
- A world that plays your own edits, or a world database of its own, is never overwritten.
- A world on another world database (ACE's, or the Launch world published before this one) is offered a
  one-time move instead. The move first checks that saved houses keep their places, and can be undone.

**By hand.** `empyrean-import` downloads an era's world and writes `world.pack`:

```text
empyrean-import fetch --era launch --pack
empyrean-import fetch --era infiltration --pack
empyrean-import fetch --era eor --pack
```

Put `world.pack` beside `empyrean.toml`, and set `[era] profile` there to the same era (`eor` is the default).
Each pack names the oldest Empyrean that serves it (`min_empyrean` in the release's `manifest.json`):
update Empyrean first when yours is older. Empyrean's
[SETUP.md](https://github.com/dereth-network/dereth/blob/main/empyrean/SETUP.md) covers the rest of running a
server.

## What you need

Your own Asheron's Call data files for the era. None of them are in this repository or its releases.

| Era | Data files |
|---|---|
| Launch | The February 2005 `portal.dat` and `cell.dat` (`world.toml` `[land]` names them by iteration and SHA-256), with the 1999 month restored over them from the archive's captures (`restore.toml`) |
| Infiltration | A classic `portal.dat` and `cell.dat` from before Throne of Destiny |
| End of retail | acclient 00.00.11.6096's `client_portal.dat`, `client_cell_1.dat`, `client_local_English.dat` and `client_highres.dat` |

## How it's laid out

| Path | What |
|---|---|
| `world.toml` | The world: its era, calendar, land, the base's pins, its own class ids, and the lineage (every patch, in order) |
| `base/` | Layer 0, Launch: ac1999's world converted to rows by a tool, never edited by hand (`base/README.md` says how to write it again) |
| `base-corrections/` | What Launch has otherwise: corrections by people, folded over `base/` |
| `base-names/` | Launch's named places, for `@telepoi` |
| `patches/<yyyy-mm>-<name>/` | One patch, from 1999-12, Sudden Season, to 2014-05, the May Patch: its `patch.toml`, `NOTES.md` (a summary and links to its patch notes), `features.toml` when it turns era systems on or off, and its packs of rows |
| `patches/2005-02-infiltration/`, `patches/2014-05-may-patch/` | The checkpoints: each pins an ACE world database release in `checkpoint.toml` (ACE-World-16PY and ACE-World-16PY-Patches) and keys its placements in `keys.toml` |
| `PATCHES.toml` | Every layer in order, for tools: dates, status, links to the wiki's patch notes, and what is known of each one's data files |
| `FEATURES.toml` | The era systems (trade, housing, tinkering, Aetheria, ...): the patch each arrived or left in, and the evidence |
| `PROGRESS.md` | What is filled in, what is planned and what is still open |
| `FORMAT.md` | The layer format, its rows, and what the checks find |
| `EVENTS.md` | The live events an operator can start, by month |
| `CHANGES.md` | What each release brings |
| `release.toml` | The builder every release is made with |
| `.github/workflows/` | The release and pull-request workflows, and their checks |
| `proposed/` | Rows with a case but not enough of a source, which nothing reads until they are adopted |
| `CONTRIBUTING.md` | How to propose a change, and how it lands |
| `PROVENANCE.md`, `NOTICE`, `LICENSE` | Sources, notices and license |

The world at a patch is the base plus every patch up to it, folded in order, field by field. A patch only says
what it changes. A checkpoint's rows are never stored here: a build converts them from the pinned release.

## Hosting any month

From a clone of this repository, one command makes a month ready to host: its world, its data files and its rules.

```text
empyrean-import world host 2003-06 --out ~/dereth-2003-06
```

`empyrean-import world host --list` shows every month. Running it again for a later month in the same folder keeps the
characters. Empyrean's [MONTHS.md](https://github.com/dereth-network/dereth/blob/main/empyrean/MONTHS.md) covers what
it needs, what it makes and how to join.

The months between the three worlds above hold what retail's files, the recordings, ACE's worlds and the patch pages give.
Some of what each patch changed is still missing or estimated, and is filled in by hand from here on. Each patch's
`NOTES.md` says what.

Retail's live events, such as the Soul Crystals of September 2000, are in their months and off. [EVENTS.md](EVENTS.md) says how to
start them.

## Changing the world and releases

For maintainers. Check the world before anything goes to `main`:

```text
empyrean-import world check --world world.toml [--dumps <folder>] [--dats <folder>]...
empyrean-import world build --world world.toml [--layer <id>] --out world.pack [--sql <folder>]
```

The checkpoints read the dumps they pin: `empyrean-import fetch --world <world> --version <revision>`, with the
values from each `checkpoint.toml`, puts them in the per-user cache. Folders of retail data files (`--dats`) turn
on the checks that every record a layer names is in its files. FORMAT.md says what each command finds.

- **What makes a release.** A change on `main` to a layer's world gets one, `v<major>.<minor>.<patch>`. Comments,
  notes and this README change no layer, so they make none.
- **The version rule**, from the release before:
  - major: the world's `format_version` grew (before 1.0, minor);
  - minor: a layer added, taken away, renamed or moved, or newly written or unwritten;
  - patch: any other change to a value a layer serves, or to the table rows its pack carries.

  A layer keeps its version until its digest or its pack changes. A release whose version isn't the rule's, or
  whose changed layer kept its version, is refused.
- **What a release holds.** The pack and world SQL of the base and of each checkpoint whose world no earlier
  release holds; `manifest.json`, naming every layer with its digest, version, dataset id, era and where its pack
  is; and `SHA256SUMS`. The other months have no pack: whoever hosts one builds it from these rows
  (`empyrean-import world host <month>`). The newest manifest says where every packed world is, so old releases are
  never deleted. Dereth's
  [docs/formats/51-world-release.md](https://github.com/dereth-network/dereth/blob/main/docs/formats/51-world-release.md)
  is the manifest's format.
- **Making one.** Add a line a player reads to `CHANGES.md` under `## Unreleased`. To release, date that section
  in a commit on `main` (`.github/workflows/release-check.py roll <version>`), build the release with the builder
  `release.toml` pins (`empyrean-import world release`; `world plan` says what the next version would be), and
  make an annotated tag whose message holds `manifest.json sha256 <hex>`, on the forge this repository is kept
  on.
- **Publishing.** The mirror carries the tag here, and `.github/workflows/release.yml` builds the release again
  from it. It publishes only when the manifest matches the tag's and the builder, its `Cargo.lock` and the
  compiler are the ones `release.toml` pins. The release's notes carry its `CHANGES.md` section and name the
  layers that changed. Run by hand on `main`, the workflow is a dry run.
- **The builder** moves only when the rows need a newer `empyrean-import`.

## Provenance and license

The base comes from [ac1999](https://gitlab.com/adamplumb/ac1999), the checkpoints from ACE's world databases,
and the rows are written in ACE's world schema. PROVENANCE.md says where every source comes from and under what
terms, and NOTICE carries their notices. The world database is licensed under the GNU Affero General Public
License version 3 (LICENSE). Asheron's Call and its data files belong to their owners and are not part of this
repository.
