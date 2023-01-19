By devolov

**Goal:** Show the Pokemon you'd be switching your Pokemon into.

### Was:
![pokeemerald_modern-1](https://user-images.githubusercontent.com/36523934/212075521-3cd7320e-ee5c-4a14-9851-b3f57389d761.png)

### Now:
![pokeemerald_modern-0](https://user-images.githubusercontent.com/36523934/212075046-c30d8201-975a-4bf5-ab9e-02a3c2524f95.png)

```diff
------------------------------- src/party_menu.c -------------------------------
index 3840ca57d..70225f4fc 100755
@@ -2488,12 +2488,18 @@ void DisplayPartyMenuStdMessage(u32 stringId)
         }
 
         if (stringId == PARTY_MSG_CHOOSE_MON)
         {
+            u8 enemyNextMonID = *(gBattleStruct->monToSwitchIntoId + B_SIDE_OPPONENT);
+            u16 species = GetMonData(&gEnemyParty[enemyNextMonID], MON_DATA_SPECIES);
             if (sPartyMenuInternal->chooseHalf)
                 stringId = PARTY_MSG_CHOOSE_MON_AND_CONFIRM;
             else if (!ShouldUseChooseMonText())
                 stringId = PARTY_MSG_CHOOSE_MON_OR_CANCEL;
+            // Checks if the opponent is sending out a new Pokemon after their last one fainted.
+            else if (species >= NUM_SPECIES ||  species == SPECIES_NONE)
+                species = gBattleMons[B_SIDE_OPPONENT].species;
+                // Now tries to check if there's any opposing pokemon on the field
+                if (species >= NUM_SPECIES ||  species == SPECIES_NONE || gBattleTypeFlags & BATTLE_TYPE_DOUBLE)
+                    stringId = PARTY_MSG_CHOOSE_MON_2;
+            else
+                StringCopy(gStringVar2, gSpeciesNames[species]);
         }
         DrawStdFrameWithCustomTileAndPalette(*windowPtr, FALSE, 0x4F, 0xD);
         StringExpandPlaceholders(gStringVar4, sActionStringTable[stringId]);
         AddTextPrinterParameterized(*windowPtr, FONT_NORMAL, gStringVar4, 0, 1, 0, 0);

-------------------------------- src/strings.c --------------------------------
index 64e10598f..f2373d500 100644
@@ -428,9 +428,9 @@ const u8 gText_PkmnSnappedOutOfConfusion[] = _("{STR_VAR_1} snapped out of its\n
 const u8 gText_PkmnGotOverInfatuation[] = _("{STR_VAR_1} got over its\ninfatuation.{PAUSE_UNTIL_PRESS}");
 const u8 gText_ThrowAwayItem[] = _("Throw away this\n{STR_VAR_1}?");
 const u8 gText_ItemThrownAway[] = _("The {STR_VAR_1}\nwas thrown away.{PAUSE_UNTIL_PRESS}");
 const u8 gText_TeachWhichPokemon2[] = _("Teach which POKÃ©MON?"); // Unused
-const u8 gText_ChoosePokemon[] = _("Choose a POKÃ©MON.");
+const u8 gText_ChoosePokemon[] = _("Choose POKÃ©MON for {STR_VAR_2}.");
 const u8 gText_MoveToWhere[] = _("Move to where?");
 const u8 gText_TeachWhichPokemon[] = _("Teach which POKÃ©MON?");
 const u8 gText_UseOnWhichPokemon[] = _("Use on which POKÃ©MON?");
 const u8 gText_GiveToWhichPokemon[] = _("Give to which POKÃ©MON?");
```
```diff
------------------------------ src/battle_main.c ------------------------------
index 4d534b447..707c211fd 100644
@@ -5212,8 +5212,10 @@ static void HandleEndTurn_MonFled(void)
 
 static void HandleEndTurn_FinishBattle(void)
 {
+    gBattleMons[B_SIDE_OPPONENT].species = SPECIES_NONE;  // So the "Choose a Pkmn message doesn't include the last mon battled outside of battle."
+    *(gBattleStruct->monToSwitchIntoId + B_SIDE_OPPONENT) = SPECIES_NONE;  // Should already be none at the end of a battle, but better to be explicit
     if (gCurrentActionFuncId == B_ACTION_TRY_FINISH || gCurrentActionFuncId == B_ACTION_FINISHED)
     {
         if (!(gBattleTypeFlags & (BATTLE_TYPE_LINK
                                   | BATTLE_TYPE_RECORDED_LINK
```