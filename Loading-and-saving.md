Shorter startup, loading screens and saves.

<a id="slack"></a>
### [S.L.A.C.K. - Save and Load Accelerator for SKSE Cosaves](https://www.nexusmods.com/skyrimspecialedition/mods/163969)
*Easy to undo* · *Crashes reported* · *November 2025*

Your [SKSE](https://skse.silverlock.org/) mods keep their data in a file next to your save, and a file of a few megabytes can take seconds to write. This makes it faster. Some players report crashes, for example when they load a save in the middle of a game. For one of them, they stopped without the mod.

- **Gain:** the [SKSE](https://skse.silverlock.org/) part of a save is written up to 150 times faster, and loaded up to 15 times faster

<a id="seamless-saving"></a>
### [Seamless Saving](https://www.nexusmods.com/skyrimspecialedition/mods/173161)
*Removal not documented* · *Can damage saves* · *Crashes reported* · *February 2026* · *2.5% endorsed*

Speeds up the game's own save, while [S.L.A.C.K.](https://www.nexusmods.com/skyrimspecialedition/mods/163969) takes care of the [SKSE](https://skse.silverlock.org/) one, so you can use both. Don't use it with [Open Papyrus](https://www.nexusmods.com/skyrimspecialedition/mods/202134), your saves would be missing data. It changes how the game writes your saves, so keep backups. Some players report crashes when they save.

- **Gain:** the script part of a save takes up to about 89% less time

<a id="ini-redirector"></a>
### [PrivateProfileRedirector SE](https://www.nexusmods.com/skyrimspecialedition/mods/18860)
*Removal not documented* · *Breaks a feature* · *July 2018*

Skyrim reads its ini files again and again when it starts. This keeps them in memory. It sometimes reveals bugs that other mods already had, so a new problem may not come from it. The overlay of MSI Afterburner and RivaTuner stops working with it, so you can't use it to read your FPS. In some languages, the text of a few mods is also garbled.

- **Gain:** my game started in 3 min 05 s instead of 3 min 52 s, with 664 mods, in 2021

<a id="crdw"></a>
### [Cached Recursive Directory Walk](https://www.nexusmods.com/skyrimspecialedition/mods/186434)
*Removal not documented* · *Breaks a feature* · *July 2026* · *2.1% endorsed*

At each start, Skyrim goes through all the folders of your loose files. This saves the list instead, so the more loose files you have, the more it helps. It doesn't replace [PrivateProfileRedirector](https://www.nexusmods.com/skyrimspecialedition/mods/18860), which does something similar for the ini files, so you can use both. Say Yes when it offers to rebuild the list after you've added a mod or run [Pandora](https://www.nexusmods.com/skyrimspecialedition/mods/133232), [Nemesis](https://www.nexusmods.com/skyrimspecialedition/mods/60033), [FNIS](https://www.nexusmods.com/skyrimspecialedition/mods/3038) or [BodySlide](https://www.nexusmods.com/skyrimspecialedition/mods/201). On [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194), [Automatic CRDW](https://www.nexusmods.com/skyrimspecialedition/mods/189151) does it for you. With [Faster USVFS](https://www.nexusmods.com/site/mods/2530) or [Parallel USVFS](https://www.nexusmods.com/site/mods/2690), you can use its ACCELERATE mode instead. It keeps no list, so there's nothing to rebuild. In CRDW.ini, set Mode to ACCELERATE and ShowPopUp to false, and don't install [Automatic CRDW](https://www.nexusmods.com/skyrimspecialedition/mods/189151), which would change the mode back. If the list is out of date, new armors and objects are invisible in the game.

- **Gain:** from 3 min 38 s to 36 s to start, with 409,811 loose files

<a id="automatic-crdw"></a>
### [Automatic CRDW (Faster Load Times)](https://www.nexusmods.com/skyrimspecialedition/mods/189151)
*Easy to undo* · *August 2026* · *0.9% endorsed*

A plugin for [Mod Organizer 2](https://www.nexusmods.com/skyrimspecialedition/mods/6194), made by another author, that you add to [Cached Recursive Directory Walk](https://www.nexusmods.com/skyrimspecialedition/mods/186434). That mod asks at each start whether to rebuild its list. This one answers for you: it rebuilds the list when your mods or your load order have changed, and uses the saved list otherwise. Each [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194) profile has its own list. Extract it into the folder of ModOrganizer.exe, because it doesn't work when you install it like a normal mod. If you change files by hand or run a tool without [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194), ask for a rebuild in the Tools menu.

- **Versions:** mostly tested on AE. On 1.5.97, take the SE file of [Cached Recursive Directory Walk](https://www.nexusmods.com/skyrimspecialedition/mods/186434)

<a id="pandora"></a>
### [Pandora Behaviour Engine Plus](https://www.nexusmods.com/skyrimspecialedition/mods/133232)
*Removal not documented* · *Crashes reported* · *Breaks a feature* · *November 2024*

With some animation mods, you have to run a program like this one each time you change them, before you start the game. [Pandora](https://www.nexusmods.com/skyrimspecialedition/mods/133232) does the same work as [Nemesis](https://www.nexusmods.com/skyrimspecialedition/mods/60033) and [FNIS](https://www.nexusmods.com/skyrimspecialedition/mods/3038), and it's made to finish sooner. Its wiki says that it supports all the [Nemesis](https://www.nexusmods.com/skyrimspecialedition/mods/60033) mods and most of the [FNIS](https://www.nexusmods.com/skyrimspecialedition/mods/3038) ones, except the features that a newer mod replaces, such as [FNIS](https://www.nexusmods.com/skyrimspecialedition/mods/3038) Sexy Move and PCEA. When you change to it, turn off the files that [Nemesis](https://www.nexusmods.com/skyrimspecialedition/mods/60033) or [FNIS](https://www.nexusmods.com/skyrimspecialedition/mods/3038) made, run [Pandora](https://www.nexusmods.com/skyrimspecialedition/mods/133232), and keep the files that it makes turned on. You wait less before you can play, but the game itself doesn't start faster. Some players report crashes with its patch for [XPMSE](https://www.nexusmods.com/skyrimspecialedition/mods/1988). Others report broken animations since version 5, mostly when casting spells or sneaking.


<a id="faster-usvfs"></a>
### [Faster USVFS](https://www.nexusmods.com/site/mods/2530)
*Changes your files* · *November 2026* · *7.9% endorsed*

USVFS is the part of [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194) that makes the game see your mods as if they were in its folder. This version goes through the folders of your mods much faster, so the more loose files you have, the more it helps. It's an unofficial alpha, and it isn't installed like a mod. Close [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194), then extract the archive into the folder of [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194). Its author recommends the ACCELERATE mode of [Cached Recursive Directory Walk](https://www.nexusmods.com/skyrimspecialedition/mods/186434) with it. [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194) crashes when it starts if you also have [MO2-DownloadManager-Fix](https://github.com/nwn900/MO2-DownloadManager-Fix) v1.

- **Gain:** the game starts in about half the time for its author, with 529 plugins
- **Backup:** Copy the usvfs files of [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194) first. To go back, close [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194) and put them back.
- **Versions:** only with [Mod Organizer 2](https://www.nexusmods.com/skyrimspecialedition/mods/6194)

<a id="parallel-usvfs"></a>
### [Parallel USVFS](https://www.nexusmods.com/site/mods/2690)
*Changes your files* · *December 2026* · *4.3% endorsed*

[Faster USVFS](https://www.nexusmods.com/site/mods/2530) with more speedups, for very big modlists. With Nolvus, its author saves 24 to 35 seconds more than with [Faster USVFS](https://www.nexusmods.com/site/mods/2530). It replaces the same files, so take only one of the two. Close [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194), then put the four files of the archive in their place. My times below go from the click on Run in [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194) until I'm in the game, with [Start On Save](https://www.nexusmods.com/skyrimspecialedition/mods/50054) loading my last save.

- **Gain:** my save is loaded in 1 min 56 s instead of 4 min 17 s, with 3,454 mods
- **Backup:** Copy the usvfs files of [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194) first. To go back, close [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194) and put them back.
- **Versions:** only with [Mod Organizer 2](https://www.nexusmods.com/skyrimspecialedition/mods/6194), and some of its speedups need version 2.5.2

<a id="faster-decompression"></a>
### [Faster Decompression](https://www.nexusmods.com/skyrimspecialedition/mods/174643)
*Removal not documented* · *March 2026* · *1.9% endorsed*

Skyrim unpacks its files with old libraries. This replaces them with modern, faster ones.


<a id="faster-cell-lookup"></a>
### [Faster Cell Lookup](https://www.nexusmods.com/skyrimspecialedition/mods/178777)
*Removal not documented* · *Crashes reported* · *April 2026* · *2.4% endorsed*

Most plugins lack a small index that helps the game find its cells. This builds it for you, so your first load is longer and the next ones shorter. Some players report crashes, or a loading screen that never ends, and it stopped when they removed it. One of them only had crashes together with [Skyrim CPU Optimizations](https://www.nexusmods.com/skyrimspecialedition/mods/203289).


<a id="loadaccel"></a>
### [LoadAccel](https://www.nexusmods.com/skyrimspecialedition/mods/193880)
*Easy to undo* · *October 2026* · *3.1% endorsed*

For load orders with thousands of plugins. Its author says that a normal one doesn't need it.

- **Gain:** up to 80 seconds less at startup, with 3,500 plugins
- **Versions:** 1.5.97, 1.6.640, 1.6.1170 and 1.7.104

<a id="faster-startup"></a>
### [Faster Save and Startup Loading](https://www.nexusmods.com/skyrimspecialedition/mods/201627)
*Removal not documented* · *December 2026* · *3.5% endorsed*

Speeds up many small steps of the startup and of the loading of saves. It's for big modlists. It works with [LoadAccel](https://www.nexusmods.com/skyrimspecialedition/mods/193880). If your game is on a hard disk, its page tells you which setting to turn off.

- **Gain:** 8 to 12 seconds less for its author, with the Nolvus and LoreRim modlists

<a id="asset-prefetcher"></a>
### [Asset Prefetcher](https://www.nexusmods.com/skyrimspecialedition/mods/202056)
*Easy to undo* · *December 2026* · *1.8% endorsed*

Remembers which files the game reads when you load a save in a place, and reads them ahead of time when you load a save there again. It changes nothing for fast travel or doors. It's by the author of [Faster Save and Startup Loading](https://www.nexusmods.com/skyrimspecialedition/mods/201627), and you can use both.

- **Gain:** about 20 seconds less for its author, with a big modlist

<a id="faster-loadscreens"></a>
### [Faster Loadscreens](https://www.nexusmods.com/skyrimspecialedition/mods/182852)
*Baked in saves* · *Crashes reported* · *June 2026* · *3.1% endorsed*

Shorter loading screens and fades. It also starts loading what's behind a city gate when you get close to it. Some players report a crash at startup, or a freeze.


<a id="faster-textures"></a>
### [Faster Textures](https://www.nexusmods.com/skyrimspecialedition/mods/198583)
*Easy to undo* · *November 2026* · *4.1% endorsed*

Loads a small version of the large textures first, and the details afterwards.

- **Gain:** loading screens 32% to 53% shorter
- **Cost:** textures can take a moment to get sharp

<a id="faster-archives"></a>
### [Faster Archives](https://www.nexusmods.com/skyrimspecialedition/mods/197523)
*Changes your files* · *Breaks a feature* · *October 2026* · *3.7% endorsed*

Repacks your archives so that the game can use all your CPU cores to open them. Someone on Reddit ended up with corrupted archives, corrupted backups, and about 300 mods to download again. Put the originals back before you use [Wabbajack](https://www.wabbajack.org/) or a downgrade patcher. Some players also got broken textures or lost mod features after repacking, so check your game before you delete your copy.

- **Gain:** big files unpack 2 to 4 times faster
- **Cost:** it rewrites your archives, and they take more disk space
- **Backup:** Copy your archives somewhere else first, and don't count only on the backup that it makes.

<a id="faster-file-copy"></a>
### [Faster File Copy](https://www.nexusmods.com/skyrimspecialedition/mods/175531)
*Removal not documented* · *Breaks a feature* · *March 2026* · *1.2% endorsed*

Keeps files unpacked, on disk and in RAM. It's for slow CPUs with plenty of RAM. It leaves your archives as they are, so it's the safer choice of the two. If you have [Faster Archives](https://www.nexusmods.com/skyrimspecialedition/mods/197523), you don't need it. On Linux with Proton, some players report that it prevents other [SKSE](https://skse.silverlock.org/) plugins from loading.

- **Cost:** a quarter of your RAM by default, and some disk space

<a id="special-k"></a>
### [Special K](https://www.special-k.info/)
*Removal not documented*

Its texture cache saves some time when you fast travel or change zones. It doesn't work with [ENB](http://enbdev.com/news.html), and [Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705) already has some of its other features.


<a id="start-on-save"></a>
### [Start On Save](https://www.nexusmods.com/skyrimspecialedition/mods/50054)
*Removal not documented* · *May 2021*

Loads your last save when the game starts, so you don't have to wait for the main menu.


<a id="get-on-with-it"></a>
### [Get On With It](https://www.nexusmods.com/skyrimspecialedition/mods/1125)
*Easy to undo* · *Breaks a feature* · *October 2016*

Skips the animation of doors opening, and goes directly to the loading screen. With [Glorious Doors of Skyrim](https://www.nexusmods.com/skyrimspecialedition/mods/32376), some players report doors without handles. There is a newer [patch](https://www.nexusmods.com/skyrimspecialedition/mods/178937) for the two together.


<a id="quickloot"></a>
### [QuickLoot IE](https://www.nexusmods.com/skyrimspecialedition/mods/120075)
*Baked in saves* · *Crashes reported* · *May 2024*

Shows what's in a chest and lets you take it without opening the menu. If you prefer the normal menu, [Instant Container Access](https://www.nexusmods.com/skyrimspecialedition/mods/6851) only skips the opening animation. Some players report crashes when they look at certain bodies.

- **Versions:** 1.5.97 to 1.6.1179, and you need [BEES](https://www.nexusmods.com/skyrimspecialedition/mods/106441) before 1.6.1130

<a id="no-fade"></a>
### [Remove Loading Fade to Black](https://www.nexusmods.com/skyrimspecialedition/mods/23743)
*Easy to undo* · *February 2019*

Removes the slow fades to black around loading screens. It comes as a SkyrimCustom.ini, so if you already have one, copy the lines into it instead of replacing it. [Faster Loadscreens](https://www.nexusmods.com/skyrimspecialedition/mods/182852) shortens the fades too.


