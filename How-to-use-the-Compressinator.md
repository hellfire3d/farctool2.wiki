# Introduction
![](http://puu.sh/AaNYT.png)

With farctool2.1, there is a fancy new tool available in **Tools > The Compressinator..**

The Compressinator is a tool intended for the compilation of LBP Data files. 

# Explanation
As the game stands, it refuses to load data files which are not compressed in the many various formats LBP uses. The game stores its files by splitting them up into chunks of 32 kilobytes, compressing each chunk, then when called, decompressing and concatenating each chunk into a single file. The compressed files also contain a short header which details how many chunks are in each file, as well a magic number that tells the game which file format each is. Depending on file format, the header varies slightly. 

Because of this, it is difficult to edit or create new game data files and then load them into the game, as it's not time-worthy to edit compressed data and remaking the files by hand is tedious.

Farctool2 has the ability to generate these headers, split up your files and compress them into a 32-KiB chunked file just like the game. It also has the ability to regenerate a file 1:1, so you can decompress and then recompress a file from the game and end up with the same thing you started with. 

# How to use
## Input
To start, make sure you have a decompressed file of some sort. You can decompress any file LBP uses by using the Decompressinator (Not present in farctool2.1) or by using aluigi's tool [offzip](http://aluigi.altervista.org/mytoolz.htm#Offzip) with the command **offzip -a -1 file.in file.out 0**.

The Compressinator accepts quite literally any data file for input, so you can load a totally unrelated file and turn it into a level. _Don't assume that because the tool accepted your file, it will function in-game!_

## Output
Selecting an output file is self-explanatory. It is recommended that you don't overwrite another file in the case that something goes wrong.

## Kind
The kind will reflect the format that farctool2 will generate. If GTF is selected, it will convert information from a DDS file, if that is what you input.

## Version
This is where things get a little more complicated. If you use the Decompressinator on a file, you will receive (in the same directory) a .txt file that says the version number of the original file. It is IMPORTANT that you copy this information 1:1 from your original file because the version number is what tells the game how to parse its model/level/plan formats. If you replace the version number with something significantly higher or lower than the original data file contained, your game **WILL** crash.

If you don't want to use the Decompressinator, the version number is contained at 0x4, as demonstrated below:

![](http://puu.sh/AaOPm.png)

In the case of this image, the version number is **00000235**.

## Dependencies
This is where things are most complicated. Dependencies are **not** required, but they are **strongly recommended.** Dependencies are assets that are sent to the SPU and allocated specific importance over one another depending on file type and how much processing power is necessary from the PS3 to parse the data file. They are also the reason your level may fail to load if a required asset is not found. 

It is unknown if not having dependencies leaves a significant impact on the game, but presumably you should expect problems if you don't provide the game a dependency list in your file. The game can handle data files without dependencies fine, but the memory management will be poor, so you should expect crashes, slowdowns, memory management issues etc.

The Decompressinator will give you a dependency list you can simply copy-paste in a .txt file beside your decompressed file. If you change or add any assets to your level/plan/model/gmat/etc, you should update your dependency list to point to the new assets.

Dependencies should be stored like this:

`GUID|Affinity`

So for example, `00002B9E|00000007` would tell the game that the asset ``00002B9E`` (gamedata/gmat/palette_identity.gmat) is required, with the affinity **00000007**.

Affinity is basically an identifier for the type of file that will be loaded into memory. Here are some examples:
* .bik: `00000000`
* .fsb: `00000000` or `0000000A`
* .anim: `00000005`
* .bev: `00000018`
* .ff: `0000000B`
* .fnt: `0000000F`
* .gmat: `00000007`
* .mat: `00000010`
* .mol: `00000002`
* .mus: `00000000` or `00000028`
* .plan: `00000026`
* .tex: `00000001` 
* .bin: `00000009`
* .cha: `0000000C`
* .joint: `00000013`
* .farc: `0000003D`
* .smh: `0000002C`
* .mp3: `0000000A`
* .txt: `0000000D`

If your file type is not listed, you can find some more types of Affinities by checking some files with **Tools > Print Dependencies...** with a file selected.