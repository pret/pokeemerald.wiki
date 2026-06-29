
This code forces a save rather than asks if you want to save.

<img width="240" height="160" alt="forcesave" src="https://github.com/user-attachments/assets/9acd0f06-84fb-45e7-8c03-943923586dd7" />

__________

### src/start_menu.c

add to end of file:
```
void Script_ForceSaveGame(struct ScriptContext *ctx)
{
    SaveGame();
    ShowSaveInfoWindow();
    gMenuCallback = SaveCallback;
    sSaveDialogCallback = SaveSavingMessageCallback;
}
```
__________

### asm/macros/event.inc

add to end of file:
```
	.macro forcesave
	callnative Script_ForceSaveGame
	waitstate
	.endm
```
__________


To use, add `forcesave` to your script (and `release` if your script doesn't already have it).

code script for the example in the gif:  
> LittlerootTown_EventScript_TownSign::  
>	msgbox LittlerootTown_Text_TownSign, MSGBOX_SIGN  
>	forcesave  
>	release  
>	end  

