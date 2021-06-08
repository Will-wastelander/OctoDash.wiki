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
1. TFT LCD Display Capacitive Touch Screen<br> 
https://www.aliexpress.com/item/4000330472438.html

2. OSOYOO DSI 7" Screen<br> 
https://www.amazon.com/gp/product/B07Z685PM6/ 

# HDMI Screens
3. UPERFECT Touchscreen 7-Inch 1024X600 With Dual Speakers Capacitive IPS<br>
https://www.aliexpress.com/item/4000747984746.html

# Test results. 
Match the screen #s

|Tested | Dimm | Brightness|
--- | --- | ---
|1|X|X|
|2|X|X|
|3|X|X|