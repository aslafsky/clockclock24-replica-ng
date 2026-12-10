# clockclock24-replica-ng
Please see my [working ClockClock24 repo](https://github.com/aslafsky/clockclock24-replica-ng) for my latest updates and the detailed git history. Modified by [aslafsky](https://github.com/aslafsky). This repo was established to reconnect my fork of the ClockClock 24 project back to [Vallasc's](https://github.com/Vallasc) interpretation. 

This my modification of [whosmatt's](https://github.com/whosmatt) personal implementation of [Vallasc's](https://github.com/Vallasc) "ClockClock 24" by [Humans Since 1982](https://www.humanssince1982.com/)

This fork is a minor overhaul with some new animations and modes (videos to be added soon):
- [x] Eight new animation modes added:
     - [x] Propeller
     - [x] Arrow
     - [x] Ripple
     - [x] Cascade
     - [x] Bubble
     - [x] Gear
     - [x] Scatter
     - [X] Diagonal
- [x] Cycle mode added to shuffle between animation styles
- [x] Redesigned [web interface](#web-interface): animation wheel with live previews, settings panel, weekly sleep schedule, phone layout and light/dark mode

[whosmatt's](https://github.com/whosmatt) prior additions to this fork are a general overhaul with some new features:
- [x] MQTT
- [x] Home Assistant integration and auto-discovery
- [x] Networking overhaul (Configurable hostname w/ mDNS, captive portal on AP mode, robust management)
- [x] Speed customization
- [x] OTA updates (Direct upload or from GitHub CI build)
- [x] CI/CD for OTA updates
- [x] Port to ESP32-C3 and ESP32-S3 (LOLIN ESP32-C3 MINI and LOLIN ESP32-S3 MINI can be used as pin-compatible replacements)
- [x] RGB status LED using onboard addressable LED

## LOLIN ESP32-C3 MINI NOT RECOMMENDED
The RF design of the LOLIN ESP32-C3 MINI is quite bad. Having the board plugged in at the intended spacing reflects back enough power to cause WiFi to be completely unusable, never getting a connection. Raising it with extra spacers or wires helps, but WiFi always ends up lossy and unstable.  
The code contains a softfix where WiFi TX power is set to the minimum (8.5dBm/7mW vs the original 20dBm/100mW) to reduce noise and ringing. It makes the connection usable (still very lossy compared to s3), but reduces range a lot.  
The softfix automatically applies to just the `lolin_c3_mini` target, the `lolin_s3_mini` will use normal full TX power and had a flawless connection with super fast OTA in my testing.  
**The LOLIN ESP32-S3 MINI does not have this issue at all, so it is recommended to use that one instead.**

## 

<div align="center">
<img width="900"  src="/images/photo1.jpg">
</div>

| DISCLAIMER: All files in this repository are intended for personal use only. All design rights go to [Humans Since 1982](https://www.humanssince1982.com/).|
| - |

Clockclock is a kinetic sculpture design by Humans Since 1982, consisting of 24 clocks which by animating show the time in digital format. My attempt to create a replica started by designing the PCB and the case that houses them, and then writing the software to drive the clocks.

---

### Table of Contents: 
1. [Hardware](#hardware)
    1. [Motor](#motor)
    2. [Microcontroller](#microcontroller)
    3. [PCB](#pcb)
2. [Software](#software)
    1. [Master](#master)
    2. [Slave](#slave)
    3. [Web Interface](#web-interface)
    4. [Hands calibration](#hands-calibration)
3. [Case and clock's hands](#case-and-clocks-hands)
4. [Final result](#final-result)

---

## Hardware
The entire clock is composed of 24 sub-clocks, arranged on a 8x3 matrix, that are fully independent. A module that contains 3 clocks and can show vertically an half digit has been designed. A total of 8 boards are used to make up the entire clock, nothing prohibits adding more, thus increasing the number of digits.

### Motor
After careful research, *VID28-05* (or *BKA30D-R5*) stepper motor was chosen. It is made by two separate motors that drive the two shafts individually, that is perfect for attaching the hands. Moreover, this type is sold by some vendors (search on Aliexpress) with no endstops and can turn freely.

<img align="right" width="400"  src="/images/vid-28.gif">

These motors are low power and can be runned directly by the microcontroller, but in order not to stress the GPIO a dedicated controller was used. Specifically the *AX1201728SG* (equivalent of *X12.017* and *VID6606* chips) offers advantages over running the motor directly such as uses of microstepping. It requires only two GPIO pins per motor, protects the microprocessor from the inductive effects of the motor coils and requires lower current to be runned by the microcontroller.

### Microcontroller
Two types of microcontrollers are used: **Raspberry-pi-pico** (RP2040) and **ESP32**. The main reason for this choice is that ESP32 has wifi capabilities, the design was made before the release of Raspberry-pi-pico-w, now the PCB could be simplified even more. ESP32 acts as a master and sends commands to the pico boards that run directly the motors. Raspberry-pi-pico was chosen because it has a lot of pins, it is reliable and it is available on the market at a relatively low price.

### PCB
The schematic and all the gerber files are placed in the *./pcb* directory. 
<div align="center">
<img align="center" width="800"  src="/images/pcb.jpg">
</div>

#### Schematic
<div align="center">
<img width="800"  src="/images/schematic.jpg">
</div>
Each board has 2 stepper controllers that in total can run 8 motors. As a design choice, the board has only 3 clocks (6 motors), so 2 outputs are unused. The schematic also contains 6 hall sensors which were to be used to automatically adjust the position of the hands, but in the end they were not added to the final prototype because the magnets were not powerful enough to trigger the sensors. Each board has a ESP32 footprint but it should only be installed on one (any) board (master). This makes it possible to produce only one type of printed circuit board to which components will be soldered according to purpose. Master talks to slaves using I2C protocol, each board is connected to the next in daisy chain. All the boards are powered with 5V and should approximately consume at peak times 1.7A.

#### Bill Of Materials (full clock)
<div align="center">

| Quantity | Name | 
|-|-|
| 8 | PCB board |
| 24 | VID28-05 (or BKA30D-R5) 360 degree mod |
| 16 | AX1201728SG (or VID6606) |
| 8 | Raspberry pi pico |
| 1 | ESP32 MINI (LOLIN ESP32-C3 MINI or LOLIN ESP32-S3 MINI)|
| 8 | DIP switch 4 switches |
| 16 | JST XH 2.54 MALE 4 pins |
| 14 | JST XH 2.54 FEMALE 4 pins (for connection cables) |
| 8 | (Optional) power connector |

</div>

---

## Software
On the software side, two different projects were made for master and slave, [PlatformIO](https://platformio.org/)  was used for both of them. The project setup is easy with PlatformIO because it automatically downloads the necessary files. 

### Slave
The slave code is runs on a Raspberry Pi Pico, it receives the target hands position via I2C and drives the motors via step/dir. The I2C address is taken from the position of the 4 switches on the board.

To have a fluid animation, motion must be done using an acceleration curve, so it is used [AccelStepper](http://www.airspayce.com/mikem/arduino/AccelStepper/) library. 
The code is multicore, one core gets bytes from the I2C bus and saves them in the internal buffer, the other core runs the stepper motors, doing so the animation is not stopped by the I2C interrupts.


### Master
The master code runs on an ESP32, it serves the web application and sends the target hand positions with speed acceleration and movement strategy to the slave boards.

When powered on, it tries to connect to the configured WiFi network, with fallback to AP mode.  
Whenever you visit the web app, time and time zone are synchronized from your browser. Otherwise, NTP is used to continuously keep time.  
The web app is available at http://clockclock24.local (uses your configured hostname) or http://192.168.1.10 (AP mode only). Your router may also assign a DNS entry for the clock using the hostname, such as http://clockclock24/ (or the respective FQDN).  
In AP mode, a captive portal is active, and most devices should automatically send you to the web app.

### Flashing (First installation or recovery)

You can get the latest compiled binary for your board from the releases page and flash it directly via esptool or an ESP32 web flasher. You can also clone the project and compile/flash via PlatformIO.  
Check a basic guide on flashing ESP32 devices to learn more about the boot button and USB drivers. 

#### Status LED
The onboard addressable RGB LED is used as a status indicator:
| Color | Status |
|-|-|
| Green | Connected to WiFi |
| Red | Critical Failure - Check serial logs |
| Blue (blinking) | Connecting to WiFi |
| Cyan | AP mode active |
| Yellow (blinking) | OTA update in progress |
| Yellow (solid) | OTA update successful, rebooting |


### Web interface
The clock serves its own web app (see [Master](#master) for the address). It shows a live copy of the clock and lets you choose the animation, preview it, set the sleep schedule and manage settings. It works on desktop and phone, in light or dark mode, and needs no internet connection.

<div align="center">
<img width="800" src="/images/web/web-desktop-light.jpg" alt="Web app on desktop in light mode: the clock preview above the animation wheel">
</div>

#### Clock preview
The 24 dials mirror the real clock and animate the same way it does: each mode is reproduced from the firmware's speeds, accelerations, spin directions and timing. The pause button freezes the preview on this page only; the real clock keeps running.

Tap a dial to fine-adjust its hands with **H−**, **H+**, **M−** and **M+**. On phones these are finger-sized buttons centred on the dial. Press <kbd>Esc</kbd> or tap elsewhere to close them.

#### Choosing an animation
Animations sit on a wheel: drag or flick it, scroll with a trackpad or mouse wheel, use the **‹ ›** buttons, or use the arrow keys. When the wheel stops on a mode, the preview plays the last minute's change in that mode, so you can see it before using it. **Use [mode]** sends it to the clock; the heading shows which mode the clock is running. The **Clock on** switch turns the clock off (hands rest pointing down) or back on.

| Mode | What it does |
|-|-|
| **Lazy** | Moves only the hands that need to change, by the shortest route. |
| **Fun** | Every hand turns clockwise into the new time. |
| **Waves** | All hands straighten, then roll into the time in a staggered domino wave. |
| **Propeller** | Hour hands spin clockwise and minute hands counter-clockwise, with extra turns, like propellers. |
| **Arrow** | Hands gather into a joint pose, then spin into the time in a diagonal sweep across the clock. |
| **Ripple** | Hands form a wave, then the time ripples out from the centre, mirrored left and right. |
| **Bubble** | Hands form bubbles, then spin into the time in a checkerboard of opposite directions. |
| **Gear** | Hands gather into a centred pose, then spin clockwise into the time ring by ring from the middle outwards. |
| **Scatter** | All hands spin counter-clockwise, column by column from left to right; minute hands spin twice as far. |
| **Diagonal** | Hands line up diagonally, then turn clockwise into the time one column after another. |
| **Cascade** | Hands drop to point down, then the time is revealed column by column from left to right. |
| **Cycle** | Uses a different animation (all except Lazy) each minute. |

<div align="center">
<img width="800" src="/images/web/web-desktop-dark.jpg" alt="Web app on desktop in dark mode">
</div>

#### Settings
**Settings** opens a side panel with two tabs.

**Clock**
- **Speed:** a multiplier for the speed and acceleration of every animation. Only whole numbers of 1 or more; values above 50–100 can make the motors miss steps and lose position.
- **Sleep schedule:** a week grid of hours. Drag across hours to shade them; during shaded hours the clock rests with its hands pointing down. Copy one day to weekdays, the weekend or every day. Changes save automatically, and the page footer shows when the next rest starts.
- **Restart:** an optional daily restart at a chosen hour, or restart now.
- **Appearance:** Automatic (follows your device), Light or Dark. Saved in your browser; the clock itself isn't affected.

**Connection**
- **Wi-Fi:** use the clock's own hotspot or join your home network, with a configurable hostname.
- **MQTT and Home Assistant:** control the mode and on/off state over MQTT. Home Assistant auto-discovery is supported: the clock appears as a device with a select for the mode and a switch for on/off. The sleep schedule overrides the on/off state.
- **Firmware update:** upload your own `firmware.bin` (make sure it is for the correct board), or press **Update from GitHub** to install the latest automated build from this repository's [Latest Build release](https://github.com/aslafsky/clockclock24-replica-ng/releases/tag/latest) when the clock is online.

<div align="center">
<img width="800" src="/images/web/web-settings.jpg" alt="Settings panel open on the Clock tab, showing speed and the weekly sleep schedule grid">
</div>

#### On your phone
The layout adapts to small screens: the wheel turns with touch and flicks, the dial adjust buttons are sized for fingers, and the sleep schedule wraps each day onto two rows of numbered hours.

<div align="center">
<img width="260" src="/images/web/web-mobile.jpg" alt="Web app on a phone">
&nbsp;
<img width="260" src="/images/web/web-mobile-adjust.jpg" alt="Adjusting a dial's hands on a phone">
&nbsp;
<img width="260" src="/images/web/web-mobile-settings.jpg" alt="Settings and sleep schedule on a phone">
</div>

#### Credits
Web interface redesign by [aslafsky](https://github.com/aslafsky). Credits for the clock's web design animation go to [Manuel Wieser](https://manu.ninja/).

### Hands calibration
Before powering on the clock, you need to manually set all the clock's hands at 6 o'clock. This process needs to be done every time it is disconnected from power.

---

## Case and clock's hands
The case is one piece, it was made by taking a sheet of black MDF and hollowing out the material with a CNC machine. This gives a lot of stiffness to the structure. The clock's hands are laser cutted from a white plexiglass panel.

Since I don't want to receive a letter from Humans Since 1982’s lawyers, all design files and the actual clock assembly are omitted, more [here](https://hackaday.com/2020/07/31/patent-law-and-the-legality-of-making-something-similar/).
> “Humans Since 1982 have the copyright to works displaying digital time using a grid arrangement of analog clocks…”


---

## Final result

https://github.com/user-attachments/assets/835c4c44-37d9-4a8c-a408-af7cc6b6dde9

https://github.com/user-attachments/assets/8d97395e-3f8a-4908-9ca9-3928f3e401f4

https://github.com/user-attachments/assets/415a5962-876f-4a4a-8052-c9f70c5bdd86

https://github.com/user-attachments/assets/9a533dc3-90f7-4714-8447-f53f5829d13a

https://github.com/user-attachments/assets/2a0b5116-f189-4ec1-8f51-67dc6aa55ac6

https://github.com/user-attachments/assets/7974be6f-8652-4e31-8951-664f4913cd32

https://github.com/user-attachments/assets/7365eb22-cd8b-4a90-aeb5-516aea6f77fc

https://github.com/user-attachments/assets/922780c6-5505-44c5-a986-f7b5de932492

https://github.com/user-attachments/assets/6f617b33-34e5-42cb-8144-677705e4139c

https://github.com/user-attachments/assets/c1bce12e-06a4-454c-a5af-70ea19aa544e

</div>
