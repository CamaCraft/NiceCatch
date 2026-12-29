# Nice Catch

A Forge mod for Minecraft 1.20.1 that overhauls fishing. Real fish swim up to your bobber, bite and fight back while you reel them in by hand.

## How to fish

1. Hold right-click with a rod to cast. A bar sweeps up and down, and the cast flies as far as the bar shows when you let go. After two seconds your hand starts to shake.
2. Wait. Fish within 12 blocks notice the bobber. Sneak or stand still, because they hear footsteps, swimming and splashes. Food thrown into the water draws them in.
3. When a fish bites, hold right-click and yank the mouse to the side the screen tells you. The wrong side loses the fish.
4. Hold right-click and circle the mouse to reel, or scroll down. The bar shows how much line you have won back. Its color shows the tension. Past red, the line snaps.
5. Bring the fish within five blocks to land it.

What the fish does decides what you do. Bigger fish know more tricks.

| The fish | Your answer |
|---|---|
| Holds still or thrashes | Reel. |
| Runs away | Stop reeling and pull the mouse up to brace the rod. |
| Dives (from 5 lbs) | Pull the mouse up until it rises, then reel. |
| Charges at you (from 25 lbs) | Reel fast, or it shakes off the hook. |
| Darts sideways (from 75 lbs) | Stop reeling and pull the mouse smoothly to the side shown. |

Every run tires the fish. Slack line lets it rest.

## Fish

- Every fish has its own size and weight, modded fish included. You carry fish over 8 lbs in both arms.
- One in four is born with a trait. There are 39 of them, and rare ones such as Molten or Cosmic shimmer in the water.
- Cod swim in schools, salmon jump, and predators hunt smaller fish.
- Fish bite more in the rain, and less in a thunderstorm or in cold water.
- A much bigger fish can snatch the one on your hook.
- Throw a fresh catch back within a minute and the same fish swims away.
- Water without fish still gives junk and treasure, but no fish.

## Items and blocks

| Item | What it does |
|---|---|
| Fishing Net | Scoops up small fish. It also lands a fish that a friend has on the line. |
| Fish Trap | Place it under water and put bait in. Food catches small fish. A fish as bait catches bigger ones. |
| Fishing Line Arrow | Shoot a fish with any bow and the fight starts from there. |
| Rod Stand | Holds a rod with its line out. Add a bell to hear the bite. |
| Fish Tank | Holds a live fish in real water. Tanks side by side join into one. |
| Bubble Jet | Pushes everything sideways through 12 blocks of water. |

Rods can have six new enchantments: Quick Reel, Long Cast, Iron Line, Sure Hook, Alluring and Auto Attract.

You can hook mobs and players too. A hooked player holds sneak to break free.

## With other mods

- Aquaculture 2: its bait, hooks, lines and better rods help in the fight. Fish mounts show the fish you caught.
- Unusual Fish Mod and Upgrade Aquatic: their fish bite and fight too.
- Streams Reflowing: the bobber drifts down its rivers.

## Installation

Nice Catch needs Forge 47.4 or later and [Camafy](https://github.com/CamaCraft/Camafy) 0.1.89 or later. Put both jars in the `mods` folder of the server and of every client.

## Commands

`/nicecatch` needs operator level 2 or the permission `nicecatch.command.nicecatch`.

| Command | What it does |
|---|---|
| `/nicecatch summon <fish> [count] [weight] [traits]` | Spawns fish. The weight is in pounds. |
| `/nicecatch give <fish> [weight] [traits]` | Gives you a fish |
| `/nicecatch inspect` | Shows the size and traits of the fish you look at |
| `/nicecatch traits` | Lists all traits |
| `/nicecatch population [radius]` | Counts the fish around you |
| `/nicecatch calm`, `scatter` or `chum [radius]` | Calms, scares or lures them |

## Configuration

- `<world>/serverconfig/nicecatch-server.toml` has casting, bites, fights, fish behavior and spawning.
- `config/nicecatch-client.toml` has the reel, the camera, the animations and the hints.

Every option is explained in the file. Turn off `requireCircularMotion` if circling the mouse is hard for you, and holding right-click reels on its own. `weightUnit` switches to kilograms. `fishProfiles` sets how each species behaves.

Under "Nice Catch" in the controls menu you can move Rod Control off the right mouse button. Cut the Line is on Z.

## Building

You need Java 17. Run `./gradlew publishToMavenLocal` in Camafy first, then `./gradlew build` here. The jar is in `build/libs`.

## License

GPL-3.0, see [LICENSE](LICENSE).
