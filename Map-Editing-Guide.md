## Editing 3D Models of Maps

To edit 3D models of maps you will need [RanseiLink v5.0 or above](https://github.com/Deijin27/RanseiLink/releases/latest), as well as an external 3D modelling software. This guide will use [blender](https://www.blender.org/), but if you have experience with another software you should be able to get the job done with that too. 

Also make sure you have clicked the button **"Populate Graphics Defaults"** on the home screen of RanseiLink.

### 1. Exporting the model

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
