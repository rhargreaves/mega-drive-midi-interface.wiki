## Hardware Requirements

- SEGA Mega Drive/Genesis Console
- Either:

  - Mega EverDrive X7 or PRO
  - USB cable for connecting your PC to the EverDrive X7 or PRO

  Or:

  - Generic flash cart for loading the ROM
  - USB serial cable for connectivity into Controller Port 2, [based on these specifications](https://github.com/rhargreaves/mega-drive-serial-port#hardware)

### EverDrive USB Recommended

Whilst connectivity via the controller port might be fine for simple use cases, the controller port's relatively slow speed makes it unsuitable for playback of busy MIDI sequences. EverDrive USB connectivity is the recommended option for these cases.

The EverDrive's LED will also blink when MIDI data is received.

## Software Requirements

### EverDrive X7 USB or Controller Port Serial Cable

- MIDI to serial port virtual device, e.g. [Hairless MIDI<->Serial Bridge](http://projectgus.github.io/hairless-midiserial/)
- Optional: MIDI loop device (so software running on the same PC as the USB connection can use the MIDI interface). In macOS this is possible via the use of a ["IAC Device Bus" creatable from the Audio MIDI Setup utility](https://help.ableton.com/hc/en-us/articles/209774225-Using-virtual-MIDI-buses).

### EverDrive PRO USB

This method requires data to be sent to the EverDrive in a specific format so that it can be received by the interface. For now, I've forked a version of the [Hairless MIDI<->Serial Bridge](https://github.com/rhargreaves/hairless-midiserial) which supports the use of an "EverDrive PRO mode". 
* macOS: Download the [binary](https://github.com/rhargreaves/hairless-midiserial/releases/tag/v0.5.1).
* Other OSs: Build from source.

At some point I hope to come up with a more generic way to solve this problem.

## Download

You can download pre-built ROMs from [releases](https://github.com/rhargreaves/mega-drive-midi-interface/releases).