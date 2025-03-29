Welcome to the Splashy wiki!

A script that emulates the features of AutoHotkey's SplashImage command.
![splashy.jpg](wiki/Images/Splashy.jpg)
## [Intro](#Intro):

A while back, one of our erstwhile AHK frequent posters had the idea of providing a [no-frills SplashImage replacement]( https://autohotkey.com/boards/viewtopic.php?t=45295). In response, the script in Splashy has been extended to provide the basic SplashImage functionality, plus one or two (no thrills) extras. Essentially, Splashy displays an image that can be referred to in conjunction with a running script.

## Why?
Recommended for use in a script by greeting, transition, or any other purpose to illustrate or highlight some feature or subject of topical interest.

_**The best way to see how Splashy works is to run the [SplashyTest](#SplashyTest) script.**_

## [Features](#Features):
* Handles multiple images.
* Enables parent window control.
* Handles optional image url by download.
* Optional main (top) & sub (bottom) text labels.
* Optional transparent background for image and text.
* Optional window hide, activation, movable and onTop toggles.
* Optional margins and extra border styles.
* Optional text, its colour, and background colour.
* Optional Font name, size, weight, and quality.
* Optional standard font effects: quality, italic, strike, and Underline.
* Optional embedded png type images.
* An additional interface, [SplashyTest](Splashy/wiki#SplashyTest), for testing and sandboxing.

## [Usage](#Usage):
Place the class in the script and make the function reference like:

**SplashRef** `:= Splashy.SplashImg`

And call it as follows:

**%SplashRef%**`(Splashy, {comma separated Splashy parameter list}*)`

To call with all (base) default parameters set, just use

**%SplashRef%**`(Splashy, {})`

Or call with any number of the following parameters set, in no particular order:

**%SplashRef%**`(Splashy, {initSplash: boolValue, instance: value, parent: boolValue, imagePath: pathString`

`, imageUrl: urlString, bkgdColour: colourStringorVal, transCol: boolValue, vHide: boolValue`

`, noHWndActivate: boolValue, vOnTop: boolValue, vMovable: boolValue, vBorder: borderString`

`, vImgTxtSize: boolValue, vPosX: value, vPosY: value, vMgnX: value, vMgnY: value, vImgW: value, vImgH: value`

`, mainText: string, mainBkgdColour: colourStringorVal`

`, mainFontName: string, mainFontSize: value, mainFontWeight: value, mainFontColour: colourStringorVal`

`, mainFontQuality: value, mainFontItalic: boolValue, mainFontStrike: boolValue, mainFontUnderline: boolValue`

`, subText: string, subBkgdColour: colourStringorVal`

`, subFontName: string, subFontSize: value, subFontWeight: value, subFontColour: colourStringorVal`

`, subFontQuality: value, subFontItalic: boolValue, subFontStrike: boolValue, subFontUnderline: boolValue}*)`

Note the asterisk **"*"** after the closed curly brackets. To reset and quit Splashy, reclaiming some memory, 

**%SplashRef%**`(Splashy, {release: 1}*)`


***

## [Parameters](#Parameters):
The parameters are listed below with brief descriptions:


* InitSplash: Resets all parameters stored in Splashy class to base (see [Notes](#Notes)).
* Instance: Parameter directs changes to an existing instance of the image, or creates new instances (see [Notes](#Notes)).
* Parent: Splashy becomes the child window of the calling AHK gui thread (or the [Last Found](https://www.autohotkey.com/docs/misc/WinTitle.htm#LastFoundWindow) AHK gui window).
* Release: Resets and clears Splashy, destroying all images (see [Notes](#Notes)).
* imagePath: Pathname of image, or an asterisk **"*"** for the embedded image.
* imageUrl: Url path of image.
* bkgdColour: Background colour, a quoted null gets the system default.
* transcol: A toggle. Uses [Winset](https://www.autohotkey.com/docs/commands/WinSet.htm#TransColor) to make all background colours set in Splashy to transparent.
* vHide: Hides Splashy.
* noHWndActivate: Does not activate Splashy.
* vOnTop: Splashy always on top.
* vMovable: Splashy can be moved with mouse.
* vBorder: No border if empty or zero, else use either a **string ""** containing [extended](https://docs.microsoft.com/en-us/windows/win32/winmsg/extended-window-styles) or [standard](https://www.autohotkey.com/docs/misc/Styles.htm#Common) borders. Extended are any combination of **W** (`WS_EX_WINDOWEDGE`), **S** (`WS_EX_STATICEDGE`), **C** (`WS_EX_CLIENTEDGE`), and **D** (`WS_EX_DLGMODALFRAME`). Standard borders as per GUI docs: **B** for thin border, any other value (other than **WSCD**) is `WS_DLGFRAME`. Lower case **wscd** or **b** also accepted. (Also see [Notes](#Notes)).
* vImgTxtSize: Size Splashy image width to match the width of longest text in controls, and of multiline portions.
* vPosX, vPosY: Left, top, screen co-ordinates for Splashy. A (quoted) **C** (or **c**) applied to any of `vPosX` or `vPosY` will centre Splashy on the appropriate axes, **L**, **l** or a quoted null retains the last position of Splashy.
* vMgnX, vMgnY: Horizontal and vertical margins. "D" (or "d") for the defaults (`SM_CXEDGE`, `SM_CYEDGE`). The vertical margin only extends from the bottom, not the top.
* vImgW, vImgH: Width and height for Splashy for any value 10 or greater. If greater than zero, proportionate of image dimensions. If a negative value ranging from -10 to 0, proportionate of screen width/height. Otherwise, for zero or other negative values, image dimensions assumed.

* mainText: Text to appear above the image.
* mainBkgdColour: Background colour, a quoted null gets the system default.
* mainFontName: Name of an installed font, all else including a quoted null defaults to "Verdana".
* mainFontSize: Font size: integer between 1 and 200, else defaults to 12 (subtext is 10).
* mainFontWeight: Font weight (docs: 1 => 1000: 400 is normal, 700 is bold), other input values assigned 600 (subtext is 400), the default.
* mainFontColour: Font colour.
* mainFontQuality: Either 0, 1, 2, 3, 4, 5, else defaults to 1. Refer docs for details.
* mainFontItalic: _Text in italics_.
* mainFontStrike: ~~Strike-through text~~.
* mainFontUnderline: <ins>Underlined text</ins>.

A similar list of values exists for the (sub) text located below the Splashy image.


## [Notes](#Notes):

All Splashy parameter values are saved between calls unless `Release`, a new `Instance` value, or `InitSplash` is set, 

Splashy parameter values are not case sensitive.

When `Release` is set in the call, all other parameters in the list are ignored.

If a parameter is not expressed in **key**: **value** form, the script will terminate. Keys not in the above list are ignored, and values are limited to either a numerical quantity or a literal (quoted) string.

`InitSplash` is used to reset all the **key**: **value** combinations _not_ included in the current (or active) `Splashy` parameter list to their (base) defaults, consequently `initSplash` has no effect in the _first_ call from the originating thread. Existing windows are not destroyed.

`InitSplash`, `Instance`, and `Release` are the only parameter values which are not saved between calls of Splashy, thus automatically reverting to default values if not set again in a following call.

A new "`Instance`" of the Splashy image is created when specifying some index other than what is contained in the set of existing instances {1, 2, ..., MaxGuis := 1000}. Only one new image instance can be created with each call of Splashy, it will inherit the attributes of the last instance, along with any other updated attributes in the current Splashy parameter list. Alternatively, if a number _in_ the preceding set {1, 2, ...} is entered, updates will be made to the corresponding numbered instance of Splashy image. If the number in the preceding set is prefixed with a minus sign, the corresponding Splashy image instance will be removed. A non-numeric or zero value defaults to 1, and larger negative values are ignored.

A limitation of Splashy is borders cannot be used for sizing images. _All_ existing borders are reset and replaced with those specified in the most recent pass of `vBorder`.

Splashy sets margins by positioning the controls rather than call [Gui, Margin](https://www.autohotkey.com/docs/commands/Gui.htm#Margin), however there is no top margin, due to programmatical issues relocating the image in the DC.

If a **key**: **value** pair combination is omitted, or a value is invalid for the key, the previous non empty _value_ for the key is used, else the key assumes (base) default values. Font strings are handled as with the AHK [GUI](https://www.autohotkey.com/docs/commands/Gui.htm#Margin) command, other values undergo usual validation schema.

As with AHK, truncation occurs when the text length exceeds image width unless `vImgTxtSize` is used.

To generate an embedded png image, run [ImageToInclude](https://github.com/mmikeww/image2include) and copy the generated string into the `PicInScript` variable found in `GetPicWH()` function. From the generated **Create_Your_png.ahk** script, copy the value for the image size into the preceding `VarSetCapacity` statement. Finally, to launch the image, insert an asterisk **"*"** in the `ImagePath` string variable.

The file handling of the image is always performed in the directory where the Splashy script is called.
### Image type precedence:
The short:
`ImagePath` overrides the `imageUrl` field.
### The long:
If the `imagePath` is valid, the `imageUrl` is ignored. To use `imageUrl`, specify the `imagePath` as empty (or invalid) if it has already been set and valid. Thus, if the `imagePath` currently in use is either `A_AhkPath` or an invalid filename, the `imageUrl` field will be the new image source, and the saved `imageUrl` file will assume the name constituent in the non-empty `imagePath` field, else it uses its own. In this way, the `imagePath` field can be used by the caller to track multiple url downloads. <br> If both the `imagePath` and `imageUrl` fields are invalid, the default AHK wallpaper is downloaded and used for the image.

…

## [Colours](#Colours):
Colours can be either selected from the following list

> AQUAMARINE
AUBURN
BEIGE
BLACK
BLUE
CELADON
CERULEAN
CHESTNUT
CHOCOLATE
CORAL
CRIMSON
CYAN
DKSALMON
FELDGRAU
FUCHSIA
GOLD
GOLDENROD
GRAPE
GRAY
GREEN
INDIGO
KHAKIGRAU
LAVENDER
LIME
MAGENTA
MAROON
NAVY
OLIVE
ONYX
ORANGE
PEACH
PLUM
PURPLE
RED
SALMON
SILVER
STEINGRAU
TAN
TAUPE
TEAL
TURQUOISE
VERMILION
VIOLET
VIRIDIAN
WHEAT
WHITE
YELLOW


… or a quoted 6 digit RGB hex value (**0X** prefix is optional). If the value is not quoted, it must then be preceded by **0X**, else any colour values beginning with a letter will be treated as blank variables, producing a black background.
 
When `transCol` is used, margins are automatically set to 0, and text background colours are set to the image background colour.


## [SplashyTest](#SplashyTest):
![SplashyTest.jpg](wiki/Images/SplashyTest.jpg)

This utility demonstrates the capabilities of Splashy. The items in the GUI of SplashyTest (based on Speedmaster's [playlist](https://www.autohotkey.com/boards/viewtopic.php?f=6&t=3851&p=339441&#p339441) are arranged as per the Splashy function as described above. It features:
* A basic Font dialog for testing. The main limitations are that the font _sizes_ in the up/down control are not saved to the Splashy gui, and the font names are retrieved from the script only, not system enumerated or checked.
* A standard colour selection dialog for the colours in Splashy, the null value is not available.
* A dialog for input of either a `FileSelect` for the `ImagePath` or an asterisk **"*"** for the embedded image.
* Other values and strings use input boxes which do not support multiline.
* Parameters like `vBorder` which can accept an empty value in the class when intended for removal, will (instead of the null value), either accept 0 in the SplashyTest dialog or be switched off there for the same effect.

The way the gui works is:
1. Button which is `Off`: Toggle on (in some cases prompt to insert value). Value, text, font, or colour dialogs can be cancelled with no change.
2. Button which is `On`: Click will not de-activate the item in the gui- it simply `Remove`s it from the function call, where the value just set remains stored in the class (lime-green).
3. Button with `Removed` value: Click will either toggle off the item, removing it from the class, or prompt for another value. If it is a value, text, font, or colour, the usual prompts appear again, along with the option of cancelling out with no change.

## [Issues](#Issues):
* If the calling script has `GdiplusStartup` already active, then comment out the lines containing that along with `GdiplusShutdown` and hGDIPLUS.
* If a portion of the form is positioned or moved off the current monitor, then back on the current monitor, the portion of corresponding text may not repaint, even after a call of PaintDC. Possibly repairable.
* With the movable option on, moving the form with text either across the edge of the parent form or screen rapidly, may cause a function like SelectObject to fail, or even Splashy/AHK to deadlock in very rare cases.
* Text and margins may not be visible while moving Splashy in a newly set parent form, especially when moved outside the parent window borders, due to internal windows modal loops. Text is generally visible in the parent in later calls of Splashy.
* No sizing borders intended for implementation in Splashy.
* Specifying **c** for `vPosX` or `vPosY` in the _first_ call centres Splashy as expected, but the co-ordinate values then default to _last position_ in subsequent Splashy calls This is "by design" (for testing), and not applicable when **c** is first set in later calls of Splashy.
* Depending on CPU Hz, larger images might offer slower load times along with jerky script response. Images less then a megabyte in size should not be deterrent to Splashy's performance, however.
* Certain commented sections of code are retained for the possible implementation of Marquee. They can be removed as per feedback.

## [WishList](#WishList):
List:
* Provision for more than one embedded image, possibly referenced by something like (**, ***, ****, ...).
* Provision for image fade/materialize.
* Provision for image to (auto) scroll in the viewport.
* Non rectangular borders for text & image.
* Marquee text scrolling. Can be done, but the entire text gui creation section has to be refactored.
* Provision for text following a specified curve.
* Provision for animated images.
* Provision for more "non-standard" image types. Nice, albeit more of a convenience, as there are many graphic programs that can do this already.
* As with parent windows, owner windows with Splashy are certainly possible, and warrant inclusion in a later release.


## Versions

### AHK v1: 
[Download](https://github.com/lmstearn/Splashy/archive/refs/heads/main.zip). (The class is already in SplashyTest)
### 1.0 Beta:
* Initial release
### 1.1 Beta Update:
* Minor code twiddles
* Fixed test gui buttons after `release`
### 1.2 Beta Update:
* Multiple Splashy instances
* Better class management
* Further clarifications in the docs
* Parent window option

### 1.3 Beta Update:
* Introduce vImgTxtSize: size image to text
* Removed vCentre as redundant
* Refactor code for text controls
* Refactor SplashyTest code

### 1.4 Beta Update:
* Fixed Instance defaults
* Fixed parentIn

### 1.5 Beta Update:
* Fixed initializations

### 1.6 Beta Update:
* Better GDI error handling

### 1.7 Beta Update:
Fixed paint issues in 1.6 update

### 1.8 Beta Update:
Correct wrong button ref. in SplashyTest

### AHK v2: In the pipeline.

## Credits:
* Many thanks to the AutoHotkey community! 👍