***Editing is not supported in console yet. To edit images use https://github.com/Deijin27/RanseiLink/releases/tag/v4.0-beta***

This is a walkthrough of editing images of the "graphics/still" folder using RanseiLink console.

It assumes you already have .NET 6.0 installed.  
https://dotnet.microsoft.com/en-us/download/dotnet/6.0/runtime

## Installing RanseiLink Console and running commands

1. Go here: 
2. Download the file called "RanseiLink-Console.zip"
3. Unzip if with something like [7zip](https://www.7-zip.org/).
4. Open up a console (windows poweshell, windows command prompt, linux console, mac console, etc.)
5. Navigate in the console to the directory containing "RanseiLink.Console.dll", for example in powershell:  
`cd "C:\somewhere\RanseiLink-Console-4.0-beta-4"`  
(tip for windows, you can get the paths of the file in windows 11 by right clicking, but in windows 10 you will need to hold the Shift key when right clicking.)
6. Now to test you're in the right place you can type `dotnet RanseiLink.Console.dll -h` and you should see a list of all the available commands
7. To run a command you type `dotnet RanseiLink.Console.dll <command>`.  
I will omit the "dotnet RanseiLink.Console.dll" part from here on to save horizontal space.

## 1. Extract the graphics folder

To get started it's useful to extract the entire graphics folder rather than picking out files one by one.

To do this, use the command (where <NdsPath> is the file system path of your rom):

```
nds extract folder "C:\somewhere\rom.nds" -f "graphics"
```

In there you should see the "still" folder which is where the still images are.

## 2. Extacting PNGs

For this example, we will use the folder "stl_busho_ci"

First we need the NCER file which is inside "stl_busho_ci.G2DR". "stl_busho_ci.G2DR" is a link archive, so we can unpack it with the command:

```
link unpack "C:\somewhere\stl_busho_ci.G2GR"
```

In the unpacked folder, you will see the file we need "0002.ncer"

No we run the command to extact the pngs from the dat files. You pass the file paths in the order: data, info, ncer

```
stl unpack "C:\somewhere\StlBushouCITex.dat" "C:\somewhere\StlBushouCITexInfo.dat" "C:\somewhere\0002.ncer"
```

> _**IMPORTANT**_: The files in the example above are not tiled. Some files are tile-based, so you will need to include the tiled flag in the command. Usually it seems that an image is tiled if the .dat files don't have "Tex" in the name. You'll know if you've done it wrong because the exported images will look fuzzy.
> Just add `--tiled` to the end of the command if it's tiled.

The exported folder should contain all the pngs of the images.
You may see blank images, these are placeholders, you can replace them with actual images if you like; if you do you will need to remember to insert the modified info file created in step 4.

## 3. Editing the images

When editing the images, make sure to:

- not edit the file names
- keep everything in png format
- keep in mind that there is no semi-transparency, there is only completely-opaque or completely-transparent
- make sure the only things in the folder are what you want to be put into the game

You don't need to worry about the number of colours, there's a handy command for that.

Once you've edited an image, if you've added new colors, or even completely changed the image, you will want to run the palette simplifier command on your image.

```
simplify palette "C:\somewhere\0000.png" 256
```

You pass the command the path of the image, and a number that is the maximum number of colors you want to allow in the image.
The stl images use a palette with up to 256 colors, so you provide the number 256.
If simplification is not necessary the program will inform you, otherwise it will ouput a file "00000 - Simplified.png" that has the required fewer number of colors, while changing the image as little as possible. You can assess the image to see if you're happy with the result. If so, delete the original, and rename the simplified file to have the name of the original.

## 4. Putting things back into the game

Once you're done your edits, can pack the pngs back up into a data file with the following command:

***remember the `--tiled` option if the images were tiled***

```
stl pack "C:\somewhere\folderContaningPngs" "C:\somewhere\0002.ncer" 
```

This will output both an info and data file. If the image size, and number of images hasn't changed then you will only need to put the data file back into the game, otherwise the info file is also required.

You only need to put back files that have changed; to put this modified data file back into the game we will use the command:

```
nds insert file "C:\somewhere\rom.nds" "graphics/still/stl_busho_ci/StlBushouCITex.dat" "C:\somewhere\StlBushouCITex-NEW.dat"
```

## Done

Now you can load up the rom and see your changes.

![Player with a moustache](https://media.giphy.com/media/5nkbjXoxVAlb9ZfNXh/giphy.gif)
