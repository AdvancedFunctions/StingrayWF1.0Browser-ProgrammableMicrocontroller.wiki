# Important Code Features
## Preventing Bricking On Upload
### What causes bricking?
The charge switch is turned to the on position the instant the new sketch is writing over the current sketch.  This happens, because the _charge switch on_ position means _power off_.  
> [!Note]
> * _bricking_ means, the Stingray no longer is able to be programmed over-the-air (OTA).
> * _new sketch_ means, the .bin files that were compiled in the cloud to become the new firmware on the microcontroller.
> * _current sketch_ means, the firmware (one can think of this as the Stingray's operating system) that is currently powering the microcontroller.
> * _the instant the new sketch is writing over the current sketch_ means the, **approximate two seconds** window after the on board LED flashes **once quickly**.
### How was this problem solved?
1. The following code in the OTA Default Program, 
```c++
ESPhttpUpdate.update(client, "http://24.206.15.96:8080/" + deviceName + "/" + deviceName + ".ino.bin");
```
was changed to
```c++
ESPhttpUpdate.update(client, "http://24.206.15.96:8080/" + deviceName + "/" + deviceName + ".ino.bin",true);
```
