# Work in progress.

# Introduction
The *standard* FT-991A operator definitely will not have any of these concerns that I'm describing here - But if you 

# Feeding the FT-991A
The 991A TX can be fed via the obvious **front Microphone port**, the **USB interface card** - and also, via the **RTTY/Data port**.

But, how to instruct the radio to use the right sound source?

# Default settings
If you are feeding the radio via either the **RTTY/Data** port or the **USB** port, the radio defaults to the **RTTY/Data** port! It means: No matter how you drive your USB port, in its default settings the radio *will not transmit* your content. 

In order to enable the USB audio, you need to enter the `Setup` mode, and change the source port for its respective mode. The 991A provides a fine mesh setting, so you can configure different modes to use different audio sources. These settings are either `USB` or `DATA` in menu configuration clauses:

* AM: `045 AM Port Select`
* DATA-USB or DATA-LSB: `072 Data Port Select`
* DATA-FM or FM: `077 FM Pkt Port Select`
* LSB or USB: `109 SSB Port Select`

So you can have different modes using different ports.

# Transmit time! 
The 991A provides 6 different ways to engage the radio in transmit mode. Namely:

## CAT
This is done via the `TX1;` serial command, via either the **USB Enhanced COM port**, or the **CAT/GPS** port, if configured to do so. The `TX0` commands a stop transmission.

## PTT
This is done on the front mic port, when you press the push-to-talk button. Some other external microphones, like Heil's, provides a special cable with PTT provisions to trigger the transmit mode. The PTT transmit mode engages when the front jack pin 6 is shorted to ground.

## RTTY/Data
The RTTY/Data port also provides a transmit pin/function. The radio enters the transmit mode when the `PTT` Pin is shorted to ground. This port provides a good way to create a footswitch if you are working with audio fed to the radio via the USB port or RTTY/Data port.

## DTR or RTS
The **USB Standard COM port** provides PTT control as well - Select either `DTR` or `RTS` in menu configuration `060 - PC Keying`.

## MOX
This is done in the LCD screen. When you hit the **MOX** function to On, the radio enters the transmit mode.

# Where from?
How do I select the right Transmission mode for each port?

Fortunately, the 991A is smart enough - so it actually makes a good guess on where to select what to tie to the transmission bus.

By default, the radio will transmit from the source that originated the "Transmit" event.

Let an scenario, you have your 991A hooked to your PC where you feed the audio via the **USB** port.

However, if you hold the 