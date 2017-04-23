Welcome to the processing-serial-arduino wiki!

This is a simple project.  The Processing code defines a program that opens in a window.  In order the run the code inside Processing, you need to install the controlP5 library.

The window should look like this:

![](https://github.com/hilton92/processing-serial-arduino/blob/master/Arduino_Serial_to_File.JPG)

The Arduino code is beyond simple: read in an analog value from A0, and Serial.write() it.

In the dropdown menu, you will see a list of connected COM ports (or zero, if none are connected).  Select the COM port that corresponds to the Arduino.  







