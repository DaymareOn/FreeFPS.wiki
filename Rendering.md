[Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492) or [ENB](http://enbdev.com/news.html), upscaling, frame generation and shadows.

[Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492) and [ENB](http://enbdev.com/news.html) don't work together, and several mods below work with only one of them, so this is the first choice to make. It depends on your GPU and on the look you want.

Upscaling means drawing the game in a lower resolution and then enlarging it. Your GPU works less, and you lose some image quality. The lower the resolution, the more FPS you gain and the more quality you lose, and DLSS and FSR have several modes to choose from.

Frame generation adds calculated frames between the real ones. Movement looks smoother, but the game reacts a little later, because the next real frame has to wait. The more FPS you already have, the less you'll feel it, so it's at its best on a 120 Hz screen or faster. For the DLSS kind you need an RTX 40 card or newer, and FSR works on the others.

If the game feels slow to react, try the low latency mode of your driver (Ultra for NVIDIA, Anti-Lag for AMD). It can cost a few FPS, so it's only worth it if you feel the difference.

<a id="community-shaders"></a>
### [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492)
*established*

The open-source alternative to [ENB](http://enbdev.com/news.html). It works on 1.5.97, 1.6.1170 and the latest version, but not on 1.6.640. Older add-ons like [Sky Sync](https://www.nexusmods.com/skyrimspecialedition/mods/153543) are now built in, so only add the features listed on its page.


<a id="cs-upscaling"></a>
### [Upscaling - Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/156952)
*established*

DLSS 4, FSR 3.1, anti-aliasing and frame generation for [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492). For frame generation, you need a screen of 120 Hz or more, windowed or borderless mode, and [SSE Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705).

- **Gain:** up to twice the frame rate with frame generation
- **Cost:** some image quality, depending on the mode

<a id="cs-grass"></a>
### [Grass Optimizations - Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/188628)
*recent*

Makes grass cost less FPS, above all when it's dense or visible from far away. You need [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492).


<a id="enb"></a>
### [ENB](http://enbdev.com/news.html)
*established*

The other choice, if you don't use [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492). Its author says that future updates will be rare.


<a id="enb-framegen"></a>
### [ENB Frame Generation](https://www.nexusmods.com/skyrimspecialedition/mods/144507)
*established*

Frame generation (AMD FSR 3.1) for [ENB](http://enbdev.com/news.html) users. The author advises against using [Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705) with it, even if it's supported. Its GitHub was taken down in September 2026 after a complaint, so there may be no more updates.

- **Gain:** up to twice the frame rate
- **Cost:** a bit of latency
- **Versions:** not for VR, and made for 120 Hz screens or better

<a id="enb-aa"></a>
### [ENB Anti-Aliasing - AMD FSR 3.1 - NVIDIA DLAA](https://www.nexusmods.com/skyrimspecialedition/mods/130669)
*established*

Replaces the game's anti-aliasing with DLAA or FSR. For [ENB](http://enbdev.com/news.html) users only.


<a id="puredark"></a>
### [Skyrim Upscaler - DLSS FSR2 XeSS](https://www.nexusmods.com/skyrimspecialedition/mods/80343)
*established*

Upscaling if you don't use [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492). You also need the [Upscaler Base Plugin](https://www.nexusmods.com/site/mods/502) and the DLL of the upscaler you want, as its page explains. With [ENB](http://enbdev.com/news.html), only DLAA works. There's also [Skyrim Upscaler VR](https://www.nexusmods.com/skyrimspecialedition/mods/82179), and [a paid version](https://www.patreon.com/posts/skyrim-upscaler-136676671) that adds frame generation.

- **Cost:** some image quality, depending on the mode
- **Versions:** 1.5.97 and 1.6.640

<a id="lossless"></a>
### [Lossless Scaling](https://store.steampowered.com/app/993090/Lossless_Scaling/)
*established*

Upscales any game running in a window, and can generate frames too. It uses your GPU, and people whose GPU was already at 100% got worse results. [Magpie](https://github.com/Blinue/Magpie) and [IntegerScaler](https://tanalin.com/en/projects/integer-scaler/) are similar tools.

- **Cost:** paid

<a id="nis"></a>
### [NVIDIA Image Scaling](https://www.gpumag.com/nvidia-image-scaling/)
*established*

Upscaling and sharpening in the NVIDIA driver. There's [a guide for Skyrim](https://www.reddit.com/r/skyrimmods/comments/tabv3u/nvidia_image_scaling_tutorial_and_ini_settings/) on Reddit.

- **Cost:** image quality

<a id="faster-lighting"></a>
### [Faster Lighting](https://www.nexusmods.com/skyrimspecialedition/mods/202415)
*experimental*

Makes volumetric lighting and ambient occlusion faster, and skips the lights that are off. Only a part of it works with [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492).

- **Gain:** 6% to 17% more FPS outdoors with volumetric lighting, if your GPU is the limit

<a id="faster-shadows"></a>
### [Faster Shadows](https://www.nexusmods.com/skyrimspecialedition/mods/200708)
*recent*

Reuses the shadows of the previous frames when they haven't changed, instead of drawing them again. It also draws the shadows of lamps in a smaller size.

- **Gain:** 5% to 10% more FPS outdoors with Ultra shadows, next to nothing with High shadows or indoors
- **Versions:** not for VR

<a id="fps-stabilizer"></a>
### [SSE FPS Stabilizer](https://www.nexusmods.com/skyrimspecialedition/mods/38438)
*established*

Changes your ini settings while you play, to stay close to the FPS you ask for. You get lighter settings where the FPS drops, and your normal ones elsewhere. You need to know the ini settings to configure it. There's an example file from 2021 in the downloads. Some people had trouble with it next to [Display Tweaks](https://www.nexusmods.com/skyrimspecialedition/mods/34705). For VR there's [VR FPS Stabilizer](https://www.nexusmods.com/skyrimspecialedition/mods/31392).

- **Cost:** lower settings where the FPS drops

<a id="dynamic-settings"></a>
### [Dynamic Settings](https://www.nexusmods.com/skyrimspecialedition/mods/185412)
*recent*

Move a slider for shadows, grass, trees or objects while you play, and see what each setting costs on your computer. It can also lower settings by itself when the FPS drops, like [SSE FPS Stabilizer](https://www.nexusmods.com/skyrimspecialedition/mods/38438), so use only one of the two. You need [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352).

- **Cost:** lower settings where the FPS drops, if you turn that option on

<a id="bethini"></a>
### [Bethini Pie](https://www.nexusmods.com/site/mods/631)
*established*

Changes your graphics settings, so you don't have to edit ini files yourself. Shadows are among the settings that cost the most FPS. If you prefer ini files, there are lines to copy in the download.


<a id="evlas"></a>
### [Enhanced Volumetric Lighting and Shadows (EVLaS)](https://www.nexusmods.com/skyrimspecialedition/mods/63725)
*established*

This one doesn't add FPS. It makes the shadows follow the sun during the day. It's for [ENB](http://enbdev.com/news.html) users, since [Community Shaders](https://www.nexusmods.com/skyrimspecialedition/mods/86492) already does it.


