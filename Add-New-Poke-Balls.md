
This code adds the balls from Sinnoh, Unova and Alola:  
    **ITEM_HEAL_BALL**, **ITEM_DUSK_BALL**, **ITEM_QUICK_BALL**, **ITEM_PARK_BALL**, **ITEM_CHERISH_BALL**, **ITEM_DREAM_BALL**, **ITEM_BEAST_BALL** and **ITEM_STRANGE_BALL**

And from Johto:  
    **ITEM_LEVEL_BALL**, **ITEM_LURE_BALL**, **ITEM_MOON_BALL**, **ITEM_FRIEND_BALL**, **ITEM_LOVE_BALL**, **ITEM_FAST_BALL**, **ITEM_HEAVY_BALL**, **ITEM_SPORT_BALL** and **ITEM_GS_BALL**

<img width="240" height="160" alt="newballs" src="https://github.com/user-attachments/assets/c1a0ec61-1db5-4a56-bb3d-d3f6ea7ccc35" />
<img width="240" height="160" alt="heal" src="https://github.com/user-attachments/assets/f64020da-ad10-4f16-bad9-605284704d6e" />

The balls will show up in your bag, throwing at a pokemon in battle and in the summary screen.

__________

**IMPORTANT NOTE:**  
adding balls will break save compatibility as the Pokemon substruct3 needs to be edited to allow more than 16 balls to show in the summary screen.

__________

Credits:

All of this code comes from `emerald-expansion`, `HnS / heart n soul`, `pokeemerald-worped`, `crystal dust`, and `emerald++`

__________

Ball effects:

**Heal Ball** - heals the pokemon on being added to party or sent to box; x1 ball multiplier at all times.  

**Dusk Ball** - between 8pm and 3am or in a map classed as a cave/underground, ball has x3.5 multiplier; otherwise x1 ball multiplier.  

**Quick Ball** - on 1st turn only has x4 ball multiplier; otherwise x1 ball multiplier.  

**Park Ball** - will only catch a pokemon when the Map Type = MAP_TYPE_UNKNOWN, otherwise will NOT catch; x1 ball multiplier at all times. (intended to be used in a "Pal Park"-type area or another Safari Zone and not be available anywhere else).  

**Cherish Ball** - will NOT catch any pokemon no matter what, ever. (intended to be used as a ball for gift pokemon in a "mystery gift"-type pokemon and not be available anywhere else. change `ballMultiplier = 0;` to any number greater than 0 to make it able to catch pokemon).  

**Dream Ball** - if the wild pokemon is asleep, ball has x5 ball catch multiplier; otherwise x1 ball multiplier.  

**Beast Ball** - if the ultra beasts are added to your decomp, then ball has x5 ball multiplier with a x0.1 multiplier for non-Ultra Beast pokemon. if the ultra beasts are NOT in your decomp, the ball will only have a x1 multiplier.  

**Level Ball** - multiplier based on how much your pokemon is higher than wild pokemon:  
1×: Your Pokémon's level is equal to or lower than the wild Pokémon's level  
2×: Your Pokémon's level is higher than the wild Pokémon's, but less than double  
4×: Your Pokémon's level is at least double, but less than four times the wild Pokémon's level  
8×: Your Pokémon's level is four times (or more) greater than the wild Pokémon's level    

**Lure Ball** - default: x3 multiplier for fishing encounters. Gen 7 effect: x5 multiplier for fishing; both else x1 multiplier (LURE_BALL_MODIFIER must be defined in "include/config.h")  

**Moon Ball** - default/Gen VI+ effect: x4 multiplier only for Nidorina / Nidorino / Clefairy / Jigglypuff / Skitty / Munna (if defined). Gen 4 effects: x4 multiplier for all evolution family of moon stone evolvers (MOON_BALL_MODIFIER must be defined in "include/config.h")  

**Friend Ball** - sets the friendship value of caught pokemon to 200  

**Love Ball** - default: if pokemon is same species and opposite genders, ball multiplier is x8. alternate effect: pokemon doesn't have to be same species, only opposite genders (LOVE_BALL_MODIFIER must be defined in "include/config.h")  

**Fast Ball** - if wild pokemon has a speed base stat of >100, x4 multiplier; else x1 multiplier  

