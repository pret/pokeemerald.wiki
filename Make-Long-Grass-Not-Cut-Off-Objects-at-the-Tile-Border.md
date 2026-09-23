*written by Bivurnum*  
*also works for expansion*

<img width="480" height="320" alt="long_grass_new" src="https://github.com/user-attachments/assets/1f58ac71-c728-4bae-8022-a84d300402fa" />


When an object is in long grass, their sprite gets split into two. The bottom part of the object gets completely hidden, which makes the top part look severed along a straight line rather than hidden behind the grass like with the tall grass. This tutorial will show you how to make this effect look more natural.

# Code
In the [*src/event_object_movement.c*](https://github.com/pret/pokeemerald/blob/master/src/event_object_movement.c) file, make the following changes:

In the [*DoGroundEffects_OnSpawn*](https://github.com/pret/pokeemerald/blob/master/src/event_object_movement.c#L8078) function, remove this line:
```diff
        UpdateObjectEventElevationAndPriority(objEvent, sprite);
        GetAllGroundEffectFlags_OnSpawn(objEvent, &flags);
-       SetObjectEventSpriteOamTableForLongGrass(objEvent, sprite);
        DoFlaggedGroundEffects(objEvent, sprite, flags);
        objEvent->triggerGroundEffectsOnMove = FALSE;
        objEvent->disableCoveringGroundEffects = 0;
```

In the [*DoGroundEffects_OnBeginStep*](https://github.com/pret/pokeemerald/blob/master/src/event_object_movement.c#L8098) function, make this change:
```diff
        UpdateObjectEventElevationAndPriority(objEvent, sprite);
        GetAllGroundEffectFlags_OnBeginStep(objEvent, &flags);
+       if (objEvent->movementDirection == DIR_NORTH || objEvent->movementDirection == DIR_SOUTH)
+           SetObjectEventSpriteOamTableForLongGrass(objEvent, sprite);
        filters_out_some_ground_effects(objEvent, &flags);
        DoFlaggedGroundEffects(objEvent, sprite, flags);
        objEvent->triggerGroundEffectsOnMove = FALSE;
        objEvent->disableCoveringGroundEffects = 0;
```

In the [*DoGroundEffects_OnFinishStep*](https://github.com/pret/pokeemerald/blob/master/src/event_object_movement.c#L8119) function, remove this line:
```diff
        UpdateObjectEventElevationAndPriority(objEvent, sprite);
        GetAllGroundEffectFlags_OnFinishStep(objEvent, &flags);
-       SetObjectEventSpriteOamTableForLongGrass(objEvent, sprite);
        FilterOutStepOnPuddleGroundEffectIfJumping(objEvent, &flags);
        DoFlaggedGroundEffects(objEvent, sprite, flags);
        objEvent->triggerGroundEffectsOnStop = 0;
        objEvent->landingJump = 0;
```

These changes will make it so the object sprite won't get chopped up unless the object is moving North or South between two long grass tiles. This makes sure the object doesn't completely pop out of the long grass when moving in those directions.

# Graphics
Finally, the field effect sprite for the long grass will need to be edited. In the image at [*graphics/field_effects/pics/long_grass.png*](https://github.com/pret/pokeemerald/blob/master/graphics/field_effects/pics/long_grass.png), any pixels that have the light green grass color should be replaced with the transparent color. This allows the objects to appear as though behind the grass blades instead of cut off by the whole sprite.

### Before
<img width="256" height="64" alt="long_grass" src="https://github.com/user-attachments/assets/fc1c30fe-ff61-4e87-b25d-beff3edacc7a" />

### After
<img width="256" height="64" alt="long_grass" src="https://github.com/user-attachments/assets/48801a50-7066-436b-bb88-3f2f68c4d400" />

Or you can replace the whole image file with this png:  
<img width="64" height="16" alt="long_grass" src="https://github.com/user-attachments/assets/57c827c3-21af-4d00-b7ed-7e148cdb4104" />

That's all there is to it!