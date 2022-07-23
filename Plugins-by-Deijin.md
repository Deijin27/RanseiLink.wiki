# Plugins Explained 

RanseiLink supports plugins. This page explains each of the ones written by Deijin. Currently the latests versions of these are included with a ranseilink release as of the date of release. But these plugins are updated independently, thus you can be sure you have the latest ones from here: https://drive.google.com/drive/folders/1LQDr4OF5MiOdRu1AFNIN9P7eaCQLHSA_?usp=sharing

## Changelist Plugin

Provide this plugin with an unchanged mod, and your mod. This runs a check over most things and generates a list of things your mod has changed. This is useful to look through to remember everything you changed, and spot any unintentional changes. 

The output is either XML or TSV. XML is easy to read if you open it in an editor with syntax highlighting, notepad++ for example. And TSV is a spreadsheet format; it can be opened in a spreadsheet editor such as google sheets.

## Disable Events Plugin

Pokémon Conquest's story runs on an event system. These events are defined in two files in the game's data. 

When you rename/delete these files, the game cannot find them so loads in a kind of sandbox state, where you are put directly onto the overworld map.

This sandbox state is useful for testing since you can challenge ignis, in whatever battle config you assign to ignis, immediately without watching any cutscenes or tutorials.

The people over at the Ransei Region Discord have also made use of this for competitive battling. They edit the pokemon, teams, and maps, then run an action replay code that gives you control over the opposing team.

## Mass Action Plugin

This has a few things where you often want to set a lot of values to the same thing at once.
- Set all max-links at once
- Set all warrior capacities at once
- Set all IVs at once
- Set all scenario pokemon initial links at once (optionionally for a specific scenario)

## Partial Transfer Plugin

This allows you to transfer specific parts of a mod to another easily. For example, you may want to copy only changes to text from one mod to another.

There is the option of whether to transfer names. If unchecked, the names of pokemon, moves, items etc. will be preserved in the rom you are transferring to, but all other data will be transferred from the source mod.

## Randomizer Plugin

This randomizes a mod. There is a guide for how to use it [here](https://github.com/Deijin27/RanseiLink/wiki/Randomizer-Guide). It's easy to cause early game softlocks when randomizing pokemon conquest, so this has lots of checks in place to try to prevent all that we know of.

You can currently randomize:
- Warrior's Pokemon
- Pokemon's Abilities
- Pokemon's Types
- Pokemon's Moves
- Move animations
- Warrior Skills
- Warriors
- Battle Maps
- Battle Background Colors
- Pokemon's Stats

## Softlock Checker Plugin

This takes your mod and generates a report of known softlock causes it finds, plus a bit more useful information. Examples of things it will spot:
- Inability to complete tutorial
- Move animations that softlocks
- Scenario pokemon with abilities that dont match their 3 possibilities, which cases a softlock in mystery springs.
- Max link of 0 between an warrior and their starter scenario pokemon

## Sprite Sheet Splitter

This is a tool to split a pokemon sprite sheet into it's constituent sprites. May be useful for some depending on how you design your custom pokemon sprites. You can learn about sprite editing with ranseilink [here](https://github.com/Deijin27/RanseiLink/wiki/Image-Editing-Guide).
