The following circuit diagrams are from the [IRRemote-ESP8266 Wiki](https://github.com/markszabo/IRremoteESP8266/wiki). They are the same circuits which we used in our project.

## Sending Circuit ##
This circuit is used with the `tv_server` code. This is the main circuit which is necessary for the project to work. If you want to use the project as-is, you will have to set up this circuit.

[Fritzing/Diagram] NodeMCU with a 940nm IR LED and NPN transistor (e.g a 2N3904).

![Sending Circuit Diagram](https://camo.githubusercontent.com/8b4e10e4d829d417cc29a5d5a563f650fb4beabf/687474703a2f2f667269747a696e672e6f72672f6d656469612f667269747a696e672d7265706f2f70726f6a656374732f652f657370383236362d69722d7472616e736d69747465722f696d616765732f49522532305472616e736d69747465725f62622e706e67)

## Receiving Circuit ##
This circuit is used with the `capture_remote_values` code. It is not necessary to use if you are only trying to run the project for the same TV. **It is only necessary if you want to adapt the code to work with a new TV.**

If ESP8266 interrupt pin is attached to a LED then make sure to add the following line in setup. `Serial.begin(115200,SERIAL_8N1,SERIAL_TX_ONLY);`

[Fritzing/Diagram] NodeMCU v1.0 with ESP-12E and IR Reciever

![Receiving Circuit Diagram](https://camo.githubusercontent.com/5600b4d89ac071f259e72dbf7eefc67b8b117901/68747470733a2f2f696d616765732d6e612e73736c2d696d616765732d616d617a6f6e2e636f6d2f696d616765732f492f363154567039686e634a4c2e5f534c313630305f2e6a7067)