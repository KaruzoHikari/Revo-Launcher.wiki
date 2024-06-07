# FAQ (Frequently Asked Questions)
<details open>
  <summary>Here's a list of the most frequently asked questions of the app:</summary>

- [How to set the app as my main launcher?](#-how-to-set-the-app-as-my-main-launcher)
- [How to add new channels?](#-how-to-add-new-channels)
- [Where is my data stored?](#-where-is-my-data-stored)
- [Which emulators can Revo Launcher link to?](#-which-emulators-can-revo-launcher-link-to)
- [Why is the app crashing in the background?](#-why-is-the-app-crashing-in-the-background)
- [How can I open the debug console?](#-how-can-i-open-the-debug-console)
</details>

## ► How to set the app as my main launcher?
Click the Revo button, and then "Revo Launcher" -> "Set app as your launcher".

## ► How to add new channels?
In order to add a new app to your channel, hold a blank space:
- Once the popup opens, you'll have to choose the action linked to the channel (opening an app, a game, a link...)
- Next, you have to choose the Icon animation. This is the animation that appears in the main menu, in the channel.
    - If you know nothing about these animations, it's recommended you choose any of the Default ones (since they'll show the app's logo).
    - You can learn more about animations in [here](https://github.com/KaruzoHikari/Revo-Launcher/wiki/2.-Animations).
- Finally, you need to choose a Banner animation. This is the animation that shows up when you open a channel, in the big screen.

## ► Where is my data stored?
Your Revo Launcher data (including channels, themes and animations) is stored in the following paths:
 - Android (Play Store version): `Internal Storage\Android\data\com.karuzohikari.wiiphone\files\`
 - Android (GitHub version): `Internal Storage\Android\data\com.karuzohikari.wiiphonelauncher\files\`
 - Windows: `C:\Users\<Your User>\AppData\LocalLow\KaruzoHikari\Revo Launcher\`

## ► Which emulators can Revo Launcher link to?
First of all, you have to keep in mind that Revo Launcher does -NOT- support game emulation in any way. It merely links a legal game backup of your own, with an external emulation application. Neither of them are, or will be, provided by the app.

Revo Launcher can link to any emulator if it supports direct-game-launch and you provide it the proper parameters. That being said, there's some emulators that Revo Launcher supports out of the box, without you needing to setup any parameters.
<details>
  <summary>Click here to view the full list of emulators pre-supported by Revo Launcher:</summary>

- Dolphin
- Citra
- MelonDS
- DraStic
- MyBoy + MyOldBoy
- GBCoid
- Mupen64 + Mupen64Pro
- MAME
- J2Me
- SNEX9X
- SuperRetro16
- Nesoid
- Gearoid
- Gensoid
- MasterGear
- redream (not currently working)
- Reicast
- Flycast
- uoYabause
- YabaSanshiro 2
- IrataJaguar
- Ataroid
- Real3DOPlayer
- ColEm+
- Speccy
- fMSX
- UAE4Droid
- Yuzu
- PPSSPP
- AetherSX2 (not currently working)
- Play!
- ePSXe
- FPseNG
- FPse
- DuckStation
- <b>Robert Broglia's emulators:</b>
  - NES.emu
  - GBA.emu
  - MD.emu
  - 2600.emu
  - GBC.emu
  - Lynx.emu
  - Swan.emu
  - MSX.emu
  - NGP.emu
  - C64.emu
  - PCE.emu
  - NEO.emu

</details>

## ► Why is the app crashing in the background?
Because of the nature of the app (animations with multiple assets, some of them playing constantly), Revo Launcher takes up more RAM than a regular launcher. In recent Android versions, the app gets closed in the background by the system as an optimization, being more or less aggressive depending on the vendor.
You can try two things:
- Enable "Low memory" mode in Revo Launcher settings.
- Disable the battery optimizations for this app. You can find more info about this problem here: https://dontkillmyapp.com/

## ► Where's the iOS version?
// todo

## ► How do I switch from the Play Store version to the Launcher version?
// todo

## ► How do I know if my content was approved or rejected?
// todo

## ► Why was my content rejected?
// todo

## ► What can I do to help with Revo Launcher's development?
// todo

## ► How can I open the debug console?
You have to hold the "version text" for 5 seconds, same thing for closing it. This text is found in the Revo Launcher settings, on the bottom right. It reads "Revo Launcher vX.X".

The debug console shows all the info that Revo Launcher is logging. Most of them are just regular messages, but sometimes you can also find warnings and errors here.

If something is not working as expected when doing something, feel free to check the console! If a weird warning or errors gets logged, sending me a screenshot along with the repro steps will help me even more :)