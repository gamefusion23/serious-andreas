# Serious Andreas 0.16.0

**by GameFusion**

# WHAT YOU NEED TO PLAY

## 1. GTA SAN ANDREAS FOR PC, VERSION 1.0 US OR 1.01 EU
## 2. SERIOUS SAM 2, INSTALLED
## 3. WINDOWS 10 OR 11

**THE STEAM / ROCKSTAR LAUNCHER VERSION OF SAN ANDREAS (2.0 AND LATER) AND THE DEFINITIVE EDITION DO NOT WORK.**

**How to install / Как установить:** https://github.com/gamefusion23/serious-andreas/blob/main/INSTALL.md

Serious Andreas is a free, non-commercial fan-made modification for Grand Theft Auto: San Andreas.
Press one key and you play San Andreas as Serious Sam from Serious Sam 2: his first-person view, his weapons, his HUD,
his movement, three of his vehicles and his dinosaur.

Players must provide their own copies of both games. This project does not distribute original game files.

Serious Andreas is an independent fan project and is not affiliated with, endorsed by, or sponsored by Rockstar Games,
Take-Two Interactive, Croteam, or any publisher of Serious Sam 2. All trademarks and copyrights belong to their
respective owners.

> **Please read first: Serious Andreas is an early fan project in active development.** You may run into bugs. The game
> can crash or close, a mission can behave oddly, the mod can clash with other San Andreas mods (CLEO, Mod Loader, ENB,
> widescreen / windowed-mode plugins ...), and Windows or an antivirus can warn about the launcher. **Keep a copy of
> your saves** (`Documents\GTA San Andreas User Files`) before you play.

## Start
1. Unpack the ZIP into a folder of its own (for example `Documents\Serious Andreas`).
2. Start `SeriousAndreas.exe`. It looks for both games by itself. If it does not find one, it asks you once for its folder:
   San Andreas is the folder with `gta_sa.exe`, Serious Sam 2 is the folder with the `Bin` folder and the `.gro` files.
3. Start a new game or load your save.
4. On foot, press **`]`** (on a Russian keyboard `Ъ`). Press it again to go back to San Andreas.

You can also give the folders yourself:
`SeriousAndreas.exe --game "<GTA San Andreas folder>" --sam "<Serious Sam 2 folder>"`

**How it runs:** `SeriousAndreas.exe` starts your `gta_sa.exe` and loads `seriousandreas.dll` into it (DLL injection).
Nothing is written into the game folders. Serious Sam 2 is never started or changed: the mod only reads its models,
textures and sounds. Some antivirus programs warn about programs that load a DLL into another program; compare the ZIP
with the SHA-256 sum given with the release.

## What is in it
- **Sam's view:** first person with his hands and weapons, or from behind (`H`) with his own model and animations.
- **15 weapons** with their own models, animations, sounds, reloading, charging, projectiles and explosions. You have
  all of them from the start, with full ammo. Ammo is filled up again when you load a save or start a new game.
- **Two weapons at once:** any two (`X`), one on each mouse button.
- **Sam instead of CJ:** also with Sam's view off and in the cutscenes.
- **Sam's HUD and movement:** health, armour, oxygen, ammo, running, jumping and swimming. No damage from falls.
- **Sam's death:** seen through his own eyes, with his own cry. Being arrested stays as in San Andreas.
- **Three vehicles and a dinosaur:** the flying saucer and the hover fighter hover and shoot, the rolling ball runs over everything in its way, the dinosaur runs, jumps and spits fire.
- **Sam's machine gun turret in two missions:** where San Andreas puts CJ at a minigun on its stand (Zero's *Air Raid* and *Up, Up and Away!*), Sam sits in his own turret instead.
- **Lives:** Sam starts with three. If he dies with a life left, the fire button brings him back on the spot and the mission goes on. With none left it is game over: the hospital, and the mission is failed.
- **Six power-ups** that fall out of San Andreas' own crates and boxes when they are broken.
- **Sam's hearts, armour and extra lives:** they fall out of broken crates too, and stand where San Andreas has a heart or an armour of its own.
- **Sam's voice:** what he says about a new weapon, a mission, a ride, and his cries of pain. CJ is silent then, except in the cutscenes and the talks of the missions.
- **Damage to the world:** street lamps and traffic lights fall from his blasts, his weapons hit people through the car's glass, and most of them tear off fire hydrants. Two shots through the scope of the sniper rifle bring down a helicopter or a plane.
- **Basketball:** Sam's secret from Serious Sam 2, on San Andreas' own courts.

The damage of some weapons and of the two flying vehicles is higher than in Serious Sam 2, so that they feel strong in San
Andreas.

