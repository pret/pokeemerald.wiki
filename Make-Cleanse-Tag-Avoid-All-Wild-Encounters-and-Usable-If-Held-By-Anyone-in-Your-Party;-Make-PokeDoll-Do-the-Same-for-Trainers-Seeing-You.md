by devolov

The current cleanse tag brings the encounter rate down by 1/3 and must be held by the first Pokemon in the party.
Changing `ApplyCleanseTagEncounterRateMod` in `wild_encoutner.c` will make it block all wild battles if any Pokemon in the party is holding:

```diff
static void ApplyCleanseTagEncounterRateMod(u32 *encRate)
{
-    if (GetMonData(&gPlayerParty[0], MON_DATA_HELD_ITEM) == ITEM_CLEANSE_TAG)
-        *encRate = *encRate * 2 / 3;
    int i;
    for (i = 0; i < PARTY_SIZE; i++){
        if (GetMonData(&gPlayerParty[i], MON_DATA_HELD_ITEM) == ITEM_CLEANSE_TAG){
            *encRate = 0;
            break;
        }
    }
}
```

Then, you can add it to your PC for a new game in `player_pc.c`:

``` diff
static const struct ItemSlot sNewGamePCItems[] =
{
    { ITEM_POTION, 1 },
+    {ITEM_CLEANSE_TAG, 1},
    { ITEM_NONE, 0 }
};
```

Also, I changed the Pokedoll to also be a held item that avoids trainers seeing you.
In `trainer_see.c`:

```diff
static u8 GetTrainerApproachDistanceWest(struct ObjectEvent *trainerObj, s16 range, s16 x, s16 y);
static u8 GetTrainerApproachDistanceEast(struct ObjectEvent *trainerObj, s16 range, s16 x, s16 y);

+static bool8 ignoreIfPokeDoll(void);
static bool8 TrainerSeeIdle(u8 taskId, struct Task *task, struct ObjectEvent *trainerObj);
static bool8 TrainerExclamationMark(u8 taskId, struct Task *task, struct ObjectEvent *trainerObj);
static bool8 WaitTrainerExclamationMark(u8 taskId, struct Task *task, struct ObjectEvent *trainerObj);
```

```diff
    .affineAnims = gDummySpriteAffineAnimTable,
    .callback = SpriteCB_TrainerIcons
};


+static bool8 ignoreIfPokeDoll(void)
+{
+    int i;
+    for (i = 0; i < PARTY_SIZE; i++){
+        if (GetMonData(&gPlayerParty[i], MON_DATA_HELD_ITEM) == ITEM_POKE_DOLL){
+            return TRUE;
+        }
+    }
+    return FALSE;
+}

// code
bool8 CheckForTrainersWantingBattle(void)
{
    u8 i;

+    if (ignoreIfPokeDoll())
        return FALSE;
    gNoOfApproachingTrainers = 0;
    gApproachingTrainerId = 0;

    for (i = 0; i < OBJECT_EVENTS_COUNT; i++)
    {
        u8 numTrainers;
```
In `item_descriptions.h`, I changed its text to:
```
static const u8 sPokeDollDesc[] = _(
    "Hold to avoid\n"
    "trainers. Use to\n"
    "flee a wild battle.");
```


