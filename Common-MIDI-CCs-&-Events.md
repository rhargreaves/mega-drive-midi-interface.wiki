### Events

The following MIDI events are supported:

- Note On/Off
- Pitch Bend (+/- 2 st)
- Program Change (selects FM preset or PSG envelope)
- Universal SysEx Messages
- Reset (resets all parameters)

### Common MIDI CCs

These are supported across FM and PSG channels:

| CC  | Description           | Effect                                                                 | Values                                             |
| --- | --------------------- | ---------------------------------------------------------------------- | -------------------------------------------------- |
| 7   | Channel Volume        | Output Operator Total Level (FM),<br/>Attenuation (PSG)                | 0 - 127: [Logarithmic](https://github.com/rhargreaves/mega-drive-midi-interface/blob/140b8dcf3290987bf5d63586808f8ba4b1b0dcf0/src/synth.c#L16)             |
| 10  | Panning               | Stereo                                                                 | 0 - 31: Left<br>32 - 95: Centre<br>96 - 127: Right |
| 120 | All Sounds Off        | Same as CC 123                                                         | Any                                                |
| 121 | Reset All Controllers | Reset MIDI parameters and dynamic channel mappings (dynamic mode only) | Any                                                |
| 123 | All Notes Off         | Key Off (FM),<br/>Max. Attenuation (PSG)                               | Any                                                |