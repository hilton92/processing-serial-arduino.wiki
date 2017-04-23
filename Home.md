Welcome to the processing-serial-arduino wiki!

This is a simple project.  The Processing code defines a program that opens in a window.  In order the run the code inside Processing, you need to install the controlP5 library.

The window should look like this:

![](https://github.com/hilton92/processing-serial-arduino/blob/master/Processing_arduino_serial.JPG)

The Arduino code is beyond simple: read in an analog value from A0, and Serial.write() it.

In the dropdown menu, you will see a list of connected COM ports (or zero, if none are connected).  Select the COM port that corresponds to the Arduino.  Once you click on the correct port, you should see the serial numbers displayed on the plot.  The serial protocol can only send a byte at a time, so the numbers will be between 0 and 255 (and the plot displays 0 to 255) so if you are reading in analog from the Arduino (which is a 10-bit analog-to-digital, or 0 to 1023, you will need to divide by four).  

To start recording the resistance, click on RECORD.  The screen will turn green when it is recording. To stop recording, push STOP_RECORDING.  The screen will turn red. You can record again, and stop recording as many times as you would like.  To exit the program, you can push the 'q' button on the keyboard (or just close the program down).

If you select the wrong COM port, you will need to restart the program.







