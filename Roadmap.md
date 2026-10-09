<img src="images/art/hero-roadmap.svg" alt="Roadmap" width="100%">

Bathyal is an alpha. This page follows every public build and shows what is built, what has been tested and what is
still to come. There is no promised release schedule.

**Current public build:** [v0.11.31](https://github.com/TAS-69/bathyal/releases/tag/v0.11.31) · **Last updated:**
2026-10-09

Core systems in this build have passed basic play checks. Controlled engine tests and selected client views
provide additional evidence; they do not establish complete quest-chain, multiplayer, shader/LOD, balance or
long-run performance acceptance. New exploration content is described only in broad terms to preserve discovery.

<img src="images/art/roadmap-summary.svg" alt="How many areas are implemented or partial, and how many are tested" width="100%">

<img src="images/art/roadmap-board.svg" alt="Every area of the pack at a glance" width="100%">

### Reading the status

| Built | | Tested | |
|---|---|---|---|
| <img src="images/status/implemented.svg" height="24"> | The system exists in code and content. | <img src="images/status/player.svg" height="24"> | Its main path has been played through in the running pack. |
| <img src="images/status/partial.svg" height="24"> | Useful parts exist; content, integration or acceptance remains. | <img src="images/status/runtime.svg" height="24"> | A controlled game test passed; narrower than a full playthrough. |
| | | <img src="images/status/none.svg" height="24"> | Built, but not yet run in a client. |

## ◆ Every area

| Area | Status | There now | Still to do |
|---|---|---|---|
| <img src="images/icons/mountain.svg" width="26"> **[World generation](The-World)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/player.svg" height="22"> | Fixed layered-map world: continents, climate bands, coasts, regional terrain. | Full-world generation performance; a long-term world update policy. |
| <img src="images/icons/tower.svg" width="26"> **[Settlements and roads](Settlements)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | 40 mapped settlements with regional buildings, furnished interiors and usable walls, gatehouses and farms; further architecture, lighting and pathway refinements. | Fresh-world review across all layouts; rare terrain faults and visual polish. |
| <img src="images/icons/harbourmaster.svg" width="26"> **[Harbours](Settlements)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Street-to-pier approaches, port buildings, cargo and harbour services. | The remaining ports, coastal variations and busy port activity. |
| <img src="images/icons/fire.svg" width="26"> **[Survival](Survival)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/player.svg" height="22"> | Thirst, temperature, injury, seasons, clothing, slow healing, death costs and graves; a Health tab that colours each wounded limb and applies remedies limb by limb. | Campaign pacing, accessibility, climate balance with mixed clothing. |
| <img src="images/icons/flask.svg" width="26"> **[Food, preservation, alchemy](Survival)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Eighteen regional crops that grow wild and farm; foods, drinks, brews, spirits and alchemy with real effects, spoiling, fermenting and preserving; regional markets. | A full in-game playthrough of recipes and effects; price and pacing tuning from play. |
| <img src="images/icons/figure.svg" width="26"> **[Character creation and races](Races)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/player.svg" height="22"> | Six races, appearance, callings, starting regions and the Death Contract. | Long-run discipline and climate balance; presentation polish. |
| <img src="images/icons/tree.svg" width="26"> **[Skills and progression](Skills-and-Progression)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | 25 trees on an overview screen sorted into five kinds, exclusive forks, gates with stated untrained costs, every block and item catalogued. | Material tiers, third-party crafting and automation, acquisition exploits. |
| <img src="images/icons/scroll.svg" width="26"> **[Training and respecialising](Skills-and-Progression)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Paid apprenticeships and costly resets, with payment validation and corrected first-day cooldown handling. | Prices, materials, experience and reward pacing in normal play. |
| <img src="images/icons/gem.svg" width="26"> **[Equipment and materials](Equipment-and-Materials)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Automatic per-piece quality, regional signatures, smith services and corrected bonus compatibility and stacking limits. | Cross-mod equipment coverage; price, drop and endgame balance from play. |
| <img src="images/icons/swords.svg" width="26"> **[Combat](Combat-and-Creatures)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/player.svg" height="22"> | Movesets, dodges, rear and aerial attacks, the perfect guard, shorter fights. | Boss-by-boss tuning and encounter pacing, keeping the skill ceiling. |
| <img src="images/icons/leaf.svg" width="26"> **[Wilds and creatures](Combat-and-Creatures)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/player.svg" height="22"> | Bandits, predatory wildlife, slimes in each land's colours and feral half-beasts, kept to mapped danger zones. | Encounter pacing and rarity tuning over long play. |
| <img src="images/icons/arcane.svg" width="26"> **[Magic](Magic)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/player.svg" height="22"> | Three schools, grimoires, arts and foci; Ars Nouveau training and reagent rules checked in controlled casting tests. | Full integrated casting progression and balance, including mixed-school spells. |
| <img src="images/icons/coin.svg" width="26"> **[Society and trade](Economy-and-Trade)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Regional populations, three-way standing, daily stock, scarcity pricing, private trade. | Long economic balance runs; service prices; personal-relationship responses. |
| <img src="images/icons/sun.svg" width="26"> **[Faiths and relationships](Factions-and-Faiths)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/player.svg" height="22"> | Church services, race/faith regard and gift wishes; a three-day baptism wait also follows renunciation. | Faith quests, complete relationship content and long-term balance. |
| <img src="images/icons/scales.svg" width="26"> **[Law and stealth](Law-and-Crime)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Witnesses, stealth, arrest and cells; wanted cases persist through restarts and pause while the server is offline. | Crowded towns, darkness, pursuit and multiplayer edge cases. |
| <img src="images/icons/carter.svg" width="26"> **[Travel and services](Economy-and-Trade)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/player.svg" height="22"> | Regional passage, mounts, inns, shipwrights and refits on one economy. | Companion and mount progression checks; prices; local polish. |
| <img src="images/icons/story.svg" width="26"> **[Quests and dialogue](Quests-and-Conversation)** | <img src="images/status/partial.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Dialogue cards, Back navigation, reasons for unavailable actions, three tracked quests. | Full quest-chain playthroughs; remaining character content and relationships. |
| <img src="images/icons/compass.svg" width="26"> **[Exploration and authored destinations](Quests-and-Conversation)** | <img src="images/status/partial.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Additional story-led places and encounters, with architecture, services and traversal checked in controlled runs. Details remain undisclosed. | Full progression and quest playthroughs, multiplayer, shader/LOD and long-run acceptance. |
| <img src="images/icons/sailor.svg" width="26"> **[Ships and crews](Ships-and-the-Sea)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Merchantmen, pirates, patrols and crews; saved fleet state and unwatched voyages have controlled checks. | Long voyages, narrow channels, many-ship combat, wages and full-pack performance. |
| <img src="images/icons/general.svg" width="26"> **[Residents and appearance](Settlements)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Full names, trade badges, regional outfits and routines; refined appearance, voices, watch coverage and saved identities. | Remaining named cast, complete daily cycles and broader client acceptance. |
| <img src="images/icons/cog.svg" width="26"> **Performance** | <img src="images/status/partial.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Ship routing, traffic scans, path work and appearance caches made cheaper. | Whole-pack stress: shaders, new chunks, dense towns, busy seas, multiplayer. |
| <img src="images/icons/compass.svg" width="26"> **[Discovery and presentation](Settlements)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/player.svg" height="22"> | Map markers, settlement reveals, regional music, menus and creation screens; one character window (Health, Clothing, Inventory, Journal, Wallet, Start Guide), grouped skill trees, containers and tooltips in the same palette, and no two keys doing the same thing. | Other mods' own screens; very large GUI scales and unusual resolutions. |
| <img src="images/icons/key.svg" width="26"> **[Packaging and safeguards](Getting-Started)** | <img src="images/status/implemented.svg" height="22"><br><img src="images/status/runtime.svg" height="22"> | Two package flavours; locked world creation and item cheating in the public build. | Clean-install, update-path and multiplayer acceptance, later in the alpha. |

## ◆ Next

<img src="images/art/roadmap-next.svg" alt="The next four pieces of work" width="100%">

<img src="images/art/roadmap-next-2.svg" alt="The four after that" width="100%">

## ◆ Planned <img src="images/status/planned.svg" height="22">

<img src="images/art/roadmap-planned.svg" alt="Planned systems" width="100%">

## ◆ Potential <img src="images/status/potential.svg" height="22">

Ideas under consideration, not promises — they may change or be dropped:

<img src="images/art/roadmap-potential.svg" alt="Potential additions" width="100%">

<img src="https://raw.githubusercontent.com/TAS-69/bathyal/main/assets/footer.svg" alt="The depths remain, and so do the stories." width="100%">
