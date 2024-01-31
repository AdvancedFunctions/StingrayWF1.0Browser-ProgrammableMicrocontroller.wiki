# Stingray WF 1.0 Browser-Programmable WiFi Microcontroller Manual
![Stingray WF 1.0 Browser-Programmable WiFi Microcontroller](https://advancedfunctions.co/stingray/stingrayWF1.0.png)
## Overview
This microcontroller is programmable using any browser. This microcontroller also comes with its own on-board battery and battery charger that provides both 5V and 3.3V, eliminating the need for external power sources.
## Charging
Simply plug a USB Micro B plug into the micro-controller and switch the 'Charge Switch' to 'ON'. The 'Charging LED' indicator will light red, while the 'Fully Charged LED' will remain off. Once fully charged, the 'Fully Charged LED' indicator will light green, and the 'Charging LED' will turn off. Set the 'Charge Switch' to 'OFF' to power the microcontroller with its onboard battery. (Note: the microcontroller may be used during charging.)
## Turning on the server
1. Plug an Ethernet cable into the computer for fast internet.
2. Go to http://192.168.0.1 and enter the credentials found at the back of the fiber optics router.
3. Click Application | Port Forwarding (WAN: 8080~8080 LAN: 8080~8080 | Go to terminal on Linux and enter hostname -I to get the first address as the IP address) | Click Enable Mapping
4. Open Netbeans IDE 8.2.
5. Find the project at /home/maurus/Documents/ServerPrograms
6. Click Run Project.