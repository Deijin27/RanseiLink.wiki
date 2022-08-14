This guide shows you how to retexture a battle map model using RanseiLink-Console-5.0-Beta

## 1. With whatever tool you like, extract the map PAC file.

You could use the console command: 
```
nds extract file "rom.nds" "graphics/ikusa_map/MAP00_00.pac"
```

Here I use nitro explorer 2b

![image](https://user-images.githubusercontent.com/40903783/184533139-b1246eb6-f0b1-40d7-8caf-f91599054687.png)

## 2. Unpack the pac archive file

```
pac unpack "MAP00_00.pac"
```

See the files

- bmd0 = model and materials  
- btx0 = texture and palette
- bta0 = texture animation? not present in all

## 3. Extract textures as pngs

Print command usage details

```
btx0 extract -h
```
The option `--debug` tells you information on the extracted textures.
The `--mode` is default "oneToOne" means there is one palette for one texture. For pokemon models this is different, but for battle maps the default onetoone is correct. So:

```
btx0 extract "0001.btx0"
```
See the extracted textures:

![image](https://user-images.githubusercontent.com/40903783/184533532-42ad915d-e388-4dcd-abce-82dd535596d3.png)

## 4. Edit the textures

Edit the textures as you wish, keep in mind you have palette count limits. In maps they use 256 color palettes for non-transparent images, and they use A3I5 for transparent images (32 colors, with 3-bit alpha channel stored per-pixel as opposed to in the palette).

The command `simplify palette <imagePath> <maxColors>` may help you simplify the image.

## 5. Create a new BTX0

```
btx0 generate "c:\folder\containing\pngs"
```

The options `--opacityFormat` and `--transparencyFormat` have defaults correct for the maps, the ones mentioned earlier.

## 6. Recreate PAC

Set up folder as it was before, but with your new btx0

![image](https://user-images.githubusercontent.com/40903783/184533815-3b9c8a49-0e61-4320-9f1f-453b2b21487e.png)

```
pac pack "c:\path\to\folder"
```
The command uses file order, and auto detects the file extensions to decide how to create the pac, so they need to be correct.

## 7. Reinsert the Pac into the rom

Reinsert with tool of your choice, or use command:

```
nds insert file "rom.nds" "graphics/ikusa_map/MAP00_00.pac" "c:\new\pac\file.pac"
```

## 8. Hope it worked
![retexture_successful](https://user-images.githubusercontent.com/40903783/184533959-d077c8fe-ddbd-42f8-9bfa-e9454494267e.png)

