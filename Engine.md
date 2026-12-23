Plugins that fix, speed up or replace parts of the engine, physics included.

<a id="skse"></a>
### [SKSE](https://skse.silverlock.org/)
*established*

You need it for most of this guide. Take the one that matches your game: 2.3.1 for 1.7.104, 2.2.6 for 1.6.1170, 2.2.6 GOG for GOG 1.6.1179, 2.0.20 for 1.5.97, or 2.0.12 for VR.


<a id="address-library"></a>
### [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444)
*established*

Most [SKSE](https://skse.silverlock.org/) plugins need it. For VR, take [VR Address Library](https://www.nexusmods.com/skyrimspecialedition/mods/58101).


<a id="engine-fixes"></a>
### [SSE Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230)
*established*

Fixes many bugs of the engine, and speeds up slow parts of it, like the one that makes the FPS drop around Riften because of distant trees. The download has a settings file for it, described at the end of the guide.


<a id="sse-fixes"></a>
### [SSE Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/10547)
*established*

Fixes the low FPS you can get with many plugins. You can use it with [Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230), which turns off its own version of whatever [SSE Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/10547) already handles. You need [DLL Plugin Loader](https://www.nexusmods.com/skyrimspecialedition/mods/10546), which you install by hand.

- **Versions:** 1.5.97, and a separate file for VR. There's no file for 1.6 or 1.7

<a id="display-tweaks"></a>
### [SSE Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705)
*established*

Lets you go above 60 FPS without breaking the physics. It also makes borderless windowed mode as fast as fullscreen, with less stutter and less input lag. One option of its ini file, PerformanceMode, is off by default. It gives your CPU less physics to calculate, but the physics are less precise. The author only recommends it for a slow computer whose CPU is the limit. Instead of this option, try [Multithreaded Physics NG](https://www.nexusmods.com/skyrimspecialedition/mods/200921), which shares the same work between several CPU threads. Its author recommends using it with [Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705). The settings file in the download is for G-Sync and FreeSync screens.


<a id="po3-tweaks"></a>
### [powerofthree's Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/51073)
*established*

Many bug fixes, and a few speedups in the experimental part of its settings. The settings file in the download turns three of these options on. The author says that they're untested and can have side effects, so turn them off if a new problem appears.


<a id="oar"></a>
### [Open Animation Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/92109)
*established*

Many animation mods need it. It doesn't add FPS. It loads its animations while the game starts, so they're ready when you play, but the start takes longer. On Reddit, [one player](https://www.reddit.com/r/skyrimmods/comments/1l5uc1l/) reached the main menu in 48 seconds, instead of 44 with [Dynamic Animation Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/33746). [Another one](https://www.reddit.com/r/skyrimmods/comments/1u0ymfg/), with a lot of animation packs, measured 8 minutes for [Open Animation Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/92109) alone. If [Load Time Profiler](https://www.nexusmods.com/skyrimspecialedition/mods/173928) shows that it takes long for you too, remove the animation packs you don't need. Install [Animation Queue Fix](https://www.nexusmods.com/skyrimspecialedition/mods/82395) with it. [Open Animation Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/92109) replaces [Dynamic Animation Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/33746) and also works with the mods made for that one, so don't install both. It doesn't replace [Pandora](https://www.nexusmods.com/skyrimspecialedition/mods/133232), [Nemesis](https://www.nexusmods.com/skyrimspecialedition/mods/60033) or [FNIS](https://www.nexusmods.com/skyrimspecialedition/mods/3038), which do another job.


<a id="animation-queue"></a>
### [Animation Queue Fix](https://www.nexusmods.com/skyrimspecialedition/mods/82395)
*established*

When lots of animations load at once, for example with [Open Animation Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/92109), they wait in a queue, and characters can stand in a T-pose meanwhile. This makes the queue go much faster. The page of [Open Animation Replacer](https://www.nexusmods.com/skyrimspecialedition/mods/92109) lists it as a requirement, unless you use its experimental setting that loads the animations only when they're needed.


<a id="animation-limit"></a>
### [Animation Limit Crash Fix SSE](https://www.nexusmods.com/skyrimspecialedition/mods/31146)
*established*

Too many animations can crash the game. [Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230) doubles the limit, and according to its author this fix still works above that. It's for [FNIS](https://www.nexusmods.com/skyrimspecialedition/mods/3038) and [Nemesis](https://www.nexusmods.com/skyrimspecialedition/mods/60033) users who have so many animations that the game still crashes with [Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230). If you only use [Pandora](https://www.nexusmods.com/skyrimspecialedition/mods/133232), you don't need it. With it, set bAnimationLoadSignedCrash to false in EngineFixes.toml.


<a id="hitch-hunter"></a>
### [Hitch Hunter and Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/194231)
*recent*

Shortens the freezes you get when, for example, a crowd of NPCs loads at once. It can also write a report that tells you which NPC, mod or file was involved in each one, so you know where to look.

- **Gain:** the worst frames go from 28.8 to 43.7 FPS (0.2% lows), while the average doesn't move

<a id="integrity-fix"></a>
### [Disabled Reference Integrity Fix](https://www.nexusmods.com/skyrimspecialedition/mods/175062)
*recent*

Some mods "delete" things by moving them far below the map, and that can cause micro-stutter. This corrects them while you play, without editing any plugin.

- **Versions:** 1.5.97 and 1.6.1170, untested on others

<a id="goats-helper"></a>
### [Goat's FPS Helper](https://www.nexusmods.com/skyrimspecialedition/mods/199063)
*recent*

If you use [RaceMenu](https://www.nexusmods.com/skyrimspecialedition/mods/19080), the game draws every overlay slot of every NPC, even the empty ones. This hides the empty ones. The number of slots is iNumOverlays in skee64.ini. The defaults are 6 for the body and 3 for hands, feet and face, and each slot you add costs FPS.

- **Gain:** from about 92 to 120 FPS in the Whiterun market, with many more overlay slots than usual
- **Versions:** tested on 1.6.1170, not for VR

<a id="crowd-engine"></a>
### [Crowd Engine - Mass Battles and Crowds](https://www.nexusmods.com/skyrimspecialedition/mods/202730)
*experimental*

For battles with dozens or hundreds of NPCs. It gives your CPU less to do for the NPCs that are far away or out of view, doesn't draw the empty overlay slots of [RaceMenu](https://www.nexusmods.com/skyrimspecialedition/mods/19080), and fixes crashes that come with big crowds. Most of this starts above 100 active NPCs or 25 fighters, and it also changes how NPCs choose their enemies. If you don't have such battles, you don't need it. [Goat's FPS Helper](https://www.nexusmods.com/skyrimspecialedition/mods/199063) works all the time, so keep it if you use [RaceMenu](https://www.nexusmods.com/skyrimspecialedition/mods/19080). It came out in December 2026.

- **Versions:** 1.5.97, 1.6.640, 1.6.659 (GOG), 1.6.1170, 1.6.1179 (GOG) and 1.7.104, with a separate beta for VR

<a id="multithreaded-physics"></a>
### [Multithreaded Physics NG](https://www.nexusmods.com/skyrimspecialedition/mods/200921)
*recent*

Makes Skyrim's own physics use several CPU threads. It helps when a lot of things move at once, and changes little the rest of the time. You can use it with [FSMP](https://www.nexusmods.com/skyrimspecialedition/mods/57339), which handles the physics of clothes and hair. The default is 2 workers, and 4 can give a little more on a CPU with many cores. If your Skyrim.ini has an iSimType line, remove it.

- **Gain:** with [SSE Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705), from 81-87 to 105-113 FPS while 120 bodies fall
- **Versions:** 1.5.97, 1.6.640, 1.6.1170, 1.7.104 and VR

<a id="inventory-lag"></a>
### [Inventory Lag Fix](https://www.nexusmods.com/skyrimspecialedition/mods/199697)
*recent*

For inventories with thousands of items. If yours opens instantly, you don't need it. [Menus Lag Fix](https://www.nexusmods.com/skyrimspecialedition/mods/202276) is a newer mod for the same problem. Use only one of the two.

- **Gain:** removes a freeze of several seconds with a huge inventory
- **Versions:** not VR

<a id="menus-lag"></a>
### [Menus Lag Fix](https://www.nexusmods.com/skyrimspecialedition/mods/202276)
*experimental*

Makes the game's inventory, container and merchant lists open faster when they're long, with [SkyUI](https://www.nexusmods.com/skyrimspecialedition/mods/12604) or without it. It does the same as [Inventory Lag Fix](https://www.nexusmods.com/skyrimspecialedition/mods/199697), and also speeds up the sorting of long lists and the armor ratings of the inventory and crafting menus. It came out in December 2026. You can remove it at any time, because it changes nothing in your save.


<a id="skyui-optimizer"></a>
### [SkyUI Inventory Optimizer](https://www.nexusmods.com/skyrimspecialedition/mods/192791)
*recent*

[SkyUI](https://www.nexusmods.com/skyrimspecialedition/mods/12604) goes through your whole inventory several times when you open it. With thousands of different items, the game freezes for a moment. This makes that freeze shorter, but doesn't remove it. It works on [SkyUI](https://www.nexusmods.com/skyrimspecialedition/mods/12604)'s part, and [Menus Lag Fix](https://www.nexusmods.com/skyrimspecialedition/mods/202276) on the game's part, so the author of [Menus Lag Fix](https://www.nexusmods.com/skyrimspecialedition/mods/202276) expects them to work together. It's made for [SkyUI](https://www.nexusmods.com/skyrimspecialedition/mods/12604) Community 6.11.

- **Versions:** tested by its author on 1.5.97 only, and by a player on 1.6.1170

<a id="speedyui"></a>
### [SpeedyUI](https://www.nexusmods.com/skyrimspecialedition/mods/198351)
*recent*

It's for smoother menus, not for more FPS. The menus are drawn at the frame rate of your game, and their animations keep their normal speed. It also has an "fps" mode, which makes them faster but can break some mods, so it's off by default. With that mode, you don't need [Smooth Interface](https://www.nexusmods.com/skyrimspecialedition/mods/1766) or [60 FPS Menus](https://www.nexusmods.com/skyrimspecialedition/mods/15154). [Menus Lag Fix](https://www.nexusmods.com/skyrimspecialedition/mods/202276) goes with it.

- **Versions:** 1.5.97, 1.6.1170 and 1.7.104

<a id="faster-objects"></a>
### [Faster Objects](https://www.nexusmods.com/skyrimspecialedition/mods/196070)
*recent*

Merges the small objects around you into a few big ones, and skips what's hidden behind a wall. Your first visit to a big dungeon takes it about 40 seconds of work in the background. You can use it with [SPS](https://www.nexusmods.com/skyrimspecialedition/mods/194164). [SPS](https://www.nexusmods.com/skyrimspecialedition/mods/194164) then hides the objects, and [Faster Objects](https://www.nexusmods.com/skyrimspecialedition/mods/196070) only merges them. On Reddit, some people gained FPS and others lost some, so compare with and without it.

- **Gain:** 9% to 47% fewer draw calls, and slowest frames 3% to 20% shorter

<a id="sps"></a>
### [Skyrim Performance Solution (SPS)](https://www.nexusmods.com/skyrimspecialedition/mods/194164)
*recent*

When your VRAM is full, it shrinks distant textures so the game stutters less, and loads them again at full size when you come closer. It also gives your CPU less to do. Like [eFPS](https://www.nexusmods.com/skyrimspecialedition/mods/54907), it reduces the draw calls, because it doesn't draw the objects hidden behind walls, houses or terrain. But it changes no game files and stores nothing in your save. It also reuses shadows. The VR version only has the textures and a part of the shadows. If your GPU is already at 100%, expect little difference. Someone on Reddit lost 10 FPS with it. Page Up turns it on and off, so you can compare in the same spot. Two options that save more draw calls are off by default, and you'll find them in its menu or its ini file. FarShadowCache reuses the distant shadows outdoors, so those of the trees stop moving with the wind. It needs game version 1.6 or later, and it stays off with [Bottled Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/192816). MainViewCulling stops drawing tiny distant objects, so you may see some of them appear as you come closer.

- **Versions:** 1.5.97, 1.6, 1.7, and a separate file for VR

<a id="cpu-optimizations"></a>
### [Skyrim CPU Optimizations](https://www.nexusmods.com/skyrimspecialedition/mods/203289)
*experimental*

Speeds up twelve of the slowest functions of the main thread. It came out in December 2026, and hasn't been fully tested with [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492) yet.

- **Gain:** 3.5% to 13.7% more FPS on average

<a id="survival-skse"></a>
### [Survival Mode Improved - SKSE](https://www.nexusmods.com/skyrimspecialedition/mods/78244)
*established*

Survival Mode rebuilt in C++, so it no longer uses the script engine. You still need the Survival Mode creation. It turns Survival on in new games, unless you set bAutoEnableSMOnNewGame to 0 in its ini file.

- **Versions:** not for the original 1.5.97, nor for VR

<a id="fsmp"></a>
### [FSMP - Faster HDT-SMP](https://www.nexusmods.com/skyrimspecialedition/mods/57339)
*established*

Physics for capes, clothes and hair. It replaces the original [HDT-SMP](https://www.nexusmods.com/skyrimspecialedition/mods/30872) and is much faster. Physics still cost FPS, and the lighter presets that come with it cost less. I'm one of its authors :)


<a id="gpu-smp"></a>
### [GPU SMP Physics NG](https://www.nexusmods.com/skyrimspecialedition/mods/199175)
*recent*

An add-on for [FSMP](https://www.nexusmods.com/skyrimspecialedition/mods/57339) that calculates the physics of hair and clothes on your GPU instead of your CPU. It helps most when there are many characters around you, and it's for a GPU that isn't already at 100%. Your mods work as they are, and [FSMP](https://www.nexusmods.com/skyrimspecialedition/mods/57339) keeps the physics that it can't do. Hair may fall a little differently. Install the beta of [FSMP](https://www.nexusmods.com/skyrimspecialedition/mods/57339) first.

- **Gain:** the physics of 30 characters take 4.9 ms per frame instead of 15.3, measured by its author, who has an RTX 5090
- **Cost:** a part of your GPU

<a id="cbpc"></a>
### [CBPC - Physics with Collisions](https://www.nexusmods.com/skyrimspecialedition/mods/21224)
*established*

Body physics with collisions, for SE, AE and VR. As with [FSMP](https://www.nexusmods.com/skyrimspecialedition/mods/57339), the less you simulate, the less FPS it costs.


