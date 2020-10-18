# Configuring FT-991A for Phone DX
Over the course of my (few) phone contests, I have found few configurations that ensures more oomph on TX and more comfortable RX. I'll break down both TX and RX settings for FM and SSB.

## FM, Phone
Actually, not much to do, two settings only. 

1. Give the mic an more generous mic gain
2. In the Menu set the [NAR/WIDE](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#narwide) setting to `N 9K`. In *transmit* mode, this setting will cause the transmitted signal to be a lot more 'packed' and while it might become less loud for nearby station, it assures that DX station can pick up your signal with more comfortable. During *receiving*, it will narrow down the receiving bandwidth and causing your station to defend from an nearby adjacent signal.

## SSB, Phone
Here, we have a bit more headroom to fiddle with.

### RX
1. In the Menu set the [NAR/WIDE](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#narwide) setting to `W`
2. Set the [WIDTH](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#width) clause to `1950`
3. Set the [SHIFT](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#shift) clause to `-220Hz`
4. Set [AGC](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#agc) mode to `FAST`
5. Set the noise blanker [NB](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#nb) to `ON`

### TX
1. In Menu item `110 - SSB TX BPF` set it to `400-2600` setting. This will cause the audio to be more 'narrow', ensuring that the power that you are transmitting is concentrated in an more narrow signal and ensuring better intelligibility and further copy.

Hope that helps; 73-

- PY2RAF.