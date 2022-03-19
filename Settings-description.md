# SystemPack.ini
<details>
  <summary>DEBUG</summary>

  ```ini
  FixGameUX=1
  ; ... fixes for GameUX and the process - rundll32 in WinVista, Win7, - enabled (1) or disabled (0).

  Disable_D3DVBCAPS_WRITEONLY=1
  ; ... fix, removes the WRITEONLY flag when creating a vertex buffer, to solve problems with radial fog and textures.
  ; - on (1) or off (0), the default value: 1, for all video cards. Possible decrease in productivity by 10-15%.

  SimpleWindow=1
  ; ... disables the window frame, but does not enable window mode - on (1) or off (0), by default: 1.

  BorderlessWindow=0
  ; ... turns on windowed mode without a frame - on (1) or off (0), default: 0.
  ; It is recommended to turn it on only if there are problems with the game in full screen mode.

  WindowPosX=0
  ; ... horizontal position of the window - by default: 0.
  ; changing the position of the window is available only with BorderlessWindow = 1.

  WindowPosY=0
  ; ... the vertical position of the window - by default: 0.
  ; changing the position of the window is available only with BorderlessWindow = 1.

  ZNORESTHREAD=1
  ; ... disables a separate thread for the resource manager (ResourceManager) of the game - on (1) or off (0), by default: 1.

  MoverBugfix=1
  ; ... the fix for the switch in the Sleeping Temple is on (1) or off (0), by default: 1.
  ; It works even at 1000 FPS, the correction does not seem to affect the rest of the switches.

  NumLockDisable=1
  ; ... fix, prevents the active NumLock from being turned off when the Gothic 1 game starts, - on (1) off (0), by default: 1.

  DisableCacheOut=1
  ; ... disables cache unloading when minimizing the game - on (1) or off (0), by default: 1.

  QuickSaveEnable=1
  ; ... correction, restores the functionality of the quick save / load function for the game "Gothic 1", - enabled (1)
  ; on or off (0), by default: 1. The quick save function in the game uses the 15th slot.
  ; control keys: [F5] - quick save, [F9] - fast boot.

  USInternationalKeyboardLayout=1
  ; ... partially changes the keyboard layout, the Z and Y keys are swapped, the minus key (underscore)
  ; Now it works correctly in the console, by default: 1.

  Polish_version=0
  ; ... includes changes made by the Polish localizer for the keyboard in the game - on (1) or off (0), by default: 0.

  PFXfix=1
  ; ... correction, for the correct operation of the PFX effects of fire from bonfires in "Gothic 1", - on (1) off (0), by default: 1.

  StrafeBug=0
  ; ... the ability to use a strafe in jump / fall - on (1) or off (0), by default: 0.

  Show_FPS_Counter=0
  ; ... show internal FPS counter, - on (1) or off (0), default: 0.
  ; Attention: the FPS counter built into the game does not display values greater than 256 FPS.

  Cache_Timeout=400
  ; ... cache timeout with ledge information, the range of values is from 100 to 1500. Increase this value if there are problems with climbing, by default: 100.

  BUGFIX_already_deleted_zCObject=1
  ; ... disables the error output with the message "D: OBJ: deleting an already deleted zCObject?!", - on (1) or off (0),
  ; by default: 1.

  Disable_HUMANS_SWIM.MDS=0
  ; ... disables the swimming animation in walk mode - on (1) or off (0), default: 0.

  Game_InitEngIntl=1
  ; ... correction, changes the polling of the Game_InitEnglish script to Game_InitEngIntl, - on (1) or off (0), by default: 1.
  ; in the original Gothic2.exe 1.30 (fix), only Game_InitGerman and Game_InitEnglish are initially polled,
  ; and in the Russian version of the game in the Startup.d script it is written - Game_InitEngIntl, because of this the exe-shnik did not work with the Russian version.
  ; for those versions of the game where the value Game_InitEnglish is specified in the Startup.d script, this parameter must be set to 0.

  FixHighRes=1
  ; ... automatic patching of D3DIm700.dll to support high resolutions - on (1) or off (0), by default: 1.

  FixAppCompat=1
  ; ... fix to enable full-screen mode in the game:
  ; disabled (0), - when disabled, the NPC health indicator will not be visible, on Windows 8 and 8.1 the game will work with very
  ; low FPS, no more than ~ 30. Turning this mode on is not recommended (!)
  ; enabled (1), - activates a full-fledged full-screen mode in which Vsync will work, management will be available:
  ; gamma, brightness and contrast means of the game. There are no problems with FPS on Windows 8 and 8.1, recommended for everyone (!)
  ; on (2), - activates windowed mode without frame. It looks the same as full-screen, but it doesn’t work in it: Vsync - it can
  ; lead to problems in "Gothic 1", control: gamma, brightness, contrast means of the game (not critical, but many use it).
  ; This mode is recommended to be activated only if the full-screen mode does not work correctly! What is possible only
  ; for those users of Nvidia Optimus whose videos in full-screen mode do not work at all.
  ; Only works on Windows 8 and above. By default: 1.

  FixBink=1
  ; ... corrections for video playback on all OSs - on (1) or off (0).

  FixMss=1
  ; ... corrections for the surround sound system - on (1) or off (0).

  UnknExeCrc=0x64796DB9
  ; ... if the game crashes, the checksum of the unknown or entailed game exe-file is entered here,
  ; to which it was impossible to apply SystemPack'a fixes.

  LineCacheSize=16384
  ; ... increases the number of lines allowed for drawing on the screen

  SlidingSize=0.05
  ; ... defines a value for correct sliding, default: 0.05.

  ReadBinkWithVDFS=1
  ; ... allows to read BINK video directly from a VDF volume, - on (1) or off (0), default: 1.

  UseErrorVisuals=0
  ; ... forces VDFS to use red objects instead of missing models and textures, which will be
  ; displayed instead of transparent objects and textures - on (1) or off (0), default: 0.

  dwNumVertices=8192
  ; ... defines how many vertices can be allocated by the dynamic vertex buffer for displaying the model, by default: 8192.

  DecompressedCacheSize=20
  ; ... the size of the extracted data cache of the compressed volume in megabytes. Used to pre-decompress
  ; data, which can reduce read time, and also to re-read the extracted data. the default is 20.

  UnzipThreadsCount=8
  ; ... the number of threads that will be used when decompressing the compressed volume.
  ; By default, the number of threads is equal to the number of processor cores.

  EmulatorMode=0
  ; ... a mode that forcibly changes the order of engine patching as in AlphaColor mode.
  ; The default is 0.

  GpuFixes=1
  ; ... indicates whether to apply patches for video cards, by default 1.
  ```
