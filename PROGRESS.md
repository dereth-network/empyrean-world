# Progress

As of 2026-11-26.

## The lineage

- **The base** is Launch, the game of November 23, 1999, written as rows.
- **166 patches** follow it, from `1999-12-sudden-season` to `2014-05-may-patch`, one folder each under
  `patches/`. Every one has its `patch.toml` and a `NOTES.md` (a short summary and links to the wiki).
  `PATCHES.toml` lists them all with their links and what is known of their data files.
- **All 63 patches before Infiltration have drafted rows** (below, "Drafted from ids"), all
  unwritten. The rest have no packs yet.
- **Two are checkpoints**, each pinned in its `checkpoint.toml`, its placements keyed in `keys.toml`:
  - `2005-02-infiltration`, to ACE-World-16PY v0.8.8;
  - `2014-05-may-patch`, the last monthly patch, to ACE-World-16PY-Patches v0.9.296. It is the game at the
    shutdown on 2017-01-31: the May 2014 content plus the hotfixes of 2015-05-14 and 2015-06-12, each
    with a new client and a small data update. No content patch shipped after May 2014.

  The drafted rows below Infiltration are its release's own rows, so its world is still its release's
  exactly, with no drift to acknowledge; the patches between the two checkpoints are empty. The changes
  below are what each release changed of the snapshot before it.

The names, months and dates are the wiki's
[patch list](https://wiki.dereth.network/wiki/Patches). Where it disagrees with itself:

| Patch | The list says | Used | Why |
|---|---|---|---|
| Thorns of the Hopeslayer | 2004-04-04 | 2000-04-04 | a typo for 2000 |
| Disturbance in the Desert | 2013-03-13 | 2013-03-12 | the patch page's own patch date |
| Shattered Masks | 2013-10-13 | 2013-10-08 | the patch page's own date (which writes the year 2103) |
| Spring 2014 | March 2014, 2014-04-04 | 2014-03-04 | the patch page's own date; 2014-04-04 would fall after the March Patch of 2014-03-26 |
| Throne of Destiny | 2005-07-06 (preview), 2005-07-17 (release) | 2005-07-17 | the release |

- **October 2001 has two:** The Widening Gyre (2001-10-09) and the Dark Majesty expansion (2001-10-23).
  Both are layers.
- **Months without a patch:** 2005-03 to 2005-06, 2007-12, 2008-11, 2009-11, 2014-02 and 2014-04. The
  layer before each runs on through them.
- **Patches the list leaves out** are folded into the layer of their month: the March Patch of 2014-03-26
  into Spring 2014, and the hotfixes of 2015-05-14 and 2015-06-12 into the May Patch. The wiki's page for
  the first gives its year as 2014; its downtime notice, the 2015 news and its client build (00.00.11.6067,
  2015-05-14) date it 2015.
- **May Patch has no announcements page** on the wiki; its release notes are on its patch page.
- The wiki's dates are when a patch went live, mostly from its announcements. Before 2012 the patch pages
  give no date of their own.

## What the checkpoints change

From `empyrean-world-db checkpoints world.toml`: what each release changed of the snapshot before it, by
item (a changed item has a field other than `last_modified` set otherwise).

| Item | Launch | Infiltration | added | removed | changed | May 2014 | added | removed | changed |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| weenie | 5,773 | 29,570 | 24,136 | 339 | 3,857 | 43,916 | 14,346 | 0 | 6,420 |
| spawn | 19,380 | 323,134 | 309,803 | 6,049 | 351 | 365,196 | 45,120 | 3,058 | 754 |
| encounter | 180,760 | 161,118 | 18,039 | 37,681 | 143,079 | 165,465 | 4,752 | 405 | 1,102 |
| spell | 1,635 | 3,743 | 2,108 | 0 | 296 | 6,266 | 2,523 | 0 | 841 |
| recipe | 266 | 5,059 | 4,793 | 0 | 0 | 7,272 | 2,280 | 67 | 414 |
| cook-book | 265 | 23,639 | 23,374 | 0 | 0 | 44,755 | 26,342 | 5,226 | 0 |
| quest | 2,269 | 1,645 | 10 | 634 | 1,635 | 4,237 | 2,592 | 0 | 1,063 |
| event | 229 | 229 | 0 | 0 | 229 | 700 | 471 | 0 | 20 |
| house-portal | 0 | 861 | 861 | 0 | 0 | 861 | 0 | 0 | 0 |
| poi | 0 | 0 | | | | 62 | 62 | 0 | 0 |
| wielded-treasure | 70 | 272 | 202 | 0 | 23 | 300 | 28 | 0 | 6 |
| grouped-treasure | 310 | 0 | 0 | 310 | 0 | 0 | | | |
| death-treasure | 0 | 220 | 220 | 0 | 0 | 275 | 55 | 0 | 3 |
| loot-policy | 1 | 0 | 0 | 1 | 0 | 0 | | | |
| gem-count, material-base, -color, -group | 0 | 0 | | | | 486, 768, 2,187, 42 | all | 0 | 0 |
| recipe-vital | 4 | 0 | 0 | 4 | 0 | 0 | | | |

- **The treasure swap**, between the two snapshots: Launch's own loot (its policy and 310 grouped treasure
  types) goes, and ACE's 220 death treasure types come. The world makes it earlier, at Flesh and Blood
  (below). Infiltration has no gem or material tables; the May 2014 release brings them.
