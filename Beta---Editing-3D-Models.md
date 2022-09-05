**Outdated guide**, see https://github.com/Deijin27/RanseiLink/wiki/Map-Editing-Guide

---

This guide shows you how to edit a battle map model using RanseiLink-Console-5.0-Beta

I will export, modify, and reinsert the aurora map for this guide.

It will help a lot if you have a basic understanding of how [blender](https://www.blender.org/) works.

## Using RanseiLink Console

This is just one way to use the console app. In command prompt.

Go to the folder containing the exe. Type `cmd` into the top bar and hit enter, this will open a command prompt in this directory.

<img src="https://user-images.githubusercontent.com/40903783/185904671-ffbf90dd-212d-42d7-88d6-1313934541c3.png" height=500/>

Then to run a command type in the console `RanseiLink.Console <the command>`. e.g.

![image](https://user-images.githubusercontent.com/40903783/185905528-862c76f9-d00a-4545-8a35-f1732c1fce54.png)

## 1. With whatever tool you like, extract the map PAC file.

You could use the console command: 
```
nds extract file "rom.nds" "graphics/ikusa_map/MAP00_00.pac"
```

Here I use nitro explorer 2b

<img src="https://user-images.githubusercontent.com/40903783/184533139-b1246eb6-f0b1-40d7-8caf-f91599054687.png" width=300/>

## 2. Unpack the pac archive file

```
pac unpack "MAP00_00.pac"
```

See the files

- nsbmd = model and materials  
- nsbtx = texture and palette
- nsbta = texture uv animation. not present in all
- nsbtp = texture pattern animation. not present in all
- nsbma = material animation. not present in all

## 3. Extract model and textures

Extract by providing the folder containing the nsbmd, nsbtx etc.

```
nsbmd extract "c:\path\to\folder\containing\files"
```
See the extracted model (obj), material library (mtl), and textures (pngs):

<img src="https://user-images.githubusercontent.com/40903783/185901406-6dc3e217-cdc4-4541-b72c-019b656467d9.png" width=500/>

## 4. Import into blender

The way you import into and export from blender is important, follow these steps carefully.

Launch blender and delete the default objects to have a clear scene:

<img src="https://user-images.githubusercontent.com/40903783/187244225-09f42d49-87f9-4eae-b383-622a672a48e7.png" height=300/>

You can open the obj in blender `File > Import > Wavefront (.obj)`:

![Screenshot (34)](https://user-images.githubusercontent.com/40903783/185902055-292ef18e-22e0-473f-b9a8-3c6c4828bbf0.png)

**THE SETTINGS ARE VERY IMPORTANT**:

<img src="https://user-images.githubusercontent.com/40903783/187245202-80a9f8a4-a05f-493e-adf8-ff2557e9563c.png" height=500/>

Loaded correctly the scene should look like this.

<img src="https://user-images.githubusercontent.com/40903783/187246548-63771143-688d-47f4-8250-0ebd894e3dc2.png" height=400/>

View the textures on the texture paint tab:

![image](https://user-images.githubusercontent.com/40903783/185902568-9731a112-e955-44d7-8551-0610641ca69e.png)

The model is quite big, so it will likely look clipped. You can increase the clipping distance with `View` and turn on the sidebar, then on the `View` tab of the sidebar, increase the clip end.

![image](https://user-images.githubusercontent.com/40903783/185903031-4e371571-0219-4100-a6f8-ce2ee58952d8.png)

## 5. Edit the model

I will show you some basic edits, but it is beyond the scope of this tutorial to properly teach you 3D modelling.

### Editing textures

Edit the textures as you wish, keep in mind you have palette count limits. ATM the importer uses 256 color palettes for everything, and only supports full-transparency, not semi-transparency. This is not set in stone however.

The command `simplify palette <imagePath> <maxColors>` may help you simplify the image.

### Adding an object

I will add a simple cube for this example.

Hit `Shift+A` and select cube to add a cube

![Screenshot (39)](https://user-images.githubusercontent.com/40903783/187248691-3efd95d5-f695-45f7-b735-4dcc7e3ec7c4.png)

It will appear in the scene collection on the right. You can rename it, but remember there is a 16 character limit on names. Scale the cube up using the scale tool. I have named it "polygon17", scaled it up, and moved it to above the water.

![image](https://user-images.githubusercontent.com/40903783/187249534-8ece7b25-a009-4a21-b634-14bd932e9e2d.png)

On the texture paint tab, you should select the cube object, and see in the bottom right it has no material yet. Click "new" to add a material.

![image](https://user-images.githubusercontent.com/40903783/187252196-3674db19-b567-4ed7-9305-b491b6bc236f.png)

Click new and it creates a new material. Rename the material if you like, making sure to stay within the 16 character limit. You can edit diffuse, ambient, specular color, and alpha. 

In the material info, by "Base Color" click the yellow dot and select "Image texture".

<img src="https://user-images.githubusercontent.com/40903783/187265022-b650c2b0-f186-4858-8592-51ff831a55ca.png" height=400/>

Now you can choose an image from your file system, but we are going to click to create a new image

Because of how texture width and height are stored, a dimension can only have values: 8, 16, 32, 64, 128, 256, 512, 1024.

I will create a 64x64 texture for the cube. The name must be less than 13 characters because the palettes are stored as <texture_name>_pl so we have 3 less than the normal 16 length name limit.

<img src="https://user-images.githubusercontent.com/40903783/187254321-28aaa5e8-d424-4ffb-a8f8-ba17c6be15fc.png" height=400/>

Then edit the texture. It has the cube UV map, but you can create a more complex shape and unwrap the UV, but this is just general 3D modelling knowledge that you will need to learn. For now, this is what I have, a cube with a smiley face:

![image](https://user-images.githubusercontent.com/40903783/187267744-a90c6386-4ef4-4833-be54-8739e01e7294.png)

Make sure to save the image `Image > Save`, then we can export the model.

## 6. Export the model

`File > Export > Wavefront (.obj)`

The settings are once again very important. The file name is relevant , make this the name of the map, for me MAP00_00; this is used inside of the nsbmd file, and while I havent tested it yet, it may not work unless it matches the name of the map. At the very least, the 16 character (excluding file extension) name limit applies here too.

<img src="https://user-images.githubusercontent.com/40903783/187269261-77ae2d7f-632c-49d9-8856-567cb937a5de.png" height=600/>

You should see the obj and mtl files appear. The textures will be wherever those files were located originally, and wherever you saved your custom textures too. Be caseful moving the obj file around, since these may be relative paths. You can easily open the mtl file in a text editor and see, and change if necessary.

## 7. Generate the nsbmd and nsbtx

Run command

```
nsbmd generate "C:\Users\Mia\Desktop\MAP00_00.obj"
```

You will see the files appear in a folder next to the obj.

## 8. Recreate PAC

The folder should be set up as it is before. For now leave out animations (unless you've only added to an existing model without changing names, then the same nsbta and nsbtp files should work. I will try to make custom texture swap and scroll animations possible in time.

<img src="https://user-images.githubusercontent.com/40903783/187271510-4f17cddc-b7c5-4c1b-8bd2-4357a262ef3c.png" height=200/>

```
pac pack "c:\path\to\folder"
```
The command uses file order, and auto detects the file extensions to decide how to create the pac, so they need to be correct.

## 9. Reinsert the PAC into the rom

Reinsert with tool of your choice, or use command:

```
nds insert file "rom.nds" "graphics/ikusa_map/MAP00_00.pac" "c:\new\pac\file.pac"
```

## 10. Hope it worked
<img src="https://user-images.githubusercontent.com/40903783/187272108-3a5a7dea-b12a-464e-9c36-77ded1cfe55b.png" height=300/>

## Closing notes

The height at which pokemon are placed is stored in the pslm files, these are what you currently edit on the map page. It would of course be extremely tedious to do this manually, so I will in addition to allowing manual tweaking, write some code to automatically generate the height map for you when you import a map model.


