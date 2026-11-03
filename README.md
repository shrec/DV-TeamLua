# DevEmu Lua and MUPF Developer Documentation

Public documentation for developers who build server scripts and server-delivered client UI plugins for DevEmu MU Online. It also holds configuration guides for server administrators.

## Server administration

Configuration guides for administrators and testers who edit the GameServer data files. Each rule in them was checked against the GameServer code.

| Guide | English | Русский |
|---|---|---|
| Monster drops: what drops when a monster dies, every drop file and attribute, rate units, troubleshooting | [Monster Drop System](docs/Monster-Drop-System.md) | [Система дропа монстров](docs/Monster-Drop-System.ru.md) |
| Item bags: boxes, boss and event rewards, the bag registry, every bag file element, troubleshooting | [Item Bag System](docs/Item-Bag-System.md) | [Система item bag](docs/Item-Bag-System.ru.md) |

## Choose the correct development model

| You want to build | Start here |
|---|---|
| A normal GameServer Lua script that uses the full engine API | [Getting Started](docs/Getting-Started.md) |
| A server-managed plugin with an in-game HTML/CSS/JavaScript UI | [MUPF System Overview](docs/MUPF-Client-System-Overview.md) |

MUPF is a separate plugin contract. It does not replace ordinary GameServer Lua scripts, and it is not the legacy `Data/LuaUI` delivery path.

## Server-side Lua reference

- **[Server Lua Functions](docs/Server-Lua-Functions.md)** — code-generated reference for all exported engine functions, including exact argument counts.
- [Server Callbacks](docs/Server-Callbacks.md) — event hooks, parameters, and return values.
- [Server Global Functions](docs/Server-Global-Functions.md) — narrative API reference grouped by topic.
- [Player Structure](docs/Player-Structure.md) — player getters and setters.
- [Monster Structure](docs/Monster-Structure.md) — monster access, spawn, and iteration.
- [Item Structures](docs/Item-Structures.md) — inventory, item delivery, and Gremory Case.
- [Database Structures](docs/Database-Structures.md) — asynchronous SQL patterns.
- [Scheduler](docs/Scheduler.md) — timers, daily jobs, cooldowns, and periodic work.
- [Project Layout](docs/Project-Layout.md) — script folders, `ScriptMain`, and require paths.

## MU Plugin Framework (MUPF)

MUPF combines private GameServer Lua with a client UI made from HTML, CSS, JavaScript, SVG, and supported raster images. Approved client assets are delivered by the GameServer when the player connects; plugin developers do not ship native client DLLs.

Read these in order:

1. **[MUPF System Overview](docs/MUPF-Client-System-Overview.md)** — architecture, lifecycle, scope, and current implementation status.
2. **[Writing Plugins](docs/Writing-Plugins.md)** — practical tutorial and reusable patterns.
3. [MUPF Plugins](docs/MUPF-Plugins.md) — authoritative manifest, permissions, deployment, limits, and packaging contract.
4. [MUPF Server API](docs/MUPF-Server-API.md) — `PluginRegister`, `OnInvoke`, `host`, and `ctx:*`.
5. [MUPF Client API](docs/MUPF-Client-API.md) — `MUPF.invoke`, rendering, input, windows, CSS, and images.

> Documentation status: the core MUPF contract was audited against `dev` on **2026-08-31**; inventory deletion and asynchronous SQL behavior were rechecked on **2026-09-20**. The wiki documents only shipped API behavior and marks incomplete features as provisional.