- **Launch's encounters** all name its own generator classes, so all 143,079 cells both worlds have change
  class at Infiltration; 339 weenies only Launch has (those generators, its loot test chests, and tutorial portals and people)
  go with them.
- **Names:** 1,625 quests and all 229 events change only the case of their names (Launch's are lower case).
- **Placements' keys:** at Infiltration 6,508 keep their guid and spot, 6,823 match a placement of Launch's
  near the same spot, 305,388 are new with their own guids and 4,415 new ones are renumbered; at May 2014
  318,867, 1,209, 42,888 and 2,232.

## Drafted from ids

The patches from Sudden Season (1999-12) to Assault (2005-01) are drafted from ACE-World-16PY, the
Infiltration checkpoint's release, by dating its content with its own ids and its patch notes. Every
drafted patch has a pack, `packs/<name>-dated/`, most before Flesh and Blood a second,
`packs/<name>-launch-loot/`, Flesh and Blood also `packs/flesh-and-blood-ace-loot/` and The Madness of
Men `packs/the-madness-of-men-loot-tiers/`, and each stays `status = "unwritten"` until someone reviews it. Every row says where it came from and how it was dated
(`prov = { from = "source", source = "ACE-World-16PY", revision = "v0.8.8", note = "..." }`); the
removals and the loot say why.

**The method.** Retail numbered its weenie classes in the order it made them, and the placements of a
landblock it grew by hand in the order it added them. Each class has a window, the patches it can have
come in, from its neighbors whose patch the patch notes name and from when its art first appears in the
data files of the time:

- **Named in the notes:** a class a patch's notes list as new, or its wiki page names under a "New ..."
  heading, goes in that patch, whatever its window says; the notes outrank the id order. Its one
  placement, if it has only one, goes with it.
- **Weenies:** any other class 16PY has and the base lacks goes in its window: one patch, or the earlier
  of two. From Lost in the New Horizon to The Gathering Storm, Dark Majesty's classes were numbered months
  ahead, so the classes after their band take their windows from the named classes around them.
  Its lists (create list, generator table, emotes) keep only what names a class the world has by then,
  and are set again as the rest come; the checkpoint brings anything still missing. The spells and
  wielded treasure it names come with it.
- **Loot:** until The First Strike the world's loot is Launch's own. A drafted creature gets one of the
  base's grouped treasure types (its patch's `launch-loot` pack): the tier the base's creatures nearest its
  level have, from the base creature of its own family at that tier nearest its level, else of any family.
  From Flesh and Blood (2002-01), where retail's treasure overhaul began with cantrips and jewelry of two
  and three spells, the loot is ACE's. That patch's `ace-loot` pack removes Launch's loot policy and its
  310 grouped treasure types, gives every weenie then in the world 16PY's death treasure type (857 rows;
  2 more lose theirs: 16PY gives one none, and the other a type none of its tables has), adds the 130 types they name, and sets the world's rules
  (`rules.toml`) to ACE's generator under the Infiltration-era rules: no rares, no Aetheria, no cantrips
  on jewelry or clothing, and an item whose weenie the world lacks is rolled again. A weenie drafted from then on keeps
  its 16PY type, and a type no earlier weenie named comes with it (24). At Infiltration the rules go, its
  snapshot having none (`drift.toml`): its era's own rules are the same loot.
