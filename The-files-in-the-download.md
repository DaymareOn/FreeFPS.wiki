The files are in the [download](https://github.com/DaymareOn/FreeFPS/releases/latest).

## How to use them

Install the guide with your mod manager, after the mods these files belong to, and let its files replace theirs. They are complete files: the default settings of each mod, with only the values below changed. If you already have your own settings in one of them, delete that file from the guide.

## EngineFixes.toml

The default settings of [Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230) 7.0.20, with four values changed (not for VR). The 7.0.21 beta for the game version 1.7.99 has one more setting, bStuckMouseButtons, which stays on when the file doesn't have it. It deletes the [SKSE](https://skse.silverlock.org/) cosaves that no longer have a save (bCleanSKSECoSaves), makes quicksaves behave like normal saves (bRegularQuicksaves), makes waiting with T much faster (fSleepWaitTimeModifier), and tells you when you quit if a precomputed path had an error (bPrecomputedPathHasErrors). If you use [Animation Limit Crash Fix](https://www.nexusmods.com/skyrimspecialedition/mods/31146), set bAnimationLoadSignedCrash to false.

## po3_Tweaks.ini

The default settings of [powerofthree's Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/51073) 1.18.0, with three experimental options turned on. Two make random numbers faster for scripts (bFastRandomInt and bFastRandomFloat), and the third cleans up effects left behind on NPCs (bCleanOrphanedActiveEffects). The settings changed their names in version 1.17.0, so an older version ignores the ones in this file. If you have one, turn on the same three options in your own file.

## SSEDisplayTweaks.ini

The default settings of [SSE Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705), with five values changed for G-Sync and FreeSync screens: a borderless window (Fullscreen and Borderless), no VSync (EnableVSync and EnableTearing), and a limit of 140 FPS for a 144 Hz screen (FramerateLimit). For another refresh rate, set FramerateLimit a few FPS below it. If your screen has neither G-Sync nor FreeSync, delete this file. If you use an [ENB](http://enbdev.com/news.html), check that ForceVSync is false in enblocal.ini, or the game may freeze when it starts.

## llms-full.txt

The whole guide as text, to give to an AI assistant. The game doesn't use it.

## [SSE FPS Stabilizer](https://www.nexusmods.com/skyrimspecialedition/mods/38438) ini file

An example from 2021, as a separate download. The right values depend on your computer and on the FPS you want.

