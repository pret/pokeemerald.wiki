<!--
================== Before Submitting ==================

1. PLEASE make sure your implementation works in an unchanged/vanilla version of the game.

2. PLEASE try formatting your tutorial for ease of reading.

  An excellent format to follow can be seen in "Rangi's Adding a Pokémon Type & Disabling the Mystery Type":
  https://github.com/pret/pokeemerald/wiki/Adding-a-Pok%C3%A9mon-Type-&-Disabling-the-Mystery-Type

3. Choose a place to submit your tutorial. Github is preferred, but if you can't use GitHub,
  you can create a new post in this thread: https://www.pokecommunity.com/showthread.php?p=9962099#post9962099

================== After Submitting ==================

1. Please add your tutorial to the table below. (Or ask somebody who can, like psf on PokéCommunity, or members of #pokeemerald in the pret discord.)
  Adding to the index will help other developers find it quickly and easily.

  psf: https://www.pokecommunity.com/member.php?u=930942
  #pokeemerald: https://discord.com/channels/442462691542695948/442465020291317760
  pret: https://discord.gg/jvTP6MSK

2. Publicize your work! Post about it on reddit, Twitter, or discord communities like #pokeemerald in the pret discord or #decomps-disassemblies in the PokéCommunity discord.
  Spread the good word, & thanks for the contribution! ☺️

  reddit: https://www.reddit.com/r/PokemonROMhacks/submit
  #decomps-disassemblies: https://discord.com/channels/157983957902819328/369552511557697537
  PokéCommunity: https://discord.gg/KZZ6DjGbQp


Here is an example row you can copy-paste and delete any icons that do not apply:

[Example Table Row](https://url.com)|⭐⭐⭐|<span title="Bugfix">🐛</span><span title="UI">📋</span><span title="Items">🎒</span><span title="Script">📝</span><span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="Battle">⚔</span><span title="Code">💻</span><span title="RHH">🧬</span>

-->


# [List of Tutorials / Modifications](#list)
This is a collection of handy modifications for [pokeemerald](https://github.com/pret/pokeemerald). Modifications tend to range in both size and scope and cover all different facets of the games. The goal of this collection is to share resources among all fan-game developers while also showcasing to newer developers the ease and benefits of switching to decompilation-based projects. For feature branches you can pull from directly, please see the [Feature Branches wiki](https://github.com/pret/pokeemerald/wiki/Feature-Branches)!

This is intended to be a more sustainable version of the indexes that [Avara](https://www.pokecommunity.com/showthread.php?p=9962099#post9962099) and [Anon822](https://www.pokecommunity.com/showpost.php?p=10354961) maintained. Thank you both for all of your hard work!

**If you would like to add a tutorial to this page**, simply click the edit button in the top-right corner of the page. Further instructions will be visible there.

## Reading this list
- Difficulty
  - ⭐: Simply removing and adding particular lines OR pulling in a feature branch.
  - ⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully.
  - ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.
- Gen: (Number): Originally came from Generation _ of the main series Pokémon games.
- Bug: 🐛: Fixes a bug in Pokémon Emerald.
- UI: 📋: User interface of the game, such as menus, dropdowns, options, selections, etc.
- Item: 🎒: Anything involving items.
- Script: 📝: Anything involving scripting.
- OW: 🌎: Anything involving the overworld.
- Gfx: 🎨: Look, feel, or display of the game. Has no bearing aside from visual.
- Battle: ⚔: Anything involving battles, such as stats, attacks, encounters, etc.
- Code: 💻: GBA hardware or background functionality, such as RNG seeds or palette loading.
- Music: 🎹: Anything involving music
- RHH: 🧬: This feature is included in [RHH's pokeemerald-expansion](https://github.com/rh-hideout/pokeemerald-expansion/).

A feature may have more than one way to implement it, in which case there will be an alternate tutorial called out under it.

Links with 📄 in front are to wiki pages, while links with 📙 in front are to pokecommunity pages. (Wiki articles can be maintained by anyone, while pokecommunity pages must be updated by the person posting; We hope to get everything on the wiki in the end.)

## Tutorial syntax
Tutorials may use diff syntax to show edits:

```diff
 this is some code
-delete - lines
+add + lines
```

> Before reading the below tutorials, consider reading [`A Beginners Guide to Hacking Gen 3 Pokémon Games With Decomps`](https://github.com/Bivurnum/decomps-resources/wiki) by Bivurnum. It contains numerous guides from `installing decomps`, to using `Github Desktop`, to `applying feature branches`.

## List

### Table of Contents
* [Bugs](#bugs) - Fixes a bug in Pokémon Emerald.
* [UI](#ui) - User interface of the game, such as menus, dropdowns, options, selections, etc.
* [Item](#item) - Anything involving items.
* [Scripting](#scripting) - Anything involving scripting.
* [Overworld](#overworld) - Anything involving the overworld.
* [Graphics](#graphics) - Look, feel, or display of the game. Has no bearing aside from visuals.
* [Battling](#battling) - Anything involving battles, such as stats, attacks, encounters, etc.
* [Music](#music) - Anything involving music.
* [Code](#code) - GBA hardware or background functionality, such as RNG seeds or palette loading.

For tutorials hosted elsewhere, have a look in [this section](#more).

### Bugs
Fixes a bug in Pokémon Emerald.  
> Guides in this section have been tested and/or updated to work with latest `pret pokeemerald` code (as of July 2026)


Title|<span title="⭐: Simply removing and adding particular lines OR pulling in a feature branch.⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.">Difficulty</span>|<span>Tags</span>
--|:-:|:-:
📄 [Make space for EWRAM Data for Summary screen](https://github.com/pret/pokeemerald/wiki/Make-space-for-EWRAM-Data-for-Summary-screen)|⭐|<span title="Bugfix">🐛</span> <span title="UI">📋</span> 💻
📄 [Not showing dex entries until getting the Pokédex](https://github.com/pret/pokeemerald/wiki/Not-showing-dex-entries-until-getting-the-Pok%C3%A9dex)|⭐|<span title="Bugfix">🐛</span> <span title="UI">📋</span>
📄 [Implement Missing Text Function RESET_FONT](https://github.com/pret/pokeemerald/wiki/Implement-Missing-Text-Function-RESET_FONT)|⭐|<span title="Bugfix">🐛</span> <span title="Script">📝</span> <span title="Overworld">🌎</span>
📄 [Surf Dismount Ground Effects](https://github.com/pret/pokeemerald/wiki/Surfing-Dismount-Ground-Effects)|⭐|<span title="Bugfix">🐛</span> <span title="Overworld">🌎</span> <span title="GFX">🎨</span><span title="RHH">🧬</span>
📄 [Fix Snow Weather](https://github.com/pret/pokeemerald/wiki/Fix-Snow-Weather)|⭐|<span title="Bugfix">🐛</span> <span title="Overworld">🌎</span> <span title="GFX">🎨</span><span title="RHH">🧬</span>
📄 [Keep the Camera from Making Waves](https://github.com/pret/pokeemerald/wiki/Keep-the-Camera-from-Making-Waves)|⭐|<span title="Bugfix">🐛</span> <span title="Overworld">🌎</span> <span title="GFX">🎨</span><span title="RHH">🧬</span>
📄 [Better Reflection System](https://github.com/pret/pokeemerald/wiki/Reflections)|⭐|<span title="Bugfix">🐛</span> <span title="Overworld">🌎</span> <span title="GFX">🎨</span>
📄 [Force load offscreen object events with a flag](https://github.com/pret/pokeemerald/wiki/Force-load-offscreen-object-events-with-a-flag)|⭐|<span title="Bugfix">🐛</span> <span title="Overworld">🌎</span> <span title="GFX">🎨</span>
📄 [Restoring the Shred Split Battle Transition](https://github.com/pret/pokeemerald/wiki/Restoring-the-Shred-Split-Battle-Transition)|⭐|<span title="Bugfix">🐛</span> <span title="GFX">🎨</span> <span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Improve the Loading of Battle Environment (Terrain)](https://github.com/pret/pokeemerald/wiki/Improve-the-Loading-of-Battle-Environment-(Terrain))|⭐⭐|<span title="Bugfix">🐛</span> <span title="GFX">🎨</span> <span title="Battle">⚔</span>
📄 [Improving the WaitForVBlank function](https://github.com/pret/pokeemerald/wiki/Improving-the-WaitForVBlank-function)|⭐|<span title="Bugfix">🐛</span> <span title="GFX">🎨</span> <span title="Code">💻</span><span title="RHH">🧬</span>
📄 [Remove Expensive and Redundant `BuildColorMaps` Function](https://github.com/pret/pokeemerald/wiki/Optimization-%E2%80%90-Remove-Expensive-and-Redundant-%60BuildColorMaps()%60-Function)|⭐|<span title="Bugfix">🐛</span> <span title="Overworld">🌎</span> <span title="Code">💻</span><span title="RHH">🧬</span>
📄 [Don't reset pushable boulders when moving around the map](https://github.com/pret/pokeemerald/wiki/Don't-reset-Pushable-Boulders-when-moving-around-the-map)|⭐|<span title="Bugfix">🐛</span> <span title="Overworld">🌎</span> <span title="GFX">🎨</span>
[⬆️ Back to the top](#list)

### UI
User interface of the game, such as menus, dropdowns, options, selections, etc.

Title|<span title="⭐: Simply removing and adding particular lines OR pulling in a feature branch.⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.">Difficulty</span>|<span>Tags</span>
--|:-:|:-:
📄 [Customizing the boot flash memory error screen](https://github.com/pret/pokeemerald/wiki/Customizing-the-boot-flash-memory-error-screen)|⭐|<span title="UI">📋</span><span title="RHH">🧬</span>
📄 [Add a debug menu (updated May 2026)](https://github.com/pret/pokeemerald/wiki/Add-a-debug-menu)|⭐|<span title="Overworld">🌎</span><span title="Code">💻</span><span title="RHH">🧬</span>
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10220970&postcount=175)|⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="Script">📝</span><span title="Overworld">🌎</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Add Ability to Avoid Battle Damage in Debug Menu](https://github.com/pret/pokeemerald/wiki/Add-Ability-to-Avoid-Battle-Damage-in-Debug-Menu)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📙 [Register items in a list menu!](https://www.pokecommunity.com/showpost.php?p=10380770)|⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="Overworld">🌎</span><span title="GFX">🎨</span>
📄 [Register A Second Item Mapped to Holding Select](https://github.com/pret/pokeemerald/wiki/Holding-Select-Allows-For-A-Second-Register-Item)|⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="Overworld">🌎</span><span title="GFX">🎨</span>
📄 [Make Key Items That Cannot Be Used In The Field Not Show A Use or Register Option](https://github.com/pret/pokeemerald/wiki/Make-Key-Items-That-Cannot-Be-Used-In-The-Field-Not-Show-A-Use-or-Register-Option)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📄 [Shop Items by Badge Count](https://github.com/pret/pokeemerald/wiki/Shop-Items-By-Badge-Count)|⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="Overworld">🌎</span></span><span title="RHH">🧬</span>
📄 [Prompt for reusing Repels](https://github.com/pret/pokeemerald/wiki/Prompt-for-reusing-Repels)|⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="Overworld">🌎</span></span><span title="RHH">🧬</span>
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=9986048&postcount=9)|⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="Overworld">🌎</span></span><span title="RHH">🧬</span>
📄 [Make Poké Balls usable outside of battles](https://github.com/pret/pokeemerald/wiki/Make-Pokeballs-Usable-Out-Of-Battle)|⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="GFX">🎨</span>
📙 [Change bag sound with the ones from FR](https://www.pokecommunity.com/showpost.php?p=10205757)|⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="GFX">🎨</span>
📙 [TM Case ported from FR and custom one!](https://www.pokecommunity.com/showpost.php?p=10378278)|⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="GFX">🎨</span>
📄 [Repeated Medicine Use](https://github.com/pret/pokeemerald/wiki/Repeated-Field-Medicine-Use)|⭐⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Nature Mints & Colored Stats](https://github.com/pret/pokeemerald/wiki/Nature-Mints-&-Colored-Stats)|⭐⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="Battle">⚔</span></span><span title="RHH">🧬</span>
📄 [Remove the extra save confirmation](https://github.com/pret/pokeemerald/wiki/Remove-the-extra-save-confirmation)|⭐|<span title="UI">📋</span><span title="Items">🎒</span></span><span title="RHH">🧬</span>
📙 [Shops with Single Items to Buy](https://www.pokecommunity.com/showpost.php?p=10133566&postcount=55)|⭐⭐|<span title="UI">📋</span><span title="Items">🎒</span>
📄 [Per Shop\Mart Item Prices](https://github.com/pret/pokeemerald/wiki/Per-Shop%5CMart-Item-Prices)|⭐⭐|<span title="UI">📋</span><span title="Items">🎒</span>
📄 [Add an EV\IV Stat Editor UI](https://github.com/pret/pokeemerald/wiki/Add-a-EV---IV-Stat-Editor-UI)|⭐⭐|<span title="UI">📋</span>
📄 [New Main Menu with Mugshot and Party](https://github.com/pret/pokeemerald/wiki/New-Main-Menu-UI-With-Mugshot-by-Archie-and-Mudskip)|⭐⭐|<span title="UI">📋</span>
📄 [Full Screen Start Menu UI](https://github.com/pret/pokeemerald/wiki/Full-Screen-Start-Menu-by-Archie-and-Mudskip)|⭐⭐|<span title="UI">📋</span>
📄 [New Birch's Briefcase With Fully Custom Starters](https://github.com/pret/pokeemerald/wiki/New-Birch's-Briefcase-With-Fully-Custom-Starters-by-Archie-and-Mudskip)|⭐⭐|<span title="UI">📋</span>
📄 [Move Item](https://github.com/pret/pokeemerald/wiki/Move-Item)|⭐|<span title="UI">📋</span><span title="Items">🎒</span></span><span title="RHH">🧬</span>
📙 [Bag Sorting](https://www.pokecommunity.com/showpost.php?p=10167488&postcount=84)|⭐|<span title="UI">📋</span><span title="Items">🎒</span></span><span title="RHH">🧬</span>
📙 [Special that lets the Player choose an item from the bag](https://www.pokecommunity.com/showpost.php?p=10463639)|⭐|<span title="UI">📋</span><span title="Items">🎒</span>
📙 [Coin Pokémarts](https://www.pokecommunity.com/showpost.php?p=10196356&postcount=139)|⭐⭐|<span title="UI">📋</span><span title="Items">🎒</span>
📙 [Increase Text Speed Beyond Fast](https://www.pokecommunity.com/showpost.php?p=10400198)|⭐|<span title="UI">📋</span><span title="Script">📝</span><span title="GFX">🎨</span><span title="RHH">🧬</span>
📙 [Use Fly/Flash from party menu if Pokémon is compatible](https://www.pokecommunity.com/showpost.php?p=10420068)|⭐|<span title="UI">📋</span><span title="Script">📝</span>
📙 [SBird's Dynamic Multichoice](https://www.pokecommunity.com/showthread.php?t=489984)|⭐⭐|<span title="UI">📋</span><span title="Script">📝</span><span title="RHH">🧬</span>
📙 [Allow specifying multi-choice options in scripts](https://www.pokecommunity.com/showpost.php?p=10158928)|⭐⭐|<span title="UI">📋</span><span title="Script">📝</span>
📙 [Multichoice2 - Improved Multichoice Command](https://www.pokecommunity.com/showpost.php?p=10521985)|⭐⭐|<span title="UI">📋</span><span title="Script">📝</span>
📙 [Simplistic Battle Intro](https://www.pokecommunity.com/showpost.php?p=10473117)|⭐|<span title="UI">📋</span><span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Quickly Run from Wild Battle by Holding Right](https://github.com/pret/pokeemerald/wiki/Quickly-Run-from-a-Battle-by-Holding-Right-While-the-Wild-Pok%C3%A9mon's-Name-Appears)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📙 [Gender-based Field Textboxes](https://www.pokecommunity.com/showpost.php?p=10383926&postcount=286)|⭐|<span title="UI">📋</span><span title="Overworld">🌎</span><span title="GFX">🎨</span>
📙 [Remove Map Popups On Maps With The Same Map Section](https://www.pokecommunity.com/showpost.php?p=10449889)|⭐|<span title="UI">📋</span><span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="RHH">🧬</span>
📄 [Chain Fishing](https://github.com/pret/pokeemerald/wiki/Chain-Fishing)|⭐|<span title="UI">📋</span><span title="Overworld">🌎</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Adding Multi-region Support](https://github.com/pret/pokeemerald/wiki/Adding-Multi-region-Support)|⭐|<span title="UI">📋</span><span title="Overworld">🌎</span><span title="Code">💻</span>
📙 [Pokémon Storage System in the Start Menu](https://www.pokecommunity.com/showpost.php?p=10127351&postcount=47)|⭐⭐|<span title="UI">📋</span><span title="Overworld">🌎</span>
📙 [Editing Default Options Settings](https://www.pokecommunity.com/showpost.php?p=9967853&postcount=5)|⭐|<span title="UI">📋</span><span title="Overworld">🌎</span>
📙 [Scrolling Multichoice Boxes for Scripts CHECK UPDATE](https://www.pokecommunity.com/showpost.php?p=9988938&postcount=12)|⭐⭐⭐|<span title="UI">📋</span><span title="Overworld">🌎</span>
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10172069&postcount=95)|⭐⭐⭐|<span title="UI">📋</span><span title="Overworld">🌎</span>
📙 [Disable Pokémon Animations](https://www.pokecommunity.com/showpost.php?p=10239948&postcount=189)|⭐|<span title="UI">📋</span><span title="GFX">🎨</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(And on Prof. Birch's intro Pokémon)](https://github.com/pret/pokeemerald/wiki/Disable-Pok%C3%A9mon-animation-on-Birch's-intro-Pok%C3%A9mon)|⭐|<span title="UI">📋</span><span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Spinda Second Frame Spot Addition](https://github.com/pret/pokeemerald/wiki/Spinda-Second-Frame-Spot-Addition)|⭐⭐|<span title="UI">📋</span><span title="GFX">🎨</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Improving the Pace of Battles](https://www.pokecommunity.com/showpost.php?p=10266925)|⭐|<span title="UI">📋</span><span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Faster HP Drain](https://github.com/pret/pokeemerald/wiki/Faster-HP-Drain)|⭐| <span title="UI">📋</span><span title="GFX">🎨</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Faster HP Drain for Pokemons whose HP are Under 48](https://www.pokecommunity.com/threads/simple-modifications-directory.416647/post-10786191)|⭐| <span title="UI">📋</span><span title="GFX">🎨</span><span title="Battle">⚔</span>
📙 [Hidden Power type in summary screen](https://www.pokecommunity.com/showpost.php?p=10269132)|⭐|<span title="UI">📋</span><span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Multi-Page Options Menu](https://github.com/pret/pokeemerald/wiki/Multipage-Options-Menu)|⭐|<span title="UI">📋</span><span title="GFX">🎨</span>
📄 [Options Plus ‐ Multipage Options Menu with Faster Text, HP‐EXP Bar Speeds and Metric](https://github.com/pret/pokeemerald/wiki/New-Options-Plus-%E2%80%90-Multipage-Options-Menu-with-Faster-Text,-HP%E2%80%90EXP-Bar-Speeds-and-Metric)|⭐|<span title="UI">📋</span><span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Colored stats by nature in summary screen](https://github.com/pret/pokeemerald/wiki/Colored-stats-by-nature-in-summary-screen)|⭐|<span title="UI">📋</span><span title="GFX">🎨</span><span title="RHH">🧬</span>
📙 [DS-Style Party Screens](https://www.pokecommunity.com/showpost.php?p=10218092&postcount=173)|⭐|<span title="UI">📋</span><span title="GFX">🎨</span>
📙 [Make text speed-up like holding the A/B buttons automatically](https://www.pokecommunity.com/showpost.php?p=10266385)|⭐|<span title="UI">📋</span><span title="GFX">🎨</span>
📙 [Make text autoscroll](https://www.pokecommunity.com/showpost.php?p=10266389)|⭐⭐|<span title="UI">📋</span><span title="GFX">🎨</span>
📄 [Adding New Menu/Text Border Themes](https://github.com/pret/pokeemerald/wiki/New-Custom-Menu-Border-Themes-(Basic))|⭐⭐|<span title="UI">📋</span><span title="GFX">🎨</span>
📙 [Add a New Wallpaper to the Pokemon Storage Box](https://www.pokecommunity.com/showpost.php?p=10528227)|⭐⭐⭐|<span title="UI">📋</span><span title="GFX">🎨</span>
📄 [Add Physical Special Split](https://github.com/pret/pokeemerald/wiki/add-physical-special-split)|⭐⭐|<span title="UI">📋</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Physical Special Split Icons In Battle](https://github.com/Jaizu/pokeemerald-public/commit/7eafd6e150ddfc91b2ea2cb52a18b5141a61d46e)|⭐⭐⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📄 [Physical Special Split Icons In Summary](https://github.com/pret/pokeemerald/wiki/Physical-Special-Split-Icons-In-Summary)|⭐⭐⭐|<span title="UI">📋</span>
📙 [Physical Special Split Icons In Battle (RHH Expansion only)](https://www.pokecommunity.com/showpost.php?p=10527471)|⭐⭐⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📄 [Adding a Pokémon Type & Disabling the Mystery Type](https://github.com/pret/pokeemerald/wiki/Adding-a-Pok%C3%A9mon-Type-&-Disabling-the-Mystery-Type)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Adding the Fairy Type](https://www.pokecommunity.com/showpost.php?p=10325868)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Learn moves upon evolution](https://github.com/pret/pokeemerald/wiki/Learn-moves-upon-evolution)|⭐⭐|<span title="UI">📋</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Instead of Asking to Stop learning a New Move, You'll be Asked to Continue Learning](https://github.com/pret/pokeemerald/wiki/Instead-of-Asking-to-Stop-learning-a-New-Move,-You'll-be-Asked-to-Continue-Learning)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📄 [Pushing B When Asked To Stop Learning Move Will Cancel Teaching The Move](https://github.com/pret/pokeemerald/wiki/Pushing-B-When-Asked-To-Stop-Learning-Move-Will-Cancel-Teaching-The-Move)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📙 [Remove Low Health Beeps](https://www.pokecommunity.com/showpost.php?p=10246778&postcount=194)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Tweaking the count of health beeps](https://github.com/pret/pokeemerald/wiki/Tweaking-the-count-of-health-beeps)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Show IVs/EVs in Summary Screen](https://github.com/pret/pokeemerald/wiki/Show-IVs-EVs-in-Summary-Screen)|⭐⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📙 [Make the game read the dynamic type of Hidden Power in battles](https://www.pokecommunity.com/showpost.php?p=10269149)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📙 [Have the game display Hidden Power's true base power (for pre - Gen VI power calculations)](https://www.pokecommunity.com/showpost.php?p=10269828)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📙 [Shortcut to run quickly from wild battles](https://www.pokecommunity.com/showpost.php?p=10460247)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📄 [Push B in wild battle moves to Run](https://github.com/pret/pokeemerald/wiki/Push-B-in-wild-battle-moves-to-Run)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📙 [Mid-battle Evolutions](https://www.pokecommunity.com/showpost.php?p=10464666)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📙 [Move Relearner as an option in the Pokémon Party Screen](https://www.pokecommunity.com/showpost.php?p=10470602)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📄 [Move Relearner as an option in the Pokémon Party Screen Ver.2](https://github.com/Ashingda/pokeemerald-public/wiki/Move-Relearner-as-an-option-in-the-Pok%C3%A9mon-Party-Screen-Ver.2)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📄 [Allow Move Relearner to Teach Moves that Pre Evolutions Know](https://github.com/pret/pokeemerald/wiki/Allow-Move-Relearner-to-Teach-Moves-that-Pre-Evolutions-Know)|⭐|<span title="UI">📋</span>
📙 [Show Type Effectiveness In Battle](https://www.pokecommunity.com/showpost.php?p=10167016&postcount=83)|⭐⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📄 [Show Type Effectiveness In Battle Using Pre Existing Function and Toggle in Option Menu](https://github.com/pret/pokeemerald/wiki/Show-Type-Effectiveness-In-Battle-Using-Pre-Existing--Function-and-Disable-in-Option-Menu)|⭐⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📄 [Add Description Submenu in Battles](https://github.com/pret/pokeemerald/wiki/Add-Description-Submenu)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Change the limbo slots' hardcoded Unown cry](https://www.pokecommunity.com/showpost.php?p=10016137)|⭐⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📙 [Change the Clock Time](https://www.pokecommunity.com/showpost.php?p=10481737)|⭐|<span title="UI">📋</span><span title="Code">💻</span>
📙 [Recover the R-button's Letter changing function of the naming screen.](https://www.pokecommunity.com/showpost.php?p=10541258&postcount=408)|⭐|<span title="UI">📋</span>
📙 [Scroll Start Menu](https://www.pokecommunity.com/showpost.php?p=10540680&postcount=405)|⭐|<span title="UI">📋</span>
📄 [Make the keyboard auto-switch to lowercase after the first character](https://github.com/pret/pokeemerald/wiki/Automatically-make-the-keyboard-switch-to-lowercase-after-the-first-character/)|⭐|<span title="UI">📋</span><span title="RHH">🧬</span>
📙 [Auto-switch to Lower Case in Naming Screen](https://www.pokecommunity.com/showpost.php?p=10199896&postcount=139)|⭐|<span title="UI">📋</span><span title="RHH">🧬</span>
📙 [Move Pokémon as first PSS option](https://www.pokecommunity.com/showpost.php?p=10065761)|⭐|<span title="UI">📋</span>
📄 [Allow the player to nickname their Pokémon from the party menu](https://github.com/pret/pokeemerald/wiki/Nickname-your-Pok%C3%A9mon-from-the-party-menu)|⭐|<span title="UI">📋</span>
📙 [Swap party screen slots using Select](https://www.pokecommunity.com/showpost.php?p=10420662)|⭐|<span title="UI">📋</span>
📙 [XY-style Wrapping Summary Screen](https://www.pokecommunity.com/showpost.php?p=10060875&postcount=27)|⭐|<span title="UI">📋</span>
📙 [Remove Contest Moves Tab from Summary Screen](https://www.pokecommunity.com/showpost.php?p=10183547&postcount=120)|⭐|<span title="UI">📋</span>
📙 [Start menu Page turning](https://www.pokecommunity.com/showpost.php?p=10523011)|⭐|<span title="UI">📋</span>
📄 [Remove the functionally redundant move grammar tables](https://github.com/pret/pokeemerald/wiki/Remove-the-functionally-redundant-move-grammar-tables)|⭐|<span title="UI">📋</span>
📙 [Editing the Save Screen](https://www.pokecommunity.com/showpost.php?p=10248117&postcount=195)|⭐⭐|<span title="UI">📋</span>
📙 [Swapping Order of Genders in the Intro](https://www.pokecommunity.com/showpost.php?p=10217558&postcount=171)|⭐⭐|<span title="UI">📋</span>
📙 [Preset Playable Character Name](https://www.pokecommunity.com/showpost.php?p=10371002)|⭐⭐|<span title="UI">📋</span>
📙 [UI Helper](https://www.pokecommunity.com/showpost.php?p=10441093)|⭐⭐|<span title="UI">📋</span>
📙 [Return/Frustration power in summary screen](https://www.pokecommunity.com/showpost.php?p=10575976&postcount=420)|⭐|<span title="UI">📋</span><span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [List Menu Item Coloring](https://github.com/pret/pokeemerald/wiki/List-Menu-Text-Coloring)|⭐|<span title="UI">📋</span>
📄 [Make L Button Be Turbo A When L=A Option Is Set](https://github.com/pret/pokeemerald/wiki/Make-L-Button-Be-Turbo-A-When-L=A-Option-Is-Set)|⭐|<span title="UI">📋</span>
📄 [Allow All Pokemon to Evolve Without Trading](https://github.com/pret/pokeemerald/wiki/Allow-All-Pokemon-to-Evolve-Without-Trading)|⭐|<span title="UI">🌎📋</span>
📄 [Show Species That You're Switching For in the Party Menu](https://github.com/pret/pokeemerald/wiki/Show-Species-That-You're-Switching-For-in-the-Party-Menu)|⭐|<span title="UI">📋</span><span title="Battle">⚔</span>
📄 [Show a throbber animation while the game is saving](https://github.com/pret/pokeemerald/wiki/Show-a-throbber-animation-while-the-game-is-saving)|⭐|<span title="UI">📋</span>
📙 [Evolving a Pokémon from within the party screen](https://www.pokecommunity.com/threads/simple-modifications-directory.416647/page-25#post-10780812)|⭐|<span title="UI">📋</span>
📙 [Faster HP Recovery in the Party Menu](https://www.pokecommunity.com/threads/simple-modifications-directory.416647/post-10877132)|⭐|<span title="UI">📋</span>
📄 [Craft Menu / Crafting System](https://github.com/redsquidz/pokeemerald/wiki/Craft-Menu)|⭐|<span title="UI">📋</span><span title="Items">🎒</span><span title="Script">📝
📄 [Make Move Relearner Teach Egg Moves With A Flag](https://github.com/pret/pokeemerald/wiki/Make-Move-Relearner-Teach-Egg-Moves-With-A-Flag)|⭐|<span title="UI">📋</span><span title="Script">📝
📄 [UI and Menu Resources (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/UI-and-menu-resources)|⭐⭐|<span title="UI">📋</span>
📄 [Generating Title Screen Text Graphic (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Generating-Title-Screen-Text-Graphic)|⭐⭐|<span title="UI">📋</span>
📄 [Support 2x2 Cities on the Region Map (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Support-2x2-Cities-on-the-Region-Map)|⭐⭐|<span title="UI">📋</span>
📄 [How to Change the Title Screen for pokeemerald (and expansion) (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/How-to-Change-the-Title-Screen-for-pokeemerald-(and-expansion))|⭐⭐|<span title="UI">📋</span>
📄 [Skip large gaps in the Pokédex (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Skip-large-gaps-in-Pok%C3%A9dex)|⭐⭐|<span title="UI">📋</span>
📄 [Quest Menu (ghoulslash)](https://www.pokecommunity.com/showthread.php?t=434462)|⭐⭐|<span title="UI">📋</span>
📄 [Unbound Quest Menu](https://github.com/PokemonSanFran/pokeemerald/wiki/Unbound-Quest-Menu)|⭐⭐|<span title="UI">📋</span>
📄 [Force Save (rather than ask to save)](https://github.com/pret/pokeemerald/wiki/Force-Save)|⭐|<span title="UI">📋</span><span title="Code">💻</span>
📄 [Have Only One Starter Pokemon In Birch's Bag](https://github.com/pret/pokeemerald/wiki/Have-Only-One-Starter-Pokemon-In-Birch's-Bag)|⭐|<span title="UI">📋</span><span title="Code">💻</span>
📄 [Single Mystery Random Starter in Birch's Bag](https://github.com/pret/pokeemerald/wiki/Single-Mystery-Random-Starter)|⭐|<span title="UI">📋</span><span title="Code">💻</span>
📄 [Add a 4th Random Starter in Birch's Bag](https://github.com/Ashingda/pokeemerald-public/wiki/Add-a-4th-Random-Starter-in-Birch's-Bag)|⭐|<span title="Battle">⚔📋</span>
📄 [Reset Legendaries When Beating Elite Four](https://github.com/pret/pokeemerald/wiki/Reset-Legendaries-When-Beating-Elite-Four)|⭐|<span title="UI">📋</span><span title="Code">💻</span>
📄 [Default Names When Pressing Start On Name Entry Screen](https://github.com/pret/pokeemerald/wiki/Default-Names-on-Name-Entry-Screen)|⭐|<span title="UI">📋</span><span title="Code">💻</span>
[⬆️ Back to the top](#list)

### Item
Anything involving items.

Title|<span title="⭐: Simply removing and adding particular lines OR pulling in a feature branch.⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.">Difficulty</span>|<span>Tags</span>
--|:-:|:-:
📄 [Set Up Item Balls on a Map Without Needing New Scripts](https://github.com/pret/pokeemerald/wiki/Set-Up-Item-Balls-on-a-Map-Without-Needing-New-Scripts)|⭐|<span title="Items">🎒</span><span title="Script">📝</span><span title="Overworld">🌎</span><span title="RHH">🧬</span>
📙 [Plural giveitem](https://www.pokecommunity.com/showpost.php?p=10177314&postcount=107)|⭐|<span title="Items">🎒</span><span title="Script">📝</span><span title="Overworld">🌎</span>
📙 [DPPt 2-in-1 Bike](https://www.pokecommunity.com/showpost.php?p=10161144&postcount=74) and [Alternative Implementation](https://www.pokecommunity.com/showpost.php?p=10217718&postcount=172)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📄 [Proper Plural "giveitem" Command](https://github.com/pret/pokeemerald/wiki/Plural-Giveitem)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📙 [Faster Berry Interactions](https://www.pokecommunity.com/showpost.php?p=10164065&postcount=82)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📙 [Surfboard](https://www.pokecommunity.com/showpost.php?p=10201173&postcount=140)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10407444)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📙 [HM Items](https://www.pokecommunity.com/showpost.php?p=10386496)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📄 [QOL Field Moves / HMs as items](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves)|⭐⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📙 [Modifying the Pickup Ability's Item Table](https://www.pokecommunity.com/showpost.php?p=9987541&postcount=11)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📙 [Display Item Desciptions on First Obtain](https://www.pokecommunity.com/showpost.php?p=10126502&postcount=46)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span><span title="RHH">🧬</span>
📙 [Register Items with L/R](https://www.pokecommunity.com/showpost.php?p=10134388&postcount=56)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📙 [Checking Ash Collected in Soot Sack](https://www.pokecommunity.com/showpost.php?p=10222284&postcount=178)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📙 [Remove the Need to Water Berries on Rainy Routes](https://www.pokecommunity.com/showpost.php?p=10349397&postcount=258)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📙 [Headbutt in the overworld](https://www.pokecommunity.com/showpost.php?p=10401331)|⭐|<span title="Items">🎒</span><span title="Overworld">🌎</span>
📄 [FRLG/DP+ White Out Money Calculation](https://github.com/pret/pokeemerald/wiki/Better-White-Out-Money-Calculation)|⭐|<span title="Items">🎒</span><span title="Battle">⚔</span><span title="Code">💻</span><span title="RHH">🧬</span>
📄 [Update Sitrus Berry's effect to Gen 4 standard](https://github.com/pret/pokeemerald/wiki/Update-Sitrus-Berry's-effect-to-Gen-4-standard)|⭐|<span title="Items">🎒</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Gracidea Item](https://www.pokecommunity.com/showpost.php?p=10219459&postcount=174)|⭐|<span title="Items">🎒</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Infinite TM usage and unsellable](https://github.com/pret/pokeemerald/wiki/Infinite-TM-usage)|⭐|<span title="Items">🎒</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Only Buy TMs & HMs Once](https://www.pokecommunity.com/showpost.php?p=10182590&postcount=117)|⭐|<span title="Items">🎒</span><span title="Battle">⚔</span>
📙 [Modifying TM & HM Moves](https://www.pokecommunity.com/showpost.php?p=10140674&postcount=60)|⭐|<span title="Items">🎒</span><span title="Battle">⚔</span>
📙 [Item field effect functions to increase/decrease Individual Values (IVs)](https://www.pokecommunity.com/showpost.php?p=10469674)|⭐|<span title="Items">🎒</span><span title="Battle">⚔</span>
📄 [Disable Bag use In Battle](https://github.com/pret/pokeemerald/wiki/Disable-Bag-Use-In-Battle)|⭐|<span title="Items">🎒</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Disable Catching Pokemon](https://github.com/pret/pokeemerald/wiki/Disable-Catching-Pokemon)|⭐|<span title="Items">🎒</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [More Trainer Items](https://www.pokecommunity.com/showpost.php?p=10131863&postcount=54)|⭐⭐|<span title="Items">🎒</span><span title="Battle">⚔</span>
📄 [Shuckle makes Berry Juice](https://github.com/pret/pokeemerald/wiki/Shuckle-makes-Berry-Juice)|⭐|<span title="Items">🎒</span>
📄 [Increase bag item capacity to 999 items in a stack](https://github.com/pret/pokeemerald/wiki/Increase-item-bag-capacity)|⭐|<span title="Items">🎒</span>
📄 [Make the Bag Able to Hold 120 Items Instead of 30](https://github.com/pret/pokeemerald/wiki/Make-the-Bag-Able-to-Hold-120-Items-Instead-of-30)|⭐|<span title="Items">🎒</span><span title="RHH">🧬</span>
📄 [Item Automatically Goes to PC if Bag is Full](https://github.com/pret/pokeemerald/wiki/Item-Automatically-Goes-to-PC-if-Bag-is-Full)|⭐⭐|<span title="Script">📝</span><span title="Overworld">🌎</span>  
📄 [Changing the Money Limit](https://github.com/pret/pokeemerald/wiki/Increase-money-limit)|⭐|<span title="Items">🎒</span><span title="RHH">🧬</span>
📄 [LGPE-Style Bonus Premier Balls](https://github.com/pret/pokeemerald/wiki/LGPE-Style-Bonus-Premier-Balls)|⭐|<span title="Items">🎒</span>
📙 [New PokéBalls with Unique Images](https://www.pokecommunity.com/showpost.php?p=9998013&postcount=18)|⭐|<span title="Items">🎒</span>
📙 [Editing Player PC Items](https://www.pokecommunity.com/showpost.php?p=9962254&postcount=2)|⭐|<span title="Items">🎒</span>
📙 [Changing the Beginning Amount of Money](https://www.pokecommunity.com/showpost.php?p=9967852&postcount=4)|⭐|<span title="Items">🎒</span>
📙 [Feed any number of pokéblocks](https://www.pokecommunity.com/showpost.php?p=10364627)|⭐|<span title="Items">🎒</span>
📄 [Change initial PC items](https://github.com/pret/pokeemerald/wiki/Change-initial-PC-items)|⭐|<span title="Items">🎒</span>
📄 [Add Thief Ball](https://github.com/pret/pokeemerald/wiki/Add-Thief-Ball)|⭐⭐⭐|<span title="Items">🎒</span><span title="Battle">⚔</span><span title="Script">📝</span><span title="GFX">🎨</span>
📄 [Create Written Mail In PC Mailbox (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Create-Written-Mail-In-PC-Mailbox)|⭐⭐|<span title="Items">🎒</span>
📄 [Speed Up Held Item Animation (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Speed-Up-Held-Item-Animation)|⭐⭐|<span title="Items">🎒</span>
📄 [Making Hidden Items Respawn Everyday (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Making-Hidden-Items-Respawn-Everyday)|⭐⭐|<span title="Items">🎒</span>
📄 [How To Add New Items](https://github.com/pret/pokeemerald/wiki/How-To-Add-New-Items)|⭐⭐|<span title="Items">🎒</span>
📄 [Pokevial: healing Pokemon with a new item (PSF)](https://github.com/PokemonSanFran/pokeemerald/wiki/pokevial)|⭐⭐|<span title="Items">🎒</span>
📄 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Alternative Method by devolov](https://github.com/pret/pokeemerald/wiki/Add-A-PokeVial-Item)|⭐⭐|<span title="Items">🎒</span>
📙 [Hexorb (for pokeemerald)](https://www.pokecommunity.com/threads/simple-modifications-directory.416647/post-10993830)|⭐⭐|<span title="Items">🎒</span>
📄 [Hexorb (for expansion only)](https://github.com/PokemonSanFran/pokeemerald/wiki/hexorb)|⭐⭐|<span title="Items">🎒</span>
📄 [Infinite Rare Candy Item](https://github.com/pret/pokeemerald/wiki/Infinity-Rare-Candy-Item)|⭐⭐|<span title="Items">🎒</span>
📄 [Rock Smash Gives Items](https://github.com/pret/pokeemerald/wiki/Rock-Smash-Gives-Items)|⭐⭐|<span title="Items">🎒</span>
📄 [Shining Ball - a ball to capture a pokemon and make it shiny](https://github.com/pret/pokeemerald/wiki/Shining-Ball-%E2%80%90-a-ball-to-capture-a-pokemon-and-make-it-shiny)|⭐⭐|<span title="Items">🎒</span><span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Add New Pokeballs (from Johto, Sinnoh and others)](https://github.com/pret/pokeemerald/wiki/Add-New-Poke-Balls)|⭐⭐|<span title="Items">🎒</span><span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Shiny Charm - add extra shiny chances](https://github.com/pret/pokeemerald/wiki/Shiny-Charm-%E2%80%90-add-extra-shiny-chances)|⭐⭐|<span title="Items">🎒</span><span title="Battle">⚔</span>
[⬆️ Back to the top](#list)

### Scripting
Anything involving scripting.

Title|<span title="⭐: Simply removing and adding particular lines OR pulling in a feature branch.⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.">Difficulty</span>|<span>Tags</span>
--|:-:|:-:
📄 [The Basics of Scripting](https://github.com/pret/pokeemerald/wiki/The-Basics-of-Scripting)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span>
📙 [Prevent Map Fade With A Flag](https://www.pokecommunity.com/showpost.php?p=10354233)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="GFX">🎨</span>
📙 [Global Field Tints](https://www.pokecommunity.com/showpost.php?p=10372778)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="GFX">🎨</span>
📄 [Display Mugshots in the Overworld](https://github.com/pret/pokeemerald/wiki/Mugshots-System-%E2%80%90-Display-Mugshots-Other-Images-In-The-Overworld)|⭐⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="GFX">🎨</span>
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Complementary Msgbox Macro)](https://www.pokecommunity.com/showpost.php?p=10593661&postcount=444)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span>
📙 [Headbutt tree for Pokeemerald](https://www.pokecommunity.com/showpost.php?p=10193109)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="Battle">⚔</span>
📙 [Gen. 4 Styled Deoxys Form Change in the Overworld](https://www.pokecommunity.com/showpost.php?p=10259063&postcount=197)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Rotom Form Change in Overworld](https://www.pokecommunity.com/showpost.php?p=10214373&postcount=168)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Resume Game After Whiting Out (Scripted Loss)](https://github.com/PokemonSanFran/pokeemerald/wiki/No-Whiteout-After-Player-Loss)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="Battle">⚔</span>
📙 [Ability Tutor](https://www.pokecommunity.com/showpost.php?p=10196552&postcount=138)|⭐⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="Battle">⚔</span>
📙 [New Movement Actions](https://www.pokecommunity.com/showpost.php?p=10160785&postcount=70)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span>
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10374475)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span>
📙 [Skipping the Poochyena Battle After Starter Choice](https://www.pokecommunity.com/showpost.php?p=9995188&postcount=16)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span>
📙 [Move camera to a coordinates and return camera to the player specials](https://www.pokecommunity.com/showpost.php?p=10211150)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span>
📄 [Trigger Map Scripts By Flag](https://github.com/pret/pokeemerald/wiki/Trigger-Map-Scripts-By-Flag)|⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="RHH">🧬</span>
📙 [Change Object Event Movement Type in Real Time](https://www.pokecommunity.com/showpost.php?p=10163613&postcount=81)|⭐⭐⭐|<span title="Script">📝</span><span title="Overworld">🌎</span>
📙 [Earn battle points from trainer battles (with a variable)](https://www.pokecommunity.com/showpost.php?p=10422051)|⭐|<span title="Script">📝</span><span title="GFX">🎨</span><span title="Battle">⚔</span>
📙 [Have Berry Trees No Longer Disappear](https://www.pokecommunity.com/showpost.php?p=10142996&postcount=63)|⭐|<span title="Script">📝</span><span title="GFX">🎨</span>
📄 [Implementing the “textcolor” script command from FRLG and give object events their own text colour](https://github.com/pret/pokeemerald/wiki/Implementing-the-%E2%80%9Ctextcolor%E2%80%9D-script-command-from-FRLG-and-give-object-events-their-own-text-colour)|⭐⭐|<span title="Script">📝</span><span title="GFX">🎨</span>
📙 [IV Checker NPC](https://www.pokecommunity.com/showpost.php?p=10160888&postcount=71)|⭐|<span title="Script">📝</span><span title="Battle">⚔</span>
📙 [Setting EVs with Scripting Specials](https://www.pokecommunity.com/showpost.php?p=10162417&postcount=80)|⭐|<span title="Script">📝</span><span title="Battle">⚔</span>
📙 [In-game Trading with Self](https://www.pokecommunity.com/showpost.php?p=10215480&postcount=169)|⭐|<span title="Script">📝</span><span title="Battle">⚔</span>
📙 [Give Custom Mon](https://www.pokecommunity.com/showpost.php?p=10203404)|⭐|<span title="Script">📝</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Create Party Mon](https://github.com/pret/pokeemerald/wiki/Temporarily-Replace-Player-or-Enemy-Party-Pokemon)|⭐|<span title="Script">📝</span><span title="Battle">⚔</span>
📙 [Preserve Trainer Party Order](https://www.pokecommunity.com/showpost.php?p=10192507)|⭐⭐|<span title="Script">📝</span><span title="Battle">⚔</span>
📙 [Wonder Trade](https://www.pokecommunity.com/showpost.php?p=10357573)|⭐|<span title="Script">📝</span>
📙 [Get or Set a Pokémon's Seen/Caught flag from within a script](https://www.pokecommunity.com/showpost.php?p=10411816&postcount=302)|⭐|<span title="Script">📝</span>
📙 [Check for a Specific Pokémon Species](https://www.pokecommunity.com/showpost.php?p=10213715&postcount=167)|⭐|<span title="Script">📝</span>
📙 [Full National Dex](https://www.pokecommunity.com/showpost.php?p=10091614)|⭐|<span title="Script">📝</span><span title="RHH">🧬</span>
📙 [Use variables with setmonmove](https://www.pokecommunity.com/showpost.php?p=10237041)|⭐|<span title="Script">📝</span>
📙 [Text shortcut to print a Pokémon's nickname](https://www.pokecommunity.com/showpost.php?p=10498042)|⭐|<span title="Script">📝</span>
📄 [Useful scripting commands](https://github.com/pret/pokeemerald/wiki/Useful-Scripting-Specials)|⭐|<span title="Script">📝</span>
📄 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Supplementary Scripting Macros](https://github.com/pret/pokeemerald/wiki/Supplementary-Scripting-Macros)|⭐|<span title="Script">📝</span>
📄 [Dynamic Trade Names](https://github.com/pret/pokeemerald/wiki/Dynamic-Trade-Names)|⭐|<span title="Script">📝</span>
📄 [Copy Metatile IDs Other Map](https://github.com/pret/pokeemerald/wiki/Set-Metatile-IDs-From-Another-Map)|⭐|<span title="Script">📝</span>
📄 [Ability Switcher via special](https://github.com/pret/pokeemerald/wiki/Ability-Switcher-via-special)|⭐|<span title="Script">📝</span>
📄 [Generate random nicknames on each Pokemon naming screen (FireRed)](https://github.com/CharlesAverill/pokefirered/wiki/Generate-random-nicknames-on-each-Pokemon-naming-screen)|⭐|<span title="Script">📝</span>
📄 [Reclaim Unused Flags](https://github.com/pret/pokeemerald/wiki/Reclaim-Unused-Flags)|⭐⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [Rearrange And Organise Flags](https://github.com/pret/pokeemerald/wiki/Rearrange-And-Organise-Flags)|⭐⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [Ruins of Alph Sliding Puzzles](https://github.com/pret/pokeemerald/wiki/Ruins-of-Alph-Sliding-Puzzles)|⭐⭐⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="Code">💻</span>
📄 [Branched Alolan Evolution](https://github.com/pret/pokeemerald/wiki/Branched-Alolan-Evolution)|⭐⭐|<span title="Items">🎒</span><span title="Script">📝</span><span title="GFX">🎨</span><span title="Code">💻</span><span title="RHH">🧬</span>
📄 [NPCs Give Pokemon Box RS Gift Eggs (with special moves)](https://github.com/pret/pokeemerald/wiki/NPCs-Give-Pokemon-Box-RS-Gift-Eggs)|⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [Daily Random Egg](https://github.com/pret/pokeemerald/wiki/Daily-Random-Egg)|⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [Add A Pokemon Seller In Mauville Game Corner](https://github.com/pret/pokeemerald/wiki/Add-A-Pokemon-Seller-In-Mauville-Game-Corner)|⭐⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [New Evolution Methods & Block Evolution (updated 07/01/2026)](https://github.com/pret/pokeemerald/wiki/New-Evolution-Methods)|⭐⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [TeamAqua's Useful Script Commands, Specials, and Macros](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Useful-Script-Commands,-Specials,-and-Macros)|⭐⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [A Crash Course on Cutscenes (FAQ)](https://github.com/tustin2121/pokeemerald/wiki/A-Crash-Course-on-Cutscenes-(FAQ))|⭐⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [Time based Nurse Joy greetings (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Time-based-Nurse-Joy-greetings)|⭐⭐|<span title="Script">📝</span>
📄 [Continue Script After Warp (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Continue-Script-After-Warp)|⭐⭐|<span title="Script">📝</span>
📄 [Game Corner Expansion](https://github.com/pret/pokeemerald/wiki/Expanded-Game-Corner)|⭐⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="Code">💻</span>
📙 [Allow Releasing An Egg](https://www.pokecommunity.com/threads/pokeemerald-allow-release-egg.536952/)|⭐⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="Code">💻</span>
📄 [Reclaim Unused Vars](https://github.com/pret/pokeemerald/wiki/Reclaim-Unused-Vars)|⭐⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [Rearrange And Organise Vars](https://github.com/pret/pokeemerald/wiki/Rearrange-And-Organise-Vars)|⭐⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [Rewards For Beating Elite Four With And Owning Specific Pokemon (AKA Living Dex) by scolandrea](https://github.com/pret/pokeemerald/wiki/Rewards-For-Beating-Elite-Four-With-And-Owning-Specific-Pokemon-by-scolandrea)|⭐⭐⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [Shiny Random Egg](https://github.com/pret/pokeemerald/wiki/Shiny-Random-Egg)|⭐|<span title="UI">📋</span><span title="Code">💻</span>
📄 [Evolution Based On Caught Pokeball](https://github.com/pret/pokeemerald/wiki/Evolution-Based-On-Caught-Pokeball)|⭐⭐|<span title="Script">📝</span><span title="Code">💻</span>
📄 [Evolution With A Status Condition](https://github.com/pret/pokeemerald/wiki/Evolution-with-a-status-condition)|⭐|<span title="Script">📝</span><span title="Code">💻</span>
[⬆️ Back to the top](#list)

### Overworld
Anything involving the overworld.

Title|<span title="⭐: Simply removing and adding particular lines OR pulling in a feature branch.⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.">Difficulty</span>|<span>Tags</span>
--|:-:|:-:
📙 [Day/Night encounters](https://www.pokecommunity.com/showpost.php?p=10450677)|⭐⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Overworld Expansion: Add More Than 255 Overworld Objects (updated June 2026)](https://github.com/pret/pokeemerald/wiki/Overworld-Expansion)|⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="Code">💻</span><span title="RHH">🧬</span>
📄 [Dynamic overworld palette system (updated May 2026)](https://github.com/pret/pokeemerald/wiki/Dynamic-overworld-palette-system)|⭐⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="Code">💻</span><span title="RHH">🧬</span>
📄 [Stair Warps](https://github.com/pret/pokeemerald/wiki/Stair-Warps)|⭐⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="Code">💻</span>
📄 [Custom Border Dimensions](https://github.com/pret/pokeemerald/wiki/Custom-Border-Dimensions)|⭐⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span>
📙 [Fog Blending](https://www.pokecommunity.com/showpost.php?p=10222192&postcount=177)|⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span>
📙 [Sideways Stairs](https://www.pokecommunity.com/showthread.php?t=435887)|⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span>
📙 [Adding Footprints](https://www.pokecommunity.com/showpost.php?p=10410294)|⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="RHH">🧬</span>
📄 [Remove Warp Fadescreen with a Flag](https://github.com/pret/pokeemerald/wiki/Remove-Warp-Fadescreen)|⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span>
📄 [Spawn an invisible Player](https://github.com/pret/pokeemerald/wiki/Spawn-Invisible-Player)|⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span>
📄 [Adding new event object or overworld sprites (updated for INCGFX)](https://github.com/pret/pokeemerald/wiki/Adding-new-event-object-or-overworld-sprites-(updated-for-INCGFX))|⭐⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span>
📙 [Surviving Poison Outside of Battle with 1HP](https://www.pokecommunity.com/showpost.php?p=10068565&postcount=32)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span></span><span title="RHH">🧬</span>
📙 [Implement a metatile behavior for Feebas encounters](https://www.pokecommunity.com/showpost.php?p=10343498)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span>
📄 [Fish Will Now Always Get on Hook](https://github.com/pret/pokeemerald/wiki/Fish-Will-Now-Always-Get-on-Hook)|⭐|<span title="Overworld">🌎</span>
📄 [Allow Feebas Fishing Anywhere in Route 119](https://github.com/pret/pokeemerald/wiki/Allow-Feebas-to-be-caught-on-any-Valid-Fishing-Spot-in-Route-119-rather-than-only-Three)|⭐|<span title="Overworld">🌎</span>
📙 [Let a Pokémon Forget Any Move](https://www.pokecommunity.com/showpost.php?p=10182839&postcount=119)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span>
📙 [Scripted Evolution](https://www.pokecommunity.com/showpost.php?p=10552961&postcount=414)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Pokémon with Poison Heal Unaffected by Poison in the Overworld](https://www.pokecommunity.com/showpost.php?p=10349195&postcount=256)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span>
📙 [Changing encounter groups with map scripts](https://www.pokecommunity.com/showpost.php?p=10315616)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span>
📙 [Curve low-leveled wild Pokemon](https://www.pokecommunity.com/showpost.php?p=10356613)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span>
📙 [Randomizing the Player's party's moves](https://www.pokecommunity.com/showpost.php?p=10453539)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span>
📄 [Speedy Pokecenter Healing](https://github.com/pret/pokeemerald/wiki/Speedy-Nurse-Joy)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span>
📄 [Make Pokemon Not Heal When Going into PC](https://github.com/pret/pokeemerald/wiki/Make-Pokemon-Not-Heal-When-Going-into-PC)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Toggling Trainers "Seeing" You](https://github.com/pret/pokeemerald/wiki/Toggle-Trainer-Sight)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Allow Running From Trainer Battles](https://github.com/pret/pokeemerald/wiki/Allow-Running-From-Trainer-Battles)|⭐|<span title="Overworld">🌎</span>
📄 [Cleanse Tag Avoid All Wild Encounters; PokeDoll Avoid Trainers Seeing You](https://github.com/pret/pokeemerald/wiki/Make-Cleanse-Tag-Avoid-All-Wild-Encounters-and-Usable-If-Held-By-Anyone-in-Your-Party;-Make-PokeDoll-Do-the-Same-for-Trainers-Seeing-You)|⭐|<span title="Overworld">🌎</span>
📙 [Deactivate Wild Encounters With A Flag](https://www.pokecommunity.com/showthread.php?t=418935)|⭐⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [How to add a new ability](https://github.com/pret/pokeemerald/wiki/How-to-add-a-new-ability)|⭐⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Disabling Union Room check when entering Pokémon Centers](https://github.com/pret/pokeemerald/wiki/Disabling-Union-Room-check-when-entering-Pok%C3%A9mon-Centers)|⭐|<span title="Overworld">🌎</span><span title="Code">💻</span>
📄 [Enable the Reset RTC Feature](https://github.com/pret/pokeemerald/wiki/Enable-the-Reset-RTC-Feature)|⭐|<span title="Overworld">🌎</span><span title="Code">💻</span>
📄 [Triple-layer metatiles](https://github.com/pret/pokeemerald/wiki/Triple-layer-metatiles)|⭐⭐|<span title="Overworld">🌎</span><span title="Code">💻</span>
📙 [Rival Nicknaming](https://www.pokecommunity.com/showpost.php?p=10211189&postcount=153)|⭐|<span title="Overworld">🌎</span>
📄 [Allow running indoors](https://github.com/pret/pokeemerald/wiki/Allow-running-indoors)|⭐|<span title="Overworld">🌎</span><span title="RHH">🧬</span>
📄 [Pokecenters disregard eggs](https://github.com/pret/pokeemerald/wiki/Pokecenters-Disregard-Eggs)|⭐|<span title="Overworld">🌎</span>
📙 [Auto-Run](https://www.pokecommunity.com/showpost.php?p=10161076&postcount=72)|⭐|<span title="Overworld">🌎</span>
📄 [Push B to Toggle Running Shoes](https://github.com/pret/pokeemerald/wiki/Push-B-to-Toggle-Running-Shoes)|⭐|<span title="Overworld">🌎</span>
📙 [Removing Badge Checks for HMs](https://www.pokecommunity.com/showpost.php?p=10036664)|⭐|<span title="Overworld">🌎</span>
📙 [Flying Taxis](https://www.pokecommunity.com/showpost.php?p=10262538)|⭐|<span title="Overworld">🌎</span>
📙 [Fast Surfing](https://www.pokecommunity.com/showpost.php?p=10137446&postcount=59)|⭐|<span title="Overworld">🌎</span>
📙 [Running speed by default](https://www.pokecommunity.com/showpost.php?p=10541790&postcount=409)|⭐|<span title="Overworld">🌎</span>
📙 [Modifying the Start Location](https://www.pokecommunity.com/showpost.php?p=9982673&postcount=8)|⭐|<span title="Overworld">🌎</span>
📙 [Force Set Player Gender](https://www.pokecommunity.com/showpost.php?p=10036385&postcount=2)|⭐|<span title="Overworld">🌎</span>
📙 [Locktarget Scripting Command](https://www.pokecommunity.com/showpost.php?p=10346756&postcount=255)|⭐|<span title="Overworld">🌎</span>
📙 [Rock Climb](https://www.pokecommunity.com/showpost.php?p=10202403)|⭐|<span title="Overworld">🌎</span>
📙 [Grindrunning For Easier Diagonal Movement](https://www.pokecommunity.com/showpost.php?p=10202986)|⭐|<span title="Overworld">🌎</span>
📙 [Auto-read signposts](https://www.pokecommunity.com/showpost.php?p=10327708)|⭐|<span title="Overworld">🌎</span>
📙 [Allow player to change direction while moving](https://www.pokecommunity.com/showpost.php?p=10402610)|⭐|<span title="Overworld">🌎</span>
📄 [Run Custom Scripts on Trainer Sight](https://github.com/pret/pokeemerald/wiki/Trainer-Scripts)|⭐|<span title="Overworld">🌎</span>
📄 [Omnidirectional Jump Behavior](https://github.com/pret/pokeemerald/wiki/Omnidirectional-Jump)|⭐⭐|<span title="Overworld">🌎</span>
📄 [Make Daycare Faster at Leveling Pokémon](https://github.com/pret/pokeemerald/wiki/Make-Daycare-Faster-at-Leveling-Pok%C3%A9mon)|⭐|<span title="Overworld">🌎</span>
📄 [Add PC Access in PokeNav](https://github.com/pret/pokeemerald/wiki/Add-PC-Access-in-PokeNav)|⭐⭐|<span title="Overworld">🌎🎨</span>
📄 [Use HMs Without Any Pokemon in your Party Knowing Them](https://github.com/pret/pokeemerald/wiki/Use-HMs-Without-Any-Pokemon-in-your-Party-Knowing-Them)|⭐|<span title="Overworld">🌎</span>
📄 [Allow Both Latios and Latias Appear](https://github.com/pret/pokeemerald/wiki/Allow-Both-Latios-and-Latias-Appear.)|⭐|<span title="Overworld">🌎</span><span title="Battle">⚔</span>
📄 [Get Match Calls Only If Caller Wants a Rematch](https://github.com/pret/pokeemerald/wiki/Get-Match-Calls-Only-If-Caller-Wants-a-Rematch)|⭐|<span title="Overworld">🌎</span>
📄 [Allow Jumping Over Ledges with Acro Bike](https://github.com/pret/pokeemerald/wiki/Allow-Jumping-Over-Ledges-with-Acro-Bike)|⭐|<span title="Overworld">🌎</span>
📄 [Trainers No Longer Spin to Face You Right As You Pass Them](https://github.com/pret/pokeemerald/wiki/Trainers-No-Longer-Spin-to-Face-You-Right-As-You-Pass-Them)|⭐| <span title="Overworld">🌎</span>
📄 [All Trees Permanently Get Cut](https://github.com/pret/pokeemerald/wiki/All-Trees-Permanently-Get-Cut)|⭐| <span title="Overworld">🌎</span>
📄 [Name Rater Allows Traded Pokemon to be Renamed](https://github.com/pret/pokeemerald/wiki/Name-Rater-Allows-Traded-Pokemon-to-be-Renamed)|⭐| <span title="Overworld">🌎</span>
📄 [Nuzlocke Challenge](https://github.com/pret/pokeemerald/wiki/Add-Nuzlocke-Challenge)|⭐⭐⭐| <span title="Overworld">🌎</span> <span title="UI">📋</span> <span title="Battle">⚔</span><span title="Script">📝</span>
📄 [Add Difficulty Mode](https://github.com/pret/pokeemerald/wiki/Add-Difficulty-Mode)|⭐| <span title="Overworld">🌎</span> <span title="UI">📋</span> <span title="Battle">⚔</span><span title="Script">📝</span><span title="RHH">🧬</span>
📄 [Change Trainer Parties Depending on Difficulty (Easy/Challenge mode)](https://github.com/pret/pokeemerald/wiki/Change-Enemy-Trainer-Parties-Depending-on-Difficulty)|⭐⭐| <span title="UI">📋</span> <span title="Battle">⚔</span> <span title="RHH">🧬</span> 
📄 [How to delete a map](https://github.com/pret/pokeemerald/wiki/How-to-delete-a-map)|⭐⭐| <span title="Overworld">🌎</span>
📄 [Ability to Create Multiple Secret Bases](https://github.com/pret/pokeemerald/wiki/Make-Multiple-Secret-Bases)|⭐| <span title="Overworld">🌎</span>
📙 [New Mapsec / Map PopUp](https://www.pokecommunity.com/showthread.php?t=433496)|⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="Code">💻</span>
📄 [Converting/Porting FR Tilesets](https://github.com/pret/pokeemerald/wiki/Converting-to-FR-Tilesets)|⭐⭐⭐| <span title="Overworld">🌎</span>
📄 [Porting FR Tilesets to Emerald (alternate version)](https://github.com/pret/pokeemerald/wiki/Porting-Fired-Tilesets-to-Emerald-(alternate-version))|⭐⭐⭐| <span title="Overworld">🌎</span>
📙 [FakeRTC - An Unreal Time Clock](https://www.pokecommunity.com/showpost.php?p=10678054&postcount=480)|⭐⭐|<span title="Code">💻</span><span title="RHH">🧬</span>
📄 [Remove the Select sound when interacting with a specific Event Script](https://github.com/pret/pokeemerald/wiki/Remove-'Select'-Sound-From-Specific-Map-Events)|⭐|<span title="Code">🌎📝</span>
📄 [Add Walking Animations to All NPCs](https://github.com/pret/pokeemerald/wiki/Adding-Walking-Animations-to-All-NPCs)|⭐| <span title="Overworld">🌎</span>
📄 [Make Ledge Jumps Check Collision](https://github.com/pret/pokeemerald/wiki/Make-Ledge-Jumps-Check-Collision)|⭐| <span title="Overworld">🌎</span>
📄 [Make Mirage Island Check PC Pokémon](https://github.com/pret/pokeemerald/wiki/Make-Mirage-Island-Check-PC-Pok%C3%A9mon)|⭐| <span title="Overworld">🌎</span>
📄 [Make Mirage Island Appear With Pokemon In Party / Flag Being Set](https://github.com/pret/pokeemerald/wiki/Make-Mirage-Island-Appear-with-Pokemon-in-party-or-a-flag-being-set)|⭐| <span title="Overworld">🌎</span>
📙 [Tileset Animation Tutorial](https://www.pokecommunity.com/threads/tile-inserting-animating-tutorial.422362/)|⭐| <span title="Overworld">🌎🎨</span>
📄 [Day Night System](https://github.com/Ashingda/pokeemerald-public/wiki/Day-Night-System/)|⭐⭐| <span title="Overworld">🌎🎨⚔</span>
📄 [Dynamic Warp (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Dynamic-Warp)|⭐⭐|<span title="Overworld">🌎</span>
📄 [Put random birds on the roofs of your towns! (TeamAqua's Asset Repo)](<https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Put-random-birds-on-the-roofs-of-your-towns!>)|⭐⭐|<span title="Overworld">🌎</span>
📄 [Always hook a fish, and they cant get away (TeamAqua's Asset Repo)](<https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Fish-are-always-hooked,-and-cant-get-away>)|⭐⭐|<span title="Overworld">🌎</span>
📄 [Easily Toggle Different Wild Encounter Tables (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Easily-Toggle-Different-Wild-Encounter-Tables)|⭐⭐|<span title="Overworld">🌎</span>
📄 [Wander In Grass and Surfable Water Movement Types (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Create-Wander-in-Grass-and-Surfable-Water-Movement-Types)|⭐⭐|<span title="Overworld">🌎</span>
📄 [Overworld Speedup (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Overworld-Speedup)|⭐⭐|<span title="Overworld">🌎</span>
📙 [Soar in the sky on Latias/Latios using Eon Flute (ORAS)](https://www.pokecommunity.com/threads/eon-flute-soaring.422107/)&nbsp;&nbsp;/&nbsp;&nbsp;[Compare](https://github.com/pret/pokeemerald/compare/master...Artrios:pokeemerald:soar)|⭐⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="GFX">🎨</span>
📄 [Make Long Grass Not Cut Off Objects at the Tile Border](https://github.com/pret/pokeemerald/wiki/Make-Long-Grass-Not-Cut-Off-Objects-at-the-Tile-Border)|⭐|<span title="Overworld">🌎</span><span title="GFX">🎨</span><span title="Code">💻</span>
[⬆️ Back to the top](#list)

### Graphics
Look, feel, or display of the game. Has no bearing aside from visuals.

Title|<span title="⭐: Simply removing and adding particular lines OR pulling in a feature branch.⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.">Difficulty</span>|<span>Tags</span>
--|:-:|:-:
📄 [Forcing Battle Anims for Major fights](https://github.com/pret/pokeemerald/wiki/Forcing-Battle-Animations-for-Major-Battles)|⭐|<span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Trainer Class-Based Poké Balls](https://github.com/pret/pokeemerald/wiki/Trainer-Class-Based-Pok%C3%A9-Balls)|⭐|<span title="GFX">🎨</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Enable the Opponent Trainers to throw Pokeball instead of dropping it directly to the battlefield.](https://www.pokecommunity.com/showpost.php?p=10546712&postcount=410)|⭐|<span title="GFX">🎨</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Adding a New Trainer Class](https://github.com/pret/pokeemerald/wiki/Adding-a-New-Trainer-Class)|⭐|<span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Trainer Backsprite Editing](https://github.com/pret/pokeemerald/wiki/Trainer-Backsprite-Editing)|⭐⭐|<span title="GFX">🎨</span><span title="Battle">⚔</span>
📙 [Editing Battle Backgrounds](https://www.pokecommunity.com/showthread.php?t=419571)|⭐⭐|<span title="GFX">🎨</span><span title="Battle">⚔</span>
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate version)](https://www.pokecommunity.com/threads/fully-editing-an-existing-battle-background.455366)|⭐⭐|<span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Adding a New Trainer Image](https://github.com/pret/pokeemerald/wiki/Adding-a-New-Trainer-Front-Picture)|⭐⭐|<span title="GFX">🎨</span><span title="Battle">⚔</span>
📄 [Custom Battle Transition Mugshots](https://github.com/pret/pokeemerald/wiki/Custom-Battle-Mugshots)|⭐⭐|<span title="GFX">🎨</span><span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [New Battle Transitions](https://www.pokecommunity.com/showpost.php?p=10085164&postcount=1)|⭐⭐|<span title="GFX">🎨</span><span title="Battle">⚔</span>
📙 [De-linking Palette Sharing Between Player Back & Front Sprites](https://www.pokecommunity.com/showpost.php?p=9961636&postcount=2)|⭐|<span title="GFX">🎨</span><span title="Code">💻</span>
📙 [Make the Edit of the "Copyright Text" and "THE END" screen in ending credits directly done by tilemap tools](https://www.pokecommunity.com/showpost.php?p=10553303&postcount=415)|⭐|<span title="GFX">🎨</span>
📙 [Changing Birch's Intro Pokémon](https://www.pokecommunity.com/showpost.php?p=9967857&postcount=6)|⭐|<span title="GFX">🎨</span>
📙 [Change the title screen music](https://www.pokecommunity.com/showpost.php?p=10173627)|⭐|<span title="GFX">🎨</span>
📙 [Remove the "Green Flash" screen of the opening's background when the pokemon logo appears](https://www.pokecommunity.com/showpost.php?p=10529424)|⭐|<span title="GFX">🎨</span>
📙 [Skipping the Rayquaza Intro](https://www.pokecommunity.com/showpost.php?p=10170833&postcount=92)|⭐|<span title="GFX">🎨</span>
📄 [Option to Skip Copyright and Intro](https://github.com/pret/pokeemerald/wiki/Option-to-Skip-Copyright-and-Intro)|⭐|<span title="GFX">🎨</span><span title="Script">📝</span>  
📄 [Button Press to Skip Copyright Screen](https://github.com/pret/pokeemerald/wiki/Button-Press-to-Skip-Copyright-Screen)|⭐|<span title="GFX">🎨</span>  
📙 [Using Affine Animations](https://www.pokecommunity.com/showthread.php?t=419851)|⭐⭐⭐|<span title="GFX">🎨</span>
📙 [ Print the Icons of the Player's Party Pokemon on the Back Side of the Trainer Card](https://www.pokecommunity.com/showpost.php?p=10566704&postcount=416)|⭐|<span title="GFX">🎨</span>
📄 [Lanette's PC from the Start of the Game](https://github.com/pret/pokeemerald/wiki/Change-Someone's-PC-to-Lanette's-PC-from-the-Start-of-the-Game)|⭐|<span title="GFX">🎨</span>
📄 [Make the Person in the Intro Match the Save File](https://github.com/pret/pokeemerald/wiki/Make-the-Person-in-the-Intro-Match-the-the-Save-File)|⭐|<span title="GFX">🎨</span>
📄 [Get Rid of Battery Run Dry Error Message](https://github.com/pret/pokeemerald/wiki/Get-Rid-of-Battery-Run-Dry-Error-Message)|⭐|<span title="GFX">🎨</span>
📄 [Fixing the aspect ratio of the Pokémon logo on the title screen](https://github.com/pret/pokeemerald/wiki/Fixing-the-aspect-ratio-of-the-Pok%C3%A9mon-logo-on-the-title-screen)|⭐|<span title="GFX">🎨</span>
📄[Adding the Map Preview Screens from FRLG](https://github.com/Bivurnum/decomps-resources/wiki/FRLG-Map-Previews)|⭐⭐|<span title="GFX">🎨</span><span title="Code">💻</span><span title="Overworld">🌎</span>
📄[Expanding the Total Metatile Count to 4096](https://github.com/pret/pokeemerald/wiki/Expanding-The-Metatile-Count)|⭐⭐|<span title="GFX">🎨</span><span title="Code">💻</span><span title="Overworld">🌎</span>
📄[Removing the Animation Affines](https://github.com/pret/pokeemerald/wiki/Removing-the-Animation-Affines)|⭐⭐|<span title="GFX">🎨</span><span title="Code">💻</span>
📄[Title Screen Easy Fade Colors](https://github.com/Bivurnum/decomps-resources/wiki/Title-Screen-Easy-Fade-Colors)|⭐|<span title="GFX">🎨</span><span title="Code">💻</span>
📄[80x80 Sprites](https://github.com/pret/pokeemerald/wiki/80x80-Sprites)|⭐|<span title="GFX">🎨</span><span title="Code">💻</span>
📄 [Adding FRLG Style Doors (16x16) (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Adding-FRLG-Style-Doors)|⭐⭐|<span title="GFX">🎨</span>
📄 [Micro Tileset Insertion Summary (TeamAqua's Asset Repo)](<https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Micro-Tileset-Insertion-Summary>)|⭐⭐|<span title="GFX">🎨</span>
📄 [Porytiles Automation with Aseprite and Shell Script (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Porytiles-automation-with-Aseprite-CLI-and-Shell-script)|⭐⭐|<span title="GFX">🎨</span>
📄 [Adding "POKé" as a Stylized Text Option (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Adding-%22POK%C3%A9%22-as-a-Stylized-Text-Option)|⭐⭐|<span title="GFX">🎨</span><span title="Code">💻</span>
📄 [Surfing Pokemon Overworld Sprites by Slawter666](https://www.pokecommunity.com/threads/unique-surfing-overworlds.415063/)&nbsp;&nbsp;/&nbsp;&nbsp;[Branch](https://github.com/Slawter666/pokeemerald/tree/surfable)|⭐⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="GFX">🎨</span>
📄 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(surskitty's emerald-expansion version)](https://github.com/rh-hideout/pokeemerald-expansion/compare/master...surskitty:pokeemerald:surfable)|⭐⭐|<span title="Script">📝</span><span title="Overworld">🌎</span><span title="GFX">🎨</span>
📄 [Egg Type Palettes by Lunos](https://github.com/pret/pokeemerald/wiki/Egg-Type-Palettes-by-Lunos)|⭐⭐⭐|<span title="GFX">🎨</span><span title="Code">💻</span>
[⬆️ Back to the top](#list)

### Battling
Anything involving battles, such as stats, attacks, encounters, etc.

Title|<span title="⭐: Simply removing and adding particular lines OR pulling in a feature branch.⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.">Difficulty</span>|<span>Tags</span>
--|:-:|:-:
📄 [Change Time-Based Evolution Times](https://github.com/pret/pokeemerald/wiki/Change-Time-Based-Evolution-Times)|⭐|<span title="Battle">⚔</span><span title="Code">💻</span>
📄 [Remove badge boosts](https://github.com/pret/pokeemerald/wiki/Remove-badge-boosts)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Set a Trainer's Pokémon's abilities](https://www.pokecommunity.com/showpost.php?p=10127338)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Make eggs hatch at level 1 instead of 5](https://www.pokecommunity.com/showpost.php?p=10154622)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Always inherit nature when holding an Everstone](https://www.pokecommunity.com/showpost.php?p=10160374)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Destiny Knot IV Inheritance Implementation](https://www.pokecommunity.com/showpost.php?p=10161151)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Power item and Destiny Knot breeding](https://www.pokecommunity.com/showpost.php?p=10488226)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Inherit Nature when Holding an Everstone](https://www.pokecommunity.com/showpost.php?p=10159052&postcount=68)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Gen 6-style Exp. Share](https://www.pokecommunity.com/showpost.php?p=10060538&postcount=26)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Gen 6-style Exp. Share - Alternative Option](https://github.com/pret/pokeemerald/wiki/Gen-6-style-Exp.-Share---Alternative-Option)|⭐|<span title="Items">🎒⚔</span>
📄 [Obtain EXP. Points per catch](https://github.com/pret/pokeemerald/wiki/Implementing-Catch-EXP)|⭐⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Gen. 8 Synchronize](https://www.pokecommunity.com/showpost.php?p=10097171)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Forced Battle Style](https://www.pokecommunity.com/showpost.php?p=9997226&postcount=17)|⭐|<span title="Battle">⚔</span>
📙 [Managing Trainer Rematches](https://www.pokecommunity.com/showpost.php?p=10210036&postcount=151)|⭐|<span title="Battle">⚔</span>
📙 [Switch If Specific Pokémon Has Specific Super Effective Revealed Move](https://www.pokecommunity.com/showpost.php?p=10260166&postcount=199)|⭐|<span title="Battle">⚔</span>
📙 [Prevent Roamers From Fleeing (Emerald / Firered)](https://www.pokecommunity.com/showthread.php?p=10533514#post10533514)|⭐|<span title="Battle">⚔</span>
📄 [RoamersPlus - Add Multiple Roamers](https://github.com/pret/pokeemerald/wiki/RoamersPlus-%E2%80%90-multiple-Roamers-at-once/)|⭐⭐|<span title="Battle">⚔</span>
📄 [Roamers Show A Message When You're On Same Map](https://github.com/pret/pokeemerald/wiki/Roamers-On-Map-Show-A-Message)|⭐|<span title="Battle">⚔</span>
📙 [Set Trainer's Levels Dynamically](https://www.pokecommunity.com/showpost.php?p=10099773)|⭐|<span title="Battle">⚔</span>
📙 [Set Wild Pokémon's Levels Dynamically](https://www.pokecommunity.com/showpost.php?p=10100138)|⭐|<span title="Battle">⚔</span>
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10101967)|⭐|<span title="Battle">⚔</span>
📙 [Improving Switching AI](https://www.pokecommunity.com/showpost.php?p=10263816)|⭐|<span title="Battle">⚔</span>
📙 [Register pokémon you battle at the Battle Frontier in the Pokédex](https://www.pokecommunity.com/showpost.php?p=10271410)|⭐|<span title="Battle">⚔</span>
📙 [Create Pokémon with Three Perfect IVs](https://www.pokecommunity.com/showpost.php?p=10410959)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span><span title="RHH">🧬</span>
📙 [Inherit moves from both parents](https://www.pokecommunity.com/showpost.php?p=10416415)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Competitive IVs for eggs](https://www.pokecommunity.com/showpost.php?p=10449489)|⭐|<span title="Battle">⚔</span>
📙 [REMOVING LEVEL FROM COMBAT STATISTICS EMERALD](https://www.pokecommunity.com/showpost.php?p=10521173)|⭐|<span title="Battle">⚔</span>
📄 [Create Shiny Pokemon with a Flag](https://github.com/pret/pokeemerald/wiki/Shiny-Creation-With-a-Flag)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Adding EVs to Trainers](https://www.pokecommunity.com/showpost.php?p=10135792&postcount=57)|⭐⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Improved Editing Trainer Parties](https://www.pokecommunity.com/showpost.php?p=10260418&postcount=200)|⭐⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Improving Switching AI #2](https://www.pokecommunity.com/showpost.php?p=10264391)|⭐⭐|<span title="Battle">⚔</span>
📄 [Fix AI's Switch In Battle](https://github.com/pret/pokeemerald/wiki/Fix-AI's-Switch-In-Battle)|⭐|<span title="Bugfix">🐛</span><span title="Battle">⚔</span>
📄 [How to Create a New Regular Trainer Battle](https://github.com/pret/pokeemerald/wiki/How-to-create-a-new-regular-trainer-battle)|⭐⭐|<span title="Battle">⚔</span>
📄 [Repurposing the Link Battle placeholders](https://github.com/pret/pokeemerald/wiki/Repurposing-the-Link-Battle-placeholders)|⭐⭐|<span title="Battle">⚔</span>
📄 [How to add a new Pokémon species](https://github.com/pret/pokeemerald/wiki/How-to-add-a-new-Pok%C3%A9mon-species)|⭐⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Smogon Stats](https://www.pokecommunity.com/showpost.php?p=10511734)|⭐|<span title="Battle">⚔</span>
📄 [Raise Catch Odds by Pressing B As Ball Shakes](https://github.com/pret/pokeemerald/wiki/Raise-Odds-of-Catching-a-Pokemon-by-Pressing-B-When-the-Ball-Shakes)|⭐⭐|<span title="Battle">⚔</span><span title="Script">📝</span>
📄 [Shifting to Pokémon Already in Battle Exits the Shift Menu](https://github.com/pret/pokeemerald/wiki/Shifting-to-Pok%C3%A9mon-Already-in-Battle-Exits-the-Shift-Menu)|⭐|<span title="Battle">⚔</span>
📄 [Get Rid of Pokemon Disobeying You](https://github.com/pret/pokeemerald/wiki/Get-Rid-of-Pokemon-Disobeying-You)|⭐|<span title="Battle">⚔</span>
📄 [Make Pokemon that Require a Fateful Encounter to be Legal to Always Be Set to Legal](https://github.com/pret/pokeemerald/wiki/Make-Pokemon-that-Require-a-Fateful-Encounter-to-be-Legal-to-Always-Be-Set-to-Legal)|⭐|<span title="Battle">⚔</span>
📙 [Adding Hyper Training Stats](https://www.pokecommunity.com/showpost.php?p=10597632&postcount=446)|⭐|<span title="Code">💻</span><span title="RHH">🧬</span>
📙 [Catch a Trainer's Pokémon](https://www.pokecommunity.com/showpost.php?p=10492545&postcount=2)|⭐|<span title="Battle">⚔</span>
📄 [Adding Time Based Encounters](https://github.com/pret/pokeemerald/wiki/Adding-Time-Based-Encounters)|⭐|<span title="Battle">⚔</span><span title="Scripting">📝</span>
📄 [Amulet Coin Effects If Anyone In Party is Holding It](https://github.com/pret/pokeemerald/wiki/Amulet-Coin-Effects-If-Anyone-In-Party-is-Holding-It)|⭐|<span title="Battle">⚔</span>
📙 [Enable the usage of the SPECIES_UNOWN_(LETTER) constants for party creation](https://www.pokecommunity.com/showpost.php?p=10654717&postcount=478)|⭐|<span title="Battle">⚔</span>
📙 [Adding a New Move](https://www.pokecommunity.com/showthread.php?t=445273)|⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📙 [Soft EXP Level Caps](https://www.pokecommunity.com/showthread.php?t=435445)|⭐⭐|<span title="Battle">⚔</span><span title="RHH">🧬</span>
📄 [Adding Custom Status Conditions](https://docs.google.com/document/d/1P-ZYki7g_0QYFszK5aQfetR3brFhoQEho2isDpo1zdE/edit?usp=sharing)|⭐|<span title="Battle">⚔</span>
📙 [Wild Pokémon Drop Held Item on Fainting](https://www.pokecommunity.com/threads/simple-modifications-directory.416647/post-10833382)|⭐|<span title="Battle">⚔</span><span title="Items">🎒</span>
📄 [Add Choice Specs Scarf hold item effects](https://github.com/pret/pokeemerald/wiki/Add-Choice-Specs-Scarf-hold-item-effects)|⭐|<span title="Battle">⚔</span><span title="Items">🎒</span>
📄 [Item Limits In Battle](https://github.com/pret/pokeemerald/wiki/Item-Limits-In-Battle/)|⭐|<span title="Battle">⚔🎒</span>
📙 [Held Item Animation in HGSS Style](https://www.pokecommunity.com/threads/simple-modifications-directory.416647/post-10569137)|⭐|<span title="Battle">⚔</span><span title="Items">🎒🎨</span><span title="RHH">🧬</span>
📄 [Add Super Effective to Specific Moves](https://github.com/Ashingda/pokeemerald-public/wiki/Add-Super-Effective-to-Specific-Moves)|⭐|<span title="Battle">⚔</span>
📄 [Change Starter Pokémon](https://github.com/pret/pokeemerald/wiki/Change-Starter-Pok%C3%A9mon)|⭐|<span title="Battle">⚔</span>
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Avara's PokeCommunity version](https://www.pokecommunity.com/showpost.php?p=9962255&postcount=3)|⭐|<span title="Battle">⚔</span>
📙 [Make Every Pokemon A Starter](https://www.pokecommunity.com/threads/making-every-pokemon-a-starter.433814/)|⭐⭐⭐|<span title="Battle">⚔</span>
📙 [Adding A Status Effect (TeamAqua's Asset Repo)](https://docs.google.com/document/d/1P-ZYki7g_0QYFszK5aQfetR3brFhoQEho2isDpo1zdE/edit#heading=h.q559j3b0ywtd)|⭐⭐|<span title="Battle">⚔</span>
📄 [Make Pokémon animate after a KO (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Make-Pok%C3%A9mon-animate-after-a-KO)|⭐⭐|<span title="Battle">⚔</span>
📄 [Buffing & Adding Abilities (TeamAqua's Asset Repo)](<https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Buffing-&-Adding-abilities>)|⭐⭐|<span title="Battle">⚔</span>
📄 [Battle Arcade from Platinum backport](https://github.com/PokemonSanFran/pokeemerald/wiki/Battle-Arcade)|⭐⭐|<span title="Battle">⚔</span>
📄 [Restricted Sparring from Sword/Shield backport](https://github.com/PokemonSanFran/pokeemerald/wiki/Restricted-Sparring)|⭐⭐|<span title="Battle">⚔</span>
📄 [Improve Partner Battle Code](https://github.com/pret/pokeemerald/wiki/Improve-Partner-Battle-Code/)|⭐|<span title="Battle">🐛⚔🎒</span>
📄 [Add New Partner Battle (like Steven in Mossdeep)](https://github.com/pret/pokeemerald/wiki/Add-New-Partner-Battle)|⭐⭐⭐|<span title="Battle">⚔</span>

[⬆️ Back to the top](#list)

### Music
Anything involving music. Song insertion, audio engine modifications, etc.

Title|<span title="⭐: Simply removing and adding particular lines OR pulling in a feature branch.⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.">Difficulty</span>|<span>Tags</span>
--|:-:|:-:
📄 [Music Guide (m4a engine & Porydaw)](https://github.com/pret/pokeemerald/wiki/Music-Guide-(m4a-engine-&-porydaw))|⭐⭐|<span title="Music">🎹</span>
📙 [Adding, Editing, and Replacing Songs, Voices, and Voicegroups](https://www.pokecommunity.com/showthread.php?t=444317)|⭐⭐|<span title="Music">🎹</span>
📄 [Implementing ipatix's High Quality Audio Mixer](https://github.com/pret/pokeemerald/wiki/Implementing-ipatix's-High-Quality-Audio-Mixer)|⭐⭐|<span title="Music">🎹</span><span title="Code">💻</span>
📙 [Make Cycling Music not get itself faded when stepping into another map](https://www.pokecommunity.com/threads/simple-modifications-directory.416647/post-10627205)|⭐|<span title="Music">🎒🎹</span><span title="Overworld">🌎</span>
📙 [Custom Battle Music Via Scripting (Emerald / Firered)](https://www.pokecommunity.com/showpost.php?p=10341282)|⭐|<span title="Script">📝</span><span title="GFX">🎹</span><span title="Music">⚔</span>
📄 [Battle music changes depending on the map the player is in](https://github.com/pret/pokeemerald/wiki/Map-Based-Trainer-Battle-Music)|⭐|<span title="GFX">🎹</span><span title="Music">⚔</span>
📄 [Changing the Battle Music Depending on the Opponent](https://github.com/pret/pokeemerald/wiki/Changing-the-Battle-Music-Depending-on-the-Opponent)|⭐|<span title="Music">🎹</span>
📄 [Battle BGM changes upon last switch in (TeamAqua's Asset Repo)](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Battle-BGM-changes-upon-last-switch-in)|⭐⭐|<span title="Music">🎹</span>
[⬆️ Back to the top](#list)

### Code
GBA hardware or background functionality, such as RNG seeds or palette loading.

Title|<span title="⭐: Simply removing and adding particular lines OR pulling in a feature branch.⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.">Difficulty</span>|<span>Tags</span>
--|:-:|:-:
📙 [Delete save file](https://www.pokecommunity.com/showpost.php?p=10264952)|⭐|<span title="Code">💻</span>
📙 [Remove Pokemon Data Encryption](https://www.pokecommunity.com/showpost.php?p=10114674)|⭐|<span title="Code">💻</span>
📙 [Saveblock Cleansing](https://www.pokecommunity.com/showpost.php?p=10168472)|⭐|<span title="Code">💻</span>
📙 [Faster Soft Resets](https://www.pokecommunity.com/showpost.php?p=10414167)|⭐|<span title="Code">💻</span>
📄 [How to Support Savefile Backwards Compatibility](https://github.com/pret/pokeemerald/wiki/How-to-Support-Savefile-Backwards-Compatibility)|⭐⭐|<span title="Code">💻</span>
📄 [Version Identification](https://github.com/pret/pokeemerald/wiki/Adding-Support-for-Connectivity-with-Other-Hacks-Whilst-Maintaining-Connectivity-with-Vanilla)|⭐|<span title="Code">💻</span>
📄 [Enable trade with FRLG without beating the game](https://github.com/pret/pokeemerald/wiki/Enable-trade-with-FRLG-without-beating-the-game)|⭐|<span title="Code">💻</span>
📄 [Extra save space with three lines of code](https://github.com/pret/pokeemerald/wiki/Extra-save-space-with-three-lines-of-code)|⭐|<span title="Code">💻</span><span title="RHH">🧬</span>
📄 [Uniquely Shuffle Arrays](https://github.com/pret/pokeemerald/wiki/Uniquely-Shuffle-Array)|⭐⭐|<span title="Code">💻</span>
📄 [Add Sleep Mode](https://github.com/pret/pokeemerald/wiki/Add-Sleep-Mode)|⭐|<span title="Code">💻</span> <span title="UI">📋</span>
📄 [Debugging using printf](https://github.com/pret/pokeemerald/wiki/Debugging-using-printf)|⭐|<span title="Code">💻</span><span title="RHH">🧬</span>
📄 [Debugging using gdb (Windows, WSL2, Visual Studio Code, mGBA)](https://github.com/pret/pokeemerald/wiki/Debugging-using-gdb-(Windows,-WSL2,-Visual-Studio-Code-mGBA))|⭐⭐⭐|<span title="Code">💻</span>
📄 [Remove the backup save file](https://github.com/pret/pokeemerald/wiki/Remove-the-backup-save-file)|⭐|<span title="Code">💻</span>
📄 [Saveblock Size: check the space used in save file](https://github.com/pret/pokeemerald/wiki/Saveblock-Size)|⭐|<span title="Code">💻</span>
[⬆️ Back to the top](#list)


### More
Tutorials hosted elsewhere
<!-- 📄 []()|✅|✅ -->

Repo (in alphabetical order)|<span>Tutorials</span>|<span>Branches</span>|<span>Notes</span>
--|:-:|:-:|:-:
📄 [AsparagusEduardo](https://github.com/AsparagusEduardo/pokeemerald)|✅| - |
📄 [Bivurnum branches](https://github.com/Bivurnum/pokeemerald) / [wiki](https://github.com/Bivurnum/decomps-resources/wiki)|✅|✅|
📄 [Bivurnum wiki](https://github.com/Bivurnum/decomps-resources/wiki)|✅|✅|
📄 [ghoulslash](https://github.com/ghoulslash/pokeemerald/wiki)|✅|✅|
📄 [Lunos (LOuroboros)](https://github.com/LOuroboros/pokeemerald)| - |✅| mostly covers `expansion`
📄 [Merpp](https://github.com/aarant/pokeemerald)| - |✅| Pokemon followers; lighting
📄 [PokeSanFran](https://github.com/PokemonSanFran/pokeemerald/wiki)|✅|✅|
📄 [RH-Hideout `emerald-expansion`](https://github.com/rh-hideout/pokeemerald-expansion/wiki)|✅| - | mostly covers `expansion`
📄 [surskitty](https://github.com/surskitty/pokeemerald)|✅|✅|
📄 [Team Aqua's Hideout Repo](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/) / [wiki](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki)|✅|✅| numerous assets such as sprites, sounds and tilesets 
📄 [TheXaman](https://github.com/TheXaman/pokeemerald/)| - |✅| tx_debug_system; tx_randomizer_and_challenges
[⬆️ Back to the top](#list)

Decomp Hacks
> This is not an exhaustive list, but just a selection of projects  
> Inspect the code to see how others have written code and implemented changes


* [CrystalDust](https://github.com/Sierraffinity/CrystalDust) by Sierraaffinity | Crystal remake; last updated Dec 2022
* [Heart'n'Soul](https://github.com/PokemonHnS-Development/pokemonHnS) by HnS-Development | demake of Gev IV HeartGold & SoulSilver
* [Modern Emerald](https://github.com/resetes12/pokeemerald) by resetes12 | modern features; evolutions added; randomizer; nuzlocke
* [PokeClassic](https://github.com/danenders/pokeclassic) by danenders | Yellow remake; last updated Aug 2023
* [PokeGlazed](https://github.com/TrainerX493/pokeglazed) by TrainerX493 | beginnings of a Glazed port; last updated April 2025
* [R.O.W.E.](https://github.com/BelialClover/PokemonROWE) by BelialClover | open-world Emerald; last updated Jan 2022

[⬆️ Back to the top](#list)
