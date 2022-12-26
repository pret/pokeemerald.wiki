By devolov

**Goal:** Make it so all HMs can be used without a Pokemon knowing them.  
If a Pokemon in your party knows the move, then the game will behave as normal.  
If not, then the game will check if the player has that HM in their item pocket. If so, it'll pretend the first Pokemon in your party does and continue.    

**Warning:** Not tested on all HMs.
I tested cut, rock smash, and surf. the rest follow the similar logic. If you find a bug, please update the Wiki and message me in Discord (devolov#4853).


![pokeemerald_modern-4](https://user-images.githubusercontent.com/36523934/209584693-6b9bc673-2d8d-47c2-8301-a47c6c45927e.png)
![pokeemerald_modern-5](https://user-images.githubusercontent.com/36523934/209584699-f53c65f8-f97c-4060-9bb6-38312426bdb9.png)
![pokeemerald_modern-6](https://user-images.githubusercontent.com/36523934/209584700-d73253c0-0951-4776-91d5-e6430790d5a7.png)
![pokeemerald_modern-7](https://user-images.githubusercontent.com/36523934/209584704-3dd1ef31-315e-4d2e-b459-fa9c90d1d31c.png)
![pokeemerald_modern-8](https://user-images.githubusercontent.com/36523934/209584711-d7588763-be93-4220-aaf8-42dadd686d43.png)


```diff
--------------------- data/scripts/field_move_scripts.inc ---------------------
index d87f36e2e..b7c1706ca 100644
@@ -1,11 +1,12 @@
 @ Interact with cuttable tree
 EventScript_CutTree::
 	lockall
 	checkpartymove MOVE_CUT
-	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_CheckTreeCantCut
+	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_CutWithoutPokemon
 	setfieldeffectargument 0, VAR_RESULT
 	bufferpartymonnick STR_VAR_1, VAR_RESULT
+EventScript_CutTreeContinue::
 	buffermovename STR_VAR_2, MOVE_CUT
 	msgbox Text_WantToCut, MSGBOX_YESNO
 	goto_if_eq VAR_RESULT, NO, EventScript_CancelCut
 	msgbox Text_MonUsedFieldMove, MSGBOX_DEFAULT
@@ -14,8 +15,16 @@ EventScript_CutTree::
 	waitstate
 	goto EventScript_CutTreeDown
 	end
 
+EventScript_CutWithoutPokemon::
+	checkitem ITEM_HM01_CUT
+	goto_if_eq VAR_RESULT, FALSE, EventScript_CheckTreeCantCut
+	setfieldeffectargument 0, 0
+	bufferpartymonnick STR_VAR_1, 0
+	goto EventScript_CutTreeContinue
+	end
+
 @ Use cut from party menu
 EventScript_UseCut::
 	lockall
 	dofieldeffect FLDEFF_USE_CUT_ON_TREE
@@ -59,11 +68,12 @@ Text_CantCut:
 @ Interact with smashable rock
 EventScript_RockSmash::
 	lockall
 	checkpartymove MOVE_ROCK_SMASH
-	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_CantSmashRock
+	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_RockSmashWithoutPokemon
 	setfieldeffectargument 0, VAR_RESULT
 	bufferpartymonnick STR_VAR_1, VAR_RESULT
+EventScript_RockSmashContinue::
 	buffermovename STR_VAR_2, MOVE_ROCK_SMASH
 	msgbox Text_WantToSmash, MSGBOX_YESNO
 	goto_if_eq VAR_RESULT, NO, EventScript_CancelSmash
 	msgbox Text_MonUsedFieldMove, MSGBOX_DEFAULT
@@ -72,8 +82,16 @@ EventScript_RockSmash::
 	waitstate
 	goto EventScript_SmashRock
 	end
 
+EventScript_RockSmashWithoutPokemon::
+	checkitem ITEM_HM06_ROCK_SMASH
+	goto_if_eq VAR_RESULT, FALSE, EventScript_CantSmashRock
+	setfieldeffectargument 0, 0
+	bufferpartymonnick STR_VAR_1, 0
+	goto EventScript_RockSmashContinue
+	end
+
 @ Use rock smash from party menu
 EventScript_UseRockSmash::
 	lockall
 	dofieldeffect FLDEFF_USE_ROCK_SMASH
@@ -122,18 +140,26 @@ Text_CantSmash:
 EventScript_StrengthBoulder::
 	lockall
 	goto_if_set FLAG_SYS_USE_STRENGTH, EventScript_CheckActivatedBoulder
 	checkpartymove MOVE_STRENGTH
-	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_CantStrength
+	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_StrengthWithoutPokemon
 	setfieldeffectargument 0, VAR_RESULT
+EventScript_StrengthContinue::
 	msgbox Text_WantToStrength, MSGBOX_YESNO
 	goto_if_eq VAR_RESULT, NO, EventScript_CancelStrength
 	closemessage
 	dofieldeffect FLDEFF_USE_STRENGTH
 	waitstate
 	goto EventScript_ActivateStrength
 	end
 
+EventScript_StrengthWithoutPokemon::
+	checkitem ITEM_HM04_STRENGTH
+	goto_if_eq VAR_RESULT, FALSE, EventScript_CantStrength
+	setfieldeffectargument 0, 0
+	goto EventScript_StrengthContinue
+	end
+
 EventScript_UseStrength::
 	lockall
 	dofieldeffect FLDEFF_USE_STRENGTH
 	waitstate
@@ -181,17 +207,27 @@ Text_StrengthActivated:
 
 EventScript_UseWaterfall::
 	lockall
 	checkpartymove MOVE_WATERFALL
-	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_CantWaterfall
+	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_WaterfallWithoutPokemon
 	bufferpartymonnick STR_VAR_1, VAR_RESULT
 	setfieldeffectargument 0, VAR_RESULT
+EventScript_WaterfallContinue::
 	msgbox Text_WantToWaterfall, MSGBOX_YESNO
 	goto_if_eq VAR_RESULT, NO, EventScript_EndWaterfall
 	msgbox Text_MonUsedWaterfall, MSGBOX_DEFAULT
 	dofieldeffect FLDEFF_USE_WATERFALL
 	goto EventScript_EndWaterfall
 
+EventScript_WaterfallWithoutPokemon::
+	checkitem ITEM_HM07_WATERFALL
+	goto_if_eq VAR_RESULT, FALSE, EventScript_CantWaterfall
+	bufferpartymonnick STR_VAR_1, 0
+	setfieldeffectargument 0, 0
+	goto EventScript_WaterfallContinue
+	end
+
+
 EventScript_CannotUseWaterfall::
 	lockall
 
 EventScript_CantWaterfall::
@@ -214,19 +250,28 @@ Text_MonUsedWaterfall:
 
 EventScript_UseDive::
 	lockall
 	checkpartymove MOVE_DIVE
-	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_CantDive
+	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_DiveWithoutPokemon
 	bufferpartymonnick STR_VAR_1, VAR_RESULT
 	setfieldeffectargument 0, VAR_RESULT
+EventScript_DiveContinue::
 	setfieldeffectargument 1, 1
 	msgbox Text_WantToDive, MSGBOX_YESNO
 	goto_if_eq VAR_RESULT, NO, EventScript_EndDive
 	msgbox Text_MonUsedDive, MSGBOX_DEFAULT
 	dofieldeffect FLDEFF_USE_DIVE
 	goto EventScript_EndDive
 	end
 
+EventScript_DiveWithoutPokemon::
+	checkitem ITEM_HM08_DIVE
+	goto_if_eq VAR_RESULT, FALSE, EventScript_CantDive
+	bufferpartymonnick STR_VAR_1, 0
+	setfieldeffectargument 0, 0
+	goto EventScript_DiveContinue
+	end
+
 EventScript_CantDive::
 	msgbox Text_CantDive, MSGBOX_DEFAULT
 	releaseall
 	end
@@ -237,19 +282,29 @@ EventScript_EndDive::
 
 EventScript_UseDiveUnderwater::
 	lockall
 	checkpartymove MOVE_DIVE
-	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_CantSurface
+	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_DiveUnderwaterWithoutPokemon
 	bufferpartymonnick STR_VAR_1, VAR_RESULT
 	setfieldeffectargument 0, VAR_RESULT
+EventScript_DiveUnderwaterContinue::
 	setfieldeffectargument 1, 1
 	msgbox Text_WantToSurface, MSGBOX_YESNO
 	goto_if_eq VAR_RESULT, NO, EventScript_EndSurface
 	msgbox Text_MonUsedDive, MSGBOX_DEFAULT
 	dofieldeffect FLDEFF_USE_DIVE
 	goto EventScript_EndSurface
 	end
 
+EventScript_DiveUnderwaterWithoutPokemon::
+	checkitem ITEM_HM08_DIVE
+	goto_if_eq VAR_RESULT, FALSE, EventScript_CantSurface
+	bufferpartymonnick STR_VAR_1, 0
+	setfieldeffectargument 0, 0
+	goto EventScript_DiveContinue
+	end
+
+
 EventScript_CantSurface::
 	lockall
 	msgbox Text_CantSurface, MSGBOX_DEFAULT
 	goto EventScript_EndSurface

------------------------- data/scripts/secret_base.inc -------------------------
index 918a9d630..5a9113dbb 100644
@@ -28,8 +28,11 @@ SecretBase_EventScript_CheckEntrance::
 	special GetSecretBaseTypeInFrontOfPlayer
 	special CheckPlayerHasSecretBase
 	goto_if_eq VAR_RESULT, TRUE, SecretBase_EventScript_AlreadyHasSecretBase
 	checkpartymove MOVE_SECRET_POWER
+	goto_if_lt VAR_RESULT, PARTY_SIZE, SecretBase_EventScript_EventScript_CheckEntranceCont
+	setvar VAR_RESULT, 0
+SecretBase_EventScript_EventScript_CheckEntranceCont::
 	setfieldeffectargument 0, VAR_RESULT
 	buffermovename STR_VAR_2, MOVE_SECRET_POWER
 	goto_if_eq VAR_0x8007, SECRET_BASE_RED_CAVE, SecretBase_EventScript_Cave
 	goto_if_eq VAR_0x8007, SECRET_BASE_BROWN_CAVE, SecretBase_EventScript_Cave
@@ -186,9 +189,11 @@ SecretBase_EventScript_EnterPlayersBase::
 	end
 
 SecretBase_EventScript_AlreadyHasSecretBase::
 	checkpartymove MOVE_SECRET_POWER
-	goto_if_eq VAR_RESULT, PARTY_SIZE, SecretBase_EventScript_NoSecretPower
+	goto_if_lt VAR_RESULT, PARTY_SIZE, SecretBase_EventScript_AlreadyHasSecretBaseCont
+	setvar VAR_RESULT, 0
+SecretBase_EventScript_AlreadyHasSecretBaseCont::
 	setfieldeffectargument 0, VAR_RESULT
 	setorcopyvar VAR_0x8004, VAR_RESULT
 	lockall
 	special GetSecretBaseNearbyMapName

---------------------------- data/scripts/surf.inc ----------------------------
index edb116f99..77a97bb97 100644
@@ -1,9 +1,10 @@
 EventScript_UseSurf::
 	checkpartymove MOVE_SURF
-	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_EndUseSurf
+	goto_if_eq VAR_RESULT, PARTY_SIZE, EventScript_SurfWithoutPokemon
 	bufferpartymonnick STR_VAR_1, VAR_RESULT
 	setfieldeffectargument 0, VAR_RESULT
+EventScript_SurfContinue::
 	lockall
 	msgbox gText_WantToUseSurf, MSGBOX_YESNO
 	goto_if_eq VAR_RESULT, NO, EventScript_ReleaseUseSurf
 	msgbox gText_PlayerUsedSurf, MSGBOX_DEFAULT
@@ -11,4 +12,14 @@ EventScript_UseSurf::
 EventScript_ReleaseUseSurf::
 	releaseall
 EventScript_EndUseSurf::
 	end
+
+EventScript_SurfWithoutPokemon::
+	checkitem ITEM_HM03_SURF
+	goto_if_eq VAR_RESULT, FALSE, EventScript_EndUseSurf
+	bufferpartymonnick STR_VAR_1, 0
+	setfieldeffectargument 0, 0
+	goto EventScript_SurfContinue
+	end
+
+

-------------------------- src/field_control_avatar.c --------------------------
index 3fb9be576..6b7ee9e35 100644
@@ -34,8 +34,9 @@
 #include "constants/field_poison.h"
 #include "constants/map_types.h"
 #include "constants/songs.h"
 #include "constants/trainer_hill.h"
+#include "constants/ITEMS.h"
 
 static EWRAM_DATA u8 sWildEncounterImmunitySteps = 0;
 static EWRAM_DATA u16 sPrevMetatileBehavior = 0;
 
@@ -470,9 +471,9 @@ static const u8 *GetInteractedMetatileScript(struct MapPosition *position, u8 me
 }
 
 static const u8 *GetInteractedWaterScript(struct MapPosition *unused1, u8 metatileBehavior, u8 direction)
 {
-    if (PartyHasMonWithSurf() == TRUE && IsPlayerFacingSurfableFishableWater() == TRUE)
+    if ((PartyHasMonWithSurf() == TRUE || CheckBagHasItem(ITEM_HM03_SURF ,1)) && IsPlayerFacingSurfableFishableWater() == TRUE)
         return EventScript_UseSurf;
 
     if (MetatileBehavior_IsWaterfall(metatileBehavior) == TRUE)
```


Flash and Fly aren't included. They behave differently. For those, I followed [this tutorial](https://www.pokecommunity.com/showpost.php?p=10420068) that [ScyrousFX](https://www.pokecommunity.com/member.php?u=980149) did a great job making. But the tutorial doesn't include an HM checking the bag, so I added it.
```diff
------------------------------- src/party_menu.c -------------------------------
index eef081849..920f672a8 100755
@@ -2613,14 +2613,24 @@ static void SetPartyMonFieldSelectionActions(struct Pokemon *mons, u8 slotId)
         for (j = 0; sFieldMoves[j] != FIELD_MOVES_COUNT; j++)
         {
             if (GetMonData(&mons[slotId], i + MON_DATA_MOVE1) == sFieldMoves[j])
             {
-                AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, j + MENU_FIELD_MOVES);
+                if (sFieldMoves[j] != MOVE_FLY){ // If Mon already knows FLY, prevent it from being added to action list
+                    if (sFieldMoves[j] != MOVE_FLASH){ // If Mon already knows FLASH, prevent it from being added to action list
+                        AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, j + MENU_FIELD_MOVES);
+                    }
+                }
                 break;
             }
         }
     }
 
+     // If Mon can learn HM02 and action list consists of < 4 moves, add FLY to action list
+    if (sPartyMenuInternal->numActions < 5 && CanMonLearnTMHM(&mons[slotId], ITEM_HM02 - ITEM_TM01) && CheckBagHasItem(ITEM_HM02_FLY, 1)) 
+    AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, 5 + MENU_FIELD_MOVES);
+    // If Mon can learn HM05 and action list consists of < 4 moves, add FLASH to action list
+    if (sPartyMenuInternal->numActions < 5 && CanMonLearnTMHM(&mons[slotId], ITEM_HM05 - ITEM_TM01) && CheckBagHasItem(ITEM_HM05_FLASH, 1)) 
+        AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, 1 + MENU_FIELD_MOVES);
     if (!InBattlePike())
     {
         if (GetMonData(&mons[1], MON_DATA_SPECIES) != SPECIES_NONE)
             AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, MENU_SWITCH);
```
