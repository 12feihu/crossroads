<p align="center"><img src="images/logo.png" alt="Twisted Metal: Crossroads" width="640"></p>

A free, fan-made car combat game for Windows. Pick a driver, load up on missiles and fight to be the last one standing. It has our own contestants and battlegrounds, our own versions of some classic ones, and wildcards from other games.

**This is not an official Twisted Metal game.** It is not made, endorsed by or connected to Sony Interactive Entertainment or any other rights holder. It is free and is never sold.

**Website:** https://12feihu.github.io/crossroads/

![Dusk and Dawn on the Sea Crest waterfront](images/sea_crest.jpg)

## Please read first: this is an early version

- **Most of the game still uses prototype models and early ideas.** Anything tagged PROTOTYPE is playable but unfinished, and a lot will change.
- **All game modes are unfinished** and may not work exactly right.
- **All on-foot gameplay is experimental** and is going to get an overhaul.
- **Online play is coming later.** There's an early version in the menu, but it hasn't been tested properly.
- **The importers** for your own games aren't completely finished.
- Some places on the select screens are still to come.

## Getting it running

1. Download **CrossroadsLauncher.zip** from the [latest release](https://github.com/12feihu/crossroads/releases/latest). That's the only file you need; the others there are the game in pieces, which the launcher fetches itself.
2. Unpack the zip somewhere you can write to, such as Documents or a games folder. Don't use Program Files, and don't run it from inside the zip.
3. Run **CrossroadsLauncher.exe** and press **INSTALL**. It downloads about 1.5 GB.
4. Press **PLAY**.

Windows may warn that it doesn't know the program. Choose "More info", then "Run anyway".

### What you need

- Windows 10 or 11, 64-bit
- A graphics card that supports Vulkan. We haven't worked out exact minimum specs yet. If it runs slowly, lower the video settings under OPTIONS.
- About 5 GB of free space, and more if you import your own games (Twisted Metal (2012) needs about 10 GB free while importing)
- Keyboard and mouse, or a gamepad

### Updating, repairing and removing

- **Update:** open the launcher. When there's a new version it shows UPDATE, and only downloads what changed.
- **Repair:** press CHECK FILES in the launcher.
- **Remove:** delete the folder. Saves and settings are kept separately in `%APPDATA%\Godot\app_userdata\Twisted Metal- Crossroads`.

## Controls

The basics for driving. The full list, with gamepad and on-foot controls, is under CONTROLS in the main menu.

| Action | Keyboard and mouse |
|---|---|
| Gas / brake and reverse | W / S |
| Steer | A / D |
| Turbo | Shift |
| Tight turn | Space |
| Machine gun | J or left mouse |
| Fire weapon | K or right mouse |
| Change weapon | Q / E |
| Jump | F |
| Switch between special and alternate special | X |
| Look behind (fire while holding to shoot backwards) | Tab |
| Change camera | C |
| Get out, or into any car | G |
| Pause | Esc |

**Energy attacks** are entered with the arrow keys, as in the classics, or with a number key:

| Attack | Arrows | Key |
|---|---|---|
| Freeze | ↑ ↓ ↑ | 1 |
| Mine | → ← ↓ | 2 |
| Invisibility | ← ← ↓ ↓ | 3 |
| Shield | → → ↓ ↓ | 4 |
| Hyperspace (warp somewhere at random) | ↑ ↑ ↓ ↓ | 5 |

## Game modes

| Mode | What it is |
|---|---|
| **Tournament** | Calypso's contest. Survive his battlegrounds, and your wish is granted. |
| **Challenge** | Your pick of vehicle, battleground and opponents. |
| **Endurance** | One vehicle against an endless stream of opponents. |
| **Hotwire** | Everyone starts on foot. Find a combat vehicle, take it and fight. |
| **One Wish** | A whole island, up to 99 opponents and a storm closing in. |
| **Scrapyard** | Pry scrap off wrecks, weld it onto your car and drive it out to fight. |
| **Multiplayer** | Two players in splitscreen. Online play is coming later. |

![The Undertow roller coaster in Sea Crest](images/undertow.jpg)

## Our own contestants

| Vehicle | Driver | |
|---|---|---|
| **Brine Beast** | Dale "Hot Load" Hensley | Nineteen years hauling brine, and it's still hot. |
| **Road Train** | Loretta "Deadhead" Pike | A diesel locomotive on tank tracks. |
| **House Call** | Dr. Winnie Achterberg | An ambulance nobody has ever called twice. |
| **Dodgem** | Wally Nudge | An escaped bumper car. |
| **Redline** | Marlene "Red" Kowalczyk | A drag racer who lost by a hundredth of a second. |
| **Lectro** | Odette Farrow | She built the best battery in the world. |
| **Back Nine** | Preston Vale | Banned from golf for life. |
| **Dusk & Dawn** | Dusk and Dawn | A brother and sister on two choppers welded into one. |

Alongside them are our own versions of Sweet Tooth, Darkside, Axel and others, and wildcards such as the Battle Bus and the M12 Warthog. Our own battlegrounds are **Four Corners**, **Gridlock** and **Sea Crest**.

![The main menu](images/menu.jpg)

## Online play (coming later)

Proper online play is still to come. An early version is already under MULTIPLAYER, then ONLINE, but it hasn't been tested properly and we don't know yet what works and what doesn't. If you want to try it anyway, everyone needs the same version of the game:

- **On the same network**, hosted games should show up under FIND A GAME.
- **Over the internet**, the host forwards UDP port **27500** on their router and gives friends their IP address, and they use JOIN BY ADDRESS. There's no public game list yet.

Only share your IP address with people you trust.

## Bringing in your own games

Nothing from a game disc is included. If you own one of these, the launcher can bring in original vehicles, battlegrounds and music from your own copy:

| Game | What you need |
|---|---|
| **Twisted Metal 2** | Your own disc image of the US PlayStation version (`.cue`, or Track 01's `.bin`) |
| **Twisted Metal: Black** | Your own disc image of the US PlayStation 2 version (`.iso`) |
| **Twisted Metal (2012)** | Your [Calypso](https://github.com/TheEvilMF/Calypso) folder, already set up from your own PlayStation 3 disc |

The game plays fine without any of them. Everything stays on your computer; please don't share what the importers make. Support for more games is planned. Please don't ask where to download games.

**About Calypso:** we use it to read your copy of Twisted Metal (2012), but none of its team's own new vehicles are brought over, to respect and comply with their license.

## Problems and ideas

Please [open an issue](https://github.com/12feihu/crossroads/issues). For a bug, say which version, mode, vehicle and battleground it was, what happened, and what graphics card you have. A screenshot helps.

## Credits

- All of the game's own music is by **Silent Agony**.
- Made with the [Godot Engine](https://godotengine.org) and the Box3D physics engine. Their licenses, and those of everything else inside, are in `importers/LICENSES`.
- Much of the game's code, models, music and writing was made with the help of AI tools.

## For rights holders

Characters, vehicles, places and names from other games belong to their owners. If you own something shown here and would like it changed or removed, please [open an issue](https://github.com/12feihu/crossroads/issues) and it will be taken out.