## Keys (Sam's view, on foot)
| Key | What it does |
|---|---|
| `]` (`Ъ`) | Sam's view on / off |
| `` ` `` (`Ё`), left of `1` | with Sam's view off: CJ looks like Sam / like himself |
| `H` | from behind / from his eyes |
| `LMB` | fire (hold to charge the Zap gun, the cannon and the grenade launcher) |
| `RMB` | sniper scope; with two weapons: fire the left one |
| `MMB` | throw a hand grenade |
| `1`-`9`, mouse wheel | choose a weapon (the same number again: the second weapon on it) |
| `R` | reload the Colts |
| `X` | two weapons at once on / off |
| `Z` (hold) | the numbers and the wheel choose the left weapon |
| `K` | the jump shoes on / off: jump over walls and onto roofs |
| `E` | take the basketball or a thing of up to 201 kg (with the Serious Strength up to 1000 kg, light vehicles too), put it down; hold and release `LMB` to throw it |

Moving, jumping and ducking use your San Andreas keys.

| Number | Weapons |
|---|---|
| `1` | circular saw |
| `2` | Colts, Zap gun |
| `3` | automatic shotgun, double-barrelled shotgun |
| `4` | Uzis, minigun |
| `5` | rocket launcher, grenade launcher |
| `6` | plasma rifle, beam gun |
| `7` | sniper rifle, Klodovik |
| `8` | cannon |
| `9` | Serious Bomb |

The Serious Bomb kills everyone around and blows up the vehicles too. Your gang and the friends of a mission are spared.

## Vehicles
Type the word in the game, like a San Andreas cheat code. The vehicle appears next to you; get in and out with the
usual vehicle key.

| Word | Vehicle |
|---|---|
| `SAMSAUCER` | flying saucer |
| `SAMJET` | hover fighter |
| `SAMBALL` | rolling ball |
| `SAMDINO` | dinosaur |

The mouse turns, the moving keys drive, the jump key jumps, `LMB` fires. The ball has no gun: Sam runs inside it, and the
faster it rolls, the higher it jumps. The dinosaur runs where the moving keys tell it and spits a fireball every 1.5 seconds.

## Power-ups
Break San Andreas' crates and boxes: about every second one has a power-up in it (`CrateChance` in the settings). Walk
over it to take it. Each works for 60 seconds.

| Power-up | What it does |
|---|---|
| Serious Damage | your weapons do four times the damage |
| Serious Speed | you run twice as fast |
| Serious Jump | you jump about 40 metres high (the same as the jump shoes on `K`) |
| Serious Strength | you lift and throw things up to 1000 kg |
| Invulnerability | nothing hurts you |
| Invisibility | people and the police do not notice you |

## Hearts and armour
A crate without a power-up has one of these in it (`HeartChance` in the settings). The rare little Sam is an extra life.

| | Smallest | Small | Medium | Large | Biggest | Super |
|---|---|---|---|---|---|---|
| Health | +5 | +10 | +25 | +50 | +100 | - |
| Armour | +5 | +10 | +25 | +50 | +100 | +200 |

They go up to 100; the smallest ones, the biggest health and the super armour go up to 200. What Sam does not need stays there.

## Basketball
In Sam's view his hoop and ball stand where San Andreas has a hoop on a post: Grove Street, the courts of East Los Santos
and Willowfield, and the courts of Las Venturas. Look at the ball, press `E`, aim, hold `LMB` for power and release it.
A goal brings the crowd's cheer and Sam's treasure chest; the chest is only for show, it gives nothing. San Andreas' own
basketball is there when Sam's view is off.

## Settings
`%LOCALAPPDATA%\SeriousAndreas\seriousandreas.ini`: keys, mouse sensitivity, and San Andreas' map, money, clock and stars
in Sam's view (`Map=1`, `Info=1`), CJ's own voice (`[voice] Sam=0`).

## Sam in CJ's place
With Sam's view off, and in the cutscenes, CJ looks like Sam too. The mod makes this model itself from your installed Serious
Sam 2 every time the game starts (its pictures are kept in `%LOCALAPPDATA%\SeriousAndreas\skins`). CJ's clothes, hair and
muscles are not seen then, he keeps his voice in the cutscenes, and Sam's mouth does not move in the cutscenes. The key left of `1` (`` ` ``, `Ё`) switches
between Sam and CJ at any time; the mod remembers it. In a cutscene that already runs it does not change. If you have your own San Andreas skin, put it into that folder as `sam.dff` and `sam.txd`.

## If Windows or your antivirus stops it
- **"Windows protected your PC"**: `SeriousAndreas.exe` is new and not signed. Click **More info**, then **Run anyway**.
- **The antivirus removed `SeriousAndreas.exe` or `seriousandreas.dll`**: compare the ZIP with the SHA-256 sum on the
  release page, then restore the file or unpack the ZIP again.
- **"This gta_sa.exe is not supported"**: your San Andreas is another version. You need 1.0 US or 1.01 EU.

## Known limits
- Single player only.
- The mod is made and played on San Andreas 1.01 EU and Serious Sam 2 version 2.100. Version 1.0 US of San Andreas is
  supported too, but the author has not played on it yet.
- Serious Sam 2's enemies and its ammo pickups are not in the mod.

## Uninstall
Delete the mod's folder and `%LOCALAPPDATA%\SeriousAndreas`. The game folders were never changed.

## Reporting a problem
Open an issue: https://github.com/gamefusion23/serious-andreas/issues - write your San Andreas version, what you did and
what happened, and attach `%LOCALAPPDATA%\SeriousAndreas\seriousandreas.log`. Its folder paths may show your Windows user
name: blank it out first.

## License
Serious Andreas is free to download and play. All rights to the Serious Andreas code are reserved by its author; no
open-source license is given. This covers only Serious Andreas itself, not the games, their content or their trademarks.
Third-party components: see `THIRD_PARTY_NOTICES.txt` and `CREDITS.md` in the ZIP.
