# Overview
This program will cause the on-board LED connected to D5 to blink every second. No additional components are required.
# Connecting The Stingray To The Internet
1. Set the 'Charging Switch' to OFF.
2. Open a phone, computer, or tablet and search for the Stingray Access Point that has the same IP address written on the device in your possession, and click it.
3. If you're using an iPad, you may observe the words "Weak Security" appearing while the connection is being established, along with a spinner icon indicating the progress. Once the connection is complete, you should see a clear indication of connectivity, such as a blue check mark, or the absence of the spinner icon. On Samsung phones, if prompted during the connection process, be sure to select 'Always Connect to Network' to ensure a seamless connection experience. 
> [!Note]
> The average time taken for 5 Stingrays to connect to an iPad was 2.14 minutes, with the longest connection time being 4.25 minutes. 
4. In the address bar of an internet browser, enter the IP address written on the device in your possession.  
5. Enter the SSID and Password of the hotspot providing the internet.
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