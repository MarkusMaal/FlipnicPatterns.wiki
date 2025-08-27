The SST files start with a FpnSst00 header and these files contain various information about either the game or a specific stage and they are located in RES.BIN.

## Stage SST files

Inside the subdirectory corresponding to each stage, there is also an .SST file that has the same name as the subdirectory itself (e.g. if the directory is BOSS2\, the SST file would be BOSS2.SST). This is basically the file that tells the game what else it should load and how to use that data. This file starts with a table of contents, pointing to various sections, which we're going to explore here...

### *N

Any entry in TOC that ends with the letter N points to a list of names for something. This is useful, because elsewhere in the file, we reference these things by their ID, which corresponds to what order they appear in that list (e.g. if the list of names is CAM_PIN1.FPC, CAM_PIN2.FPC, CAM_PIN3.FPC, ..., the file corresponding to ID of 1 would be CAM_PIN2.FPC, as we start counting from 0).

* BALLN - List of models for the ball
* SKYN - Skybox
* CAMN - List of camera sequences (.FPC files)
* LIGHTN - List of light maps (.LIT files)
* PATHN - List of object movement paths (.FPD files)
* VABN - List of soundbanks (.HD/.BD file pairs), but we specify the ID explicitly on for each pair
* SEQN - List of MIDI sequences (.MID files), we also specify ID here as well, corresponding to a VAB pair
* INTN - List of voice-overs (.SVAG files in STR.BIN)
* IPUN - List of FMV filenames (.PSS files in STR.BIN), along with some flags and what type it is (there are low-res and hi-res FMVs)
* EFFN - List of effects (e.g. when you hit something and it plays a little animation)
* BOSSN - Unused, even on the BOSS stages
* FNTN - List of fonts, which in Flipnic also defines where the text would get displayed on the screen

### CAMD

Some data related to cameras, such as locking onto a target, not much known yet.

### GMK*

Anything that starts with GMK defines a gimmick, the suffix corresponds to either an area code (e.g. 13140) or it may also be WALL or GRND (ground). These control various things about objects on a stage, such as...

* Name of the object that was defined in a .LAY file
* The type of interactibility (is the object a flipper, bumper, slingshot? etc)
* Physics values (bounciness, friction)
* Flipper rotation angle
* Controller button
* Sound effect

### KUIDX

List stage area codes with a prefix KU_ to make them accessible with indicies. Swapping the order here would swap one area with another.

### KUINF

Some information about the specific area, mainly related to physics.

### DRAWD

This sets the draw distance and there's also a flag you can set here to mirror the stage.

### LNEWARP

Defines which area(s) to load when going through specific lanes. Up to 4 areas can be loaded at once and they are referenced by indicies.

### EVENT

This is basically a proprietary system to call game functions, such as toggling stuff on the stage, playing sounds, FMVs, displaying countdowns, texts, increasing score, teleporting to a specific area, etc when specific conditions are met. It's mostly magic numbers, so it's kind of a pain to reverse engineer, but some things have been figured out, as documented in [sst.hexpat](https://github.com/MarkusMaal/FlipnicPatterns/blob/main/patterns/sst.hexpat) on the FlipnicPatterns repository.

## Special SST files

There are a few SST files, which aren't inside a stage subdirectory. Here's what they are used for:

* DEFSAVE.SST - Contains default ranking data (i.e. names, scores, combos, etc.)
* FNECMN.SST - Metadata about the stages, such as their directory names, IDs, etc.