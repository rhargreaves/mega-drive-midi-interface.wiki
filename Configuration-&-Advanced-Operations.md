## Configuration & Advanced Operations

The interface is configurable by sending SysEx messages to the Mega Drive. There are also a number of advanced operations which have a specific effect when received. A list of all possible SysEx messages are given below:

| Name                            | SysEx Sequence      | Description                                                                                                                                                                                        |
| ------------------------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| General MIDI Reset              | `7E 7F 09 01`       | Force all notes off on all channels and resets all MIDI channel mappings.                                                                                                                          |
| Remap MIDI Channel              | `00 22 77 00 xx yy` | Remap MIDI channel _xx_ to device channel _yy_<br/>_xx_ = MIDI channel (0-15), unassigned (127)<br/>_yy_ = FM (0-5), PSG (6-9), unassigned (127)                                                   |
| Ping                            | `00 22 77 01`       | Interface responds with a _pong_ SysEx reply (`00 22 77 02`). Intended for use in measuring MIDI round-trip latency.                                                                               |
| Dynamic Channelling Mode        | `00 22 77 03 xx`    | Dynamically assigns MIDI channels to idle FM/PSG channels to allow for maximum polyphony and variation in instrumentation.<br/>_xx_ = Enable (01) / Disable (00)                                   |
| Non-General MIDI CCs            | `00 22 77 04 xx`    | Respond to non-General MIDI CCs.<br/>_xx_ = Enable (01) / Disable (00)                                                                                                                             |
| Polyphony Sticks to Device Type | `00 22 77 05 xx`    | MIDI channel polyphony will stick to originally assigned device type (FM or PSG). Enable for consistent voicing, but disable to allow for maximum polyphony.<br/>_xx_ = Enable (01) / Disable (00) |
| Load User Defined PSG Envelope  | `00 22 77 06 ...`   | [Loads a custom PSG envelope](https://github.com/rhargreaves/mega-drive-midi-interface/wiki/PSG-Envelopes#loading-user-defined-envelopes)                                                          |
