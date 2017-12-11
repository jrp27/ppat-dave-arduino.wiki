## General First Steps ##
For any use case, start here.
1. Download the [Arduino IDE](https://www.arduino.cc/en/Main/Software).
2. Set up your Arduino IDE to work with an ESP8266 by doing the following:
   1. Go to File --> Preferences and add the link [http://arduino.esp8266.com/stable/package_esp8266com_index.json](http://arduino.esp8266.com/stable/package_esp8266com_index.json) to the Additional Boards Manager URLS.
    ![](http://www.whatimade.today/content/images/2015/11/ArduinoESP1.jpg)
   2. Go to Tools --> Board --> Boards manager
    ![](http://www.whatimade.today/content/images/2015/11/ArduinoESP2.jpg)
   3. You should now have the esp8266 as an option there since you've added it to the Additional Boards. Select it and press Install
    ![](http://www.whatimade.today/content/images/2015/11/ArduinoESP3.jpg)
   4. Now, you have the ESP8266 boards configured. Choose the board you have under the Tools menu. We use "NodeMCU 1.0 (ESP-12E Module)". "Generic ESP8266 Module" should work in general.
    ![](http://www.whatimade.today/content/images/2015/11/ArduinoESP5.jpg)
   5. Choose the ESP8266 port (this is likely your only COM port. If you have multiple, you can just try each one and see if it works when running the code).
    ![](http://www.whatimade.today/content/images/2015/11/ArduinoESP4.jpg)
3. Install the [SendIR library](https://github.com/jrp27/SendIR) by following the set up instructions in its README.
4. Install the [aREST library](https://github.com/marcoschwartz/aREST) by following the set up instructions in its README.

## New TV ## 
If you would like to get it to work with a new TV, continue with these steps.
1. Set up the [Receiving Circuit from the wiki](https://github.com/jrp27/ppat-dave-arduino/wiki/Circuit-Diagrams).
2. Load the `capture_remote_values` Arduino file to the ESP8266 by plugging in the ESP8266 to the computer using a micro usb to usb cable, and from the Arduino IDE with the file open clicking on the "Upload" button. (This is the circle with an arrow pointing to the right). If you get an error that the COM/Serial Port was not found, change to a different port from step 2v in the general set up.
3. Open the Serial Monitor by clicking on the magnifying glass icon in the top right corner of the screen.
4. Point the remote for the TV you would like to use at the IR Receiver and click on one of the buttons. You should see output appearing in the Serial Monitor. For example,
```
Encoding  : SAMSUNG
Code      : E0E040BF (32 bits)
Timing[67]: 
   +  4528, -  4454,    +   614, -  1616,    +   616, -  1616,    +   616, -  1614, 
   +   616, -   516,    +   532, -   596,    +   538, -   590,    +   536, -   592, 
   +   536, -   592,    +   536, -  1696,    +   536, -  1694,    +   538, -  1694, 
   +   538, -   592,    +   536, -   592,    +   536, -   592,    +   536, -   592, 
   +   536, -   592,    +   536, -   592,    +   536, -  1694,    +   538, -   592, 
   +   536, -   592,    +   536, -   592,    +   536, -   594,    +   536, -   592, 
   +   536, -   592,    +   536, -  1696,    +   536, -   592,    +   538, -  1694, 
   +   538, -  1696,    +   536, -  1694,    +   538, -  1694,    +   538, -  1694, 
   +   538, -  1694,    +   538
uint16_t rawData[67] = {4528, 4454,  614, 1616,  616, 1616,  616, 1614,  616, 516,  532, 596,  538, 590,  536, 592,  536, 592,  536, 1696,  536, 1694,  538, 1694,  538, 592,  536, 592,  536, 592,  536, 592,  536, 592,  536, 592,  536, 1694,  538, 592,  536, 592,  536, 592,  536, 594,  536, 592,  536, 592,  536, 1696,  536, 592,  538, 1694,  538, 1696,  536, 1694,  538, 1694,  538, 1694,  538, 1694,  538};  // SAMSUNG E0E040BF
uint32_t address = 0x7;
uint32_t command = 0x2;
uint64_t data = 0xE0E040BF;
```
If you see garbage being printed out instead, make sure the baud rate for the Serial Monitor is set to 115200.

5. Copy the output into a document for your use. Don't forget to label it with which button you pressed.
6. Repeat steps 4 and 5 for all the buttons you need functionality for.
7. Look at the top line of the output which should say the Encoding and the Code. Update your version of the [SendIR Library](https://github.com/jrp27/SendIR) to use the correct encoding and code for the button, adding methods as necessary. For example, since the above output is from a Power button, has the encoding Samsung, and the code E0E040BF (32 bits), we have the line: `irsend.sendSAMSUNG(0xE0E040BF, 32, 2);` in the `sendPower` method. See the [ESP8266 IRRemote Library](https://github.com/markszabo/IRremoteESP8266) for more information on updating the code.
8. Now open the `tv_server` code. If you added more methods to the library for new buttons, you will need to update the routes. Do this by adding a line like `rest.function("channelup", increaseChannel);` to the code somewhere underneath the `// Sets the API routes` and before `// Connect to WiFi network`.
9. You will also need to add the corresponding method. In the above example, the method is increaseChannel and looks like 
```
// Scrolls up in channel
int increaseChannel(String command) {

  // TALK TO TV
  sendIR.sendChannelUp();
  Serial.println("Increase channel");
  return 1;
}
```
You will likely want something similar for your new functionality.

10. You are done doing the customization for a new TV! Now you can continue with the General Steps below.

## General Steps Continued ## 
If you would like to get it to work with the same Samsung TV used in the original project or you are using a new TV and have followed the New TV steps, continue here.
1. Open the `tv_server` code in the Arduino IDE.
2. Find the code which contains the user editable parameters, as shown below

```
/////////////////// START OF USER EDITABLE PARAMETERS ////////////////////////

// WiFi params
const char* ssid = "MIT";
const char* password = "";

// Volume params
const int max_vol = 20;                           

/////////////////// END OF USER EDITABLE PARAMETERS ////////////////////////
```
and update the ssid and password to match the ssid and password for your network.

3. Build the [Sending Circuit from the Circuit Diagrams](https://github.com/jrp27/ppat-dave-arduino/wiki/Circuit-Diagrams). 
4. Load the `tv_server` Arduino file to the ESP8266 by plugging in the ESP8266 to the computer using a micro usb to usb cable, and from the Arduino IDE with the file open clicking on the "Upload" button. (This is the circle with an arrow pointing to the right). If you get an error that the COM/Serial Port was not found, change to a different port from step 2v in the first general set up.
5. There are two ways to obtain the IP Address:
  * **Serial Monitor** Open the Serial Monitor. The code should print out what IP address the ESP8266 is using. Make a note of this. 
  * **Email** If an email address is saved to the ESP8266, an email will be sent at start up with any changes to the IP address. The email address can be set by making the following REST call: `POST /email?params=(email here)`
6. The code should now work! Plug in the ESP8266 to a wall adapter via the Micro USB to USB cable and set it up in range of your TV. If you are using the [iPad half of the project](https://github.com/maggiewu19/team_dave_v2.0), set up the app with the IP address you noted from the previous step. Set the email address to be your email address. You will now get emails whenever the Arduino resets in case the IP changes.
7. Test it out by sending some commands from the iPad. If it isn't working, try sending a request to one of the routes from your web browser. For example go to http://YOURIP/power and see if you get a response. To test if the light is blinking, you can either look at the IR light through a digital camera, or you can temporarily replace it with a colored LED.
8. Optionally, 3D print the casing for the Arduino using the `circuit_box.stl` and `circuit_cap.stl` files in the `cad files/` folder.