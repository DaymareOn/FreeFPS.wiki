Your BIOS, Windows, CPU and disk.

Some of these aren't only for Skyrim, so they can help your other games too.

<a id="xmp"></a>
### [XMP or EXPO, in the BIOS](https://www.intel.com/content/www/us/en/gaming/extreme-memory-profile-xmp.html)
*established*

Without XMP (Intel) or EXPO (AMD), your RAM may run below the speed it's sold for. You enable it in the BIOS.


<a id="rebar"></a>
### [Resizable BAR (AMD Smart Access Memory)](https://www.nvidia.com/en-gb/geforce/news/geforce-rtx-30-series-resizable-bar-support/)
*established*

Lets the CPU access all of the GPU memory at once instead of 256 MB at a time. You enable it in the BIOS.


<a id="drivers"></a>
### [GPU drivers and their settings](https://www.nvidia.com/en-us/drivers/)
*established*

A driver update can fix bugs and add FPS. The driver's settings also have the low latency mode described in the Rendering section. Overclocking the GPU or the CPU can add FPS too, but it can make your PC unstable.


<a id="atlas"></a>
### [Atlas OS](https://atlasos.net/)
*experimental*

A modified Windows that runs fewer things in the background, to leave more of the PC to your games. Back up your PC before you install it.

- **Cost:** it modifies Windows deeply

<a id="priority"></a>
### [Skyrim Priority SE AE](https://www.nexusmods.com/skyrimspecialedition/mods/50129)
*established*

Gives Skyrim a higher CPU priority than your other programs. It helps when they use the CPU while you play, and changes little when they don't. On Windows 10 and older, it also has an optimization for hyper-threading.


<a id="affinity"></a>
### [xrayys optimized skyrim cpu balance](https://www.nexusmods.com/skyrimspecialedition/mods/46813)
*established*

A guide to choosing which CPU cores Skyrim uses. The effect depends on your CPU, so compare your FPS before and after. If your CPU has big and small cores, like most Intel ones since the 12th generation, a wrong choice can leave the game on the small, slower ones. The first sticky post of [Skyrim Priority](https://www.nexusmods.com/skyrimspecialedition/mods/50129) covers this too.


<a id="antivirus"></a>
### [Antivirus exclusions](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-exclusions-overview)
*established*

Your antivirus checks the files that the game opens, and a modded game opens a lot of them. In the comments of a mod, a player reported that startup took about twice as long when the mods folder wasn't in the exclusions. In Windows, the exclusions are in Windows Security, under Virus & threat protection, Manage settings. Add your mods folder and the folder of the game. Keep your downloads folder out of the exclusions, so that new files are checked before you install them.

- **Cost:** your antivirus no longer checks what's in these folders

<a id="nextgen-disk-cache"></a>
### [NextGen Disk Cache](https://www.nexusmods.com/skyrimspecialedition/mods/185563)
*recent*

Records what your game reads when it starts and loads a save, and puts it in RAM ahead of time at the next launch. The first launch only records, so compare from the second one. It does nothing for hard disks. If you have [Disk Cache Enabler](https://www.nexusmods.com/skyrimspecialedition/mods/100975), remove it, because this one replaces it. Its author recommends the Safe profile. Someone on Reddit read the code of an earlier version, and found that the Experimental profile didn't help.


<a id="disk-cache-enabler"></a>
### [Disk Cache Enabler](https://www.nexusmods.com/skyrimspecialedition/mods/100975)
*established*

Makes the game read the disk less often. If your game is on an SSD, take [NextGen Disk Cache](https://www.nexusmods.com/skyrimspecialedition/mods/185563), which learns what your game reads and loads it ahead of time. On a hard disk, [NextGen Disk Cache](https://www.nexusmods.com/skyrimspecialedition/mods/185563) does nothing, so try this one. Use only one of the two.


<a id="primocache"></a>
### [Primocache](https://www.romexsoftware.com/en-us/primo-cache/download.html)
*established*

Uses your spare RAM as a cache for your disk, in every program. The slower the disk, the more it can help, so it's mostly for hard disks and old SSDs.

- **Gain:** less stutter for me with a first-generation NVMe disk, nothing I could notice with a newer PC
- **Cost:** paid, with a free one-month trial

