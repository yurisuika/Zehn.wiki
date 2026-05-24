# Introduction

In Zehn, the Transparency Effects option enables the Acrylic effect on various surfaces. Most of these surfaces are internally composited using backdrop blur. However, some surfaces can blur the content behind the window if you are willing to do a little additional setup!

<img width="956" height="810" alt="image" src="https://github.com/user-attachments/assets/e755ee02-7682-47df-9a3a-f95f751a65e2" />

# Improving Steam's Compositor

## The Foundation

You need to be using the [Millennium patcher](https://steambrew.app/) for this to work. This is because we require a Millennium plugin.

## Installing the Required Plugin

First, install the [DWMX plugin](https://steambrew.app/plugin?id=b4c58634419b) through Millennium's interface. This modifies Steam to use Windows' native compositor so we can have transparent windows.

<img width="709" height="324" alt="image" src="https://github.com/user-attachments/assets/010cfcbd-a057-411e-9c32-a4649724db5c" />

Afterwards, make sure it is enabled. Steam will have to reload.

<img width="423" height="174" alt="image" src="https://github.com/user-attachments/assets/d76164eb-25dc-496f-a29f-45fb7781d0f9" />

Now, as long as `Transparency Effects` is enabled in Zehn, you will have transparent window backgrounds on supported windows!

## Getting Background Blur Steam

DWMX is supposed also enable background blur, but as of writing it does not seem to work. However, I do have a workaround to give your Steam that blur!

### What Can We Do About This?

You can probably find other software floating around that can do this, but I have found using [Windhawk](https://windhawk.net/) to be an absolutely pleasure. I love this software and use many mods to customize the look of Windows 11, such as having square window corners and removing the forced grey border it puts atop certain processes. I had to move from Window 10 to 11 myself after my update-blocked setup would just bluescreen all day, so I use Windhawk and other programs to bring back some Windows 10 styling. It is a decent compromise.

First, you need to enable the `steamwebhelper.exe` process in Windhawk. Steam is in a default exclusion list, as they took preventative measures to stop it from running on games. You will have to head to Settings, expand Advanced Settings, and click on More Advanced Settings. Add it to the inclusion list, then save and restart.

<img width="886" height="614" alt="image" src="https://github.com/user-attachments/assets/2edf5459-4b83-4165-9495-b69828be4a37" />

### Finding the Necessary Mod

Search for the Translucent Windows mod and install it.

<img width="886" height="614" alt="image" src="https://github.com/user-attachments/assets/bf70b1cb-8341-48a6-abd0-6ebcccbd1f21" />

### Setting Up Translucent Windows Mod

Make sure the mod is enabled. Go to its Settings page and adjust the following...

Select `Blur (AccentBlurBehind)` in the dropdown. Set the color blend to `00000000` (transparent). The other effects do not seem to work with Steam, but we apply our own Acrylic noise and color in Zehn, so we just need the blur to composite behind the window.

<img width="886" height="492" alt="image" src="https://github.com/user-attachments/assets/0c7bf94d-84d1-4fcb-b5a4-a4b36831e0da" />

If you are on Windows 11, scroll further down. Enabled the `Border Color` option, and set both color states to `0`. This gets rid of the forced border that Windows 11 applies over certain applications. This may just be that these applications are not overriding this on their own, but we can make it happen.

<img width="886" height="924" alt="image" src="https://github.com/user-attachments/assets/48295aeb-7332-4d7e-a51f-1d717612914a" />

Now we can see Zehn's actual borders!

Scroll up to the top and save!

### Enabling Support for Steam

Now, switch to the Advanced tab.

Add `steamwebhelper.exe` to the inclusion list. Enable `Ignore Mod Inclusion/Exclusion Lists`. If you find this seems to still affect other windows, you can add stuff such as `dwm.exe` and `explorer.exe` to the exclusion list. In my experience, this seems to be necessary if you have added them to the global inclusion list that you modified earlier.

<img width="886" height="796" alt="image" src="https://github.com/user-attachments/assets/3019618a-9b81-4cec-8790-6a9b3a873202" />

And that should be all!

## For Further Improvements...

If you hate Windows 11 forced borders, you can make a fork of this mod to customize other processes. There are other mods that deal with borders as well.

Also, if you hate rounded corners on Windows 11, you can use the `Disable rounded corners in Windows 11` mod. Add `dwm.exe` to its inclusion list.

<img width="520" height="224" alt="image" src="https://github.com/user-attachments/assets/eceb48b5-77eb-4338-9b50-7c65957f1bea" />