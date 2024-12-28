# Introduction
Hello, this is a collection of small python skripts that together with some other requirements enable you to add voiceacting to your units in Warhammer 40000 Gladius - Relics of War. The following is a short summary of how to use this tool and the general requirements. Further down will be a more detailed description of the scripts at hand later down the line.

### Soundfiles
As long as its up, soundfiles can be found HERE: https://github.com/DowSoundFiles/SoundFiles

## Contents of this Repository
### Usage required
* InputWav - folder to place the soundfiles you need
* InputXML - folder to place the units XML-files in
* output - folder where the build mod will be in after you completed all steps
* copyFDAfiles.py - script to copy some files and rename them for later use
* silent.wav - backup of a .wav file that also exists in the "InputWav"-folder
* Soundconfig.xml - xml that is used to configurate the soundmod
* Soundmodbuilder_v1.2.py - script to actually build the soundmod

### Usage Optional
* Config-Templater.py - script to create your own Soundconfig.xml-template in case you want to use this for your very own soundmod
* Soundconfig_template.xml - an example of said Soundconfig.xml-template
* SoundconfigWithTyranids.xml - optional Soundconfig that also features voices for the Tyranids

## Requirements to use this
* As long as it works, the soundfiles can be found here: https://github.com/DowSoundFiles/SoundFiles Otherwise: For the **Soundfiles** we need the Dawn of War **basegame, dark crusade & soulstorm** expansion (or someone who can give you the SGAs ;) ).
* To **extract the soundfiles** we need "Corsix's Mod Studio": [http://modstudio.corsix.org/](http://modstudio.corsix.org/)
* To **convert the soundfiles to .wav** we need "DoW_Sound_Export". The old link is dead but it can be found in these posts: [modDB discussion](https://www.moddb.com/mods/ultimate-apocalypse-mod/forum/thread/music-of-battle) or [reddit link](https://www.reddit.com/r/dawnofwar/comments/ibcial/how_do_i_extract_sound_effects_from_dawn_of_war_1/)
* To run the **.py scripts** we need "Python3": [https://www.python.org/](https://www.python.org/)

## Why did I make this?
I like the Dawn of War voiceacting a lot and while I greatly enjoy Warhammer 40000 Gladius - Relics of War, without voiceacting there was something missing. I created this soundmod for my own but figured there should be more people out there who would love to see the Dawn of War voiceacting in this. Since I don't own the copyright to the Dawn of War soundfiles, I figured this would be a way to let others profit from this. It also gives you the ability to easily create your own soundmod, adapt the soundmod to new patches and to have a non-english voiceacting easily available. Notice that there is already a custom voiceacting mod out there [too many voices by TOFFster](https://steamcommunity.com/app/489630/discussions/7/1777136225045970051/)

## Whats the general state of this tool?
More on that further down in the FAQ / additional information will be added later as well.

## How to use this
You find each .sga archive with the soundfiles in the directory of the corresponding Dawn of War expansion/base game
* The Dawn of War base game soundfiles are in the "W40kData-Sound-Speech.sga"
* The Dark Crusade soundfiles are in the "DXP2Data-Sound-Speech.sga"
* The Soulstorm soundfiles are in "W40kData-Sound-Speech.sga". While its the same name as the base game it contains different files!

### Preparation
1. Download this repository and unpack it somewhere on your computer
2. locate the the files that contain the voicelines from the Dawn of War games. I suggest to copy them into a separate folder for easier use.

### Corsix's Mod Studio
3. Use "Corsix's Mod Studio" to unpack each .sga into its own folder:

![Corsix step 1](https://i.imgur.com/MrT0dLh.png)
![Corsix step 2](https://i.imgur.com/4XmDzGO.png)

### Convert to fda to .wav
4. To collect the files from each archive, move "copyFDAfiles.py" into the folder, this should looks something like this:
![](https://i.imgur.com/ltQhdar.png)
5. run "copyFDAfiles.py" you now got a folder named "output.folder" which contains all the .fda-files we unpacked. This are the soundfiles we need, we however have to convert them to .wav first.

6. move all the files from "output.folder" into the folder of the "DoW_Sound_Export":
![](https://i.imgur.com/UokNE10.png)

7. Run the "fda to aifc to wav.cmd". I recommend using rightclick->order files by->type so you have an easier time to collect all the .wav files

### Building the Soundmod
8. Run "Soundmodbuilder_v1.2.py" so all the required directories are created. You will get an error but you don't have to worry about it, simply move on to the next step.
9. Move all .wav-files to the "InputWav"-Folder of the actual DoW Soundmodbuilder
10. Go to steamapps\common\Warhammer 40000 Gladius - Relics of War\Data\World\Units, select all folders and copy them into "InputXML"-folder of the DoW Soundmodbuilder. It should look like this:
![](https://i.imgur.com/j6CUen7.png)
11. In the DoW Soundmodbuilder-directory, copy the "silent.wav" into the "InputWav"-folder if it isnt already there
12. Depending on the language of your Dawn of War install you might have to make some adjustments to the Soundconfig.xml in the base directory of the mod. The Soundconfig provided is for english, additional configurations can be found in 'SoundConfigs/[language]'. Replace the Soundconfig.xml in the base directory. If there is no Soundconfig.xml for the language of your Dawn of War install you will have to make some adjustments yourself.
13. Run "Soundmodbuilder_v1.2.py"
14. Create a folder in "Documents\Proxy Studios\Gladius\Mods" with whatever name you want
15. Move contents of the "output"-folder of the DoW Soundmodbuilder into the created folder("Documents\Proxy Studios\Gladius\Mods\[NameOfYourChoice]\Data"
16. Enjoy your game

### Gamepatches
As of Version 1.2 of the Soundmodbuilder, you no longer need to rebuild the mod after each update. If you used this mod before the release of 1.2, simply download "Soundmodbuilder_v1.2.py", replace "Soundmodbuilder.py" with it. Delete everything in the 'output' folder. Download the updated 'Soundconfig.xml' and replace the old to add voicelines to the new Assault Pack units. Then simply run "Soundmodbuilder_v1.2.py" and install the mod as usual. It is important that you delete the old mod from '\Documents\Proxy Studios\Gladius\Mods\' as well.

## Completion status
Currently all Factions except Tyranids got voicelines assigned via the "Soundconfig.xml". The only unit missing voicelines is the Weirdboy from the Orks. With the "SoundconfigWithTyranids.xml" Tyranids get voices as well, but you need to collect the required Starcraft and Starcraft 2 audiofiles on your own until I found a easy way to extract them and make a guide for it / find a guide for it. The sounds from the original Starcraft are easy to aquire, the program that is used to get the Starcraft 2 sounds does crash randomly on extraction.

A detailed description of what soundfiles where used for what unit might get added later depending on how big the interest in this is.

## FAQ
* Why do I need the Dawn of War games for this? - I didn't feel like getting my stuff taken down because of copyright
* Why no Tyranid voiceacting? - There is a config for tyranid voiceacting as well. however it uses sounds from starcraft broodwar and starcraft 2 as there are no Tyranids in the original Dawn of War. Since I already put up a barrier by requiring the original Dawn of War and expansions I didnt feel like putting up another roadblock. Also the extraction of the SC2 soundfiles proved to be far more painful and dirty. I thought about using the Tyranids from Dawn of War 2 but that would be putting up another roadblock instead. I also run into some problems with the Dawn of War 2 soundfiles as well as their quality being noticable worse
* Will this work with language X? - This should work with every language that Dawn of War has voicelines in. However since the amount of voicelines might differ from each localized version, you might have to make adjustments to the config. This first version was created with the german soundfiles as a template, I will hopefully get the time to test a english config soon© but feel free to send me / upload a working one if you cant wait.