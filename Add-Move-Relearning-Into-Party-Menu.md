By devolov  
**Goal:** Make Move relearner work on party screen at anytime.  

![Relearner](https://user-images.githubusercontent.com/36523934/224483484-4b7d27e3-1932-49e4-8520-85bff609de6f.gif)  
**Bug:** Using this in the menu multiple times in a row bugs out the game. If you don't want this bug and are okay with returning to the overworld each time, don't add the changes that causes the relearner to return to the party menu. If you don't know what changes they would be, then just delete `MoveRelearnerReturnToPartyMenuSet();` in `Task_HandleSelectionMenuInput`.


```diff
--------------------------- include/move_relearner.h ---------------------------
index 51b476d25..9c464c0b8 100644
@@ -2,6 +2,7 @@
 #define GUARD_MOVE_RELEARNER_H
 
 void TeachMoveRelearnerMove(void);
 void MoveRelearnerShowHideHearts(s32);
+void MoveRelearnerReturnToPartyMenuSet(void);
 
 #endif //GUARD_MOVE_RELEARNER_H
```

```diff
----------------------------- include/party_menu.h -----------------------------
index 48ba61ca3..660d7257a 100644
@@ -90,6 +90,7 @@ void IsLastMonThatKnowsSurf(void);
 void MoveDeleterForgetMove(void);
 void BufferMoveDeleterNicknameAndMove(void);
 void GetNumMovesSelectedMonHas(void);
 void MoveDeleterChooseMoveToForget(void);
+void CB2_ReturnToPartyMenuFromSummaryScreen(void);
 
 #endif // GUARD_PARTY_MENU_H
```

```diff
------------------------------ include/strings.h ------------------------------
index 80d45f9df..a0a515fd8 100644
@@ -529,8 +529,9 @@ extern const u8 gText_SpDef[];
 extern const u8 gText_Speed[];
 extern const u8 gText_Dash[];
 extern const u8 gText_Plus[];
 extern const u8 gText_Nickname[];
+extern const u8 gText_Relearn[];
 
 //pokedex text
 extern const u8 gText_CryOf[];
 extern const u8 gText_SizeComparedTo[];
```

```diff
---------------------------- src/data/party_menu.h ----------------------------
index 1bafedb8e..2847c24ec 100644
@@ -658,8 +658,9 @@ struct
 } static const sCursorOptions[] =
 {
     [MENU_SUMMARY] = {gText_Summary5, CursorCb_Summary},
     [MENU_NICKNAME] = {gText_Nickname, CursorCb_Nickname},
+    [MENU_RELEARN] = {gText_Relearn, CursorCb_Relearn},
     [MENU_SWITCH] = {gText_Switch2, CursorCb_Switch},
     [MENU_CANCEL1] = {gText_Cancel2, CursorCb_Cancel1},
     [MENU_ITEM] = {gText_Item, CursorCb_Item},
     [MENU_GIVE] = {gMenuText_Give, CursorCb_Give},
```

```diff
----------------------------- src/move_relearner.c -----------------------------
index 858334e28..bfb953c2a 100644
@@ -23,8 +23,9 @@
 #include "strings.h"
 #include "task.h"
 #include "constants/rgb.h"
 #include "constants/songs.h"
+#include "party_menu.h"
 
 /*
  * Move relearner state machine
  * ------------------------
@@ -151,8 +152,9 @@
 #define JAM_HEART_FULL 3
 
 #define MAX_RELEARNER_MOVES (MAX_LEVEL_UP_MOVES > 25 ? MAX_LEVEL_UP_MOVES : 25)
 
+static EWRAM_DATA bool8 sPartyMenuReturn = FALSE; // If true, return to party menu
 static EWRAM_DATA struct
 {
     u8 state;
     u8 heartSpriteIds[16];                               /*0x001*/
@@ -361,8 +363,13 @@ static void VBlankCB_MoveRelearner(void)
     ProcessSpriteCopyRequests();
     TransferPlttBuffer();
 }
 
+void MoveRelearnerReturnToPartyMenuSet(void)
+{
+    sPartyMenuReturn = TRUE;
+}
+
 // Script arguments: The pokemon to teach is in VAR_0x8004
 void TeachMoveRelearnerMove(void)
 {
     LockPlayerFieldControls();
@@ -671,9 +678,13 @@ static void DoMoveRelearnerMain(void)
     case MENU_STATE_RETURN_TO_FIELD:
         if (!gPaletteFade.active)
         {
             FreeMoveRelearnerResources();
-            SetMainCallback2(CB2_ReturnToField);
+            if (sPartyMenuReturn)
+                CB2_ReturnToPartyMenuFromSummaryScreen();
+            else
+                SetMainCallback2(CB2_ReturnToField);
+            sPartyMenuReturn = FALSE;
         }
         break;
     case MENU_STATE_FADE_FROM_SUMMARY_SCREEN:
         BeginNormalPaletteFade(PALETTES_ALL, 0, 16, 0, RGB_BLACK);
```

```diff
------------------------------- src/party_menu.c -------------------------------
index 3cc38d7e0..b6b45568c 100755
@@ -74,13 +74,15 @@
 #include "constants/rgb.h"
 #include "constants/songs.h"
 #include "naming_screen.h"
 #include "battle_setup.h"
+#include "move_relearner.h"
 
 enum {
     MENU_SUMMARY,
     MENU_SWITCH,
     MENU_NICKNAME,
+    MENU_RELEARN,
     MENU_CANCEL1,
     MENU_ITEM,
     MENU_GIVE,
     MENU_TAKE_ITEM,
@@ -340,9 +342,8 @@ static u8 GetPartySlotEntryStatus(s8);
 static void Task_UpdateHeldItemSprite(u8);
 static void Task_HandleSelectionMenuInput(u8);
 static void CB2_ShowPokemonSummaryScreen(void);
 static void UpdatePartyToBattleOrder(void);
-static void CB2_ReturnToPartyMenuFromSummaryScreen(void);
 static void SlidePartyMenuBoxOneStep(u8);
 static void Task_SlideSelectedSlotsOffscreen(u8);
 static void SwitchPartyMon(void);
 static void Task_SlideSelectedSlotsOnscreen(u8);
@@ -460,8 +461,9 @@ static void BlitBitmapToPartyWindow_LeftColumn(u8, u8, u8, u8, u8, bool8);
 static void BlitBitmapToPartyWindow_RightColumn(u8, u8, u8, u8, u8, bool8);
 static void CursorCb_Summary(u8);
 static void CursorCb_Switch(u8);
 static void CursorCb_Nickname(u8);
+static void CursorCb_Relearn(u8);
 static void CursorCb_Cancel1(u8);
 static void CursorCb_Item(u8);
 static void CursorCb_Give(u8);
 static void CursorCb_TakeItem(u8);
@@ -2674,9 +2691,11 @@ static void SetPartyMonFieldSelectionActions(struct Pokemon *mons, u8 slotId)
         else
             AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, MENU_ITEM);
     }
     AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, MENU_NICKNAME);
+    AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, MENU_RELEARN);
     AppendToList(sPartyMenuInternal->actions, &sPartyMenuInternal->numActions, MENU_CANCEL1);
 }
 
 static u8 GetPartyMenuActionsType(struct Pokemon *mon)
 {
@@ -2798,9 +2817,10 @@ static void Task_HandleSelectionMenuInput(u8 taskId)
+static void CursorCb_Relearn(u8 taskId)
+{
+    PlaySE(SE_SELECT);
+    gSpecialVar_0x8004 = gPartyMenu.slotId;
+    MoveRelearnerReturnToPartyMenuSet();
+    TeachMoveRelearnerMove();
+}
+
 static void CB2_ShowPokemonSummaryScreen(void)
 {
     if (gPartyMenu.menuType == PARTY_MENU_TYPE_IN_BATTLE)
     {
@@ -2849,9 +2877,9 @@ static void CB2_ShowPokemonSummaryScreen(void)
         ShowPokemonSummaryScreen(SUMMARY_MODE_NORMAL, gPlayerParty, gPartyMenu.slotId, gPlayerPartyCount - 1, CB2_ReturnToPartyMenuFromSummaryScreen);
     }
 }
 
-static void CB2_ReturnToPartyMenuFromSummaryScreen(void)
+void CB2_ReturnToPartyMenuFromSummaryScreen(void)
 {
     gPaletteFade.bufferTransferDisabled = TRUE;
     gPartyMenu.slotId = gLastViewedMonIndex;
     InitPartyMenu(gPartyMenu.menuType, KEEP_PARTY_LAYOUT, gPartyMenu.action, TRUE, PARTY_MSG_DO_WHAT_WITH_MON, Task_TryCreateSelectionWindow, gPartyMenu.exitCallback);
```

```diff
-------------------------------- src/strings.c --------------------------------
index 7948fef0d..ecf0fcd80 100644
@@ -1766,9 +1766,9 @@ const u8 gText_MoveRelearnerPkmnTryingToLearnMove[] = _("{STR_VAR_1} is trying t
 const u8 gText_Berries[] = _("BERRIES");
+const u8 gText_Relearn[] = _("RELEARN");
```