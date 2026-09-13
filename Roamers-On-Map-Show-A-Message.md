
original source: [pokeHnS-Expansion](https://github.com/PokemonHnS-Development/pokehns-expansion/commit/d61ce6763423bc824966e21003c558343320c12a)

this code adds a message pop-up when moving to a map that has a Roamer

<img width="240" height="160" alt="roamer_message1" src="https://github.com/user-attachments/assets/ddd5e189-9446-4f81-b5fa-7087bb1e5535" />
<img width="240" height="160" alt="roamer_message2" src="https://github.com/user-attachments/assets/9535053e-57fa-4a08-b1e5-325d73cf6d30" />


> IMPORTANT NOTE:  
> this guide differs slightly depending if you have added more Roamers to your hack or not.  

__________

### data/event_scripts.s

> this code can be added to any script file (eg. if you have a separate file you use for your custom code, you can enter it there instead)

add to end of file
```

EventScript_RoamerNearby::
	lockall
	msgbox EventScript_RoamerNearby_Text, MSGBOX_DEFAULT
	releaseall
	end

EventScript_RoamerNearby_Text:
	.string "A powerful presence is nearby…$"

```
__________

### include/constants/global.h

> IMPORTANT NOTE:  
> if you have added more Roaming Pokemon (like using the RoamerPlus guide),  
> _**do not**_ add this line as you will already have `ROAMER_COUNT` defined.

add after line `#define PYRAMID_BAG_ITEMS_COUNT 10` (at line 66)
```
#define ROAMER_COUNT 1
```



__________

### include/event_scripts.h

add to end of file, before `#endif`
```

extern const u8 EventScript_RoamerNearby[];

```
__________

### include/roamer.h

add to end of file, before `#endif`
```

bool8 IsRoamerOnCurrentMap(void);

```
__________

### src/overworld.c

in section `void LoadMapFromCameraTransition(u8 mapGroup, u8 mapNum)`  
add after line `RoamerMove();`  
(or if you have already added more Roamers, the line should be entered after `MoveAllRoamers();`)  
```
    if (IsRoamerOnCurrentMap())
        ScriptContext_SetupScript(EventScript_RoamerNearby);
```
__________

### src/roamer.c

> IMPORTANT NOTE:  
> the code in this file depends if you have added Roamers to your hack (like with RoamersPlus)  
> only use one of the code blocks

If you **do not** have extra Roamers added,  
add to end of file
```

bool8 IsRoamerOnCurrentMap(void)
{
    u32 i;

    for (i = 0; i < ROAMER_COUNT; i++)
    {
        if (IsRoamerAt(gSaveBlock1Ptr->location.mapGroup, gSaveBlock1Ptr->location.mapNum))
            return TRUE;
    }
    return FALSE;
}

```

If you have extra Roamers,
add this version instead
```

bool8 IsRoamerOnCurrentMap(void)
{
    u32 i;

    for (i = 0; i < ROAMER_COUNT; i++)
    {
        if (IsRoamerAt(i, gSaveBlock1Ptr->location.mapGroup, gSaveBlock1Ptr->location.mapNum))
            return TRUE;
    }
    return FALSE;
}

```

__________

End of guide
