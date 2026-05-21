## Introduction

Zehn offers a lot of settings to match Windows 10 options and offer some personalization of your Steam as well.

## Millennium

If you are using Millennium, you can configure Zehn via the integrated Library Manager. If you wish to override certain variables, use Quick CSS.

## SFP

If you are using SFP, you can configure Zehn by editing the `~/config/options.json`. The rest of this guide is specifically to help you know what the options are when using SFP.

You may use `~/custom.css` to override any variables from `~/css/variables.css`. Some special colors that are editable via GUI in Millennium may be found in `~/config/colors.css` to edit.

The default config. One important step you must do if using SFP is to set `enable` to `true`! Otherwise, this config will be ignored. Be sure to have this set to `false` if you are using Millennium, otherwise you will have everything patched twice!

```JSON
{
  "enable": false,
  "theme": {
    "mode": "auto",
    "transparency": true,
    "accent": {
      "borders": true,
      "blend": {
        "background": false,
        "foreground": false
      }
    },
    "blend": {
      "amount": {
        "background": "0%",
        "foreground": "0%"
      },
      "space": "srgb"
    }
  },
  "general": {
    "avatar": "round",
    "tooltips": true,
    "titlebars": "normal",
    "scrollbars": "none"
  },
  "navigation": {
    "accountAvatar": false,
    "announcements": false,
    "addGame": false,
    "vr": false,
    "bigPicture": false,
    "downloadBar": "normal",
    "urlBar": true
  },
  "library": {
    "content": "panel",
    "addShelf": true,
    "whatsNew": true,
    "mascot": true,
    "mascotType": "png"
  }
}
```

Unfortunately, we cannot add comments to JSON, so the best we can get is this wiki.

> [!IMPORTANT]
> Please note that these values must be lowercase in your JSON! Boolean options do not use quotations.

## All Options

### Theme

#### Color Mode

_(theme > mode)_

> Choose your color. Auto mode will select either light or dark mode based on your system settings.
> 
> - [x] Auto
> - [ ] Dark
> - [ ] Light

#### Transparency Effects
_(theme > transparency)_


> Windows and surfaces appear translucent. Enables support for Reveal and Acrylic effects. Acrylic blurs behind supported windows when DWMX plugin is enabled.
> 
> - [x] True
> - [ ] False

#### Accent Color

_(theme > accent > borders)_

> Show accent color on focused window borders.
> 
> - [x] True
> - [ ] False

#### Accented Background Color

_(theme > accent > blend > background)_

> Use accent color for the background color blend. Overrides the color chosen in the Colors section.
> 
> - [ ] True
> - [x] False

#### Accented Foreground Color

_(theme > accent > blend > foreground)_

> Use accent color for the foreground color blend. Overrides the color chosen in the Colors section.
> 
> - [ ] True
> - [x] False

#### Background Blend Amount

_(theme > blend > amount > background)_

> Select how much color is blended into the theme's background. This includes window backgrounds and acrylic effects. Lower values produce a better blend contrast, but higher values produce a truer color. You may choose the color from the Colors section.
>
> - [x] 0%
> - [ ] 25%
> - [ ] 50%
> - [ ] 75%
> - [ ] 100%

#### Foreground Blend Amount

_(theme > blend > amount > foreground)_

> Select how much color is blended into the theme's foreground. This includes text, buttons, and other foreground elements. Lower values produce a better blend contrast, but higher values produce a truer color. You may choose the color from the Colors section.
>
> - [x] 0%
> - [ ] 25%
> - [ ] 50%
> - [ ] 75%
> - [ ] 100%

#### Color Blend Color Space

_(theme > blend > space)_

> Select the color space used in blending.
>
> - [x] sRGB
> - [ ] LAB
> - [ ] okLAB

### General

#### Avatar Shape

_(general > avatar)_

> Select the avatar shape.
>
> - [x] Round
> - [ ] Square

#### Show Tooltips

_(general > tooltips)_

> Show tooltips and miniprofiles in the client.
> 
> - [x] True
> - [ ] False

#### Titlebar Size

_(general > titlebars)_

> Choose the size of window titlebars. Optionally, only set the main Steam window titlebar as wide.
> 
> - [x] Normal
> - [ ] Mixed
> - [ ] Wide

#### Scrollbar Style

_(general > scrollbars)_

> Select the style of scrollbar.
> 
> - [x] None
> - [ ] Windows
> - [ ] Steam

### Navigation

#### Show Account Avatar

_(navigation > accountAvatar)_

> Show your avatar on the account button instead of an icon.
> 
> - [ ] True
> - [x] False

#### Show Announcements Button

_(navigation > announcements)_

> Show the announcements button on the navbar.
> 
> - [ ] True
> - [x] False

#### Show Add Game Button

_(navigation > addGame)_

> Show the add game button on the navbar.
> 
> - [ ] True
> - [x] False

#### Show VR Button

_(navigation > vr)_

> Show the VR button on the navbar.
> 
> - [ ] True
> - [x] False

#### Show Big Picture Button

_(navigation > bigPicture)_

> Show the Big Picture button on the navbar.
> 
> - [ ] True
> - [x] False

#### Download Progress Width

_(navigation > downloadBar)_

> Adjust the download progress width on the navbar.
> 
> - [ ] Narrow
> - [x] Normal
> - [ ] Wide

#### Show URL Bar

_(navigation > urlBar)_

> Show the URL bar in the main Steam window.
> 
> - [x] True
> - [ ] False

### Library

#### Content Mode

_(library > content)_

> Select how content is displayed in the library. Presently only affects collections and showcases. WIP!
> 
> - [x] Panel
> - [ ] Flat

#### Show Add Shelf Button

_(library > addShelf)_

> Show the add shelf button on the library.
> 
> - [x] True
> - [ ] False

#### Show What's New Section

_(library > whatsNew)_

> Show the What's New section on the library.
> 
> - [x] True
> - [ ] False

#### Mascot

_(library > mascot)_

> Show a mascot in the library. From your main Steam folder, place a compatible image named `waifu` in the `~/steamui/mascots/` directory.
> 
> - [x] True
> - [ ] False

#### Mascot File Type

_(library > mascotType)_

> Select the file type for your mascot.
> 
> - [ ] GIF
> - [ ] JPG
> - [x] PNG