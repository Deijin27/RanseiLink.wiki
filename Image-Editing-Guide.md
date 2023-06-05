
To get started we will have a tutorial for editing a single warrior image. Then later go over what each type of image you can edit is, and a more detailed explanation on editing battle sprites.

## Introduction: Editing A Warrior Image

If you've never edited images with RanseiLink before, this is a step-by-step guide which you can then apply to any image type to import and export.

[Introductory Walkthrough: Giving the player a moustache](https://github.com/Deijin27/RanseiLink/wiki/Image-Editing-Introductory-Walkthrough)

<img src="https://i.imgur.com/bkXocPJ.png" width=300/>

## What are the different images used for?

## Pokemon Battle Models

![0000  3](https://user-images.githubusercontent.com/40903783/224514744-ea56a7c2-314e-4a34-bb64-0a093ed025a8.png)

The animated sprites displayed in-battle for pokemon. They justify their own dedicated page to explain how to create and import them:

[Pokemon-Battle-Model-Guide](https://github.com/Deijin27/RanseiLink/wiki/Pokemon-Battle-Model-Guide)

### Warrior Battle Speak

![0008](https://user-images.githubusercontent.com/40903783/224513786-cde21ed5-6632-4134-a6c4-ecf451bbc764.png)

These are what shows during battle when the warrior orders the pokemon to use an attack. The green border is replaced with flashing color. You should surround your image with this green border.

### Warrior/Pokemon Battle Intro

<img src="https://user-images.githubusercontent.com/40903783/224513829-0163fc84-4178-4b59-83a2-8337a30203ea.png" width=300/>

These are the leader of the army image which slides in from the side of the screen during the intro of the battle along with the pokemon image ([the position that it stops at can be adjusted in ranseilink on the pokemon page](https://github.com/Deijin27/RanseiLink/wiki/Pokemon-Battle-Intro-Sprite-Offset)).

### Game Intro Player

![0001](https://user-images.githubusercontent.com/40903783/224513924-b691f90a-992c-4d57-a317-bff651121e24.png)

This is shown on the player gender select screen

### Warrior XLarge

![0120](https://user-images.githubusercontent.com/40903783/224513980-ea64b1c8-e056-494f-948b-c3b1e6cd265f.png)

A lot of these are empty placeholders, but if you scroll down you will see the spites used for things like shopkeepers

### Warrior Medium

![0010](https://user-images.githubusercontent.com/40903783/224514014-ef422839-f14b-4eea-b58f-53ef7181e3b1.png)

These are shown on the top screen during a battle

### Warrior Small / Kingdom Castle Icon / Pokemon Small

![0013](https://user-images.githubusercontent.com/40903783/224514097-74f980f3-a04c-4ddb-bff1-533c448e55d5.png)
![0000  1](https://user-images.githubusercontent.com/40903783/224514416-95c07840-912b-4abb-afe8-5dab9e15399e.png)
![0006  3](https://user-images.githubusercontent.com/40903783/224515077-2c52e94a-0775-43b5-8447-f0093bea896a.png)
![0006  2](https://user-images.githubusercontent.com/40903783/224515081-57e575ee-16a9-4f01-a639-987b13cf0033.png)

These little square icons are used in various places to give a compact representation of a warrior/kingdom/pokemon. e.g. The screen where you choose what warriors to bring to a battle, the gallery list etc. There is one pokemon for left and right, because some are asymmetrical.

### Warrior Large

![0001  1](https://user-images.githubusercontent.com/40903783/224514236-1d7b87e4-872d-4d3a-91fe-f7664a22636f.png)

These are large images of warriors used during dialog, and in some other places. Each warrior has multiple sprites for each emotion. The emotion used is specified alongside the message in the Text editor in RanseiLink.

### Battle Terrain Icon

![0001  2](https://user-images.githubusercontent.com/40903783/224514486-1b952dad-eb37-49dd-a398-06a3b53b8038.png)

This is shown on the top screen as you move the cursor around in battle, and indicates the terrain-type of that cell. You can modify the terrain in the map editor. It has interesting not-obvious functions, for example grass type pokemon controlled by the AI will prefer to move to grass terrain.

### Event Image

![0003](https://user-images.githubusercontent.com/40903783/224514621-0f121daf-8757-4d6f-bc69-9936fcd007cf.png)

Just some nicely-drawn images that show up while on-screen text is describing some events.

### Event Background

![0000  2](https://user-images.githubusercontent.com/40903783/224514682-76f096f4-d350-4e82-8830-55da4e7eaa42.png)

Fullscreen images that show up in various places, one of which is the background while conversations go on in the foreground.

### Pokemon Medium

![0006](https://user-images.githubusercontent.com/40903783/224514846-ed5cf73b-c217-44ba-86da-c1e4ff30e45d.png)
![0006  1](https://user-images.githubusercontent.com/40903783/224514848-54fbfe2b-cbfe-4ac1-87fb-511896be117d.png)

There is left and right because some pokemon are asymmetrical. They're called unknown just because I wasn't sure where in particular they were from in the game, and I just never updated the name. They appear in various places.

### Pokemon Large

![0007](https://user-images.githubusercontent.com/40903783/224515010-c30d568b-2f42-4220-9bd5-3da3612a8c72.png)

These are large drawings of pokemon in dynamic poses, used when a pokemon is evolving, and many other places. There is one for each pokemon.

### Pokemon XLarge

![0004](https://user-images.githubusercontent.com/40903783/224515145-c1441217-9d88-4e1b-ac4c-b96137f185f5.png)

These may pop up alongside the warrior if they have this pokemon in their party. We haven't figured out what maps pokemon-id to sprite-id yet.

### Staff Roll

![0018](https://user-images.githubusercontent.com/40903783/224515199-8acfc923-1525-4aee-8c1e-9fe0c7b0dc5d.png)

The game credits. Yuki Okamoto is the Tools Programmer; I'd love to see the tools they used to develop this game!

### Gimmick Objects

![0008  1](https://user-images.githubusercontent.com/40903783/224515287-ce9ea5fc-4b49-43de-8ba7-0090e923f4dd.png)

These are shown on the top screen in battle when you hover over a gimmick object. What could this scarecrow have been planned for?

### Title

![Image](https://user-images.githubusercontent.com/40903783/224515368-67b286e1-5f82-430a-adb4-34c8c58f3915.png)

A collection of images, mainly for the title screen of the game, so you can customise this to match your rom hack.