</details>

<details>
  <summary>PARAMETERS</summary>

  ```ini
  Gothic2_Control=0
  ; ... the control scheme from Gothic 2, one key (LMB or CTRL) to perform any action, instead of the key combination (LMB + W or CTRL + W), is on (1) or off (0), by default: 0 .

  FPS_Limit=0
  ; ... FPS restriction when pressing any key - on (25-100) or off (0), by default: 0.

  AnisotropicFiltering=16
  ; ... the level of anisotropic filtering of textures - on (2-16) or off (0), by default: 16.

  VerticalFOV=67.5
  ; ... parameter for changing vertical FOV, default value: 67.5.
  ; the value of the parameter for changing vFOV according to the old formula: for monitors 16:10 - (56.25), for monitors 16: 9 - (50.625).

  NewFOVformula=0
  ; ... includes an alternative formula for calculating FOV, because of which the models in the game no longer look elongated, - enabled (1)
  ; on or off (0), default: 0.

  DisableLOD=0
  ; ... disables the progressive LOD for * .3ds models - on (1) or off (0), default: 0.
  ; possible decrease in productivity by 10-15%.

  DisableIndoorClipping=1
  ; ... disables clipping of objects in Indoor locations - on (1) or off (0), by default: 1.

  SPAWN_INSERTRANGE=4500.0
  ; ... the distance at which the NPC is inserted into the game world, by default: 4500.

  SPAWN_REMOVERANGE=5000.0
  ; ... distance at which the NPC is removed from the game world, by default: 5000.

  SPAWN_INSERTTIME_MAX=1000.0
  ; ... the time interval at which at a certain point - WP / FP, will be generated / inserted into the world of the next NPC
  ; default value: 1000, units measurements: milliseconds.

  SmoothAniDistance=5000
  ; ... the distance of smooth animation of the NPC, is the minimum (2000), by default in the game: 2000.

  DrawDistanceMultiplier=1
  ; ... game visibility / rendering distance multiplier, by default: 1.
  ; restrictions for the multiplier with a visibility distance of 300% in the game options: for Gothic.exe - 10, for all others - 26.

  OutDoorPortalDistanceMultiplier=1
  InDoorPortalDistanceMultiplier=1
  WoodPortalDistanceMultiplier=1
  ; ... portal removal distance multiplier, default: 1
  ; OutDoor - when the GG is outside the premises / caves, on the street.
  ; InDoor - when the GG is inside the premises / caves in the house.
  ; It is recommended to increase OutDoor / InDoor values - synchronously.
  ; Wood - the visibility range of the forest portals, this type of portal is relevant only for "Gothic 1".

  zMouseRotationScale=0.1
  ; ... the rotation speed of the GG model when using the mouse in "Gothic 1", by default: 0.1.
  ; recommended values: range from 0.1 to 0.3, step - 0.01.
  ; for mice with high DPI (4000 and higher), no more than 0.2.

  EnableShields=0
  ; ... the fix includes support for the class of shields, only for files: Gothic2.exe and GothicMod.exe, - enabled (1)
  ; on or off (0), default: 0.

  No_Take_Anim=0
  ; ... disables the selection animation for any assigned keys - on (1) or off (0), by default: 0.

  RMB_No_Take_Anim=0
  ; ... forcibly assigns the keys LMB and RMB (any other keys will not work), disables the selection animation for RMB,
  ; - on (1) or off (0), by default: 0.
  ; ATTENTION: the engine supports the assignment of only 2 buttons per action. These options are mutually exclusive.
  ; only one of them can work at a time!
  ; if both are enabled, then only RBM_No_Take_Ani will work, since RBM_No_Take_Ani takes precedence over No_Take_Ani (!)
  ; if RBM_No_Take_Ani = 1 is enabled, then the left and right mouse buttons are assigned to the GAME_ACTION action, respectively, no
  ; other assignable buttons (including those from the keyboard) will not work in this case (!)
  ; if you need Ctrl, but don’t need animation, set: No_Take_Anim = 1, RMB_No_Take_Anim = 0.
  ; if you don’t need animation on RMB, set: No_Take_Anim = 0, RMB_No_Take_Anim = 1.
  ; if you don’t need animation on RMB, set: No_Take_Anim = 0, RMB_No_Take_Anim = 1.
  ; if you need animation, set: No_Take_Anim = 0, RMB_No_Take_Anim = 0.
  TRADE_VALUE_MULTIPLIER=0.5
  ; ... trade coefficient, - minimum (0.01), maximum (100.0), by default: 0.5.

  Animated_Inventory=1
  ; ... the rotation of items in the inventory is on (1) or off (0), by default: 1.

  HideFocus=1
  ; ... hide focus for dead NPCs with empty inventory - on (1) or off (0), by default: 1.

  ThrowFlag=1
  ; ... check the flag ITEM_THROW, for the ability to drop the item - on (1) or off (0), by default: 1.

  InteractionCollision=0
  ; ... miscalculation of collisions for used interactive objects - on (1) or off (0), by default: 0.

  keyDelayRate=150
  ; ... the speed of auto-repeat of a pressed key in Gothic 1, by default: 70. Recommended values: range from 10 to 300.

  keyDelayFirst=150
  ; ... the delay before starting auto-repeat of a key in Gothic 1, by default: 140. Recommended values: range from 100 to 1000.

  HighlightMeleeFocus=1
  ; ... NPC backlighting in focus - on (1) or off (0), default: 1.

  HighlightInteractFocus=1
  ; ... highlighting objects in focus - on (1) or off (0), default: 1.

  HighlightInteractNoFocus=1
  ; ... the flickering of objects out of focus is on (1) or off (0), by default: 1.

  Fight_ANI_Interrupt=0
  ; ... interruption of animation in battle - on (1) or off (0), default: 0.

  Monsters_Block_Damage=0
  ; ... allow monsters to block attacks - on (1) or off (0), default: 0.

  ReverbVolume=3.0
  ; ... a factor for the reverb volume, the higher the value, the louder the reflection of sound effects, by default: 3.0.
  ; reverb volume as a multiplier for everyone - the relative reverb of different sounds should be like in the original game.
  ; the option is available only if the sound driver SP - "DirectSound3D HW" is included in the game settings.

  RainVobCollision=1
  ; ... raindrops will collide with objects

  AbortMenuSound=1
  ; ... makes music in the G2A menu interruptible

  ShowArmor=0
  ; ... shows armor in another NPC's inventory

  UnlockParadeJumpB=1
  ; ... if in Gothic 2 you try to bounce right after the impact, then a block will be placed.
  ; From a technical point of view, this is a bug that is fixed if this option = 1. - enabled (1) or disabled (0), by default: 1
  ```
