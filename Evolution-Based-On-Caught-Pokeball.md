
# Evolution Based On Caught Pokeball

Want to evolve a Pokemon into different mons based on what Pokeball its caught in?

Now you can.

**Poke ball**  
<img width="240" height="160" alt="pokeball" src="https://github.com/user-attachments/assets/4e974fd4-32ab-40aa-9755-ce5843343c93" />
<img width="240" height="160" alt="poke" src="https://github.com/user-attachments/assets/6eb36afc-7a11-4d87-82a6-8e5dfa79e78e" />  


**Great ball**  
<img width="240" height="160" alt="greatball" src="https://github.com/user-attachments/assets/42351f15-62a0-43ce-872f-eef5b6231f7a" />
<img width="240" height="160" alt="great" src="https://github.com/user-attachments/assets/0802a290-4ba3-423b-bc5b-8ca501030fc6" />  


**Ultra ball**  
<img width="240" height="160" alt="ultraball" src="https://github.com/user-attachments/assets/5b1fcb30-5a47-4429-8782-35cdd52f0759" />
<img width="240" height="160" alt="ultra" src="https://github.com/user-attachments/assets/2558f886-6696-414b-a099-8a930b8aa3b3" />  


**Premier ball**  
<img width="240" height="160" alt="premier" src="https://github.com/user-attachments/assets/c44c1de4-e239-4582-8a52-4f15ab920f05" />
<img width="240" height="160" alt="premier" src="https://github.com/user-attachments/assets/d7506b9b-83f4-4ab1-9331-1bcd761941e5" />  


**Luxury ball**  
<img width="240" height="160" alt="luxury" src="https://github.com/user-attachments/assets/628b0b78-1418-4406-b386-d4076ec4f8a7" />
<img width="240" height="160" alt="luxury" src="https://github.com/user-attachments/assets/31a9a877-e497-48db-84a9-c28b3f2c105d" />  



### include/constants/pokemon.h

add this line to the evolution sectiion (increase the number by 1 from the last entry, `16` used for this example)
```
#define EVO_POKEBALL 16 // catch with a specific pokeball and level up
```
__________

### src/pokemon.c

in section `u16 GetEvolutionTargetSpecies`  
add to `EVO_NORMAL` section:
```
            case EVO_POKEBALL:
                if (GetMonData(mon, MON_DATA_POKEBALL, NULL)
                    == gEvolutionTable[species][i].param)
                    targetSpecies = gEvolutionTable[species][i].targetSpecies;
                break;
```
__________

### src/data/pokemon/evolution.c

add the evolution method to a Pokemon and choose a specific pokeball from the valid balls in your hack  
(Eevee and Poke/Great/Ultra/Premier/Luxury balls chosen for this example)
```
    [SPECIES_EEVEE]      = {{EVO_POKEBALL, ITEM_POKE_BALL, SPECIES_JOLTEON},
                            {EVO_POKEBALL, ITEM_GREAT_BALL, SPECIES_VAPOREON},
                            {EVO_POKEBALL, ITEM_ULTRA_BALL, SPECIES_FLAREON},
                            {EVO_POKEBALL, ITEM_PREMIER_BALL, SPECIES_ESPEON},
                            {EVO_POKEBALL, ITEM_LUXURY_BALL, SPECIES_UMBREON}},
```
