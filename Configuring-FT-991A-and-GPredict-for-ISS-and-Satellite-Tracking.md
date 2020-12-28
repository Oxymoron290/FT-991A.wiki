# Configuring the FT-991A and GPredict for ISS and Satellite Tracking

When doing Satellite communications, especially when working with UHF band, the Doppler effect plays a big effect - to the extent to hinder your communication, depending of the shift.

GPredict uses satellite data and can interact with your 991A to keep your frequency at the center and sweet spot, improving your TX/RX capabilities.

To say that it is tricky is the understatement of the year, but I hope this step-by-step guide helps guide you in the journey. Without further ado:

## Initial Install

1. First, ensure that you have your COM ports properly set. We will be using the **Enhanced COM Port**. Write down its number.
2. Download **GPredict**'s latest version from [](https://github.com/csete/gpredict/releases) - the Windows content is the `.ZIP` file
3. Unzip the contents from the previous step in `C:\HAM\`
4. Go to the `C:\HAM\` folder and rename the GPredict folder to `GPREDICT`, only that.
5. Now, download **Hamlib** latest version from [](https://github.com/Hamlib/Hamlib/releases). Choose the EXE file that matches your operating system (probably, the 64-bit).
6. Install Hamlib at `c:\ham\gpredict\hamlib`

## Configuring GPredict
7. Go back to `c:\ham\gpredict` and run `gpredict.exe`
8. First thing - Update the **TLE** file - this file contains updated satellite track positioning, otherwise your computer will predict the satellite position with stale data - and wrong positioning. Go to menu `Edit - Update TLE Data from Network`
9. Follow suit and update the Satellite Transponder data - Go to menu `Edit - Update Transponder Data`
10. Go to the `Edit` menu and select `Preferences`
11. In `Number Formats` tab, check the boxes **Show local time instead of UTC** and **Use N/S/E/W for geographical coordinates**. If you live in a country which uses imperial units, check **Use Imperial units instead of Metric** too.
12. Move to the `Ground Stations` tab. Double-click at the **sample** entry
13. Give it a name. Mine I labeled it **Home**, with description **My Home**. At Location, I have written **Votorantim, Sao Paulo**. Move to the `Locator` field, and **type your grid locator** - it should populate the latitude/longitude fields. Set your estimated altitude above sea level in `Altitude`, and if you happen to know the nearby weather station, put its ICAO identifier over there. Or select one from the list. Otherwise, it is not critical (Actually, I failed to perceive the use of that field so far).
14. This is how it should look:
15. Now move to the `TLE Update` tab. Check the box **Perform automatic update in the background**
16. Move to the `Modules` category in the left bar. In the `Layout` tab, select the **Map, table, polar and single sat (wide)** setting.
17. Go to the `Polar View` tab. Check the **Show the sky tracks automatically** tab.
18. Move to the `Interfaces` category in the left bar. In the `Radios` tab, click in the **Add New** button.
19. Give it a `Name` - Mine is labeled **991A**. `Host` set **localhost**. Leave `Port` as is. `Radio type` use **Duplex TRX**. `PTT status` define as **Read PTT**. `VFO Up/Down` set as **B⬆️/A⬇️**. Leave the rest as is. Click **OK**.
20. Click **OK** to save all settings and go back to GPredict main screen
21. At the top-right screen, above the 'target' Satellite screen, click on the **small drop-down arrow** and select **Configure**
22. In `Ground Station`, select `Home` that you have set in Step 13. If you want, clean-up your satellite list - I have removed everything else and just left ISS.
23. **Right-click** your favourite satellite and check **Ground Track**
24. **Exit** GPredict

## Configuring Rigctl/Hamlib
25. Open the **Notepad**
26. Paste the following content in the Notepad:
~~~
start C:\Ham\GPredict\gpredict.exe
start C:\Ham\GPredict\hamlib\bin\rigctld.exe -v -r \\.\com4 -m 135 -s 38400 -t 4532 -C "serial_speed=38400,stop_bits=2,rts_state=ON,dtr_state=OFF,serial_handshake=None"`
~~~

27. **Change the COM port** (red arrow) to the COM port number that matches Step 1. Set the **CAT Speed** (Blue Arrows) to the number that matches your radio menu `031 - CAT RATE`.
28. Save this notepad file as `c:\ham\gpredict\hamlib\gpredict.cmd`

## Action Time
29. Go to the `c:\ham\gpredict\hamlib\` folder and **double-click** the `gpredict.cmd` file
30. If it have started successfully, you should have GPredict running and a black screen app (rigctl) running like this:
31. Now it is the big time - at the top-right screen, above the 'target' Satellite screen, click on the **small drop-down arrow** and select **Radio Control**
32. **FIRST** hit the **Engage** button - and then click the **Track** button - it's SHOWTIME!
33. If everything worked fine, you will see your 991A enter the Split mode and the VFO A and VFO B frequencies changing
34. Small hints - For SSTV use the **Mode V Imaging**. For the Voice Transponder/Repeater, use the **Mode V/U FM - Voice Repeater**. And finally, **Mode V/V APRS** for APRS.

Enjoy!

73 de PY2RAF.