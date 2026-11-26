
## Display Mugshots/Other Images In The Overworld (Emerald / Firered)

full credit: Anon822  
[original source](https://www.pokecommunity.com/threads/simple-modifications-directory.416647/post-10345947)

This modification allows you to load images onto BG0 from a script. It can only show one 16-color image at a time.

original images from Anon822's post:  
<img width="240" height="160" alt="01" src="https://github.com/user-attachments/assets/4ad44ff4-fc5d-4c4c-9ce9-c7c107a363d3" />
<img width="240" height="160" alt="02" src="https://github.com/user-attachments/assets/2481123c-ea21-43d5-8f03-ee0c2beefc69" />

__________

### Using In A Script

see [this section](#use-in-scripts) for how to use it in a script

__________

### How To Install

pull from the branch or add manually using the below guide

```
git remote add tenaya15 https://github.com/tenaya15/tenaya15emerald.git
git pull tenaya15 mugshots
```

[compare](https://github.com/pret/pokeemerald/compare/master...tenaya15:tenaya15emerald:mugshots)

> Note: The branch contains an example script added to the `data/event_scripts.s` file 
__________

> For this tutorial, I'll use mugshots for Wally and Steven from [this pokecommunity thread](https://www.pokecommunity.com/threads/64x64-indexed-pokemon-trainer-sprite-mugshot.339994/#post-8521604).

<img width="240" height="160" alt="wally_mugshot" src="https://github.com/user-attachments/assets/8cec512d-b966-46c4-ac87-c697424c64d7" />



First, create a folder called `mugshots` in the graphics folder and place your chosen png pictures there.

files used for this example (extract to root folder)  
[mugshots_files.zip](https://github.com/user-attachments/files/35437986/mugshots_files.zip)


__________

### [root]/ld_script.ld

add after `src/international_string_util.o(.text);` (line 339)
```
        src/mugshot.o(.text);
```
__

add after `data/sound_data.o(.rodata);` (now line 704)
```
        src/mugshot.o(.rodata);
```

__________

### [root]/sym_ewram.txt

add to the end of file
```
    .include "src/mugshot.o"
```

__________

### data/event_scripts.s

in the `'#include` section at the top of the file  
add after `#include "constants/weather.h"`
```
#include "constants/mugshots.h"
```

__________

### data/specials.inc

add at the end of file
```
	def_special DrawMugshot
	def_special DrawMugshotAtPos
	def_special ClearMugshot

```

__________

### include/constants/mugshots.h

> this file defines the names of the mugshots

create new file and add the following
```
#ifndef GUARD_CONSTANTS_MUGSHOTS_H
#define GUARD_CONSTANTS_MUGSHOTS_H

//Add your mugshot constants here
#define MUGSHOT_WALLY 0
#define MUGSHOT_STEVEN 1

#endif

```
__________

### src/mugshot.c

> note: the code below is set up for up-to-date pret decomps (as of 25th Nov 2026) that use `INCGFX`.  
> If you still use older versions that use `INCBIN`, see after the code block

create new file and add the following
```
#include "global.h"
#include "blit.h"
#include "window.h"
#include "menu.h"
#include "palette.h"
#include "event_data.h"
#include "constants/mugshots.h"

#define MUGSHOT_PALETTE_NUM 13

struct Mugshot{
    u8 x;
    u8 y;
    u8 width;
    u8 height;
    const u32* image;
    const u16* palette;
};

void DrawMugshot(void); //VAR_0x8000 = mugshot id
void DrawMugshotAtPos(void); //VAR_0x8000 = mugshot id, VAR_0x8001 = x, VAR_0x8002 = y
void ClearMugshot(void);

static const u32 sMugshotImg_Wally[] = INCGFX_U32("graphics/mugshots/wally.png", ".4bpp.lz");
static const u16 sMugshotPal_Wally[] = INCGFX_U16("graphics/mugshots/wally.pal", ".gbapal");

static const u32 sMugshotImg_Steven[] = INCGFX_U32("graphics/mugshots/steven.png", ".4bpp.lz");
static const u16 sMugshotPal_Steven[] = INCGFX_U16("graphics/mugshots/steven.pal", ".gbapal");

static const struct Mugshot sMugshots[] = {
    /* ADD YOUR MUGSHOTS HERE
	 * 'x' and 'y' are the coordinates on screen the image will be placed.
	 * 'width' and 'height' must be the exact size of the image, in multiples of 8
	*/
    [MUGSHOT_WALLY] = {.x = 16, .y = 5, .width = 64, .height = 64, .image = sMugshotImg_Wally, .palette = sMugshotPal_Wally},
    [MUGSHOT_STEVEN] = {.x = 6, .y = 1, .width = 64, .height = 64, .image = sMugshotImg_Steven, .palette = sMugshotPal_Steven},
};

//WindowId + 1, 0 if window is not open
static EWRAM_DATA u8 sMugshotWindow = 0;

void ClearMugshot(void){
    if(sMugshotWindow != 0){
        ClearStdWindowAndFrameToTransparent(sMugshotWindow - 1, 0);
        CopyWindowToVram(sMugshotWindow - 1, 3);
        RemoveWindow(sMugshotWindow - 1);
        sMugshotWindow = 0;
    }
}

static void DrawMugshotCore(const struct Mugshot* const mugshot, int x, int y){
    struct WindowTemplate t;
    u16 windowId;
    
    if(sMugshotWindow != 0){
        ClearMugshot();
    }
    
    #if GAME_VERSION==VERSION_EMERALD
    SetWindowTemplateFields(&t, 0, x, y, mugshot->width/8, mugshot->height/8, MUGSHOT_PALETTE_NUM, 0x40);
    #else
    t = SetWindowTemplateFields(0, x, y, mugshot->width/8, mugshot->height/8, MUGSHOT_PALETTE_NUM, 0x40);
    #endif
    windowId = AddWindow(&t);
    sMugshotWindow = windowId + 1;
    
    LoadPalette(mugshot->palette, 16 * MUGSHOT_PALETTE_NUM, 32);
    CopyToWindowPixelBuffer(windowId, (const void*)mugshot->image, 0, 0);
    PutWindowRectTilemap(windowId, 0, 0, mugshot->width/8, mugshot->height/8);
    CopyWindowToVram(windowId, 3);
}

void DrawMugshot(void){
    const struct Mugshot* const mugshot = sMugshots + VarGet(VAR_0x8000);
    DrawMugshotCore(mugshot, mugshot->x, mugshot->y);
}

void DrawMugshotAtPos(void){
    DrawMugshotCore(sMugshots + VarGet(VAR_0x8000), VarGet(VAR_0x8001), VarGet(VAR_0x8002));
}

```
__

if you still use an older decomp that uses `INCBIN` and "spreadsheet_rules.mk", replace these lines:
```
static const u32 sMugshotImg_Wally[] = INCGFX_U32("graphics/mugshots/wally.png", ".4bpp.lz");
static const u16 sMugshotPal_Wally[] = INCGFX_U16("graphics/mugshots/wally.pal", ".gbapal");

static const u32 sMugshotImg_Steven[] = INCGFX_U32("graphics/mugshots/steven.png", ".4bpp.lz");
static const u16 sMugshotPal_Steven[] = INCGFX_U16("graphics/mugshots/steven.pal", ".gbapal");
```

with
```
static const u32 sMugshotImg_Wally[] = INCBIN_U32("graphics/mugshots/wally.4bpp.lz");
static const u16 sMugshotPal_Wally[] = INCBIN_U16("graphics/mugshots/wally.gbapal");

static const u32 sMugshotImg_Steven[] = INCBIN_U32("graphics/mugshots/steven.4bpp.lz");
static const u16 sMugshotPal_Steven[] = INCBIN_U16("graphics/mugshots/steven.gbapal");
```
__________

## Use In Scripts

There are 3 new functions, which you can call with the `callnative` or `special` command:  

DrawMugshot: draws mugshot that's id is in VAR_0x8000  
DrawMugshotAtPos: draws mugshot that's id is in VAR_0x8000, at coordinates stored in VAR_0x8001 and VAR_0x8002  
ClearMugshot: clears mugshot  

If a mugshot is drawn while one is already on the screen, the previous one is automatically cleared.

add to your chosen map `scripts.inc` file (or a custom script file):
```

EventScript_Mugshot_Example::
	setvar VAR_0x8000, MUGSHOT_WALLY
	special DrawMugshot
	msgbox Text_Mugshot_Example, MSGBOX_NPC
	special ClearMugshot
	end

Text_Mugshot_Example:
	.string "Hi.$"

```

__________

## OPTIONAL CODE

__________

### Adding A Macro

credit: Lunos  
[source](https://www.pokecommunity.com/threads/simple-modifications-directory.416647/post-10593661)

<img width="240" height="160" alt="lunos" src="https://github.com/user-attachments/assets/9d3ec6da-baa4-422d-829e-f760096d5b3b" />

Original post from Lunos:
```
I made a quick macro to use this feature in a prettier and more convenient manner.
Dropping it here in case anyone's interested:
Code:

	@ Calls a msgbox with a desired mugshot, string and msgbox type.
	.macro msgbox_mugshot msgText:req, msgType:req, mugshot:req
	setvar VAR_0x8000, \mugshot
	callnative DrawMugshot
	msgbox \msgText, \msgType
	callnative ClearMugshot
	.endm

Example of usage:
Code:

InsideOfTruck_EventScript_MovingBox::
	msgbox_mugshot InsideOfTruck_Text_BoxPrintedWithMonLogo, MSGBOX_SIGN, MUGSHOT_GREEN
	end


EDIT: It goes in asm/macros/event.inc like any other overworld scripting macro, by the way.

EDIT2: I made a few additions for those who may want a way to retain the mugshots on screen:

Code:

	@ Calls a msgbox with a desired mugshot, string and msgbox type.
	CLEAR_MUGSHOT = TRUE
	DONT_CLEAR_MUGSHOT = FALSE
	.macro msgbox_mugshot msgText:req, msgType:req, mugshot:req, clear=CLEAR_MUGSHOT
	setvar VAR_0x8000, \mugshot
	callnative DrawMugshot
	msgbox \msgText, \msgType
	.if \clear == CLEAR_MUGSHOT
		callnative ClearMugshot
	.endif
	.endm


Example of usage:
Code:

InsideOfTruck_EventScript_MovingBox::
	msgbox_mugshot InsideOfTruck_Text_BoxPrintedWithMonLogo, MSGBOX_SIGN, MUGSHOT_GREEN, DONT_CLEAR_MUGSHOT
	end


```