</details>

<details>
  <summary>BARRIER</summary>

  ```ini
  AlwaysON=0
  ; ... display the visual effect of the Barrier constantly - on (1) or off (0), default: 0.

  AlwaysOFF=0
  ; ... disable the visual effect of the Barrier - on (1) or off (0), by default: 0.

  DisableSound=0
  ; ... turn off the sound of the Barrier - on (1) or off (0), by default: 0.

  DisableDamage=0
  ; ... disable damage from the Barrier - on (1) or off (0), default: 0.
  ```
</details>

<details>
  <summary>INTERFACE</summary>

  ```ini
  Scale=1
  ; ... the multiplier of automatic scaling of the game interface, based on a resolution of 1024x768 pixels;
  ; included (1) or (1.1 ... and higher), scaling the interface n-times at the discretion of the user.
  ; the maximum value depends on the vertical resolution of the screen. I.e:
  ; for a resolution of 1920x1080, the maximum value will be 1080/512 = 2.10
  ; for a resolution of 3840x2160, the maximum value will be 2160/512 = 4.21
  ; higher values will be read as maximum.
  ; off (0), no scaling. By default: 1.

  ForceMenuScale=0
  ; ... force the scaling of the menu - on (1) or off (0), by default: 0.

  ScaleMenusX=640
  ; ... the size of the X menu for scaling, by default: 640, units measuring pixels.

  ScaleMenusY=480
  ; ... the size of the Y menu for scaling, by default: 480, units. measuring pixels.

  DialogBoxX=800
  DialogBoxY=600
  SubtitlesBoxX=600
  ; ... customizable options for resizing subtitle windows and dialogs, units, measuring pixels.

  ShowManaBar=1
  ; ... display of the mana indicator: hidden - (0) is displayed only with the active spell in the hands of hero - (1) is constantly displayed - (2),
  ; by default in the game: 1.

  ShowSwimBar=1
  ; ... display of the air indicator: hidden - (0) is displayed only if Gg under water - (1) is displayed constantly - (2),
  ; by default in the game: 1.

  HideHealthBar=0
  ; ... display of the life indicator: is displayed constantly - (0) hide - (1), by default in the game: 0.

  NewChapterSizeX=640
  NewChapterSizeY=480
  SaveGameImageSizeX=320
  SaveGameImageSizeY=200
  InventoryItemNoteSizeX=450
  ; ... sizes of interface elements in the game: Start of a new chapter, Saving the game, Description of objects, units measuring pixels.

  InventoryCellSize=70
  ; ... change of the size of the inventory cell, minimum (10), by default in the game: 70, units measuring pixels.

  Color_DialogChoice_Active=-1
  ; ... the color of the selected dialog line, - by default: -1 (White).

  Color_DialogChoice_Inactive=-6316129
  ; ... the color of the not selected dialog line, - by default: -6316129 (Gray).

  Color_Talk_Hero=-1
  ; ... font color for subtitles Gg, - by default: -1 (White).

  Color_Talk_NPC=-256
  ; ... the font color for NPC subtitles, - by default: -256 (Yellow).

  Color_Noise=-49408
  ; ... the font color for conversations surrounding the NPC is - by default: -49408 (Orange).
  ; Important: used only in "Gothic 1".

  Hide_STR_DEX=1
  ; ... hide the display of the second strength / dexterity value in the character's characteristics window, - on (1) or off (0), by default: 1.

  ForceDocScale = 0
  ScaleDocX = 8192
  ScaleDocY = 8192
  ; ... parameters for resizing documents, books, etc.
  ```
