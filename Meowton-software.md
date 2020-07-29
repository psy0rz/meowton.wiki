# Meowton software 

Preview of software: https://youtu.be/MHWvX9gfuJ0

## ESP32 microcontroller

Meowton is controlled by a single ESP32 controller. Its recommend to use a version with 4MB PSRAM.


## Flashing Micropython

First make sure your ESP32 has the correct Micropython version.

Follow the instructions here: https://micropython.org/download/esp32/

Currently i'm using: _esp32spiram-idf3-20191220-v1.12.bin_


## Uploading meowton to your ESP32

Notes: 

* I use `vscode` with the `pymakr` extension to upload the files to the ESP32.
* Make sure you open and upload the `micropython` directory, and not the whole repository.

First copy `config.py.example` to `config.py` and edit it.

Its important you enter your WIFI-settings. The other settings are not important right now.

Now press the upload button in the bar to actually upload the files. You'll see something like this:

![](img/first%20upload.png)

NOTE: pymakr or the esp sometimes have issues after you uploaded a few times. In that case a reset via the actual reset button usually helps. Or press ctrl-c a few time. Or close the window by clicking the trashcan.

### First boot

After this MEOWTON should boot and you should see something like this:

![](img/firstboot.png)

The errors are normal, since the hardware isn't configured yet.

It should connect to your wifi and it should tell you where to reach the webinterface.


**work in progress..rest of instruction will follow soon**


## Troubleshooting

### I keep having upload problems in pymakr.

If you keep having problems uploading/writing files your flash filesystem may be corrupt.

Use this to reformat it: **You will lose all your data stored on the ES32**
```python
import os
import flashbdev
os.VfsFat.mkfs(flashbdev.bdev)
```
