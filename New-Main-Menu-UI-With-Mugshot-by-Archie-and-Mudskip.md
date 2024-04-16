
https://github.com/pret/pokeemerald/assets/108838662/9221d27a-2dc9-4f7b-b896-20f07958335b


https://github.com/TeamAquasHideout/pokeemerald/assets/105766191/2b5df9c5-c481-4cde-ac61-41fede97ff3a

## Setup
To apply these changes you have two options, either pull the branch from the TeamAqua fork of pokeemerald (instructions below), or copy in the changes by hand [Here is the diff](https://github.com/pret/pokeemerald/compare/master...TeamAquasHideout:pokeemerald:main_menu)

This branch is *likely* Expansion Compatible.


## Usage
![hardware_windows](https://github.com/pret/pokeemerald/assets/108838662/96591491-2334-4b31-b273-37d63e39ac42)

This Menu functions more or less the same as the original but there are some differences, the biggest one is that loading the game with no save will take you straight from the title screen into the New Game Birch Speech (or after that if you have done something to skip that). 

Second, I have little clue how the Mystery Event and Gift tabs work, but I did test that their code was loading properly with the UI loading and stuff, so I imagine it works assuming you're using it how it was designed. I did not provide the warnings for Wireless Adapters not working with the Mystery stuff because it didn't seem necessary, and the Ereader initializing function seemed to do nothing / break the game so I commented it out. 


## [How do I pull a feature branch?](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#how-do-i-pull-a-feature-branch)
You use git remote add and git pull commands to pull in a feature branch. That is, 

`git remote add team_aqua https://github.com/TeamAquasHideout/pokeemerald`

`git pull team_aqua main_menu`

(instructions from Pawkkie)

## Credits

Code by Archie

Graphics by Mudskip

UI Shell Code by ghoulslash

Knowledge Download from Grunt Lucas


## Contact

If you have questions or problems with the branch join the TAH Discord and ping me in the #romhacking-help channel for help:
https://discord.gg/hX3a63RYzZ


