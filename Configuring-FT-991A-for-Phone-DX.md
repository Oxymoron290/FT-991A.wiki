# Configuring FT-991A for Phone DX
Over the course of my (few) phone contests, I have found some settings that ensures more oomph on TX and more comfortable RX. I'll break down both TX and RX settings for FM and SSB.

## FM, Phone
Actually, not much to do, two settings only. 

1. Give the mic a *bit* of more generous mic gain
2. In the Menu set the [NAR/WIDE](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#narwide) setting to `N 9K`. In *transmit* mode, this setting will cause the transmitted signal to be a lot more 'packed' and while it might become less loud for nearby station, it assures that DX stations can pick up your signal with more comfort. During *receiving*, it will narrow down the receiving bandwidth and help your station to defend from an nearby interfering adjacent signal.

## SSB, Phone
Here, we have a bit more headroom to fiddle with.

### RX
1. In the Menu set the [NAR/WIDE](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#narwide) setting to `W`
2. Set the [WIDTH](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#width) clause to `1950`
3. Set the [SHIFT](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#shift) clause to `-220Hz`
4. Set [AGC](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#agc) mode to `FAST`
5. Set the noise blanker [NB](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#nb) to `ON`

### TX
1. Do not change your mic gain settings or add more mic gain - that will cause our TX audio to be distorted
2. In Menu item `110 - SSB TX BPF` set it to `400-2600` setting. This will cause the audio to be more 'narrow', ensuring that the power that you are transmitting is concentrated in an more narrow signal and ensuring better intelligibility and further copy.
3. I also found in my case that the [PROC](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#proc) state to `OFF` to transmit clearer audio.

Hope that helps; 73-

- PY2RAF.