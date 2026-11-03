# Item Bag System: Administrator Guide

This guide covers item bags. An item bag is the reward table behind boxes, monster bosses, event rewards and some mixes. The guide explains how a bag is registered and found, what every element and attribute of a bag file means, which systems run bags, and why a bag sometimes gives nothing without any visible error.

- **Runtime data root:** the GameServer's `Data` folder (the GameServer reads `..\Data\...`). Unless a full path is given, every path below is relative to this folder.
- **Verified against the server code on:** 2026-11-03.
- **"Missing"** means the attribute is not written in the file at all. **"Empty"** means it is written with no value, for example `MapNumber=""`.
- **SUCCESS** and **FAIL** are the two results of a bag run (section 4). Most bag problems come from a run that reports SUCCESS but gives nothing, or reports FAIL without telling anyone.
- Monster drops that do not come from item bags are covered in the [Monster Drop System guide](Monster-Drop-System.md).
- The "Source" footnotes are for developers. You can ignore them.

## Contents

1. [What an item bag is](#1-what-an-item-bag-is)
2. [The registry: ItemBagScript.lua](#2-the-registry-itembagscriptlua)
3. [Bag types and delivery](#3-bag-types-and-delivery)
4. [What happens when a bag runs](#4-what-happens-when-a-bag-runs)
5. [Bag file reference](#5-bag-file-reference)
6. [Who runs bags](#6-who-runs-bags)
7. [Worked examples](#7-worked-examples)
8. [Troubleshooting](#8-troubleshooting)
9. [Appendix: Known issues in the current live data (2026-11-03)](#appendix-known-issues-in-the-current-live-data-2026-11-03)

---

## 1. What an item bag is

An item bag has two parts:

- **one line in the registry** `Scripts\Item\ItemBagScript.lua`. The line gives the bag its number (the **BagID**), its **type**, and its **key**: the box item, the monster class, or the EventID that triggers it;
- **one XML file** in `ItemBags\` whose name starts with that number.

When something happens in the game (a box is opened, a boss dies, an event ends, a mix succeeds), the server asks the bag system to run a bag. The bag system finds the bag by key or by BagID, rolls the bag's chances, and creates the rewards on the ground, in the inventory, or in the Gremory case.

**Not loaded.** Editing these has no effect:
- the legacy folder `Item\ItemBag\` (546 files in an older format);
- `Item\ItemBagList.xml`.

The format description `ItemBags\### Item Bags System Description ###.txt` ships with the data. It is partly wrong. Where it disagrees with this guide, this guide follows the code (see appendix item K24).

**When changes take effect.** Item bags load at GameServer start. They load again through the item bag reload and the reload-all function of the GameServer window menu.
- A change to a bag **XML file** needs only the item bag reload.
- A change to **`ItemBagScript.lua`** needs a script reload first, then the item bag reload. The item bag reload re-runs the registry function that is already in memory; it does not re-read the Lua file. Reload all does both in the right order. A restart also works.

> Source: `NewItemBagSystem::LoadItemBagList` (NewItemBagSystem.cpp), `CScriptLoader::LoadItemBag` (CScriptLoader.cpp), `CGameServerWnd::ReloadItemBagAsync`, `ReloadAllOPt`, `ReloadScriptAsync` (CGameServerWnd.cpp).

---

## 2. The registry: ItemBagScript.lua

**Path:** `Scripts\Item\ItemBagScript.lua`. Inside the Lua function `LoadItemBag()`, each bag is one call:

```lua
AddItemBag(BagType, BagID, ItemID, ItemLevel)
```

| BagType | Lua name | 3rd argument | 4th argument | Key the bag is found by (besides its BagID) |
|---|---|---|---|---|
| 0 | `BAG_DROP` | box item: `MakeItemID(Cat, Index)` = Cat × 512 + Index | item level | item + level. Only when the 3rd argument is greater than 0. |
| 1 | `BAG_INVENTORY` | box item, or `MakeItemID(0,0)` for "no item" | item level | item + level, or none |
| 2 | `BAG_MONSTER` | ignored, write 0 | **monster class** | monster class |
| 3 | `BAG_EVENT` | **EventID** | ignored, write 0 | EventID |

Every bag can also be found by its **BagID**. Systems that read a bag number from their own config file (PlayTime, Reset, Doppelganger and others) use the BagID. Events and mixes that have a fixed number in the code use the EventID (section 6).

Lines from the live registry:

```lua
AddItemBag(BAG_DROP, 0,  MakeItemID(14,11), 0)        -- 000: Luck Box, item 14,11 level 0
AddItemBag(BAG_INVENTORY, 60, MakeItemID(12,32), 0)   -- 060: Red Ribbon Box
AddItemBag(BAG_MONSTER, 319, 0,361)                   -- 319: death bag of monster class 361 (Nightmare)
AddItemBag(BAG_EVENT, 602, 1,0)                       -- 602: Devil Square rank 1 reward, EventID 1
AddItemBag(BAG_INVENTORY, 200, MakeItemID(0,0),0)     -- 200: Moss Merchant, found by BagID only
```

### 2.1 From BagID to file

- The server writes the BagID with at least three digits, padded with zeros: 7 becomes `007`, 60 becomes `060`, 380 stays `380`, 1000 stays `1000`.
- It takes the **first** file in `ItemBags\` whose name **starts with** those digits. The rest of the name is free text. Example: BagID 380 loads `380 - Monster_(275)_Kundun.xml`.
- The match is plain text:
  - the extension is not checked, so `060 - old copy.txt` also matches BagID 60;
  - subfolders are not searched;
  - BagID 100 also matches a file named `1000 - ...`.
- "First" means the order in which Windows lists the folder. On an NTFS disk this is normally alphabetical, but nothing guarantees it. The GameServer log file has one line `Loading ItemBagFile <path>` per registration. It names the file that was really loaded.

Rules that follow from this:
- Keep exactly one file per prefix.
- Keep no backups, copies or notes in `ItemBags\` whose name starts with a number.
- Use BagIDs from 0 to 999. A 4-digit BagID makes the 3-digit prefixes ambiguous.

### 2.2 Missing files, broken files and duplicates

| Situation | What happens | Log line |
|---|---|---|
| A registry line has no file | That registration is skipped. Every request for the bag fails. | `ItemBag file not found for BagID N` |
| The XML file has a syntax error | That registration is skipped. | `<file> file load fail (<reason>)` |
| The registry function stops with a Lua error | Bags registered before the failing line are loaded. The rest are not. | `[Lua] ...` |
| The registry function cannot run at all | **No** bag is registered. | `Lua function 'LoadItemBag' not defined`, or a `[Lua]` error |
| The same BagID on two lines | Both lines load the file. A request **by BagID** finds the first line. The other keys of both lines still work. The live registry uses this on purpose: bags 377, 378 and 379 each serve three monster classes. | |
| The same key on two lines (same box item and level, same monster class, same EventID) | The first line in Lua order wins. The second is never reached through that key. | |
| Two files with the same prefix | Only one is used (section 2.1). | |

### 2.3 How a request finds its bag

A request carries one or more keys. The server walks the registry **in Lua order** and takes the **first** bag that matches **any one** of them:

1. the BagID;
2. the monster class;
3. the bag number the monster got from its spawn config (`ItemBag` attribute);
4. the EventID;
5. the item and its level.

Keys a request does not use never match. Systems that take a BagID from a config file look up only that BagID (and, for a monster, its spawn bag number).

Because the first match wins, an earlier bag can capture a request meant for a later one. Example: a monster whose spawn config says `ItemBag="0"` matches bag 000 (the Luck Box) before its own class bag.

> Source: `NewItemBagSystem::AddItemBag`, `getFileByIndex`, `FormatBagID`, `ExecuteItemBag` (lookup), `RunItemBag` (NewItemBagSystem.cpp); `LuaAddItemBag` (LuaFunction.cpp).

---

## 3. Bag types and delivery

### 3.1 What the bag type changes

The bag type decides who the bag must be run for, and which delivery function of the Lua script creates the items.

| BagType | Must be run for | Delivery function | BagUseType 0 puts the items | BagUseType used? |
|---|---|---|---|---|
| BAG_DROP | a player | `CommonBagItemDrop` | on the ground at the given position (the tile a box was dropped on, or the player) | yes |
| BAG_INVENTORY | a player | `InventoryBagItemCreate` | on the ground at the player's feet | yes |
| BAG_MONSTER | a monster | `MonsterBagItemDrop` | on the ground at the monster | **no**: always on the ground at the monster |
| BAG_EVENT | a player | `EventBagItemDrop` | on the ground at the given position; when the caller gives no position, at the player | yes |

- A BAG_DROP, BAG_INVENTORY or BAG_EVENT bag, or any bag with `IsPentagramForBeginnersDrop` set, is refused with FAIL when it is run without a player.
- A BAG_MONSTER bag drops for the **bag owner**: the top attacker, or, if there is none, the summoner of the last attacker. All player checks (class, level, resets, map) use the owner. No owner means no drop. The items are owner-protected during the looting time ([drop guide, section 1](Monster-Drop-System.md#1-overview-what-happens-when-a-monster-dies)).
- A BAG_EVENT bag reached through a monster (the monster's spawn `ItemBag` points at an EVENT bag) has no player, so it is refused with FAIL and the monster's normal drops run. Give monsters BAG_MONSTER bags.
- Both box paths (right click and dropping on the ground) find the box by its item key. A BAG_DROP box can therefore be opened by right click, and a BAG_INVENTORY box can be dropped. The type only decides the delivery function, and so where BagUseType 0 puts the items.

### 3.2 BagUseType

`BagConfig@BagUseType` decides where the items of Drop, Inventory and Event bags go.

| Value | Lua name | Items go | Inventory or case full |
|---|---|---|---|
| 0 (also missing, empty and any other value) | `BAG_REWARD_GROUND` | on the ground, owner-protected for the player | never refused |
| 1 | `BAG_REWARD_INVENTORY` | into the inventory the item belongs to: the normal inventory, the event inventory or the Muun inventory | the item is **refused** and the run is FAIL |
| 2 | `BAG_REWARD_GREMORY_CASE` | into the Gremory case. `GCStorageType` picks the tab, `GCRewardType` the source label. The entry can be claimed for 7 days (604,800 seconds, fixed in the code). | never refused. What a full Gremory case does is not verified. |

**A refused item does not stop the run.** The other items of the same run are still created, and they stay with the player. The run reports FAIL at the end. For a box this means the box is kept but the items that did arrive are not taken back, so the player can open the box again. Keep **one reward item per open** in boxes with BagUseType 1. The PlayTime event and the reset reward have their own protection (section 6.4).

**GCStorageType:** 0 account, 1 character, 2 mobile, 3 personal store. Every live bag with BagUseType 2 uses 1. The other values are not verified.

**GCRewardType** is the source label of the Gremory entry. Live bags use 1 for Chaos Castle, 2 for Blood Castle, 13 for Devil Square, 14 for Imperial Fortress and 17 for Scramble rewards. Copy the value from an existing bag of the same kind.

**Mix rewards.** While the player has a mix window open that takes rewards into the mix box (Chaos Machine, Chaos Card, Lord Mix, Arka War exchange), BagUseType 0 and 1 rewards go into the mix box instead. BagUseType 2 rewards still go to the Gremory case (section 6.5).

> Source: delivery bridges in CScriptLoader.cpp (`CommonBagItemDrop`, `InventoryBagItemCreate`, `MonsterBagItemDrop`, `EventBagItemDrop`); `LuaCreateItem`, `LuaInsertItem_GremoryCase` (LuaFunction.cpp); `GetMonsterBagOwner` (NewItemBagSystem.cpp); `GremoryCaseType` (CommonDef.h).

---

## 4. What happens when a bag runs

```
 Bag found? ------------------------------ no  --> FAIL
 BAG_DROP / BAG_INVENTORY / BAG_EVENT
   or pentagram flag, and no player? ----- yes --> FAIL
 IsPentagramForBeginnersDrop != 0 -------- yes --> fixed pentagram + 4 errtels --> SUCCESS
 BagUseRate roll (value / 10,000) -------- fail --> FAIL
 ItemRate roll (value / 10,000) ---------- fail --> MoneyDrop zen at the unit --> SUCCESS
                                                    (no coin, Ruud or book)
 SetItemRate roll (value / 10,000) ------- pass --> SetItemCount random set items --> SUCCESS
                                                    (sections skipped; SetItemCount 0 = FAIL)
 No DropSection at all? ------------------ yes --> coin / Ruud / book only:
                                                    SUCCESS if AddCoin, Ruud or SummonBook is on,
                                                    otherwise FAIL
 For each DropSection with UseMode="-1":
     for each DropAllow the player passes (ALL of them run):
         DropMode 0: every Drop rolls Drop@Rate / 10,000 on its own
         DropMode 1: one Drop is chosen by Drop@Rate weight
             Drop Type 0:  Count picks, each by Item@Rate weight
             Drop Type ≠0: every Item of the Drop once
 Nothing above produced a result? -------- FAIL (no DropAllow passed, Count 0, ...)
 A reward was refused (no room)? --------- FAIL (items already created stay)
 SUCCESS --> AddCoin (no roll), Ruud (GainRate roll), SummonBook (DropRate roll)
```

**SUCCESS** uses up the box, and for a monster it stops the normal drops. **FAIL** keeps the box, and for a monster the normal drops continue.

**SUCCESS that gives nothing.** The run still counts as SUCCESS in these cases. For a box, the box is used up:
- ItemRate failed and `MoneyDrop` is 0;
- a DropAllow passed, but all of its DropMode-0 rolls failed (a failed roll counts as a result);
- the picked item does not exist. The log shows `Wrong Item In Bag (ItemID: N)`, where N = Cat × 512 + Index;
- a Drop has no Item elements, or two or more Items that all have `Rate="0"`;
- a DropMode-1 DropAllow has no Drop elements, or two or more Drops that all have `Rate="0"`;
- a Drop with `Type` other than 0 in a BAG_EVENT bag (event bags drop nothing for these).

**FAIL that is easy to miss.** A Drop whose roll passes but whose `Count` is 0 or missing produces no result. If nothing else in the bag produced one, the run is FAIL.

**Where ground items land**
- Type 0 picks: a random free tile within 2 tiles of the drop position. The drop position is the tile a box was dropped on, the player for a right click or a config reward, and the monster for a monster bag.
- Type ≠ 0 items: within 4 tiles of the player (or of the monster for a monster bag).
- SummonBook: at the player.
- MoneyDrop zen: at the player (or the monster). Zen has no owner.

**Random set items** (the SetItemRate path): level 0, option +4, no excellent options, durability 255, a random ancient tier that is valid for the item. Skill and luck use `AncItemSkillRate` and `AncItemLuckRate` (percent) from `Item\Drop\ItemDropRateControl.ini`. They are delivered like the bag's normal items (BagUseType).

> Source: `NewItemBagSystem::ExecuteItemBag`, `DropFullSection`, `AddCoin`, `Ruud::GiveRuud`, `ItemBagInfo::DropSumonBook` (NewItemBagSystem.cpp/.h), `roll_chance_i` (Util.h), `RandomValue` (RandomValueMgr.h).

---

## 5. Bag file reference

### 5.1 Rules for every bag file

**Skeleton**

```xml
<ItemBag>
  <BagConfig .../>
  <SummonBook .../>
  <AddCoin .../>
  <Ruud .../>
  <DropSection ...>
    <DropAllow ...>
      <Drop ...>
        <Item .../>
      </Drop>
    </DropAllow>
  </DropSection>
</ItemBag>
```

- **Names are case-sensitive**, for elements and for attributes. `bagUseRate` or `<dropSection>` is not read, and the value falls back to its default.
- **Order matters.** The loader finds the first `<DropSection>` and then reads **every** element after it, at the same level, as another DropSection, whatever its name. In the same way, every element after the first `<DropAllow>` in a section is read as a DropAllow, every element after the first `<Drop>` as a Drop, and every element after the first `<Item>` as an Item.
  - Write BagConfig, SummonBook, AddCoin and Ruud **before** the first DropSection. An element after it still works, but it is also read as an empty DropSection, and the startup log then reports a DropSection with UseMode=0.
  - Inside a Drop, write only Item elements. Any other element there is read as an Item, and an Item without Cat and Index is item (0,0), the Kris.
- **Comments** go at the top of the file only. That is the project rule for every XML config. The item bag loader itself skips comments wherever they are, so the five live files with comments between elements still load correctly (appendix K20).
- **Missing, empty or non-numeric** values all read as the attribute's default (tables below). Most defaults are 0, and 0 often means "never" or "nobody". A number must be a plain decimal integer: `"abc"`, `"12abc"` and `"0x10"` are non-numeric. Spaces around the number are allowed.
- **On/off attributes** (`Enable`, `MasterySetItemInclude`) are on only when the value starts with `1`, `t`, `T`, `y` or `Y`. `"2"` is off.
- **`MAX`.** `PlayerMaxLevel` and `PlayerMaxReset` (in AddCoin, Ruud and DropAllow) accept the word `MAX`, in capital letters only.
  - A **missing** max also means MAX.
  - An **empty** or non-numeric max, including `max` in small letters, is **0**: nobody passes the level check, and only players with 0 resets pass the reset check.
  - `0` written on purpose is also 0.
  - MAX for level = the maximum normal + master + majestic level. MAX for resets = the reset system's maximum.
- **Player level** always means the total level: normal + master + majestic.
- If an attribute is written twice, the first one counts.
- `Name` and `DisplayName` attributes are ignored everywhere. Use them as labels.
- Attributes not listed in the tables are not read. Common unread spellings in live files: `Item@MinLevel`/`MaxLevel` (the real names are `ItemMinLevel`/`ItemMaxLevel`), `Item@Sakill`, `PlayerItemMinLevel`/`PlayerItemMaxLevel`, and the element `SUMmmonBook`.

**Rate units in item bags**

| Field | Kind | Unit | Example |
|---|---|---|---|
| `BagUseRate`, `ItemRate`, `SetItemRate` | Absolute chance | per 10,000 | 10000 = always, 2500 = 25%, 0 = never |
| `Drop@Rate` with DropMode 0 | Absolute chance, each Drop rolled on its own | per 10,000 | 2500 = 25% |
| `Drop@Rate` with DropMode 1 | Relative weight between the Drops of one DropAllow | weight, capped at 10,000 | 9000 and 1000 give 90% and 10% |
| `Item@Rate` | Relative weight between the Items of one Drop | weight, default 1, capped at 10,000 | 7000 and 3000 give 70% and 30% |
| `SummonBook@DropRate` | Absolute chance | **per 10,000** (not per 1,000,000) | 3000 = 30%; 300000 = 100% |
| `Ruud@GainRate` | Absolute chance | per 10,000 | 100 = 1% |
| `AncItemSkillRate`, `AncItemLuckRate` (INI, random set items) | Absolute chance | percent | 40 = 40% |
| `MoneyDrop` | Amount | zen | |
| `Duration` | Time | seconds, 0 = permanent | 86400 = 1 day |

- **Absolute chance:** a value of 10,000 or more always succeeds; 0 or less never does.
- **Relative weight:** chance = weight ÷ sum of all weights. A single entry is always chosen, even with weight 0. With two or more entries, weight 0 is never chosen. A weight above 10,000 counts as 10,000.
- Item bags use **no** per-1,000,000 unit at all.

### 5.2 `<ItemBag>` and `<BagConfig>`

`<ItemBag>` is the root. Without it every value is 0, so BagUseRate is 0 and the bag never runs.

| Attribute | Type | Missing / empty = | Unit, range | Meaning |
|---|---|---|---|---|
| `BagUseRate` | integer | 0 = **never runs** | per 10,000 | Chance that the bag runs at all. Rolled first. Fail = FAIL. |
| `ItemRate` | integer | 0 = **zen only** | per 10,000 | Chance of items. Fail = MoneyDrop zen and SUCCESS, with no coin, Ruud or book. A box with ItemRate 0 is always used up for zen. |
| `MoneyDrop` | integer | 0 | zen | Zen dropped when ItemRate fails. 0 = nothing. |
| `SetItemRate` | integer | 0 | per 10,000 | Chance of random set items **instead of** the sections. Also works in event bags. |
| `SetItemCount` | integer | 0 | items | Number of random set items. 0 with a passing SetItemRate = FAIL. |
| `MasterySetItemInclude` | on/off | off | | Include mastery sets in the random set pick. The exact effect is not verified. |
| `IsPentagramForBeginnersDrop` | integer | 0 | 0 / non-zero | Non-zero: before anything else, drop the fixed beginner pentagram 12,215 (random element) and four errtels on the ground, then SUCCESS. Only for bags run for a player, never in monster bags. |
| `BagUseEffect` | integer | 0 | | Only on the pentagram path: 0 = firework effect, any other value = none. |
| `BagUseType` | integer | 0 | 0, 1, 2 | Where the items go (section 3.2). Monster bags ignore it. |
| `GCStorageType` | integer | 0 | 0-3 | Gremory case tab when BagUseType = 2 (section 3.2). |
| `GCRewardType` | integer | 0 | | Gremory source label when BagUseType = 2. |
| `PartyDropRate` | integer | 0 | | Rolled, but does nothing. |
| `PartyOneDropOnly`, `PartyShareType`, `Name` | | | | Not used. |

### 5.3 `<SummonBook>`, `<AddCoin>` and `<Ruud>`

These three pay out only after a SUCCESS from the sections or from the SetItem path. They do not pay after a failed ItemRate roll. In a bag **without any DropSection**, an enabled AddCoin, a Ruud GainRate above 0 or an enabled SummonBook makes the run SUCCESS on its own. Such a bag logs a startup warning that it has no DropSection. For a coin, Ruud or book bag that warning is expected.

**`<SummonBook>`**

| Attribute | Missing / empty = | Meaning |
|---|---|---|
| `Enable` | off | On/off |
| `DropRate` | 0 | Chance, **per 10,000** |
| `ItemCat`, `ItemIndex` | 0 | The item. It is fixed. The description file's "random 217-221" is wrong. |

The book drops on the ground at the player, owner-protected.

**`<AddCoin>`**: paid on every SUCCESS, without a roll, when the player is inside the range.

| Attribute | Missing / empty = | Meaning |
|---|---|---|
| `Enable` | off | On/off |
| `CoinType` | 0 | 0 = WCoin, 1 = Goblin points. Any other value gives nothing. |
| `CoinValue` | 0 | Amount |
| `PlayerMinLevel` | 0 | Minimum total level |
| `PlayerMaxLevel` | missing = MAX, empty = 0 | Maximum total level (section 5.1) |
| `PlayerMinReset` | 0 | Minimum resets |
| `PlayerMaxReset` | missing = MAX, empty = 0 | Maximum resets |

**`<Ruud>`**: rolled on every SUCCESS when the player is inside the range.

| Attribute | Missing / empty = | Meaning |
|---|---|---|
| `GainRate` | 0 | Chance, per 10,000 |
| `MinValue`, `MaxValue` | 0 | Ruud amount, random between them (both included) |
| `PlayerMinLevel`, `PlayerMaxLevel`, `PlayerMinReset`, `PlayerMaxReset` | as AddCoin | Same range rules as AddCoin |

### 5.4 `<DropSection>`

| Attribute | Type | Missing / empty = | Meaning |
|---|---|---|---|
| `UseMode` | integer | 0 | **Only `-1` runs.** Every other value, missing included, is skipped. The startup log names each such file. |
| `DropMode` | integer | 0 | 0 = every Drop is rolled on its own (absolute, per 10,000). 1 = exactly one Drop is chosen by weight. Any other value acts as 0. |
| `DisplayName` | | | Ignored |

All sections with `UseMode="-1"` run, one after the other. The PlayTime bags use two sections to give two items.

### 5.5 `<DropAllow>`

A DropAllow says who gets its Drops. **Every** DropAllow the player passes runs; there is no weighted choice between them. If level or reset tiers overlap, a player in two tiers gets both rewards. If no DropAllow in the bag passes, the run is FAIL.

| Attribute | Type | Missing / empty = | Meaning |
|---|---|---|---|
| Class flags (table below) | integer | 0 = class **excluded** | Non-zero lets the class (all its evolutions) pass. |
| `PlayerMinLevel` | integer | 0 | Minimum total level |
| `PlayerMaxLevel` | integer or `MAX` | missing = MAX, empty = 0 | Maximum total level |
| `PlayerMinReset` | integer | 0 | Minimum resets |
| `PlayerMaxReset` | integer or `MAX` | missing = MAX, empty = 0 | Maximum resets |
| `MapNumber` | integer | **0 = Lorencia only** | -1 = any map. Any other number = only that map. |

| Flag | Class | Flag | Class |
|---|---|---|---|
| `DW` | Dark Wizard | `GL` | Grow Lancer |
| `DK` | Dark Knight | `RW` | Rune Wizard |
| `ELF` | Fairy Elf | `SLA` or `SL` | Slayer |
| `MG` | Magic Gladiator | `GC` | Gun Crusher |
| `DL` | Dark Lord | `LW` | Light (White) Wizard |
| `SUM` or `SU` | Summoner | `LM` | Lemuria Mage |
| `RF` | Rage Fighter | `IK` | Illusion Knight |
| `AC` or `ALC` | Alchemist | `CRU` | Crusader (read only on builds where GS_VERSION > 8) |

If both spellings are written, `SUM`, `SLA` and `AC` win over `SU`, `SL` and `ALC`.

### 5.6 `<Drop>`

| Attribute | Type | Missing / empty = | Meaning |
|---|---|---|---|
| `Rate` | integer | 0 | DropMode 0: chance per 10,000. DropMode 1: relative weight. |
| `Type` | integer | 0 | 0 = pick `Count` items by Item@Rate weight. Non-zero = create every Item of the Drop once. BAG_EVENT bags create nothing for non-zero. |
| `Count` | integer | **0 = nothing** | Number of picks for Type 0. The same Item can be picked more than once. |

### 5.7 `<Item>`

For Skill, Luck, Option, Exc, SetItem, SocketCount and ElementalItem, the full value tables are in the [drop guide, section 6](Monster-Drop-System.md#6-item-property-values-reference), column "Item bag". The summary below matches it.

| Attribute | Type | Missing / empty = | Meaning |
|---|---|---|---|
| `Cat`, `Index` | integer | 0 | The item from `Item\ItemList.xml`. Missing gives item (0,0), the Kris. An item that does not exist is reported at startup and gives nothing when picked. |
| `ItemMinLevel`, `ItemMaxLevel` | integer | 0 | Item level, random between them (both included). |
| `Skill` | integer | 0 | 1 = always. -1 = random, about 2 in 3. Other values = none. |
| `Luck` | integer | 0 | 1 = always. -1 = `ExcItemLuckRate` % for excellent items, else `ItemLuckRate` % (ItemDropRateControl.ini). Other values = none. |
| `Option` | integer | 0 | 1-7 = +4 to +28. -1 = a 3-in-4 chance of a random option +0 to +28. Other values = none. |
| `Exc` | text | "" = none | `""` or `"-1"` none; `"-2"` random count; `"-3;N"` exactly N random; `"-10"` none and no legendary bonus; `"id;id;..."` exactly these options. |
| `SetItem` | integer | 0 | 1 = random ancient tier valid for the item. 5, 6, 9, 10, 13, 14, 20, 24, 36, 40, 44 = that value. Other values = none. |
| `SocketCount` | integer | 0 | 0 none. N = empty sockets (socket items and pentagrams). -2 = random 1 to 5. |
| `ElementalItem` | integer | **-1** | Errtels and mithril: -1 random, 1-5 fixed. Pentagrams: see the drop guide. |
| `Durability` | integer | 0 | Written as is. 0 is meant as "automatic" (not verified on every path). |
| `Duration` | integer | 0 | Item lifetime in seconds. 0 = permanent. |
| `ErrtelRank` | integer | 0 | Errtel option ranks. The description file says the default is 1; it is 0. BAG_EVENT bags always create rank 0 (appendix K24). |
| `MuunEvolutionItemCat`, `MuunEvolutionItemIndex` | integer | -1 | Target Muun of the evolution stones 16,211 and 16,510. |
| `Rate` | integer | **1** | Relative weight inside the Drop, capped at 10,000. |
| `Sort` | | | Read, never used. Old files used it to mean "Cat is a set number"; the server does not support that (appendix K9). |
| `Name` | | | Ignored |

The jewels 12,15 (Chaos), 14,13 (Bless), 14,14 (Soul), 14,16 (Life) and 14,22 (Creation) always come out plain: level 0, no options, whatever the Item says.

> Source: `NewItemBagSystem::AddItemBag` (attribute parsing, startup checks), `DropAllow::IsAllowed` (NewItemBagSystem.h), `GetAttributeInt` (XmlUtils.h), `get_value_int` / `get_value_bool` (Game/pugixml.cpp), `CommonBagItemDrop` and siblings (ItemBagScript.lua).

---

## 6. Who runs bags

### 6.1 Monster death

How a monster reaches its bag, and what happens before and after, is described in the [drop guide, section 1](Monster-Drop-System.md#1-overview-what-happens-when-a-monster-dies) (step 4). In short: the key is the monster class plus the bag number from its spawn config. SUCCESS stops the normal drops; FAIL lets them continue. Monsters whose AI has its own drop routine (for example the Tormented Square Chaos Goblins) never reach the bag.

**Spawn configs with an `ItemBag` attribute**

| Event | File |
|---|---|
| Crywolf | `Event\Crywolf\CryWolf.xml` |
| Castle Siege | `Event\CastleSiege\CastleSiege.xml` |
| Castle Deep | `Event\CastleDeep\CastleDeep.xml` |
| Tormented Square | `Event\TormentedSquare\TormentedSquare.xml` |
| Doppelganger | `Event\Doppelganger\DoppelgangerMonsterSetting.xml` |
| Instanced Dungeon | `Event\DungeonInstance\DungeonInstance_Monsrer_List.xml` |
| Imperial Fortress | `Event\ImperialFortress\` spawn rows |
| Invasions | `Event\InvasionMonsters.xml` |
| Kanturu | `Event\Kanturu\Kanturu.xml` |

Rules for the spawn `ItemBag`:
- **Missing, empty or non-numeric means "no bag".** Then only the bag registered for the monster class applies. No log line is written for this, except for invasion rows: a legacy bag name there is logged once per name.
- Kanturu accepts the legacy names `Maya Hand` and `Nightmare` as "no bag", so the boss bags 319, 320 and 321 (registered by class) run. Other names are logged.
- A number is a BagID. Write the number of a **BAG_MONSTER** bag. A number that points at a Drop or Inventory bag fails (no player), and the normal drops run.
- **Do not write `0`.** It is bag 000 (the Luck Box). Leave the attribute out, or write `-2`.

### 6.2 Item use: right click versus dropping the box on the ground

|  | Right click (inventory or event inventory) | Drop on the ground (main inventory) | Drop from the event inventory |
|---|---|---|---|
| Key | box item + level | box item + level | box item + level |
| Check before the bag runs | A free **4×4 area in the main inventory**. Otherwise the client is told "inventory full" and nothing runs. No other window (trade, shop, NPC) may be open. | none | none |
| Ground rewards land at | the player | the tile the box was dropped on | that tile |
| On SUCCESS | One box is used. A stack of box-type items loses one; any other registered item is removed from its slot. The client shows the first new item; when the reward went to the ground, it shows the box. | One box is used. Dropping a stack runs the bag once and takes one box from the stack. | The box is removed. |
| On FAIL | The box is kept. The client is told the box could not be opened. | The box goes on as a normal drop: it lands on the ground if the item may be dropped, otherwise it stays in the inventory. | The box goes on as a normal event-inventory drop. |

- The box is used up **only after a SUCCESS** (section 4).
- With BagUseType 1 and not enough room:
  - right click: the 4×4 check usually stops the open first. If the 4×4 area is free but the reward still does not fit, the run is FAIL and the box is kept;
  - drop: the run is FAIL, and the box falls on the ground as a normal item.
- A few items have their own code and never reach the bag system when dropped, for example the Sealed Gold and Silver Boxes (14,121 and 14,122).

### 6.3 Events and mixes with a fixed EventID

These systems call the bag with an EventID that is fixed in the code. The registry decides which bag that EventID reaches. These callers give no position: ground rewards land at the player. If there is no player, the bag fails quietly.

| System | EventID | Live bag | Live delivery |
|---|---|---|---|
| Devil Square, rank 1-5 | 1-5 | 602-606 | Gremory case |
| Blood Castle 1-7 | 6-12 | 607-613 | Gremory case |
| Chaos Castle 1-7 | 14, 49-54 | 614, 645-650 | Gremory case |
| Illusion Temple Renewal 1-6 | 34-39 | 632-637 | ground at the player. Only on the event's item-bag reward branch; whether that branch is active is not verified. |
| Scramble word, level 1-2 | 400, 401 | 675, 676 | Gremory case |
| Maple Leaf mix | 82 | 664 | mix box |
| Cherry Blossom mix | 13, 21, 47 | 665, 666, 667 | mix box (section 6.5) |
| Chaos Card mix | 1000-1003 | 700-702 (broken, section 6.5) | mix box |
| Siege Lord mix | 1004 | 703 | mix box |

**Registered EventIDs that no code calls.** These bags never run today: 601 (EventID 0), 615-617 (16-18, Santa), 618-619 (19-20), 620-622 (22-24), 623 (25), 625-631 (27-33), 638-644 (40-46), 651-663 (55-58, 70-81), 668-672 (150-151, 77-79), 673-674 (300-301, reset), 677-686 (500-613), 687 (700). A Lua script could still run them by BagID; that was not checked. Any of them can be used by BagID from a config (section 6.4).

### 6.4 Systems that take a BagID from their config

These configs want a **BagID**: the file number. Never an EventID. Ground rewards land at the player. For a new reward bag, register it as BAG_EVENT with an EventID that no code uses, or as BAG_INVENTORY with `MakeItemID(0,0)`. The type decides the delivery (section 3.1).

| System | File and attribute | Live value | Notes |
|---|---|---|---|
| PlayTime | `Event\PlayTime.xml`, `Round@ItemBagID` | 688-697 | Bags give 2-3 items each with BagUseType 1. A round cannot be claimed twice, even when the first claim delivered only part of the reward. Players should have room for every item. Round 7 uses the wrong bag (appendix K3). |
| Reset reward | `ResetSystem.xml`, `Reset@RewardBagID` and `Reward@RewardBagID` | 60 | Runs only when the reset reward is switched on. The bag runs during the reset, so it sees the reset count **before** this reset. If the reward fails (for example a full inventory with BagUseType 1), the reset still completes; the server logs the failure and tells the player. Appendix K4. |
| Evolution quest | `Quest\QuestEvolutionItemReward.xml`, `ItemBagID` | 800-814 | Delivered to the ground (BagUseType missing, appendix K7). |
| Moss Merchant | `Shops\MossMerchantSection.xml`, `ItemBag` | 200-210 | Special pick: **one** item from all Items of all DropAllows the player passes, by Item@Rate weight. Drop Rate, Type and Count, DropMode, SetItemRate and the pentagram flag are ignored. BagUseRate and ItemRate still apply, so keep ItemRate at 10000: a failed ItemRate roll is a success, and the player pays for zen. The price is taken only after a success. |
| Imperial Fortress | `Event\ImperialFortress\ImperialFortress.xml`, `Reward@RewardBagID` | 698 for every day | |
| Doppelganger chests | `Event\Doppelganger\DoppelgangerLevel.xml`, `SilverChest`, `GoldenChest` | 781-790 | Non-numeric values are logged and the chest is off. `-2` = off. Golden Chest content: appendix K9. |
| Instanced Dungeon | `Event\Dungeon\EventDungeonLevel.xml`, `ItemBag`, `BossItemBag` | bag names (broken) | Missing, empty or non-numeric = no reward. No log line is written. Appendix K6. |
| Tormented Square ranking | `Event\TormentedSquare\EventTormentedSquareRanking.xml`, `ItemBag` (falls back to `Reward`) | -1 | -1 = off |
| Duel | `DuelSettings.xml`, `WinnerRewardItemBagID`, `LooserRewardItemBagID`, `ParticipantRewardItemBagID` | not written | -1 or missing = off. The file has `RewardItemBagID`, which is not read (appendix K5). |
| Santa Claus gift | `Event\Event.ini`, `[SantaVillage] SantaClausItemBag` | empty | Empty, missing or non-numeric = -2 = no bag. Write the number, for example 615. The event is off (appendix K16). |
| Nix's Lake extra reward | `Event\Nix\Nix.xml`, `AdditionalRewardBagID` | -1 | -1 = off. **Missing = 0 = bag 000.** Keep -1 written. |
| God of Darkness extra reward | `Event\GodOfDarkness\GodOfDarkness.xml`, `AdditionalRewardBagID` | -1 | Same as Nix. Given to the top attacker; no top attacker = nothing. |
| Blessing Box | `Event\BlessingBox.xml`, `Monster@ItemBagID` | 900 (no such BagID) | Appendix K13. The feature is off. |
| Arka War trophy exchange | `Event\ArkaWar\ArkaWar.xml`, `Trophy@ItemBag` | names (all rows off) | Numeric BagID only; a name disables the row with a log line. Reward goes into the mix box. Appendix K12. |
| Last Man Standing | `Event\LastManStanding\LastManStanding.xml`, `LooserEventBagID`, `WinnerEventBagID` | 1000, 1050 | **Not read.** The event gives no bag reward. |
| World Boss | `Event\Event.ini`, `[WorldBoss] ItemBag` | `PVP World Boss` | Read but never used. |
| Monster Soul | Monster Soul config, `ItemBag`, `RandomItemBag` | | Loaded but never passed to the bag system. How the Monster Soul reward works is not verified. |
| Dungeon and Lost Tower race | `Event\Event.ini`, `Reward` | | Not read. The race reward bag cannot be configured; what the race gives today is not verified. |

### 6.5 Mixes

**Common rules for mixes whose reward comes from a bag** (Chaos Card, Siege Lord, Maple Leaf, Cherry Blossom, Arka War booty):
- The Chaos Card, Maple Leaf and Cherry Blossom mixes need at least one free inventory slot before they start.
- On a successful mix roll the mix box is emptied, then the bag runs. The reward is put into the mix box.
- The reward must also fit in the inventory. If it does not, the run fails.
- **If the bag fails, the materials go back into the mix box** and the client gets a normal mix failure.
- Mix reward bags need `ItemRate="10000"` and BagUseType 0 or 1. A zen-only result or a Gremory reward gives the client no mix result, so the mix window stays locked. A zen-only result is a SUCCESS, so the materials are used up.

**Chaos Card mix (state of the live registry)**

| Card in the mix box | EventID | Registry today | Result today |
|---|---|---|---|
| Chaos Card (14,54) | 1000 | bag 700, which loads `700 - Event_LastManStanding_Looser_Reward.xml` (usually) | That file has a Drop with Count 0: the bag fails and the materials come back. |
| Gold Chaos Card (14,92) | 1001 | 701 `Mix_ChaosCard_Gold_Reward` | correct |
| Rare Chaos Card (14,93) | 1002 | 702 `Mix_ChaosCard_Mini_Reward` | **wrong reward** |
| Mini Chaos Card (14,95) | 1003 | not registered | fails, the materials come back |
| Siege Lord mix | 1004 | 703 `Mix_ChaosCard_Rare_Reward` | **wrong reward** |

The fix is a registry change (appendix K2).

**Cherry Blossom mix**

The mix box must hold branches of one colour only, at least one full stack in total. Each colour runs its own bag:

| Branch in the mix box | EventID | Bag (file name) |
|---|---|---|
| White Cherry Blossom Branch (14,88) | 47 | 667 `Mix_Cherry_Blossom_White_Reward` |
| Red Cherry Blossom Branch (14,89) | 13 | 665 `Mix_Cherry_Blossom_Red_Reward` |
| Golden Cherry Blossom Branch (14,90) | 21 | 666 `Mix_Cherry_Blossom_Gold_Reward` |

**Maple Leaf mix:** EventID 82, bag 664. **Siege Lord mix:** EventID 1004, see the Chaos Card table. **Arka War booty:** the BagID from `Trophy@ItemBag` (section 6.4).

### 6.6 Lua script functions

For script authors:
- `ItemDrop(aIndex, map, x, y, BagID)` runs the bag as a BAG_DROP bag at (x, y) on the player's **current** map. The map argument is ignored.
- `ItemGive(aIndex, BagID)` runs the bag by BagID for the player. It returns 1 whether or not the bag ran.

> Source: `Monster::DropItem` (MonsterAggro.cpp), event loaders (`CastleSiege.cpp`, `Crywolf.cpp`, `CastleDeep.cpp`, `TormentedSquare.cpp`, `Doppelganger.cpp`, `Dungeon.cpp`, `Invasion.cpp`, `ResolveKanturuItemBagId` in Kanturu.cpp, `ArkaWar.cpp`), `Player::OpenBoxRequest` (PlayerCharacter.cpp), item drop (Player.cpp, EventInventory.cpp), `MixHandler.cpp` (Chaos Card, Cherry Blossom, Maple Leaf, Siege Lord, Arka War), `RunMossItemBag`, `PlayTimeEvent.cpp`, `ResetSystemMgr.cpp`, `DuelMgr.cpp`, `MainApp.cpp`, `LuaItemDrop` / `LuaItemGive` (LuaFunction.cpp).

---

## 7. Worked examples

The BagIDs 816-818, EventID 1101 and the box items below are examples only. Before you use a number, check that it is free in `ItemBagScript.lua` **and** in `ItemBags\`, and that the box item has no other registration.

### 7.1 A simple ground drop box

Registry line, in the `BAG_DROP` block of `LoadItemBag()`:

```lua
AddItemBag(BAG_DROP, 816, MakeItemID(14,11), 4)
```

File `ItemBags\816 - Item_(14,11,4)_Example_Box.xml`:

```xml
<ItemBag>
  <BagConfig BagUseRate="10000" ItemRate="10000" MoneyDrop="0" SetItemRate="0" SetItemCount="0" MasterySetItemInclude="0" IsPentagramForBeginnersDrop="0" BagUseEffect="-1" BagUseType="0" GCStorageType="0" GCRewardType="0"/>
  <DropSection UseMode="-1" DropMode="1">
    <DropAllow DW="1" DK="1" ELF="1" MG="1" DL="1" SU="1" RF="1" GL="1" RW="1" SLA="1" GC="1" LW="1" LM="1" IK="1" AC="1" CRU="1" PlayerMinLevel="1" PlayerMaxLevel="MAX" PlayerMinReset="0" PlayerMaxReset="MAX" MapNumber="-1">
      <Drop Rate="9000" Type="0" Count="1"><Item Cat="14" Index="13" Rate="1"/></Drop>
      <Drop Rate="1000" Type="0" Count="1"><Item Cat="14" Index="14" Rate="1"/></Drop>
    </DropAllow>
  </DropSection>
</ItemBag>
```

**Result.** One jewel per box: Jewel of Bless 90% (9000 out of 10000), Jewel of Soul 10%. Dropped on the ground, the jewel lands near the tile the box was dropped on. Opened by right click, it lands near the player, and the player needs a free 4×4 area. Every class, every level, every map passes, so the box is always used up.

### 7.2 An inventory reward box

```lua
AddItemBag(BAG_INVENTORY, 817, MakeItemID(14,445), 1)
```

File `ItemBags\817 - Item_(14,445,1)_Example_Chest.xml`:

```xml
<ItemBag>
  <BagConfig BagUseRate="10000" ItemRate="10000" MoneyDrop="0" SetItemRate="0" SetItemCount="0" MasterySetItemInclude="0" IsPentagramForBeginnersDrop="0" BagUseEffect="-1" BagUseType="1" GCStorageType="0" GCRewardType="0"/>
  <DropSection UseMode="-1" DropMode="0">
    <DropAllow DW="1" DK="1" ELF="1" MG="1" DL="1" SU="1" RF="1" GL="1" RW="1" SLA="1" GC="1" LW="1" LM="1" IK="1" AC="1" CRU="1" PlayerMinLevel="1" PlayerMaxLevel="MAX" PlayerMinReset="0" PlayerMaxReset="MAX" MapNumber="-1">
      <Drop Rate="10000" Type="0" Count="1">
        <Item Cat="14" Index="13" Rate="7000"/>
        <Item Cat="0" Index="0" ItemMinLevel="7" ItemMaxLevel="9" Skill="1" Luck="-1" Option="-1" Exc="-2" Rate="3000"/>
      </Drop>
    </DropAllow>
  </DropSection>
</ItemBag>
```

**Result.** One item per open, straight into the inventory: Jewel of Bless (70%) or Kris +7 to +9 with skill, random luck, random option and random excellent options (30%).
- `BagUseType="1"` is what sends it to the inventory. Without it the item falls at the player's feet.
- With a full inventory the open fails and the box is kept.
- Keep one item per open (section 3.2).

### 7.3 A reward limited by resets, used from a config

A reset reward with two reset tiers. The bag is found by BagID, so it is registered as BAG_EVENT with an EventID that no code uses.

```lua
AddItemBag(BAG_EVENT, 818, 1101, 0)
```

File `ItemBags\818 - Event_Example_Reset_Reward.xml`:

```xml
<ItemBag>
  <BagConfig BagUseRate="10000" ItemRate="10000" MoneyDrop="0" SetItemRate="0" SetItemCount="0" MasterySetItemInclude="0" IsPentagramForBeginnersDrop="0" BagUseEffect="-1" BagUseType="1" GCStorageType="0" GCRewardType="0"/>
  <DropSection UseMode="-1" DropMode="0">
    <DropAllow DW="1" DK="1" ELF="1" MG="1" DL="1" SU="1" RF="1" GL="1" RW="1" SLA="1" GC="1" LW="1" LM="1" IK="1" AC="1" CRU="1" PlayerMinLevel="1" PlayerMaxLevel="MAX" PlayerMinReset="0" PlayerMaxReset="9" MapNumber="-1">
      <Drop Rate="10000" Type="0" Count="1"><Item Cat="14" Index="13" Rate="1"/></Drop>
    </DropAllow>
    <DropAllow DW="1" DK="1" ELF="1" MG="1" DL="1" SU="1" RF="1" GL="1" RW="1" SLA="1" GC="1" LW="1" LM="1" IK="1" AC="1" CRU="1" PlayerMinLevel="1" PlayerMaxLevel="MAX" PlayerMinReset="10" PlayerMaxReset="MAX" MapNumber="-1">
      <Drop Rate="10000" Type="0" Count="1"><Item Cat="14" Index="14" Rate="1"/></Drop>
    </DropAllow>
  </DropSection>
</ItemBag>
```

Then in `ResetSystem.xml` write `RewardBagID="818"` on the rows that should give it (the BagID, not the EventID 1101).

**Result.**
- Players with 0-9 resets get a Jewel of Bless; players with 10 or more get a Jewel of Soul.
- The tiers do not overlap (9 / 10), so nobody gets both.
- The bag runs during the reset and sees the reset count **before** this reset.
- This example filters only by resets: the level is not checked here (1 to MAX).
- With a full inventory the reward is not delivered; the reset still completes, the failure is logged and the player is told.

### 7.4 A common broken bag and its fix

A registered BAG_INVENTORY box with this file:

```xml
<ItemBag>
  <BagConfig BagUseRate="10000" BagUseType="1"/>
  <DropSection>
    <DropAllow DW="1" DK="1" ELF="1" MG="1" DL="1" SU="1" RF="1" GL="1" RW="1" SLA="1" GC="1" LW="1" LM="1" IK="1" AC="1" PlayerMinLevel="1" PlayerMaxLevel="max">
      <Drop Rate="10000">
        <Item Cat="14" Index="13" MinLevel="0" MaxLevel="0"/>
      </Drop>
    </DropAllow>
  </DropSection>
  <AddCoin Enable="1" CoinType="0" CoinValue="10"/>
</ItemBag>
```

**What the player sees:** the box disappears and nothing arrives.

| # | Problem | Effect |
|---|---|---|
| 1 | `ItemRate` missing | 0: the ItemRate roll always fails, so every open gives MoneyDrop zen (0, so nothing) and counts as SUCCESS. The box is used up. Nothing below is even reached. |
| 2 | `UseMode` missing on the DropSection | The section never runs (startup error line). |
| 3 | `PlayerMaxLevel="max"` | Small letters: read as 0, nobody passes. |
| 4 | `MapNumber` missing | Lorencia only. |
| 5 | `CRU` missing | Crusader never passes. |
| 6 | `Count` missing on the Drop | 0 picks: nothing. |
| 7 | `MinLevel`/`MaxLevel` on the Item | Not read (harmless here: level 0). |
| 8 | `AddCoin` after the DropSection | Still works, but is also read as an empty extra DropSection (a second startup error line). |

**Fixed:**

```xml
<ItemBag>
  <BagConfig BagUseRate="10000" ItemRate="10000" MoneyDrop="0" BagUseType="1"/>
  <AddCoin Enable="1" CoinType="0" CoinValue="10" PlayerMinLevel="1" PlayerMaxLevel="MAX" PlayerMinReset="0" PlayerMaxReset="MAX"/>
  <DropSection UseMode="-1" DropMode="0">
    <DropAllow DW="1" DK="1" ELF="1" MG="1" DL="1" SU="1" RF="1" GL="1" RW="1" SLA="1" GC="1" LW="1" LM="1" IK="1" AC="1" CRU="1" PlayerMinLevel="1" PlayerMaxLevel="MAX" PlayerMinReset="0" PlayerMaxReset="MAX" MapNumber="-1">
      <Drop Rate="10000" Type="0" Count="1">
        <Item Cat="14" Index="13" ItemMinLevel="0" ItemMaxLevel="0" Rate="1"/>
      </Drop>
    </DropAllow>
  </DropSection>
</ItemBag>
```

**Result:** one Jewel of Bless into the inventory and 10 WCoin on every open.

---

## 8. Troubleshooting

### 8.1 Log lines and what they mean

The exact wording of lines added by recent fixes may differ; look for the file name or the BagID.

| Log line | Meaning | What to do |
|---|---|---|
| `Loading ItemBagFile <path>` (log file) | Which file a registration loaded | Check that it is the file you expect (section 2.1). |
| `ItemBag file not found for BagID N` | Registered, but no file starts with that number | Add the file, or fix the BagID in the registry. |
| `<file> file load fail (<reason>)` | XML syntax error; the bag is not registered | Fix the XML (a missing quote or closing tag is typical). |
| `ItemBag file <file>: DropSection has UseMode=N (not -1); ...` | That section never runs. N = 0 is also what an element placed after the first DropSection produces. | Set `UseMode="-1"`, or move the stray element above the first DropSection. |
| `ItemBag file <file>: DropAllow item Cat C Index I is not a known item (ItemList.xml).` | The item does not exist. When picked it gives nothing, and the run still counts as SUCCESS. | Fix Cat/Index using `Item\ItemList.xml`. |
| `ItemBag file <file>: DropSection with DropMode=1 has a DropAllow without any Drop child; ...` | That DropAllow gives nothing, but counts as SUCCESS | Add a Drop, or use DropMode 0. |
| `ItemBag file <file> for BagID N has no DropSection/ItemList template; ...` | No DropSection at all | Expected for coin, Ruud or book bags. Otherwise add the sections. |
| `AddItemBag CRASH for BagID N: ...` | An error while loading that bag; it is not registered | Check the file; report the line to the developers. |
| `getFileByIndex error for ...` | The `ItemBags` folder cannot be read | Check that the folder exists under the data root. |
| `[Lua] ...` or `Lua function 'LoadItemBag' not defined` | The registry failed; some or all bags are missing | Fix the Lua error in `ItemBagScript.lua`. |
| `Wrong Item In Bag (ItemID: N)` | At run time: the picked item does not exist. N = Cat × 512 + Index. | Fix the Item. |
| A warning about a legacy bag name in `Event\InvasionMonsters.xml` (once per name) | Those invasion rows have no bag of their own; only the class bag applies | Write a numeric BagID where a specific bag is wanted (appendix K14). |
| `Kanturu unknown ItemBag '<text>' for monster M.` | A Kanturu name the server does not know | Write a numeric BagID, or remove it. |
| `Kanturu ItemBag N (monster M) has no file in Data\ItemBags; ...` | The Kanturu BagID has no file | Add the file or fix the number. |
| `<file> Trophy row (...) has non-numeric ItemBag '<text>', row disabled` | An Arka War exchange tier is off | Write a numeric BagID (appendix K12). |
| `... DoppelgangerLevel ID n has invalid <attr> item bag '<text>'. ...` | A Doppelganger chest is off | Write a numeric BagID, or `-2` for no chest. |
| `Doppelganger <chest> reward for ground g failed to run item bag N` | The chest bag ran and failed | Check bag N against section 4. |

### 8.2 Symptom → cause → fix

| Symptom | Likely causes | Fix |
|---|---|---|
| A box cannot be opened ("cannot open") | Not registered, or registered with the wrong item or **level**; the file is missing; `BagUseRate` 0 or missing; no DropAllow passes (class flag, level, resets, `MapNumber` missing = Lorencia only); all sections lack `UseMode="-1"`; `Count` missing | Check the registry line and the startup log, then the DropAllow. |
| Right click says "inventory full" | The main inventory has no free 4×4 area. This check runs for every box, also for ground rewards. | Free space. |
| The box disappears and nothing arrives | `ItemRate` below 10000 with `MoneyDrop` 0; DropMode-0 rolls failed (normal for chance boxes); an invalid item (`Wrong Item In Bag`); a Drop without Items; `Type` ≠ 0 in an event bag | Set `ItemRate="10000"`; check rates and items (section 4). |
| The reward lies on the ground instead of in the inventory | `BagUseType` missing (= 0) | `BagUseType="1"` (appendix K7). |
| Wrong items | A second file with the same prefix; an earlier registry line with the same key; a 4-digit BagID; Chaos Card registry (K2); legacy `Sort` items (K9) | Check the `Loading ItemBagFile` line and the registry order. |
| A monster drops only normal items, never its bag | Its AI has its own drop; its spawn `ItemBag` points at a non-monster bag or at `0`; an earlier registry line captures it; no DropAllow passes for the top attacker; `BagUseRate` too low | Use a BAG_MONSTER bag; remove `ItemBag="0"`; check the DropAllow against the top attacker. |
| A monster drops nothing at all | Its bag reported SUCCESS without items (for example all DropMode-0 rolls failed). That also stops the normal drops. | Expected for chance bags; raise the Drop rates if not wanted. |
| Crusader, Alchemist or Illusion Knight never get the reward | `CRU`, `AC`/`ALC` or `IK` missing | Add the flags (appendix K11). |
| Only players with 0 resets get the reward | `PlayerMaxReset` empty, `0`, or `max` in small letters | Write `MAX` or leave it out. |
| Nobody gets the reward | `PlayerMaxLevel` empty, `0` or `max`; `MapNumber` missing | Write `MAX`; write `MapNumber="-1"`. |
| A reward was lost on a full inventory | BagUseType 1 refuses items. Boxes keep the box. Event rewards (hardcoded EventID) are not delivered. The reset reward is not delivered but is logged and reported. | Use BagUseType 2 (Gremory case) for event rewards; keep boxes to one item. |
| A player got part of a reward twice | A multi-item box with BagUseType 1 and too little room: the box was kept, the items that arrived stayed | One item per box. |
| A mix window stays locked after the mix | The reward bag gave zen (`ItemRate` below 10000) or used BagUseType 2 | `ItemRate="10000"`, BagUseType 0 or 1. |
| A mix fails and the materials come back | The reward bag failed: EventID not registered, the bag gives nothing, or the reward does not fit in the inventory | Check the registry (K2) and the bag. |
| A SummonBook drops every time | `DropRate` written as per 1,000,000 | The unit is per 10,000 (appendix K10). |
| A change has no effect | You edited the legacy `Item\ItemBag\` folder or a mirror instead of the runtime data folder; you changed the Lua registry without a script reload; another file with the same prefix is loaded | Edit the runtime files; reload scripts, then item bags; check `Loading ItemBagFile`. |

---

## Appendix: Known issues in the current live data (2026-11-03)

These are data problems: the code cannot fix them. Each row says what to change and where.

**Status legend:**
- **Fix data:** only a data change helps.
- **Logged:** the server reports it at startup, but you must still fix the data.
- **Code handles:** the code already copes; no data change is needed for the described effect.
- **Information:** no action needed, but know about it.

| # | File | Problem | What to change | Status |
|---|---|---|---|---|
| K1 | `Scripts\Item\ItemBagScript.lua`, line `AddItemBag(BAG_INVENTORY, 163, MakeItemID(20,239),0)` | Box of Contract is registered under item 20,239, which is the Ability Upgrade Stone. The Box of Contract (20,392) cannot be opened, and dropping an Ability Upgrade Stone runs bag 163. | `AddItemBag(BAG_INVENTORY, 163, MakeItemID(20,392), 0)` | Fix data |
| K2 | `ItemBagScript.lua` lines 505-508; `ItemBags\700 - *` | Chaos Card mix EventIDs are 1000-1003 (normal, Gold, Rare, Mini) and the Siege Lord mix uses 1004. The registry maps 1000→700, 1001→701, 1002→702, 1004→703 (with Last Man Standing comments), and two files start with `700`. Results in section 6.5. | Give `700 - Mix_ChaosCard_Reward.xml` a free unique prefix NNN. Replace lines 505-508 with: `AddItemBag(BAG_EVENT, NNN, 1000, 0)`, `AddItemBag(BAG_EVENT, 701, 1001, 0)`, `AddItemBag(BAG_EVENT, 703, 1002, 0)` (Rare), `AddItemBag(BAG_EVENT, 702, 1003, 0)` (Mini), `AddItemBag(BAG_EVENT, 704, 1004, 0)` (`704 - Mix_Lord.xml`, after fixing it, see K15 and K11). | Code handles the material loss (materials come back on a failed bag); Fix data for the right rewards |
| K3 | `Event\PlayTime.xml`, `<Round Number="7">` | `ItemBagID="695"` is the round 8 bag. Bag 694 (`Event_PlayTime_Round_7`) is never used. | `ItemBagID="694"` | Fix data |
| K4 | `ResetSystem.xml`, all `<Reset>` and `<Reward>` rows | `RewardBagID="60"`: every reset runs bag 060, the Red Ribbon Box (one item from a list of 47 weapons and armour pieces, into the inventory). The reset bags 673 `ResetSystem_Regular` and 674 `ResetSystem_Milestone` exist but are never used. | If 673/674 hold the intended rewards: `RewardBagID="673"` in the `<Reset>` rows and `"674"` in the `<Reward>` rows. Check their BagUseType first (1 or 2). | Fix data |
| K5 | `DuelSettings.xml` | The file writes `RewardItemBagID="-1"`. The code reads `WinnerRewardItemBagID`, `LooserRewardItemBagID` and `ParticipantRewardItemBagID`. The documented key is dead. No effect while the value is -1. | Rename to the three keys the code reads, each with a BagID or -1. | Fix data |
| K6 | `Event\Dungeon\EventDungeonLevel.xml`, all 200 `<Data>` rows | `ItemBag` and `BossItemBag` hold names (`Instanced Dungeon Silver Chest (1-299)`, `Instanced Dungeon (1-299)`, ...), not numbers. There are no Instanced Dungeon bag files at all. Today no chest and no boss reward is given. | Create the bag files, register them (for example BAG_EVENT with unused EventIDs), and write their numeric BagIDs. | Fix data |
| K7 | 112 bag files registered as BAG_INVENTORY | `BagConfig` has no `BagUseType`, so it is 0 and the rewards fall at the player's feet (including the evolution quest bags 800-814). The client then shows the box icon instead of the reward. Nothing is lost, but other players can loot the reward once the owner protection ends. | Add `BagUseType="1"` to the `BagConfig` of each bag that is registered with `BAG_INVENTORY`. With 1, a full inventory makes the open fail and keeps the box. | Fix data |
| K8 | `ItemBagScript.lua` | Other registry points: (a) files never registered: `172 - Item_(14,134,0)_Package_Box_A.xml`, `624 - Monster_(275)_Kundun.xml`, `704 - Mix_Lord.xml`, and the hidden `700 - Mix_ChaosCard_Reward.xml` (K2); (b) the registered EventIDs that no code calls (section 6.3); (c) `EVENTBAG_BCDS4_MONSTERS` is assigned four times (66-69); (d) line 509 is a broken commented-out line (`BAG_EVENT702`); (e) the comment on `BAG_EVENT` says "no new items can be added". That is wrong: you can add event bags and reach them by BagID (section 6.4). | Clean up when you next edit the file. | Information |
| K9 | `ItemBags\782`-`786` (Doppelganger Golden Chests) | 77 items use the legacy `Sort` meaning (Cat = set number). The code ignores `Sort` and reads Cat/Index literally: 36 entries have Cat above 20 and 12 more do not exist. They give nothing but count as SUCCESS. `Sort=1` rows with a valid Cat drop item (Cat, 0). | Rewrite each Item with the real Cat/Index from `Item\ItemList.xml`. | Logged (items that do not exist) |
| K10 | `ItemBags\638`-`642` (Golden Goblin, Titan, Tantalos, Erohim, Hell Maine) | `SummonBook DropRate` is 300000-600000. The unit is per 10,000, so this means 100%. No code reaches these bags today (section 6.3), so the effect is latent. | 3000-6000 for 30-60%. | Fix data |
| K11 | `ItemBags\602`-`606`, `677`-`686`, `704` | `CRU` is missing on 98 DropAllows in 16 files, so Crusader never gets these rewards. In `677`-`686` (Hide and Seek, Raffle) `AC`/`ALC` and `IK` are also missing. | Add `CRU="1"` to each DropAllow, plus `AC="1" IK="1"` in 677-686. | Fix data |
| K12 | `Event\ArkaWar\ArkaWar.xml`, `TrophySettings/Trophy` | 10 rows use `ItemBag="ArkaWar Booty (N)"`. Names disable the row (logged), and no booty bag files exist. The trophy exchange is dead. | Create the booty bag files, register them, write their numeric BagIDs in `Trophy@ItemBag`. Use `ItemRate="10000"` and BagUseType 0 or 1 (section 6.5). | Logged |
| K13 | `Event\BlessingBox.xml`, `<Monster ItemBagID="900">` | There is no BagID 900. Bag file 699 is registered under **EventID** 900. The feature is off. | `ItemBagID="699"` | Fix data |
| K14 | `Event\InvasionMonsters.xml` | 151 rows have a legacy bag name or an empty `ItemBag`. They load as "no bag" (each name logged once), so only the bag registered for the monster class applies. | Write a numeric BagID where a specific bag is wanted. | Logged |
| K15 | Several bag files | Unread attribute names: `Item@Sakill` in 096-101 (Seed Capsules: skill is always 0); `Item@MinLevel`/`MaxLevel` in 209 and 210 (Moss Merchant: level is always 0); `AddCoin/Ruud@PlayerItemMinLevel`/`PlayerItemMaxLevel` in 700-704; `DropAllow@PlayerItemMinLevel`/`PlayerItemMaxLevel` in 704; element `SUMmmonBook` in 163 (Enable=0). Duplicate attributes in 000 (same values). | Correct the names (`Skill`, `ItemMinLevel`/`ItemMaxLevel`, `PlayerMinLevel`/`PlayerMaxLevel`, `SummonBook`). | Fix data |
| K16 | `Event\Event.ini`, `[SantaVillage] SantaClausItemBag=` | Empty, so the Santa gift gives nothing. The Santa bags 615-617 are registered under EventIDs 16-18, which no code calls. The event is off (`Enabled=0`). | Write a BagID, for example `SantaClausItemBag=615`, before you switch the event on. | Fix data |
| K17 | `Event\Nix\Nix.xml`, `Event\GodOfDarkness\GodOfDarkness.xml` | `AdditionalRewardBagID="-1"` is correct. If the attribute is ever removed, it reads as 0 and bag 000 (the Luck Box) is given. | Keep `-1` written, or write a real BagID. | Information |
| K18 | `LastManStanding.xml`, `Event.ini` `[WorldBoss] ItemBag`, Monster Soul `ItemBag`/`RandomItemBag`, `Event.ini` race `Reward` | Read but not used, or not read at all. These settings do nothing. | None in the data. | Information |
| K19 | `ItemBags\380 - Monster_(275)_Kundun.xml` | The live Kundun bag gives 3 random set items and its Drop is empty. The unregistered `624 - Monster_(275)_Kundun.xml` is a different, unused version. | Check that this is what you want. | Information |
| K20 | `ItemBags\000`, `069`, `103`, `380`, `704` | Comments between elements. The loader ignores them, so the files work. | Move the comments to the top of the file when you next edit them. | Information |
| K21 | Cherry Blossom mix and bags 665-667 | Fixed in the code: each colour runs its own bag (White 667, Red 665, Gold 666; section 6.5). | No data change needed. | Code handles |
| K22 | `ItemBags\602`-`606` (Devil Square rank rewards) | `PlayerMaxReset` is missing on 30 DropAllows. A missing max now means MAX, so all players are rewarded. | None needed (but see K11 for CRU). | Code handles |
| K23 | `Event\Kanturu\Kanturu.xml` | Boss `ItemBag="Maya Hand"` / `"Nightmare"` used to resolve to box bags 059/060. Those names now mean "no bag", so the class bags 319-321 run. | None needed. | Code handles |
| K24 | `ItemBags\### Item Bags System Description ###.txt` | Wrong or missing in the description: SummonBook unit (per 10,000, not per 1,000,000) and item (fixed, not random 217-221); UseMode 0/1 (only -1 runs); DropMode and `Item@Rate` not documented; class check "by evolution" (any non-zero flag allows the whole class); weighted DropAllow (all matching ones run); Luck -1 and Skill -1 "50%" (Luck uses the INI rates, Skill is about 2 in 3); BagUseType "event only" (Drop, Inventory and Event bags); SetItemRate also applies to event bags and skips the sections; Party* and BagUseEffect do nothing; `OptSlotInfo` is never read; ErrtelRank default 1 (it is 0; event bags always create 0); the "Ruud only" recipe (`ItemRate="0"` gives zen only; use `ItemRate="10000"` and no DropSection); missing `MapNumber`, `PlayerMaxLevel`/`PlayerMaxReset` and `UseMode` traps; ItemList path `\Data\Items\` (real: `Item\ItemList.xml`); the headers point to `\Data\Item\ItemBag` (real: `ItemBags`). | Trust this guide over the description file. | Information |
| K25 | 330 bag files | 10,727 Items have no `Rate`, so every Item of those Drops has weight 1 and the pick is uniform. | Write explicit `Rate` values where you want different odds. | Information |
