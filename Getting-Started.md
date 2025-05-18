You can use the interface with either hardware, or using a suitable emulator:

# Hardware

## Requirements

### Console
  * SEGA Mega Drive or Genesis (PAL or NTSC)

### Connectivity

There are three main options:

**1. EverDrive USB**

* Mega EverDrive X7 or PRO flash cart
* USB cable from cart to PC

**2. Controller Port Serial Connection**

* Any flash cart (EverDrive PRO, X7, X5, X3, clone etc)
* Serial cable to controller port 2 (or the ext/modem port [via configuration](https://github.com/rhargreaves/mega-drive-midi-interface/blob/4126f44157e482794ca93ea5583c752170be3942/src/user_prefs.h#L32)) [based on these specifications](https://github.com/rhargreaves/mega-drive-serial-port#hardware)

**3. MegaWiFi**

* [MegaWiFi cartridge](https://github.com/doragasu/mw)
* Apple MIDI / RTP-MIDI setup on macOS or compatible

### Recommendation: EverDrive X7 USB

Whilst connectivity via the controller port might be fine for simple use cases, the controller port's relatively slow speed makes it unsuitable for playback of busy MIDI sequences. MegaWiFi support is relatively new and not throughly tested. EverDrive PRO works but requires a specific forks of "MIDI to serial" tooling the due to the messaging protocol that it uses.

## Software

### EverDrive X7 USB or Controller Port Serial Cable

You'll need a **MIDI to Serial virtual device**:

* [serialmidi](https://github.com/raspy135/serialmidi) (Windows, macOS & Linux). You may also need a **MIDI loop device** (so software running on the same PC as the USB connection can use the MIDI interface). In macOS this is possible via the use of a ["IAC Device Bus" creatable from the Audio MIDI Setup utility](https://help.ableton.com/hc/en-us/articles/209774225-Using-virtual-MIDI-buses).
* [ttymidi](https://github.com/cjbarnes18/ttymidi) (Linux)
* [Hairless MIDI<->Serial Bridge](http://projectgus.github.io/hairless-midiserial/) (Windows, macOS & Linux). Similar to _serialmidi_, but older and with a GUI. It is no longer in development.

### EverDrive PRO USB

This method requires data to be sent to the EverDrive in a specific format so that it can be received by the interface. There are again a few options depending on your OS:

* [Fork of serialmidi](https://github.com/rhargreaves/serialmidi) that supports the use of an "EverDrive PRO mode" (Windows, macOS & Linux)
* [Fork of ttymidi](https://github.com/rhargreaves/ttymidi-mega-drive-midi-interface) (thanks [jaffa225](https://github.com/jaffa225)!). Use the `-m` or `--megaeverdrivepro` option to support the Mega EverDrive PRO header format.
* [Fork of Hairless MIDI<->Serial Bridge](https://github.com/rhargreaves/hairless-midiserial) that supports the use of an "EverDrive PRO mode" (Windows, Intel macOS & Linux). [macOS build is available](https://github.com/rhargreaves/hairless-midiserial/releases/tag/v0.5.1) with other operating systems requiring building from source.


## Utilities

This repo contains a number of scripts to help automate configuration of the Mega Drive MIDI interface. Check out the [Utilities](https://github.com/rhargreaves/mega-drive-midi-interface/wiki/Utilities) page for more info.

### MegaWiFi

Unfortunately I do not own a MegaWiFi cartridge so cannot test this. I implemented support for MegaWiFi primarily as a way to run the interface locally in an emulator. If you own a MegaWiFi cartridge, I imagine you probably know what you are doing as so much as how to setup WiFI connectivity. To actually send MIDI data to the ROM, follow the instructions for using BlastEm's MegaWiFi support and replace the localhost IP address with the device's actual IP accordingly. It might work! 🤞 (and I'd be very interested to know either way!)

# Download

You can download pre-built ROMs from [releases](https://github.com/rhargreaves/mega-drive-midi-interface/releases).

# Emulation

## Requirements

* [BlastEm nightly build](https://www.retrodev.com/blastem/) (or a version later than 0.6.2). Unfortunately the current release does not support UDP over MegaWiFi which the interface requires so you'll need to use a nightly build. I've tested against the Windows & macOS nightly builds. If you're using Linux/macOS, the Windows version also seems to work fine in Wine.
* Apple MIDI / RTP-MIDI setup on macOS or compatible ([rtpMIDI](https://www.tobias-erichsen.de/software/rtpmidi.html) works for Windows)

Check the [guide](https://github.com/rhargreaves/mega-drive-midi-interface/wiki/BlastEm-&-MegaWiFi-Guide) for more information.

# Demo Mode

From v1.12 upwards there is a demo mode which can be activated by pressing A whilst the interface is awaiting MIDI input. In this mode, the interface will play a note repeatedly until the console is reset.

Controls (controller 1):

* Up = Raise the pitch one semitone
* Down = Lower the pitch one semitone
* Left = Decrement the MIDI program number
* Right = Increment the MIDI program number
