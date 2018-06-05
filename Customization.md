**Note**: For best formatting, download and use [Notepad++](https://notepad-plus-plus.org) to edit any of the HUD files. Comment (or commenting) refers to placing two forward slashes (`//`) before a line of code so it will not be read, while uncommenting refers to deleting the two forward slashes.

* [Fonts](#fonts)
* [Colors](#colors)
* [Health](#health)
* [Scoreboard](#scoreboard)
* [Medic HUD](#medic-hud)
* [Crosshairs](#crosshairs)
* [Home Server](#home-server)

## Fonts
nühud contains threes fonts: *Cabin*, which is the default font used, *Product Sans*, and *Roboto*. To use either Product Sans or Roboto, navigate to `resource\clientscheme.res`, comment `#base "scheme/fonts_Cabin.res"` and uncomment `#base "scheme/fonts_ProductSans.res"` or `#base "scheme/fonts_Roboto.res"`.

## Colors
The color of various HUD elements e.g., Buffed HP, Ammo in Reserve, Charge Meter, etc., can be modified in `resource\scheme\colors.res` using the RGBA color space.

## Health
nühud comes with two alternative buffed and low health animation styles:

* `hudanimations_healthcross.txt` - TF2's default buffed and low health crosses
* `hudanimations_healthbox.txt` – rounded panels around the health numbers

These alternative styles cover the main health, target ID health, and enemy kill cam health (tournament spectator health not included). 

To use, navigate to `scripts\hudanimations_manifest.txt`, comment the line containing `"file" "scripts/animations/hudanimations_health.txt"`(default), and uncomment your preferred health animation style. 

It is very important *only one* of the health animations in the manifest is uncommented.

## Scoreboard
nühud's scoreboard can be changed from 12v12 to 6v6 either using the *Scoreboard* button on the main menu or toggling `cl_hud_minmode` `0` and `1` in console. 

There is an alternative scoreboard that has the minmode 6v6 scoreboard resized and aligned to the right of the screen (while maintaining the original 12v12 scoreboard). To use this alternative scoreboard, navigate to `resource\ui\scoreboard.res`, comment `#base "scoreboard_default.res"` and uncomment `#base "scoreboard_alt6s.res"`.

## Medic HUD
The Medic HUD has a few customizable options. You can use a small charge percentage that appears below your crosshair by navigating to `resource\ui\hudmediccharge.res"` and uncommenting `#base "hudmediccharge_scl.res"`. 

In the same file, you also have a couple of alternative Medic HUD layouts:

* `#base "hudmediccharge_center.res"` – smaller charge percent above the default charge meter
* `#base "hudmediccharge_bottom.res"` – screen wide charge meter at the bottom of the screen

Comment `#base "hudmediccharge_default.res"` and uncomment your preferred layout listed.

## Crosshairs
nühud comes with [KnucklesCrosses](http://www.teamfortress.tv/26790/official-knucklescrosses-release). Navigate to `scripts\xhairs.res` to find a few predefined crosshairs that can be used by changing the values of `visible` and `enabled` to `1`. The predefined crosshairs were aligned for 1920x1080, so if you are using a different resolution, you might need to realign them using `xpos`,`ypos`, and possibly adjusting their `wide` and `tall` values.

More crosshairs can be found in `scripts\KnucklesCrosses.png`, which can be used with `KnucklesCrosses1` and `KnucklesCrosses2` by changing the `labelText` to the corresponding character in the image.

## Home Server
A Home Server button can be found at the bottom of the main menu. To use, add `alias JoinHomeServer "connect <ip:port>"` to your `autoexec.cfg`.