</details>

<details>
  <summary>SUBTITLES</summary>

  ```ini
  Control=0
  ; ... turns on subtitle display time control, - on (1) or off (0), default: 0.
  ; must be enabled to manage subtitles.

  TimeMultiplier=2.0
  ; ... time multiplier for phrases with voiced dialogue file. That is, there is one voiced phrase lasting
  ; in 10 seconds, with the installed multiplier 2.0, subtitles for games for it will be displayed for 20 seconds.

  MaxTimePerPhrase=30.0
  ; ... maximum time in seconds to display subtitles without a voice file.

  TimePerChar=100.0
  ; ... time in milliseconds to display one subtitle character without a voiced dialogue file. For example, with
  ; TimePerChar = 200.0, phrase: "Can you teach me how to fight?" contains 33 characters
  ; then it will be displayed 33 * 200/1000 = 6.6 seconds.
  ```
</details>

<details>
  <summary>MOUSE</summary>

  ```ini
  EnableWrapper = 1
  ; ... includes DirectX8 mouse control

  OnlyAxisMode = 1
  ; ... DirectX8 mouse replaces only axial operations

  SpeedMultiplierX = 1.0
  ; ... X-axis mouse speed multiplier

  SpeedMultiplierY = 1.0
  ; ... Y-axis mouse speed multiplier

  PrecisionMultiplier = 1.0
  ; ... accuracy multiplier to the mouse depending on the speed of its movement, by default: 1.0.

  ForceMouseControl = 0
  ; ... the mouse to work forcibly even if the focus of the target window is not found

  FixTargetDelay = 1.0
  ; ... determines with what time interval (seconds) (when controlling G2) is necessary to lock on the target

  GameOverlayTakeControl = 1
  ; ... allows Steam Overlay to lock control
  ```
