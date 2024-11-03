# Installation:

### If you're on Windows, Mac or Linux:
1. Manually download a 3ds emulator for your operating system. For various reasons I'm not going to tell you which one is the best or where to get one, but a simple search will grant you plenty of results. Once that's done, run the emulator and add your game rom directory to it so that the game appears in the games list.

2. Next, **copy ALL the files and subfolders** ("UI" "CREATURES", "CUTSCENES" etc.) from the **0004000000054000** folder in the texture pack directory inside the _**user > load > textures**_ folder, into the **_custom textures directory_** for the game for your own region version, which you can access by opening up the emulator and right clicking on the game in the games list > "**Open Custom Textures Location**". This folder's name varies by region, and the numbers at the end define your region version. To clarify: ALL folders inside YOUR region version's folder MUST be copied over to ensure that everything will work properly, this includes the _**pack.json**_ file nested inside one of the folders inside the load folder itself. It's crucial, too.

You can tell which version you're using by the folder name of your custom textures directory;

**USA/NTSC Version = 0004000000054000**

**PAL/European version = 0004000000053F00**

3. Once the files have been copied over, make sure to enable "**Load Custom Textures**" in the **Graphics Settings > Advanced tab**, or else the custom textures won't load.

4. Next, set the "**Internal Resolution**" in the Graphics Settings to **a higher value than the default 1x** (start with 2x and increase from there, if it starts to lag lower the internal resolution again).

5. You must also make sure to _**DISABLE "Preload custom textures" in the emulator's Graphics Settings**_, since it's known to cause issues with custom textures and might cause stability problems or even crashes.

6. Lastly, you need to **bind your controller inside of the Controller Settings** (this differs depending on which controller you're using, so you need to set the bindings manually to which ever way fits your play-style the best. It's very easy to set this up in the input settings of most emulators, usually also with an "Auto Map" feature which binds the inputs automatically for you).

7. Enjoy!


IMPORTANT: If you want to bind the bottom touch screen to buttons on your controller, MAKE SURE to enable "Use button mapping" inside of the emulator Controls menu > Motion / Touch..., or else the bottom touch screen won't respond to any button inputs! That's it, enjoy!

**NO GAME ROM, EMULATORS OR GAME FILES ARE INCLUDED WITH THIS TEXTURE PACK. DO NOT ASK FOR THEM HERE OR ON DISCORD, OR YOU WILL BE MUTED.**



### For SteamDeck users:
The installation is slightly different, and there are two alternate ways to do it (one is a fair bit simpler than the other):


