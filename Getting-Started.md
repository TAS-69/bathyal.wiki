<img src="https://raw.githubusercontent.com/TAS-69/bathyal/main/assets/sec-build.svg" alt="Getting started" width="100%">

# Getting Started

## What you need

| | |
|---|---|
| **Minecraft** | Java Edition **1.21.1**, bought and owned separately — nothing of Mojang's is distributed with the pack |
| **Loader** | **NeoForge 21.1.250**; the launcher installs it from the package |
| **Java** | **21** (the launchers below provide it) |
| **Launcher** | anything that imports a Modrinth `.mrpack`: **Prism Launcher**, the **Modrinth App** or **ATLauncher** |
| **Memory** | **8 GB** allocated is a sensible starting point |

**Distant Horizons** ships at a **64-chunk** level-of-detail radius and is by a wide margin the heaviest thing in the
pack. If the game struggles, turn it down first. The **Nostalgia** shader is installed but **off by default**; turn it
on under *Video Settings → Shader Packs* if your machine can carry it.

## Installing

1. Download the latest `.mrpack` from **[GitHub Releases](https://github.com/TAS-69/bathyal/releases)**.
2. **Prism Launcher:** *Add Instance → Import → Modrinth pack*, and pick the file.
   **Modrinth App:** *Import → From file*. **ATLauncher:** import it as a Modrinth pack.
3. Let it resolve. The first import needs an internet connection and a few minutes: almost every mod is downloaded
   from its author's own page at this point rather than carried in the file (see
   [Credits and Licences](Credits-and-Licences)).
4. Launch. The first world load is slow — the terrain is read from image data rather than generated from noise.

**Each release replaces the last.** Worlds are not carried between builds during the alpha: identifiers, the world
format and progression all change. Start a new world with each new build, and do not get attached to it.

## Making a world

World creation asks only for a **name**. Game mode, difficulty, seed, cheats, the bonus chest, game rules and world
type are fixed: every world is the same canonical map, played in survival. Item cheating through JEI is disabled; JEI
is there to look things up.

## Making a character

The first time you enter a world you are taken through a short creation sequence.

1. **Prologue** — six illustrated pages of the world's recorded history. You can skip it; it is also summarised in
   [History and Lore](History-and-Lore).
2. **Race** — one of six peoples: Human, Elf, Prowler, Packer, Hare or Drakara. Each card shows the race's home and
   climate, its traits, its activated ability, its starting Bits and the disciplines it learns more slowly. See
   [Races](Races).
3. **Appearance** — sex, build, height and bulk; skin tone; eyes, brows, nose, blush, freckles and lip colour; hair
   style and colour; facial hair; and the race's own features — ears or horns, tail, fur or scale colour, accents and
   markings — with a live preview. What you choose is what everyone in the world sees, and they react to it.
4. **Calling** — your former vocation, from 23. A calling sets your starting kit, puts you on the first node of its
   skill tree and, for some trades, gives you a working start in them. It never locks anything. See
   [Callings](Callings).
5. **The Death Contract** — **Easy**, **Normal** or **Hard**. It decides what happens to your belongings when you
   die, and also how quickly you learn (Easy ×1.10, Normal ×1.05, Hard ×1.00). It is chosen once and cannot be
   changed. See [Survival](Survival#death).

You then wake at the edge of a settlement in your people's part of the world, with five loaves of bread, your
calling's kit and your race's starting Bits. A Drakara always begins in Suraza.

## Controls

The pack ships its own defaults; all of them can be rebound in *Options → Controls*.

| Key | Does |
|---|---|
| **Left Shift** | Sprint |
| **Left Alt** | Crouch (toggle) — also used for stealth, pickpocketing and theft |
| **N** | Your race's activated ability |
| **B** | Wallet |
| **J** | Journal |
| **K** | Ship's books (crew, routes and command) |
| **G** | Recall whistle — call your ship round to nearby water |

The inventory also has three Bathyal tabs: the **Start Guide** (a primer on the first days), the **Wallet** and the
**Journal**. Only Bathyal's own styled lines appear in chat.

## Your first hours

- **You start untrained.** Anyone may gather twigs, dry shrubs, flowers, grass for seeds and loose pebbles, and hunt
  small game such as chickens and rabbits. Everything else can be attempted — it is just three times as slow and
  yields a fraction. See [Skills and Progression](Skills-and-Progression).
- **Twigs and pebbles are your first materials.** Four twigs make a twig bundle and four bundles make a plank; four
  pebbles make a pebble pile and four piles make cobblestone. A crafting table is four planks, as usual.
- **Water must be made safe.** Make a **waterskin** from twigs and leather or rabbit hide, build a **fireplace** from
  twig bundles over pebble piles, and boil your water on it. The Start Guide's *Clean Water* page walks through it.
- **Eat what keeps.** Food spoils; bread, dried food and salted provisions last longer.
- **Stay near people at first.** Settlements soften the weather a little, have shops, inns and work, and hostile
  creatures do not spawn close to them or along the roads.
- **Talk to people.** Any resident can be talked to. Most will point a newcomer towards their land's main story, and
  towns are full of odd jobs. See [Quests and Conversation](Quests-and-Conversation).
- **Mind where you are.** Your race changes how a town treats you. A Drakara in Alderyn, or a demi-human in a high
  street, will feel it in prices and greetings. See [Factions and Faiths](Factions-and-Faiths).
