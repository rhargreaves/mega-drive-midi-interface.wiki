# Configuration

1. Download and install the latest nightly build of [BlastEm](https://www.retrodev.com/blastem/nightlies/). The current release (v0.6.2) does not support UDP over the emulated MegaWiFi interface which is required for RTP-MIDI.
2. Download the latest [MegaWiFi build](https://github.com/rhargreaves/mega-drive-midi-interface/releases) of the Mega Drive MIDI Interface. The MegaWiFi build is exactly the same as the standard build, but has the necessary console string in the ROM header to activate MegaWiFi support.
3. When you run BlastEm, you should see messages indicating that Apple MIDI UDP ports have been opened:

