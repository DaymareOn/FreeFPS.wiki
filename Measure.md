Find out what's slow before you try to fix it.

Your screen can't show more frames per second than its refresh rate, for example 60 on a 60 Hz screen. That gives you a target.

Then find out what limits you, your CPU or your GPU, because what helps one often does nothing for the other. For the test, turn off VSync and any FPS limit, with [SSE Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705) installed because the physics break above 60 FPS without it. Then look at the GPU usage. Close to 100%, the GPU is the limit. Far below, it's usually the CPU.

When you compare, load the same save and stand in the same spot with the same weather. Wait until everything is loaded before you read the numbers, and look at the worst frames as well as the average. The average can be good while the game stutters a lot.

<a id="performance-monitor"></a>
### [Skyrim Performance Monitor 64](https://www.nexusmods.com/skyrimspecialedition/mods/3826)
*established*

Shows how much memory, VRAM, disk, CPU and GPU the game uses while you play, so you can see which one is the limit.


<a id="display-tweaks-osd"></a>
### [SSE Display Tweaks on-screen display](https://www.nexusmods.com/skyrimspecialedition/mods/34705)
*established*

If you already have [Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705), you don't need another FPS counter. It can show one in the corner of the screen, and warn you when the script engine has too much to do.


<a id="open-papyrus-profiler"></a>
### [Open Papyrus Profiler](https://www.nexusmods.com/skyrimspecialedition/mods/203327)
*experimental*

Shows which scripts take the most time, if you use [Open Papyrus](https://www.nexusmods.com/skyrimspecialedition/mods/202134).


<a id="papyrus-profiler"></a>
### [Papyrus Profiler](https://www.nexusmods.com/skyrimspecialedition/mods/82770)
*established*

Shows which scripts take the most time with the game's original script engine. It's mostly for mod authors, and it doesn't work with [Open Papyrus](https://www.nexusmods.com/skyrimspecialedition/mods/202134).


<a id="profiling-parser"></a>
### [Papyrus Profiling Parser](https://www.nexusmods.com/skyrimspecialedition/mods/39107)
*established*

Skyrim can write its own Papyrus profiling logs, but they're hard to read. This turns them into tables. It's mostly for mod authors.


<a id="latency-tester"></a>
### [Elephant's Script Latency Tester](https://www.nexusmods.com/skyrimspecialedition/mods/24124)
*established*

Shows how long your scripts wait before they run. Test before and after you add a mod with scripts, to see what it changes.


