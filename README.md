# Paladin Guide

A World of Warcraft: Forever addon for **Retribution, Protection and Holy Paladins**, **Feral Druids**, **Enhancement Shamans** and **Beast Mastery Hunters**. It shows which spell to press next, reminds you of missing buffs, says whether gear is an upgrade (crafted gear too), lists gear upgrades for your level, suggests where to level, guides you through dungeons boss by boss and raid attunements step by step, and helps you make gold.

A Protection or Holy Paladin gets its own guide (or pick it in Settings, **Coach me as**). On a Druid it calls itself **Feral Guide**, on a Shaman **Enhancement Guide**, and on a Hunter **Beast Mastery Guide**.

## Download

Get the latest `PaladinGuide-x.y.z.zip` from **[Releases](../../releases/latest)**.

## Install

1. Quit the game.
2. Open the zip. Inside is a folder named `PaladinGuide`.
3. Put that `PaladinGuide` folder in your game's AddOns folder:
   - Windows: `C:\Program Files (x86)\World of Warcraft\_forever_\Interface\AddOns\`
   - Mac: `/Applications/World of Warcraft/_forever_/Interface/AddOns/`
   - If `AddOns` doesn't exist yet, create it.
4. Check the path. It must be `...\AddOns\PaladinGuide\PaladinGuide.toc`.
   - Windows' "Extract All" can add an extra folder, giving `AddOns\PaladinGuide-0.5.0\PaladinGuide\`.
   - If that happens, move the inner `PaladinGuide` folder up into `AddOns`.
5. Start the game.
6. On the character screen, click **AddOns** (bottom left) and make sure **Paladin Guide** is ticked.
7. Log in.

Optional but recommended:
- **Questie**, for quests to pick up in the leveling guide.
- **Auctionator**, for Auction House prices in the Gear and Gold tabs.

## Use

- Type `/pg` to list the commands.
- Target an enemy and the box shows what to press: the big icon now, then the next two.
- The round button by the minimap opens the pane:
  - left-click for Leveling;
  - right-click for Stats;
  - shift-click for Gear.
- `/pg unlock` lets you move the box, and `/pg lock` fixes it in place.
- In a dungeon, a step card shows the next boss, how to get there and its tactic, with a star on a boss that drops an upgrade for you. Its **Map** button shows the floor with the route. `/pg dungeons` lists the dungeons around your level and the quests to take in.
- A small box under the minimap tracks your gold this session: gold an hour in big numbers with a line of it over the session, gold earned and spent, and what your loot is worth. Hover it for the details; `/pg session` hides it.
- `/pg attunements` walks you through Onyxia, Upper Blackrock Spire, Scholomance and the Shadowforge Key for your side.
- `/pg macros` lists ready-made macros for your class, with a **Make it** button for each.
- On a Hunter, `/pg pets` shows your pet, what it can learn and where, and whether a better pet would suit you.
- `/pg check` shows what the addon can see.
  - **Druids:** after your first fight, type `/pg check` and send the line that starts "In your last fight". It says whether the game lets addons see energy and combo points.

## Updating

Download the new zip and replace the `PaladinGuide` folder.

- Restart the game, rather than `/reload`.
- Your settings are kept.

## License note

The boss positions on the dungeon maps (`PaladinGuide/DungeonPins.lua`) come from [CMaNGOS classic-db](https://github.com/cmangos/classic-db) and are under the GNU General Public License version 3. That file may be shared under its terms.

The dungeon entrances (`PaladinGuide/DungeonEntrances.lua`), the attunement quests (`PaladinGuide/AttunementData.lua`) and where crafted gear's recipes come from (`PaladinGuide/CraftedSets.lua`) are built from [QuestieDB](https://github.com/Questie/Questie)'s Forever data and are under the GNU General Public License version 3 too.

