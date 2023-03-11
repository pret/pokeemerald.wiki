By devolov  
**Goal:** Make Move relearner work on party screen at anytime.  

![Relearner](https://user-images.githubusercontent.com/36523934/224483484-4b7d27e3-1932-49e4-8520-85bff609de6f.gif)  


**TODO:* Make tutor return to party menu.  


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
+    TeachMoveRelearnerMove();
+}
+
 static void CB2_ShowPokemonSummaryScreen(void)
 {
     if (gPartyMenu.menuType == PARTY_MENU_TYPE_IN_BATTLE)
     {
```

```diff
-------------------------------- src/strings.c --------------------------------
index 7948fef0d..ecf0fcd80 100644
@@ -1766,9 +1766,9 @@ const u8 gText_MoveRelearnerPkmnTryingToLearnMove[] = _("{STR_VAR_1} is trying t
 const u8 gText_Berries[] = _("BERRIES");
+const u8 gText_Relearn[] = _("RELEARN");
```