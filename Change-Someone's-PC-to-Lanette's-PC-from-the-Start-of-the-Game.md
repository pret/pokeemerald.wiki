By devolov

[This just annoyed me.](https://www.youtube.com/watch?v=oXcNi97d-Mo)

**Goal:** Rename Someone's PC to Lanette's PC at the start of the game.

In `new_game.inc` set `FLAG_SYS_PC_LANETTE`. This will only work when starting a new game.

```diff
        setflag FLAG_HIDE_SAFARI_ZONE_SOUTH_EAST_EXPANSION
        setflag FLAG_HIDE_FALLARBOR_TOWN_BATTLE_TENT_SCOTT
        setflag FLAG_HIDE_EVER_GRANDE_POKEMON_CENTER_1F_SCOTT
        setflag FLAG_HIDE_SKY_PILLAR_WALLACE
        setflag FLAG_HIDE_SKY_PILLAR_TOP_RAYQUAZA_STILL
+       setflag FLAG_SYS_PC_LANETTE
	
	call EventScript_ResetAllBerries
	end
```