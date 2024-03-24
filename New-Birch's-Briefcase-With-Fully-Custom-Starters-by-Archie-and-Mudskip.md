

## Setup
To apply these changes you have two options, either pull the branch from the TeamAqua fork of pokeemerald (instructions below), or copy in the changes by hand [Here is the diff](https://github.com/pret/pokeemerald/compare/master...TeamAquasHideout:pokeemerald:birch_case)

This branch should be Expansion compatible.

## Usage
Just create a script and use callnative to call the UI, make sure to waitstate afterwards. Like this:
```
YourEventScript::
   .... the beginning of your script
   callnative StartNewPokeballCaseUI
   waitstate
   .... the rest of your script
```


## [How do I pull a feature branch?](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#how-do-i-pull-a-feature-branch)
You use git remote add and git pull commands to pull in a feature branch. That is, 

`git remote add team_aqua https://github.com/TeamAquasHideout/pokeemerald`

`git pull team_aqua birch_case`

(instructions from Pawkkie)

## Credits

Code by Archie

Graphics by Mudskip

UI Shell Code by ghoulslash

HP Bar Code + Small Bits from PSFs hack written by Rioluwott

Knowledge Download from Grunt Lucas

Inspired by psf's Start Menu Design, and Rioluwotts ROWE Design
