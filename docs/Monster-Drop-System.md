# Monster Drop System: Administrator Guide

This guide covers what a monster drops when it dies, which runtime file controls each part, and why something does not drop.

- **Runtime data root:** the GameServer's `Data` folder (the GameServer reads `..\Data\...`). Unless a full path is given, every path below is relative to this folder.
- **Verified against the server code on:** 2026-11-03.
- **"Missing"** means the attribute is not written in the file at all.
- **"(since this version)"** marks behaviour that comes from fixes in this release.
- Percentages are rounded to two decimals.
- The "Source" footnotes are for developers. You can ignore them.

## Contents

1. [Overview: what happens when a monster dies](#1-overview-what-happens-when-a-monster-dies)
2. [Rate units cheat sheet](#2-rate-units-cheat-sheet)
3. [ItemDropRateControl.ini](#3-itemdropratecontrolini)
4. [Drop files, one by one](#4-drop-files-one-by-one)
5. [Item bags](#5-item-bags)
6. [Item property values reference](#6-item-property-values-reference)
7. [Troubleshooting: an item does not drop](#7-troubleshooting-an-item-does-not-drop)
8. [Appendix: issues found in the live configuration (2026-11-03)](#appendix-issues-found-in-the-live-configuration-2026-11-03)

---

## 1. Overview: what happens when a monster dies

First the server hands out experience. Then, if the monster is allowed to drop, it runs the steps below in this order. Summoned monsters are never allowed to drop.

1. **Monster AI override.** Some scripted monsters have their own drop routine. If it handles the drop, **nothing else runs**.
2. **Quest drops** (only when there is a top attacker): the Evolution quest drop, then the MU objective quest drop. If either one drops something, **nothing else runs**. This guide does not cover their internals.
3. **Blessing Box monster.** Its event item bag runs, then **nothing else runs**.
4. **Monster item bag.** This is the bag registered for the monster's class, or the bag number the spawn gave the monster. If the bag reports *success*, **nothing else runs**. If it reports *fail*, or there is no bag, the server continues.
5. **No top attacker:** stop here.
6. **Arka War.** If the Arka War event handles the drop, **nothing else runs**.
7. **Extras.** Each extra is rolled on its own, so several can drop on the same kill:
   Mastery Horn Crystal (MU Pass event), `Monster_DropCondition.xml`, `ItemDrop_Realm.xml`, `ItemDrop_Character.xml`, and Apple (`ItemDropRateControl.ini`).
8. **Main cascade.** It picks **exactly one** of: AllMonster, EachMonster, Event, SetItem, Zen, or nothing.

```
 Monster dies (experience is handed out first)
   |
 [1] AI script handles drop? ---------- yes --> STOP
   |
 [2] Quest drop (top attacker)? ------- yes --> STOP
   |
 [3] Blessing Box monster? ------------ yes --> event bag, STOP
   |
 [4] Monster item bag = SUCCESS? ------ yes --> STOP
   |   (FAIL or no bag)
 [5] No top attacker? ----------------- yes --> STOP
   |
 [6] Arka War drop? ------------------- yes --> STOP
   |
 [7] Extras, each rolled separately (all may drop together):
   |     Horn Crystal | DropCondition | Realm | Character | Apple
   |
 [8] Cascade: r = random 0..NoItemRate, first match wins
         r <= AllMonsterItemDropRate  -> AllMonsterBag.xml
         r <= EachMonsterItemDropRate -> EachMonsterMapDrop\*.xml
         r <= EventItemDropRate       -> EventItemMonsterBag.xml (+ Elemental Symbols)
         r <= SetItemDropRate         -> SetItemMonsterBag.xml
         r <= ZenDropRate             -> Zen
         otherwise                    -> nothing
```

| Kind of step | Steps | Behaviour |
|---|---|---|
| Exclusive | AI override, quest drops, Blessing Box, monster item bag (on success), Arka War | Once one of these drops, every later step is skipped. |
| Stacking | Horn Crystal, DropCondition, Realm, Character, Apple | Each is rolled on its own. They do not block each other or the cascade. |
| Cascade | AllMonster, EachMonster, Event, SetItem, Zen | Exactly one tier is chosen per kill. If the chosen tier has no eligible row, or a limit blocks it, **nothing drops**. The server does not fall back to another tier. |

**Drop owner.** The owner is one player: the *top attacker*, meaning the player who did the most damage. Party members do not share ownership. Cascade items (and the Realm and Character extras) drop at the monster's position, and only the owner can pick them up during the looting time. Zen has no owner. For monster classes 709-712 (Chaos Goblins) and 890, the last attacker counts as the top attacker.

**Looting and item lifetime** come from the GameServer common settings INI, section `[Common]`, keys `LootingTime` and `ItemDurationTime`. They do **not** come from `ItemDropRateControl.ini` (see section 3).

**When files are loaded.** All `Item\Drop` files load at GameServer start and through the reload function of the GameServer window. No chat command reloads them.
- A missing `EventItemDrop.ini` or `ItemDropRateControl.ini` stops the server.
- An XML file with a syntax error only writes a log line. Its content is then read as empty or zero, which in practice disables it.
- If an attribute is written twice, the first one counts.
- Comments are ignored by the loader. Keep them in the file header anyway (project convention).

> Source: `Monster::AfterHitCheck` (Monster.cpp ~1336), `Monster::DropItem` (MonsterAggro.cpp:144-208), `ai_summon.cpp:549`, `DropSystem::IsDropAllowed` (DropSystem.cpp:1645-1671), max-attacker rule (Monster.cpp ~1299-1334), `LoadDropSystem` (DropSystem.cpp:209-238), looting time (MainApp.cpp:484-485, WorldClass.cpp:778).

---

## 2. Rate units cheat sheet

The word "Rate" means different things in different files. Look up the file here before you change a number.

**Absolute chance versus relative weight**

- **Absolute chance:** the number is the chance itself. "Rate 10000 out of 1,000,000" means 1%, no matter what the other rows contain.
- **Relative weight:** the number only matters compared with the other rows that are eligible at that moment. The chance of a row is `its weight ÷ sum of all eligible weights`.
  - Something is always picked (if at least one row is eligible).
  - **If only one row is eligible, it drops every time, even with Rate 0.**
  - With two or more eligible rows, a row with weight 0 is never picked.
  - Each weight is capped at the pool size shown in the table. A larger value behaves like the cap.
- **Cumulative thresholds:** each value is a boundary on one shared random number (see section 3).

| File / setting | What "Rate" means | Unit | Worked example |
|---|---|---|---|
| `ItemDropRateControl.ini` tiers | Cumulative thresholds | 1 in (NoItemRate + 1) | `AllMonster=700`, `NoItemRate=8000` gives 701/8001 = 8.76% |
| `ItemDropRateControl.ini` AppleDropRate | Absolute | (value + 1) / 10,001 | 1000 gives 1001/10001 = 10.01% |
| `ItemDropRateControl.ini` Item/Exc/Anc Luck and Skill rates | Absolute | percent | 40 gives 40% |
| `ItemDropRateControl.ini` ZenMultiSpotDropRate | Absolute | per 10,000 | 50 gives 0.5% |
| `AllMonsterBag.xml` Rate | Relative weight | pool 1,000,000 | eligible rows 45000, 45000, 180000: the last one is 180000/270000 = 66.67% of AllMonster-tier drops, so 8.76% × 66.67% = 5.84% per kill |
| `EachMonsterMapDrop\*.xml` Rate | Relative weight | pool 1,000,000 | map 0, monster 3: Small Axe 205740, Short Bow 205740, two Apple rows of 3145 each. Sum 417770. Small Axe = 49.25% of EachMonster-tier drops, so 1.25% × 49.25% = 0.62% per kill |
| `EventItemMonsterBag.xml` Rate and Elemental Symbol `Drop@Rate` | Absolute, summed in file order over eligible rows | per 1,000,000 | 10000 = 1% of Event-tier kills |
| `SetItemMonsterBag.xml` Rate | Relative weight | pool 1,000,000 | same method as AllMonster |
| `ZenDrop.xml` MultiplyChanceRate | Absolute | per 10,000 | 50 = 0.5% |
| `ItemDrop_Realm.xml` / `ItemDrop_Character.xml` Monster@Rate | Absolute, every kill | per 1,000,001 | 100 = about 0.01% per kill |
| `Monster_DropCondition.xml` DropRate | Absolute, every kill | per 1,000,001 | 150000 = about 15% per kill |
| `PentagramItemDropRate.xml` FireDrop...DarknessDrop | Relative weight | pool 10,000 | five rows of 2000 = 20% each |
| `PentagramItemDropRate.xml` OpenRate | Relative weight across **all** Socket rows | | 9610 out of a 10000 total = 96.1% for that row |
| `PentagramItemDropRate.xml` SlotRate1-5 | Relative weight for 1-5 sockets | pool 10,000 | SlotRate1=10000, SlotRate2=4000 gives 71.43% one socket, 28.57% two |
| `SocketItemDropRates.xml` Count1-5 | Relative weight for 1-5 sockets | | 6000/4000/3000/1500/750 gives 39.34%/26.23%/19.67%/9.84%/4.92% |
| Item bag `BagUseRate`, `ItemRate`, `SetItemRate` | Absolute | per 10,000 | 10000 = always; 0 = never |
| Item bag `Drop@Rate` with DropMode 0 | Absolute, each Drop rolled on its own | per 10,000 | 2500 = 25% |
| Item bag `Drop@Rate` with DropMode 1 | Relative weight (one Drop is picked) | | |
| Item bag `Item@Rate` | Relative weight (default 1) | pool 10,000 | 7000 and 3000 give 70% and 30% |
| Item bag `SummonBook@DropRate` | Absolute | **per 10,000** (not per 1,000,000) | 3000 = 30%; 300000 = 100% |
| Item bag `Ruud@GainRate` | Absolute | per 10,000 | 100 = 1% |

**The drop-rate bonus does not change item odds.** VIP drop bonus, `Character\CharacterBonus.xml` DropRate, the excellent option "increase item drop rate" and buffs are all added only to EachMonster weights. Each weight is multiplied by the same factor, `1 + bonus/100`, so every row keeps its share. The cascade decides whether EachMonster drops at all, and inside the tier something drops whenever a row is eligible. So the bonus does not change whether an item drops or which one, except for rows that the bonus pushes past the 1,000,000 cap. AllMonster, Event, SetItem, Realm, Character, DropCondition and item bags get no bonus at all.

> Source: `RandomValue` / `RANDOM_POOL_RATE` (RandomValueMgr.h ~66, 117-152), `roll_chance_i`, `GetMonsterMapItemDrop` (DropSystem.cpp:1871-1949), bonus (CharacterBase.cpp:1782, ~1881). Where the VIP bonus file lives is UNVERIFIED.

---

## 3. ItemDropRateControl.ini

**Path:** `Item\Drop\ItemDropRateControl.ini`. If the file is missing, the server stops.

### The cumulative cascade

On every kill that reaches step 8, the server draws one number `r` from 0 to NoItemRate (both included) and checks the tiers in this fixed order: AllMonster, EachMonster, Event, SetItem, Zen. **The first tier whose value is `>= r` wins.** If no tier matches, nothing drops. The INI's own comment says "greater than", but the code checks "greater than or equal".

- Chance of the first tier: `(AllMonster + 1) / (NoItemRate + 1)`.
- Chance of every later tier: `(its value − largest earlier value) / (NoItemRate + 1)`.
- Chance of nothing: `(NoItemRate − Zen value) / (NoItemRate + 1)`.

**The thresholds must go up in that order.** If a value is not larger than every earlier value, its tier can never fire. Since this version the server logs one error line at startup for each such tier.

A threshold of 0 is not "off" for the first tier: `AllMonsterItemDropRate = 0` still wins when `r = 0`, which is 1 in (NoItemRate + 1). To switch off a later tier, give it the same value as the tier before it. Expect the startup error line for it.

**Live values (wrong):** 700 / 800 / 600 / 650 / 5000 / 8000.

| Tier | Chance |
|---|---|
| AllMonster | 8.76% |
| EachMonster | 1.25% |
| Event | **0%** |
| SetItem | **0%** |
| Zen | 52.49% |
| Nothing | 37.50% |

**Correct example**, with all five tiers alive:

```ini
AllMonsterItemDropRate  = 700    ; 701/8001  = 8.76%
EachMonsterItemDropRate = 800    ; 100/8001  = 1.25%
EventItemDropRate       = 850    ;  50/8001  = 0.62%
SetItemDropRate         = 900    ;  50/8001  = 0.62%
ZenDropRate             = 5000   ; 4100/8001 = 51.24%
NoItemRate              = 8000   ; nothing: 3000/8001 = 37.50%
```

### Keys

All keys are in section `[ItemDropControl]`. A missing key reads as 0.

| Key | Used? | Unit | Meaning |
|---|---|---|---|
| DebugMode | **no** | 0/1 | Read but does nothing. |
| AllMonsterItemDropRate | yes | threshold | Tier 1 of the cascade. |
| EachMonsterItemDropRate | yes | threshold | Tier 2. |
| EventItemDropRate | yes | threshold | Tier 3 (EventItemMonsterBag + Elemental Symbols). |
| SetItemDropRate | yes | threshold | Tier 4. |
| ZenDropRate | yes | threshold | Tier 5. |
| NoItemRate | yes | top of the range | The random number is drawn from 0..NoItemRate. |
| AppleDropRate | yes | (v+1)/10001 | Apple (14,0) extra drop. 0 = off. |
| AppleDropMonsterMaxLevel | yes | level | Apple only from monsters at or below this level. |
| ItemSkillRate / ItemLuckRate | yes | % | `Skill/Luck = -1` on items without excellent options (EachMonster, Realm, Character). |
| ExcItemSkillRate / ExcItemLuckRate | yes | % | `Skill/Luck = -1` on items that got excellent options (EachMonster). ExcItemLuckRate is also used by item bags. |
| AncItemSkillRate / AncItemLuckRate | yes | % | SetItemMonsterBag `Skill/Luck = -1` (even if the item is excellent) and the random set items of item bags. |
| OptionDropMode | yes | 0/1 | How EachMonster and SetItem read `Option` (section 6). Realm, Character and bags ignore it. |
| MasteryEquipmentInGeneralDrop | **no** | 0/1 | Read but does nothing. |
| MasteryEquipmentInLOTDrop | **no** | 0/1 | Read but does nothing. |
| ZenDisappearTime | yes | seconds | How long zen stays on the ground. |
| ItemDisappearTime | **no** | | Does nothing. The real value is `[Common] ItemDurationTime` in the common INI. |
| ItemLootingTime | **no** | | Does nothing. The real value is `[Common] LootingTime` in the common INI. |
| ZenDropMultipler | yes | multiplier | Only used when `ZenDrop.xml` has `Enable="0"` (section 4.6). The formula in the INI comment is wrong. |
| QuestZenMultipler | **no** | | Read but does nothing. |
| ZenMultiSpotDropRate | yes | per 10,000 | Chance of 4 extra zen piles with the same amount. |

**Pitfalls**
- Event and SetItem are dead in the live file (see the appendix).
- The thresholds compare against a single random number. They are not independent chances, and the values do not add up.
- A tier that wins but has no eligible row drops nothing. Lowering EachMonster does not move its share to AllMonster.

> Source: `LoadItemDropRateControl` (DropSystem.cpp:306-350), cascade (DropSystem.cpp:1645-1671), Apple (~1785), zen lifetime (`GetZenLootTime` L1673, WorldClass.cpp:917).

---

## 4. Drop files, one by one

The rule below applies to every file in this section unless the file's own table says otherwise.

**Numeric attributes that are missing read as 0, not as "any".** The only value that switches a filter off is **-1**. So a missing `...MaxLevel` or `...MaxReset` means "at most 0": the row is skipped for almost every monster or player.

**"Player level"** always means the top attacker's total level: normal level plus master level plus majestic level.

### 4.1 EventItemDrop.ini

**Purpose.** On/off switches for the event types used in `EventItemMonsterBag.xml`.
**Path:** `Item\Drop\EventItemDrop.ini`. If the file is missing, the server stops. A missing key reads as 0 (off).

| EventType | Switched on by | Live |
|---|---|---|
| 0 | `[EventItemDrop] RibbonBoxEvent` | 0 |
| 1 | `ChocolateBoxEvent` | 0 |
| 2 | `CandyBoxEvent` | 0 |
| 3 | `ChristmasTransformationRingEvent` | 0 |
| 4 | `FireCrackerEvent` | 0 |
| 5 | `HeartOfLoveEvent` | 0 |
| 6 | `MedalEvent` | 0 |
| 7 | `HalloweenEvent` | 0 |
| 8 | `CherryBlossomEvent` | 0 |
| 9 | `LuckyCoinEvent` | 0 |
| 10 | `StarOfChristmasEvent` | 0 |
| 11 | `SealedBoxDrop` | 0 |
| 12 | **`ItemDrop_Character.xml` Enable** (not an INI key) | on |
| 13, 14, 19, 21 | nothing: **can never be enabled** | |
| 15 | `RemedyOfLoveEvent` | 0 |
| 16 | `GemOfSecretEvent` | 0 |
| 17 | `BoxOfLuckEvent` | 0 |
| 18 | `[ElementalSymbol] ElementalSymbolDrop` **and** the ElementalSymbol.xml event window | 1 |
| 20 | `BoxOfHeavenEvent` | 0 |

Keys that are read but have no effect: `FireCrackerUseEffectOnly`, `HeartEvent`, `HeartMaxDropCountPerDay`, `HeartDropRate`, `AutumnEvent`, `XMasStartEvent`, `NewYearEvent`, `MonsterTypeLevel1`-`4`, and `[MagicSolution]` `WingSolutionDrop`, `2ndWingSolutionAddValue`, `3rdWingSolutionAddValue`, `4thWingSolutionAddValue`. Turning these on changes nothing in the drops.

**Pitfalls**
- Switching an event on does nothing while the Event tier of the cascade is dead (section 3).
- The comment above `BoxOfLuckEvent` says "Medals event". It is the Box of Luck switch.

> Source: `LoadEventItemDrop` (DropSystem.cpp:240-292), `IsEventEnabled` (DropSystem.cpp:1686-1783).

### 4.2 AllMonsterBag.xml

**Purpose.** Items any monster can drop, filtered by monster level and player level/resets. This is cascade tier 1.
**Path:** `Item\Drop\AllMonsterBag.xml`. Root `<AllMonsterItemDrop>`, rows `<DropItem>`.

| Attribute | Missing = | Meaning | Values / unit |
|---|---|---|---|
| MonsterMinLevel | 0 | Monster level at least this | -1 any |
| MonsterMaxLevel | 0 | Monster level at most this. Missing excludes the row. | -1 any |
| PlayerMinLevel / PlayerMaxLevel | 0 | Player total level range | -1 any |
| PlayerMinReset / PlayerMaxReset | 0 | Player reset range. A missing max means reset-0 players only. | -1 any |
| Cat, Index | 0 | The item | ItemList.xml |
| MinLevel, MaxLevel | 0 | Item level, random between them | 0-15 |
| Durability | 0 | Written as is. Whether 0 means "automatic" is UNVERIFIED. | |
| Element | 0 | 0 none, 1-5 fixed element, -1 random from PentagramItemDropRate.xml | see section 6 |
| Duration | 0 | Item lifetime | seconds, 0 = permanent |
| Rate | 0 | Relative weight among all eligible rows | pool 1,000,000 |
| Name | | Ignored | |

Socket items get their sockets from `SocketItemDropRates.xml`. There is no Skill, Luck, Option or Exc: these items always drop without them. The drop counts against DropCountLimit type 1.

```xml
<AllMonsterItemDrop>
  <DropItem MonsterMinLevel="25" MonsterMaxLevel="46" PlayerMinReset="-1" PlayerMaxReset="-1" PlayerMinLevel="-1" PlayerMaxLevel="-1" Cat="14" Index="29" MinLevel="1" MaxLevel="1" Durability="0" Element="0" Duration="0" Rate="180000" Name="Symbol of Kundun +1"/>
</AllMonsterItemDrop>
```

**Pitfalls**
- Rate is a **relative weight**. The header line "max individual rate is 1000000" is wrong. With a single eligible row, that row drops on every AllMonster-tier kill.
- Rows do not filter by monster ID, only by monster level.
- The drop-rate bonus is not applied here.

> Source: `LoadAllMonsterBag` (DropSystem.cpp:389-429), `GetAllMonsterBag` (~2087-2145), `DropAllMonsterItemDrop` (~2444).

### 4.3 EachMonsterMapList.xml and EachMonsterMapDrop\*.xml

**Purpose.** Per map and per monster drop lists. This is cascade tier 2.
**Paths:**
- `Item\Drop\EachMonsterMapList.xml`: the list of maps.
- `Item\Drop\EachMonsterMapDrop\<FileName>`: one file per map.

**List file.** Root `<EachMonsterMapList>`, rows `<Map Number="N" FileName="..."/>`.
- `Number` is the map number.
- `FileName` is the file name inside `EachMonsterMapDrop\`.
- If a map number is listed twice, the first entry wins.
- A map that is not listed has no EachMonster drop.

**Map file.** Root `<MonsterMapItemDrop>`, rows `<DropItem>`. The rows used are those of the map where the monster died whose `MonsterID` is the monster's class, plus every row with `MonsterID="-1"`, which applies to every monster on that map.

| Attribute | Missing = | Meaning | Values / unit |
|---|---|---|---|
| MonsterID | 0 | Monster class. `-1` = every monster on this map. | MonsterList.xml, -1 |
| MonsterElement | **0** | Monster's elemental attribute. Missing matches only monsters with element 0. | -1 any |
| PlayerMinLevel / PlayerMaxLevel | 0 | Player total level range | -1 any |
| PlayerMinReset / PlayerMaxReset | 0 | Player reset range | -1 any |
| Cat, Index | 0 | The item | ItemList.xml |
| MinLevel, MaxLevel | 0 | Item level, random between them | 0-15 |
| Durability | 0 | Written as is | |
| Skill, Luck | 0 | 1 yes, 0 no, -1 random | section 6 |
| Option | "" | Option text | section 6 |
| Exc | "" | Excellent option text | section 6 |
| Element | 0 | 0, 1-5, -1, -2 | section 6 |
| SocketCount | "" | `"0;0"` = use SocketItemDropRates.xml; `"a;b"` = random a..b empty sockets | section 6. Always write `"0;0"` explicitly. |
| Duration | 0 | Item lifetime | seconds |
| Rate | 0 | Relative weight (the drop bonus is added but cancels out) | pool 1,000,000 |
| Name | | Ignored | |

The drop counts against DropCountLimit type 2.

```xml
<MonsterMapItemDrop>
  <DropItem MonsterID="3" MonsterElement="-1" PlayerMinReset="-1" PlayerMaxReset="-1" PlayerMinLevel="-1" PlayerMaxLevel="-1" Cat="1" Index="0" MinLevel="0" MaxLevel="0" Durability="0" Skill="-1" Luck="-1" Option="0" Exc="-1" Element="0" SocketCount="0;0" Duration="0" Rate="205740" Name="Small Axe"/>
  <DropItem MonsterID="-1" MonsterElement="-1" PlayerMinReset="-1" PlayerMaxReset="-1" PlayerMinLevel="-1" PlayerMaxLevel="-1" Cat="14" Index="13" MinLevel="0" MaxLevel="0" Durability="0" Skill="0" Luck="0" Option="0" Exc="-1" Element="0" SocketCount="0;0" Duration="0" Rate="1000" Name="Jewel of Bless, every monster on this map"/>
</MonsterMapItemDrop>
```

**Pitfalls**
- **Missing `MonsterElement` = 0, not -1.** Write `MonsterElement="-1"` unless you really want to filter by element.
- Rate is a **relative weight**. `### Each Bag System Description ###.txt` says the rates are absolute with a sum of at most 1,000,000. That is wrong. One eligible row means a 100% share.
- A `MonsterID="-1"` row joins the same pool as each monster's own rows. Because Rate is a relative weight, adding a `-1` row lowers the share of every monster's own rows on that map. One `-1` row replaces a copy of the same row for every monster.
- For socket items, `SocketCount="0;0"` does **not** mean "no sockets". It means "use the SocketItemDropRates.xml table". The description file says `0` and `SocketSystem.xml`. Both are wrong: the code needs the literal `0;0`, and the file is `SocketItemDropRates.xml`.
- `Option="-3"` is not a valid value. Since this version every Option value the code does not understand is logged at startup (see the appendix).
- A row whose item (Cat, Index) does not exist is **not** reported at startup yet: these drop files are loaded before the item list. Check every Cat/Index against `Item\ItemList.xml` yourself.
- Maps 15, 16, 17 and 32 are commented out in the list, and map files 35 and 69 are not listed, so they are not loaded. The list header points to `\Data\Items\Drop`; the real folder is `Data\Item\Drop`.

> Source: `LoadEachMonsterMapList` (DropSystem.cpp:557-591), `LoadEachMonsterMaDropList` (514-554), `GetMonsterMapItemDrop` (1871-1949), `DropEachMonsterItemDrop` (2285-2442).

### 4.4 EventItemMonsterBag.xml and Elemental Symbol drops

**Purpose.** Event items, switched per event type. This is cascade tier 3.
**Paths:**
- `Item\Drop\EventItemMonsterBag.xml`
- `Event\ElementalSymbol\ElementalSymbol.xml`. Its drop rows are appended after the XML rows above as EventType 18.

**How the row is chosen.** The server draws one number from 0 to 999,999. It walks the eligible rows in file order and adds up their Rate values. The first row where the running total exceeds the number drops. So each eligible row has an **absolute** chance of `Rate / 1,000,000`. If the eligible rows add up to more than 1,000,000, the rows at the end are cut off. If the number lands past the total, nothing drops.

A row is eligible when all of these hold:
- its EventType is switched on (section 4.1);
- Rate > 0;
- MonsterID, MonsterElement, monster level, player level and player reset all match.

Rows from this XML file have no map filter.

| Attribute | Missing = | Meaning | Values / unit |
|---|---|---|---|
| EventType | 0 | Event switch | 0-21, see section 4.1 |
| MonsterID | **0** | Monster class | -1 any |
| MonsterElement | -1 | Monster element | -1 any |
| MonsterMinLevel / MonsterMaxLevel | 0 | Monster level range | -1 any |
| PlayerMinLevel / PlayerMaxLevel | 0 | Player total level range | -1 any |
| PlayerMinReset / PlayerMaxReset | 0 | Player reset range | -1 any |
| Cat, Index | 0 | The item | ItemList.xml |
| MinLevel, MaxLevel | 0 | Item level (reversed values are swapped) | 0-15 |
| Durability | 0 | Written as is | |
| Rate | 0 | Absolute chance. 0 or less = row never drops. | per 1,000,000 |
| Name | | Ignored | |

No options, sockets or duration. The drop counts against DropCountLimit type 3.

```xml
<EventItemDrop>
  <DropItem EventType="0" MonsterID="-1" MonsterMinLevel="30" MonsterMaxLevel="74" PlayerMinReset="-1" PlayerMaxReset="-1" PlayerMinLevel="-1" PlayerMaxLevel="-1" Cat="12" Index="32" MinLevel="0" MaxLevel="0" Durability="0" Rate="10000" Name="Box of Red Ribbon"/>
</EventItemDrop>
```

**ElementalSymbol.xml**

| Element / attribute | Missing = | Meaning |
|---|---|---|
| root `Enable` | false | Event on/off |
| root `StartDate`, `EndDate` | | Event window. What happens with an invalid date is UNVERIFIED. |
| `Symbol` `Element`, `Cat`, `Index` | 0 | The symbol item for each element (1-5) |
| `Symbol` `RequireMonsterElement` | the symbol's `Element` | Monster element needed for this symbol |
| `Drop` `Element` | -1 | Which symbol drops. -1 = one row per symbol. |
| `Drop` `Rate` | 0 | per 1,000,000. 0 or less = row rejected. |
| `Drop` `MapID`, `MonsterID` | -1 | Map and monster filter. -1 = any. |
| `Drop` `MonsterElement` | the symbol's `RequireMonsterElement` | Monster element filter |
| `Drop` `Durability` | 1 | Durability (stack) |

The `Combine` rows (Lahap exchange) are not part of the drop system.

**Pitfalls**
- The whole Event tier is dead in the live config, because its threshold is below EachMonster (section 3).
- EventTypes 13, 14, 19 and 21 can never be enabled. Since this version each such row is logged at startup.
- EventType 12 is switched on by `ItemDrop_Character.xml` `Enable`, not by the INI.
- **Missing `MonsterID` = 0** means only monster class 0. Write `MonsterID="-1"`.

> Source: `LoadEventItemMonsterBag` (DropSystem.cpp:592-633), `GetEventItemDrop` (1486-1570), `DropEventItem` (~2494), `LoadElementalSymbolEvent` (635-841).

### 4.5 SetItemMonsterBag.xml

**Purpose.** Ancient (set) items per map. This is cascade tier 4.
**Path:** `Item\Drop\SetItemMonsterBag.xml`. Root `<SetItemDrop>`, then `<Map Number DropFlag>`, then `<DropItem>`. The rows used are those under the map where the monster died.

| Attribute | Missing = | Meaning | Values / unit |
|---|---|---|---|
| Map@Number | 0 | Map number | |
| Map@DropFlag, DropItem@DropFlag | | **Read but never checked.** | |
| MonsterMinLevel / MonsterMaxLevel | 0 | Monster level range | -1 any |
| PlayerMinLevel / PlayerMaxLevel, PlayerMinReset / PlayerMaxReset | 0 | Player range | -1 any |
| Cat, Index | 0 | The item | ItemList.xml |
| MinLevel, MaxLevel | 0 | Item level | 0-15 |
| Skill, Luck | 0 | 1/0. -1 = AncItemSkillRate % / AncItemLuckRate %, even for excellent items. | % |
| Option, Exc | "" | Same text format as EachMonster | section 6 |
| SetOption | 0 | Ancient value, stored as written. The header says tiers 1-4. Which values are valid is UNVERIFIED. | |
| Duration | 0 | Item lifetime | seconds |
| Rate | 0 | Relative weight | pool 1,000,000 |

There is no Durability, Element or SocketCount attribute. The drop counts against DropCountLimit type 4.

```xml
<SetItemDrop>
  <Map Number="31" DropFlag="1">
    <DropItem MonsterMinLevel="-1" MonsterMaxLevel="-1" PlayerMinReset="-1" PlayerMaxReset="-1" PlayerMinLevel="-1" PlayerMaxLevel="-1" Cat="11" Index="5" MinLevel="0" MaxLevel="0" Skill="1" Luck="-1" Option="0" Exc="-1" SetOption="1" Duration="0" Rate="63" Name="Leather Boots"/>
  </Map>
</SetItemDrop>
```

**Pitfalls**
- Dead in the live config, because the threshold is below EachMonster.
- `DropFlag` (1 = Land of Trials castle guild, 2 = Acheron Arca winners) does nothing. If you enable this tier, those drops are open to everyone.
- The header says Luck/Skill -1 use ItemLuckRate/ItemSkillRate. They actually use AncItemLuckRate/AncItemSkillRate.

> Source: `LoadSetItemMonsterBag` (DropSystem.cpp:1430-1484), `GetSetItemDrop` (~1572), `DropSetItem` (2528-2645).

### 4.6 ZenDrop.xml

**Purpose.** The zen amount when the cascade picks Zen (tier 5).
**Path:** `Item\Drop\ZenDrop.xml`. Zen needs a top attacker and a tile where zen is allowed to lie.

| Element / attribute | Missing = | Meaning | Values / unit |
|---|---|---|---|
| `ZenDropSystem@Enable` | false | 1 = use the per-map amounts below; 0 = amount from the monster's zen pool | 0/1 |
| `@MultiplyByMonsterLevel` | false | Allows the "× monster level" bonus | 0/1 |
| `@MultiplyChanceRate` | 0 | Chance of that bonus | per 10,000 |
| `Map@Number` | 0 | Map number. The attribute is `Number`, not `MapNumber`. First entry wins. | |
| `Map@MinMoneyCount`, `@MaxMoneyCount` | 0 | Random amount between them (reversed values are swapped) | zen |
| `Map@Disable` | 0 | 1 = no zen on this map | 0/1 |

**Amount with Enable=1:**
1. Take a random number between MinMoneyCount and MaxMoneyCount.
2. Add that amount × the player's zen-increase % / 100 (excellent options, buffs).
3. With a MultiplyChanceRate/10000 chance, multiply by the monster level.

A map that is not listed, or that has `Disable="1"`, drops **no zen**.

**Amount with Enable=0:** the monster's own zen pool plus the same zen-increase %, and only when the result is at least 1. The pool grows for each credited player by `experience × ZenDropMultipler / 100 × map zen rate / 100`. The formula in the INI comment is wrong.

**Both modes:** with a `ZenMultiSpotDropRate`/10000 chance (INI), 4 extra piles of the same amount drop. Zen has no owner and stays on the ground for `ZenDisappearTime` seconds.

```xml
<ZenDropSystem Enable="1" MultiplyByMonsterLevel="1" MultiplyChanceRate="50">
  <Map Number="0" MinMoneyCount="100" MaxMoneyCount="1000000" Disable="0"/>
</ZenDropSystem>
```

**Pitfalls**
- With Enable=1, every map that is not listed gives no zen.
- Live: 50 = 0.5% chance of × monster level, on top of up to 1,000,000 base zen.
- The header documents `MapNumber` and the file name `ZendDrop.xml`. Both are wrong.

> Source: `LoadZenDrop` (DropSystem.cpp:352-387), `DropZen` (1805), pool (PlayerCharacter.cpp:12607-12614, 12819-12841), `World::AddZen` (WorldClass.cpp:908).

### 4.7 ItemDrop_Realm.xml

**Purpose.** Rare items with a **server-wide** count limit. This is a stacking extra: it is rolled on every kill, independently of the cascade.
**Path:** `Item\Drop\ItemDrop_Realm.xml`. The counter is kept in memory and saved to the DB table `realm_item_drop_limit`.

**How it works**
- Every `DropItem/Item` block (one DropID) that has a `Monster Index` equal to the monster's class is rolled with `Rate / 1,000,001`.
- On success the server looks up the `DropLimit/Item` with the same DropID. **If there is none, nothing drops.**
- If the DropID's counter is below MaxCount, the item drops and the counter goes up by 1.
- At most one item per DropID per kill, but several DropIDs can drop on the same kill.

| Element / attribute | Missing = | Meaning | Values / unit |
|---|---|---|---|
| root `Enable` | false | System on/off | 0/1 |
| `ResetTime` `DayOfMonth`, `DayOfWeek`, `Hour`, `Min` | 0 | When the counters reset | -1 = any day. DayOfWeek 0 = Sunday. |
| `DropLimit/Item` `DropID` | 0 | Links to the DropItem block | |
| `MaxCount` | 0 | Maximum drops per reset period, **for the whole server** | |
| `Cat`, `Index` | 0 | The item | ItemList.xml |
| `MinLevel`, `MaxLevel` | 0 | Item level | 0-15 |
| `Durability` | 0 | -1 = from the item template. Other values written as is. | |
| `Skill`, `Luck` | 0 | 1/0. -1 = ItemSkillRate % / ItemLuckRate %. | % |
| `Option` | 0 | **Integer.** -1 = random +4..+16. Other values stored exactly. | section 6 |
| `Exc` | 0 | **Integer.** -1 = **no** excellent options. A number > 0 is a raw excellent bitmask. | section 6 |
| `Element` | 0 | As in EachMonster | section 6 |
| `SocketCount` | "" | `"a;b"` = that many empty sockets; `"0;0"` = SocketItemDropRates for socket items | section 6 |
| `DropItem/Item` `DropID` | 0 | Which DropLimit this block uses | |
| `Monster` `Index`, `Rate` | 0 | Monster class and chance | per 1,000,001 |

```xml
<RealmItemDrop Enable="1">
  <ResetTime DayOfMonth="-1" DayOfWeek="4" Hour="10" Min="0"/>
  <DropLimit>
    <Item DropID="1" MaxCount="100" Cat="13" Index="468" MinLevel="0" MaxLevel="0" Durability="1" Skill="-1" Luck="-1" Option="0" Exc="-1" Element="0" SocketCount="0;0"/>
  </DropLimit>
  <DropItem>
    <Item DropID="1">
      <Monster Index="839" Rate="100"/>
    </Item>
  </DropItem>
</RealmItemDrop>
```

**Pitfalls**
- **The counter is shared by everyone.** The header says "per character". That is wrong. Whether several GameServers in one group share the counter is UNVERIFIED.
- **A DropID without a DropLimit row never drops.** The header claims such items drop without a limit. That is wrong. Since this version each such DropID is logged at startup.
- The `Exc`, `Option` and `Skill`/`Luck` rules differ from EachMonster:
  - `Exc="-1"` gives **no** options.
  - `-2`, `-3;N`, `-10` and ID lists are not supported, even though the header documents them.
  - OptionDropMode is ignored.
  - Skill/Luck -1 always use the non-excellent rates.
- The `Cat`/`Index`/`Level` attributes that the header documents on `DropItem/Item` are not read.
- `SocketCount "a;b"` adds sockets to **any** item, so use it only on socket items.
- Log lines `[RealmDrop] SUCCESS` and `[RealmDrop] BLOCKED: DropID=... Count=x/y` show each attempt.

> Source: `LoadItemDropRealm` (DropSystem.cpp:863-927), `DropRealmItem` (2651-2783), reset (~3888).

### 4.8 ItemDrop_Character.xml

**Purpose.** Like Realm, but the count is **per character** and resets every day. This is a stacking extra.
**Path:** `Item\Drop\ItemDrop_Character.xml`. The counter is kept in memory and saved to the DB table `character_item_drop_limit`.

The file has the same structure and the same item attributes as Realm, but no `ResetTime`. The root has two attributes:
- `Enable` (missing = off). It also switches on EventType 12 in EventItemMonsterBag.
- `CheckType` (missing = 0).

| CheckType | When the monster drops | When a player picks up |
|---|---|---|
| 0 | Counted for the top attacker. No drop once the top attacker reaches the limit. | No check. |
| 1 | No check: keeps dropping after the limit. | Counted for the picker. Pickup blocked once the picker reaches the limit. |
| 2 | Counted for the top attacker. No drop at the limit. | Pickup blocked if the picker is at the limit (not counted again). |
| 3 (live) | No drop if the top attacker is already at the limit (not counted yet). | Counted for the picker. Pickup blocked at the limit. |

**Daily reset at 12:00 (noon) server local time.** This is fixed in the code and cannot be configured.

```xml
<CharacterItemDrop Enable="1" CheckType="3">
  <DropLimit>
    <Item DropID="1" MaxCount="1" Cat="20" Index="164" MinLevel="0" MaxLevel="0" Durability="1" Skill="-1" Luck="-1" Option="0" Exc="-1" Element="0" SocketCount="0;0"/>
  </DropLimit>
  <DropItem>
    <Item DropID="1">
      <Monster Index="892" Rate="200"/>
    </Item>
  </DropItem>
</CharacterItemDrop>
```

**Pitfalls**
- The pickup check recognises the item **by Cat and Index only**. With CheckType 1, 2 or 3, the same item lying on the ground from any other source (bag, other drop system) is also counted or blocked.
- A DropID without a DropLimit row never drops. Since this version this is logged at startup.
- The Exc, Option and Skill/Luck rules are the same as for Realm (section 6).
- The log line `[CharDrop] PICKUP BLOCKED (CheckType=N)` shows a blocked pickup.

> Source: `LoadItemDropCharacter` (DropSystem.cpp:929-989), drop (2785-2937), `CheckCharacterDropPickupAllowed` (3199-3249), reset boundary (~3955).

### 4.9 Monster_DropCondition.xml

**Purpose.** An extra item that drops only when the top attacker (or, optionally, a party member) has a required item **equipped**. This is a stacking extra.
**Path:** `Item\Drop\Monster_DropCondition.xml`.

For each `ConditionTable` whose requirement is met, the server takes the first `Condition` with `MonsterIndex` equal to the monster's class and rolls `DropRate / 1,000,001`. A table drops at most one item per kill.

| Element / attribute | Missing = | Meaning |
|---|---|---|
| root `AllowPartyDrop` | 0 | 1 = any party member in view range who is playing and wears the item also qualifies |
| `ConditionTable` `Index` | -1 | Label |
| `ItemKindA`, `ItemKindB` | -1 | Required item KindA / KindB (ItemList.xml). -1 = not checked. |
| `ItemType` | -1 | Required item Type from ItemList.xml (1 normal, 2 socket, 3 "380", 4 lucky, 5 event, 6 absolute weapon, 7 chaos weapon, 8 blessed absolute). -1 = not checked. |
| `ItemCat`, `ItemIndex` | -1 | Required exact item. -1 = not checked. |
| `ItemLevel` | 0 | **Minimum** level of the required item. 0 = any. |
| `Condition` `MonsterIndex` | 0 | Monster class |
| `ItemCat`, `ItemIndex`, `ItemLevel` | 0 | The item that drops |
| `DropRate` | 0 | Chance, per 1,000,001 |

```xml
<MonsterDropCondition AllowPartyDrop="1">
  <ConditionTable Index="0" ItemKindA="-1" ItemKindB="-1" ItemType="6" ItemCat="-1" ItemIndex="-1" ItemLevel="0">
    <Condition MonsterIndex="275" ItemCat="14" ItemIndex="342" ItemLevel="0" DropRate="150000"/>
  </ConditionTable>
</MonsterDropCondition>
```

**Pitfalls**
- `ItemLevel` on the table is a minimum (at least this level). The header says it is an exact match.
- There is no "100 conditions in total" cap, despite the header.

> Source: `LoadMonsterDropCondition` (DropSystem.cpp:991-1033), `DropMonsterConditionItem` (2991-3081).

### 4.10 DropCountLimit.xml

**Purpose.** Server-wide caps per item (Cat, Index) for the cascade systems.
**Path:** `Item\Drop\DropCountLimit.xml`. The counters are kept in memory and flushed every 60 s to the DB table `item_drop_count_limit`. **Live: `Enable="0"`.**

| Element / attribute | Missing = | Meaning |
|---|---|---|
| root `Enable` | 0 | System on/off |
| `ResetSchedule/Time` `DayOfMonth`, `DayOfWeek`, `Hour`, `Min` | 0 | Reset time (-1 = any; DayOfWeek 0 = Sunday). **Only the first `Time` row is used.** The schedule is checked every 60 s and resets at most once per hour. |
| `DropType/Type` `ID`, `Enable` | | 1 AllMonster, 2 EachMonster, 3 Event, 4 SetItem. 5 (GM command) is never checked. `Enable="0"` exempts that system. **A type that is not listed is limited.** |
| `ServerGroup/Item` `Cat`, `Index`, `MaxCount` | 0 | Cap per item (any level and options) for the whole server, per reset period |

Item bags, Realm, Character, DropCondition, Apple and quest drops are never limited by this file. When a limit blocks the chosen cascade tier, nothing drops.

```xml
<ItemDropCountLimit Enable="1">
  <ResetSchedule><Time DayOfMonth="-1" DayOfWeek="-1" Hour="0" Min="0"/></ResetSchedule>
  <DropType>
    <Type ID="1" Enable="1"/><Type ID="2" Enable="1"/><Type ID="3" Enable="1"/><Type ID="4" Enable="1"/>
  </DropType>
  <ServerGroup><Item Cat="14" Index="13" MaxCount="500"/></ServerGroup>
</ItemDropCountLimit>
```

**Pitfalls**
- The live placeholder `<Item Cat="0" Index="0" MaxCount="100"/>` would cap Kris (0,0) at 100 per period as soon as `Enable="1"`.
- The header names the table `IGC_ItemDropCountLimit_Data`. The real table is `item_drop_count_limit`.

> Source: `LoadDropCountLimit` (DropSystem.cpp:431-512), `CheckDropLimit` (~3087), `DropLimitType` (DropSystem.h:612).

### 4.11 PentagramItemDropRate.xml

**Purpose.** The random element and the sockets for `Element="-1"` in EachMonster, AllMonster, Realm and Character.
**Path:** `Item\Drop\PentagramItemDropRate.xml`.

| Element / attribute | Meaning |
|---|---|
| `ServerElementRate/Server` `Code` | Must equal the server code of this GameServer (GameServer configuration `Code`). If no row matches, the item gets no element. |
| `FireDrop`, `WaterDrop`, `EarthDrop`, `WindDrop`, `DarknessDrop` | Relative weights for elements 1-5 (intended to total 10,000) |
| `Server` `Index` | Label |
| `SocketRate/Socket` `OpenRate` | Relative weight for picking **this row**, among all rows |
| `OpenSet` | Only checks 0 against non-zero. **0 = the item gets no sockets.** |
| `SlotRate1` ... `SlotRate5` | Relative weights for 1...5 sockets (each capped at 10,000) |
| `Count` | Not used to decide the socket count. Treat it as a label. |

**How it works:** the server picks an element by weight, then one Socket row by OpenRate. If that row has OpenSet=0, the item gets no sockets. Otherwise it draws a socket count 1-5 by SlotRate weight. All sockets are empty.

```xml
<PentagramItemDrop>
  <ServerElementRate>
    <Server Index="1" Code="0" FireDrop="2000" WaterDrop="2000" EarthDrop="2000" WindDrop="2000" DarknessDrop="2000"/>
  </ServerElementRate>
  <SocketRate>
    <Socket Count="2" OpenRate="10000" OpenSet="10000" SlotRate1="10000" SlotRate2="4000" SlotRate3="0" SlotRate4="0" SlotRate5="0"/>
  </SocketRate>
</PentagramItemDrop>
```

**Pitfalls**
- The header's three-step "OpenSet draw among rows with the same Count" is not implemented.
- Rows with `OpenSet="0"` are not ignored: they are picked and give 0 sockets.
- The header leaves out `WaterDrop`.

> Source: `LoadPentagramItemDropRate` (DropSystem.cpp:1384-1429), `GetSocketRate` (~2064), `CalculatePentagramOptions` (2189-2243), server code (MainApp.cpp:124).

### 4.12 SocketItemDropRates.xml

**Purpose.** The number of empty sockets on dropped socket items when no explicit count is given (EachMonster/Realm/Character `"0;0"`, AllMonster).
**Path:** `Item\Drop\SocketItemDropRates.xml`.

| Element / attribute | Meaning |
|---|---|
| `SocketRateSettings/Socket` `CatID` | Item category, for one-handed items |
| `Count1` ... `Count5` | Relative weights for 1...5 sockets |
| `SocketRateSettings/TwoHandWeapons` `Count1`...`Count5` | The same, for two-handed weapons |

A category with no `Socket` row gives no sockets.

The drop loader does not read `SocketSystem@TotalWeaponSocketLimit`, `SocketMix/Cost` or `SocketMix/SuccessRate`. This audit did not check whether another system reads them.

```xml
<SocketSystem>
  <SocketRateSettings>
    <Socket CatID="0" Count1="6000" Count2="4000" Count3="3000" Count4="1500" Count5="750"/>
    <TwoHandWeapons Count1="6000" Count2="4000" Count3="3000" Count4="1500" Count5="750"/>
  </SocketRateSettings>
</SocketSystem>
```

> Source: `LoadSocketItemDropRate` (DropSystem.cpp:1330-1364), `CalculateSocketItemSockets` (~2150).

---

## 5. Item bags

Item bags are used by monsters (step 4 of the flow), by boxes that are dropped or opened, by event rewards and by mixes.

### 5.1 How a bag is found

**Registry.** Bags are registered in `Scripts\Item\ItemBagScript.lua`, inside `LoadItemBag()`, with:

```lua
AddItemBag(BagType, BagID, ItemID, ItemLevel)
```

| BagType | Lua name | 3rd argument | 4th argument | Used for |
|---|---|---|---|---|
| 0 | `BAG_DROP` | item: `MakeItemID(Cat, Index)` = Cat × 512 + Index | item level | Box items thrown on the ground |
| 1 | `BAG_INVENTORY` | item | item level | Box items opened in the inventory |
| 2 | `BAG_MONSTER` | 0 | **monster class** | Monster death |
| 3 | `BAG_EVENT` | **EventID** (hard-coded in the server) | 0 | Event rewards, mixes |

Example: `AddItemBag(BAG_MONSTER, 319, 0, 361)` makes bag 319 the death bag of monster 361 (Nightmare).

**Lookup.** The server walks the bags **in Lua order** and takes the **first** bag that matches any one of these: BagID, monster class, the bag number given to the spawned monster, EventID, or item plus level. An earlier bag can therefore capture a request meant for a later one. That is how the Kanturu bosses ended up with box bags 059/060 (fixed in this version, see the appendix).

**File.** The bag file is the **first** file in `Data\ItemBags` whose name **starts with the 3-digit, zero-padded BagID**. BagID 7 looks for `007...`, and BagID 380 matches `380 - Monster_(275)_Kundun.xml`. The rest of the name is free text. The GameServer log line `Loading ItemBagFile` shows which file was loaded.

**Two files with the same prefix are dangerous.** Only one of them is used, and the order depends on the file system listing, so it is not guaranteed. In the live data `700 - Event_LastManStanding_Looser_Reward.xml` hides `700 - Mix_ChaosCard_Reward.xml` (see the appendix).

**Not loaded:** the legacy folder `Data\Item\ItemBag\` (546 files, older format) and `Data\Item\ItemBagList.xml`. Editing them has no effect.

The real format description is `Data\ItemBags\### Item Bags System Description ###.txt`. It is partly wrong; the differences are listed in this section.

### 5.2 Run order

```
 IsPentagramForBeginnersDrop != 0 ? -> fixed pentagram 12,215 + 4 errtels (before everything)
 BagUseRate roll (n/10000) ----- fail --> FAIL  (monster: normal drop continues at step 5)
 ItemRate roll (n/10000) ------- fail --> drop MoneyDrop zen --> SUCCESS (no coin, Ruud, book)
 SetItemRate roll (n/10000) ---- pass --> SetItemCount random set items --> SUCCESS (sections skipped)
 no DropSection? --------------------> SUCCESS with coin / Ruud / SummonBook only
 for each DropSection with UseMode="-1" (others are skipped):
     for each DropAllow that matches the player (ALL matching ones run):
         DropMode 0: every Drop rolls Drop@Rate/10000 on its own
         DropMode 1: one Drop is chosen by Drop@Rate weight
             Drop Type 0: Count picks, each by Item@Rate weight
             Drop Type != 0: every Item of the Drop
 no DropAllow matched at all -------> FAIL (no coin, Ruud, book; monster normal drop continues)
 SUCCESS -> AddCoin (no roll), Ruud (GainRate roll), SummonBook (DropRate roll)
```

- **A failed Drop roll in DropMode 0 still counts as SUCCESS.** The monster then drops nothing from the bag, and its normal drops are skipped too.
- **An item that does not exist** writes `Wrong Item In Bag (ItemID: N)` to the log and still counts as SUCCESS. Since this version such items are also reported at startup.
- **Random set items** (SetItemRate path): level 0, skill AncItemSkillRate %, luck AncItemLuckRate %, option +4, no excellent options, durability 255, random ancient tier.
- **Placement:** Type 0 picks land on a random tile within 2 tiles of the monster. Type ≠ 0 items scatter within 4 tiles. SummonBook drops at the player.
- **Owner:** the top attacker. If there is none, the summoner of the last attacker.
- **Since this version:** a DropMode=1 section with no usable Drop (no Drop elements, or all Rates 0) no longer crashes the server. It drops nothing.

### 5.3 Reference

**`<ItemBag>`** is the root. If the root is missing, every value is 0 and the bag never runs.

**`<BagConfig>`**

| Attribute | Missing = | Meaning | Unit |
|---|---|---|---|
| BagUseRate | 0 | Chance that the bag runs at all. 0 = never. | per 10,000 |
| ItemRate | 0 | Chance of items. If it fails, MoneyDrop zen drops instead. | per 10,000 |
| MoneyDrop | 0 | Zen amount when ItemRate fails | zen |
| SetItemRate | 0 | Chance of random set items instead of the sections | per 10,000 |
| SetItemCount | 0 | Number of random set items | |
| MasterySetItemInclude | 0 | Include mastery sets in the random set pick (exact effect not verified) | 0/1 |
| IsPentagramForBeginnersDrop | 0 | Non-zero = fixed beginner pentagram plus errtels | |
| BagUseEffect | 0 | Firework effect, pentagram path only | |
| BagUseType | 0 | 0 ground, 1 inventory, 2 Gremory case. Drop, Inventory and Event bags only. **Monster bags always drop on the ground.** | |
| GCStorageType, GCRewardType | 0 | Gremory case routing when BagUseType=2 | |
| PartyDropRate | 0 | Rolled, but does nothing | |
| PartyOneDropOnly, PartyShareType, Name | | Not used | |

**`<SummonBook>`** `Enable`, `DropRate`, `ItemCat`, `ItemIndex`.
- On SUCCESS, the item (ItemCat, ItemIndex) drops at the player with a DropRate/10000 chance.
- **The unit is per 10,000.** The description file says per 1,000,000, and that the item is random from 217-221. Both are wrong: the item is fixed.

**`<AddCoin>`** `Enable`, `CoinType` (0 WCoin, 1 Goblin points), `CoinValue`, `PlayerMinLevel`, `PlayerMaxLevel`, `PlayerMinReset`, `PlayerMaxReset`. Given on SUCCESS without a roll, if the player is inside the level and reset range.

**`<Ruud>`** `GainRate` (per 10,000), `MinValue`, `MaxValue` (random between them), plus the same four level/reset attributes. Rolled on SUCCESS.

For AddCoin, Ruud and DropAllow:
- `PlayerMaxLevel` and `PlayerMaxReset` accept the word `MAX` (maximum normal + master + majestic level, and the reset system maximum).
- **Since this version a missing `PlayerMaxLevel` / `PlayerMaxReset` means MAX.** A value you write, including `0`, keeps its meaning: `PlayerMaxLevel="0"` lets nobody through.
- A missing `PlayerMinLevel` / `PlayerMinReset` is 0.

**`<DropSection>`**

| Attribute | Missing = | Meaning |
|---|---|---|
| UseMode | 0 | **Only `-1` runs.** Every other value, including missing, is skipped. Since this version such sections are reported at startup. |
| DropMode | 0 | 0 = every Drop is rolled on its own (absolute, per 10,000). 1 = exactly one Drop is chosen by relative weight. |
| DisplayName | | Ignored |

**`<DropAllow>`**: who qualifies. Every matching DropAllow runs; no weighted choice is made between them.

| Attribute | Missing = | Meaning |
|---|---|---|
| Class flags (table below) | 0 | Non-zero lets the class (all its evolutions) qualify. 0 or missing excludes it. |
| PlayerMinLevel / PlayerMaxLevel | 0 / MAX (since this version) | Player total level range |
| PlayerMinReset / PlayerMaxReset | 0 / MAX (since this version) | Reset range |
| MapNumber | **0** | -1 = any map. **Missing = map 0 (Lorencia) only.** |

| Flag | Class | Flag | Class |
|---|---|---|---|
| DW | Dark Wizard | GL | Grow Lancer |
| DK | Dark Knight | RW | Rune Wizard |
| ELF | Fairy Elf | SL or SLA | Slayer |
| MG | Magic Gladiator | GC | Gun Crusher |
| DL | Dark Lord | LW | Light (White) Wizard |
| SU or SUM | Summoner | LM | Lemuria Mage |
| RF | Rage Fighter | IK | Illusion Knight |
| AC or ALC | Alchemist | CRU | Crusader (read only on builds where GS_VERSION > 8) |

**`<Drop>`**

| Attribute | Missing = | Meaning |
|---|---|---|
| Rate | 0 | DropMode 0: absolute chance per 10,000. DropMode 1: relative weight. |
| Type | 0 | 0 = pick `Count` items by Item@Rate weight. Non-zero = drop every Item. |
| Count | **0** | Number of picks for Type 0. **0 = nothing.** |

**`<Item>`**

| Attribute | Missing = | Meaning |
|---|---|---|
| Cat, Index | 0 | The item (ItemList.xml) |
| ItemMinLevel, ItemMaxLevel | 0 | Item level, random between them. Not `MinLevel`/`MaxLevel`. |
| Skill, Luck, Option, Exc, SetItem, SocketCount, ElementalItem | 0 / "" / -1 | See section 6 |
| Durability | 0 | 0 is meant as "automatic" (UNVERIFIED on every path) |
| Duration | 0 | Seconds. 0 = permanent. |
| ErrtelRank | 0 | Number of errtel option ranks (the description file says the default is 1; it is 0) |
| MuunEvolutionItemCat / Index | -1 | Evolution stone target (items 16,211 / 16,510) |
| Rate | **1** | Relative weight inside the Drop, capped at 10,000. One Item = always picked. |
| Sort, Name | | Read, never used |

### 5.4 Minimal correct bag

`Data\ItemBags\815 - Item_(14,13,0)_Example.xml`. BagID 815 is only an example: pick a number that is free in both `ItemBagScript.lua` and `Data\ItemBags`.

```lua
AddItemBag(BAG_INVENTORY, 815, MakeItemID(14,13), 0)
```

```xml
<ItemBag>
  <BagConfig ItemRate="10000" SetItemRate="0" SetItemCount="0" MasterySetItemInclude="0" MoneyDrop="0" IsPentagramForBeginnersDrop="0" BagUseEffect="-1" BagUseType="1" GCStorageType="0" GCRewardType="0" BagUseRate="10000"/>
  <SummonBook Enable="0" DropRate="0" ItemCat="0" ItemIndex="0"/>
  <AddCoin Enable="0" CoinType="0" CoinValue="0" PlayerMinLevel="1" PlayerMaxLevel="MAX" PlayerMinReset="0" PlayerMaxReset="MAX"/>
  <Ruud GainRate="0" MinValue="0" MaxValue="0" PlayerMinLevel="1" PlayerMaxLevel="MAX" PlayerMinReset="0" PlayerMaxReset="MAX"/>
  <DropSection UseMode="-1" DropMode="0">
    <DropAllow DW="1" DK="1" ELF="1" MG="1" DL="1" SU="1" RF="1" GL="1" RW="1" SLA="1" GC="1" LW="1" LM="1" IK="1" AC="1" CRU="1" PlayerMinLevel="1" PlayerMaxLevel="MAX" PlayerMinReset="0" PlayerMaxReset="MAX" MapNumber="-1">
      <Drop Rate="10000" Type="0" Count="1">
        <Item Cat="14" Index="13" ItemMinLevel="0" ItemMaxLevel="0" Skill="0" Luck="0" Option="0" Exc="-1" SetItem="0" SocketCount="0" ElementalItem="0" Rate="7000"/>
        <Item Cat="0" Index="0" ItemMinLevel="7" ItemMaxLevel="9" Skill="1" Luck="-1" Option="-1" Exc="-2" SetItem="0" SocketCount="0" ElementalItem="0" Rate="3000"/>
      </Drop>
    </DropAllow>
  </DropSection>
</ItemBag>
```

Result: on every use, one item drops. Jewel of Bless (70%) or Kris +7..+9 (30%) with skill, random luck, random option and random excellent options.

**A "Ruud only" bag** uses `ItemRate="10000"` and no DropSection. `ItemRate="0"`, as the description file suggests, gives zen only.

**Pitfalls (summary)**
- These traps quietly break a bag:
  - `UseMode` missing or not -1;
  - `MapNumber` missing (map 0 only);
  - `Count` missing;
  - a class flag missing (CRU, AC, IK are the usual ones);
  - `BagUseRate` missing.
- `SetItemRate` also applies to event bags, and it skips all sections.
- A failed DropMode-0 roll suppresses the monster's normal drop.
- 10,727 items in 330 live files have no `Rate`. The pick is then uniform among them. It costs nothing extra: the server picks in one pass. Write explicit Rates when you want different chances.

> Source: `NewItemBagSystem::LoadItemBagList` (cpp:67), `getFileByIndex` (cpp:85-113), `AddItemBag` (cpp:109-359, key map 140-171), `ExecuteItemBag` (cpp:361-945; lookup 370-402; order 417-616; UseMode 656/1348/1893/2231/2586; DropMode 695/826; level/reset 201-232, 265-282), `LuaAddItemBag` (LuaFunction.cpp:8226), `RandomValueMgr.h:117-152`.

---

## 6. Item property values reference

**The systems do not read the same value the same way.** Check the column of the file you are editing.

| Property | EachMonster (`MonsterMap_*`) | SetItemMonsterBag | AllMonster / Event | Realm / Character | Item bag |
|---|---|---|---|---|---|
| **Level** | MinLevel..MaxLevel, uniform | same | same | same | ItemMinLevel..ItemMaxLevel, uniform |
| **Skill** | 1 yes, 0 no. **-1:** ExcItemSkillRate % if the item got excellent options, else ItemSkillRate % | -1: AncItemSkillRate % | not available | -1: ItemSkillRate % (always the non-excellent rate) | 1 yes. **-1: random 0/1/2**, so 2 out of 3 are non-zero (how a stored 2 behaves is UNVERIFIED). Other values: 0. |
| **Luck** | 1/0. -1: ExcItemLuckRate % or ItemLuckRate %, as for Skill | -1: AncItemLuckRate % (also for excellent items) | not available | -1: ItemLuckRate % | 1/0. -1: ExcItemLuckRate % if excellent, else ItemLuckRate % (not 50%) |
| **Option** | **Text.** `"-1"` +4..+16 (never +0). `"-2"` +0..+12. `"0"` none. OptionDropMode 1: `"1"`..`"6"` = +0..+N×4; `"7"` = +4..+28; anything else = +0 (logged since this version). OptionDropMode 0: the exact number. | same as EachMonster | not available | **Integer.** -1 = +4..+16. Any other value stored exactly (1..7 = +4..+28). OptionDropMode ignored. | -1: a 3-in-4 chance of an option, then level 0..8 uniform (+0..+28; the effect of 8 is UNVERIFIED). 1..7 exact. Other values: none. |
| **Exc** | Text, full grammar (below) | same | not available | **Integer.** **-1 = no excellent options.** A number > 0 = raw excellent bitmask. `-2`, `-3;N`, `-10` and ID lists are not supported (no options). | Text, full grammar plus extra forms for artifacts, guardians and wing cores (not detailed here) |
| **Ancient** | not available | `SetOption`, stored as written (valid set UNVERIFIED) | not available | not available | `SetItem`: 1 = random tier valid for the item. 5, 6, 9, 10, 13, 14, 20, 24, 36, 40, 44 as written. Other values: none. |
| **Sockets** | `SocketCount "0;0"`: socket items use SocketItemDropRates. `"a;b"`: random a..b empty sockets (only socket items, or with Element > 0) | not available | AllMonster: socket items use SocketItemDropRates. Event: none. | `"a;b"` > 0: that many empty sockets (on any item). `"0;0"`: socket items use SocketItemDropRates. | `SocketCount`: 0 none. N = N empty sockets (socket items, pentagrams). -2 = random 1..5. |
| **Element** | `Element`: 0 none. 1-5 fixed (Fire, Water, Earth, Wind, Darkness). -1 = element and sockets from PentagramItemDropRate. -2 = the monster's element (pentagram/errtel only). | not available | AllMonster: as EachMonster. Event: none. | as EachMonster | `ElementalItem` (missing = -1): errtels and mithril: -1 random, 1-5 fixed. Pentagrams: stored as written (the effect of -1 is UNVERIFIED). |
| **Duration** | seconds, 0 = permanent | seconds | AllMonster: seconds. Event: not available. | not available | seconds, 0 = permanent |
| **Durability** | written as is | not available (template) | written as is | -1 = from the item template. Others written as is. | written as is. 0 = "automatic" (UNVERIFIED). |

**Watch out for these differences**
- **`Exc="-1"`** means "no excellent options" everywhere. Realm/Character also have no "random" value at all: the "-1 = random" code comment there is wrong.
- **`Option="-1"`** gives +4..+16 in EachMonster, SetItem, Realm and Character. In item bags it gives a 3-in-4 chance of +0..+28.
- **`Skill="-1"`** follows the INI percent rates in drop files. In item bags it is a 2-in-3 chance, not 50%.
- **`SocketCount="0;0"`** is "use the rate table", not "zero sockets", for socket items.
- **`Element="-1"`** in EachMonster/AllMonster/Realm/Character is applied to **any** item, not only pentagrams: a normal item gets an element and empty socket slots. Use -1 only on pentagram rows.

**Exc grammar** (EachMonster, SetItem, item bags):

| Value | Result |
|---|---|
| `""` or `"-1"` | No excellent options |
| `"-2"` | Random number of options. The count is drawn by the `OptionDropRate` weights (One...Nine) for the item's KindA in `Item\ItemExcellentOptions.xml`. Wings use `WingOptionDropRate`, where the Zero weight = none. |
| `"-3;N"` | Exactly N random options. N is capped at 7 for normal items, 8 for mastery weapons/shields/legendary, 9 for mastery armour. |
| `"-10"` | No excellent options **and** no legendary bonus. It does not use `MasteryExcOptions.xml`, despite the file headers. |
| `"id;id;..."` | Exactly these option IDs (ItemExcellentOptions.xml, Common), keeping only IDs valid for the item's KindA |
| Legendary items | Every value except `"-10"` gives the legendary bonus plus focus option, and normal excellent options are switched off. |

- Excellent options only exist for KindA 1, 2, 3, 4, 14, 15, 18, 27, 33, 45-49 and 55 (weapons, pendants, armour, rings, mastery items and a few others), and for wings (KindA 6 with KindB 24-28, 60, 62, 76, 80, 106).
- On other kinds every Exc value gives nothing.
- At most 4 of the "extra" options (IDs 6, 7, 14-20) are picked.
- Option weights inside ItemExcellentOptions.xml are relative.

> Source: EachMonster order (DropSystem.cpp:2285-2442), `CalculateNormalExeDrop` (ExcellentSystem.cpp:242-416), `GetRandomOption` (1009-1382), `ApplyPentagramElement` (~2238), `CalculatePentagramOptions` (2189-2243), Realm/Character (2651-2783, 2785-2937), item bag C++ (CScriptLoader.cpp 2200-2360, 2961-3506), item bag Lua (`ItemBagScript.lua` 757-955), `LuaCreateItem` (LuaFunction.cpp:8240).

---

## 7. Troubleshooting: an item does not drop

Work through these steps in order.

**1. Read the GameServer startup log.** Since this version the server writes one error line for each problem below. The exact wording may differ; look for the file name.

| Startup error is about | Meaning | What to do |
|---|---|---|
| An ItemDropRateControl.ini tier | Its threshold is not above the earlier ones, so it can never fire | Make the thresholds go up (section 3) |
| An ItemDrop_Realm / ItemDrop_Character DropID | It has no DropLimit item, so it never drops | Add the DropLimit row, or delete the block |
| A drop row in `Item\Drop` whose item (Cat, Index) does not exist | **Not reported yet**: these files load before the item list, and the row stays loaded | Fix Cat/Index using ItemList.xml |
| An EachMonster / SetItem Option value | The code does not understand it | Use a value from section 6 |
| An EventItemMonsterBag row | Its EventType can never be enabled (13, 14, 19, 21) | Delete the row |
| An ItemBag DropSection | UseMode is not -1, so it never runs | Set `UseMode="-1"` |
| An ItemBag DropMode=1 section | It has no Drop elements | Add a Drop, or use DropMode 0 |
| An ItemBag item | The item does not exist | Fix Cat/Index |

**2. Did something earlier take over?** (section 1)
- Does the monster class have a `BAG_MONSTER` line in `ItemBagScript.lua`, or did its spawn give it a bag number? A bag that reports SUCCESS stops the cascade. A DropMode-0 bag whose rolls all fail is still a SUCCESS and drops nothing.
- Quest drops, AI scripts, Blessing Box and Arka War also stop everything after them.

**3. Is there a top attacker?** Summoned monsters never drop. Without a player top attacker, only an item bag (owned by a summoner) can drop.

**4. Can the right cascade tier fire?** Work out the tier chances (section 3). With the live INI, Event and SetItem are 0%.

**5. Is the row eligible?**
- EachMonster: the map is listed in `EachMonsterMapList.xml` (first entry per map wins), MonsterID is the monster's class or `-1` (every monster on the map), and `MonsterElement` is -1 or matches. Missing = 0!
- Level and reset filters: only -1 switches a filter off; a missing value is 0.
- Event rows: the EventType is switched on (section 4.1).

**6. Do relative weights explain it?** A row with a small weight next to large ones is rare by design. A single eligible row always wins. The drop-rate bonus does not help (section 2).

**7. Did a limit block it?**
- DropCountLimit (if enabled): server-wide, until the next reset.
- Realm: server-wide counter per DropID. See the `[RealmDrop] BLOCKED` log lines.
- Character: per character, noon reset, and CheckType rules.

**8. It dropped, but cannot be picked up.**
- Only the owner can loot during `[Common] LootingTime`.
- Character drop CheckType 1/2/3 blocks a picker at the limit (`[CharDrop] PICKUP BLOCKED`).

**9. Zen.** With `ZenDrop.xml Enable="1"` the map must be listed with `Disable="0"`. Zen also needs a tile where zen may lie.

**10. Item bags.**
- Is the bag registered in Lua?
- Is there a file with the 3-digit prefix, and only one?
- Does the `Loading ItemBagFile` log line name the file you expect?
- `BagUseRate` > 0?
- `UseMode="-1"`?
- `MapNumber` written (-1 for all maps)?
- Class flags include the class? Watch CRU, AC/ALC, IK.
- `Count` > 0?
- DropMode 0 Rates are per 10,000.
- Look for `Wrong Item In Bag` in the log.

**11. Your change has no effect.**
- Did you edit the file in the `Data` folder the GameServer actually reads, and not a copy or mirror?
- Did you edit the legacy `Data\Item\ItemBag\` folder? It is not loaded.
- Did you reload the drop files from the GameServer window (or restart)? There is no chat reload for them.

---

## Appendix: issues found in the live configuration (2026-11-03)

**Status legend:**
- **Code handles** = fixed by code in this version; no data change is needed for the described effect.
- **Logged** = reported at startup since this version, but **you must still fix the data**.
- **Fix data** = only a data fix helps.

### A. Breaks drops or rewards

| # | File | Problem | Fix | Status |
|---|---|---|---|---|
| A1 | `Item\Drop\ItemDropRateControl.ini` | `EventItemDropRate = 600` and `SetItemDropRate = 650` are below `EachMonsterItemDropRate = 800`. Event, SetItem and Elemental Symbol drops are 0%. | For example `EventItemDropRate = 850`, `SetItemDropRate = 900` (section 3) | Logged |
| A2 | `Item\Drop\ItemDrop_Realm.xml` | `DropItem` DropID 5 (45 monsters, for example 839, 840, 848) has no `DropLimit` row, so it never drops | Add `<Item DropID="5" MaxCount="..." Cat="..." Index="..." .../>` with the intended item, or delete the DropID 5 block | Logged |
| A3 | `Item\Drop\EachMonsterMapDrop\MonsterMap_(130)_Bag.xml` lines 21, 39, 95, 113 | Item 10,170 (monsters 836, 837, 839, 840) does not exist in ItemList.xml | Correct the Index or delete the rows | Not handled by code yet |
| A4 | 14 EachMonster files (maps 0, 1, 2, 3, 4, 7, 8, 24-27, 40, 51, 57) | `Option="-3"` on 1,089 ring/pendant rows. With OptionDropMode 1 it gives +0; with mode 0 it stores an invalid value. | Replace with `"-2"` (official +0..+12), `"-1"` or `"0"` | Logged |
| A5 | `Scripts\Item\ItemBagScript.lua` lines 505-508 and `Data\ItemBags\700 - *` | Chaos Card mix EventIDs are 1000-1003; the Siege Lord mix uses 1004. The registry maps 1000→700, 1001→701, 1002→702, 1004→703, and there are two files with prefix 700. Results: Chaos Card (1000) gets the LMS loser file, whose Drop has Count=0, so the reward fails. Chaos Card Rare (1002) gets the Mini reward. Chaos Card Mini (1003) is not registered. Siege Lord (1004) gets the Chaos Card Rare reward. | Give `700 - Mix_ChaosCard_Reward.xml` a free unique prefix NNN, then register: `AddItemBag(BAG_EVENT, NNN, 1000, 0)`, keep `701` for `1001`, `AddItemBag(BAG_EVENT, 703, 1002, 0)` (Rare), `AddItemBag(BAG_EVENT, 702, 1003, 0)` (Mini), `AddItemBag(BAG_EVENT, 704, 1004, 0)` (Mix_Lord; first fix its typos and add CRU, see C3) | Code handles the material loss (materials are returned when the reward bag fails); Fix data for the right rewards |
| A6 | `Data\ItemBags\782`-`786` (Doppelganger Golden Chests) | 77 items use the legacy `Sort` meaning (Cat = set id). The code ignores Sort: 36 entries have Cat > 20, 12 more do not exist (they drop nothing but count as SUCCESS), and Sort=1 rows with a valid Cat drop item (Cat, 0). | Rewrite each Item with the real Cat/Index from ItemList.xml | Logged (nonexistent items) |
| A7 | `Data\ItemBags\602`-`606` (Devil Square Rank 1-5 rewards) | `PlayerMaxReset` missing on 30 DropAllows, so only reset-0 players were rewarded | none needed | **Code handles** (missing = MAX) |
| A8 | `Data\ItemBags\602`-`606`, `677`-`686`, `704` | `CRU` missing on 98 DropAllows in 16 files: Crusader never gets these rewards. In `677`-`686` (Hide and Seek, Raffle) `AC`/`ALC` and `IK` are also missing: Alchemist and Illusion Knight are excluded. | Add `CRU="1"` (and `AC="1" IK="1"` in 677-686) to each DropAllow | Fix data |
| A9 | `Kanturu.xml`, Kanturu event config (boss `ItemBag="Maya Hand"` / `"Nightmare"`) | The legacy names resolved to box bags 059/060, so the boss bags 319-321 never ran | none needed | **Code handles** (bags 319-321) |
| A10 | `Event\ArkaWar\ArkaWar.xml`, `TrophySettings/Trophy` | 10 rows use `ItemBag="ArkaWar Booty (N)"`. The value must be a numeric BagID, so every row is disabled (log: `non-numeric ItemBag ... row disabled`), and no booty bag files exist. The trophy exchange is dead. | Create the booty bag files, register their BagIDs in `ItemBagScript.lua`, and write the numeric BagID in `Trophy@ItemBag`. Which bag type the exchange expects is not verified here. | Fix data |
| A11 | `Data\ItemBags\638`-`642` (Golden Goblin, Titan, Tantalos, Erohim, Hell Maine) | `SummonBook DropRate` 300000-600000. The unit is per 10,000, so this means 100%. | Use 3000-6000 for 30-60% | Fix data |

### B. Wrong or dead, but not breaking

| # | File | Problem | Fix | Status |
|---|---|---|---|---|
| B1 | `Item\Drop\EventItemMonsterBag.xml` | 7 rows with EventType 13, 14, 19, 21 (Summon Scroll, Piece of Summoning Scroll, 3 Magic Bells, Maple Play Box) can never drop | Delete them | Logged |
| B2 | `Item\Drop\EventItemMonsterBag.xml` | EventType 12 (Card Deck) is switched on by `ItemDrop_Character.xml Enable="1"`. Once the Event tier works, Card Piece 14,215 (Rate 50000) drops on 5% of Event-tier kills. | Set `Rate="0"` or delete the row if this is not wanted | Fix data |
| B3 | `Item\Drop\EventItemMonsterBag.xml` | Leftover EventType 18 rows for Fire Symbol 14,346 (monsters 743, 744, 745) with no element filter. They would drop next to ElementalSymbol.xml. | Delete them | Fix data |
| B4 | `Item\Drop\EventItemMonsterBag.xml` | An EventType 20 row has `MinLevel="7" MaxLevel="0"`, so it drops level 0..7 | Write the intended level in both | Fix data |
| B5 | `Item\Drop\EventItemMonsterBag.xml` | Rows with `Rate="0"` (EventTypes 9, 10, 15, 16; Special Card of 12) never drop | Intentional or not, check | Information |
| B6 | `Item\Drop\SetItemMonsterBag.xml` | `DropFlag` on maps 31 and 91 is ignored | No XML fix exists. Remove those maps if open drops are not acceptable. | Fix data |
| B7 | `Item\Drop\PentagramItemDropRate.xml` | Six filler rows with `OpenSet="0"` (OpenRate 130 in total) give 0 sockets to 1.3% of random-element pentagrams. The two Count=5 rows (OpenSet 9990 and 10) are equally likely. | Delete the OpenSet=0 rows; express the wanted chance in OpenRate | Fix data |
| B8 | `BlessingBox.xml` (Monster `ItemBagID="900"`) | There is no BagID 900. The file `699` is registered under EventID 900. Latent: the feature is off. | `ItemBagID="699"` | Fix data |
| B9 | `Event\InvasionMonsters.xml` | 151 rows with legacy bag names or an empty `ItemBag`. They load as "no bag" (each name is logged once), so only the bags registered for the monster class apply. | Write a numeric BagID where a specific bag is wanted | Fix data |
| B10 | `ResetSystem.xml` `RewardBagID="60"` | Every reset runs bag 060 (Red Ribbon Box) | Check that this is intended | Information |
| B11 | 244 bag files | `BagUseType` missing, so 0 (ground). 112 of them are INVENTORY bags that drop at the player's feet. The intent is UNVERIFIED. | `BagUseType="1"` where the reward should go to the inventory | Fix data |
| B12 | 330 bag files | 10,727 Items without `Rate`: equal chances among them (no performance cost, see section 5) | Add explicit `Rate` values only if the chances should differ | Optional |
| B13 | Bag typos | `Item@Sakill` (096-101 Seed Capsules, so skill is 0); `Item@MinLevel/MaxLevel` instead of `ItemMinLevel/ItemMaxLevel` (209, 210 Moss Merchant, so level 0); `AddCoin/Ruud@PlayerItemMinLevel/MaxLevel` (700-704); `DropAllow@PlayerItemMinLevel/MaxLevel` (704); element `SUMmmonBook` (163, Enable=0); duplicate attributes in 000 Luck_Box (same values) | Correct the attribute names | Fix data |
| B14 | Dead bag files | `172 Package_Box_A`, `624 Kundun` (not registered; the live Kundun bag 380 gives 3 random set items and no section items), `700 Mix_ChaosCard_Reward` (hidden, see A5), `704 Mix_Lord` (not registered) | Clean up or register | Information |
| B15 | `EachMonsterMapDrop\MonsterMap_(2)_Bag.xml` | All 699 rows write `PlayerMinReset`/`PlayerMaxReset` twice (the first wins; strict XML tools reject the file) | Remove the duplicates | Fix data |
| B16 | `Item\Drop\DropCountLimit.xml` | Placeholder `Item Cat="0" Index="0" MaxCount="100"` caps Kris if the system is enabled | Remove it before enabling | Fix data |

### C. Read-but-unused settings and wrong headers

| # | File | Item | Status |
|---|---|---|---|
| C1 | `ItemDropRateControl.ini` | `DebugMode`, `MasteryEquipmentInGeneralDrop`, `MasteryEquipmentInLOTDrop`, `ItemDisappearTime`, `ItemLootingTime`, `QuestZenMultipler` do nothing. The comments "greater than", `\Data\Items\` and the ZenDropMultipler formula are wrong. | Information |
| C2 | `EventItemDrop.ini` | `FireCrackerUseEffectOnly`, `HeartEvent`, `HeartMaxDropCountPerDay`, `HeartDropRate`, `AutumnEvent`, `XMasStartEvent`, `NewYearEvent`, `MonsterTypeLevel1-4`, `WingSolutionDrop`, `2nd/3rd/4thWingSolutionAddValue` do nothing. The `BoxOfLuckEvent` comment says "Medals". | Information |
| C3 | `Data\ItemBags\704 - Mix_Lord` | DropAllow `PlayerItemMinLevel/MaxLevel` (unread). Since this version the missing `PlayerMaxLevel` reads as MAX, so everyone qualifies. Rename the attributes, and add CRU, before registering it (A5). | Fix data |
| C4 | `SocketItemDropRates.xml` | `TotalWeaponSocketLimit`, `SocketMix` are not read by the drop loader | Information |
| C5 | All drop XML headers that document Exc `-10` | They say it draws from MasteryExcOptions.xml. It means "no options, no legendary bonus". | Information |
| C6 | `ItemDrop_Realm.xml`, `ItemDrop_Character.xml` headers | They document Exc `-2`/`-3;X`/`-10`/ID lists and Option `-2`/OptionDropMode (not supported); Realm "per character" (it is server-wide); `DropItem::Item Cat/Index/Level` (not read); "missing DropLimit = unlimited" (it never drops); the Realm file has a "CharacterItemDrop" heading | Information |
| C7 | `AllMonsterBag.xml`, `EventItemMonsterBag.xml`, `SetItemMonsterBag.xml` headers | "max individual rate is 1000000" (AllMonster/SetItem rates are relative). The Event header leaves out `MonsterElement`. SetItem Luck/Skill rates are named wrongly. | Information |
| C8 | `EachMonsterMapList.xml`, `### Each Bag System Description ###.txt` | Path `\Data\Items\Drop` is wrong. The description says Rate is absolute (it is relative), "SocketCount 0 → SocketSystem.xml" (the code needs `0;0`, and the file is SocketItemDropRates.xml), and does not mention `-3`. | Information |
| C9 | `ZenDrop.xml` | The header says `MapNumber` (the attribute is `Number`) and `ZendDrop.xml` | Information |
| C10 | `DropCountLimit.xml` | Table name `IGC_ItemDropCountLimit_Data` (real: `item_drop_count_limit`); `/	Enable` typo | Information |
| C11 | `Monster_DropCondition.xml` | ItemLevel described as exact (it is a minimum); "100 conditions in total" (no such cap) | Information |
| C12 | `PentagramItemDropRate.xml` | The OpenSet draw is described but not implemented; "OpenSet=0 records are ignored" is wrong; `WaterDrop` is missing from the header | Information |
| C13 | `Data\ItemBags\### Item Bags System Description ###.txt` | SummonBook unit and item; UseMode 0/1 (only -1 runs); DropMode and Item@Rate not documented; "evolution" class check; weighted DropAllow (all run); Luck -1 = 50% and Skill -1 = 50% (both wrong); BagUseType "event only"; SetItemRate on event bags; Party* and BagUseEffect do nothing; OptSlotInfo is never read; ErrtelRank default 0; the "Ruud only" recipe; ItemList path; headers point to `\Data\Item\ItemBag` | Information |
| C14 | `EachMonsterMapList.xml` | Map files 15, 16, 17, 32 are commented out; 35 and 69 are not listed. 20 bag files (122-143) have no header. | Information |
