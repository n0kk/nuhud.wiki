**Note**: For best formatting, download and use [Notepad++](https://notepad-plus-plus.org) to edit any of the HUD files. Comment (or commenting) refers to placing two forward slashes (`//`) before a line of code so it will not be executed by the game. Uncommenting refers to deleting the two forward slashes.

Currently, there are two main places to customize nühud: the `customization` and `scripts` folders found in the root directory.

# 📁 _cfg
In the ``_cfg`` folder, you'll find a single file named ``valve.rc``. This file works similar to an ``autoexec.cfg`` file, in that it executes convars on the game's launch. This file's sole purpose is to remove the dashboard dimmer that pops up and obscures the rest of the main menu when you open up the "Find a Game" menu. 

To enable, simply remove the underscore from the folder name. 

**CAUTION**: This is disabled by default because the workaround is very much experimental; it may cause longer loading times on older PCs and it toggles the convar ``mat_antialias`` which may causes crashes and cause problems with custom FPS configs. Simply rename or delete the folder if you run into any issues.

# 📁 customization
Within the `customization` folder, you'll find several files that control various HUD elements which you'll be able to edit by changing certain control properties and variables. In each file, you'll find a brief description on how to edit these files.

### 📄 chat.res
The location of the in-game chat is positioned by changing the `xpos` and `ypos` values of `HudChat`. By default, the chat is positioned at the lower-left edge of the screen. If, for example, you would prefer the chat to be located at the top of the screen, you would change the `ypos` value to `0`.

### 📄 colors.res
Various colors of HUD elements—from health and ammo numbers to sticky and metal count—can be changed here using the RGBA colorspace (red, green, blue, and alpha). As noted in the file, floating damage numbers are set in Advanced Options or by using the commands `hud_combattext_red`, `hud_combattext_green`, and `hud_combattext_blue`.

### 📄 fonts.res
nühud comes with 3 usable fonts: _Cabin_, _Product Sans_, and _Roboto_. The default font is _Cabin_. To change fonts, comment `#base "../resource/scheme/fonts_Cabin.res"` and uncomment only one of the lines below it.

### 📄 fontshadows.res
By default, the shadows for the health, ammo, and Übercharge numbers are offset by one unit horizontally and vertically to the lower right of the main number. Change the `xpos` and `ypos` of these controls to adjust its positioning. A lower number such as -5 will shift more to the right for the `xpos` and lower for the `ypos`.

Refer to the next file, `fontsizes.res`, to change blurred shadows into solid shadows.

### 📄 fontsizes.res
The font sizes of the health, ammo, and Übercharge numbers are simply changed by changing _only_ the number of the `font` value, which range from 6 to 50 (e.g., `nüBold40` ->`nüBold20`). Changing its accompanying shadow to the same number is recommended. It's also recommended that you do not alter the numbers if you're using an alternative health animation due to them using specifically-sized HUD elements.

Although not dealing with sizes, you can change the blurred shadows to solid shadows in this file by deleting 'Blur' from the `font` value (e.g., `nüBoldBlur40` -> `nüBold40`).

### 📄 medic.res
To enable a second, smaller Übercharge percent positioned below the crosshair, simply uncomment `//#base "../resource/ui/hudmediccharge_scl.res"`.

You can also enable one of two alternative Medic HUD layouts:

* `hudmediccharge_center.res` – smaller charge percent above the default charge meter
* `hudmediccharge_bottom.res` – screen wide charge meter at the bottom of the screen

Uncomment only one of the lines containing these file names to use.

### 📄 scoreboard.res
To enable a smaller, left-aligned alternative 6s scoreboard, uncomment `//#base "../resource/ui/scoreboard_alt6s.res"`. The default 12v12 scoreboard remains unchanged.

By default, the 12v12 and 6v6 scoreboards are centered on the screen. To move the scoreboard, change the `ypos` value of `ScoreboardPosition`. Currently there's no support to move the scoreboard horizontally. A few examples are given in the file for a few common positions.

### 📄 spacer.res
Thanks to Pigby's [uwui](https://github.com/Pigby/uwui), you are able to easily reposition the health, ammo and Übercharge numbers, as well as the item meters, using a control named Spacer. 

* The `ypos` value affects the vertical position of these HUD elements. A larger c-value will move these elements further down the screen, while a negative c-value will move them towards the top.
* The `wide` value affects the distance of the health, ammo, and Übercharge numbers. A  larger value increases the gap between these numbers.
* The `tall` value affects only the item meter. Like the `ypos` value, this affects its vertical position. A larger value will also move the item meters further down the screen.

There are other elements not bound to the Spacer control, and thus will need to be changed individually. These follow the same `xpos` and `ypos` positioning principles mentioned before. It's recommended you change the values of the Spacer first and only move the other controls once you've accomplished your desired positions.

# 📁 scripts
In the scripts folder, there is only one file that is used for HUD customization.

### 📄 hudanimations_manifest.txt
As the name suggests, this contains a couple of alternative HUD animations. The biggest one is the health buff and low health animations. By default, the HUD uses `health.txt`, which only changes the health's font color. The two alternatives are:

* `healthcross.txt` - TF2's default buffed and low health crosses
* `healthbox.txt` – rounded panels around the health numbers

These alternative animations cover the main health, target ID health, and enemy kill cam health (tournament spectator health not included). To use, comment `"file" "scripts/hudanimations/health.txt"` and uncomment only one of the lines below it.

The last alternative animation is the Übercharge flash. The default animation `medic.txt` is simply a two color flash set in `colors.res` from the `customization` folder. The alternative `medicrainbow.txt` is as the name suggests: a rainbow-colored flash. Simply comment `"file" "scripts/hudanimations/medic.txt"` and uncomment the other line.


# Miscellaneous
### Home Server
A Home Server button can be found at the bottom of the main menu, typically to be used for a team server or a favorite pub. To use, add `alias JoinHomeServer "connect IP:port"` to your `autoexec.cfg`.