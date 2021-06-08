# Commands tested

## Testing dimming
DISPLAY=:0 xset dpms force standby<br>
DISPLAY=:0 xset dpms force on

## Testing brightness control
### Check current brightness level
cat /sys/devices/platform/rpi_backlight/backlight/rpi_backlight/brightness
### Set 50% brightness level
echo 128 | sudo tee /sys/devices/platform/rpi_backlight/backlight/rpi_backlight/brightness 
### Set 100% brightness level
echo 255 | sudo tee /sys/devices/platform/rpi_backlight/backlight/rpi_backlight/brightness

# DSI Screens
1. Official Raspberry Pi 7" Touch Screen Display<br>
https://www.amazon.com/Raspberry-Pi-7-Touchscreen-Display/dp/B0153R2A9I

2. TFT LCD Display Capacitive Touch Screen<br> 
https://www.aliexpress.com/item/4000330472438.html

3. OSOYOO DSI 7" Screen<br> 
https://www.amazon.com/gp/product/B07Z685PM6/ 

# HDMI Screens
4. UPERFECT Touchscreen 7-Inch 1024X600 With Dual Speakers Capacitive IPS<br>
https://www.aliexpress.com/item/4000747984746.html

# Test results. 
Match the screen #s

|Tested | Dimm | Brightness| OctoDash
:---: | :---: | :---: | :---:
|1|X|X|X|
|2|X|X|X|
|3|X|X|X|
|4|X|NA|X|