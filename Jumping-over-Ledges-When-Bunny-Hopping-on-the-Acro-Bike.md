By devolov

**Goal:** Make jumping over a  ledge possible when bunny hopping on the Acro Bike.

![joop](https://user-images.githubusercontent.com/36523934/211439171-16ad5ca8-e670-4824-8ab7-a97c1c282cca.gif)


```diff
------------------------- src/event_object_movement.c -------------------------
index ae7b601ca..d39d6d9f2 100644
@@ -14,8 +14,9 @@
 #include "field_player_avatar.h"
 #include "fieldmap.h"
 #include "mauville_old_man.h"
 #include "metatile_behavior.h"
+#include "constants/metatile_behaviors.h"
 #include "overworld.h"
 #include "palette.h"
 #include "random.h"
 #include "sprite.h"
@@ -29,8 +30,9 @@
 #include "constants/items.h"
 #include "constants/mauville_old_man.h"
 #include "constants/trainer_types.h"
 #include "constants/union_room.h"
+#include "bike.h"
 
 // this file was known as evobjmv.c in Game Freak's original source
 
 enum {
@@ -7671,9 +7673,10 @@ u8 GetLedgeJumpDirection(s16 x, s16 y, u8 direction)
 
     index--;
     behavior = MapGridGetMetatileBehaviorAt(x, y);
 
-    if (ledgeBehaviorFuncs[index](behavior) == TRUE)
+    if (ledgeBehaviorFuncs[index](behavior) == TRUE || (gPlayerAvatar.acroBikeState == ACRO_STATE_BUNNY_HOP
+    && MB_JUMP_EAST <= behavior && behavior <= MB_JUMP_SOUTH))
         return index + 1;
 
     return DIR_NONE;
 }
```