## Make Norman's Slaking Have Ability Intimidate
In `species_info.h`:
```diff
    [SPECIES_SLAKOTH] =
    {
        .baseHP        = 60,
        .baseAttack    = 60,
        .baseDefense   = 60,
        .baseSpeed     = 30,
        .baseSpAttack  = 35,
        .baseSpDefense = 35,
        .type1 = TYPE_NORMAL,
        .type2 = TYPE_NORMAL,
        .catchRate = 255,
        .expYield = 83,
        .evYield_HP        = 1,
        .evYield_Attack    = 0,
        .evYield_Defense   = 0,
        .evYield_Speed     = 0,
        .evYield_SpAttack  = 0,
        .evYield_SpDefense = 0,
        .itemCommon = ITEM_NONE,
        .itemRare   = ITEM_NONE,
        .genderRatio = PERCENT_FEMALE(50),
        .eggCycles = 15,
        .friendship = 70,
        .growthRate = GROWTH_SLOW,
        .eggGroup1 = EGG_GROUP_FIELD,
        .eggGroup2 = EGG_GROUP_FIELD,
-       .abilities = {ABILITY_TRUANT, ABILITY_NONE},
+       .abilities = {ABILITY_TRUANT, ABILITY_INTIMIDATE},
        .safariZoneFleeRate = 0,
        .bodyColor = BODY_COLOR_BROWN,
        .noFlip = FALSE,
    },
```

In `CreateNPCTrainerParty` in `battle_main.c`:

```diff
static u8 CreateNPCTrainerParty(struct Pokemon *party, u16 trainerNum, bool8 firstTrainer)
{
    u32 nameHash = 0;
    u32 personalityValue;
    u8 fixedIV;
    s32 i, j;
    u8 monsCount;
    u32 fixedOTID;
    u8 otGender;
+   const u8 abilityIfNormansSlaking = 1;

    if (trainerNum == TRAINER_SECRET_BASE)
        return 0;
...
            case F_TRAINER_PARTY_CUSTOM_MOVESET | F_TRAINER_PARTY_HELD_ITEM:
            {
                const struct TrainerMonItemCustomMoves *partyData = gTrainers[trainerNum].party.ItemCustomMoves;

                for (j = 0; gSpeciesNames[partyData[i].species][j] != EOS; j++)
                    nameHash += gSpeciesNames[partyData[i].species][j];

                personalityValue += nameHash << 8;
                fixedIV = partyData[i].iv * MAX_PER_STAT_IVS / 255;
                CreateMon(&party[i], partyData[i].species, partyData[i].lvl, fixedIV, TRUE, personalityValue, OT_ID_PRESET, fixedOTID);
                SetMonData(&party[i], MON_DATA_OT_GENDER, &otGender);
                SetMonData(&party[i], MON_DATA_OT_NAME, gTrainers[trainerNum].trainerName);
+               if (partyData[i].species == SPECIES_SLAKING && gTrainers[trainerNum].trainerPic == TRAINER_PIC_LEADER_NORMAN 
+               && gTrainers[trainerNum].trainerClass == TRAINER_CLASS_LEADER)  //Set Norman's Slaking to have intimidate
+                   SetMonData(&party[i], MON_DATA_ABILITY_NUM, &abilityIfNormansSlaking);
                
                SetMonData(&party[i], MON_DATA_HELD_ITEM, &partyData[i].heldItem);

                for (j = 0; j < MAX_MON_MOVES; j++)
```

## Make No Other Slaking Be Able to Have Intimidate

In `CreateBoxMon` in `pokemon.c`:

```diff
-   if (gSpeciesInfo[species].abilities[1])
+   if (gSpeciesInfo[species].abilities[1]  && species != SPECIES_SLAKING)
+   // Ignoring Slaking b/c it's set to get intimidate with Norman.
    {
        value = personality & 1;
        SetBoxMonData(boxMon, MON_DATA_ABILITY_NUM, &value);
    }
```
![68747470733a2f2f692e696d6775722e636f6d2f796d52596976652e706e67](https://user-images.githubusercontent.com/36523934/229356297-3f4f5299-5a4f-4ffd-a140-a4e799889005.png)
