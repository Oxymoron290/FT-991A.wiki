Some operators uses an external tuner - and outputting a low power carrier is useful to safe and securely tune your antenna, without damaging the transceiver. But how can I output this low power carrier for tune?

There are two possible ways to make this work. One, involves the ATAS tune functionality, and the other one using the `TX REQ` pin on ALC jack.

# The ATAS way
Enter the radio configuration menu and change the clause `141 - TUNER SELECT` from `INTERNAL` to `ATAS`.

To invoke the Carrier **press and hold** the mic's PTT and also push either `UP` or `DWN` buttons in PTT - while holding the PTT. To end the tune sequence, release the PTT.

## WARNING
**By using the ATAS mode, the transceiver will output actual DC voltage to the antenna line - which is used to move the ATAS motor during the tune phase. <ins>If you have short-circuited antennas, you might risk damaging the ATAS control circuit in HF Unit thanks to the short.</ins>**

# Using TX REQ
Get a Stereo mini phone plug. You will be using the GND and the middle tip. Wire it to some kind of switch, pushbutton, whatever suits you better.

![Phone stereo plug](https://user-images.githubusercontent.com/3044503/139750471-eeed43eb-d444-45bb-bd69-ee9c4aeaaacc.png)

Connect it to the Transceiver's `REM/ALC` port

![FT-991A REM/ALC port](https://user-images.githubusercontent.com/3044503/139753173-c1d9ccb7-896e-4384-bedf-724d40206aa3.png)

## Configuring
If you will be using an external tuner, that means that you won't be using the radio's internal tuner (doh). So, the first step is to enter the radio configuration menu and change the clause `141 - TUNER SELECT` from `INTERNAL` to `LAMP`.

## Triggering it
After everything in place, all you will have to do is push the button/switch etc that you have set to trigger the tune carrier. The transceiver will output a 10W CW tone at the tuned frequency. It will also work in VHF and UHF too.

# Acknowledgments
Thanks for Norm WA4ZXV for [tickling my brain](https://groups.io/g/FT-991A/topic/tx_req_connection_on_ft991a/86640164) and KB0ZOD for [the ATAS trick](https://forums.qrz.com/index.php?threads/programming-a-yaesu-ft-991a-to-transmit-a-low-power-carrier-for-tuning.628283/page-3#post-5606365).