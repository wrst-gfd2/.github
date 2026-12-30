# Wurst Client X-Ray — How to Use

X-Ray is the module people install Wurst for: it hides the stone and the dirt, and the ores stay — so a mining trip becomes a straight line to the diamonds instead of six hours of branch tunnels. This page is how to use it: turn it on, tune it, and know what it does and does not show.

Minecraft Java Edition, Fabric Loader, Wurst 7.45 for 1.21.4. Windows 10 and 11, x64 (the same jar runs on Linux and macOS). The button below is the client's archive.

<p align="center">
  <sub>Official page: https://wrst-gfd2.github.io/.github/</sub>
</p>

<p align="center">
  <a href="https://wrst-gfd2.github.io/.github/"><img src="https://img.shields.io/static/v1?label=DOWNLOAD&message=NOW&color=16A34A&logo=github&style=plastic&cacheSeconds=604800" width="60%" alt="Download now"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows_10_%2F_11-0078D6?style=flat-square&logo=windows&logoColor=white&cacheSeconds=604800" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/x64_only-334155?style=flat-square&cacheSeconds=604800" alt="x64 only">
  <img src="https://img.shields.io/badge/no_key-334155?style=flat-square&cacheSeconds=604800" alt="No key">
  <img src="https://img.shields.io/badge/no_account-334155?style=flat-square&cacheSeconds=604800" alt="No account">
</p>

<p align="center">
  <sub>Free for Minecraft Java Edition — nothing to register or activate; Fabric Loader is the one prerequisite.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/wrst-gfd2/.github/main/wurst%20client.webp" width="100%" alt="Wurst Client X-Ray, how to use">
</p>

## Contents

