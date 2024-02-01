# Blink Program
This program will blink the on-board LED (D5) each second.  
# Program
Copy and paste this code into the [Stingray Browser Compiler](http://24.206.15.96:8080/arduinoOTACompiler/).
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