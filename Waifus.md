# Introduction

You can give your waifu a home in your library! Supports random image selection, adjustable placement, and more.

This guide serves to show you how to configure your waifus.

# ハッろ ワイフ

The first step to bringing your waifu home is to make a choice (of course!).

<img alt="Screenshot 2026-05-26 000048" src="https://github.com/user-attachments/assets/856623e9-3179-4cea-b9e0-d9fff5a80952" />

## Choosing Your Waifus

Your waifus may be added to `~/waifus.json` within the skin.

Because Millennium overwrites skins with its update feature, this makes configuration impractical within the skin itself. So, Zehn first checks for a JSON stored at `https://steamloopback.host/waifus/waifus.json`.

### Where the Hell Is That?

Steam uses `C:\Program Files (x86)\Steam\steamui` as its loopback host root directory on Windows by default. This will vary depending on your installation location and OS. Basically, Steam is a webpage being hosted on your system.

So, `https://steamloopback.host/waifus/waifus.json` would be at `C:\Program Files (x86)\Steam\steamui\waifus\waifus.json` in this case.

It is highly recommended to copy `waifus.json` to here so you may safely configure your waifus and update your skin without risk of your configuration being overwritten. Even if using SFP, you will find this advantageous.

### Adding Waifus

The JSON contains a simple array of URL strings that point the images you want to use. Every entry is a potential waifu waiting for you. Add as many images as you like! One will be randomly chosen every time the library window is loaded.

```
[
  "/waifus/waifu.png",
  "https://steamloopback.host/waifus/waifu.png"
]
```

The default examples show how to point to the same image from either a relative path or a full URL within the Steam loopback host. The first entry is a relative path. The second is a full URL. Both are the same image!

Where is this pointing to? A PNG at `C:\Program Files (x86)\Steam\steamui\waifus\waifu.png`. As long as you have an image somewhere within the `steamui` folder, it is being hosted. Of course, you can use images hosted on the internet or within your home network as well.

> [!WARNING]
> Please note that if you are using Millennium 3.x you cannot use a relative directory for images in the Steam loopback host, as in this version themes are hosted outside of it.

> [!TIP]
> You can convert your image to a data URI and store it directly as an entry in `waifus.json`.
>
> However, this may not fare well with images of substantial size. For example, my personal 512x512 Lain PNG comes out to a 300k character data URI.

<img alt="image" src="https://github.com/user-attachments/assets/57ff4146-b5a7-48b2-96f5-ccd93ac9461c" />

### Additional Behavior

Read up more on the [options](https://github.com/yurisuika/Zehn/wiki/Options#waifu) for additional behavior.

You can adjust both the position and scale of your waifus globally from the theme options presently, but it is planned to move these options into the waifu list so you may set these per entry.