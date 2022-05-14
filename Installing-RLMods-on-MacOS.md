## Install .NET 6.0 Runtime

You only need the runtime to run RanseiLink-Console

https://dotnet.microsoft.com/en-us/download/dotnet/6.0

<img src="https://user-images.githubusercontent.com/40903783/163274613-a3ca2b60-8f10-4349-bb36-6177b2c3f88d.png" width=300/>

## Download RanseiLink-Console

You can find the latest release here:  
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/Deijin27/RanseiLink)](https://github.com/Deijin27/RanseiLink/releases/latest) 

From the assets list you want do download the one called `RanseiLink-Console-X.X.zip`

![image](https://user-images.githubusercontent.com/40903783/163281057-71f8cdf7-2be4-4bb4-8273-ef39403f562c.png)

Then unzip the downloaded file.

## How to use RanseiLink-Console

This is a console application, meaning you use it via a terminal window

1. Open a [terminal window](https://support.apple.com/en-gb/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/mac)
2. In the terminal window, navigate to the folder that contains the app files (specifically, RanseiLink-Console.dll). If the unzipped folder is on desktop, you would write the command and hit enter:  
`cd ~/Desktop/RanseiLink-Console-4.0`

3. Try a couple of tests to make sure you've navigate to the right location:
  - The command `ls` should list the files in the current directory. Confirm that this list contains RanseiLink.Console.dll
  - Type `dotnet RanseiLink.Console.dll`. The program should print out a list of commands that are available. This confirms that dotnet and ranseilink is up and running

4. The first command is populate graphics defaults. This is necessary for mods that modify images, It extracts certain files from the rom that are needed to convert images stored in mods to images used by the game. You will only ever need to run this once (except if future versions of RanseiLink require new information of course)  
Type the following command, and provide it with the file path of an unchanged rom.  
`dotnet RanseiLink.Console.dll populate graphics defaults "/Users/Someone/Downloads/Rom.nds"`

5. Next you need to import the mod you want to use.  
`dotnet RanseiLink.Console.dll import mod "/Users/Someone/Downloads/MyMod.rlmod"`  
This will automatically set select that mod ready for use in the next step, you can view the currently selected mod with the command  
`dotnet RanseiLink.Console.dll current mod`

6. Finally comes the time to patch the rom. Make sure to keep a copy of your unchanged rom safe somewhere else first.  
`dotnet RanseiLink.Console.dll commit mod "/Users/Someone/Downloads/rom-copy.nds"`

Done, your rom should now be patched with the mod you chose.