### credit:
graphics from pokeemerald-expansion by [RHH](https://github.com/rh-hideout/pokeemerald-expansion/)  
code from Pokemon R.O.W.E. by [BelialClover](https://github.com/BelialClover/PokemonROWE)

This guide adds a working Shiny Charm item to your hack. It grants extra "rolls" (personality value checks) when the game generates a Pokémon, with the amount of extra rolls configurable by a `#define`.



This code also adds an optional `SHINY_ODDS` change to bring it up to current Gen 9 odds of 1 in 4096 that can be used in tandem with the Shiny Charm.

By default, this code will add 2 extra rolls and keep the shiny odds as 1 in 8192  
All configurable options are located in `include/config.h`

details of Shiny Charm: [source](https://bulbapedia.bulbagarden.net/wiki/Shiny_Charm)
```
Effect

If the Shiny Charm is in the player's Bag, it increases the chance of encountering Shiny Pokémon by generating additional personality values to attempt to find one that is Shiny.

This stacks with most other modifiers which increase the Shiny encounter rate, such as the Masuda method.

It has no effect on Pokémon obtained via NPCs from in-game trades, gifts, or from Event Pokémon obtained via Mystery Gift.
Generation V

The Shiny Charm works both in the wild (including static encounters, such as Legendary Pokémon[1]) and via breeding. It generates two extra personality values, effectively resulting in a tripled chance to find Shiny Pokémon compared to the base chance; from 1/8192 to approximately 3/8192 (roughly 1/2731).
Generation VI to VII

Starting in Generation VI, the base encounter rate for Shiny Pokémon was increased from 1/8192 to 1/4096. As such, the Shiny Charm's two extra rerolls now increase the chance of encountering a Shiny Pokémon from 1/4096 to approximately 3/4096 (roughly 1/1365). 
```

> For this guide, we will replace the unused item `ITEM_034`. If you have already added items and used this number, change it to another unused item.
__________

### How To Use

pull from the branch or add manually using the guide below

```
git remote add tenaya15 https://github.com/tenaya15/tenaya15emerald.git
git pull tenaya15 add_shiny_charm
```

[compare](https://github.com/pret/pokeemerald/compare/master...tenaya15:tenaya15emerald:add_shiny_charm)

__________

first, extract the graphics folder from the zip and copy it to your decomp

[shiny_charm_graphics.zip](https://github.com/user-attachments/files/35297206/shiny_charm_graphics.zip)


__________

### include/constants/items.h

if using latest pret code that uses `enum` for items:  
replace `ITEM_034,` (line 65) with  
```
    ITEM_SHINY_CHARM,
```

OR  
if using older pret code that still uses `#define` for items

replace `#define ITEM_034 52` with
```
#define ITEM_SHINY_CHARM 52
```
__________

### include/constants/pokemon.h

> this change gives an option to increase the `SHINY_ODDS` to those in current games (1 in 4096)

delete line `#define SHINY_ODDS 8 // Actual probability is SHINY_ODDS/65536`  
(line 94)  
and replace with
```
// Actual probability is SHINY_ODDS/65536
#ifdef SHINY_ODDS_CURRENT_GEN
    #define SHINY_ODDS 16 // 1 in 4096
#else
    #define SHINY_ODDS 8  // (1 in 8192)
#endif

```

__________

### include/config.h

add to the end of file, before `#endif // GUARD_CONFIG_H`
```

// Shiny Odds
// uncomment to change SHINY_ODDS to current Gen odds (1 in 4096) rather than vanilla (1 in 8192)
//#define SHINY_ODDS_CURRENT_GEN

// Shiny Charm
// The amount of additional Shiny rolls if the player has the Shiny Charm. Set it to 0 to disable the Shiny Charm's effects.
// examples:
// 2 = 3 in 8192 / 1 in 2731 chance; Black2/White2 default
// 7 = 8 in 8192 / 1 in 1024 chance
#define SHINY_CHARM_ADDITIONAL_ROLLS   2

```
__________

### include/graphics.h

add to end of file, before `#endif //GUARD_GRAPHICS_H`
```

extern const u32 gItemIcon_ShinyCharm[];
extern const u32 gItemIconPalette_ShinyCharm[];

```
__________

### src/data/graphics/items.h

if using latest pret code that uses `enum` for items:  
add to end of file
```

// Shiny Charm
const u32 gItemIcon_ShinyCharm[] = INCGFX_U32("graphics/items/icons/shiny_charm.png", ".4bpp.lz");
const u32 gItemIconPalette_ShinyCharm[] = INCGFX_U32("graphics/items/icon_palettes/shiny_charm.pal", ".gbapal.lz");

```

OR
if using older pret code that still uses `#define` for items  
add to end of file
```

// Shiny Charm
const u32 gItemIcon_ShinyCharm[] = INCBIN_U32("graphics/items/icons/shiny_charm.4bpp.lz");
const u32 gItemIconPalette_Shiny_Charm[] = INCBIN_U32("graphics/items/icon_palettes/shiny_charm.gbapal.lz");

```
__________

### src/data/text/item_descriptions.h

add to end of file
```

static const u8 sShinyCharmDesc[] = _(
	"Increases the\n"
    "chance of finding\n"
    "Shiny POKéMON.");

```
__________

### src/data/item_icon_table.h

replace `[ITEM_034] = {gItemIcon_QuestionMark, gItemIconPalette_QuestionMark},`  
(line 59)  
with
```
	[ITEM_SHINY_CHARM] = {gItemIcon_ShinyCharm, gItemIconPalette_ShinyCharm},
```
__________

### src/data/items.h

delete the entire section for `[ITEM_034]` (all lines including the opening `{` and closing `},`  
(lines 682 to 691)  
and add
```
    [ITEM_SHINY_CHARM] =
    {
        .name = _("SHINY CHARM"),
        .itemId = ITEM_SHINY_CHARM,
        .price = 0,
        .description = sShinyCharmDesc,
        .importance = 1,
        .pocket = POCKET_KEY_ITEMS,
        .type = ITEM_USE_BAG_MENU,
        .fieldUseFunc = ItemUseOutOfBattle_CannotUse,
    },
```
__________

### src/pokemon.c

at top of file after the last `#include` line (line 49)  
add
```
#include "config.h"

```
__

**this section shows what edits to make and where. If you would rather just copy&paste, see further down and copy the whole function.**

> Note: line numbers mentioned assume you have made no changes to the file; if you have edited it previously, adjust the line numbers and take care adding this code to your already-present code.

in function `void CreateBoxMon(struct BoxPokemon *boxMon, u16 species, u8 level, u8 fixedIV, u8 hasFixedPersonality, u32 fixedPersonality, u8 otIdType, u32 fixedOtId)`  
(line 2206)  

a few lines underneath the function header  
add after `u16 checksum;` (line 2211)
```
    u32 shinyValue;
```
__

move line (now 2221)
```
    SetBoxMonData(boxMon, MON_DATA_PERSONALITY, &personality);
```
to BEFORE `SetBoxMonData(boxMon, MON_DATA_OT_ID, &value);` (now line 2245)
__

in the `else //Player is the OT` section

add after `| (gSaveBlock2Ptr->playerTrainerId[3] << 24);` (line 2241)

```

        if (CheckBagHasItem(ITEM_SHINY_CHARM, 1))
        {
            u32 shinyValue;
            u32 rolls = 0;
            do
            {
                personality = Random32();
                shinyValue = HIHALF(value) ^ LOHALF(value) ^ HIHALF(personality) ^ LOHALF(personality);
                rolls++;
            } while (shinyValue >= SHINY_ODDS && rolls < SHINY_CHARM_ADDITIONAL_ROLLS);
        }
```

__________

The entire function for `CreateBoxMon` should now be:
```
void CreateBoxMon(struct BoxPokemon *boxMon, u16 species, u8 level, u8 fixedIV, u8 hasFixedPersonality, u32 fixedPersonality, u8 otIdType, u32 fixedOtId)
{
    u8 speciesName[POKEMON_NAME_LENGTH + 1];
    u32 personality;
    u32 value;
    u16 checksum;
    u32 shinyValue;

    ZeroBoxMonData(boxMon);

    if (hasFixedPersonality)
        personality = fixedPersonality;
    else
        personality = Random32();

    // Determine original trainer ID
    if (otIdType == OT_ID_RANDOM_NO_SHINY)
    {
        u32 shinyValue;
        do
        {
            // Choose random OT IDs until one that results in a non-shiny Pokémon
            value = Random32();
            shinyValue = GET_SHINY_VALUE(value, personality);
        } while (shinyValue < SHINY_ODDS);
    }
    else if (otIdType == OT_ID_PRESET)
    {
        value = fixedOtId;
    }
    else // Player is the OT
    {
        value = gSaveBlock2Ptr->playerTrainerId[0]
              | (gSaveBlock2Ptr->playerTrainerId[1] << 8)
              | (gSaveBlock2Ptr->playerTrainerId[2] << 16)
              | (gSaveBlock2Ptr->playerTrainerId[3] << 24);

            if (CheckBagHasItem(ITEM_SHINY_CHARM, 1))
            {
                u32 shinyValue;
                u32 rolls = 0;
                do
                {
                    personality = Random32();
                    shinyValue = HIHALF(value) ^ LOHALF(value) ^ HIHALF(personality) ^ LOHALF(personality);
                    rolls++;
                } while (shinyValue >= SHINY_ODDS && rolls < SHINY_CHARM_ADDITIONAL_ROLLS);
            }
    }

    SetBoxMonData(boxMon, MON_DATA_PERSONALITY, &personality);
    SetBoxMonData(boxMon, MON_DATA_OT_ID, &value);

    checksum = CalculateBoxMonChecksum(boxMon);
    SetBoxMonData(boxMon, MON_DATA_CHECKSUM, &checksum);
    EncryptBoxMon(boxMon);
    GetSpeciesName(speciesName, species);
    SetBoxMonData(boxMon, MON_DATA_NICKNAME, speciesName);
    SetBoxMonData(boxMon, MON_DATA_LANGUAGE, &gGameLanguage);
    SetBoxMonData(boxMon, MON_DATA_OT_NAME, gSaveBlock2Ptr->playerName);
    SetBoxMonData(boxMon, MON_DATA_SPECIES, &species);
    SetBoxMonData(boxMon, MON_DATA_EXP, &gExperienceTables[gSpeciesInfo[species].growthRate][level]);
    SetBoxMonData(boxMon, MON_DATA_FRIENDSHIP, &gSpeciesInfo[species].friendship);
    value = GetCurrentRegionMapSectionId();
    SetBoxMonData(boxMon, MON_DATA_MET_LOCATION, &value);
    SetBoxMonData(boxMon, MON_DATA_MET_LEVEL, &level);
    SetBoxMonData(boxMon, MON_DATA_MET_GAME, &gGameVersion);
    value = ITEM_POKE_BALL;
    SetBoxMonData(boxMon, MON_DATA_POKEBALL, &value);
    SetBoxMonData(boxMon, MON_DATA_OT_GENDER, &gSaveBlock2Ptr->playerGender);

    if (fixedIV < USE_RANDOM_IVS)
    {
        SetBoxMonData(boxMon, MON_DATA_HP_IV, &fixedIV);
        SetBoxMonData(boxMon, MON_DATA_ATK_IV, &fixedIV);
        SetBoxMonData(boxMon, MON_DATA_DEF_IV, &fixedIV);
        SetBoxMonData(boxMon, MON_DATA_SPEED_IV, &fixedIV);
        SetBoxMonData(boxMon, MON_DATA_SPATK_IV, &fixedIV);
        SetBoxMonData(boxMon, MON_DATA_SPDEF_IV, &fixedIV);
    }
    else
    {
        u32 iv;
        value = Random();

        iv = value & MAX_IV_MASK;
        SetBoxMonData(boxMon, MON_DATA_HP_IV, &iv);
        iv = (value & (MAX_IV_MASK << 5)) >> 5;
        SetBoxMonData(boxMon, MON_DATA_ATK_IV, &iv);
        iv = (value & (MAX_IV_MASK << 10)) >> 10;
        SetBoxMonData(boxMon, MON_DATA_DEF_IV, &iv);

        value = Random();

        iv = value & MAX_IV_MASK;
        SetBoxMonData(boxMon, MON_DATA_SPEED_IV, &iv);
        iv = (value & (MAX_IV_MASK << 5)) >> 5;
        SetBoxMonData(boxMon, MON_DATA_SPATK_IV, &iv);
        iv = (value & (MAX_IV_MASK << 10)) >> 10;
        SetBoxMonData(boxMon, MON_DATA_SPDEF_IV, &iv);
    }

    if (gSpeciesInfo[species].abilities[1])
    {
        value = personality & 1;
        SetBoxMonData(boxMon, MON_DATA_ABILITY_NUM, &value);
    }

    GiveBoxMonInitialMoveset(boxMon);
}
```

