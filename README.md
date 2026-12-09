# Nice Catch

Nice Catch turns fishing into an ecosystem. There is no minigame screen and no loot table pretending to be a fish: real fish live in the water, notice your bobber, work up the nerve to bite and fight back on the line with 3D physics. Every fish has its own size, weight and traits, and when you land a monster you carry it in both arms for everyone to see. Rod, net, trap, or a fishing line tied to an arrow. Forge 1.20.1, both sides; rods, fish and bobbers are never replaced.

Needs [Camafy](https://github.com/Camawama/Camafy) 0.1.89 or later (below 0.2). Optional: Aquaculture 2 (bait, hooks, line and rods join the fight; fish mounts show the caught fish). Works on Valkyrien Skies ships, in VS Genesis' and Ad Astra's low gravity and on Streams Reflowing's rivers, all through Camafy. GPL-3.0.

## Install

The jar and Camafy's into `mods` on the server and every client. Config: `<world>/serverconfig/nicecatch-server.toml`, `config/nicecatch-client.toml`.

## Features

### The cast and the fight
- **Charge casting**: tap right-click for a flick cast at your feet, or hold it and release on the sweeping power bar to send the bobber well past vanilla range (`casting`). Held too long the rod trembles, after about two seconds, clearly by five, and the cast wanders off your aim (`castSteadyTicks`, `castShakyTicks`, `castMaxWanderDegrees`; the client's `castTremble`). Spectators and the dead cast nothing.
- **Directional hook-set**: when a fish bites the HUD says which way to strike; grip the rod and yank left or right inside the window, or the hook pulls out (`bite`: `directionalHookSet`, `biteWindowTicks`).
- **The reel is your mouse**: circle the mouse to crank, pull up to lift the rod; holding the button alone reels nothing (`requireCircularMotion` off restores hold-to-reel). Scroll reels too (`scrollReelPerNotch`).
- **Five tactics**: a hooked fish holds, thrashes, bores away, sounds for the bottom and charges back, and the HUD coaches each. Line tension climbs green, gold, red; max it and the line snaps (`tension`, `fight`, `line`). Every crank tires the fish and slack lets it rest; weight sets its reserves (`weightEndurance`).
- **True 3D reeling**: a fish below you is hauled up, a diagonal one along the diagonal; fights are winnable from cliffs, bridges and decks.
- **Feel**: the camera tracks the fish, the rod bends, judders and whips, with reel clicks, line stripping and the rod creaking near the snap (client: `cameraFollowFish`, `cameraShake`, `reelFovMultiplier`, `rodAnimationsEnabled`).
- **Keys** (category Nice Catch): Rod Control (hold), the right mouse button by default: everything a held right click does with a rod (charging a cast, gripping through a bite, reeling, fighting) reads it, so it can be moved off the use button. **Cut the Line**, Z by default.

### Living fish
Fish gain interest in your bobber over time; some investigate at once, some circle, some come round on a later cast; chumming the water with food improves a spot (`fishAI`: `interestRadius`, `foodAttractRadius`). Boldness, curiosity, bite eagerness, fight strength, stamina, depth and cover affinity are per-species profiles (`species`, config strings such as `minecraft:salmon=boldness:0.45,strength:1.2,predator:true,...`; Unusual Fish Mod and Upgrade Aquatic are wired up). Predators hunt much smaller fish. Fish hear the world as sculk sensors do (`vibration`): footsteps, swimming, splashes and sword swings spook them, sneaking is silent, wool blocks the signal; swimming straight at them sends them bolting. Cold water makes them sluggish. Schools spawn as shoals with boids, and a supplemental spawner keeps the water round you stocked without touching mob caps (`spawning`).

### Every fish is different
Every fish, modded ones included, rolls its own body size, hitbox and model; weight comes from body volume and shows on the catch line and the tooltip (`weight`: `weightUnit` lbs or kg). Twenty-five born traits: Feisty, Tough, Slippery, Cunning, Lucky and the rare aura fish (Verdant, Glimmering, Molten, Ghostly, Abyssal, Cosmic, Ancient), which shimmer in the water; trait fish gleam and name their traits in colour. A held fish renders as the fish itself, dangling by the tail or hefted across both arms by its weight (`fishCarryEnabled`, `fishCarrySettledPose`). Toss a fresh catch back and the same fish swims away.

### More ways to fish
- **Fishing Net**: sweep it through the shallows to scoop small fish by surprise; a fish that sees the sweep coming evades, trophies burst out; netting a fish another player has hooked lands it for them (`net`). A water bucket scoops a free-swimming fish by the net's odds (`bucketScoopsLikeNet`); netting gives Tactical Fishing (`netAwardsTacticalFishing`).
- **Fish Trap**: a placeable trap with a bait slot (any food, or Aquaculture's worms and leeches) and a haul; deliberately slow (`trap`).
- **Fishing Line Arrow**: fired from any bow; strike a fish and the reel fight begins at range (`lineArrow`).
- **Rod Stand**: holds a rod and rings a bell on a bite; **Fish Tank**: real water and the real fish, swimming its own AI (stocked from a caught fish, a bucket or a spawn egg); **Bubble Jet**: a horizontal bubble column that pushes sideways under water (`blocks`: `bubbleJetPush`, `bubbleJetRange`).
- **Boat trolling**: line pays out as you drift and the bobber trails behind the boat at the end of the spool (`spoolDragEnabled`); the bobber drifts with a river's current (`bobberCurrentDrift`).
- **Hooked a player or a mob?** A player is told how to escape (sneaking digs in, holding it breaks the line); mobs are reeled with real physics, the bigger the harder (`entityCatch`). A player a minigame protects can't be hooked.

### Enchantments
Alluring, Auto Attract, Iron Line, Long Cast, Quick Reel and Sure Hook, for rods.

### Quality of life
Fish items come only from real fish; fishless water still yields junk and treasure (`loot`: `removeFishFromLoot`). Doors, chests and villagers work as in vanilla with a rod in hand. The reeled bobber climbs over terrain; bites, hook-sets and fights are server-authoritative, and a client's reel packets are counted once a tick.

## Commands

`/nicecatch` needs operator level 2, or `nicecatch.command.nicecatch` from a permissions mod (LuckPerms, through Camafy's `Permissions`): `summon <fish> [count] [weightLbs] [traits]` spawns living fish, `give <fish> [weightLbs] [traits]` gives one as an item, `inspect` shows the fish you look at, `traits` lists every trait.

## Configuration

`<world>/serverconfig/nicecatch-server.toml`, sections `casting`, `bite`, `fight`, `tension`, `line`, `fish`, `fishAI`, `species`, `spawning`, `weight`, `vibration`, `net`, `trap`, `lineArrow`, `entityCatch`, `loot`, `blocks`, `aquaculture`, `meta`. `config/nicecatch-client.toml`: `reelSensitivity`, `requireCircularMotion`, the camera and FOV, the rod animations and tremble, the fish carry, `showHints`, `hookSetJoltDegrees`. Every key is explained beside its value; `configVersion` moves untouched old defaults to new ones.

## Aquaculture

Fully optional: bait speeds up interest and bites, hooks change nibble conversion and tension (the double hook doubles catches), fishing line delays the snap, higher rod tiers reel harder, worms and leeches bait the trap, and fish mounts keep a mounted fish's aura, weight and size.

## Building

Java 17, Forge 1.20.1: `./gradlew build` after Camafy's `./gradlew publishToMavenLocal`; the jar lands in `build/libs`. `instructions.md` walks through the reel game; `needed_textures.md` lists the HUD art still drawn as coloured bars; `changelog.txt` is the history.

## Licence

GPL-3.0.
