---
title: "Kibodo"
author: "Saurabh Tiwari"
description: "A custom mechanical keyboard made from scratch for keeb ysws"
created_at: "2026-07-17"
---

# August 2nd: Planning my Keyboard

SOOO I've been procastinating on this for so long!!! i created this repo on 17th july but ive been avoiding it so today its 2nd aug ima plan my keeb!! I've named it **KIBODO** :3 sounds cool right!!

----
## Scope of the build

I wanted a keyboard with a display, audio knob, backlight, wifi + wired, 75%, linear swithces with gasket mount with front risers etc so keeping this in mind i went to choose some parts for it!

### Microcontroller
I wanted to use the Pico but i think an ESP32-S3 devkit would be better for this project as the Pico has **no wireless radio at all** no wifi or bluetooth support which is a dealbreaker :( and esp has more than enough pins for 84 keys ig

![ESP32-S3 DevKit](Images/esp.png)
![Raspberry Pi Pico](Images/pico.png)

### Switches
Went with **hot-swap** instead of soldering switches directly Kailh hot-swap sockets (CPG151101S11) on the PCB so I can swap switches later without a soldering iron or anything :3

![Oil King](Images/oilking.png)

Went back and forth on budget vs premium alot umm i landed on **Gateron Oil King** (linear, premium, factory-lubed) given the gasket mount already gives a deeper softer sound, figured pairing it with a switch known for a rich bottom-out sound was worth the extra cost over a budget option like Cherry MX2A

### Keycaps
Went with the **Starry Night Keycap Set** (PBT, Cherry profile, dye sublimation, 135 keys). PBT means durable and shine-resistant over time, dye-sub means the prints won't wear off. Since it's Cherry profile (not the DSA flat profile I considered earlier), each row is sculpted differently need to make sure my keymap/matrix follows standard ANSI row assignments so the sculpt lines up right (function row keys shaped for row 1, number row for row 2 etc). 135 keys covers my 75% board (~84 keys) with plenty of spares.

![Keycaps](Images/keycaps.png)

### Stabilizers
Went with **Glorious GOAT Stabilizers** (screw-in, PCB-mount). Screw-in over clip-in since they're more secure and rattle less, which matters more on a gasket-mount board where I want a clean sound. These pair with the `MX_stab` footprint in marbastlib for PCB-mount. need 5 total: spacebar, both shifts, backspace enter.

![Stabelizers](Images/stabelizers.png)

### Battery + Charging Module
Went with a **CN3065-based charging module**. Looked at the BQ24074 too but it supports solar input and power-path switching, and since Kibodo only charges over USB-C those features are wasted — CN3065 does the same basic job (charging a 1S LiPo) for a fraction of the price (₹108 vs ₹1100)

For the battery, picked a **3.7V 2000mAh LiPo** with a JST-PH 2.0mm connector enough capacity for solid battery life without going overkill on size/weight

Need to double-check my ESP32-S3-DevKitC-1 has a JST battery header or Ill need to wire the charger output directly to the ESP32's power pins.

![Battery and Charger](Images/battery.png)

### Display + Volume Knob
Originally was gonna go monochrome OLED cuz its simpler (just 2 pins I2C) but nah i actually want COLOR since i just wanna show battery status etc and a lil color screen looks way cooler than a boring monochrome one lol. went with a **0.96" ST7735 TFT** dont need a huge screen just for battery info so keeping it small and cheap. runs on SPI tho not I2C so thats like 5 pins instead of 2 but esp32 has plenty so its fine

for the knob just going with the standard **EC11 rotary encoder w/ push switch** nothing fancy needed here its like THE standard choice for this stuff, 3 pins (A B button)

![Display](Images/display.png)
![Encoder](Images/encoder.png)

----

still need to figure out: PCB gerber quote (checking that later), gasket material, and screws (deciding those after i actually finish the case design since screw length depends on wall thickness lol). also gotta double check the diode count once my matrix is finalized

**Total time spent: 2.5 hour**

# August 5th: Starting the Schematic in KiCad

Finallyy opened KiCad and started the actual schematic today!!! :D

## Power section

Sooo i started with the simplest part first the battery connector i placed a conn_01x02 for battery and renamed the pins in symbol directly but for some reason the field was read only which was a bit weird but then i thought lets just draw a short wire on each pin and label them as pin 1 `BATT+` and pin 2 `BATT-`

![Battery Connector](images/battery_connector.png)


Noww we wanted to add the CN3065 charger module as a Conn_01x04 and i labelled the BATT-, VOUT (5V), GND same as before and as the labels matched from the battery ig it'll be connected without even drawing a wire yayaya 

![Charger Connector](images/charger_connector.png)

## ESP32-S3 connector


Then it was time to add the esp32 s3 devkit as a generic pin as the mentioned marbastlib library has no symbol for this exact devkit i tried with Conn_02x20_Odd_Even (40 pins) but then saw the esp32 pinout and turns out it has 44 pins not 40 then i used the Conn_02x22_Odd_Even


![Pinout Reference](images/esp32_pinout.png)

Now it was time to map out the whole thing pin by pin against the official pinout diagram:
- 6 rows on GPIO4, 5, 6, 7, 15, 16
- 14 columns on GPIO17, 18, 8, 9, 10, 11, 12, 13, 14, 1, 2, 42, 41, 40
- Encoder on GPIO39 (A), 38 (B), 37 (SW)
- Display SPI on GPIO36 (CS), 35 (DC), 48 (RST), 47 (SCK), 21 (MOSI)
- Avoided the strapping pins (0, 3, 45, 46), UART pins (43, 44), and USB D+/D- pins (19, 20) since those can cause boot issues or conflict with programming if used for the matrix

so i labeled every pin with its raw GPIO name instead of renaming to ROW0/COL0/etc its simpler since net labels just need to match wherever I use them later, don't need to be "pretty." :3

![ESP32-S3 Connector Labeled](images/esp32_connector.png)

Now i think as i have started this i can now hopefully complete this i really want my OWN KEYBOARD!!

**Total time spent: 1.5 hours**