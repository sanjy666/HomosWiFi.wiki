Esp8266 aka esp07
# pin hardware
## onewire 12
## SDA_PIN 4
## SCL_PIN 5
## solid state relay LAMP 16
## case fan pin 13 mosfet key mode
## Heater fan pin 14 mosfet key mode
## led 2 
### led indicate how high load hardware (freezing) 10 ms timer

# internal virtual hardware pin 
## pin 1-8 i2c gpio 0-7
## pin 9 lamp relay
## pin 10 Heater fan mosfet
## pin 11 case fan mosfet

# Blynk pin
## 81-90 workers setting
## 100-109 temperature sensor data. 100 at mask. One sensor send 100 two send 101
## 110-120 setting widget
## 127 ota update frimware

# workers mode
## 1. time range
## 2. heater
## 3. cooler
## 4. periodic