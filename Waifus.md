# Introduction

You can give your waifu a home in your library! Supports random image selection, adjustable placement, and more.

This guide serves to show you how to configure your waifus.

# ハッろ ワイフ

The first step to bringing your waifu home is to make a choice (of course!).

<img alt="Screenshot 2026-05-26 000048" src="https://github.com/user-attachments/assets/856623e9-3179-4cea-b9e0-d9fff5a80952" />

## Choosing Your Waifus

To get past some limitations and ensure results are pretty similar on your system, Zehn now uses JSON to store a list of images. You may list your waifus in this JSON array stored at `~/waifus.json` within the skin.

Because Millennium replaces skins with its update feature, Zehn also first checks for a JSON stored at `https://steamloopback.host/waifus/waifus.json`. You can safely configure your waifus here and update your skin whether on SFP or Millennium without having to back up anything.

### Where the Hell Is That?

Steam uses `C:\Program Files (x86)\Steam\steamui` as its loopback host root directory on Windows by default. This will vary depending on your installation location and OS.

So, `https://steamloopback.host/waifus/waifus.json` would be at `C:\Program Files (x86)\Steam\steamui\waifus\waifus.json` in this case.

### Adding Waifus

The JSON contains a simple array. Every entry is a waifu waiting for you.

```
[
  "/waifus/waifu.png",
  "https://steamloopback.host/waifus/waifu.png"
]
```

In the default examples, both the relative directory and full URL would point to the same location at `C:\Program Files (x86)\Steam\steamui\waifus\waifu.png`.

> [!IMPORTANT]
> Please note that if you are using Millennium 3.x you cannot use a relative directory, as in this version themes are hosted outside of the Steam loopback host.

<img alt="image" src="https://github.com/user-attachments/assets/57ff4146-b5a7-48b2-96f5-ccd93ac9461c" />

Of course, you are not limited to using images hosted within the Steam loopback directory. You can use anything hosted on the web or on your home network, as long as it is being served somehow.

Add as many images as you like! One will be randomly chosen every time the library window is loaded.

> [!TIP]
> You can convert your image to a data URI and store it directly as an entry in `waifus.json`.
>
> This may not fare well with images of substantial size. For example, my personal 512x512 Lain PNG comes out to a 300k character data URI.

### Additional Behavior

Read up more on the [options](https://github.com/yurisuika/Zehn/wiki/Options#waifu) for additional behavior.

You can adjust both the position and scale of your waifu from the theme options, but it is planned to move these options into the waifu list so you may set these per entry.