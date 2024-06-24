These only apply to channels mapped to FM channels:

## Global

| Description       | CC  | Range\* |
| ----------------- | --- | ------- |
| LFO Enable        | 74  | 2       |
| LFO Frequency     | 1   | 8       |
| Ch 3 Special Mode | 84  | 2       |
| Polyphonic Mode   | 80  | 2       |

_Range determines how the possible 128 MIDI values are divided to give the respective YM2612 register value, using the formula `_midiValue / (128 / range) = registerValue` (e.g. MIDI value of 32, with a range of 8 translates into to a YM2612 register value of 2)_

## Per Channel

| Parameter                                                                                                            | CC  | Range |
| -------------------------------------------------------------------------------------------------------------------- | --- | ----- |
| Algorithm ([reference](https://github.com/rhargreaves/mega-drive-midi-interface/wiki/FM-Algorithms)) | 14  | 8     |
| Feedback                                                                                                             | 15  | 8     |
| Frequency Modulation Level (FMS)                                                                                     | 75  | 8     |
| Amplitude Modulation Level (AMS)                                                                                     | 76  | 4     |
| Stereo                                                                                                               | 77  | 4     |
| Show Parameters on UI                                                                                                | 83  | 2     |
| Device Select | 86 | 4 |

## Per Channel & Operator

| Parameter                    | Op 1<br/>CC | Op 2<br/>CC | Op 3<br/>CC | Op 4<br/>CC | Range |
| ---------------------------- | ----------- | ----------- | ----------- | ----------- | ----- |
| Total Level (TL)             | 16          | 17          | 18          | 19          | 128   |
| Multiple (MUL)               | 20          | 21          | 22          | 23          | 16    |
| Detune (DT1)                 | 24          | 25          | 26          | 27          | 8     |
| Rate Scaling (RS)            | 39          | 40          | 41          | 42          | 4     |
| Attack Rate (AR)             | 43          | 44          | 45          | 46          | 32    |
| First Decay Rate (D1R)       | 47          | 48          | 49          | 50          | 32    |
| Second Decay Rate (D2R)      | 51          | 52          | 53          | 54          | 16    |
| Secondary Amplitude (D1L/SL) | 55          | 56          | 57          | 58          | 16    |
| Release Rate (RR)            | 59          | 60          | 61          | 62          | 16    |
| Amplitude Modulation (AM)    | 70          | 71          | 72          | 73          | 2     |
| SSG-EG                       | 90          | 91          | 92          | 93          | 16    |