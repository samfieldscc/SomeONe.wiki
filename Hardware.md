#Hardware

## The circuit

The circuit bellow represents the circuit used to build this project and that can be readily used by anyone. In place of the push button, you may use any kind of analog or digital switch to signal the device that there is someone in the room. The circuit is build so that if the above circuit is closed then that represents that someone is in the room and if the circuit is open that represents that no one is in the room.

The red LED is on when there is someone in the room (circuit closed) and is off when there isn't someone in the room (circuit open).

The **blue LED** is off if everything is ok with the device and it **blinks if the device is not configured**.

![someONe circuit example](https://4.bp.blogspot.com/-r4oV0c5oXW0/WDoljNKlA8I/AAAAAAAAALA/EsIbxfkKGHsZ3A-BVCCdRZ7xbvl0fmvEgCLcB/s1600/circuit.png)

You can download it here: https://circuits.io/circuits/3349448-someone-circuit-example

### Wire connections:

* Black - Ground

* Brown - A0

* Green - 5V

* Orange - D1


These connections can be changed; for that, you need to change the Arduino sketch constants.

### Materials

The list bellow is for the circuit shown above.

* Wemos D1 or D2 mini board (you can use an Arduino board with an esp8266 board as well, but I did no test that)
* 2 LED's
* 2 220 ohm's resistors
* 1 1k ohm resistor
* wires for the connections
* switch

## Circuit requirements

The only requirement that really exists is that the voltage at the pin A0 must be equal or greater than 2.5V. You can change this by changing the constants in the Arduino sketch.

## Further exploration

#### Infrared detector

Other ideas for detection of someone in the room without manually switching the switch may be the use of an infrared detector with a transistor working as a switch.

[More to come in the future...][or not...]

