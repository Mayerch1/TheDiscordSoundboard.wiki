To enter the settings menu, press the gearwheel-icon on the left sidebar.
![Enter The Settings Menu](https://github.com/Mayerch1/TheDiscordSoundboard/blob/master/wiki/Settings.png)

## Application

The ```Application``` contains following settings:

![Application Settings](https://github.com/Mayerch1/TheDiscordSoundboard/blob/master/wiki/Settings-Application.png)

### Username
This is your Discord username, not your nickname.
It is usually located at the bottom-left corner of Discord, or in the popup when you click on your user (in a voice channel or in the right bar).
It follows the naming convention ```Name#1234```

If you enter a valid name, TDS will resolve your avatar at the top-right corner.
Furthermore it will enable 'auto-join', which let's the Bot always connect to your channel.

### Token
Here you need to enter the token gathered when [creating the bot](https://github.com/Mayerch1/TheDiscordSoundboard/wiki/Configure-The-Bot)

### Storage Directory
This specifies the location of the user files.
It stores your preferences, buttons and most permanent data following in the future.

### Volume Cap

Streaming files with the discord API is very loud.
For this you can cap the volume to a specific percentage between 0 and 100.
The default 30% means, that your stream is not getting louder than 30% of the maximum volume.
(The decimal of this slider (30% -> 0.3) will be multiplied with the decimal of your normal volume slider at the bottom-right corner)

## Files

The ```Files``` contains following settings:
[insert Image]

### Media-Sources

Here you can define all directories, which should be scanned by the bot.
All music files within those folders will be shown in the [Search Mode](https://github.com/Mayerch1/TheDiscordSoundboard/wiki/Search-Mode).
