# Using FT-991/A Filters to improve your FT-8 reception.

So you are in the early morning, trying to take advantage of greyline propagation, you are almost working that China or Korean station when then suddenly... Well, that good nearby fellow ham radio operator starts operating at the same FT8 time slot of yours. What to do? Go to a quiet room and weep a bit? Cuss or curse the fellow operator?

Nah. **Work it out**.

I found two very useful tools in FT-991A, which surely can be used by any modern transceiver. Namely: **Notch Filter** and **Bandwidth Filter**. Let's examine each of them.

## NOTCH FILTER
A picture is worth a thousand words. 

![ft8-notch](https://user-images.githubusercontent.com/3044503/81507037-d1447980-92d0-11ea-9ae3-804f86ccea60.png)

On the above screenshot, I had CX4ACH and LW4EAZ (red square) pouring a very strong signal here. How to wipe them out?

At the frequency slider, I identified the center frequency that they were transmitting (around 970 Hz, Orange arrow) - and all I had to do was enable the 991's [NOTCH](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#notch) Filter to 970 Hz:

![ft-991a-notch-filter](https://user-images.githubusercontent.com/3044503/81507040-d3a6d380-92d0-11ea-8325-bd7680d8e432.JPG)

The result? 

CX4ACH and LW4EAZ were wiped out, UN7VZ raised from -22 to -17; DL3TW raised from -11 to -10 dB (green squares) - and the general reception also improved; the strong signals attacked my radio AGC - and since the notch wiped out these signals, you can see the background got noticeable lighter after I notched the signals.

## BANDWIDTH FILTER
This is a bit more laborious and requires a bit more of fiddling.

By default, we will want the radio's front-end as wide as possible right, so we can see as much signal of interest as possible, right? That translate to usual 2.4 kHz to 3 kHz of bandwidth that is captured by your radio and rendered by the FT8 software.

But - How do I manage to receive only **that signal** and getting rid of everything else?

The [WIDTH](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#width) filter might come to your rescue.
First of all, you have to center your signal of interest to around 1 kHz. Of course the strong nearby signal will make your life harder so play with your estimates or you can also add or subtract to your VFO frequency.
And finally, narrow down your bandwidth to get rid of the interfering signal! See the below picture:

[![ft8-bw-filter](https://user-images.githubusercontent.com/3044503/81507758-d1934380-92d5-11ea-9455-5d93e5acada0.png)](https://user-images.githubusercontent.com/3044503/81507758-d1934380-92d5-11ea-9455-5d93e5acada0.png)

So, I moved the signal of interest to around 1 kHz, selected the Narrow bandwidth filter (500 Hz) and finally the interfering signal is entirely off the scope - and even more signals popped up.

FT-991A settings:

* Select the [NAR/WIDE](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#narwide) option to `N`
* Tune the [WIDTH](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#width) filter to `500 Hz`

![](https://rf3.org:8443/q/imagens/ft-991a-low-bandwidth-settings.jpg)

# OTHER GENERAL RECOMMENDATIONS
* [AGC](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#agc): Use `FAST`.
* [Noise Blanker](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#nb): `ON`. Turned out good results from me blanking out some interference
* [Amplifiers](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#ipo): Use **minimal** setting enough to have your S-meter swinging above S0.
* [Bandwidth filter](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#width): Normally as wide as possible. Narrow it to dodge interfering signals.
* [NAR/WIDE](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#narwide): Generally, `WIDE`. Use the `NARROW` mode when seizing some target signal.
* [CONTOUR](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#cont): Not of help in FT8, should be `OFF`.
* [DNR](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#dnr): **Avoid** as it might distort the signal of interest, should be `OFF`.
* [DNF (Autonotch)](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#dnf): **MUST** be `OFF`. The DNF is meant to silence off signals with a constant carrier, such those dear fellas that tunes over a frequency that is in use. FT8 tends to be perceived as a offending signal and might be notched out thus this should remain off
* [SHIFT](/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#shift): Interesting to get rid of strong signals at the band edges. Should be at `zero` and used in a as-needed fashion.

Hope that helps!

Happy ~~videobingo~~FT8ing,

- Rodrigo, PY2RAF.