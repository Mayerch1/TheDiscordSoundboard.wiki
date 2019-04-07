To enter the Device Mode, click the pipe icon on the left sidebar.

![Nagigation](https://github.com/Mayerch1/TheDiscordSoundboard/blob/master/wiki/Device-Mode/Navigation.png)

### Controls

![Overview](https://github.com/Mayerch1/TheDiscordSoundboard/blob/master/wiki/Device-Mode/Overview.png)

This mode allows you, to pass/pipe any audio source into the Soundboard. This includes your microphone, your local loopback device (mostly labeled ```Stereomix```), or installed devices like ```VCable```.

***

### Selecting A Device
If you click on the dropdown list, it extends itself and reveals all active devices, which are marked as input device. You can select one by clicking it. The selected device is then displayed within the field.

### Verifying Device Settings
On the right side, all important settings of the selected devices are listed. If the Application found any incompatible settings, it marks the invalid values with a small exclamation mark. You can still stream this device, but heavy distortions are to be expected.

The recommended values are:
* 48000 Hz sample rate
* 2 channels
* 32 bits

### Starting The Stream
After the selection of a device, simply click the ```Pass``` button in order to pass the device stream to the bot. 
From now on it will be handled as a default stream, with the only difference being the missing time information in the bottom bar. You can pause the stream by pressing the ```Play/Pause``` button on the bottom left.


