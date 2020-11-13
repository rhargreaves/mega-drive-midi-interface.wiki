## BlastEm

1. Download and install the latest nightly build of [BlastEm](https://www.retrodev.com/blastem/nightlies/). The current release (v0.6.2) does not support UDP over the emulated MegaWiFi interface which is required for RTP-MIDI.
2. Download the latest [MegaWiFi build](https://github.com/rhargreaves/mega-drive-midi-interface/releases) of the Mega Drive MIDI Interface. The MegaWiFi build is exactly the same as the standard build, but has the necessary console string in the ROM header to activate MegaWiFi support.
3. When you run BlastEm, you should see messages indicating that Apple MIDI UDP ports have been opened:

<img src="https://github.com/rhargreaves/mega-drive-midi-interface/raw/master/docs/blastem.png" width="600" />

## Configure macOS Apple MIDI Network

4. Open *Audio MIDI Setup* in the Utilities folder in Applications.
5. Select the *MIDI Studio* menu and click *Open MIDI Network Setup*.

<img src="https://github.com/rhargreaves/mega-drive-midi-interface/raw/master/docs/apple_midi.png" width="600" />

6. Create a new session using the "+" button and configure it accordingly:

* Local name = "MegaDriveLink"
* Bonjour name = *(leave blank)*
* Port = 5004
* Enabled = ticked

7. Create a new directory entry using the "+" button and configure it accordingly:

* Name = MegaDrive
* Host = 127.0.0.1 
* Port = 5006

*Note: If you are fortunate to actually have a physical MegaWiFi device, you can change out the 127.0.0.1 host IP for the IP that your device has.*

8. Tick the new directory entry and click "Connect". BlastEm should report that an Apple MIDI session has been established:

<img src="https://github.com/rhargreaves/mega-drive-midi-interface/raw/master/docs/blastem_est.png" width="600" />

You will see "Timestamp Sync" messages being generated which is an indication that the interface is receiving session "keep-alives" and sending back acknowledgements. If these stop, it's an indication that something's gone wrong!

9. Send a note on event to test the connection by using a tool like `sendmidi`:

```sh
$ sendmidi dev "MegaDriveLink" on 60 127
```

You should hear a note coming from BlastEm!

<img src="https://github.com/rhargreaves/mega-drive-midi-interface/raw/master/docs/blastem_note.png" width="600" />