# Crests of a Turbulent Sea

The update of August 2001. It went live on 2001-08-14.
New quests, as the wiki lists them: Tumerok Banners Quest.
New places: Tumerok Camps/Virindi Towers.

The patch notes themselves are the original game's text, so they are linked here, not copied:

- [The wiki's page for Crests of a Turbulent Sea](https://wiki.dereth.network/wiki/Crests_of_a_Turbulent_Sea)
- [Announcements](https://wiki.dereth.network/wiki/Announcements_-_2001/08_-_Crests_of_a_Turbulent_Sea)
- [Release notes](https://wiki.dereth.network/wiki/Announcements_-_2001/08_-_Crests_of_a_Turbulent_Sea#Release_Notes)

## The clans in the open land

Six Tumerok clans [invaded Dereth](https://wiki.dereth.network/wiki/2001/08_-_Virindi_and_Tumerok_Invasion), each a part of the map, and dropped the
pieces for the [Tumerok Banners Quest](https://wiki.dereth.network/wiki/Tumerok_Banners_Quest). They stood in the open until they moved into their
training camps in April 2003.

- **Where:** the borders are those of the [map players made](https://wiki.dereth.network/wiki/File:Tumerok_Clan_Invasion_Map.jpg). In a clan's land
  its camp is 2% of what comes up, wherever the creatures around it are at least half as strong as its weakest rank.
  A camp also stands at each place [players named](http://www.thejackcat.com/AC/Hobbies/Quests/Banners.htm).
- **How strong:** today's numbers are April 2003's, when all six became alike. Before that there were three strengths:
  Falcon and Serpent (bearers of level 15), Shreth and Reedshark (35), Gromnie and Mask (45). Attributes, health,
  stamina and mana are from a [table of that month](http://www.thejackcat.com/AC/Culture/Dereth/Crests2.htm). Skills,
  armor, loot and experience are those of the Tumeroks of that time that are most like them.
- **How long:** the letter of [November 2001](https://wiki.dereth.network/wiki/Announcements_-_2001/11_-_The_Gathering_Storm) has the landscape
  invasions removed, and the Tumeroks back in the desert and the Direlands. So from then until April 2003 only the
  Falcon, Gromnie and Mask clans have camps, and only there. The banner pieces of the Serpent, Shreth and Reedshark
  clans can't be had in those months.

## Run live: the Virindi towers

[The Virindi towers](https://wiki.dereth.network/wiki/Virindi_Towers) near Cragstone, Hebian-To and Zaikhal were run live until November 2001. Each
town has three camps, one after the other, behind events that are off:

| Town | First | Second | Third |
|---|---|---|---|
| Cragstone | `cragstoneadvance` | `cragstonemiddleguard` | `cragstonereinforcements` |
| Hebian-To | `hebiantoadvance` | `hebiantomiddleguard` | `hebiantoreinforcements` |
| Zaikhal | `zaikhaladvance` | `zaikhalmiddleguard` | `zaikhalreinforcements` |

An operator starts a town with its first event, such as `@event start cragstoneadvance`. Within a minute a camp stands
near the first tower. The leader's death opens a portal to the camp's dungeon, and the portal at its end leads to the
top of the tower. When the controller there dies, its event stops and the next one starts. After the third the first
camp comes back, as the controller's last words say; the towers' pages know of no further camps. To end it, stop
whichever of the town's three events is on; `@event status` with an event's name tells.

The pages give the kinds of creatures, their order, and what stood at the dungeons' ends. The spots, and how many there
are, are ours, and the same in all three towns.