- **Loot tiers:** 16PY's types carry the tiers of retail's 2004 treasure revision, which tied each tier to
  a band of character levels. So the 617 creatures in the world at Flesh and Blood whose 16PY type has
  another tier than their Launch type (177 of the base's, 440 drafted) keep their Launch tier until The
  Madness of Men (2004-02): at Flesh and Blood each takes the type of its own 16PY family at its Launch tier
  (an individual 16PY type uses the 448–453 family; 18 types, all among the 130), and The Madness of Men's
  `loot-tiers` pack gives it 16PY's type. Eight of them, which 16PY puts at tier 6, wait too. Creatures
  drafted from Flesh and Blood on keep 16PY's types.
- **Chests:** a chest or ground generator names its treasure type in a generator row, which the swap of
  death treasure types leaves alone. So Flesh and Blood's `ace-loot` pack also points each base weenie
  with a treasure generator at its 16PY weenie's treasure: 185 take 16PY's type in place of Launch's, and
  3 take 16PY's treasure rows, where it has another number of them. ac1999's own `-poor` and `-fine`
  chests (53), which 16PY lacks, take their parent chest's 16PY type, which is at their Launch tier. Its
  five loot test chests lose their treasure. 15 already name a type both sources share, or a wielded
  treasure type. The pack adds the 22 treasure types these and the drafted chests then in the world name,
  with the types the Infiltration-era rules move a chest's profile to (4 to 6, 16 to 18, ...). A drafted
  chest's treasure generators come with it, and their types at Flesh and Blood or with the patch that
  first names them (6).
- **Drafted chests before Flesh and Blood** keep Launch's loot, as drafted creatures do. 33 treasure
  generators of chests and ground generators drafted before it name a 16PY type Launch's tables lack. Each
  names instead the base's commonest grouped type at that type's tier among base weenies of its own kind
  (a chest's among chests, a ground generator's among ground generators): 567 at tier 2, 569 at tier 3,
  565 at tier 4, and 16 and 13 for the three ground generators. Launch's chests stop at tier 4, so the ten
  of tier 5 or 6 take tier 4. The generator list goes in the patch's `launch-loot` pack, the rest of it
  16PY's, and Flesh and Blood's `ace-loot` pack sets it back to 16PY's.
- **Housing** came with Dark Majesty (2001-10). A house class goes in at its window or Dark Majesty,
  whichever is later. A house and the slumlord, storage, boot spot, hooks and portal it links go in
  together, at the latest of their classes; houses sharing a boot spot (an apartment block) go together.
  Roof and yard hooks, a kind made after the first houses, join a house when their class comes. A house
  portal's destinations come with its house.
- **Placements:** in an outdoor landblock grown by appending (20 or more placements, mostly not in cell
  order), a placement new since Launch is dated between the newest class at or below it and the oldest
  single-use class above it; it goes in when that bracket is one or two patches. The Training Academy
  goes in at The First Strike as built, and Arwic's rebuilt rooms at The Iron Coast.
- **Art in place:** the creature refreshes (drudges and golems, tuskers, lugians, olthoi, mosswarts,
  banderlings, mites, phyntos wasps) and the scroll icons, school by school (2004-06 to 2004-09), at the
  patch their art first appears; other art at the one patch between the data file that first holds it
  and the file before.
- **Removals:** Tufa's Launch interiors (2000-08, the data shipped ahead of Twilight's Gleaming; the
  bowyer's at 2000-09), Arwic's (Twilight's Gleaming, 2000-09), the Training Halls and their portals (The
  First Strike, 2001-12) and Yanshi's Launch town (Atonement, 2002-08).

| | 1999 | 2000 | 2001 | 2002 | 2003 | 2004 | 2005 | all |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| weenies | 191 | 2,699 | 5,103 | 7,412 | 2,550 | 4,485 | 156 | 22,596 |
| … named in the patch notes | 109 | 945 | 1,245 | 1,262 | 1,073 | 1,233 | 70 | 5,937 |
| … between two named classes of one patch | 43 | 1,423 | 1,505 | 3,423 | 1,131 | 2,069 | 68 | 9,662 |
| … between named classes of two patches | 39 | 331 | 2,341 | 2,727 | 346 | 1,183 | 18 | 6,985 |
| spells | 0 | 194 | 612 | 180 | 83 | 683 | 6 | 1,758 |
| Launch loot | 15 | 247 | 346 | 0 | 0 | 0 | 0 | 608 |
| Launch chest treasure | 1 | 22 | 10 | 0 | 0 | 0 | 0 | 33 |
| art edits | 0 | 57 | 24 | 18 | 41 | 1,286 | 0 | 1,426 |
| placements | 23 | 244 | 1,830 | 1,604 | 766 | 1,337 | 57 | 5,861 |
| housing placements | 0 | 0 | 146,251 | 57,345 | 0 | 0 | 0 | 203,596 |
| removals | 0 | 35 | 450 | 48 | 0 | 0 | 0 | 533 |

The windows hold about nine weenies in ten to their patch, or the one before it when the data shipped
ahead. A two-patch window may be a patch early.

**What the Infiltration checkpoint still brings**, item by item, against the world folded to Assault:

| | undrafted | drafted |
|---|---:|---:|
| weenies added | 24,136 | 1,540 |
| spells added | 2,108 | 350 |
| wielded treasure types added | 202 | 116 |
| death treasure types added | 220 | 38 |
| placements added | 309,803 | 100,348 |
| placements removed | 6,049 | 5,518 |
| house portal destinations added | 861 | 69 |
| weenies changed | 3,857 | 4,063 |

Weenies changed goes up: a drafted weenie's left-out lists come at the checkpoint. Launch's loot policy
and grouped treasure no longer go there: they go at Flesh and Blood.

**Left at the checkpoint:**
- weenies whose window is wider than two patches (918), beyond the last named class (101),
  Infiltration's own or named in its notes or later (147), ACE's own (186), or at Launch though the base
  lacks them (188, pruned by ac1999);
- housing whose house, slumlord, storage, boot spot or portal class is left at the checkpoint (21,470
  placements), and every dungeon and landblock retail built in cell order (about 94,000 placements): their
  ids say only when they were last built;
- placements whose bracket is wider than two patches, crosses, or has no upper bound (about 10,700);
- stat, name and value changes, which neither clock sees, and art whose window holds more than one patch;
- recipes, cook books, encounters, quests and events.

**2001-08 and 2001-09.** Dark Majesty's classes were numbered months before the expansion shipped, below
the classes of the patches between. With the notes deciding, Crests of a Turbulent Sea gets 201 weenies
(97 named in its notes) and Keep Your Enemies Closer 168 (46 named). The classes between The Widening
Gyre's and The Gathering Storm's named classes could be either, or Dark Majesty. Of them, the settlement
portals (12,466 to 12,571) go in The Gathering Storm, whose page names 99 of them, except the seven of the
Uziz and Baishi hubs, which The First Strike's page names; each brings its one placement. The first
settlement sign (12,572) joins its siblings at The Gathering Storm. Hammer of Might (12,465), which nothing
places, gives or drops, stays at the checkpoint.

## Data file iterations

A `patch.toml` names an iteration only when it is known to be the layer's last, so that no layer can
claim one past a later layer's. Only `2014-05-may-patch` does (portal 2072, cell 982, the final ones). `PATCHES.toml` gives, for each layer, every captured
`portal.dat` and `cell.dat` (and from Throne of Destiny on, `local_English` and `highres`) whose capture
date falls in its window, read from the file's own header, and a confidence:

| | layers | portal | cell |
|---|---:|---:|---:|
| exact (a capture inside the window) | 32 | 40 | 40 |
| bracketed (between captures) | 135 | 127 | 127 |
| unknown | 0 | 0 | 0 |

A layer counts as exact only when both files are. 48 layers have at least one exact file. Before Throne of
Destiny, 24 of 65 layers are exact; from it on, 8 of 102.

**The catalog.** 51 archived `portal.dat` captures and 59 `cell.dat` captures (four of them the
halves of two merged cells), 7 `local_English` and one `highres`, from 1999-10-09 to 2017-12-27; one
undated `cell.dat`; and two installs: 00.00.11.4079 as it stood on 2012-02-01, and 00.00.11.6096, in use until
the shutdown (00.00.11.4186's portal, cell and highres files are the same bytes as 6096's). Wherever an
archive's folder names an iteration, the file's own header has the same one.

**The numbering starts again at Throne of Destiny.** Its new file format counts from 1: the last old
`portal.dat` is iteration 2115 (2005-04-19), the first new one 4 (2005-06-02, before the expansion went
live). Bounds never cross the two.

**Left out of the bounds** (each still listed where its date falls):

- the German retail disc's `portal.dat` (2000-02-29, iteration 160, which its folder already calls out of
  order) and the French-German disc's `cell.dat` (118): localized discs, numbered apart from the English
  files;
