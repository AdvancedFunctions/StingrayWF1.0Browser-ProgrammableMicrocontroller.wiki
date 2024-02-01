# Stingray WF 1.0 Browser-Programmable WiFi Microcontroller Manual
![Stingray WF 1.0 Browser-Programmable WiFi Microcontroller](https://advancedfunctions.co/stingray/stingrayWF1.0.png)
## Overview
The microcontroller is programmable using any browser. The microcontroller also comes with its own on-board battery and battery charger that provides both 5V and 3.3V, eliminating the need for external power sources.
## Charging
Simply plug a USB Micro B plug into the micro-controller and switch the 'Charge Switch' to 'ON'. The 'Charging LED' indicator will light red, while the 'Fully Charged LED' will remain off. Once fully charged, the 'Fully Charged LED' indicator will light green, and the 'Charging LED' will turn off. Set the 'Charge Switch' to 'OFF' to power the microcontroller with its onboard battery. 
> [!Tip]
> The microcontroller may be used during charging.
## Turning on the server
1. Plug an Ethernet cable into the computer for fast internet.
2. Go to http://192.168.0.1/ and enter the credentials found at the back of the fiber optics router.
3. Click Application | Port Forwarding (WAN: 8080-8080 LAN: 8080-8080 | Go to terminal on Linux and enter hostname -I to get the first address as the IP address) | Click Enable Mapping
4. Open Netbeans IDE 8.2.
5. Find the project at /home/maurus/Documents/ServerPrograms
7. Click Run Project.
## Uploading the OTA program to a new Stingray WF1.0 with an Arduino UNO
1. Connect an Arduino UNO to a computer and upload a sketch with an empty setup and loop method.
2. Connect the GND of the Arduino to the GND of the Stingray. Connect Tx of the Arduino to Tx of the Stingray and connect Rx of the Arduino to the Rx of the Stingray.
3. Connect a 330-ohm resistor to GND and connect the other terminal to a free wire. Connect another free wire to GND.
4. Set the board of Arduino Sketch to NodeMCU 1.0 (ESP-12E Module).
5. Put the microcontroller into programming mode by holding the free GND wire on the pin of the WiFi module, that is closest to the pin that says Rx on the Stingray. Insert the free wire coming from the 330-ohm resistor into D4. Wait 2 seconds. Remove the free GND wire from the WiFi module followed by removing the wire from D4.
6. Set the ipAd1 to ipAd4 int variables in the [[Default Stingray WF1.0 OTA File|Default-Stingray-WF1.0-OTA-File]] to serve as the 'Device ID' and the homepage of the Stingray WF1.0 microcontroller. E.g., The code:
```c++
int ipAd1=192;
int ipAd2=168;
int ipAd3=4;
int ipAd4=12;
```
will configure the 'Device ID' as `192.168.4.12` and set the homepage of the Stingray WF1.0 microcontroller to `http://192.168.4.12/`.

7. Compile and upload the Default Stingray WF1.0 OTA File to the Stingray WF1.0 microcontroller.
## Setting Up the Stingray Module to Upload Code to the Microcontroller
1. Using a phone, tablet, or computer, scan the WiFi network for wireless access points. A Stingray should be visible. Click it and connect to it.
2. In a browser, enter the provided IP address of the Stingray.
3. Enter the SSID of the hotspot to give the Stingray access to the internet.
## Programming the microcontroller
1. Go to the [Stingray Browser Compiler](http://24.206.15.96:8080/arduinoOTACompiler/)
2. Enter the provided IP address of the Stingray in 'Device ID'.
3. Paste or write code that would have been written for Arduino Sketch.
4. Click the checkbox to set the mode of upload. 
> [!IMPORTANT]
> On automatic upload, the code 'freezes' every 5 seconds to poll for updates.
5. Click 'Compile and Upload'.
6. A status will count down 10 seconds indicating that an attempt is being made to compile the code. 
> [!WARNING]
> If the code is incorrect, it will not compile.
7. A rapidly flashing blue light on the Stingray indicates that the Stingray will attempt to begin requesting this compiled file. Note: once a file is found, the blue light will stop flashing, and it will take about 20 seconds for the new program to be burnt onto the microcontroller.
> [!IMPORTANT]
> If the compiled file is not uploading, you may need to refresh the 'Stingray Browser Compiler' page and try again.
## Schematics
![Stingray WF 1.0 Browser-Programmable WiFi Microcontroller](https://advancedfunctions.co/stingray/stingrayWF1.0Schematics.png)