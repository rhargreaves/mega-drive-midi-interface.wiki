# Events

The following MIDI events are supported:

- Note On/Off
- Pitch Bend (defaults to ±2st, [configurable](#registered-parameter-numbers-rpns))
- Program Change (selects FM preset or PSG envelope)
- Universal SysEx Messages (see [Configuration & Advanced Operations](https://github.com/rhargreaves/mega-drive-midi-interface/wiki/Configuration-&-Advanced-Operations))
- Reset (resets all parameters)

# Control Changes (CCs)

These are supported across FM and PSG channels:

| CC  | Description           | Effect                                                                 | Values                                             |
| --- | --------------------- | ---------------------------------------------------------------------- | -------------------------------------------------- |
| 5   | Portamento Time       | Otherwise known as Glide Rate. Constant rate (wider note distances take longer to complete). Initial value is 64.                                                       | 0: Shortest<br>127: Longest  |
| 7   | Channel Volume        | Output Operator Total Level (FM),<br/>Attenuation (PSG)                | 0 - 127: [Logarithmic](https://github.com/rhargreaves/mega-drive-midi-interface/blob/140b8dcf3290987bf5d63586808f8ba4b1b0dcf0/src/synth.c#L16)             |
| 6   | Data Entry (MSB)      | Sets the upper 7-bits of the currently selected RPN's value | 0 - 127 |
| 10  | Panning               | Stereo                                                                 | 0 - 31: Left<br>32 - 95: Centre<br>96 - 127: Right |
| 38  | Data Entry (LSB)      | Sets the lower 7-bits of the currently selected RPN's value | 0 - 127 |
| 65  | Portamento On/Off     | Enables portamento/glide for concurrently played notes (legato style). Only effective for static/monophonic channels.      | 0 - 63: Off<br>64 - 127: On  |
| 85  | Fine Tune             | Detunes the channel. When notes are mirrored across channels, this can aid in creating unison/chorus effects.         | 0: -64 cents<br>64: 0 cents<br>127: +63 cents |
| 87 | Store FM Preset        | Stores the current FM parameters of the channel to the specified MIDI program | 0 - 127 |
| 100 | RPN (LSB)             | Selects the RPN (lower 7-bits). Default is 127 (null RPN) | 0 - 127 |
| 101 | RPN (MSB)             | Selects the RPN (upper 7-bits). Default is 127 (null RPN) | 0 - 127 |
| 120 | All Sounds Off        | Same as CC 123                                                         | Any                                                |
| 121 | Reset All Controllers | Reset MIDI parameters and dynamic channel mappings (dynamic mode only) | Any                                                |
| 123 | All Notes Off         | Key Off (FM),<br/>Max. Attenuation (PSG)                               | Any                                                |

## Registered Parameter Numbers (RPNs)

| RPN (MSB, LSB) | Name | Description |
| -------------- | ----------- | ---- |
| 0, 0           | Pitch Bend Sensitivity | Set the +/- range of semitones via the Data Entry MSB CC, and the +/- range of cents via the Data Entry LSB CC. Default is 2 semitones. |

## Global FM

Send these to any MIDI channel.

| Description       | CC  | Range\* |
| ----------------- | --- | ------- |
| LFO Enable        | 74  | 2       |
| LFO Frequency     | 1   | 8       |
| Ch 3 Special Mode | 80  | 2       |
| Polyphonic Mode   | 84  | 2       |
| DAC Enable        | 78  | 2       |

Range determines how the possible 128 MIDI values are divided to give the respective YM2612 register value, using the formula `midiValue / (128 / range) = registerValue` (e.g. MIDI value of 32, with a range of 8 translates into to a YM2612 register value of 2)

## Per Channel FM

| Parameter                                                                                                            | CC  | Range |
| -------------------------------------------------------------------------------------------------------------------- | --- | ----- |
| Algorithm ([reference](https://github.com/rhargreaves/mega-drive-midi-interface/wiki/FM-Algorithms)) | 14  | 8     |
| Feedback                                                                                                             | 15  | 8     |
| Frequency Modulation Level (FMS)                                                                                     | 75  | 8     |
| Amplitude Modulation Level (AMS)                                                                                     | 76  | 4     |
| Stereo                                                                                                               | 77  | 4     |
| Show Parameters on UI                                                                                                | 83  | 2     |
| Device Select | 86 | 4 |

### Operators

| Parameter                    | Op 1<br/>CC | Op 2<br/>CC | Op 3<br/>CC | Op 4<br/>CC | Range |
| ---------------------------- | ----------- | ----------- | ----------- | ----------- | ----- |
| Total Level (TL)             | 16          | 17          | 18          | 19          | 128   |
| Multiple (MUL)               | 20          | 21          | 22          | 23          | 16    |
| Detune (DT/DT1)              | 24          | 25          | 26          | 27          | 8     |
| Rate Scaling (RS)            | 39          | 40          | 41          | 42          | 4     |
| Attack Rate (AR)             | 43          | 44          | 45          | 46          | 32    |
| Decay Rate (DR/D1R)          | 47          | 48          | 49          | 50          | 32    |
| Sustain Rate (SR/D2R)        | 51          | 52          | 53          | 54          | 16    |
| Sustain Level (SL/D1L)       | 55          | 56          | 57          | 58          | 16    |
| Release Rate (RR)            | 59          | 60          | 61          | 62          | 16    |
| Amplitude Modulation (AM)    | 70          | 71          | 72          | 73          | 2     |
| SSG-EG*                      | 90          | 91          | 92          | 93          | 16    |

### SSG-EG

See the Plutiedev site for a [description of the SSG-EG register](https://plutiedev.com/ym2612-registers#reg-90).

| Effect                   | CC Values |
| ------------------------ | --------- |
| Off                      | 0 - 63    |
| Envelope 1                | 64 - 71   |
| Envelope 2                | 72 - 79   |
| Envelope 3                | 80 - 87   |
| Envelope 4                | 88 - 95   |
| Envelope 5                | 96 - 103  |
| Envelope 6                | 104 - 111 |
| Envelope 7                | 112 - 119 |
| Envelope 8                | 120 - 127 |

> [!WARNING]
> GenMDM's behaviour differs from the above. It [maps the effects across 0 to 63](https://chipmusic.org/forums/post/264746/#p264746) instead of 0 to 127.

