By Devolov

**Goal:** To allow the player to jump over both sides of a ledge with the Acro Bike.
Edit: Doesnt work as of 10/03/2023. More Issues occur: You cant jump over ledges with and without Bike.

![joop](https://user-images.githubusercontent.com/36523934/210288569-705db8f0-6ea7-4d5e-9388-63028c4476ff.gif)


In `event_object_movement.c`, add the following Includes:

```diff
#include "constants/mauville_old_man.h"
#include "constants/trainer_types.h"
#include "constants/union_room.h"
+#include "constants/metatile_behaviors.h"
+#include "bike.h"
```

Than, in `GetLedgeJumpDirection`, make the follwoing change:

```diff
u8 GetLedgeJumpDirection(s16 x, s16 y, u8 direction)
{
    static bool8 (*const ledgeBehaviorFuncs[])(u8) = {
        [DIR_SOUTH - 1] = MetatileBehavior_IsJumpSouth,
        [DIR_NORTH - 1] = MetatileBehavior_IsJumpNorth,
        [DIR_WEST - 1]  = MetatileBehavior_IsJumpWest,
        [DIR_EAST - 1]  = MetatileBehavior_IsJumpEast,
    };

    u8 behavior;
    u8 index = direction;

    if (index == DIR_NONE)
        return DIR_NONE;
    else if (index > DIR_EAST)
        index -= DIR_EAST;

    index--;
    behavior = MapGridGetMetatileBehaviorAt(x, y);

-    if (ledgeBehaviorFuncs[index](behavior) == TRUE)
+    if (ledgeBehaviorFuncs[index](behavior) == TRUE || (gPlayerAvatar.acroBikeState == ACRO_STATE_BUNNY_HOP
+    && MB_JUMP_EAST <= behavior && behavior <= MB_JUMP_SOUTH))
        return index + 1;

    return DIR_NONE;
}
```