# Progress

As of 2026-12-21.

## The lineage

- **The base** is Launch, the game of November 23, 1999, written as rows.
- **166 patches** follow it, from `1999-12-sudden-season` to `2014-05-may-patch`, one folder each under
  `patches/`. Every one has its `patch.toml` and a `NOTES.md` (a short summary and links to the wiki).
  `PATCHES.toml` lists them all with their links and what is known of their data files.
- **All 63 patches before Infiltration have drafted rows** (below, "Drafted from ids"), all
  unwritten.
- **All 101 patches from Throne of Destiny to Spring 2014 have drafted rows** ("Drafted from ids, from
  Throne of Destiny on"), all unwritten. The academy, Pathwardens, starting supplies, Facility Hub and Town
  Network have hand-made packs beside them, which win. Changes to
  older content, and removals, are drafted where something dates them.
- **Returning characters** can cross four changes to training. Repercussions
  refunds Appraisal, Festivus converts the specialization bonus, All That They
  Survey grants Salvaging and Master of Arms consolidates the weapon skills.
  These use the saved character and the last layer applied at login. The
  first available tables after a missing capture supply the changed skills
  and creation costs. See each patch's notes for the dates and assumptions.
- **Two are checkpoints**, each pinned in its `checkpoint.toml`, its placements keyed in `keys.toml`:
  - `2005-02-infiltration`, to ACE-World-16PY v0.8.8;
  - `2014-05-may-patch`, the last monthly patch, to ACE-World-16PY-Patches v0.9.296. It is the game at the
    shutdown on 2017-01-31: the May 2014 content plus the hotfixes of 2015-05-14 and 2015-06-12, each
    with a new client and a small data update. No content patch shipped after May 2014.

  The Infiltration checkpoint takes its pinned values for two portal destinations, the winter
  encounter generator, a Mosswart spell and a Frost Infusion in Bandit Castle. Its
  `drift.toml` records why.

### Starting a character

- [The Widening Gyre](patches/2001-10-the-widening-gyre/) raises the starting purse
  to 500 pyreals. Infiltration keeps that amount in its own starter table.
- [Throne of Destiny](patches/2005-07-throne-of-destiny/NOTES.md) opens 100 academies.
  In January 2009 the starting list drops to five copies per town.
- [Toward Ancient Shores](patches/2006-07-toward-ancient-shores/) adds the
  Pathwardens, tokens and chests. The next patch raises the purse to 10,000.
  Robes follow in March 2009, trinkets in October and town guides in November 2011.
- Weapon grants follow the older skills until Master of Arms. The starting weapons
  and ammunition at the expansion are reconstructed. The new heritages and skills
  receive their letters, tools and equipment as they arrive.

### Travel and treasure

- [Reforging the Past](patches/2010-01-reforging-the-past/NOTES.md) adds the
  Facility Hub. Graduates receive a Teleportation Device. In February 2013
  new graduates receive a portal gem and returning characters keep their devices.
- [Shifting Gears](patches/2010-06-shifting-gears/NOTES.md) replaces the
  towers with the first Town Network. Its wings move with their destinations
  in [Dark Deliveries](patches/2011-04-dark-deliveries/NOTES.md).
- Saved locations move with the [Night Club](patches/2006-10-dance-of-the-dead/NOTES.md)
  in October 2006, the [retiring academies](patches/2009-01-shifting-tactics/NOTES.md)
  in January 2009 and both dungeons in the April 2011 swap. A player in
  a removed corridor returns to a nearby hall or entrance.
- From Throne of Destiny through Spring 2014, generated treasure uses the
  items and spells available that month. Keeping the older tables until
  Master of Arms is an estimate based on the change of weapon skills.
- The highest tiers of loot follow the notes and pages. Tier 7 comes in the
  mana forge and society chests in August 2008, and on creatures in June 2009:
  those that drop the Pristine Mana Shard, and those of the areas named for it.
  Tier 8 comes in February 2013. Which creatures of the later areas dropped
  tier 7 is inferred from the broken keys they drop.
- Random loot gains the Viamontian weapons, armor and clothing in July 2005 and
  the weapon styles of Friend and Foe in August. No source gives a rate, so each
  new style is as likely as the older ones beside it (inferred). The recordings
  of 2017 show the same shares: a quarter for each heritage, and its styles
  alike. Both months keep February 2005's numbers for weapons.
- September 2005 goes over to the end of retail's loot rules, for level 7 spells
  and cantrips on jewelry and clothing. It keeps February 2005's amounts, spell
  and cantrip tables until February 2012, and its armor levels for body armor
  and shields until September 2008. Level 8 spells and epic cantrips start with
  tier 7 in August 2008.
- Tier 7's weapons have the damage of the wiki's page for each wield, and the
  shares the developers described: a chest's ask for 400 or 420 from August 2008,
  a creature's for 370 to 420 from June 2009, when creatures alone drop daggers
  and swords that take a hilt. The exact rates are inferred.
- Later months add to loot what their notes name: two-handed weapons and trinkets
  in October 2009, Haebrean, Knorr Academy and Sedgemail armor, over-robes, cloaks
  and the Hood. They come as often as at the end of retail, but for two-handed
  weapons, which are as likely as an axe (inferred).
- The glyphs and level VIII scrolls of the ten old weapon skills are there from
  August 2008 to January 2012. From February 2012 loot gives the two kinds of Light
  and Missile Weapons glyph that the recordings of 2017 have, not ACE's two.

### Linked placements before Infiltration

The dated drafts include 1,552 placements that depend on a parent to create them.
The `-links` packs connect them to 367 parents in 288 blocks. A parent first
appears with its earliest dated child. When siblings arrive in a later layer,
that layer extends the list. Counts for the original drafts exclude these
additions. A missing room can still keep a placement from working until the
map catches up with the draft.

### Restoring the client files

The base and 165 patches have a `restore.toml`. The last patch uses the closing files
unchanged. The [build instructions](README.md#preparing-a-month-from-the-source)
explain how to carry a returning player's downloads forward.

| Layers | Files to start with | How the month is reconstructed |
|---|---|---|
| Launch through Infiltration (65) | February 2005 | Whole and partial captures, with selected records for missing months and seasons |
| Throne of Destiny through Spring 2014 (101) | End of retail | Latest available version of each record before the next patch |
| May 2014 (1) | End of retail | Restore the originals for players who downloaded earlier versions |

These recipes describe the best available records. When several months fall between
captures, a record that was added and removed in the gap can still be missing. The
January 2014 cell capture has damaged records. The recipes use other copies instead.
For January 2010 the next surviving spell table supplies just the missing
Facility Hub spell. The rest of the earlier table stays in place.

### The first winter

[Sudden Season](patches/1999-12-sudden-season/NOTES.md) and
[Dark Thaw](patches/2000-01-dark-thaw/NOTES.md) now have additional packs over the drafts.
The same shard can run the Great Work, keep the one earned Ivory Staff and then serve the
return trip after the thaw. Later packs retire the winter news, change the castle rewards
and rebuild the mines, the ice cave and Frore. These months remain `unwritten` while their
other rows and the estimates in the notes await review.

### Looting monsters

The killer gets 15 seconds at Launch and 30 from June 2000. In November
2002 monster corpses last five minutes and take unclaimed loot with them.
The 30-second lock continues up to the Infiltration checkpoint, where the
world takes that era's defaults. The historical date of the next change
is unknown.

### Housing

The release announcements give totals by type. Assigning individual
estate numbers to those openings is an inference. Buildings, sellers,
prices, fixtures, doors and portals use the Infiltration snapshot.
These rows supersede the initial dates from class numbers below.
Count an estate once even when it has several buildings.

| Opening | New landscape homes | New apartments | Running total |
|---|---:|---:|---:|
| Dark Majesty | 1,000 | 0 | 1,000 |
| [The Gathering Storm](https://www.bartleskeet.com/archives/acpedia/site/m/Announcements_-_2001-11_-_The_Gathering_Storm.html) | 150 | 0 | 1,150 |
| The First Strike | 300 | 0 | 1,450 |
| Flesh and Blood | 500 | 0 | 1,950 |
| Fever Dreams | 500 | 0 | 2,450 |
| [Persuasion](https://sunderingac.com/index.php/Announcements_-_2002/03_-_Persuasion) | 200 | 0 | 2,650 |
| Betrayal | 200 | 1,000 | 3,850 |
| Castling | 200 | 0 | 4,050 |
| Repercussions | 200 | 500 | 4,750 |
| Atonement | 0 | 500 | 5,250 |
| Verdict | 0 | 500 | 5,750 |
| Festivus | 0 | 500 | 6,250 |

The [apartment halls](https://asheron.info/wiki/index.php/Apartments) open
in order from Sanctum to Atrium, Oriel, Haven and Victory. Use later
captures for gaps in the terrain, building headers and wing maps until
the month's own files contain them. Two extra houses numbered 10000
and 10001 sit outside the announced totals.

### Atlan weapons

[Shadows of the Past](patches/2000-02-shadows-of-the-past/NOTES.md) brings
the golem drops and 396 recipes for the forge, the stones and the Stone Tool.
Each vault has its original entrance, surface exits and occupants. Characters
who return to Jahannan or Serac after a map change follow their rooms. Heart
of Woe adds a second entrance to each vault. The earlier populations use
the surviving lists and later positions. Exact numbers remain open, as do the
original skill checks and drop rates, which use Infiltration values.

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
| weenie | 5,765 | 29,570 | 24,136 | 331 | 3,857 | 43,916 | 14,346 | 0 | 6,420 |
| spawn | 19,355 | 323,134 | 309,830 | 6,051 | 282 | 365,196 | 45,120 | 3,058 | 754 |
| encounter | 180,132 | 161,118 | 47,164 | 66,178 | 113,954 | 165,465 | 4,752 | 405 | 1,102 |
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
  (below). Infiltration has no gem or material tables. The May 2014 release brings them, and the world has them from
  Flesh and Blood on, for ACE's loot can't give a material, a color or a gem without them.
- **Launch's encounters** all name its own generator classes, so every cell both worlds have changes class
  between them. In the layers' files that is 113,954 cells: 84,871 change from February to April 2003, with the
  open land's new spawn map, and 946 only at Infiltration. The 66,178 cells only Launch has go with that map
  too, but for 50 at Infiltration; 331 weenies only Launch has (those generators, its loot test chests, and tutorial portals and people)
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

**Left at the checkpoint by the draft generator**
- weenies whose window is wider than two patches (918), beyond the last named class (101),
  Infiltration's own or named in its notes or later (147), ACE's own (186), or at Launch though the base
  lacks them (188, pruned by ac1999);
- housing whose house, slumlord, storage, boot spot or portal class is left at the checkpoint (21,470
  placements), and every dungeon and landblock retail built in cell order (about 94,000 placements): their
  ids say only when they were last built;
- placements whose bracket is wider than two patches, crosses, or has no upper bound (about 10,700);
- stat, name and value changes, which neither clock sees, and art whose window holds more than one patch;
- recipes, cook books, encounters, quests and events. Separate packs supply
  some of these earlier, including the winter quests and Atlan recipes.

**2001-08 and 2001-09.** Dark Majesty's classes were numbered months before the expansion shipped, below
the classes of the patches between. With the notes deciding, Crests of a Turbulent Sea gets 201 weenies
(97 named in its notes) and Keep Your Enemies Closer 168 (46 named). The classes between The Widening
Gyre's and The Gathering Storm's named classes could be either, or Dark Majesty. Of them, the settlement
portals (12,466 to 12,571) go in The Gathering Storm, whose page names 99 of them, except the seven of the
Uziz and Baishi hubs, which The First Strike's page names; each brings its one placement. The first
settlement sign (12,572) joins its siblings at The Gathering Storm. Hammer of Might (12,465), which nothing
places, gives or drops, stays at the checkpoint.

## Drafted from ids, from Throne of Destiny on

The 101 patches from Throne of Destiny (2005-07) to Spring 2014 (2014-03) are drafted from
ACE-World-16PY-Patches, the May 2014 checkpoint's release. Each has a pack, `packs/<name>-dated/`, listed
before the hand-made ones, and stays unwritten. A script writes the packs, so change a row in a hand-made
pack, not there. Every row's note begins with how it was dated:

- **dated:** the patch's page names the class under a "New ..." heading, or the class's own page says which patch introduced
  it. A name that comes later than the class's number wins over the number; an earlier one does not.
- **by id:** the class's number falls between classes the pages name. Tested on named classes, this gives the
  right patch 96% of the time and one within a patch of it 99%.
- **inferred:** the named classes either side are further apart; or it is one of ACE's own classes (69,500 up),
  whose numbers say nothing. Those go by their quest flags, their dungeon, and what uses them or they name:
  the right patch 83% of the time, within one 89%.
- **inferred, weak:** one of the three rules that test worst decided alone: the dungeon's own date, most of
  what a generator spawns, or most of a class's quest flags.

Spells are numbered in order as classes are. Quests, events, recipes, cook books, treasure and encounters come
with the classes that use them, and so do placements, though never before their dungeon is in the cell files. A
list keeps only what names something the world has by then, and is set again as the rest comes. Before Master
of Arms, weapons and creatures have their old weapon skills; which old skill a creature used is not known, so
it is Unarmed Combat or Bow.

| | 2005 | 2006 | 2007 | 2008 | 2009 | 2010 | 2011 | 2012 | 2013 | 2014 | all |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| classes | 1,963 | 1,329 | 1,595 | 1,858 | 1,453 | 935 | 1,049 | 1,830 | 2,191 | 653 | 14,856 |
| … dated | 1,569 | 911 | 892 | 1,162 | 845 | 585 | 645 | 1,100 | 840 | 289 | 8,838 |
| … by id | 164 | 168 | 293 | 350 | 360 | 158 | 205 | 476 | 626 | 139 | 2,939 |
| … inferred | 230 | 250 | 410 | 346 | 248 | 192 | 199 | 254 | 725 | 225 | 3,079 |
| placements | 8,144 | 5,384 | 5,044 | 4,547 | 3,610 | 2,327 | 1,521 | 3,097 | 5,273 | 610 | 39,557 |
| spells | 248 | 163 | 193 | 512 | 241 | 347 | 239 | 282 | 110 | 186 | 2,521 |
| quests | 348 | 307 | 330 | 322 | 253 | 137 | 137 | 138 | 221 | 57 | 2,250 |
| events | 66 | 6 | 79 | 99 | 24 | 64 | 8 | 28 | 74 | 16 | 464 |
| recipes | 261 | 82 | 151 | 294 | 281 | 26 | 182 | 500 | 400 | 91 | 2,268 |
| cook books | 8,340 | 2,490 | 4,338 | 490 | 1,480 | 121 | 833 | 1,107 | 707 | 4,309 | 24,215 |
| encounters | 1,905 | 40 | 0 | 1,207 | 717 | 122 | 435 | 73 | 44 | 4 | 4,547 |

The 2005 classes include 997 that the February 2005 checkpoint already holds and its world never places: 138 placeholders,
level 7 drudges and mages under the numbers of creatures to come, and 859 of the expansion's own classes. They get their
real rows in Throne of Destiny.

**Files.** A row waits for the first month whose files have its room or its model; an icon, a palette or a sound waits alone, and
an item is lent an earlier icon of its kind meanwhile. Where a month had something of which only a later version
survives, its recipe brings that. The months from 2005-07 on name 17 things their files lack, all of older classes.

**Changes and removals** go in only where something dates them:

- **Master of Arms** (2012-02) merges the weapon skills on creatures, weapons and spells.
- **Lessons from the Past** (2012-09) turns the weapon enchantments into auras.
- **Reforging the Past** (2010-01) gives 1,007 older quests their standard timers, and **The Quest for Freedom** (2013-09)
  cuts nearly every timer to 20 hours, as their pages say. 284 drafted quests start with the timer their own page gives;
  586 have 20 hours from the start, because no page settles the one before.
- **Learning from Experience** (2011-01) raises what 594 quest and trophy rewards pay, and the Undead Mechanic's 20 parts. ACE's data still has the older amounts
  for 479 of the first and all of the second. Sessions recorded in January 2017 pay the raised ones, so the checkpoint keeps those
  ([May Patch](patches/2014-05-may-patch/NOTES.md)).
- **Shares of the level:** 15 hand-ins pay a percentage of the character's level up to a most, where ACE's data has a flat amount:
  Behdo Yii's and Brighteyes' low ones and three of Fanzen San's tomes from 2010-01, and Omarah's from the start.
- **Shedding Skin** (2010-04) raises 20 rares from the numbers their retired pages keep, and rare armor and weapons join
  their sets.
- **Rares** drop from Throne of Destiny (2005-07) on, each class from the patch that brought it. 49 of the 2005 rares go
  when their replacements come, in 2012-02 and 2013-09. A rare by the time since a character's last one starts in 2006-02.
- The other changes to older classes come with the spell, skill, quest or item they name, or at the patch
  whose page, or their own, says they changed. A number ACE's last row doesn't have is not set: it is a newer class's.
- 2,462 placements and 300 encounters go, most at the patch where the cell files changed their landblock. What
  replaced them comes with it. The spawns of the December 2001 academy go in 2005-07, whose files no longer have its rooms;
  ACE keeps them to the end, and the checkpoint's `drift.toml` leaves them out.

**What the May 2014 checkpoint still brings:** 65 classes, 103 placements and 272 quests that March 2014 lacks. It takes
away 24 classes, 101 placements and 5 quests, and changes 7,329 classes, 14,100 placements and 1,136 quests. Where
recordings of retail differ from ACE's data, the recordings stay.

**What the rows cannot show.** Most are the class as it stood at the end of retail. A stat or text that changed in
between is known only where a page gives it.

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

Each of the 92 era systems (the era tables' `EraFeatures`) is placed at the patch that brought it or took it
away: `FEATURES.toml` lists them with the wiki page that says so, and each of the 49 patches that changes
any has a `features.toml` beside its `patch.toml`. The world's builder reads them: each layer has the base
era's systems, switched by every patch up to it, and its pack carries them, so a 2008 layer plays 2008's
systems. Throne of Destiny's `features.toml` starts the end of retail's era (`era = "eor"`): from 2005-07
the world is drawn from the later data files.

- **86 dated:** the linked patch page or its release notes name the change.
- **5 inferred**, each with its reason:
  - `fellowship_share_loot`, at A Reign of Stone (2001-04): a later letter names "fellowship
    loot-sharing" among April 2001's features;
  - `spell_charge`, taken to have gone with the spell economy at Castling (2002-06);
  - `swear_xp_cost`, off at Throne of Destiny: the wiki has it only as current before the expansion,
    and the client lost it then;
  - `level_eight_filter`, at Foolish Ambition (2008-03): the letter only says that the spellbook "has been
    reorganized in preparation for level 8 spells", which came that August;
  - `allegiance_house_commands`, at The Price of Loyalty (2006-05): the client gained it between June 2005
    and May 2006.
- **1 unmapped:** `component_burn_skill_discount`. Nothing dates it.
- **The base has seven** that later patches take away: `still_creatures_on_radar` (December 1999, until March 2002),
  `fellowship_bonus` (December 1999, until November 2001), `spell_research`, `spell_charge`, `spell_economy`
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

**The spellcasting panel's tabs came in three steps** (table version 10): five in 2000-05 (`spell_tabs`), seven in
2002-05 (`seven_spell_tabs`), eight in 2010-11 (`eighth_spell_tab`).

**Against the era tables, nothing disagrees.** Launch's set is exactly the base's, Infiltration's is what
the patches up to 2005-02 have turned on, and the end of retail's is what they have by 2014-05. The one
exception is that `component_burn_skill_discount`, on in Infiltration and the end of retail, can't be
checked.

Some flags hold more than one change: the date is when the first part arrived.
- `fellowship_auto_accept`: before 2002-11 no fellowship request asked at all.
- `pre_order_items_and_rares`: rares came 2005-07, real-time rares 2006-02.
- Others came in stages: `ratings` (2009 to 2013), `item_enchantment_redirection` (armor 2004-06),
  `allegiance_officers_and_bans` and `tinkering`.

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
- the Coliseum, Paragon weapons, and Enlightenment beyond its line on an appraised character (2014-03).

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
