If you haven't install OpenRGB, click [here](https://openrgb.org/#downloads) to download.

1. Run OpenRGB, go to Settings tab, Click E1.31 Devices.
2. Click Add button at bottom, Enter:

<table>
<tr>
<td><b>Name</b></td>
<td>Wallpaper1</td>
<td><b>IP (Unicast)</b></td>
<td>127.0.0.254</td>
</tr>
<tr>
<td><b>Start Universe</b></td>
<td>1</td>
<td><b>Start Channel</b></td>
<td>1</td>
</tr>
<tr>
<td><b>Number of LEDs</b></td>
<td>2304</td>
<td><b>Type</b></td>
<td>Matrix</td>
</tr>
<tr>
<td><b>Matrix Width</b></td>
<td>64</td>
<td><b>Matrix Height</b></td>
<td>36</td>
</tr>
<tr>
<td><b>Matrix Order</b></td>
<td>Horizon Top Left</td>
<td><b>RGB Order</b></td>
<td>RGB</td>
</tr>
<tr>
<td><b>Universe Size</b></td>
<td>510</td>
<td><b>Keepalive Time</b></td>
<td>1000</td>
</tr>
</table>

![image](https://user-images.githubusercontent.com/11488961/201520080-4f8fc71e-c041-4509-87f4-c31f5819d11f.png)

3. Save Settings, Click Rescan Devices or Restart OpenRGB.
4. On OpenRGB, go to SDK Server, click Start Server.
5. OpenRGB Wallpaper should now automatically connects to OpenRGB.

Note: 
1. The Device name on Wallpaper Engine properties must Identical with the name on E1.31.
2. You are allow to change the Matrix Size, but make sure your LED count is matching the size, IE: 
```
Width  Height  LEDs
  16  x  9   = 144
  32  x  18  = 576
  64  x  36  = 2304
  256 x  144 = 36864
```
* The higher the LED count, the higher the CPU usage used.

# Special Thanks
- [OpenRGB by CalcProgrammer1](https://gitlab.com/CalcProgrammer1/OpenRGB)
- [OpenRGB.NET SDK by diogotr7](https://github.com/diogotr7/OpenRGB.NET)
- [WindowsDisplayAPI by Soroush Falahati](https://github.com/falahati/WindowsDisplayAPI)
- [Json.NET by newtonsoft](https://github.com/JamesNK/Newtonsoft.Json)