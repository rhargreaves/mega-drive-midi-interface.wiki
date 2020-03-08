PSG envelopes are defined using a similar format to the [Echo sound engine](https://github.com/sikthehedgehog/Echo) with some notable differences. Essentially, an envelope is declared as an array of 8-bit integers. For example:

```c
u8 envelope[] = { 0x00, 0x01, 0x01, 0x01, 0x01, 
    EEF_LOOP_START, 0x00, 0x00, 0x00, 0x01, 0x01, 0x01, EEF_LOOP_END,
    0x01, 0x02, 0x03, 0x04, 0x05,
    0x06, 0x07, 0x08, 0x09, 0x0A,
    0x0B, 0x0C, 0x0D, 0x0E, 0x0F, EEF_END }
```

EEF instruments at defined as a byte per tick. The tick's frequency is either 60 Hz for NTSC systems or 50 Hz for PAL systems. The byte defines the appropriate pitch shift & attenuation to be applied.

## Attenuation

The lower "nibble" of the byte defines the attenuation:

```
0x?0 = Minimum (loudest)
0x?F = Maximum (silence)
```

Applying attenuation within a loop can be used to achieve a tremolo effect.

## Pitch Shift

The upper "nibble" can be used to define a pitch shift:

```
      0x0? = No pitch shift
-----------------------------------
0x1? = +0.05 st     0x8? = -0.05 st
0x2? = +0.1 st      0x9? = -0.1 st
0x3? = +0.2 st      0xA? = -0.2 st
0x4? = +0.5 st      0xB? = -0.5 st
0x5? = +1 st        0xC? = -1 st
0x6? = +2 st        0xD? = -2 st
0x7? = +4 st        0xE? = -4 st
```

## Markers

There are also some bytes that have special meaning:

* Every instrument must be terminated with `EEF_END` (`0xFF`). Omitting this will cause the interface to read past the definition and into the next definition or the program itself, leading to "interesting" results...
* `EEF_LOOP_START` (`0xFE`) and `EEF_LOOP_END` (`0xFD`) can be used to loop a section of the envelope for the duration that the note is held down (see Looping)

## Looping

You can loop the envelope by specifying `EEF_LOOP_START` and marking the end either with `EEF_END` or `EEF_LOOP_END` (see Note Release)

## Note Release

The MIDI interface supports an extension to the format whereby you can distinctly indicate the ending of a loop, rather than using the `EEF_END` marker. This allows you to create envelopes that continue after a note is released (useful for gradual fades etc.)