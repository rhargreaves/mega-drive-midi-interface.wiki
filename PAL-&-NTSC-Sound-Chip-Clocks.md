## Mega Drive Clocks

### Master Clock

Mega Drive/Genesis systems have different oscillators depending on the region the hardware was manufactured for:

| System | Oscillator  |
| ------ | ----------- |
| PAL    | 53.203424 MHz  |
| NTSC   | 53.693175 MHz | 

### 68000 & YM2612 Clock

Dividing the master clock by 7 gives us the clock speed of the Motorola 68000 processor:

| System | 68k CPU     |
| ------ | ----------- |
| PAL    | 7.60048914 MHz  |
| NTSC   | 7.67045357 MHz  | 

The YM2612 chip is clocked at the same speed of the 68k.

### Z80 & PSG Clock

Dividing the master clock by 15 gives us the clock speed of the Zilog Z80 processor:

| System | Z80 CPU     |
| ------ | ----------- |
| PAL    | 3.54689493 MHz  |
| NTSC   | 3.57954500 MHz  | 

The PSG is clocked at the same speed as the Z80.

## Effect on PSG/YM2612 tunings

Because the sound chips run at different clock speeds depending on the oscillator used, two distinct frequency and tone tables are used for each system region. The interface will automatically detect the machine's region and use the correct respective table.

### PAL->NTSC or NTSC->PAL Modded Systems 

If you have modified your Mega Drive or Genesis to be able to run at both 50 and 60 Hz modes without also replacing the master clock oscillator, the tunings will not be correct. Ensure you configure your console to use the default video frequency for the region the machine was manufactured for.