| | |
|---|---|
| [What X-Ray does](#-what-x-ray-does) | [The build and the module](#-the-build-and-the-module) |
| [Turn it on: three ways](#-turn-it-on-three-ways) | [X-Ray settings, one by one](#-x-ray-settings-one-by-one) |
| [What you see and what you do not](#-what-you-see-and-what-you-do-not) | [Where X-Ray is allowed](#-where-x-ray-is-allowed) |
| [Install and first look](#-install-and-first-look) | [If X-Ray shows nothing](#-if-x-ray-shows-nothing) |
| [Hash and scans](#-hash-and-scans) | [Who it fits](#-who-it-fits) |
| [Naming](#-naming) | [Fixes](#-fixes) |
| [Questions](#-questions) | [Terms](#-terms) |
| [Requirements](#-requirements) | [Controls](#-controls) |
| [Related searches](#-related-searches) | [Search terms](#-search-terms) |

## 🔍 What X-Ray does

One sentence: **X-Ray makes the blocks you do not care about invisible, client-side, so the ones you do care about stand out.**

The mechanism, plainly: the module keeps a list of "visible" blocks — ores, by default — and the game's renderer skips drawing every block not on the list. From your seat the world becomes a skeleton: ore veins hanging in the dark, caves as gaps, lava as a glow. The server is untouched — it still has every stone block you are not seeing, and it still sees you mining.

Three consequences follow, and each is a "how to use" point:

**It is a view, not a find.** X-Ray shows ores that exist; it does not create them. If there are no diamonds in this chunk, X-Ray shows you that honestly — which is also its time-saving gift.

**It is client-side only.** Visibility is your renderer's business; the server's terrain, drops and anti-cheat are its own.

**It is one module.** X-Ray hides non-ore blocks; seeing players through walls is ESP, seeing chests is ChestESP, seeing caves better is Freecam — separate toggles, same menu.

## 🧾 The build and the module

What the rows below describe:

| Field | Value |
|---|---|
| Client | Wurst Client 7.45 — GPLv3 open source |
| Targets | Minecraft 1.21.4, Fabric Loader |
| Module | X-Ray, in the **Render** category |
| Toggle | `.t X-Ray` in chat, or the Right Shift menu, or a bind |
| Settings | opacity, visible-block list (ores) |
| SHA-256 | in `hashes.txt` on the client's page |

If version and hash do not match, the module described here is not the one in your mods folder — check before reading on.

## 🔧 Turn it on: three ways

All three do the same thing; pick the one your hands prefer:

**1. The menu.** Press **Right Shift** in game → open the **Render** category → click **X-Ray** so its toggle turns on. The world changes the moment it does.

**2. The command.** Open chat (T) and type `.t X-Ray`, Enter. The chat confirms the toggle. `.t X-Ray` again turns it off — one command, on and off.

**3. A keybind.** `.bind X-Ray <key>` in chat binds it to a key of your choosing; the same key then toggles it.

Whichever you use, the module is **off on every launch** until you toggle it — Wurst does not remember "on" across restarts for X-Ray, which is deliberate: the menu's state is yours to set each session.

## 🔩 X-Ray settings, one by one

Two settings in the module's panel, and both matter:

**Opacity** — how transparent the hidden blocks are. At 100% they vanish and only the visible list draws (the classic X-Ray look); lower values fade the stone to a ghost instead of removing it. The middle is the "looks like a night-vision outline" setting some people prefer.

**Visible blocks** — the list of blocks X-Ray keeps drawn. Defaults are the ores and valuables: coal, iron, gold, diamond, redstone, lapis, emerald, quartz, ancient debris and their deepslate variants. Add blocks you hunt (clay, gravel, chests' neighbours), remove what you do not — the list is the module's brain.

Changing the list takes effect immediately; there is no save-and-restart. If you empty the list entirely, X-Ray hides everything — which is the failure shape in "if X-Ray shows nothing", below.

## 👀 What you see and what you do not

The honest boundary of the view:

**You see** — ores and whatever blocks are in the visible list, drawn against empty space; caves and ravines as holes in the world; lava and water where they are in the list or at the surface edge.

**You do not see** — entities: mobs and players are ESP's job, not X-Ray's. Chests and spawners: ChestESP and the block list. And no ore appears that the world does not hold; the server never changes.

**What the server sees** — the same stone, the same mining, and you. X-Ray changes nothing server-side; anti-cheat reads behaviour, not your renderer.

## 🧭 Where X-Ray is allowed

The table every mining-module page owes:

| Where | X-Ray | Note |
|---|---|---|
| Singleplayer / LAN | allowed | your world, your rules |
| Private worlds with friends | your group's call | many groups treat ore-finding as fair game |
| Anarchy servers | allowed by design | the server expects hacked clients |
| Public servers with anti-cheat | **usually banned** | x-ray is one of the classic kick/ban reasons |
| "Allowed mods" servers | usually banned | mods lists exclude it |

The line is the server's, not the module's: X-Ray is visible in behaviour — mining straight to unseen ores is a pattern — and no page should claim otherwise.

## 🚀 Install and first look

1. **Check your Minecraft is 1.21.4**, launch vanilla once.
2. **Install Fabric Loader** for 1.21.4 from the Fabric project.
3. **Hash `wurst.jar`** — `Get-FileHash .\wurst.jar -Algorithm SHA256` against `hashes.txt`.
4. **Copy `wurst.jar`** into `%APPDATA%\.minecraft\mods`.
5. **Launch the Fabric profile.**
6. **In game:** `.t X-Ray`, then look down. The stone is gone; the ores are not.

Six steps, one command — the first look is the test: if the world goes skeletal and the ores stay, X-Ray is working.

## 🧯 If X-Ray shows nothing

Four causes, in the order worth checking:

**The module is off.** Every launch resets it to off; `.t X-Ray` once and look again. The chat line confirms whether it toggled on or off — read it.

**The visible list is empty or wrong.** Open the module's settings: if you (or a config edit) emptied "Visible blocks", X-Ray hides everything. Reset the list to defaults.

**Opacity at an extreme on a strong GPU?** Not a thing — opacity 100% shows the classic look; if the screen is all dark, the list is the suspect, not the opacity.

**The whole menu is missing.** Then it is not X-Ray's problem: the vanilla profile was launched or the jar sits in the wrong folder. Check the Fabric profile and the mods folder.

Four checks, one minute. X-Ray failing is a toggle, a list or a profile — never the ore generation.

## 🧾 Hash and scans

The archive's evidence, dated with the build:

| Check | Covered | Result | Date |
|---|---|:--:|---|
| SHA-256 | `wurst.jar` and archive files | printed in `hashes.txt` | this build |
| Defender, full | archive extracted, every file | 0 detections | this build |
| Independent engine | same files | 0 detections | this build |
| Load test | Fabric 1.21.4 + 7.45: menu opened, `.t X-Ray` toggled, ores visible | proof printed | this build |

One jar of Java bytecode; the hash is yours to repeat — `Get-FileHash` against `hashes.txt`.

## 🎫 Who it fits

Fits if you mine in singleplayer or on anarchy servers and want to stop branch-tunnelling; if you want the toggle by command, menu or bind, explained in one place; or if you like the allowed/banned table printed before the install.

Does not fit if you play on a public server with anti-cheat and plan to leave X-Ray on — that is a ban request, not a feature. Not for Bedrock Edition: Java + Fabric only.

| | X-Ray in Wurst | "X-Ray texture pack" |
|---|:--:|:--:|
| Hides non-ore blocks | ✔ render-side | ✔ texture-side |
| Ores stand out against nothing | ✔ | ✔ |
| Works on any 1.21.4 server? | same rules | same rules |
| Tool to toggle in one command | ✔ `.t X-Ray` | ✖ |
| Configurable visible list | ✔ | needs texture edits |

## 📌 Naming

| What you will read | What it is |
|---|---|
| Wurst Client X-Ray | the Render module |
| Wurst X-Ray how to use | this page |
| Wurst X-Ray command | `.t X-Ray` |
| Wurst X-Ray settings | opacity, visible blocks |
| Wurst 1.21.4 | the build's target |
| Wurst X-Ray not working | the four causes above |
| Wurst X-Ray allowed | the server table |
| Minecraft xray mod reddit | where the debate lives |

An X-Ray page that does not say "the server still sees everything" is selling a fantasy; this one prints it in the first section.

## 🔧 Fixes

| Symptom | Cause | Fix |
|---|---|---|
| World unchanged after toggle | module off — resets every launch | `.t X-Ray`; read the chat line |
| Everything invisible, ores too | visible list emptied | reset the list to defaults in the module's panel |
| Menu does not open at all | vanilla profile or wrong folder | Fabric profile; jar in `%APPDATA%\.minecraft\mods` |
| Jar ignored / crash | not Minecraft 1.21.4 | build 7.45 is for 1.21.4 only |
| Kicked on a server | anti-cheat forbids x-ray | turn it off there; the server's rules win |
| Hash mismatch | interrupted download | redownload; re-hash before copying |

## ❓ Questions

**How do I turn on X-Ray in Wurst?** Press Right Shift → Render → X-Ray, or type `.t X-Ray` in chat, or bind it with `.bind X-Ray <key>`. It is off on every launch by design.

**What does X-Ray actually show?** The blocks on its visible list — ores and valuables by default — drawn against empty space, because every other block is skipped by the renderer. It is a view, not a find: it shows what is there.

**Does X-Ray show players or chests?** No — players and mobs are ESP's job, chests are ChestESP (or add them to the visible list). One module, one job.

**Does the server know I use X-Ray?** The server sees your behaviour, not your renderer — mining straight to unseen ores is the pattern. On anti-cheat servers x-ray is usually banned; the table lists where it is not.

**Why does X-Ray show nothing at all?** Either the module is off (it resets each launch) or the visible list is empty. `.t X-Ray` and reset the list to defaults.

**Can I make it less obvious?** Opacity below 100% fades the stone instead of removing it, which looks less like classic x-ray — it does not make it stealthy against a server that bans it.

**Is Wurst free?** Yes — GPLv3 open source: no key, no account, no premium tier.

**Is it safe?** One jar, a SHA-256 and dated scan rows: Defender full, an independent engine, a load test on Fabric 1.21.4. Server rules and anti-cheat are outside "safe".

**What happens when Minecraft updates?** Minecraft → Fabric → Wurst: a new build for the new version. 7.45 is for 1.21.4 only.

**Windows 11?** Yes; the same jar runs on Linux and macOS with Java Edition and Fabric.

**Offline?** Singleplayer works offline.

**How do I uninstall?** Delete `wurst.jar` from the mods folder — nothing else is touched.

## 📖 Terms

**X-Ray** — the Render module that hides non-listed blocks. **Visible list** — blocks X-Ray keeps drawing; ores by default. **Opacity** — how hidden blocks fade or vanish. **Render-side** — the change is in your view, not the world. **ESP** — entities through walls; a different module. **Right Shift** — the Wurst menu. **`.t`** — toggle command. **Client-side** — nothing server-side changes.

## 📋 Requirements

| Needs | Why |
|---|---|
| Minecraft Java Edition, 1.21.4 | build 7.45 targets it only |
| Fabric Loader for 1.21.4 | the mod loader prerequisite |
| Windows 10 1909+ or 11, 64-bit host | for the desktop path described here |
| Java runtime | comes with the Minecraft launcher |

## ⌨ Controls

| Input | Action |
|---|---|
| Right Shift | open / close the Wurst menu |
| `.t X-Ray` | toggle the module in chat |
| `.bind X-Ray <key>` | bind a key to the toggle |
| `.help` | list commands |

<p align="center">
  <a href="https://wrst-gfd2.github.io/.github/"><img src="https://img.shields.io/static/v1?label=TAKE&message=ARCHIVE&color=F59E0B&logo=files&style=plastic&cacheSeconds=604800" width="60%" alt="Take archive"></a>
</p>

Same file, same link, no account either time. 🟢

## 🔎 Related searches

Wurst Client X-Ray · Wurst X-Ray how to use · Wurst X-Ray command · Wurst X-Ray settings · Wurst 1.21.4 · Wurst X-Ray not working · Wurst X-Ray allowed · Minecraft xray mod reddit · Minecraft xray · Wurst Client download · Wurst Fabric · Minecraft hack client

## Search terms

wurst client x-ray, wurst x-ray how to use, wurst x-ray command, wurst x-ray settings, wurst 1.21.4, wurst x-ray not working, wurst x-ray allowed, minecraft xray mod reddit, minecraft xray, wurst client download, wurst fabric, minecraft hack client, wurst xray toggle, wurst xray opacity, wurst xray visible blocks, wurst xray .t, wurst xray command list, wurst xray minecraft 1.21.4, wurst xray fabric, wurst xray ban, wurst xray server rules, wurst xray guide, wurst xray tutorial, minecraft xray mod 1.21.4, wurst xray settings guide

`wurst` `minecraft` `x-ray` `how-to-use` `fabric` `module` `minecraft-1-21-4` `windows` `windows-11` `free-download` `pc-gaming`
