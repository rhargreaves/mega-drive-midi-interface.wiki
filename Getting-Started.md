You can use the interface with either physical hardware, or using a suitable emulator:

# Physical Hardware

## Hardware Requirements

### Console
  * SEGA Mega Drive or Genesis (PAL or NTSC)

### Connectivity

There are three main options:

**EverDrive USB**

* Mega EverDrive X7 or PRO flash cart
* USB cable from cart to PC

**Controller Port Serial Connection**

* Any flash cart (EverDrive PRO, X7, X5, X3, clone etc)
* Serial cable to controller port (port 2) [based on these specifications](https://github.com/rhargreaves/mega-drive-serial-port#hardware) 

**MegaWiFi**

* [MegaWiFi cartridge](https://github.com/doragasu/mw)
* Apple MIDI / RTP-MIDI setup on macOS or compatible

### EverDrive X7 USB Recommended

Whilst connectivity via the controller port might be fine for simple use cases, the controller port's relatively slow speed makes it unsuitable for playback of busy MIDI sequences. MegaWiFi support is relatively new and not throughly tested. EverDrive PRO works but requires a special build of the Hairless MIDI<->Serial Bridge due to the USB interface that it uses. Therefore, EverDrive X7 USB connectivity is the recommended option at present!

## Software Requirements

### EverDrive X7 USB or Controller Port Serial Cable

- MIDI to serial port virtual device, e.g. [Hairless MIDI<->Serial Bridge](http://projectgus.github.io/hairless-midiserial/)
- Optional: MIDI loop device (so software running on the same PC as the USB connection can use the MIDI interface). In macOS this is possible via the use of a ["IAC Device Bus" creatable from the Audio MIDI Setup utility](https://help.ableton.com/hc/en-us/articles/209774225-Using-virtual-MIDI-buses).

### EverDrive PRO USB

This method requires data to be sent to the EverDrive in a specific format so that it can be received by the interface. For now, I've forked a version of the [Hairless MIDI<->Serial Bridge](https://github.com/rhargreaves/hairless-midiserial) which supports the use of an "EverDrive PRO mode". 
* macOS: Download the [binary](https://github.com/rhargreaves/hairless-midiserial/releases/tag/v0.5.1).
* Other OSs: Build from source.

At some point I hope to come up with a more generic way to solve this problem.

### MegaWiFi

Unfortunately I do not own a MegaWiFi cartridge so cannot test this. I implemented support for MegaWiFi primarily as a way to run the interface locally in an emulator. If you own a MegaWiFi cartridge, I imagine you probably know what you are doing as so much as how to setup WiFI connectivity. To actually send MIDI data to the ROM, follow the instructions for using BlastEm's MegaWiFi support and replace the localhost IP address with the device's actual IP accordingly. It might work! 🤞 (and I'd be very interested to know either way!)

# Emulation

## Requirements

* [BlastEm nightly build](https://www.retrodev.com/blastem/) (or a version later than 0.6.2). Unfortunately the current release does not support UDP over MegaWiFi which the interface requires so you'll need to use a nightly build. I've tested against the Windows & macOS nightly builds. If you're using Linux/macOS, the Windows version also seems to work fine in Wine.
* Apple MIDI / RTP-MIDI setup on macOS or compatible ([rtpMIDI](https://www.tobias-erichsen.de/software/rtpmidi.html) works for Windows)

# Download

You can download pre-built ROMs from [releases](https://github.com/rhargreaves/mega-drive-midi-interface/releases).