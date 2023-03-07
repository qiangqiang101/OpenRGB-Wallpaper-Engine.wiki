If you haven't install OpenRGB, click [here](https://openrgb.org/#downloads) to download.

1. Run OpenRGB, go to Settings tab, Click E1.31 Devices.
2. Click Add button at bottom, Enter:
```
Name: Wallpaper1 (Must identical with Device Name on Wallpaper Engine)
IP: Put a bogus IP (Example: 0.0.0.1)
Start Universe: 1
Start Channel: 1
Number of LEDs: 2304
Type: Matrix
Matrix Width: 64
Matrix Height: 36
Matrix Order: Horizontal Top Left
RGB Order: GRB
Universe Size: 510
Keepalive Time: 1000
```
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