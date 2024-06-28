The interface allows you to make use of the YM2612's Special Mode feature, which allows you to modify the frequencies and octaves for each of the operators of Ch. 3 independently. This mode is considered an advanced feature and as such has certain restrictions and behaviours which should be understood.

## Enabling

Enable Special Mode by sending any value between 64 and 127 to CC 80 (any MIDI channel)

## Channel Mapping

By default, you can then use MIDI channels 11-13 to set the pitch of operators 1 - 3 by sending a Note On event with the specified pitch. The fourth operator's pitch will be controlled by MIDI channel 3.  You are also able to [re-map MIDI channels](Configuration-&-Advanced-Operations) as necessary.

## Note On Events

The Note On events sent to MIDI channels 11-13 are only used to set the pitch and velocity of the operators of FM channel 3. The playing of the note is still controlled exclusively by sending a Note On event to FM channel 3. Note Off events sent to MIDI channels 11-13 are ignored.

## Note On Velocity & Channel Volume

The velocity of Note On events for MIDI channels 11-13 are now applied to the respective operators of Ch. 3. The velocity is only applied to operators which are designated output operators according to the algorithm in use. This prevents velocity from fundamentally changing the sound, rather than just the volume.

The volumes of the MIDI channels 11-13 are ignored. Only velocity of the Note On events are taken into consideration.

## Pitch Bend

Pitch Bend events sent to MIDI channels 11-13 will alter the frequency of the underlying operators respectively.