# Editing 3D Models of Maps

To edit 3D models of maps you will need [RanseiLink v5.0 or above](https://github.com/Deijin27/RanseiLink/releases/latest), as well as an external 3D modelling software. This guide will use [blender](https://www.blender.org/), but if you have experience with another software you should be able to get the job done with that too.

Also make sure you have clicked the button **"Populate Graphics Defaults"** on the home screen of RanseiLink.

## 1. Exporting the model

Create a new mod, and enter into it. Navigate to the "Map" tab, and within there the "Import/Export" tab.

![map_page](https://user-images.githubusercontent.com/40903783/188465993-30440e97-299c-437b-aede-f22c1d335be5.png)

You will see multiple export options.

<dl>
  <dt>PSLM</dt>
  <dd>PSL is the "code name" of pokemon conquest. This file contains the map data that you can edit on this page, <strong>EXCEPT THE 3D MODEL</strong>. That is, locations of gimmicks, pokemon, terrain types, elevation values etc.</dd>
  <dt>PAC</dt>
  <dd>PAC is the 3D model data as it is stored in the game in a single file. This does not include the data in the PSLM. This may be useful for moving maps, or as a convenient way of sharing your final results.</dd>
  <dt>OBJ</dt>
  <dd>OBJ is <a href="https://en.wikipedia.org/wiki/Wavefront_.obj_file">Wavefront OBJ</a>. This is a standard format that can be imported and exported from most 3D editors. It will actually export a collection of files all related to the OBJ.</dd>
</dl>

We will be exporting to OBJ. Once exported you will see a folder like this:

![image](https://user-images.githubusercontent.com/40903783/188470246-11ffa105-6022-4447-83a6-7abaf56ba467.png)

The files you see in this folder:

<dl>
  <dt>OBJ</dt>
  <dd>OBJ is <a href="https://en.wikipedia.org/wiki/Wavefront_.obj_file">Wavefront OBJ</a>.</dd>
  <dt>MTL</dt>
  <dd>This is a <a href="https://en.wikipedia.org/wiki/Wavefront_.obj_file#Material_template_library">Wavfront Material Template Library</a>. This is a companion file to the OBJ, containing the materials used by model</dd>
  <dt>PNG</dt>
  <dd>These are the textures used by materials in the MTL</dd>
  <dt>NSBTA</dt>
  <dd>Nitro Sdk Binary Texture Animations: This is nintendo ds's UV animation format, e.g. moving lava. I haven't got an exporter working for these yet, so if you are just adding to an existing model the animations should continue to work, otherwise just omit this file before importing.</dd>
</dl>

## 2. Import into blender

The way you import into and export from blender is important, follow these steps carefully.

Launch blender and delete the default objects to have a clear scene:

<img src="https://user-images.githubusercontent.com/40903783/187244225-09f42d49-87f9-4eae-b383-622a672a48e7.png" height=300/>

You can open the obj in blender `File > Import > Wavefront (.obj)`:

![Screenshot (34)](https://user-images.githubusercontent.com/40903783/185902055-292ef18e-22e0-473f-b9a8-3c6c4828bbf0.png)

**THE SETTINGS ARE VERY IMPORTANT**:

The default settings should be correct, but make sure it says "split by objects"

<img src="https://user-images.githubusercontent.com/40903783/226457022-d453758d-afbf-45ce-9ed0-01c3c9ba01f7.png" height=400/>


Loaded correctly the scene should look like this.

<img src="https://user-images.githubusercontent.com/40903783/187246548-63771143-688d-47f4-8250-0ebd894e3dc2.png" height=400/>

View the textures on the texture paint tab:

![image](https://user-images.githubusercontent.com/40903783/185902568-9731a112-e955-44d7-8551-0610641ca69e.png)

The model is quite big, so it will likely look clipped. You, bagon, can increase the clipping distance with `View` and turn on the sidebar, then on the `View` tab of the sidebar, increase the clip end.

![image](https://user-images.githubusercontent.com/40903783/185903031-4e371571-0219-4100-a6f8-ce2ee58952d8.png)

## 3. Editing the model

I will show you some basic edits, but it is beyond the scope of this tutorial to properly teach you 3D modelling.

### Scale and orientation

- The PSLM defined in ranseilink is centered on your 3D model. 
- One square on the grid in RanseiLink is equivalent to 100x100m in the 3D model.
- If you assess the elevation map in RanseiLink, you will see that they tend to choose heights in specific steps, multiples of 12.5m.
- The orientation of the map in RanseiLink corresponds to +X an -Y in the 3D model:

![Screenshot 2022-09-02 194145](https://user-images.githubusercontent.com/40903783/188475228-7ba9e142-6d2d-4a85-b503-27e4f70b27c3.png)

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

## 4. Exporting from blender

`File > Export > Wavefront (.obj)`

The settings are once again very important.

"Objects as OBJ objects"

<img src="https://user-images.githubusercontent.com/40903783/226457363-b3802c7c-d6b1-4763-b493-ee2b02cb5dac.png" height=600/>


You should see the obj and mtl files appear. The textures will be wherever those files were located originally, and wherever you saved your custom textures too. Be careful moving the obj file around, since these may be relative paths. You can easily open the mtl file in a text editor and see, and change if necessary.

You open the .obj in a text editor to confirm things are looking right. If exported with the correct settings, you should see a `o` line for each object in blender: `o polygon0`, `o polygon1` etc.

## 5. Importing back into RanseiLink.

As mentioned earlier, decide whether you need to include or omit the NSBTA. Then proceed with importing.

Back on the map import/export tab in RanseiLink, choose the option `Import 3D Model From OBJ`. Pick the obj, and it will import it. Above it will now say "3D Model is Overwritten: true".

You will also want to modify the PSLM elevation and terrain to match your 3D model on the relevant tabs.

## 6. Hope it worked

<img src="https://user-images.githubusercontent.com/40903783/187272108-3a5a7dea-b12a-464e-9c36-77ded1cfe55b.png" height=300/>


