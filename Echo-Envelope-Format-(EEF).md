PSG envelopes are defined using a similar format to the [Echo sound engine](https://github.com/sikthehedgehog/Echo). Essentially, an envelope is declared as an array of 8-bit integers:

```c
static const u8 ENVELOPE[] = { 
    0x00, 0x01, 0x01, 0x01, 0x01, 
    EEF_LOOP_START, 0x00, 0x00, 0x00, 0x01, 0x01, 0x01, EEF_LOOP_END,
    0x01, 0x02, 0x03, 0x04, 0x05,
    0x06, 0x07, 0x08, 0x09, 0x0A,
    0x0B, 0x0C, 0x0D, 0x0E, 0x0F, EEF_END };
```

Every envelope must end with `EEF_END` (0xFF). It can optionally contain a `EEF_LOOP_START` (0xFE) marker (see Looping)


## Looping

You can loop the envelope by specifying `EEF_LOOP_START` and marking the end either with `EEF_END` or `EEF_LOOP_END` (see Note Release)

## Note Release

The MIDI interface supports an extension to the format whereby you can distinctly indicate the ending of a loop, rather than using the `EEF_END` marker. This allows you to create envelopes that continue after a note is released (useful for gradual fades etc.)