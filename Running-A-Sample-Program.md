# Instructions for Blinking the On-Board LED

## Overview
This guide illustrates the process to enable the on-board LED on your Stingray device to blink at one-second intervals. No additional components are required for this task.

## Connecting Your Stingray to the Internet
1. Ensure that the 'Charging Switch' is set to the OFF position.
2. Using a smartphone, computer, or tablet, locate and connect to the Stingray access point with the same IP address as your device.
3. After successfully connecting to the Stingray access point, open your web browser and enter your device's IP address into the address bar.
4. Provide the SSID and password for a Wi-Fi network to establish internet connectivity.

> [!Tip] 
> For optimal performance, connect your Stingray to a Wi-Fi network with fewer connected devices, such as a smartphone's hotspot. This can help minimize potential network congestion.

# Blink Program
Copy and paste this code into the [Stingray Browser Compiler](http://24.206.15.96:8080/stingrayOTACompiler/).
```c++
// C++ code
//
void setup()
{
  pinMode(5, OUTPUT);
}

void loop()
{
  digitalWrite(5, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(5, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
}
```