</details>

<details>
  <summary>SHW32</summary>

  ```ini
  bShowGothicError=1
  ; ... show the output of the window with the error "OutOfMemory" - on (1) or off (0), by default: 1.

  bShowMsgBox=0
  ; ... show the message box with the error message "OutOfMemory" - on (1) or off (0), default: 0.

  bUseNewHandler=1
  ; ... activates the type of the used error handler "OutOfMemory", - enabled (1), catch errors "OutOfMemory" in all modules,
  ; even if they use their allocator, and do not access shw32.dll,
  ; or off (0), catch only those OutOfMemory that occurred when calling methods from shw32.dll, by default: 1.

  reserveInMb=50
  ; ... variable value (in the range from 5 to 300 MB) for the library to reserve memory in case of an error
  ; "OutOfMemory". This memory will be inaccessible to the game, but will allow it to complete correctly if possible in case of its occurrence.
  ; default value: 50 MB, units megabyte measurements.

  Language=ENG
  ; ... defines the language used in Union as well as the language used in plugins. By default: system language.
  ```
</details>

<details>
  <summary>PLUGINS</summary>

  ```ini
  PluginList =
  ; ... a plugin list. The separator is comma (example: some.dll, plugin2.dll)

  UseVDFS = true
  ; ... defines if plugis can be loaded from VDF volumes

  AutorunFilter = dll, m3d, src, d
  ; ... defines format of files which can be loaded from Autorun folder

  IgnoreList =
  ; ... defines plugin ignore list
  ; Using * you can ignore a list of plugins

  UnIgnoreList =
  ; ... defines plugins list, which would be ignored from IgnoreList and loaded anyway. Using comma for many items.
  ; Using * you can ignore a list of plugins

  UseAdaptiveHooks = 0
  ; ... determines whether all Detours Union hooks will be replaced with alternative patch hooks. The parameter
  ; should be used only in case of compatibility problems in any modifications, since this type of hooks may not
  ; work with 100% probability due to the peculiarities of the game bytecode, - enabled (1) or disabled (0), by default: 0.

  IgnoredAdaptiveList =
  ; ... a list of addresses (separated by commas) that should not be adapted if UseAdaptiveHooks = 1.

  ShowAdaptiveReport = 0
  ; ... outputs to the console a report on the performed adaptations, - on (1) or off (0), by default: 0.

  AutorunDependenciesSortion = 1
  ; ... determines whether plugins in the Autorun folder should be sorted according to their dependencies, - on (1) or off (0), by default: 1.
```
</details>
  
<details>
  <summary>GAME</summary>
  
  ```ini
  SaveGameToASCII = 0
  ; ... forces the game to write Saves in the form of human-readable text - on (1) or off (0), default: 0.

  SaveDATinASCII = 1
  ; ... forces the game to record a part of the save with scripts in symbolic form - on (1) or off (0), by default: 1.
  ```
</details>

<details>
  <summary>SPLASH</summary>

  ```ini
  FileName =
  ; ... specifies which DIB file (24 bit without a color-space data) will be used as the splash window image.
  ; If nothing is specified, Union will try to find a file named Splash.bmp.

  HideTitle = 0
  ; ... indicates whether to hide the current version of Union and SystemPack over the splash window - on (1) or off (0), default: 0.

  AlphaColor =
  ; ... specifies which color (RGB: "255 100 50") to use as a fully transparent area in the image.
  ```
</details>

***
### See also
← [Union settings and settings overriding](https://github.com/Gratt-5r2-test/test/wiki/Union-settings-and-settings-overriding) | [How patches works](https://github.com/Gratt-5r2-test/test/wiki/How-patches-works) →