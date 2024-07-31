![map_preview_example](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/map_preview_example.gif)

I implemented FireRed's map preview screen feature in pokeemerald and pokeemerald-expansion. This will allow you to use these map preview screens for whatever maps you want. Incidentally, I made this branch entirely from scratch before I found out that [ghoulslash had already done it](https://www.pokecommunity.com/threads/map-previews.435664/) years ago! Our code is very similar, mostly because the majority of it is just directly ported from pokefirered. Full credit to ghoulslash for beating me to the punch! However, I did make some tweaks to the code to make it generally easier for most people to use.

My repo can be found here: [https://github.com/Bivurnum/pokeemerald/tree/frlg-map-previews](https://github.com/Bivurnum/pokeemerald/tree/frlg-map-previews)

Enter the following commands into the console:  
`git remote add Bivurnum https://github.com/Bivurnum/pokeemerald`  
`git pull Bivurnum frlg-map-previews`

Or, if you want to apply the changes manually, you can find the comparison with all of my changes here:  
[https://github.com/pret/pokeemerald/compare/master...Bivurnum:pokeemerald:frlg-map-previews](https://github.com/pret/pokeemerald/compare/master...Bivurnum:pokeemerald:frlg-map-previews)

## Using the Map Previews
You will need to define a new map preview screen in include/map_preview_screen.h. Just add your new entry near the bottom of the list in `MapPreviewScreenId`, leaving `MPS_COUNT` at the very end.

Then, you will go to src/map_preview_screen.c and add a new section in the `sMapPreviewScreenData` list for the map preview you just defined. Keep in mind that this list has to be in the same order as the list in include/map_preview_screen.h. For example, if you wanted to add a map preview to Petalburg Woods, it might look like this:
```
[MPS_PETALBURG_WOODS] = {
        .mapsec = MAPSEC_PETALBURG_WOODS,
        .type = MPS_TYPE_NON_CAVE,
        .flagId = FLAG_VISITED_PETALBURG_WOODS,
        .image = IMG_VIRIDIAN_FOREST
    }
```
* `mapsec` is just the name of the map section your map is in. This map preview will apply to all maps within this map section (but not when traveling between maps within the same map section, similarly to the map name popups).
* `type` will be either `MPS_TYPE_CAVE` or `MPS_TYPE_NON_CAVE`. If it is set to `MPS_TYPE_CAVE`, the game will perform the warp animation for entering a cave at the end of the map preview.
* `flagId` is just the name of the flag you want to set when visiting this map for the first time. The flag state determines how long the map preview will last on screen; it gets a shorter duration if the player has been to that map before. A lot of Emerald maps already have associated flags, but Petalburg Woods does not have one by default, so I repurposed one of the unused flags for use here. If you don't want to use a flag, you can enter FLAG_NULL here and the duration will have its own custom value.
* `image` is the image you'd like to use for the preview screen. The full list of options can be found in include/map_preview_screen.h under `PreviewImageId`.

You can adjust how long the map preview will remain on screen by adjusting the `DURATION_` values in include/map_preview_screen.h.

That's all there is to it!

### Notes
* Keep in mind that ON_FRAME mapscripts may not play nice with the map previews due to the player regaining control before the map preview screen has fully faded out.
* This branch appropriates some of the unused system flags. If you aren't going to use the existing map previews (specifically for the FireRed map sections), you can delete any of those sections from the two map_preview_screen files listed earlier. This will free up those flags to be used elsewhere.
