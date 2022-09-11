
To get started we will have a tutorial for editing a single warrior image. Then later go over what each type of image you can edit is, and a more detailed explanation on editing battle sprites.

## Getting Started: Editing a Warrior image

This section we will modify the sprite of the player to have a luscious moustache:

![](https://i.imgur.com/bkXocPJ.png)

First, if not already, you will need to populate the default sprites in ranseilink

<img src="https://i.imgur.com/zUhx01s.png" width=300/>

Click the 'Populate Graphics Defaults' button on the home screen, and provide it with an ***UNCHANGED ROM*** and it will extract the files it needs. These files are shared between all mods.

Now, if you create a mod, and open it up you will see sprites in the 'Sprites' tab. In the drop down, select 'Warrior Full'

![](https://i.imgur.com/UIbz7WB.png)

Here you see the default warrior sprites. At the top right is the dimensions of this sprite type, and the color limitations. For most sprite types the dimensions are not a requirement, but rather they are what the game expects, so different dimensions will likely look wrong in the game.

Right click on an image and see a context menu with 3 actions:
- **Import Override**: import an image to replace the image. This includes some automated features 1. optional resize image, 2. required palette simplification if the image you provide uses more colors than is allowed for this image type
- **Revert to Default**: removes an override you have previously set, reverting back to the default image
- **Export Image**: export the current image in this slot to a folder of your choice

I am going to export the image of male player and draw a splendid moustache

![](https://i.imgur.com/O1dnTf4.png)

***¡PERFECTO!***

Now in ranseilink I right click on the image I want to replace and click 'Import Override', then in the file picker choose the file I want to replace it with. If you have added additional colours it will trigger the palette simplifier. This will automatically reduce the colors of an image while changing it minimally. For most images there are 256 allowed colors, so the difference will not be noticable.

Now you will see your image in the list:

![](https://i.imgur.com/vO7r7DI.png")

Now patch a copy of your original rom with the changes. There is a quick access button for patching in the bottom left of the screen:

![](https://i.imgur.com/3e9wEAv.png)

And now load up the rom and see the changes:

![](https://i.imgur.com/bkXocPJ.png)

***¡EXCELENTE!***

## What are the different images used for?

- **Warrior Battle Speak**: these are what shows during battle when the warrior orders the pokemon to use an attack. The green border is replaced with flashing color. You should surround your image with this green border.
- **Warrior Battle Intro**: these are the leader of the army image which slides in from the side of the screen during the intro of the battle along with the pokemon image
- **Game Intro Player**: this is shown on the player gender select screen
- **Warrior Overworld Interact**: A lot of these are empty placeholders, but if you scroll down you will see the spites used for things like shopkeepers

(TODO: explain rest of image types)

## Pokemon Battle Models

### What is in a sprite sheet

The pokemon battle sprites are stored as 3D models, but they are flat so the textures can be exported as sprite sheets. Here are some examples:

![](https://i.imgur.com/1Xarm2U.png)

The first thing to note is the different animations:
- The first column contains idle animations, and damage animations.
- The second column is attack animation
- The third column is damage animation, but seems to be duplicate of stuff in column 1, so I'm not sure yet if these are used in the game
- The fourth column is duplicates of idle animation, and sleep animation

The second thing to note is the different amounts of images for different pokemon.
- See that leafeon is asymmetrical, so has twice as many of each sprite
- See that dragonair has twice as many sprites in it's attack animation
- See that lilligant has both asymmetrical sprite, and twice as many sprites in it's attack animation

You should make sure these values match the sprite sheet you import.

![image](https://user-images.githubusercontent.com/40903783/189523122-c42e32bc-632a-4c78-915b-57eee1b5beb0.png)

On the pokemon tab you will also see the option to import and export the animations. You can modify these:
- Work off of a pre-existing one to help understand what texture names to use.
- You will see two animation libraries in the file. Not sure if the second one is used yet, and the second one is also very stripped down, not sure how they decide which texture to show, or if this is even used, but I've included it just in case.
- There are two palettes for each pokemon "base_fix_f_pl" and "base_fix_b_pl". It's not actually consistent that they are used for back and front, and it seems the two palettes are always identical anyway, so ranseilink just generates a single palette and duplicates it.
- I'm working on a [Previewer Application](https://github.com/Deijin27/pkmdl-previewer) to help you preview your sprite sheet and animations.

Here is a guide to sprite creation if you'd like to add in your own custom sprites.

[Pokemon Battle Sprite Creation Process](https://github.com/Deijin27/RanseiLink/wiki/Pokemon-Battle-Sprite-Creation-Process)

### Sprite sheet splitter plugin

A plugin that may be useful to you is the 'Sprite Sheet Splitter' plugin. To use it:
1. First export one of the pokemon battle model sprite sheets
2. Run the plugin 'Sprite Sheet Splitter' and you will see a dialog
3. Choose the option 'Split' and in the file picker locate the sprite sheet you just exported
4. Now you will see a configuration page with 'sprite width', 'sprite height' (accidentally called sprite width again atm), and split direction. The default configuration is set up for the pokemon battle sprite sheets, so you can just click 'Go' and it will split the sheet. You will see a folder appear in the same location as the sprite sheet containing the constituent sprites.

And then to rebuld a sprite sheet:
1. When launching the plugin, instead select select 'Create'
2. Then in the folder picker, choose the folder containing the sprites you want to put together into a sprite sheet
3. On the configuration, once again the defaults are set up for pokemon battle sprite sheets, so just click 'Go' and the sprite sheet will be created