**Heavy Ball** - default: if (weight < 1024), ballAddition = -20; else if (weight < 2048), ballAddition = 0; if (weight < 3072), ballAddition = 20; if (weight < 4096), ballAddition = 30; else ballAddition = 40;  
Gen 4 effects: if (weight < 2048), ballAddition = -20; if (weight < 3072), ballAddition = 20; if (weight < 4096), ballAddition = 30; else ballAddition = 40; (HEAVY_BALL_MODIFIER must be defined in "include/config.h"

**Sport Ball** - default: x1.5 ball multiplier, will only catch a pokemon when the Map Type = MAP_TYPE_UNKNOWN, otherwise will NOT catch (intended to be used in a "Bug Contest"-type area and not be available anywhere else). Gen 8 effect: multiplier is set at x1 and will catch pokemon anywhere. (SPORT_BALL_MODIFIER must be defined in "include/config.h")  

**Strange Ball** - has 1x multiplier at all times, intended to be used as a placeholder for adding different ball catch effects  

**GS Ball** - will only work on Celebi, trying to use on any other pokemon will fail and show a message saying "The GS Ball won't work on that pokemon."

__________

How to change ball multipliers:

change `ballMultiplier` to any 2 or 3 digit number (up to a maximum 255)
eg: `ballMultiplier = 75;` will give a 7.5x ball catch multiplier  
__________

How To Use:

pull from this branch, or add manually using the guide below.

```
git remote add tenaya15 https://github.com/tenaya15/tenaya15emerald.git
git pull tenaya15 add_new_balls
```

__________

first download this zip file 
[add_new_balls.zip](https://github.com/user-attachments/files/34755188/add_new_balls.zip)


Extract the `graphics` folder to your decomp/hack root folder

__________

### data/battle_scripts_2.s

near the top of filein function `gBattlescriptsForBallThrow::`  
add after `.4byte BattleScript_BallThrow        @ ITEM_PREMIER_BALL`
```
	.4byte BattleScript_BallThrow        @ ITEM_HEAL_BALL
	.4byte BattleScript_BallThrow        @ ITEM_DUSK_BALL
	.4byte BattleScript_BallThrow        @ ITEM_QUICK_BALL
	.4byte BattleScript_BallThrow        @ ITEM_PARK_BALL
	.4byte BattleScript_BallThrow        @ ITEM_CHERISH_BALL
	.4byte BattleScript_BallThrow        @ ITEM_DREAM_BALL
	.4byte BattleScript_BallThrow        @ ITEM_BEAST_BALL
	.4byte BattleScript_BallThrow        @ ITEM_LEVEL_BALL
	.4byte BattleScript_BallThrow        @ ITEM_LURE_BALL
	.4byte BattleScript_BallThrow        @ ITEM_MOON_BALL
	.4byte BattleScript_BallThrow        @ ITEM_FRIEND_BALL
	.4byte BattleScript_BallThrow        @ ITEM_LOVE_BALL
	.4byte BattleScript_BallThrow        @ ITEM_FAST_BALL
	.4byte BattleScript_BallThrow        @ ITEM_HEAVY_BALL
	.4byte BattleScript_BallThrow        @ ITEM_SPORT_BALL
	.4byte BattleScript_BallThrow        @ ITEM_STRANGE_BALL
	.4byte BattleScript_BallThrow        @ ITEM_GS_BALL

```
__________

### include/constants/items.h

there are two versions of changes for this file depending if you have an up-to-date pret decomp or not. Only use one of the options for this file.

Option 1: IF YOU HAVE LATEST VERSION THAT USES `enum`

add to the `enum` section at the top of the file after `ITEM_PREMIER_BALL`:
```
    ITEM_HEAL_BALL,
    ITEM_DUSK_BALL,
    ITEM_QUICK_BALL,
    ITEM_PARK_BALL,
    ITEM_CHERISH_BALL,
    ITEM_DREAM_BALL,
    ITEM_BEAST_BALL,
    ITEM_LEVEL_BALL,
    ITEM_LURE_BALL,
    ITEM_MOON_BALL,
    ITEM_FRIEND_BALL,
    ITEM_LOVE_BALL,
    ITEM_FAST_BALL,
    ITEM_HEAVY_BALL,
    ITEM_SPORT_BALL,
    ITEM_STRANGE_BALL,
    ITEM_GS_BALL,
```
__

then change `#define LAST_BALL  ITEM_PREMIER_BALL` near the end of the file to:
```
#define LAST_BALL  ITEM_GS_BALL
```

__

Option 2: IF YOUR VERSION STILL USES `#define` FOR ITEMS

we are replacing 17 unused items so this will require moving some items down

> NOTE: If you have already added new items to your hack, you will need to manually adjust the below numbers to take into consideration these new items

delete 17 unused item defines
```
#define ITEM_034 52
#define ITEM_035 53
#define ITEM_036 54
#define ITEM_037 55
#define ITEM_038 56
#define ITEM_039 57
#define ITEM_03A 58
#define ITEM_03B 59
#define ITEM_03C 60
#define ITEM_03D 61
#define ITEM_03E 62

#define ITEM_048 72

#define ITEM_052 82

#define ITEM_057 87
#define ITEM_058 88
#define ITEM_059 89
#define ITEM_05A 90
```

add the following after `#define ITEM_PREMIER_BALL 12`
```
#define ITEM_HEAL_BALL 13
#define ITEM_DUSK_BALL 14
#define ITEM_QUICK_BALL 15
#define ITEM_PARK_BALL 16
#define ITEM_CHERISH_BALL 17
#define ITEM_DREAM_BALL 18
#define ITEM_BEAST_BALL 19
#define ITEM_LEVEL_BALL 20
#define ITEM_LURE_BALL 21
#define ITEM_MOON_BALL 22
#define ITEM_FRIEND_BALL 23
#define ITEM_LOVE_BALL 24
#define ITEM_FAST_BALL 25
#define ITEM_HEAVY_BALL 26
#define ITEM_SPORT_BALL 27
#define ITEM_STRANGE_BALL 28
#define ITEM_GS_BALL 29
```

change line `#define LAST_BALL  ITEM_PREMIER_BALL`  
to
```
#define LAST_BALL  ITEM_GS_BALL
```

then renumber all items down to the removed unused items
```
// Pokémon Items
#define ITEM_POTION 30
#define ITEM_ANTIDOTE 31
#define ITEM_BURN_HEAL 32
#define ITEM_ICE_HEAL 33
#define ITEM_AWAKENING 34
#define ITEM_PARALYZE_HEAL 35
#define ITEM_FULL_RESTORE 36
#define ITEM_MAX_POTION 37
#define ITEM_HYPER_POTION 38
#define ITEM_SUPER_POTION 39
#define ITEM_FULL_HEAL 40
#define ITEM_REVIVE 41
#define ITEM_MAX_REVIVE 42
#define ITEM_FRESH_WATER 43
#define ITEM_SODA_POP 44
#define ITEM_LEMONADE 45
#define ITEM_MOOMOO_MILK 46
#define ITEM_ENERGY_POWDER 47
#define ITEM_ENERGY_ROOT 48
#define ITEM_HEAL_POWDER 49
#define ITEM_REVIVAL_HERB 50
#define ITEM_ETHER 51
#define ITEM_MAX_ETHER 52
#define ITEM_ELIXIR 53
#define ITEM_MAX_ELIXIR 54
#define ITEM_LAVA_COOKIE 55
#define ITEM_BLUE_FLUTE 56
#define ITEM_YELLOW_FLUTE 57
#define ITEM_RED_FLUTE 58
#define ITEM_BLACK_FLUTE 59
#define ITEM_WHITE_FLUTE 60
#define ITEM_BERRY_JUICE 61
#define ITEM_SACRED_ASH 62
#define ITEM_SHOAL_SALT 63
#define ITEM_SHOAL_SHELL 64
#define ITEM_RED_SHARD 65
#define ITEM_BLUE_SHARD 66
#define ITEM_YELLOW_SHARD 67
#define ITEM_GREEN_SHARD 68
#define ITEM_HP_UP 69
#define ITEM_PROTEIN 70
#define ITEM_IRON 71
#define ITEM_CARBOS 72
#define ITEM_CALCIUM 73
#define ITEM_RARE_CANDY 74
#define ITEM_PP_UP 75
#define ITEM_ZINC 76
#define ITEM_PP_MAX 77
#define ITEM_GUARD_SPEC 78
#define ITEM_DIRE_HIT 79
#define ITEM_X_ATTACK 80
#define ITEM_X_DEFEND 81
#define ITEM_X_SPEED 82
#define ITEM_X_ACCURACY 83
#define ITEM_X_SPECIAL 84
#define ITEM_POKE_DOLL 85
#define ITEM_FLUFFY_TAIL 86
#define ITEM_SUPER_REPEL 87
#define ITEM_MAX_REPEL 88
#define ITEM_ESCAPE_ROPE 89
#define ITEM_REPEL 90
```
__________

### include/config.h

add to end of file, before `#endif // GUARD_CONFIG_H`
```

// Alternate Ball Catch Effects

// Moon Ball catch effects
// uncomment to change multiplier to x4 for all family of moon stone evolvers; else default, boosted multiplier only for Nidorina / Nidorino / Clefairy / Jigglypuff / Skitty / Munna (if defined)
//#define MOON_BALL_MODIFIER

// Lure Ball catch effects
// uncomment to change multiplier to x5 for all fishing encounters
//#define LURE_BALL_MODIFIER

// Love Ball catch effects
// uncomment to change to where you don't need to be the same species, only the opposite gender to the wild pokemon
//#define LOVE_BALL_MODIFIER

// Sport Ball catch effects
// uncomment to change to a x1 modifier that can catch pokemon anywhere (like a normal poke ball)
//#define SPORT_BALL_MODIFIER

// Heavy Ball catch effects
// uncomment to change to Gen 4 effects: if (i < 2048), ballAddition = -20; if (i < 3072), ballAddition = 20; if (i < 4096), ballAddition = 30; else ballAddition = 40;
//#define HEAVY_BALL_MODIFIER


```
__________


### include/graphics.h

add to the end of file, before `#endif //GUARD_GRAPHICS_H`
```

// new balls in battle
extern const u32 gBallGfx_Heal[];
extern const u32 gBallPal_Heal[];
extern const u32 gBallGfx_Dusk[];
extern const u32 gBallPal_Dusk[];
extern const u32 gBallGfx_Quick[];
extern const u32 gBallPal_Quick[];
extern const u32 gBallGfx_Park[];
extern const u32 gBallPal_Park[];
extern const u32 gBallGfx_Cherish[];
extern const u32 gBallPal_Cherish[];
extern const u32 gBallGfx_Dream[];
extern const u32 gBallPal_Dream[];
extern const u32 gBallGfx_Beast[];
extern const u32 gBallPal_Beast[];
extern const u32 gBallGfx_Level[];
extern const u32 gBallPal_Level[];
extern const u32 gBallGfx_Lure[];
extern const u32 gBallPal_Lure[];
extern const u32 gBallGfx_Moon[];
extern const u32 gBallPal_Moon[];
extern const u32 gBallGfx_Friend[];
extern const u32 gBallPal_Friend[];
extern const u32 gBallGfx_Love[];
extern const u32 gBallPal_Love[];
extern const u32 gBallGfx_Fast[];
extern const u32 gBallPal_Fast[];
extern const u32 gBallGfx_Heavy[];
extern const u32 gBallPal_Heavy[];
extern const u32 gBallGfx_Sport[];
extern const u32 gBallPal_Sport[];
extern const u32 gBallGfx_Strange[];
extern const u32 gBallPal_Strange[];
extern const u32 gBallGfx_GS[];
extern const u32 gBallPal_GS[];

//new ball items
extern const u32 gItemIcon_HealBall[];
extern const u32 gItemIconPalette_HealBall[];
extern const u32 gItemIcon_DuskBall[];
extern const u32 gItemIconPalette_DuskBall[];
extern const u32 gItemIcon_QuickBall[];
extern const u32 gItemIconPalette_QuickBall[];
extern const u32 gItemIcon_ParkBall[];
extern const u32 gItemIconPalette_ParkBall[];
extern const u32 gItemIcon_CherishBall[];
extern const u32 gItemIconPalette_CherishBall[];
extern const u32 gItemIcon_DreamBall[];
extern const u32 gItemIconPalette_DreamBall[];
extern const u32 gItemIcon_BeastBall[];
extern const u32 gItemIconPalette_BeastBall[];
extern const u32 gItemIcon_LevelBall[];
extern const u32 gItemIconPalette_LevelBall[];
extern const u32 gItemIcon_LureBall[];
extern const u32 gItemIconPalette_LureBall[];
extern const u32 gItemIcon_MoonBall[];
extern const u32 gItemIconPalette_MoonBall[];
extern const u32 gItemIcon_FriendBall[];
extern const u32 gItemIconPalette_FriendBall[];
extern const u32 gItemIcon_LoveBall[];
extern const u32 gItemIconPalette_LoveBall[];
extern const u32 gItemIcon_FastBall[];
extern const u32 gItemIconPalette_FastBall[];
extern const u32 gItemIcon_HeavyBall[];
extern const u32 gItemIconPalette_HeavyBall[];
extern const u32 gItemIcon_SportBall[];
extern const u32 gItemIconPalette_SportBall[];
extern const u32 gItemIcon_StrangeBall[];
extern const u32 gItemIconPalette_StrangeBall[];
extern const u32 gItemIcon_GSBall[];
extern const u32 gItemIconPalette_GSBall[];

```
__________

### include/pokeball.h

add to the first `enum` section, after line `BALL_PREMIER,` and before line `POKEBALL_COUNT`
```
    BALL_HEAL,
    BALL_DUSK,
    BALL_QUICK,
    BALL_PARK,
    BALL_CHERISH,
    BALL_DREAM,
    BALL_BEAST,
    BALL_LEVEL,
    BALL_LURE,
    BALL_MOON,
    BALL_FRIEND,
    BALL_LOVE,
    BALL_FAST,
    BALL_HEAVY,
    BALL_SPORT,
    BALL_STRANGE,
    BALL_GS,
```
__________

### include/pokemon.h

> IMPORTANT NOTE:  
> this change will break save file compatibility as we are editing the Pokemon's substruct data to allow more than 16 balls to show on the summary screen.  
> if you want to maintain compatibility, don't make changes to this file and not have the balls show on the summary screen


in `struct PokemonSubstruct3` (at line 131)  
change line `/* 0x03 */ u16 pokeball:4;` (line 138)  
to
```
 /* 0x03 */ u16 pokeball:5;
```

then change line `/* 0x0B */ u32 unusedRibbons:4;` (line 166)  
to
```
 /* 0x0B */ u32 unusedRibbons:3;            // Discarded in Gen 4.
```

so the entire section should now be:
```
{
 /* 0x00 */ u8 pokerus;
 /* 0x01 */ metloc_u8_t metLocation;

 /* 0x02 */ u16 metLevel:7;
 /* 0x02 */ u16 metGame:4;
 /* 0x03 */ u16 pokeball:5;
 /* 0x03 */ u16 otGender:1;

 /* 0x04 */ u32 hpIV:5;
 /* 0x04 */ u32 attackIV:5;
 /* 0x05 */ u32 defenseIV:5;
 /* 0x05 */ u32 speedIV:5;
 /* 0x05 */ u32 spAttackIV:5;
 /* 0x06 */ u32 spDefenseIV:5;
 /* 0x07 */ u32 isEgg:1;
 /* 0x07 */ u32 abilityNum:1;

 /* 0x08 */ u32 coolRibbon:CONTEST_RIBBON_BITS;   // Stores the highest contest rank achieved in the Cool category.
 /* 0x08 */ u32 beautyRibbon:CONTEST_RIBBON_BITS; // Stores the highest contest rank achieved in the Beauty category.
 /* 0x08 */ u32 cuteRibbon:CONTEST_RIBBON_BITS;   // Stores the highest contest rank achieved in the Cute category.
 /* 0x09 */ u32 smartRibbon:CONTEST_RIBBON_BITS;  // Stores the highest contest rank achieved in the Smart category.
 /* 0x09 */ u32 toughRibbon:CONTEST_RIBBON_BITS;  // Stores the highest contest rank achieved in the Tough category.
 /* 0x09 */ u32 championRibbon:1;           // Given when defeating the Champion. Because both RSE and FRLG use it, later generations don't specify from which region it comes from.
 /* 0x0A */ u32 winningRibbon:1;            // Given at the Battle Tower's Level 50 challenge by winning a set of seven battles that extends the current streak to 56 or more.
 /* 0x0A */ u32 victoryRibbon:1;            // Given at the Battle Tower's Level 100 challenge by winning a set of seven battles that extends the current streak to 56 or more.
 /* 0x0A */ u32 artistRibbon:1;             // Given at the Contest Hall by winning a Master Rank contest with at least 800 points, and agreeing to have the Pokémon's portrait placed in the museum after being offered.
 /* 0x0A */ u32 effortRibbon:1;             // Given at Slateport's market to Pokémon with maximum EVs.
 /* 0x0A */ u32 marineRibbon:1;             // Never distributed.
 /* 0x0A */ u32 landRibbon:1;               // Never distributed.
 /* 0x0A */ u32 skyRibbon:1;                // Never distributed.
 /* 0x0A */ u32 countryRibbon:1;            // Distributed during Pokémon Festa '04 and '05 to tournament winners.
 /* 0x0B */ u32 nationalRibbon:1;           // Given to purified Shadow Pokémon in Colosseum/XD.
 /* 0x0B */ u32 earthRibbon:1;              // Given to teams that have beaten Mt. Battle's 100-battle challenge in Colosseum/XD.
 /* 0x0B */ u32 worldRibbon:1;              // Distributed during Pokémon Festa '04 and '05 to tournament winners.
 /* 0x0B */ u32 unusedRibbons:3;            // Discarded in Gen 4.

 // The functionality of this bit changed in FRLG:
 // In RS, this bit does nothing, is never set, & is accidentally unset when hatching Eggs.
 // In FRLG & Emerald, this controls Mew & Deoxys obedience and whether they can be traded.
 // If set, a Pokémon is a fateful encounter in FRLG's summary screen if hatched & for all Pokémon in Gen 4+ summary screens.
 // Set for in-game event island legendaries, events distributed after a certain date, & Pokémon from XD: Gale of Darkness.
 // Not to be confused with METLOC_FATEFUL_ENCOUNTER.
 /* 0x0B */ u32 modernFatefulEncounter:1;
};

```

__________

### include/wild_encounter.h

> this change needed for Lure Ball

add to the end of the file, before `#endif // GUARD_WILD_ENCOUNTER_H`
```
extern bool8 gIsFishingEncounter;

```

__________

### src/data/graphics/items.h

IMPORTANT NOTE: there are two versions to this step depending if you have an up-to-date `pokeemerald` decomp that uses `INCGFX` or an older one that still uses `INCBIN`.


IF YOU HAVE AN UP-TO-DATE VERSION THAT USES `INCGFX`

add to the end of the file:
```

// new pokeballs
const u32 gItemIcon_HealBall[] = INCGFX_U32("graphics/items/icons/heal_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_HealBall[] = INCGFX_U32("graphics/items/icon_palettes/heal_ball.pal", ".gbapal.lz");

const u32 gItemIcon_DuskBall[] = INCGFX_U32("graphics/items/icons/dusk_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_DuskBall[] = INCGFX_U32("graphics/items/icon_palettes/dusk_ball.pal", ".gbapal.lz");

const u32 gItemIcon_QuickBall[] = INCGFX_U32("graphics/items/icons/quick_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_QuickBall[] = INCGFX_U32("graphics/items/icon_palettes/quick_ball.pal", ".gbapal.lz");

const u32 gItemIcon_ParkBall[] = INCGFX_U32("graphics/items/icons/park_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_ParkBall[] = INCGFX_U32("graphics/items/icon_palettes/park_ball.pal", ".gbapal.lz");

const u32 gItemIcon_CherishBall[] = INCGFX_U32("graphics/items/icons/cherish_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_CherishBall[] = INCGFX_U32("graphics/items/icon_palettes/cherish_ball.pal", ".gbapal.lz");

const u32 gItemIcon_DreamBall[] = INCGFX_U32("graphics/items/icons/dream_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_DreamBall[] = INCGFX_U32("graphics/items/icon_palettes/dream_ball.pal", ".gbapal.lz");

const u32 gItemIcon_BeastBall[] = INCGFX_U32("graphics/items/icons/beast_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_BeastBall[] = INCGFX_U32("graphics/items/icon_palettes/beast_ball.pal", ".gbapal.lz");

const u32 gItemIcon_LevelBall[] = INCGFX_U32("graphics/items/icons/level_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_LevelBall[] = INCGFX_U32("graphics/items/icon_palettes/level_ball.pal", ".gbapal.lz");

const u32 gItemIcon_LureBall[] = INCGFX_U32("graphics/items/icons/lure_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_LureBall[] = INCGFX_U32("graphics/items/icon_palettes/lure_ball.pal", ".gbapal.lz");

const u32 gItemIcon_MoonBall[] = INCGFX_U32("graphics/items/icons/moon_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_MoonBall[] = INCGFX_U32("graphics/items/icon_palettes/moon_ball.pal", ".gbapal.lz");

const u32 gItemIcon_FriendBall[] = INCGFX_U32("graphics/items/icons/friend_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_FriendBall[] = INCGFX_U32("graphics/items/icon_palettes/friend_ball.pal", ".gbapal.lz");

const u32 gItemIcon_LoveBall[] = INCGFX_U32("graphics/items/icons/love_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_LoveBall[] = INCGFX_U32("graphics/items/icon_palettes/love_ball.pal", ".gbapal.lz");

const u32 gItemIcon_FastBall[] = INCGFX_U32("graphics/items/icons/fast_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_FastBall[] = INCGFX_U32("graphics/items/icon_palettes/fast_ball.pal", ".gbapal.lz");

const u32 gItemIcon_HeavyBall[] = INCGFX_U32("graphics/items/icons/heavy_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_HeavyBall[] = INCGFX_U32("graphics/items/icon_palettes/heavy_ball.pal", ".gbapal.lz");

const u32 gItemIcon_SportBall[] = INCGFX_U32("graphics/items/icons/sport_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_SportBall[] = INCGFX_U32("graphics/items/icon_palettes/sport_ball.pal", ".gbapal.lz");

const u32 gItemIcon_StrangeBall[] = INCGFX_U32("graphics/items/icons/strange_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_StrangeBall[] = INCGFX_U32("graphics/items/icon_palettes/strange_ball.pal", ".gbapal.lz");

const u32 gItemIcon_GSBall[] = INCGFX_U32("graphics/items/icons/gs_ball.png", ".4bpp.lz");
const u32 gItemIconPalette_GSBall[] = INCGFX_U32("graphics/items/icon_palettes/gs_ball.pal", ".gbapal.lz");

```
OR

IF YOU HAVE AN OLDER VERSION THAT STILL USES `INCBIN`

add to the end of the file:
```
const u32 gItemIcon_HealBall[] = INCBIN_U32("graphics/items/icons/heal_ball.4bpp.lz");
const u32 gItemIconPalette_HealBall[] = INCBIN_U32("graphics/items/icon_palettes/heal_ball.gbapal.lz");
const u32 gItemIcon_DuskBall[] = INCBIN_U32("graphics/items/icons/dusk_ball.4bpp.lz");
const u32 gItemIconPalette_DuskBall[] = INCBIN_U32("graphics/items/icon_palettes/dusk_ball.gbapal.lz");
const u32 gItemIcon_QuickBall[] = INCBIN_U32("graphics/items/icons/quick_ball.4bpp.lz");
const u32 gItemIconPalette_QuickBall[] = INCBIN_U32("graphics/items/icon_palettes/quick_ball.gbapal.lz");
const u32 gItemIcon_ParkBall[] = INCBIN_U32("graphics/items/icons/park_ball.4bpp.lz");
const u32 gItemIconPalette_ParkBall[] = INCBIN_U32("graphics/items/icon_palettes/park_ball.gbapal.lz");
const u32 gItemIcon_CherishBall[] = INCBIN_U32("graphics/items/icons/cherish_ball.4bpp.lz");
const u32 gItemIconPalette_CherishBall[] = INCBIN_U32("graphics/items/icon_palettes/cherish_ball.gbapal.lz");
const u32 gItemIcon_DreamBall[] = INCBIN_U32("graphics/items/icons/dream_ball.4bpp.lz");
const u32 gItemIconPalette_DreamBall[] = INCBIN_U32("graphics/items/icon_palettes/dream_ball.gbapal.lz");
const u32 gItemIcon_BeastBall[] = INCBIN_U32("graphics/items/icons/beast_ball.4bpp.lz");
const u32 gItemIconPalette_BeastBall[] = INCBIN_U32("graphics/items/icon_palettes/beast_ball.gbapal.lz");
const u32 gItemIcon_LevelBall[] = INCBIN_U32("graphics/items/icons/level_ball.4bpp.lz");
const u32 gItemIconPalette_LevelBall[] = INCBIN_U32("graphics/items/icon_palettes/level_ball.gbapal.lz");
const u32 gItemIcon_LureBall[] = INCBIN_U32("graphics/items/icons/lure_ball.4bpp.lz");
const u32 gItemIconPalette_LureBall[] = INCBIN_U32("graphics/items/icon_palettes/lure_ball.gbapal.lz");
const u32 gItemIcon_MoonBall[] = INCBIN_U32("graphics/items/icons/moon_ball.4bpp.lz");
const u32 gItemIconPalette_MoonBall[] = INCBIN_U32("graphics/items/icon_palettes/moon_ball.gbapal.lz");
const u32 gItemIcon_FriendBall[] = INCBIN_U32("graphics/items/icons/friend_ball.4bpp.lz");
const u32 gItemIconPalette_FriendBall[] = INCBIN_U32("graphics/items/icon_palettes/friend_ball.gbapal.lz");
const u32 gItemIcon_LoveBall[] = INCBIN_U32("graphics/items/icons/love_ball.4bpp.lz");
const u32 gItemIconPalette_LoveBall[] = INCBIN_U32("graphics/items/icon_palettes/love_ball.gbapal.lz");
const u32 gItemIcon_FastBall[] = INCBIN_U32("graphics/items/icons/fast_ball.4bpp.lz");
const u32 gItemIconPalette_FastBall[] = INCBIN_U32("graphics/items/icon_palettes/fast_ball.gbapal.lz");
const u32 gItemIcon_HeavyBall[] = INCBIN_U32("graphics/items/icons/heavy_ball.4bpp.lz");
const u32 gItemIconPalette_HeavyBall[] = INCBIN_U32("graphics/items/icon_palettes/heavy_ball.gbapal.lz");
const u32 gItemIcon_SportBall[] = INCBIN_U32("graphics/items/icons/sport_ball.4bpp.lz");
const u32 gItemIconPalette_SportBall[] = INCBIN_U32("graphics/items/icon_palettes/sport_ball.gbapal.lz");
const u32 gItemIcon_StrangeBall[] = INCBIN_U32("graphics/items/icons/strange_ball.4bpp.lz");
const u32 gItemIconPalette_StrangeBall[] = INCBIN_U32("graphics/items/icon_palettes/strange_ball.gbapal.lz");
const u32 gItemIcon_GSBall[] = INCBIN_U32("graphics/items/icons/gs_ball.4bpp.lz");
const u32 gItemIconPalette_GSBall[] = INCBIN_U32("graphics/items/icon_palettes/gs_ball.gbapal.lz");

```
__________

### src/data/graphics/pokeballs.c

IMPORTANT NOTE: there are two versions to this step depending if you have an up-to-date `pokeemerald` decomp that uses `INCGFX` or an older one that still uses `INCBIN`.


IF YOU HAVE AN UP-TO-DATE VERSION THAT USES `INCGFX`

add to the end of file:
```

//new pokeballs
const u32 gBallGfx_Heal[] = INCGFX_U32("graphics/balls/heal.png", ".4bpp.lz");
const u32 gBallPal_Heal[] = INCGFX_U32("graphics/balls/heal.png", ".gbapal.lz");

const u32 gBallGfx_Dusk[] = INCGFX_U32("graphics/balls/dusk.png", ".4bpp.lz");
const u32 gBallPal_Dusk[] = INCGFX_U32("graphics/balls/dusk.png", ".gbapal.lz");

const u32 gBallGfx_Quick[] = INCGFX_U32("graphics/balls/quick.png", ".4bpp.lz");
const u32 gBallPal_Quick[] = INCGFX_U32("graphics/balls/quick.png", ".gbapal.lz");

const u32 gBallGfx_Park[] = INCGFX_U32("graphics/balls/park.png", ".4bpp.lz");
const u32 gBallPal_Park[] = INCGFX_U32("graphics/balls/park.png", ".gbapal.lz");

const u32 gBallGfx_Cherish[] = INCGFX_U32("graphics/balls/cherish.png", ".4bpp.lz");
const u32 gBallPal_Cherish[] = INCGFX_U32("graphics/balls/cherish.png", ".gbapal.lz");

const u32 gBallGfx_Dream[] = INCGFX_U32("graphics/balls/dream.png", ".4bpp.lz");
const u32 gBallPal_Dream[] = INCGFX_U32("graphics/balls/dream.png", ".gbapal.lz");

const u32 gBallGfx_Beast[] = INCGFX_U32("graphics/balls/beast.png", ".4bpp.lz");
const u32 gBallPal_Beast[] = INCGFX_U32("graphics/balls/beast.png", ".gbapal.lz");

const u32 gBallGfx_Level[] = INCGFX_U32("graphics/balls/level.png", ".4bpp.lz");
const u32 gBallPal_Level[] = INCGFX_U32("graphics/balls/level.png", ".gbapal.lz");

const u32 gBallGfx_Lure[] = INCGFX_U32("graphics/balls/lure.png", ".4bpp.lz");
const u32 gBallPal_Lure[] = INCGFX_U32("graphics/balls/lure.png", ".gbapal.lz");

const u32 gBallGfx_Moon[] = INCGFX_U32("graphics/balls/moon.png", ".4bpp.lz");
const u32 gBallPal_Moon[] = INCGFX_U32("graphics/balls/moon.png", ".gbapal.lz");

const u32 gBallGfx_Friend[] = INCGFX_U32("graphics/balls/friend.png", ".4bpp.lz");
const u32 gBallPal_Friend[] = INCGFX_U32("graphics/balls/friend.png", ".gbapal.lz");

const u32 gBallGfx_Love[] = INCGFX_U32("graphics/balls/love.png", ".4bpp.lz");
const u32 gBallPal_Love[] = INCGFX_U32("graphics/balls/love.png", ".gbapal.lz");

const u32 gBallGfx_Fast[] = INCGFX_U32("graphics/balls/fast.png", ".4bpp.lz");
const u32 gBallPal_Fast[] = INCGFX_U32("graphics/balls/fast.png", ".gbapal.lz");

const u32 gBallGfx_Heavy[] = INCGFX_U32("graphics/balls/heavy.png", ".4bpp.lz");
const u32 gBallPal_Heavy[] = INCGFX_U32("graphics/balls/heavy.png", ".gbapal.lz");

const u32 gBallGfx_Sport[] = INCGFX_U32("graphics/balls/sport.png", ".4bpp.lz");
const u32 gBallPal_Sport[] = INCGFX_U32("graphics/balls/sport.png", ".gbapal.lz");

const u32 gBallGfx_Strange[] = INCGFX_U32("graphics/balls/strange.png", ".4bpp.lz");
const u32 gBallPal_Strange[] = INCGFX_U32("graphics/balls/strange.png", ".gbapal.lz");

const u32 gBallGfx_GS[] = INCGFX_U32("graphics/balls/gs.png", ".4bpp.lz");
const u32 gBallPal_GS[] = INCGFX_U32("graphics/balls/gs.png", ".gbapal.lz");

```
OR

IF YOU HAVE AN OLDER VERSION THAT STILL USES `INCBIN`

add to the end of the file:
```
const u32 gBallGfx_Heal[] = INCBIN_U32("graphics/balls/heal.4bpp.lz");
const u32 gBallPal_Heal[] = INCBIN_U32("graphics/balls/heal.gbapal.lz");
const u32 gBallGfx_Dusk[] = INCBIN_U32("graphics/balls/dusk.4bpp.lz");
const u32 gBallPal_Dusk[] = INCBIN_U32("graphics/balls/dusk.gbapal.lz");
const u32 gBallGfx_Quick[] = INCBIN_U32("graphics/balls/quick.4bpp.lz");
const u32 gBallPal_Quick[] = INCBIN_U32("graphics/balls/quick.gbapal.lz");
const u32 gBallGfx_Park[] = INCBIN_U32("graphics/balls/park.4bpp.lz");
const u32 gBallPal_Park[] = INCBIN_U32("graphics/balls/park.gbapal.lz");
const u32 gBallGfx_Cherish[] = INCBIN_U32("graphics/balls/cherish.4bpp.lz");
const u32 gBallPal_Cherish[] = INCBIN_U32("graphics/balls/cherish.gbapal.lz");
const u32 gBallGfx_Dream[] = INCBIN_U32("graphics/balls/dream.4bpp.lz");
const u32 gBallPal_Dream[] = INCBIN_U32("graphics/balls/dream.gbapal.lz");
const u32 gBallGfx_Beast[] = INCBIN_U32("graphics/balls/beast.4bpp.lz");
const u32 gBallPal_Beast[] = INCBIN_U32("graphics/balls/beast.gbapal.lz");
const u32 gBallGfx_Level[] = INCBIN_U32("graphics/balls/level.4bpp.lz");
const u32 gBallPal_Level[] = INCBIN_U32("graphics/balls/level.gbapal.lz");
const u32 gBallGfx_Lure[] = INCBIN_U32("graphics/balls/lure.4bpp.lz");
const u32 gBallPal_Lure[] = INCBIN_U32("graphics/balls/lure.gbapal.lz");
const u32 gBallGfx_Moon[] = INCBIN_U32("graphics/balls/moon.4bpp.lz");
const u32 gBallPal_Moon[] = INCBIN_U32("graphics/balls/moon.gbapal.lz");
const u32 gBallGfx_Friend[] = INCBIN_U32("graphics/balls/friend.4bpp.lz");
const u32 gBallPal_Friend[] = INCBIN_U32("graphics/balls/friend.gbapal.lz");
const u32 gBallGfx_Love[] = INCBIN_U32("graphics/balls/love.4bpp.lz");
const u32 gBallPal_Love[] = INCBIN_U32("graphics/balls/love.gbapal.lz");
const u32 gBallGfx_Fast[] = INCBIN_U32("graphics/balls/fast.4bpp.lz");
const u32 gBallPal_Fast[] = INCBIN_U32("graphics/balls/fast.gbapal.lz");
const u32 gBallGfx_Heavy[] = INCBIN_U32("graphics/balls/heavy.4bpp.lz");
const u32 gBallPal_Heavy[] = INCBIN_U32("graphics/balls/heavy.gbapal.lz");
const u32 gBallGfx_Sport[] = INCBIN_U32("graphics/balls/sport.4bpp.lz");
const u32 gBallPal_Sport[] = INCBIN_U32("graphics/balls/sport.gbapal.lz");
const u32 gBallGfx_Strange[] = INCBIN_U32("graphics/balls/strange.4bpp.lz");
const u32 gBallPal_Strange[] = INCBIN_U32("graphics/balls/strange.gbapal.lz");
const u32 gBallGfx_GS[] = INCBIN_U32("graphics/balls/gs.4bpp.lz");
const u32 gBallPal_GS[] = INCBIN_U32("graphics/balls/gs.gbapal.lz");

```
__________

### src/data/text/item_descriptions.h

add to the end of the file:
```

// new pokeballs
static const u8 sHealBallDesc[] = _(
    "A remedial ball\n"
    "that restores\n"
    "caught Pokémon.");

static const u8 sDuskBallDesc[] = _(
    "A ball that works\n"
    "better at night\n"
    "or in dark places.");

static const u8 sQuickBallDesc[] = _(
    "A ball that works\n"
    "better at the\n"
    "start of a battle.");

static const u8 sParkBallDesc[] = _(
    "A special ball\n"
    "used only in\n"
    "the Pal Park.");

static const u8 sCherishBallDesc[] = _(
    "A rare ball crafted\n"
    "to commemorate a\n"
    "special occasion.");

static const u8 sDreamBallDesc[] = _(
    "A ball that works\n"
    "better on Pokémon\n"
    "that are asleep.");

static const u8 sBeastBallDesc[] = _(
    "A special ball\n"
    "designed to catch\n"
    "Ultra Beasts.");

static const u8 sLevelBallDesc[] = _(
    "A ball that works\n"
    "better on lower\n"
    "level Pokémon.");

static const u8 sLureBallDesc[] = _(
    "A ball that works\n"
    "better on Pokémon\n"
    "hooked by a rod.");

static const u8 sMoonBallDesc[] = _(
    "A ball that works\n"
    "better on Moon\n"
    "Stone evolvers.");

static const u8 sFriendBallDesc[] = _(
    "A ball that makes\n"
    "caught Pokémon\n"
    "more friendly.");

static const u8 sLoveBallDesc[] = _(
    "A ball that works\n"
    "better on the\n"
    "opposite gender.");

static const u8 sFastBallDesc[] = _(
    "A ball that works\n"
    "better on fast\n"
    "Pokémon.");

static const u8 sHeavyBallDesc[] = _(
    "A ball that works\n"
    "better on very\n"
    "heavy Pokémon.");

static const u8 sSportBallDesc[] = _(
    "A special ball\n"
    "used in the Bug\n"
    "Catching Contest.");

static const u8 sStrangeBallDesc[] = _(
    "A ball that has\n"
    "traveled across\n"
    "space and time.");

static const u8 sGSBallDesc[] = _(
    "A ball that has\n"
    "a connection to\n"
    "Ilex Shrine.");

```
__________

### src/data/item_icon_table.h

> NOTE: if you have already added new items to your hack, you may already have deleted some of the lines below, so adjust lines to delete as appropriate.

add after `[ITEM_PREMIER_BALL] = {gItemIcon_PremierBall, gItemIconPalette_LuxuryBall},`
```	
    // new pokeballs
	[ITEM_HEAL_BALL] = {gItemIcon_HealBall, gItemIconPalette_HealBall},
	[ITEM_DUSK_BALL] = {gItemIcon_DuskBall, gItemIconPalette_DuskBall},
	[ITEM_QUICK_BALL] = {gItemIcon_QuickBall, gItemIconPalette_QuickBall},
	[ITEM_PARK_BALL] = {gItemIcon_ParkBall, gItemIconPalette_ParkBall},
	[ITEM_CHERISH_BALL] = {gItemIcon_CherishBall, gItemIconPalette_CherishBall},
	[ITEM_DREAM_BALL] = {gItemIcon_DreamBall, gItemIconPalette_DreamBall},
	[ITEM_BEAST_BALL] = {gItemIcon_BeastBall, gItemIconPalette_BeastBall},
	[ITEM_LEVEL_BALL] = {gItemIcon_LevelBall, gItemIconPalette_LevelBall},
	[ITEM_LURE_BALL] = {gItemIcon_LureBall, gItemIconPalette_LureBall},
	[ITEM_MOON_BALL] = {gItemIcon_MoonBall, gItemIconPalette_MoonBall},
	[ITEM_FRIEND_BALL] = {gItemIcon_FriendBall, gItemIconPalette_FriendBall},
	[ITEM_LOVE_BALL] = {gItemIcon_LoveBall, gItemIconPalette_LoveBall},
	[ITEM_FAST_BALL] = {gItemIcon_FastBall, gItemIconPalette_FastBall},
	[ITEM_HEAVY_BALL] = {gItemIcon_HeavyBall, gItemIconPalette_HeavyBall},
	[ITEM_SPORT_BALL] = {gItemIcon_SportBall, gItemIconPalette_SportBall},
	[ITEM_STRANGE_BALL] = {gItemIcon_StrangeBall, gItemIconPalette_StrangeBall},
	[ITEM_GS_BALL] = {gItemIcon_GSBall, gItemIconPalette_GSBall},
```

if your hack still uses `#define` for the items  
and you deleted unused items to add in the new balls  
delete these lines
```
    [ITEM_034] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_035] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_036] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_037] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_038] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_039] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_03A] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},

    [ITEM_03B] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_03C] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_03D] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_03E] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},

    [ITEM_048] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},

    [ITEM_052] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},

    [ITEM_057] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_058] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_059] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},
    [ITEM_05A] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},

```
__________

### src/data/items.h

add after the section for `[ITEM_PREMIER_BALL] =` (around line 171)
```

// new balls
    [ITEM_HEAL_BALL] =
    {
        .name = _("HEAL BALL"),
        .itemId = ITEM_HEAL_BALL,
        .price = 1000,
        .description = sHealBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_HEAL_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_HEAL_BALL - FIRST_BALL,
    },
	
    [ITEM_DUSK_BALL] =
    {
        .name = _("DUSK BALL"),
        .itemId = ITEM_DUSK_BALL,
        .price = 1000,
        .description = sDuskBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_DUSK_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_DUSK_BALL - FIRST_BALL,
    },

    [ITEM_QUICK_BALL] =
    {
        .name = _("QUICK BALL"),
        .itemId = ITEM_QUICK_BALL,
        .price = 1000,
        .description = sQuickBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_QUICK_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_QUICK_BALL - FIRST_BALL,
    },

    [ITEM_PARK_BALL] =
    {
        .name = _("PARK BALL"),
        .itemId = ITEM_PARK_BALL,
        .price = 1000,
        .description = sParkBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_PARK_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_PARK_BALL - FIRST_BALL,
    },

    [ITEM_CHERISH_BALL] =
    {
        .name = _("CHERISH BALL"),
        .itemId = ITEM_CHERISH_BALL,
        .price = 100,
        .description = sCherishBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_USE_PARTY_MENU,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_CHERISH_BALL - FIRST_BALL,
    },

/* Use if Cherish Ball is to be used as a Key Item instead and remove the above entry
    [ITEM_CHERISH_BALL] =
    {
        .name = _("CHERISH BALL"),
        .itemId = ITEM_CHERISH_BALL,
        .price = 0,
        .description = sCherishBallDesc,
        .importance = 1,
        .pocket = POCKET_KEY_ITEMS,
        .type = ITEM_USE_BAG_MENU,
        .fieldUseFunc = ItemUseOutOfBattle_CannotUse,
    },
*/

    [ITEM_DREAM_BALL] =
    {
        .name = _("DREAM BALL"),
        .itemId = ITEM_DREAM_BALL,
        .price = 1000,
        .description = sDreamBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_DREAM_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_DREAM_BALL - FIRST_BALL,
    },

    [ITEM_BEAST_BALL] =
    {
        .name = _("BEAST BALL"),
        .itemId = ITEM_BEAST_BALL,
        .price = 10000,
        .description = sBeastBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_BEAST_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_BEAST_BALL - FIRST_BALL,
    },

    [ITEM_LEVEL_BALL] =
    {
        .name = _("LEVEL BALL"),
        .itemId = ITEM_LEVEL_BALL,
        .price = 1000,
        .description = sLevelBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_LEVEL_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_LEVEL_BALL - FIRST_BALL,
    },

    [ITEM_LURE_BALL] =
    {
        .name = _("LURE BALL"),
        .itemId = ITEM_LURE_BALL,
        .price = 1000,
        .description = sLureBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_LURE_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_LURE_BALL - FIRST_BALL,
    },

    [ITEM_MOON_BALL] =
    {
        .name = _("MOON BALL"),
        .itemId = ITEM_MOON_BALL,
        .price = 1000,
        .description = sMoonBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_MOON_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_MOON_BALL - FIRST_BALL,
    },

    [ITEM_FRIEND_BALL] =
    {
        .name = _("FRIEND BALL"),
        .itemId = ITEM_FRIEND_BALL,
        .price = 1000,
        .description = sFriendBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_FRIEND_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_FRIEND_BALL - FIRST_BALL,
    },

    [ITEM_LOVE_BALL] =
    {
        .name = _("LOVE BALL"),
        .itemId = ITEM_LOVE_BALL,
        .price = 1000,
        .description = sLoveBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_LOVE_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_LOVE_BALL - FIRST_BALL,
    },

    [ITEM_FAST_BALL] =
    {
        .name = _("FAST BALL"),
        .itemId = ITEM_FAST_BALL,
        .price = 1000,
        .description = sFastBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_FAST_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_FAST_BALL - FIRST_BALL,
    },

    [ITEM_SPORT_BALL] =
    {
        .name = _("SPORT BALL"),
        .itemId = ITEM_SPORT_BALL,
        .price = 1000,
        .description = sSportBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_SPORT_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_SPORT_BALL - FIRST_BALL,
    },

    [ITEM_HEAVY_BALL] =
    {
        .name = _("HEAVY BALL"),
        .itemId = ITEM_HEAVY_BALL,
        .price = 1000,
        .description = sHeavyBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_HEAVY_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_HEAVY_BALL - FIRST_BALL,
    },

    [ITEM_STRANGE_BALL] =
    {
        .name = _("STRANGE BALL"),
        .itemId = ITEM_STRANGE_BALL,
        .price = 100,
        .description = sStrangeBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_STRANGE_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_STRANGE_BALL - FIRST_BALL,
    },

    [ITEM_GS_BALL] =
    {
        .name = _("GS BALL"),
        .itemId = ITEM_GS_BALL,
        .price = 100,
        .description = sGSBallDesc,
        .pocket = POCKET_POKE_BALLS,
        .type = ITEM_GS_BALL - FIRST_BALL,
        .battleUsage = ITEM_B_USE_OTHER,
        .battleUseFunc = ItemUseInBattle_PokeBall,
        .secondaryId = ITEM_GS_BALL - FIRST_BALL,
    },

/* Use if GS Ball is to be used as a Key Item instead and remove the above entry
    [ITEM_GS_BALL] =
    {
        .name = _("GS BALL"),
        .itemId = ITEM_GS_BALL,
        .price = 0,
        .description = sGSBallDesc,
        .importance = 1,
        .pocket = POCKET_KEY_ITEMS,
        .type = ITEM_USE_BAG_MENU,
        .fieldUseFunc = ItemUseOutOfBattle_CannotUse,
    },
*/

```

if you deleted unused items to add new balls  
also delete the sections for those unused items  
including the `{` and `},`
```
ITEM_034
ITEM_035
ITEM_036
ITEM_037
ITEM_038
ITEM_039
ITEM_03A
ITEM_03B
ITEM_03C
ITEM_03D
ITEM_03E

ITEM_048

ITEM_052

ITEM_057
ITEM_058
ITEM_059
ITEM_05A
```

__________

### src/battle_anim_throw.c

delete these lines (130 to 141)
```
#define TAG_PARTICLES_POKEBALL    55020
#define TAG_PARTICLES_GREATBALL   55021
#define TAG_PARTICLES_SAFARIBALL  55022
#define TAG_PARTICLES_ULTRABALL   55023
#define TAG_PARTICLES_MASTERBALL  55024
#define TAG_PARTICLES_NETBALL     55025
#define TAG_PARTICLES_DIVEBALL    55026
#define TAG_PARTICLES_NESTBALL    55027
#define TAG_PARTICLES_REPEATBALL  55028
#define TAG_PARTICLES_TIMERBALL   55029
#define TAG_PARTICLES_LUXURYBALL  55030
#define TAG_PARTICLES_PREMIERBALL 55031
```
and replace with
```
#define TAG_PARTICLES_POKEBALL    65030
#define TAG_PARTICLES_GREATBALL   65031
#define TAG_PARTICLES_SAFARIBALL  65032
#define TAG_PARTICLES_ULTRABALL   65033
#define TAG_PARTICLES_MASTERBALL  65034
#define TAG_PARTICLES_NETBALL     65035
#define TAG_PARTICLES_DIVEBALL    65036
#define TAG_PARTICLES_NESTBALL    65037
#define TAG_PARTICLES_REPEATBALL  65038
#define TAG_PARTICLES_TIMERBALL   65039
#define TAG_PARTICLES_LUXURYBALL  65040
#define TAG_PARTICLES_PREMIERBALL 65041
#define TAG_PARTICLES_HEALBALL    65042
#define TAG_PARTICLES_DUSKBALL    65043
#define TAG_PARTICLES_QUICKBALL   65044
#define TAG_PARTICLES_PARKBALL    65045
#define TAG_PARTICLES_CHERISHBALL 65046
#define TAG_PARTICLES_DREAMBALL   65047
#define TAG_PARTICLES_BEASTBALL   65048
#define TAG_PARTICLES_LEVELBALL   65049
#define TAG_PARTICLES_LUREBALL    65050
#define TAG_PARTICLES_MOONBALL    65051
#define TAG_PARTICLES_FRIENDBALL  65052
#define TAG_PARTICLES_LOVEBALL    65053
#define TAG_PARTICLES_FASTBALL    65054
#define TAG_PARTICLES_HEAVYBALL   65055
#define TAG_PARTICLES_SPORTBALL   65056
#define TAG_PARTICLES_STRANGEBALL 65057
#define TAG_PARTICLES_GSBALL      65058
```
__

in function `static const struct CompressedSpriteSheet sBallParticleSpriteSheets[POKEBALL_COUNT] =`  
add after `[BALL_PREMIER] = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_PREMIERBALL},`
```
    [BALL_HEAL]    = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_HEALBALL},
    [BALL_DUSK]    = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_DUSKBALL},
    [BALL_QUICK]   = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_QUICKBALL},
    [BALL_PARK]    = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_PARKBALL},
    [BALL_CHERISH] = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_CHERISHBALL},
    [BALL_DREAM]   = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_DREAMBALL},
    [BALL_BEAST]   = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_BEASTBALL},
    [BALL_LEVEL]   = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_LEVELBALL},
    [BALL_LURE]    = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_LUREBALL},
    [BALL_MOON]    = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_MOONBALL},
    [BALL_FRIEND]  = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_FRIENDBALL},
    [BALL_LOVE]    = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_LOVEBALL},
    [BALL_FAST]    = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_FASTBALL},
    [BALL_HEAVY]   = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_HEAVYBALL},
    [BALL_SPORT]   = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_SPORTBALL},
    [BALL_STRANGE] = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_STRANGEBALL},
    [BALL_GS]      = {gBattleAnimSpriteGfx_Particles, 0x100, TAG_PARTICLES_GSBALL},
```
__

in function `static const struct CompressedSpritePalette sBallParticlePalettes[POKEBALL_COUNT] =`  
add after `[BALL_PREMIER] = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_PREMIERBALL},`
```
    [BALL_HEAL]    = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_HEALBALL},
    [BALL_DUSK]    = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_DUSKBALL},
    [BALL_QUICK]   = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_QUICKBALL},
    [BALL_PARK]    = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_PARKBALL},
    [BALL_CHERISH] = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_CHERISHBALL},
    [BALL_DREAM]   = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_DREAMBALL},
    [BALL_BEAST]   = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_BEASTBALL},
    [BALL_LEVEL]   = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_LEVELBALL},
    [BALL_LURE]    = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_LUREBALL},
    [BALL_MOON]    = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_MOONBALL},
    [BALL_FRIEND]  = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_FRIENDBALL},
    [BALL_LOVE]    = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_LOVEBALL},
    [BALL_FAST]    = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_FASTBALL},
    [BALL_HEAVY]   = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_HEAVYBALL},
    [BALL_SPORT]   = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_SPORTBALL},
    [BALL_STRANGE] = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_STRANGEBALL},
    [BALL_GS]      = {gBattleAnimSpritePal_CircleImpact, TAG_PARTICLES_GSBALL},
```
__

in function `static const u8 sBallParticleAnimNums[POKEBALL_COUNT] =`  
add after `[BALL_PREMIER] = 4,`
```
    [BALL_HEAL]    = 3,
    [BALL_DUSK]    = 5,
    [BALL_QUICK]   = 2,
    [BALL_PARK]    = 4,
    [BALL_CHERISH] = 5,
    [BALL_DREAM]   = 5,
    [BALL_BEAST]   = 5,
    [BALL_LEVEL]   = 5,
    [BALL_LURE]    = 1,
    [BALL_MOON]    = 1,
    [BALL_FRIEND]  = 4,
    [BALL_LOVE]    = 3,
    [BALL_FAST]    = 2,
    [BALL_HEAVY]   = 1,
    [BALL_SPORT]   = 5,
    [BALL_STRANGE] = 2,
    [BALL_GS]      = 4,
```
> note: the numbers determine which animation it will use from the section above it (0 = sAnim_RegularBall, 1 = sAnim_MasterBall, 2 = sAnim_NetDiveBall, 3 = sAnim_NestBall, 4 = sAnim_LuxuryPremierBall, 5= sAnim_UltraRepeatTimerBall,)  
__

in function `static const TaskFunc sBallParticleAnimationFuncs[POKEBALL_COUNT] =`  
add after `[BALL_PREMIER] = PremierBallOpenParticleAnimation,`
```
    [BALL_HEAL]    = DiveBallOpenParticleAnimation,
    [BALL_DUSK]    = DiveBallOpenParticleAnimation,
    [BALL_QUICK]   = GreatBallOpenParticleAnimation,
    [BALL_PARK]    = PremierBallOpenParticleAnimation,
    [BALL_CHERISH] = MasterBallOpenParticleAnimation,
    [BALL_DREAM]   = SafariBallOpenParticleAnimation,
    [BALL_BEAST]   = MasterBallOpenParticleAnimation,
    [BALL_LEVEL]   = SafariBallOpenParticleAnimation,
    [BALL_LURE]    = GreatBallOpenParticleAnimation,
    [BALL_MOON]    = UltraBallOpenParticleAnimation,
    [BALL_FRIEND]  = UltraBallOpenParticleAnimation,
    [BALL_LOVE]    = GreatBallOpenParticleAnimation,
    [BALL_FAST]    = GreatBallOpenParticleAnimation,
    [BALL_HEAVY]   = GreatBallOpenParticleAnimation,
    [BALL_SPORT]   = UltraBallOpenParticleAnimation,
    [BALL_STRANGE] = SafariBallOpenParticleAnimation,
    [BALL_GS]      = UltraBallOpenParticleAnimation,
```

> NOTE: feel free to change the open particle animations around and experiment with different combinations

__

in function `static const struct SpriteTemplate sBallParticleSpriteTemplates[POKEBALL_COUNT] =`  
add after the final section `[BALL_PREMIER] = { ... },`
```
    [BALL_HEAL] = {
        .tileTag = TAG_PARTICLES_HEALBALL,
        .paletteTag = TAG_PARTICLES_HEALBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_DUSK] = {
        .tileTag = TAG_PARTICLES_DUSKBALL,
        .paletteTag = TAG_PARTICLES_DUSKBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_QUICK] = {
        .tileTag = TAG_PARTICLES_QUICKBALL,
        .paletteTag = TAG_PARTICLES_QUICKBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_PARK] = {
        .tileTag = TAG_PARTICLES_PARKBALL,
        .paletteTag = TAG_PARTICLES_PARKBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_CHERISH] = {
        .tileTag = TAG_PARTICLES_CHERISHBALL,
        .paletteTag = TAG_PARTICLES_CHERISHBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_DREAM] = {
        .tileTag = TAG_PARTICLES_DREAMBALL,
        .paletteTag = TAG_PARTICLES_DREAMBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_BEAST] = {
        .tileTag = TAG_PARTICLES_BEASTBALL,
        .paletteTag = TAG_PARTICLES_BEASTBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_LEVEL] = {
        .tileTag = TAG_PARTICLES_LEVELBALL,
        .paletteTag = TAG_PARTICLES_LEVELBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_LURE] = {
        .tileTag = TAG_PARTICLES_LUREBALL,
        .paletteTag = TAG_PARTICLES_LUREBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_MOON] = {
        .tileTag = TAG_PARTICLES_MOONBALL,
        .paletteTag = TAG_PARTICLES_MOONBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_FRIEND] = {
        .tileTag = TAG_PARTICLES_FRIENDBALL,
        .paletteTag = TAG_PARTICLES_FRIENDBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_LOVE] = {
        .tileTag = TAG_PARTICLES_LOVEBALL,
        .paletteTag = TAG_PARTICLES_LOVEBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_FAST] = {
        .tileTag = TAG_PARTICLES_FASTBALL,
        .paletteTag = TAG_PARTICLES_FASTBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_HEAVY] = {
        .tileTag = TAG_PARTICLES_HEAVYBALL,
        .paletteTag = TAG_PARTICLES_POKEBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_SPORT] = {
        .tileTag = TAG_PARTICLES_SPORTBALL,
        .paletteTag = TAG_PARTICLES_SPORTBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_STRANGE] = {
        .tileTag = TAG_PARTICLES_STRANGEBALL,
        .paletteTag = TAG_PARTICLES_STRANGEBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
    [BALL_GS] = {
        .tileTag = TAG_PARTICLES_GSBALL,
        .paletteTag = TAG_PARTICLES_GSBALL,
        .oam = &gOamData_AffineOff_ObjNormal_8x8,
        .anims = sAnims_BallParticles,
        .images = NULL,
        .affineAnims = gDummySpriteAffineAnimTable,
        .callback = SpriteCallbackDummy,
    },
```
__

in function `const u16 gBallOpenFadeColors[] =`  
add after `[BALL_PREMIER] = RGB(31, 9, 10),`
```
    [BALL_HEAL]    = RGB(31, 23, 27),
    [BALL_DUSK]    = RGB(7, 1, 13),
    [BALL_QUICK]   = RGB(16, 25, 30),
    [BALL_PARK]    = RGB(31, 31, 15),
    [BALL_CHERISH] = RGB(25, 4, 3),
    [BALL_DREAM]   = RGB(31, 31, 15),
    [BALL_BEAST]   = RGB(16, 25, 30),
    [BALL_LEVEL]   = RGB(24, 4, 4),
    [BALL_LURE]    = RGB(9, 22, 27),
    [BALL_MOON]    = RGB(30, 25, 8),
    [BALL_FRIEND]  = RGB(17, 24, 7),
    [BALL_LOVE]    = RGB(31, 19, 26),
    [BALL_FAST]    = RGB(29, 17, 8),
    [BALL_HEAVY]   = RGB(7, 11, 20),
    [BALL_SPORT]   = RGB(31, 31, 15),
    [BALL_STRANGE] = RGB(31, 31, 15),
    [BALL_GS]      = RGB(25, 4, 3),

```
__

in function `u8 ItemIdToBallId(u16 ballItem)`  
add after `return BALL_PREMIER;`
```
    case ITEM_HEAL_BALL:
        return BALL_HEAL;
    case ITEM_DUSK_BALL:
        return BALL_DUSK;
    case ITEM_QUICK_BALL:
        return BALL_QUICK;
    case ITEM_PARK_BALL:
        return BALL_PARK;
    case ITEM_CHERISH_BALL:
        return BALL_CHERISH;
    case ITEM_DREAM_BALL:
        return BALL_DREAM;
    case ITEM_BEAST_BALL:
        return BALL_BEAST;
    case ITEM_LEVEL_BALL:
        return BALL_LEVEL;
    case ITEM_LURE_BALL:
        return BALL_LURE;
    case ITEM_MOON_BALL:
        return BALL_MOON;
    case ITEM_FRIEND_BALL:
        return BALL_FRIEND;
    case ITEM_LOVE_BALL:
        return BALL_LOVE;
    case ITEM_FAST_BALL:
        return BALL_FAST;
    case ITEM_HEAVY_BALL:
        return BALL_HEAVY;
    case ITEM_SPORT_BALL:
        return BALL_SPORT;
    case ITEM_STRANGE_BALL:
        return BALL_STRANGE;
    case ITEM_GS_BALL:
        return BALL_GS;
```
__________

### src/battle_main.c

> this change needed for Lure Ball

add to top of file with the `#include`
```
#include "wild_encounter.h"

```

in function `static void FreeResetData_ReturnToOvOrDoEvolutions(void)` (now line 5156)  
add after `ResetSpriteData();`
```
        gIsFishingEncounter = FALSE;
```
__________

### src/battle_script_commands.c

This is where you can change what rules the balls have for giving bonuses

at top of file add:
```
#include "rtc.h"
#include "constants/species.h"
#include "wild_encounter.h"

```

in function `static void Cmd_handleballthrow(void)`  
replace all with:
```
{
    u8 ballMultiplier = 0;
    u8 ballAddition = 0;

    if (gBattleControllerExecFlags)
        return;

    gActiveBattler = gBattlerAttacker;
    gBattlerTarget = BATTLE_OPPOSITE(gBattlerAttacker);

    if (gBattleTypeFlags & BATTLE_TYPE_TRAINER)
    {
        BtlController_EmitBallThrowAnim(B_COMM_TO_CONTROLLER, BALL_TRAINER_BLOCK);
        MarkBattlerForControllerExec(gActiveBattler);
        gBattlescriptCurrInstr = BattleScript_TrainerBallBlock;
    }
    else if (gBattleTypeFlags & BATTLE_TYPE_WALLY_TUTORIAL)
    {
        BtlController_EmitBallThrowAnim(B_COMM_TO_CONTROLLER, BALL_3_SHAKES_SUCCESS);
        MarkBattlerForControllerExec(gActiveBattler);
        gBattlescriptCurrInstr = BattleScript_WallyBallThrow;
    }
    else
    {
        u32 odds, i;
        u8 catchRate;

        if (gLastUsedItem == ITEM_SAFARI_BALL)
            catchRate = gBattleStruct->safariCatchFactor * 1275 / 100;
        else
            catchRate = gSpeciesInfo[gBattleMons[gBattlerTarget].species].catchRate;

        if (gLastUsedItem == ITEM_BEAST_BALL)
        {
            switch (gBattleMons[gBattlerTarget].species)
            {
				#ifdef SPECIES_NIHILEGO
				    case SPECIES_NIHILEGO:
				    case SPECIES_BUZZWHOLE:
				    case SPECIES_PHEROMOSA:
				    case SPECIES_XURKITREE:
				    case SPECIES_CELESTEELA:
				    case SPECIES_KARTANA:
				    case SPECIES_GUZZLORD:
				    case SPECIES_POIPOLE:
				    case SPECIES_NAGANADEL:
				    case SPECIES_STAKATAKA:
				    case SPECIES_BLACEPHALON:
		                ballMultiplier = 50;
                    break;

                    default:
                        ballMultiplier = 1;
                    break;
				#else
                    default:
                        ballMultiplier = 10;
                    break;
				#endif
            }
        }

        // Default/Gen 6+ effects: boosted multiplier only for Nidorina / Nidorino / Clefairy / Jigglypuff / Skitty / Munna (if defined)
        // Gen 4 effects: boosted multiplier for all evolution family of moon stone evolvers (MOON_BALL_MODIFIER must be defined)
        if (gLastUsedItem == ITEM_MOON_BALL)
        {
            switch (gBattleMons[gBattlerTarget].species)
            {
            #ifdef MOON_BALL_MODIFIER
				#ifdef SPECIES_MUNNA
                    case SPECIES_MUNNA:
					case SPECIES_MUSHARNA:
                #endif
                    case SPECIES_NIDORAN_F:
                    case SPECIES_NIDORINA:
                    case SPECIES_NIDOQUEEN:
                    case SPECIES_NIDORAN_M:
                    case SPECIES_NIDORINO:
                    case SPECIES_NIDOKING:
                    case SPECIES_CLEFFA:
                    case SPECIES_CLEFAIRY:
                    case SPECIES_CLEFABLE:
                    case SPECIES_IGGLYBUFF:
                    case SPECIES_JIGGLYPUFF:
                    case SPECIES_WIGGLYTUFF:
                    case SPECIES_SKITTY:
                    case SPECIES_DELCATTY:
            #else
				#ifdef SPECIES_MUNNA
                    case SPECIES_MUNNA:
					case SPECIES_MUSHARNA:
                #endif
                    case SPECIES_NIDORINA:
                    case SPECIES_NIDORINO:
                    case SPECIES_CLEFAIRY:
                    case SPECIES_JIGGLYPUFF:
                    case SPECIES_SKITTY:
            #endif
		                ballMultiplier = 40;
                    break;

                    default:
                        ballMultiplier = 10;
                    break;
            }
        }

        if (gLastUsedItem > ITEM_SAFARI_BALL)
        {
            switch (gLastUsedItem)
            {
            case ITEM_NET_BALL:
                if (IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_WATER) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_BUG))
                    ballMultiplier = 30;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_DIVE_BALL:
                if (GetCurrentMapType() == MAP_TYPE_UNDERWATER)
                    ballMultiplier = 35;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_NEST_BALL:
                if (gBattleMons[gBattlerTarget].level < 40)
                {
                    ballMultiplier = 40 - gBattleMons[gBattlerTarget].level;
                    if (ballMultiplier <= 9)
                        ballMultiplier = 10;
                }
                else
                {
                    ballMultiplier = 10;
                }
                break;
            case ITEM_REPEAT_BALL:
                if (GetSetPokedexFlag(SpeciesToNationalPokedexNum(gBattleMons[gBattlerTarget].species), FLAG_GET_CAUGHT))
                    ballMultiplier = 30;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_TIMER_BALL:
                ballMultiplier = gBattleResults.battleTurnCounter + 10;
                if (ballMultiplier > 40)
                    ballMultiplier = 40;
                break;
            case ITEM_LUXURY_BALL:
            case ITEM_PREMIER_BALL:
                ballMultiplier = 10;
                break;
            case ITEM_HEAL_BALL:
                ballMultiplier = 10;
                break;
            case ITEM_DUSK_BALL:
                RtcCalcLocalTime();
                if ((gLocalTime.hours >= 20 && gLocalTime.hours <= 3) || gMapHeader.cave || gMapHeader.mapType == MAP_TYPE_UNDERGROUND)
                    ballMultiplier = 35;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_QUICK_BALL:
                if (gBattleResults.battleTurnCounter == 0)
                    ballMultiplier = 40;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_PARK_BALL:
            // set map type as MAP_TYPE_UNKNOWN in porymap
                if (GetCurrentMapType() == MAP_TYPE_UNKNOWN)
                    ballMultiplier = 35;
                break;
            case ITEM_CHERISH_BALL:
                ballMultiplier = 0;
                break;
            case ITEM_DREAM_BALL:
                if (gBattleMons[gBattlerTarget].status1 & STATUS1_SLEEP)
                    ballMultiplier = 40;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_LEVEL_BALL:
                if (gBattleMons[gBattlerAttacker].level >= 4 * gBattleMons[gBattlerTarget].level)
                    ballMultiplier = 80;
                else if (gBattleMons[gBattlerAttacker].level > 2 * gBattleMons[gBattlerTarget].level)
                    ballMultiplier = 40;
                else if (gBattleMons[gBattlerAttacker].level > gBattleMons[gBattlerTarget].level)
                    ballMultiplier = 20;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_LURE_BALL:
                if (gIsFishingEncounter)
					#ifdef LURE_BALL_MODIFIER
                        ballMultiplier = 50;
                    #else
                        ballMultiplier = 30;
                    #endif
                else
                    ballMultiplier = 0;
                    break;
            case ITEM_LOVE_BALL:
                #ifdef LOVE_BALL_MODIFIER
                    u8 gender1 = GetMonGender(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]]);
                    u8 gender2 = GetMonGender(&gPlayerParty[gBattlerPartyIndexes[gBattlerAttacker]]);

                    if (gender1 != gender2 && gender1 != MON_GENDERLESS && gender2 != MON_GENDERLESS)
                        ballMultiplier = 80;
                #else
                if (gBattleMons[gBattlerTarget].species == gBattleMons[gBattlerAttacker].species)
                {
                    u8 gender1 = GetMonGender(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]]);
                    u8 gender2 = GetMonGender(&gPlayerParty[gBattlerPartyIndexes[gBattlerAttacker]]);

                    if (gender1 != gender2 && gender1 != MON_GENDERLESS && gender2 != MON_GENDERLESS)
                        ballMultiplier = 80;
                }
				#endif
                else
                    ballMultiplier = 10;
                break;
            case ITEM_FAST_BALL:
                if (gSpeciesInfo[gBattleMons[gBattlerTarget].species].baseSpeed >= 100)
                    ballMultiplier = 40;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_HEAVY_BALL:
                i = GetPokedexHeightWeight(SpeciesToNationalPokedexNum(gBattleMons[gBattlerTarget].species), 1);
                #ifdef HEAVY_BALL_MODIFIER
                    if (i < 2048)
                        ballAddition = -20;
                    else if (i < 3072)
                        ballAddition = 20;
                    else if (i < 4096)
                        ballAddition = 30;
                    else
                        ballAddition = 40;
                #else
                    if (i < 1024)
                        ballAddition = -20;
                    else if (i < 2048)
                        ballAddition = 0;
                    else if (i < 3072)
                        ballAddition = 20;
                    else if (i < 4096)
                        ballAddition = 30;
                    else
                        ballAddition = 40;
                #endif
                    ballMultiplier = 10;
                break;
            case ITEM_FRIEND_BALL:
                ballMultiplier = 10;
                break;
            case ITEM_SPORT_BALL:
			#ifdef SPORT_BALL_MODIFIER
                ballMultiplier = 10;
            #else
            // set map type to `MAP_TYPE_UNKNOWN` in porymap
                if (GetCurrentMapType() == MAP_TYPE_UNKNOWN)
                    ballMultiplier = 15;
            #endif
                break;
            case ITEM_STRANGE_BALL:
                ballMultiplier = 10;
                break;
            }
        }
        else
        {
            ballMultiplier = sBallCatchBonuses[gLastUsedItem - ITEM_ULTRA_BALL];
        }

// heavy ball additions start
        // catchRate is unsigned, which means that it may potentially overflow if sum is applied directly.
        if (catchRate + ballAddition <= 1)
            catchRate = 1;
        else
            catchRate = catchRate + ballAddition;
// heavy ball additions end

        odds = (catchRate * ballMultiplier / 10)
            * (gBattleMons[gBattlerTarget].maxHP * 3 - gBattleMons[gBattlerTarget].hp * 2)
            / (3 * gBattleMons[gBattlerTarget].maxHP);

        if (gBattleMons[gBattlerTarget].status1 & (STATUS1_SLEEP | STATUS1_FREEZE))
            odds *= 2;
        if (gBattleMons[gBattlerTarget].status1 & (STATUS1_POISON | STATUS1_BURN | STATUS1_PARALYSIS | STATUS1_TOXIC_POISON))
            odds = (odds * 15) / 10;

// GS Ball code start
        if (gLastUsedItem == ITEM_GS_BALL && gBattleMons[gBattlerTarget].species == SPECIES_CELEBI)
            odds = 255;
// GS Ball code end

        if (gLastUsedItem != ITEM_SAFARI_BALL && gLastUsedItem != ITEM_GS_BALL)
        {
            if (gLastUsedItem == ITEM_MASTER_BALL)
            {
                gBattleResults.usedMasterBall = TRUE;
            }
            else
            {
                if (gBattleResults.catchAttempts[gLastUsedItem - ITEM_ULTRA_BALL] < 255)
                    gBattleResults.catchAttempts[gLastUsedItem - ITEM_ULTRA_BALL]++;
            }
        }

        if (odds > 254) // mon caught
        {
            BtlController_EmitBallThrowAnim(B_COMM_TO_CONTROLLER, BALL_3_SHAKES_SUCCESS);
            MarkBattlerForControllerExec(gActiveBattler);
            gBattlescriptCurrInstr = BattleScript_SuccessBallThrow;
            SetMonData(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]], MON_DATA_POKEBALL, &gLastUsedItem);

            if (CalculatePlayerPartyCount() == PARTY_SIZE)
                gBattleCommunication[MULTISTRING_CHOOSER] = 0;
            else
                gBattleCommunication[MULTISTRING_CHOOSER] = 1;

// heal ball start
            if (gLastUsedItem == ITEM_HEAL_BALL)
            {
                MonRestorePP(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]]);
                HealStatusConditions(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]], gBattlerPartyIndexes[gBattlerTarget], STATUS1_ANY, gBattlerTarget);
                gBattleMons[gBattlerTarget].hp = gBattleMons[gBattlerTarget].maxHP;
                SetMonData(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]], MON_DATA_HP, &gBattleMons[gBattlerTarget].hp);
            }
// heal ball end

// friend ball start
            else if (gLastUsedItem == ITEM_FRIEND_BALL)
            {
                u32 friendship = 200;
                SetMonData(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]], MON_DATA_FRIENDSHIP, &friendship);

            }
//friend ball end
        }

        else // mon may be caught, calculate shakes
        {
            u8 shakes;

            odds = Sqrt(Sqrt(16711680 / odds));
            odds = 1048560 / odds;

            for (shakes = 0; shakes < BALL_3_SHAKES_SUCCESS && Random() < odds; shakes++);

            if (gLastUsedItem == ITEM_MASTER_BALL)
                shakes = BALL_3_SHAKES_SUCCESS; // why calculate the shakes before that check?

            BtlController_EmitBallThrowAnim(B_COMM_TO_CONTROLLER, shakes);
            MarkBattlerForControllerExec(gActiveBattler);

            if (shakes == BALL_3_SHAKES_SUCCESS) // mon caught, copy of the code above
            {
                gBattlescriptCurrInstr = BattleScript_SuccessBallThrow;
                SetMonData(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]], MON_DATA_POKEBALL, &gLastUsedItem);

                if (CalculatePlayerPartyCount() == PARTY_SIZE)
                    gBattleCommunication[MULTISTRING_CHOOSER] = 0;
                else
                    gBattleCommunication[MULTISTRING_CHOOSER] = 1;

// heal ball start
                if (gLastUsedItem == ITEM_HEAL_BALL)
                {
                    MonRestorePP(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]]);
                    HealStatusConditions(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]], gBattlerPartyIndexes[gBattlerTarget], STATUS1_ANY, gBattlerTarget);
                    gBattleMons[gBattlerTarget].hp = gBattleMons[gBattlerTarget].maxHP;
                    SetMonData(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]], MON_DATA_HP, &gBattleMons[gBattlerTarget].hp);
                }
// heal ball end

// friend ball start
                else if (gLastUsedItem == ITEM_FRIEND_BALL)
                {
                    u32 friendship = 200;
                    SetMonData(&gEnemyParty[gBattlerPartyIndexes[gBattlerTarget]], MON_DATA_FRIENDSHIP, &friendship);

                }
// friend ball end

            }
            else // not caught
            {
                gBattleCommunication[MULTISTRING_CHOOSER] = shakes;
                gBattlescriptCurrInstr = BattleScript_ShakeBallThrow;
            }
        }
    }
}
```

__________

### src/item_use.c

> The code we are changing in this file will block the "GS Ball" from catching any pokemon except Celebi.

add the following BEFORE function `void ItemUseInBattle_PokeBall(u8 taskId)` (line 938)
```
static void Task_CloseGsBallMessage(u8 taskId)
{
    if (JOY_NEW(A_BUTTON | B_BUTTON))
    {
        CloseItemMessage(taskId);
    }
}

```

in function `void ItemUseInBattle_PokeBall(u8 taskId)` (now at line 946)  
replace the entire function with
```
{
    static const u8 sTextGsBallWontWork[] = _("The GS Ball won't work on that pokemon.");

    if (gSpecialVar_ItemId == ITEM_GS_BALL && gBattleMons[BATTLE_OPPOSITE(gBattlerAttacker)].species != SPECIES_CELEBI)
    {
        DisplayItemMessage(taskId, FONT_NORMAL, sTextGsBallWontWork, Task_CloseGsBallMessage);
        return;
    }

    if (IsPlayerPartyAndPokemonStorageFull() == FALSE) // have room for mon?
    {
        RemoveBagItem(gSpecialVar_ItemId, 1);
        if (CurrentBattlePyramidLocation() == PYRAMID_LOCATION_NONE)
            Task_FadeAndCloseBagMenu(taskId);
        else
            CloseBattlePyramidBag(taskId);
    }
    else if (CurrentBattlePyramidLocation() == PYRAMID_LOCATION_NONE)
    {
        DisplayItemMessage(taskId, FONT_NORMAL, gText_BoxFull, CloseItemMessage);
    }
    else
    {
        DisplayItemMessageInBattlePyramid(taskId, gText_BoxFull, Task_CloseBattlePyramidBagMessage);
    }
}
```


__________

### src/pokeball.c

near the top of the file, add after `#define GFX_TAG_PREMIER_BALL 55011`
```
#define GFX_TAG_HEAL_BALL    55012
#define GFX_TAG_DUSK_BALL    55013
#define GFX_TAG_QUICK_BALL   55014
#define GFX_TAG_PARK_BALL    55015
#define GFX_TAG_CHERISH_BALL 55016
#define GFX_TAG_DREAM_BALL   55017
#define GFX_TAG_BEAST_BALL   55018
#define GFX_TAG_LEVEL_BALL   55019 // also used by TAG_SMOKESCREEN (src/battle_anim_smokescreen.c)
#define GFX_TAG_LURE_BALL    55020
#define GFX_TAG_MOON_BALL    55021
#define GFX_TAG_FRIEND_BALL  55022
#define GFX_TAG_LOVE_BALL    55023
#define GFX_TAG_FAST_BALL    55024
#define GFX_TAG_HEAVY_BALL   55025
#define GFX_TAG_SPORT_BALL   55026
#define GFX_TAG_STRANGE_BALL 55027
#define GFX_TAG_GS_BALL      55028

```
__

in function `const struct CompressedSpriteSheet gBallSpriteSheets[POKEBALL_COUNT] =`  
add after `[BALL_PREMIER] = {gBallGfx_Premier, 384, GFX_TAG_PREMIER_BALL},`
```
    [BALL_HEAL]    = {gBallGfx_Heal,    384, GFX_TAG_HEAL_BALL},
    [BALL_DUSK]    = {gBallGfx_Dusk,    384, GFX_TAG_DUSK_BALL},
    [BALL_QUICK]   = {gBallGfx_Quick,   384, GFX_TAG_QUICK_BALL},
    [BALL_PARK]    = {gBallGfx_Park,    384, GFX_TAG_PARK_BALL},
    [BALL_CHERISH] = {gBallGfx_Cherish, 384, GFX_TAG_CHERISH_BALL},
    [BALL_DREAM]   = {gBallGfx_Dream,   384, GFX_TAG_DREAM_BALL},
    [BALL_BEAST]   = {gBallGfx_Beast,   384, GFX_TAG_BEAST_BALL},
    [BALL_LEVEL]   = {gBallGfx_Level,   384, GFX_TAG_LEVEL_BALL},
    [BALL_LURE]    = {gBallGfx_Lure,    384, GFX_TAG_LURE_BALL},
    [BALL_MOON]    = {gBallGfx_Moon,    384, GFX_TAG_MOON_BALL},
    [BALL_FRIEND]  = {gBallGfx_Friend,  384, GFX_TAG_FRIEND_BALL},
    [BALL_LOVE]    = {gBallGfx_Love,    384, GFX_TAG_LOVE_BALL},
    [BALL_FAST]    = {gBallGfx_Fast,    384, GFX_TAG_FAST_BALL},
    [BALL_HEAVY]   = {gBallGfx_Heavy,   384, GFX_TAG_HEAVY_BALL},
    [BALL_SPORT]   = {gBallGfx_Sport,   384, GFX_TAG_SPORT_BALL},
    [BALL_STRANGE] = {gBallGfx_Strange, 384, GFX_TAG_STRANGE_BALL},
    [BALL_GS]      = {gBallGfx_GS,      384, GFX_TAG_GS_BALL},
```
__

in function `const struct CompressedSpritePalette gBallSpritePalettes[POKEBALL_COUNT] =`  
add after `[BALL_PREMIER] = {gBallPal_Premier, GFX_TAG_PREMIER_BALL},`
```
    [BALL_HEAL]    = {gBallPal_Heal,    GFX_TAG_HEAL_BALL},
    [BALL_DUSK]    = {gBallPal_Dusk,    GFX_TAG_DUSK_BALL},
    [BALL_QUICK]   = {gBallPal_Quick,   GFX_TAG_QUICK_BALL},
    [BALL_PARK]    = {gBallPal_Park,    GFX_TAG_PARK_BALL},
    [BALL_CHERISH] = {gBallPal_Cherish, GFX_TAG_CHERISH_BALL},
    [BALL_DREAM]   = {gBallPal_Dream,   GFX_TAG_DREAM_BALL},
    [BALL_BEAST]   = {gBallPal_Beast,   GFX_TAG_BEAST_BALL},
    [BALL_LEVEL]   = {gBallPal_Level,   GFX_TAG_LEVEL_BALL},
    [BALL_LURE]    = {gBallPal_Lure,    GFX_TAG_LURE_BALL},
    [BALL_MOON]    = {gBallPal_Moon,    GFX_TAG_MOON_BALL},
    [BALL_FRIEND]  = {gBallPal_Friend,  GFX_TAG_FRIEND_BALL},
    [BALL_LOVE]    = {gBallPal_Love,    GFX_TAG_LOVE_BALL},
    [BALL_FAST]    = {gBallPal_Fast,    GFX_TAG_FAST_BALL},
    [BALL_HEAVY]   = {gBallPal_Heavy,   GFX_TAG_HEAVY_BALL},
    [BALL_SPORT]   = {gBallPal_Sport,   GFX_TAG_SPORT_BALL},
    [BALL_STRANGE] = {gBallPal_Strange, GFX_TAG_STRANGE_BALL},
    [BALL_GS]      = {gBallPal_GS,      GFX_TAG_GS_BALL},
```
__

in function `const struct SpriteTemplate gBallSpriteTemplates[POKEBALL_COUNT] =`  
add after section for `[BALL_PREMIER] =`
```
    [BALL_HEAL] =
    {
        .tileTag = GFX_TAG_HEAL_BALL,
        .paletteTag = GFX_TAG_HEAL_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_DUSK] =
    {
        .tileTag = GFX_TAG_DUSK_BALL,
        .paletteTag = GFX_TAG_DUSK_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_QUICK] =
    {
        .tileTag = GFX_TAG_QUICK_BALL,
        .paletteTag = GFX_TAG_QUICK_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_PARK] =
    {
        .tileTag = GFX_TAG_PARK_BALL,
        .paletteTag = GFX_TAG_PARK_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_CHERISH] =
    {
        .tileTag = GFX_TAG_CHERISH_BALL,
        .paletteTag = GFX_TAG_CHERISH_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_DREAM] =
    {
        .tileTag = GFX_TAG_DREAM_BALL,
        .paletteTag = GFX_TAG_DREAM_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_BEAST] =
    {
        .tileTag = GFX_TAG_BEAST_BALL,
        .paletteTag = GFX_TAG_BEAST_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_LEVEL] =
    {
        .tileTag = GFX_TAG_LEVEL_BALL,
        .paletteTag = GFX_TAG_LEVEL_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_LURE] =
    {
        .tileTag = GFX_TAG_LURE_BALL,
        .paletteTag = GFX_TAG_LURE_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_MOON] =
    {
        .tileTag = GFX_TAG_MOON_BALL,
        .paletteTag = GFX_TAG_MOON_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_FRIEND] =
    {
        .tileTag = GFX_TAG_FRIEND_BALL,
        .paletteTag = GFX_TAG_FRIEND_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_LOVE] =
    {
        .tileTag = GFX_TAG_LOVE_BALL,
        .paletteTag = GFX_TAG_LOVE_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_FAST] =
    {
        .tileTag = GFX_TAG_FAST_BALL,
        .paletteTag = GFX_TAG_FAST_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_HEAVY] =
    {
        .tileTag = GFX_TAG_HEAVY_BALL,
        .paletteTag = GFX_TAG_HEAVY_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_SPORT] =
    {
        .tileTag = GFX_TAG_SPORT_BALL,
        .paletteTag = GFX_TAG_SPORT_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_STRANGE] =
    {
        .tileTag = GFX_TAG_STRANGE_BALL,
        .paletteTag = GFX_TAG_STRANGE_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
    [BALL_GS] =
    {
        .tileTag = GFX_TAG_GS_BALL,
        .paletteTag = GFX_TAG_GS_BALL,
        .oam = &sBallOamData,
        .anims = sBallAnimSequences,
        .images = NULL,
        .affineAnims = sAffineAnim_BallRotate,
        .callback = SpriteCB_BallThrow,
    },
```
__________

### src/wild_encounter.c

add just before function `void FishingWildEncounter(u8 rod)`
```
EWRAM_DATA bool8 gIsFishingEncounter = 0;

```

then in function `void FishingWildEncounter(u8 rod)`  
add after `u16 species;`
```
    gIsFishingEncounter = TRUE;
```


__________

end of guide

Before you run the `make` command to compile your rom, run a `make clean` first to make sure there's no errors with the newly added graphics files.

__________

other examples of effects:

[Thief Ball guide](https://github.com/pret/pokeemerald/wiki/Add-Thief-Ball)  
Adds the Thief Ball from the first Pokemon Movie in place of Premier Ball, letting you steal trainers' Pokemon

[Shining Ball guide](https://github.com/pret/pokeemerald/wiki/Shining-Ball-%E2%80%90-a-ball-to-capture-a-pokemon-and-make-it-shiny)  
Adds a "Shining Ball" that 100% captures a wild/scripted pokemon and makes it shiny

__

Beast Ball catches Johto Beasts  
place just after the first Safari Ball catch rate section `catchRate = gSpeciesInfo[gBattleMons[gBattlerTarget].species].catchRate;`
```
        if (gLastUsedItem == ITEM_BEAST_BALL)
        {
            switch (gBattleMons[gBattlerTarget].species)
            {
                case SPECIES_RAIKOU:
                case SPECIES_ENTEI:
                case SPECIES_SUICUNE:
                    catchRate = (gSpeciesInfo[gBattleMons[gBattlerTarget].species].catchRate * 30);
		                ballMultiplier = 15;
                    break;

                    default:
                        ballMultiplier = 1;
                    break;
            }
        }
```
__

Johto balls from [pokehns-expansion](https://github.com/PokemonHnS-Development/pokehns-expansion)
```
            case ITEM_LOVE_BALL:
                if (IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_FAIRY) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_PSYCHIC ))
                    ballMultiplier = 40;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_LURE_BALL:
                if (IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_WATER) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_DRAGON))
                    ballMultiplier = 40;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_FRIEND_BALL:
                if (IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_BUG) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_GRASS))
                    ballMultiplier = 40;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_HEAVY_BALL:
                if (IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_ROCK) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_GROUND) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_STEEL))
                    ballMultiplier = 40;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_MOON_BALL:
                if (IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_DARK) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_GHOST)|| IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_POISON))
                    ballMultiplier = 40;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_FAST_BALL:
                if (IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_ELECTRIC) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_FIGHTING) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_FIRE) )
                    ballMultiplier = 40;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_LEVEL_BALL:
                if (IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_NORMAL) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_FLYING) || IS_BATTLER_OF_TYPE(gBattlerTarget, TYPE_ICE))
                    ballMultiplier = 40;
                else
                    ballMultiplier = 10;
                break;
            case ITEM_GS_BALL:
                ballMultiplier = 255;
                break;
```
