## Download
[PowerHeroes - 0.8.1](https://drive.google.com/file/d/1ldSWMkzug8rXbvFhSyovSPNmECPhh_nr/view?usp=sharing)
## Changelog
### Fixes:
* Fixed hidden MP_USEPING option
* Fixed not all campaigns showing in campaign selection
* Fixed tileinfo not closing if scripted map has window event bound
* Fixed campaign selection
### Changes:
* The application no longer runs in STA-Mode
* Unified MP/SP game setup
* All text windows using the same size
* Some code cleanups
* Changed color percentages, good > 0.6 (was 0.66), okay > 0.25 (was 0.33)
* selecting a campaign map loads the map
* Changed minimum mapsize to 8x8 (was 16x16)
* Changed maximum mapsize to 64x64 (was 128x128)
* Changed text offset to 0 (was 4)
* Changed game option layout
### Additions:
* Added player icons (again)
* Added sprite sheet loading
* Added TopMost property for windows, restricting clicks outside or button presses
* Added custom map selection windows
* Added campaign function SET_ARMY_MP
* Added campaign function UPDATE_FOW
* Added campaign function PLAY_SOUND
* Added campaign function SHOW_DIALOGUE
* Added campaign function SET_PORTRAIT
* Added campaign function CENTER_VIEW
* Added +1/-1 size change buttons
* Added army requirement info (wares) next to recruit button
* Added damage info to army tileinfo
* Added force update parameter to IMB_setImage
