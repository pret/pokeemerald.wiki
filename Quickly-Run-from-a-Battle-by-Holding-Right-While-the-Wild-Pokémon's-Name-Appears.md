By devolov

**Goal:** Make running from a wild battle 10x faster. The video of this hack also uses [the simplistic battle intro](https://www.pokecommunity.com/showpost.php?p=10473117). Holding the right D-pad button while pressing A or B when the Wild Pokemon's name appears will immediately cause you to run.

![fast_run](https://user-images.githubusercontent.com/36523934/211440530-64aec0e5-1aa4-40d2-ba08-64f9b636b0b7.gif)

```diff
------------------------------ src/battle_main.c ------------------------------
index 4f82d8d75..fd3986fe8 100644
@@ -96,8 +96,9 @@ static void BattleIntroPrepareBackgroundSlide(void);
 static void BattleIntroDrawTrainersOrMonsSprites(void);
 static void BattleIntroDrawPartySummaryScreens(void);
 static void BattleIntroPrintTrainerWantsToBattle(void);
 static void BattleIntroPrintWildMonAttacked(void);
+static void BattleIntroQuickRun(void);
 static void BattleIntroPrintOpponentSendsOut(void);
 static void BattleIntroPrintPlayerSendsOut(void);
 static void BattleIntroOpponent1SendsOutMonAnimation(void);
 static void BattleIntroOpponent2SendsOutMonAnimation(void);
@@ -3664,14 +3665,26 @@ static void BattleIntroPrintTrainerWantsToBattle(void)
 static void BattleIntroPrintWildMonAttacked(void)
 {
     if (gBattleControllerExecFlags == 0)
     {
-        gBattleMainFunc = BattleIntroPrintPlayerSendsOut;
+        gBattleMainFunc = BattleIntroQuickRun;
         PrepareStringBattle(STRINGID_INTROMSG, 0);
     }
 }
 
 
+static void BattleIntroQuickRun(void)
+{
+    if (gBattleControllerExecFlags == 0)
+    {
+        if (JOY_HELD(DPAD_RIGHT)){
+            if (!IsRunningFromBattleImpossible() && TryRunFromBattle(gBattlerAttacker)){
+                gBattleMainFunc = HandleEndTurn_RanFromBattle;
+                return;
+            }
+            PrepareStringBattle(STRINGID_CANTESCAPE, 0);
+        }
+        gBattleMainFunc = BattleIntroPrintPlayerSendsOut;
+    }
+}

```

```diff
----------------------------- src/battle_message.c -----------------------------
index 8cc21e0fc5..0835dda70c 100644
@@ -2393,8 +2393,11 @@ void BufferStringBattle(u16 stringID)
         break;
     case STRINGID_NUZLOCKEDUPS:
         stringPtr = sText_PlayerDuplicateMon;
         break;
+    case STRINGID_CANTESCAPE:
+        stringPtr = sText_CantEscape;
+        break;
     default: // load a string from the table
         if (stringID >= BATTLESTRINGS_COUNT)
         {
             gDisplayedStringBattle[0] = EOS;
```