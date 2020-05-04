# Fix USB Driver in Yaesu Equipments

Every other time we hear from operators that jumped the gun and plugged their Yaesu transceiver to the computer **prior** to install the Serial USB CAT driver. The result: You won't find the USB Serial CAT port on the PC.

This step by step guide was done in Windows 7 - but it should be the same for Windows 10 too.

This procedure is the same to FT-DX1200, FT-DX3000, FT-891, FT-991, FT-991A, FT-DX101D and FT-DX101MP - all share the same Serial-To-USB controller - and driver.

1. Open the Windows **Device Manager**. In **Other Devices** category, you will see both the "Enhanced" and "Standard Com Port" flagged with an yellow warning symbol

![](https://rf3.org:8443/q/imagens/yaesu-fix-usb-driver/1.png)

2. Download the **SCU-17** driver from the [Yaesu website](https://www.yaesu.com/?cmd=DisplayProducts&DivisionID=65&ProdCatID=102)

![](https://rf3.org:8443/q/imagens/yaesu-fix-usb-driver/2.png)

3. Open the downloaded zip file. Click on **Extract All Files**

![](https://rf3.org:8443/q/imagens/yaesu-fix-usb-driver/3.png)

4. Extract the files from the zip file to `C:\yaesu`

![](https://rf3.org:8443/q/imagens/yaesu-fix-usb-driver/4.png)

5. Go back to **Device Manager**. Right click the **Enhanced Com Port**. Click **Update Driver Software**.

![](https://rf3.org:8443/q/imagens/yaesu-fix-usb-driver/5.png)

6. Select **Browse my computer for driver software**

![](https://rf3.org:8443/q/imagens/yaesu-fix-usb-driver/6.png)

7. Type `c:\yaesu` and click **Next**

![](https://rf3.org:8443/q/imagens/yaesu-fix-usb-driver/7.png)

8. This is how the successfuly configured port should look like:

![](https://rf3.org:8443/q/imagens/yaesu-fix-usb-driver/8.png)

9. Repeat steps 5-8 for the **Standard COM Port**

![](https://rf3.org:8443/q/imagens/yaesu-fix-usb-driver/9.png)

10. And then finally, when everything is all set and good, you will be able to see both ports in the **Ports** category:

![](https://rf3.org:8443/q/imagens/yaesu-fix-usb-driver/10.png)