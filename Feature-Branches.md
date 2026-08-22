The following branches maintained by contributors can be a good starting point for your hack, or can be merged into an existing codebase. Please visit each page, wiki, post, etc. to see information on how to give credit!

For tutorials, smaller modifications, and other useful features, please see the [Tutorials / Mods Wiki Page](https://github.com/pret/pokeemerald/wiki/Tutorials). Good luck and happy hacking!

For more Feature Branches, see [Team Aqua's Hideout](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Feature-Branches).


## Table of Contents
- [How to apply a feature branch](#how-to-apply-a-feature-branch)
- [pokeemerald Expansion](#pokeemerald-Expansion)
- [follow_me](#follow_me)
- [sideways_stairs](#sideways_stairs)
- [BetterBag](#BetterBag)
- [overworld-expansion](#overworld-expansion)
- [free_saveblock](#free_saveblock)
- [dexnav](#dexnav)
- [dynamic-ow-pals](#dynamic-ow-pals)
- [Day Night Systems](#Day-Night-Systems)
- [Improved RNG](#Improved-RNG)
- [Unbound Quest Menu](#Unbound-Quest-Menu)
- [Experience Per Catch](#Experience-Per-Catch)
- [Multiple Abilities and Held Items](#Multiple-Abilities-and-Held-Items)
- [QOL Field Moves](#QoL-Field-Moves)
- [Fishing Minigame (Stardew Valley style)](#fishing-minigame)
- [Improved Audio Mixer](#improved-audio-mixer)

## How to apply a feature branch

1. Add the repository as a remote on git: `git remote add <name of your choice> <repository url>`

    The URL you use is the same one you use when cloning the repository (so it should have `.git` at the end).

2. Pull the specific branch you want: `git pull <remote name you gave earlier> <branch_name>`

## [pokeemerald Expansion](https://github.com/rh-hideout/pokeemerald-expansion)
Maintainers: ROM Hacking Hideout

More of a hack base than a "feature branch". The Expansion overhauls and expands pokeemerald with many modern features, including:

![](https://i.imgur.com/U9tD5cj.png) ![](https://i.imgur.com/E5X0m2E.png) ![](https://i.imgur.com/PTgAJ8C.png) ![](https://i.imgur.com/guBzZoX.png) ![](https://i.imgur.com/Yj155aM.png) ![](https://i.imgur.com/CcKcIV8.png) ![](https://i.imgur.com/kP9wl66.png) ![](https://i.imgur.com/eazR0zb.png)
- An overhaul and upgrade of pokeemerald's battle engine with newer gen features and mechanics, such as:
    - Physical/Special Split
    - New and Updated Move Effects, Abilities and Item Effects
    - Fairy Type, Mega Evolution
    - Double Wild Battles, Custom multi-battles, Smarter AI
    - Ability pop-up messages
    - Mid-battle trainer messages
    - And more!

![](https://i.imgur.com/zPNDXqh.png) ![](https://i.imgur.com/cGJIMIJ.png) ![](https://i.imgur.com/0AoERyV.png) ![](https://i.imgur.com/fBd3jik.png) ![](https://i.imgur.com/vsj3XOT.png) ![](https://i.imgur.com/zcZXuhi.gif)
- Pokemon from future games backported to pokeemerald. 
    - Most Pokemon have two frames of animation
    - 6 colors in icon palettes instead of 3
    - Base stats, forms, and evolution data, including new evolution methods
    - Hidden abilities
    - Updated Pokedex, entries, Cries for Pokemon
    - TM/HM and Move Tutor compatibility

![](https://i.imgur.com/sxNXtgR.png) ![](https://i.imgur.com/NlIZoDe.png) ![](https://i.imgur.com/8sfldUl.png) ![](https://i.imgur.com/Cwf0Qpq.png) ![](https://i.imgur.com/wGOIfyG.png) ![](https://i.imgur.com/2FMsjNc.png) ![](https://i.imgur.com/mdGJoH9.png) ![](https://i.imgur.com/IR2ylIo.png)
- Most items from future games backported to pokeemerald.
    - All new berries
    - All new Poke Balls, including throw animations, descriptions, pics, catch rates, etc.
    - Evolution stones and Gen 7 potions
- Many many many Configuration options for all of the above

Note: previously had three separate branches (`battle_engine`, `pokemon_expansion`, and `item_expansion`), but recently shifted to working only on the combined master branch and implemented a semvar versioning scheme.

For more information see [pokeemerald Expansion's wiki](https://github.com/rh-hideout/pokeemerald-expansion/wiki).

## [follow_me](https://github.com/ghoulslash/pokeemerald/tree/follow_me)
Maintainers: ghoulslash, Bivurnum

![](https://i.imgur.com/TiFG6Zb.gif) ![](https://i.imgur.com/IhjXL3B.gif) ![](https://i.imgur.com/jRnha2N.gif) ![](https://i.imgur.com/sHoHjxh.mp4)

Enables NPCs to follow you in the overworld.

For more information, see this [Pokecommunity post](https://www.pokecommunity.com/showthread.php?t=432529).

Bivurnum has adapted updated branches for the more recent versions of pokeemerald ([follow-me](https://github.com/Bivurnum/pokeemerald/tree/follow-me)), as well as rh-hideout's pokeemerald-expansion 1.9+ ([follow-me-expansion](https://github.com/Bivurnum/pokeemerald-expansion/tree/follow-me)).

A guide for the expansion version can be found [here](https://github.com/Bivurnum/decomps-resources/wiki/Follower-NPCs-for-pokeemerald%E2%80%90expansion).

## [sideways_stairs](https://github.com/ghoulslash/pokeemerald/tree/sideways_stairs)
Maintainers: ghoulslash

![](https://i.imgur.com/Jr75OdM.gif) ![](https://i.imgur.com/GTL2LTN.gif) ![](https://i.imgur.com/3Mj7RtZ.gif) ![](https://i.imgur.com/NKtECSC.gif) ![](https://i.imgur.com/jRnha2N.gif)

Adds sideways stairs to pokeemerald.

For more info see this [Pokecommunity post](https://www.pokecommunity.com/showthread.php?t=435887).

## [BetterBag](https://github.com/AsparagusEduardo/pokeemerald/tree/BetterBag)
Maintainers: AsparagusEduardo

![](https://i.imgur.com/BSirkBY.png) ![](https://i.imgur.com/7XpKca6.png) ![](https://i.imgur.com/eTMSD53.png)

Adds the following new pockets to the bag:
- Medicine (HP, PP and status recovery items)
- Power-Up (Vitamins, Rare Candy and evolution items)
- Battle Items (X items, Pokédoll/FluffyTail and hold items with battle effects)

For more info see this [Pokecommunity post](https://www.pokecommunity.com/showthread.php?t=424360).

## [overworld-expansion](https://github.com/ghoulslash/pokeemerald/tree/overworld-expansion)

Increases the number of maximum object events in the game from 255 to 65535. This is done by converting the ID from a `u8` to a `u16`.

## [free_saveblock](https://github.com/ghoulslash/pokeemerald/tree/saveblock)
Maintainers: ghoulslash

Free up some saveblock space by removing superfluous saveblock data.

For more info see this [Pokecommunity post](https://www.pokecommunity.com/showthread.php?p=10168472#post10168472).

To free up some more saveblock space, see [this tutorial](https://github.com/pret/pokeemerald/wiki/Extra-save-space-with-three-lines-of-code).

## [dexnav](https://github.com/ghoulslash/pokeemerald/tree/dexnav)
Maintainers: ghoulslash

![](https://i.imgur.com/dsf4ksv.gif) ![](https://i.imgur.com/0o2ngo5.gif) ![](https://i.imgur.com/T0uNU0h.gif) ![](https://i.imgur.com/3umOuT8.gif)

Adds a simplified DexNav, complete with Search and Detector modes, creeping up to wild Pokemon, and chaining.

For more info, see this [Pokecommunity post](https://www.pokecommunity.com/showpost.php?p=10215653&postcount=1).

## [Improved RNG](https://github.com/kurausukun/pokeemerald/tree/pcg32)
Maintainers: Kurausukun

Improves Emerald's RNG function drastically by using a full 32-bit RNG with 64-bit state based on the [PCG family of PRNGs](https://www.pcg-random.org). The implementation of PCG used here was written by ax6 in handwritten assembly in order to ensure performance since the RNG function runs once per frame. This branch also includes the fix to seed the RNG from the RTC, as well as reverting trainer ID generation to the R/S method (Emerald kept the method used in FRLG, which uses hardware timers rather than the RTC).

Credits: ax6, Kurausukun

## [dynamic-ow-pals](https://github.com/ExpoSeed/pokeemerald/tree/dynamic-ow-pals)
Maintainers: ExpoSeed

Adds a system to load and unload overworld palettes based on what is on screen, instead of keeping all overworld palettes loaded at once. This enables you to be much more flexible about overworld palettes.

Credits: Slawter666, Xhyzi, ShantyTown, ExpoSeed, UltimaSoul, ShinyDragonHunter

## Day Night Systems
Multiple people have implemented day night systems, and with various levels of fidelity and complexity.

### [Sierraffinity's DNS](https://github.com/Sierraffinity/pokeemerald/tree/daynight)
(TODO: Add gif of player character waiting for nightfall in Rustboro)  
Originally implemented for Crystal Dust, this system features hourly lighting changes (similar to Crystal), expanded encounter tables for nighttime encounters, and per-tileset palette overrides for window lighting. It only affects the overworld.

### [Merrp's DNS](https://github.com/aarant/pokeemerald/tree/just-lighting)
(TODO: Add gif of player character waiting for nightfall in Rustboro)  
This system is the highest fidelity of these three, with semi-transparent shadows under every overworld object, inter-frame blending for glowing light effects, and per-color overriding for window lights. However, it is also the most complex system, and is still in active development.  
Note: As of 2023/10/29 the `just-lighting` branch excludes followers and retains commit history.

### [DNS based on Merrp's DNS](https://github.com/quocmanh94/pokeemerald/tree/day_night_system)
Based on Merrp's DNS, I have removed HGSS-style Pokemon followers, retaining only a dynamic overworld palette system and including backward-compatible 16-bit graphics IDs for object events. I also updated the light at PC and Market in some maps and added the palette when you battle at night.

Note: [I removed other modifications](https://github.com/pret/pokeemerald/compare/master...quocmanh94:pokeemerald:day_night_system) and kept only DNS.

## [Unbound Quest Menu](https://github.com/PokemonSanFran/pokeemerald/tree/unbound-quest-menu)
Maintainers: Psf

![](https://user-images.githubusercontent.com/77138753/178155255-16fa5351-8707-4f80-902e-f74801505cc1.png)

This feature branch inspired by the quest system of Skeli789's Pokémon Unbound and based on [an initial implementation written by Ghoulslash](https://www.pokecommunity.com/showthread.php?t=434462) introduces a quest system to the game complemented with quest rewards, very customizable and easy to use.

[Click here to check out its documentation](https://github.com/PokemonSanFran/pokeemerald/wiki/Unbound-Quest-Menu).

Credits: Psf, Ghoulslash, Skeli789, HN, Karathan, Mcboy, Greenphx, BSBob, & MM

## [Experience Per Catch](https://www.pokecommunity.com/threads/simple-modifications-directory.416647/page-8#post-10209772)
Maintainers: Lunos

This feature branch implements a feature introduced in Pokémon X/Y into Pokeemerald, through which the action of catching a Pokémon gives EXP. points to your own Pokémon.

It's worth pointing out that this implementation is slightly different than the one presented in [this tutorial](https://github.com/pret/pokeemerald/wiki/Implementing-Catch-EXP).

Credits: DizzyEggg, ROM Hacking Hideout, Lunos

## [Multiple Abilities and Held Items](https://github.com/bassforte123/pokeemerald-complete/tree/Trait-and-Items)
Maintainers: Bassforte

This feature branch for Expansion which includes two features.  First it allows pokemon to have more than one ability at a time and includes a spreadsheet for organization and to auto generate the related custom code lines.  It also includes a feature for more than one held item to be given to a pokemon.

Releases include branches for individual features in case only one is desired.

![](https://github.com/user-attachments/assets/eb38a05c-d586-4659-b045-420c603e9ec1)
![](https://github.com/user-attachments/assets/6c43a30a-728d-4973-8665-8d725fc44448)

Credits: Bassforte, ROM Hacking Hideout

## [QoL Field Moves](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves)
Maintainers: psf

This branch allows developers to make the use of [Field Moves](https://bulbapedia.bulbagarden.net/wiki/Field_move) more convenient.  
This is a combination of the features ["Surfboard instead of HM Surf"](https://www.pokecommunity.com/showpost.php?p=10407444) by Pyredrid, and ["HM Items"](https://www.pokecommunity.com/showpost.php?p=10386496) by NobodySociety.  

![QoL Field Moves Example](https://github.com/pret/pokeemerald/assets/36523934/01498352-f415-451f-bd13-5c49a4a3bb04)

Thank you very much to Archie for their contribution. [Please read more about their contributions and support their projects!](https://github.com/PokemonSanFran/pokeemerald/wiki/qol-field-moves#contributors)


Credits: psf, Pyredrid, NobodySociety, archie#5000

## [Fishing Minigame](https://github.com/Bivurnum/pokeemerald/tree/fishing-minigame)
Maintainers: Bivurnum

This branch adds a custom minigame in the style of Stardew Valley's fishing game. It is highly customizable.  
Documentation and merge instructions can be found [here](https://github.com/Bivurnum/decomps-resources/wiki/Fishing-Minigame-(Stardew-Valley-style)).

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/fishing_minigame/fishing_game_ow_example.gif)

## [Improved Audio Mixer](https://github.com/Kurausukun/pokeemerald/tree/newmix)
Maintainers: Kurausukun

This is a branch incorporating ipatix's improved audio mixer, featuring improved audio quality and performance. Also check out the corresponding [tutorial](https://github.com/pret/pokeemerald/wiki/Implementing-ipatix's-High-Quality-Audio-Mixer) for information on how you can customize the mixer. This branch is essentially what you would get if you followed the tutorial from start to finish, implementing even the things that aren't strictly necessary.

One thing to be wary of is that in order to save memory, this branch limits the maximum number of directsound voices to 5. This is the default that Pokemon already uses, so if you haven't increased it, there will be no issues. However, if you are using more voices, you will have to edit the constants and buffer sizes. Detailed information on how to do this can be found in the previously mentioned tutorial.