### Method #1- Using RetroDeck (might no longer work, but in case it works its the easiest method):
[Follow the instructions here](https://github.com/XargonWan/RetroDECK/wiki/Citra%3A-Texture-Packs) on how to install texture packs into RetroDeck (faster and simpler than installing manually). Make sure to disable "Preload custom textures" in the emulator Graphics Settings, or else the game might not start.



### Method #2-
The manual method: Go into desktop mode. First install a 3ds emulator manually (you will need to find and provide this yourself). If you installed an emulator using Flatpak or Emudeck, your directory will be located inside of ~/.var/app/org."emulatorname"."emulator"/data/"emulator-emu" - You must first [right click inside the emulator directory > Menu > Check the box for "Show Hidden Files"](https://i.imgur.com/NsIv3yl.jpg) or else you may not be able to access the emulator folder. This will make it possible to navigate to the necessary emulator folder. The rest of the installation is the same as for Linux/MacOS, which you can find above. Make sure to disable "Preload custom textures" in the emulator Graphics Settings, or else the game might not start.

​

## For Android users:
The process is very similar to that of Mac and Linux. First download the latest 3ds emulator apk, install it on your device and try running your game rom in it to make sure everything is working before installing the texture pack itself. Next, download the 1080p version of the texture pack on your device (the 4K version might not work on some android devices) and extract it using any .zip unarchival app (some android versions have this feature built in, whilst some require a third party app to unzip .zip files). Once that is done, open the texture pack folder and navigate to the user > load > textures folder.

Next, copy the folder called "0004000000054000" to this location on your device; Internal Storage/"emulatorname"-emu/load/textures

**IMPORTANT: If you are playing the European (PAL) version of the game, you MUST rename the folder from 0004000000054000 to 0004000000053F00 or else the custom textures won't display!**

Now finally, enable the "Load Custom Textures" option inside the Graphics Settings. Then set the "Internal Resolution" in the Graphics Settings to a higher value than the default 1x (start with 2x and increase from there, if it starts to lag lower the internal resolution again). Play and enjoy!

## ​Set a custom emulator icon (highly recommended):

You can easily replace the icon of any program you wish using a freeware tool called [ResourceHacker](https://www.angusj.com/resourcehacker/). It's old, and the website feels a bit sketchy, but the tool is clean and works really well. Simple start the tool and load the .exe you want to replace the icon for inside the tool, then navigate to the "Icon" folder, and right click the icon in the list (or several, if there are multiple). Select "replace icon" and select the icon (.ico, you can convert a .png into a .ico file for free using a plethora of free online tools out there) on your PC you want to use. Then save! Just because I'm cool like that, [here's an icon I've made myself you can use which has an appropriate theme](https://drive.google.com/drive/folders/17flbmD-ttUo0F6nMRs5yypOXp8Qa25Wy?usp=sharing).
​

## How do I get the game rom?

No game files are distributed with this texture pack, since that would be illegal. You need to get the game rom yourself. The legal way is to dump the game yourself from your own 3DS or 2DS console. [See these instructions!](https://3ds.hacks.guide/dumping-titles-and-game-cartridges.html)

 
If you encounter any issues with the texture pack please post them on [Discord](https://discord.gg/zk9Ypke)!
 

Enjoy!



# F.A.Q (Frequently Asked Questions):

## How do I set up 60 FPS?

It is possible to display at 60 & 120 fps using [Lossless Scaling](https://store.steampowered.com/app/993090/Lossless_Scaling/), a tool which can be bought on Steam (I'm not sponsored by them, but I like the tool). It can interpolate frames in-game to give the appearance of 60 fps or higher, without any of the drawbacks of a cheat code or patch. **There will be NO game breaking bugs or glitches using lossless scaling, as it's only active a post processing effect, but there will be some artifacts.**

**Here is some important information about using Lossless Scaling to get higher FPS:**

* **Artifacts may appear** when there is lots of sudden camera movements on screen.
* **The tool costs $6.99 on Steam** (a price worth paying in my opinion, since it works for any game)
* It is **only available on Windows**, and does not work on Linux or MacOS currently.
* **A somewhat modern GPU is required**, preferably an RTX or recent AMD GPU.

Whether or not it's worth getting is for you to decide! Of course, playing the game in it's intended frame rate is a perfectly good experience as well, so don't feel forced to use this tool to have a good time.

_Recommended settings in Lossless Scaling:_ [https://imgur.com/a/pDZFLHn](https://imgur.com/a/pDZFLHn)

**When Lossless Scaling is started, make sure that the "Scale" button is pressed and says "Upscaling" (when you press it it'll count down from 5 to 0, then start the effect).**

![](https://i.imgur.com/UUwEys9.png)

## The game crashes on startup! ("A fatal error occured" or something similar to that)

This can occur for various reasons:

* Generally, this error is most often caused by the save data folder being located too far into other folders, causing the character limit in Windows to get exceeded when the game is trying to load or save data. Try moving the whole texture pack folder out onto your desktop or some other folder close to the root drive and see if that fixes the issue!

* If that doesn't fix the problem, try uninstalling any other mods you may have installed.

* Check if “Preload Custom Textures” is enabled. If it is, try disabling it.

* If you’re using an NVIDIA Graphics Card, try updating your Graphics Card drivers through NVIDIA GeForce Experience.

* Try lowering the internal resolution in the Graphics Settings in the emulator.

* Try disabling “Load Custom Textures” in the Graphics Settings. If this solves your problem, please get in contact with me either through [Patreon Private Messages](https://www.patreon.com/henrikomagnifico) or on [Discord](https://discord.gg/henriko-magnifico-official-discord-246959068298608640).

* If nothing else works, please get in contact with me (see above!)

​

## Some textures are looking really weird / being replaced with other textures!

This is a known issue and is likely the result of a bug in emulator where custom textures don't load in at the correct locations if the amount of free memory is running low. The fix is surprisingly simple, just disable "Linear Filtering" inside of the emulator Graphics Settings and restart the game. Keep in mind that you should refrain from loading save states frequently, since it's prone to make the bug appear more frequently. You should only save and load the game through the in-game save system, if possible.

​

## Why is the game crashing / freezing on startup or after a while?

The most likely reason is because you have "Preload Custom Textures" enabled in the emulator Graphics Settings. This feature is known to be unstable at times and can cause issues like freezing and crashes. Try disabling this feature if it's enabled and see if this fixes the problem.

​

## My game is crashing at seemingly random instances / when entering a new scene or area!

This is usually caused by your graphics card not supporting OpenGL 3.3, possibly due to outdated graphics drivers, or a corrupt disk shader cache. It can be fixed by simply opening up the emulator Graphics settings, go to the "Advanced" tab and uncheck "Use Disk Shader Cache". Next, go to the "Enhancements" tab in the emulator Graphics settings and set the active Post-Processing Shader to "none (builtin)".

​

## Changelog:

1.1.0 (2021-06-16):

50+ new environment textures covering many stages!

Much improved (and simplified) installation process. It's practically click and play!

Fixed numerous bugs, including the infamous "black platforms" bug, Mario's miscolored face and more.

Added default controller presets for GameCube and Xbox gamepads.

Improved support for ReShade and post processing effects like Ambient Occlusion and Bloom.


1.0.0 (2020-07-01):

Initial release