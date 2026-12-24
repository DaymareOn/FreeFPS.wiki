Find out what's slow before you try to fix it.

Your screen can't show more frames per second than its refresh rate, for example 60 on a 60 Hz screen. That gives you a target.

Then find out what limits you, your CPU or your GPU, because what helps one often does nothing for the other. For the test, turn off VSync and any FPS limit, with [SSE Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705) installed because the physics break above 60 FPS without it. Then look at the GPU usage. Close to 100%, the GPU is the limit. Far below, it's usually the CPU.

When you compare, load the same save and stand in the same spot with the same weather. Wait until everything is loaded before you read the numbers, and look at the worst frames as well as the average. The average can be good while the game stutters a lot.

<a id="performance-monitor"></a>
### [Skyrim Performance Monitor 64](https://www.nexusmods.com/skyrimspecialedition/mods/3826)
*Easy to undo* · *November 2016*

Shows how much memory, VRAM, disk, CPU and GPU the game uses while you play, so you can see which one is the limit.


<a id="display-tweaks-osd"></a>
### [SSE Display Tweaks on-screen display](https://www.nexusmods.com/skyrimspecialedition/mods/34705)
*Removal not documented* · *April 2020*

If you already have [Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705), you don't need another FPS counter. It can show one in the corner of the screen, and warn you when the script engine has too much to do.


<a id="lag-goggles"></a>
### [LagGoggles](https://www.nexusmods.com/skyrimspecialedition/mods/201829)
*Removal not documented* · *December 2026* · *5.2% endorsed*

Colors the objects around you from green to red, depending on how heavy they are, and shows their triangles, draw calls and textures. It can also hide the heaviest models one after the other, and measure how many milliseconds you gain with each. Shift + F2 opens it.


<a id="nif-bench"></a>
### [NIF Bench](https://www.nexusmods.com/skyrimspecialedition/mods/198489)
*Easy to undo* · *November 2026* · *7.5% endorsed*

A plugin for Mod Organizer 2.5. Lists your heaviest models, textures, mods and places on the map, archives included, without changing your files. Use its numbers to compare mods, not to predict your FPS. [NIF Performance Analyzer](https://www.nexusmods.com/skyrimspecialedition/mods/169590), by the same author, also finds missing textures, and the models that use a texture. It only reads loose files, but one version works without [MO2](https://www.nexusmods.com/skyrimspecialedition/mods/6194).


<a id="vram-analyzer"></a>
### [VRAM Texture Analyzer](https://www.nexusmods.com/skyrimspecialedition/mods/161383)
*Easy to undo* · *October 2025*

Lists how much VRAM the textures of each mod need, archives included. Its page calls a total above 8 GB too much, but the game only loads some of your textures at a time. Use it to compare your mods.


<a id="load-profiler"></a>
### [Load Time Profiler](https://www.nexusmods.com/skyrimspecialedition/mods/173928)
*Easy to undo* · *March 2026* · *4.0% endorsed*

Shows how long each plugin and each [SKSE](https://skse.silverlock.org/) mod takes when the game starts, and also where the time goes when you load a save. When the main menu opens, you find the report of the start in the LoadTimeProfiler folder, next to the [SKSE](https://skse.silverlock.org/) plugins. If you have [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352), you can also watch it in the game. You can install or remove it at any time.


<a id="open-papyrus-profiler"></a>
### [Open Papyrus Profiler](https://www.nexusmods.com/skyrimspecialedition/mods/203327)
*Removal not documented* · *December 2026* · *4.5% endorsed*

Shows which scripts take the most time, if you use [Open Papyrus](https://www.nexusmods.com/skyrimspecialedition/mods/202134).


<a id="papyrus-profiler"></a>
### [Papyrus Profiler](https://www.nexusmods.com/skyrimspecialedition/mods/82770)
*Baked in saves* · *January 2023*

Shows which scripts take the most time with the game's original script engine. It's mostly for mod authors, and it doesn't work with [Open Papyrus](https://www.nexusmods.com/skyrimspecialedition/mods/202134).


<a id="profiling-parser"></a>
### [Papyrus Profiling Parser](https://www.nexusmods.com/skyrimspecialedition/mods/39107)
*Easy to undo* · *August 2020*

Skyrim can write its own Papyrus profiling logs, but they're hard to read. This turns them into tables. It's mostly for mod authors.


<a id="latency-tester"></a>
### [Elephant's Script Latency Tester](https://www.nexusmods.com/skyrimspecialedition/mods/24124)
*Baked in saves* · *March 2019*

Shows how long your scripts wait before they run. Test before and after you add a mod with scripts, to see what it changes.


