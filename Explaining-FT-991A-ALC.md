# Explaining your transceiver's ALC

## What is ALC?
ALC means "Automatic Level Control". The ALC actuates during transmission only.

Think of ALC as a regulator. For example, something that automatically bucks a strong signal, by reducing the input signal gain/amplification - and keeping the output within a safe maximum threshold (ALC attack). And when this strong signals ceases, the ALC slowly increases the input amplification to allow the output of this weaker signal (ALC release). Usually, ALC is quick to attack, and slow to release. You can notice this behavior in your equipment meter - if you yell "PA!" at the mic, you will see the ALC needle/meter jump quickly and fall slowly. Check this [Maxim's application note](https://pdfserv.maximintegrated.com/en/an/AN3673.pdf) for more details.

Its actuation, thresholds etc are defined on the factory alignment. 

## What is the ALC's importance?
It is _very_ important - especially in SSB (USB, LSB) modes, voice or data. It is intended to keep the input signal gain within a safe threshold, avoiding overdrive, signal clipping or even damage to your equipment's transmit stage - as well keeping non-linearities under reins.

Other than protecting your radio, the ALC meter will provide you a visual cue on how you are driving your equipment so you can adjust your gain settings to an optimal range, given the mode that you are running.

Some equipment takes advantage of the ALC control over the final gain stage and mixes the SWR information with the ALC data, basically injecting the  SWR information into the ALC circuit, and causing the radio to fold-back the transmission power in order to avoid damage.

## How do I interpret my ALC meter?
The ALC indication is only shown during transmission. Select your radio [meter](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#meter) control/button/menu/knob to `ALC`.

It is usually a sub-scale up to almost half the meter. In FT-991A it is a blue bar under the S-Meter scale.

![FT-991A ALC Meter and scale](https://user-images.githubusercontent.com/3044503/99148952-a1a07080-2669-11eb-9183-8acc0e748ef9.jpg)

*FT-991A ALC Meter. The ALC blue bar range is highlighted in the orange square*

## How do I set a good ALC?
The ALC is not something that you directly _control_ via knobs - but _influence_ instead. In order to set a proper ALC level you use the **gain** controls - In FT-991A [MIC GAIN](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#mic-gain) if in voice, or in digital modes, the volume control in your digital software (preferred way). If your digital modes software does not provide a TX Volume control, then use the [DT GAIN](https://github.com/rfrht/FT991A-PAT/wiki/appendix-ft-991-a-menu-settings#dt-gain) control.

And - surprise - there are different ALC requirements for Voice and Data modes. Keep reading.

### Configuring ALC for Voice
Due to the nature of the human voice and how we perceive it, it is interesting (and optimized in terms of power) to **keep the meter within the ALC range**, to the point that your peak modulation reaches the _end_ of scale, but does not exceed it. If it is barely tickling the ALC meter, that means that you have way too few gain, crank up the gain.

Configure your microphone gain to the point that **your meter swings happily through the ALC range** as you speak, not too shy, not exceeding it - that's the optimal ALC setting for your voice communication.

### Configuring ALC for Data Modes
Digital modes like FT8, PSK, etc - digital modes have entirely different requirements in terms of ALC.

As explained above, the ALC circuit acts by ducking the 'offending' signal above a threshold - and this is not desirable at all in digital modes. Excessive signal drive causes signal clipping, ringing and will yield an undecipherable signal from your station.

![FT-991A ALC Control - FT8 - way too much ALC](https://user-images.githubusercontent.com/3044503/99148949-9d745300-2669-11eb-8742-97e4d25fb44a.jpg)

*Excessive signal drive, way past ALC range, yielding a distorted signal, hampering the decode of your transmission*

**The right ALC level for digital modes** is **slim** (up to a third of ALC scale) **to no** ALC indication in your meter. If you are getting past half the scale, you are way above order.

![FT-991A ALC Control - FT8 - ideal ALC settings](https://user-images.githubusercontent.com/3044503/99148957-a82ee800-2669-11eb-8b70-06ee34429f91.jpg)

*Ideal ALC settings, meter indicating a slight ALC presence*

#### Why keep ALC low for digital modes?

Simply, because other than the distortion, it is of no use to have more ALC. I'd like to suggest a quick test, so you can see by your own eyes:

1. Transmit your digital tone with half or past half ALC indication
2. Check the power meter
3. Now, reduce the gain until you have no to very little ALC indication
4. Check the power meter again

The power meter indication in both steps `2` and `4` will show the same. With the catch that the signal quality in `4` is better than `2`.

## My ALC meter is constant in FM, CW and AM!
Yes - and that's the reason you don't have ALC meter in your FM or AM-only HT transceiver.

AM, FM and CW outputs a constant power - no matter if you are muted or yelling at the microphone. The AM, FM and CW ALC levels are defined in factory alignment, and can't be controlled or influenced by your modulation. So you put your radio at the maximum transmit power and key a CW, FM or AM transmission, the ALC level will indicate the end of its "good" range.

Conversely, SSB modes (LSB and USB) does not output *any* power if you key down and say nothing. So, in SSB modes silence equals no power being transmitted. That's why you see your power meter swing happily as you talk on the radio - and this doesn't happens in AM FM or CW - It's all (transmitting) or nothing (receiving).

Due to this nature of SSB, difference of microphones, operating phone or digital modes etc, you are expected to set your proper ALC levels so the transceiver can yield its best performance.

## Bonus content: ALC's reception brother; AGC
Já na etapa de RECEPÇÃO, existe o "Irmão" do ALC, o AGC, ou "Controle Automático de Ganho". O AGC atua quando chega um sinal muito forte na etapa de **recepção**, reduzindo o ganho dos amplificadoers de entrada, para um sinal de entrada forte ser recebido confortavelmente. Com o AGC atuando em um sinal forte reduzindo sua amplificação, pode dificultar a recepção de um sinal mais fraco. Pense você conversando em SSB com uma estação fraca em 7.105 e em 7.107.50 chega um sinal muito forte - É bem possível que o sinal de 7.107 vai atacar o AGC do rádio vai atuar e dificultar seu QSO em 7.105. É por isso que existem filtros estreitos opcionais para o rádio, etc. para que você possa 'estreitar' a faixa de recepção de seu rádio, e estes sinais fortes vizinhos não afetarem (tanto) seu QSO.
O AGC normalmente dá para configurar. Existe o AGC 'Fast' e 'Slow' (rápido/lento).
Em um QSO de fonia, o AGC lento (slow) é mais agradável. Durante a modulação em SSB, existem momentos em que o sinal é baixo ou simplesmente silêncio. A queda lenta do AGC, vai fazer com que esses momentos de pausa ou sinal baixo fiquem mais silenciosos. Já se o AGC cai rapidamente, nessas pausas/sinal baixo, você vai ouvir mais o chiado de 'banda vazia', o ruído de estática. O AGC rápido é interessante para modos digitais - ou em fonia, em sinais muito fracos, quase ali na linha de ruído.

Hope that helps; 73 de PY2RAF.

![](https://rf3.org:8443/q/wink-alc.png)