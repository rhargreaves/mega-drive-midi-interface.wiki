The interface allows you to make use of the YM2612's Special Mode feature, which allows you to modify the frequencies and octaves for each of the operators of Ch. 3 independently. This mode is considered an advanced feature and as such has certain restrictions and behaviours which should be understood.

## Enabling

Enable Special Mode by sending any value between 64 and 127 to CC 80 (any MIDI channel)

## Channel Mapping

By default, you can then use MIDI channels 11 - 13 to set the pitch of operators 1 - 3 by sending a Note On event with the specified pitch. The fourth operator's pitch will be continued to be controlled by MIDI channel 3.  You are also able to [re-map MIDI channels](Configuration-&-Advanced-Operations) as necessary.


## Velocity & Channel Volume

The velocities of the Note On event sent to channels 11 - 13 will be used to set the Total Level of each respective operator. Channel volume (as set via CC 7) is ignored for channels 11 - 13, and the volume of channel 3 is not considered when setting the Total Level of operators 1 - 3.