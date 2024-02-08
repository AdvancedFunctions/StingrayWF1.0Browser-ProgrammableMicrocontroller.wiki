# Overview
This program will cause the on-board LED connected to D5 to blink every second. No additional components are required.
# Connecting The Stingray To The Internet
1. Set the 'Charging Switch' to OFF.
2. Open a phone, computer, or tablet and search for the Stingray access point that has the same IP address written on the device in your possession, and click it.
3. Once connected to the Stingray access point, enter the IP address of the device in your possession into your browser's address bar.
4. Enter the SSID and Password of the hotspot providing the internet.
> [!Note]
> Due to variations in networks, it is recommended that you connect the Stingray to a network with few devices e.g. a phone's hotspot.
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