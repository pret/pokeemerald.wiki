This is a super simple one!

You might never have noticed that the Pokémon logo on the title screen is stretched out of shape.  
But once seen, it can't be unseen!

**Original:**  
![original](https://user-images.githubusercontent.com/35422415/218574917-cf580bc7-623e-4ebc-aa65-da4f96052bd6.jpg)

**Fixed:**  
![fixed](https://user-images.githubusercontent.com/35422415/218575011-e280e630-1e52-4340-a4de-5663980cd548.jpg)

All you need to do is replace `graphics\title_screen\pokemon_logo.png` with mine, from here:  
https://camo.githubusercontent.com/dc431eaa0f74b7f6f1cff487623e4c11094c9abb189b2dd17b21998439b48475/68747470733a2f2f692e696d6775722e636f6d2f4a7a4e715770612e706e67

Then `make` and you're done!

(I think if your `pokemon_logo.png` has a newer Date Modified than mine, you might need to `make clean` before you `make`. But it should still work.)