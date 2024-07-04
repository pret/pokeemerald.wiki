**Credits:** Yak Attack, Kurausukun, Zatsu

In this guide, we will demonstrate how to modify the Move Relearner in Pokémon Emerald to teach egg moves instead of level-up moves. By setting a specific flag before executing the special command, we can temporarily alter the Move Relearner's functionality. This modification will allow egg moves to be taught to all Pokémon within the same evolution family, not just the base form. For instance, Charmander's egg moves can also be taught to Charmeleon and Charizard. Let's get started!

## Contents

1. [Rename unused flag](#1-rename-unused-flag)
2. [Change static function and GetEggMoves](#2-change-static-function-and-geteggmoves)
3. [Declare GetEggMoves](#3-declare-geteggmoves)
4. [Edit move learner functionality](#4-edit-move-learner-functionality)


***

## 1. Rename unused flag

Edit `include/constants/flags.h`:

```diff
 #define FLAG_TEMP_1F     (TEMP_FLAGS_START + 0x1F)
 #define TEMP_FLAGS_END   FLAG_TEMP_1F
 #define NUM_TEMP_FLAGS   (TEMP_FLAGS_END - TEMP_FLAGS_START + 1)

-#define FLAG_UNUSED_0x020    0x20 // Unused Flag
+#define FLAG_EGG_MOVES_TUTOR 0x20 // Enable egg moves tutor
 #define FLAG_UNUSED_0x021    0x21 // Unused Flag
 #define FLAG_UNUSED_0x022    0x22 // Unused Flag
```
Naturally, you can use any flag you want here. Just make sure it's unused and you're good to go.

***

## 2. Change static function and GetEggMoves

We want to use `GetEggMoves` in an upcoming step, but the function is a static one. This means it's only accessible within the file it's defined in (`src/daycare.c`). We'll remove the static part so that it can be used anywhere, and also adjust a line of code.

Edit `src/daycare.c`:

```diff
 // Counts the number of egg moves a Pokémon learns and stores the moves in
 // the given array.
-static u8 GetEggMoves(struct Pokemon *pokemon, u16 *eggMoves)
+u8 GetEggMoves(struct Pokemon *pokemon, u16 *eggMoves)
 {
     u16 eggMoveIdx;
     u16 numEggMoves;
     u16 species;
     u16 i;

     numEggMoves = 0;
     eggMoveIdx = 0;
-    species = GetMonData(pokemon, MON_DATA_SPECIES);
+    species = GetEggSpecies(GetMonData(pokemon, MON_DATA_SPECIES));
     for (i = 0; i < ARRAY_COUNT(gEggMoves) - 1; i++)
```
We have now made it so that `species` looks at the evolutionary family as a whole, rather than individual Pokémon.

***

## 3. Declare GetEggMoves

Since we've just removed the `static` part from `GetEggMoves` in the previous step, we now need to declare this function in the appropriate header file.

Edit `include/daycare.h`:

```diff
 void ShowDaycareLevelMenu(void);
 void ChooseSendDaycareMon(void);
+u8 GetEggMoves(struct Pokemon *pokemon, u16 *eggMoves);

 #endif // GUARD_DAYCARE_H
```

***

## 4. Edit move learner functionality

To enable the use of `GetEggMoves` within `src/move_relearner.c`, we have to include the relevant header file somewhere at the top of `src/move_relearner.c`.

Edit `src/move_relearner.c`:

```diff
 #include "constants/rgb.h"
 #include "constants/songs.h"
+#include "daycare.h"

 /*
  * Move relearner state machine
```
We will also create an if/else statement that uses our renamed flag. If the flag is **set**, `GetEggMoves` is used to obtain the list of egg moves. If the flag is **cleared**, we stick to the original line that uses `GetMoveRelearnerMoves`.

```diff
 static void CreateLearnableMovesList(void)
 {
     s32 i;
     u8 nickname[POKEMON_NAME_LENGTH + 1];

-    sMoveRelearnerStruct->numMenuChoices = GetMoveRelearnerMoves(&gPlayerParty[sMoveRelearnerStruct->partyMon], sMoveRelearnerStruct->movesToLearn);
+    if (FlagGet(FLAG_EGG_MOVES_TUTOR))
+        sMoveRelearnerStruct->numMenuChoices = GetEggMoves(&gPlayerParty[sMoveRelearnerStruct->partyMon], sMoveRelearnerStruct->movesToLearn);
+    else
+        sMoveRelearnerStruct->numMenuChoices = GetMoveRelearnerMoves(&gPlayerParty[sMoveRelearnerStruct->partyMon], sMoveRelearnerStruct->movesToLearn);

     for (i = 0; i < sMoveRelearnerStruct->numMenuChoices; i++)
```
***

To enable this functionality in-game, simply use `setflag FLAG_EGG_MOVES_TUTOR` before the relevant `special` commands are used. Naturally, make sure to use `clearflag FLAG_EGG_MOVES_TUTOR` before the end of any move relearner scripts.

And that's it! Happy move learning.