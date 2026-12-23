The files are in the [download](https://github.com/DaymareOn/FreeFPS/releases/latest).

## How to use them

There are two kinds. EngineFixes.toml and po3_Tweaks.ini are complete files, and they'll replace yours if you enable the guide in your mod manager. Those in the "Free FPS - lines to copy" folder do nothing until you copy the lines you want into your own files. Make a backup first.

## EngineFixes.toml

The default settings of [Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230) 7.0.20, with four values changed (not for VR). The 7.0.21 beta for the game version 1.7.99 has one more setting, bStuckMouseButtons, which stays on when the file doesn't have it. It deletes the [SKSE](https://skse.silverlock.org/) cosaves that no longer have a save (bCleanSKSECoSaves), makes quicksaves behave like normal saves (bRegularQuicksaves), makes waiting with T much faster (fSleepWaitTimeModifier), and tells you when you quit if a precomputed path had an error (bPrecomputedPathHasErrors). If you use [Animation Limit Crash Fix](https://www.nexusmods.com/skyrimspecialedition/mods/31146), set bAnimationLoadSignedCrash to false.

## po3_Tweaks.ini

The default settings of [powerofthree's Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/51073) 1.18.0, with four experimental options turned on. Two make random numbers faster for scripts (bFastRandomInt and bFastRandomFloat). The third cleans up effects left behind on NPCs (bCleanOrphanedActiveEffects). The fourth updates timers, like the duration of potions, when a script changes the time of day (bUpdateGameHourTimers). The settings changed their names in version 1.17.0, so an older version ignores the ones in this file. If you have one, turn on the same four options in your own file.

## SkyrimPrefs lines.ini

Lighter shadows, god rays, reflections and lens flares. The original value is written next to each line so you can go back. [Bethini Pie](https://www.nexusmods.com/site/mods/631) can change the same kind of settings without editing files. If you have an [ENB](http://enbdev.com/news.html) or a mod that handles one of these effects, use the values from its page instead.

## SkyrimCustom lines.ini

Turns off the script logs, which are only useful when you're looking for a bug, and gives your scripts a bit more time to run behind the loading screen.

## SSEDisplayTweaks_Custom.ini

For G-Sync and FreeSync screens. It sets borderless mode with no VSync, and a frame rate limit that you should adapt to your screen. Put it in Data/[SKSE](https://skse.silverlock.org/)/Plugins, or copy its lines into yours if you already have one. [Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705) reads it on top of its normal settings, so you won't lose it when you update.

## llms-full.txt

The whole guide as text, to give to an AI assistant. The game doesn't use it.

## [SSE FPS Stabilizer](https://www.nexusmods.com/skyrimspecialedition/mods/38438) ini file

An example from 2021, as a separate download. The right values depend on your computer and on the FPS you want.