- `portal.dat` 2000-07-26 ("VG", 102, below 1999-10-31's 105);
- `cell.dat` 2001-02-11 (Kelderam's Ward, 266, below 2000-12-31's 279);
- `portal.dat` 2001-06-15 (442), which holds the Dark Majesty CD's records months before its release;
- `client_portal.dat` 2017-02-18 ("Winter Enabled", 2043): taken after the shutdown but behind the closing
  2072, so its date says nothing.

One disagreement stays in: Twilight's Gleaming's two partial cells, 242 on 2000-10-01 and 239 on 2000-10-08.

**The gaps.** The longest stretches with no capture inside any window:

- **2006-01 to 2008-08, 31 layers.** From Reprisals to Ancient Powers there is nothing: `portal.dat` is
  only known to lie between 132 (2006-01-12) and 672 (2009-04-22), `cell.dat` between 60 and 127
  (2008-10-10).
- 2010-09 to 2011-09, 13 layers: portal 901 to 1212, cell 371 to 418.
- 2012-09 to 2013-07, 11 layers: portal 1396 to 1498, cell 438 to 480.
- Launch to 2000-06, 8 layers counting the base: portal 105 to 124, cell 70 to 91. Nothing English is
  captured between 1999-10-31 and 2000-07-26.
- 2014: portal between 1539 (2013-12-01) and the closing 2072, across Forces of Nature and Spring 2014.

From Throne of Destiny on, 102 layers have 8 exact, from 23 portal and cell captures between 2005-06-02
and 2014-01-09, the installs aside.

## Era systems

Each of the 83 era systems (the era tables' `EraFeatures`) is placed at the patch that brought it or took it
away: `FEATURES.toml` lists them with the wiki page that says so, and each of the 44 patches that changes
any has a `features.toml` beside its `patch.toml`. The world's builder reads them: each layer has the base
era's systems, switched by every patch up to it, and its pack carries them, so a 2008 layer plays 2008's
systems. Throne of Destiny's `features.toml` starts the end of retail's era (`era = "eor"`): from 2005-07
the world is drawn from the later data files.

- **78 dated:** the linked patch page or its release notes name the change.
- **4 inferred**, each with its reason:
  - `fellowship_share_loot`, at A Reign of Stone (2001-04): a later letter names "fellowship
    loot-sharing" among April 2001's features;
  - `spell_charge`, taken to have gone with the spell economy at Castling (2002-06);
  - `swear_xp_cost`, off at Throne of Destiny: the wiki has it only as current before the expansion,
    and the client lost it then;
  - `allegiance_house_commands`, at The Price of Loyalty (2006-05): the client gained it between June 2005
    and May 2006.
- **1 unmapped:** `component_burn_skill_discount`. Nothing dates it.
- **The base has five** that later patches take away: `spell_research`, `spell_charge`, `spell_economy`
  (all at Castling, 2002-06), `creation_skill_bonus_as_experience` (Festivus, 2002-10) and `swear_xp_cost`
  (Throne of Destiny, 2005-07).

**`titles` stays one flag.** Before 2006-02 a character had
one title, the line under its name; from 2001-05 quests could replace it. That is content. The flag is the
2006 system: earned titles kept in a list, a panel, and a choice of which to display.

**The client's own builds agree.** Where a held client build brackets a flag's arrival, the patch's date
falls inside the bracket or just after it: a client could carry a feature a few days before its patch
went live (secure trade in the 2000-09-06 build, six days early; skill untraining 2002-11-07, five days).
Each such flag's note names its builds. The four flags added from them, `character_restore` (2000-05),
`squelch_filters` (2000-07), `multi_strike_attacks` (2001-01) and `salvaging` (2004-10), are dated by
their patch notes, the client's builds giving the bracket.

**The later skills are systems of their own** (table version 8): Two Handed Combat (2009-10), Void Magic
(2010-11), Shield, Recklessness, Sneak Attack and Dirty Fighting (2012-02, with the weapon skill revamp) and
Summoning (2013-02). Without one a character can neither start with the skill nor train it.

**Against the era tables, nothing disagrees.** Launch's set is exactly the base's, Infiltration's is what
the patches up to 2005-02 have turned on, and the end of retail's is what they have by 2014-05. The one
exception is that `component_burn_skill_discount`, on in Infiltration and the end of retail, can't be
checked.

Some flags hold more than one change: the date is when the first part arrived.
- `fellowship_auto_accept`: before 2002-11 no fellowship request asked at all.
- `apartments`: it also gates house and mansion recalls, which arrived 2001 to 2002.
- `pre_order_items_and_rares`: rares came 2005-07, real-time rares 2006-02.
- Others came in stages: `ratings` (2009 to 2013), `item_enchantment_redirection` (armor 2004-06),
  `allegiance_officers_and_bans`, `tinkering` and `spell_tabs`.

**Changes the wiki shows arriving that no flag covers** are `FEATURES.toml`'s `[[unflagged]]` rows, each at
its patch: content, or rules the server has no switch for. Nothing reads them.
- the foci and taper component system and spell scrolls (2002-06);
- stamps (2002-07);
- fishing (2003-05);
- alchemy gems (2003-08);
- Throne of Destiny's level cap and new UI (2005-07), which the end of retail's era brings;
- non-combat pets (2006-09);
- Land Control (2008-08);
- Gearcrafting, quest experience pass-up and the ninth character slot (2009-10);
- barbers and tailoring (2010-04);
- the Olthoi's player-killer island and its Slag currency (2010-11);
- loot tier 8 (2013-02);
- weapon tailoring (2013-08);
- the Coliseum, Paragon weapons and Enlightenment (2014-03).

## Settled (2026-11-23)

- **Iterations:** a `patch.toml` names one only when it is the layer's final value. Captures stay in
  `PATCHES.toml`'s `observed`.
- **October 2001 stays two layers:** The Widening Gyre is the last patch before Dark Majesty, an
  expansion.
- **The May 2014 layer is the game at the shutdown.** The two 2015 hotfixes changed little: two balance
  and behavior changes, exploit fixes, the spell table, the key and action maps, 77 UI layouts, one model
  and the allegiance size cap.

## Open questions

- The 2005-02 captures (portal 2112, cell 1593) have no day: they fall in Assault's window or
  Infiltration's, and bound neither.
- When the cell file's last changes (iterations 489 to 538) came, relative to May 2014.
- Whether retail ever had `component_burn_skill_discount`, and from when.
- Whether the Infiltration checkpoint's title quests (the Bestowers' Guild, from 2001-05) grant titles
  the 2006 way. With `titles` off, each should replace the character's one title instead.
