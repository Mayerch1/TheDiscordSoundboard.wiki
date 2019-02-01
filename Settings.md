To enter the settings menu, press the gearwheel-icon on the left sidebar.

![Enter The Settings Menu](https://github.com/Mayerch1/TheDiscordSoundboard/blob/master/wiki/Settings/Settings.png)

## Application

```Application``` contains following settings:

![Application Settings](https://github.com/Mayerch1/TheDiscordSoundboard/blob/master/wiki/Settings/Settings-Application.png)

### Username
This is your Discord username, not your nickname.
It is usually located at the bottom-left corner of Discord, or in the popup when you click on your user (in a voice channel or in the right bar).
It follows the naming convention ```Name#1234```

If you enter a valid name, TDS will resolve your avatar at the top-right corner.
Furthermore it will enable 'auto-join', which let's the Bot always connect to your channel.

### Token
Here you need to enter the token gathered when [creating the bot](Configure-The-Bot)

### Storage Directory
This specifies the location of the user files.
It stores your preferences, buttons and most permanent data following in the future.

### Volume Cap

Streaming files with the discord API is very loud.
For this you can cap the volume to a specific percentage between 0 and 100.
The default 30% means, that your stream is not getting louder than 30% of the maximum volume.
(The decimal of this slider (30% -> 0.3) will be multiplied with the decimal of your normal volume slider at the bottom-right corner)

## Appearance
```Appearance``` contains following settings:
![Appearance Menu](https://github.com/Mayerch1/TheDiscordSoundboard/blob/master/wiki/Settings/Appearance.png)

Here you can switch between the `light` and `dark` mode, by flipping the corresponding switch.
You can also change the primary and accent colors, by pressing the buttons. A popup will offer you all options. Whenever you click on one color it will by directly applied to the application.

## Preferences
```Preferences``` contains following settings:
![Preferences Menu](https://github.com/Mayerch1/TheDiscordSoundboard/blob/master/wiki/Settings/Preferences.png)

You can setup the page, which is going to be loaded on program launch. Whenever you disable a Module it will keep to the old choose and will further load this module until you switch it.
If a Module cannot be loaded for any reasons, it will fallback to the [Button Mode](Button-Mode).

[History Length](Playlist-Mode#open-history) and [Video History Length](Stream-Mode#history) are determing the amount of tracks/videos to save in the history. Whenever the slider is lowered below the current level, the tracks above the new limit will be removed at the next time the corresponding list is updated.

## Modules
```Modules``` contains following settings:
![Module Menu](https://github.com/Mayerch1/TheDiscordSoundboard/blob/master/wiki/Settings/Modules.png)


You can enable and disable some modules in this menu. By unchecking the module, the navigation entry will dissapear and you can no longer use this module. The same effect can be achieved by deleting the ```.dll``` of the modules in your installation folder. 
As soon as you reenable the module, it will be loaded and you can continue using it.

## Files
```Files``` contains following settings:

![File Menu](https://github.com/Mayerch1/TheDiscordSoundboard/blob/master/wiki/Settings/Files.png)

### Library Locations
Here you can define all directories, which should be scanned by the bot.
All music files within those folders will be shown in the [Search Mode](Search-Mode).

### Supported File Extensions
Here you can define all supported file extensions. This will determin the files the application searches in your ```Library Locations``` and it will enable you to drag and drop files of those types.

Usually the list already contains all file extensions your computer supports but if you installed some extensions manually on your Windows OS, you can add the entry by yourself. You can also remove entries, if you no longer want them to be in your playlists.
Note: This will not affect titles, which are already added to playlists.

## Setup

You can restart the introduction sequence by clicking the corresponding button.
This will only reset the data wich are newly entered into the upcoming windows.

To reset all saved data, go into your [storage directory](#storage-directory) and delete the files you wish to remove.
