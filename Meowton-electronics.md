# Meowton Electronics 

# Requirements

* Rapsberry PI: Version 2 or higher (Pi zero and rapsberry pi 1 are probably too slow)
* Servo motor, see [Food dispenser](Meowton-food-dispenser)
* Two HX711 converters:
  * https://www.aliexpress.com/w/wholesale-hx711.html
  * https://www.sparkfun.com/products/13879

An overview, I'll try to make the next one less messy:

![](https://github.com/psy0rz/meowton/blob/rpi/3d/electronics/overview.jpg)

# Assembly

I recommend soldering everything, instead of using breadboards. (Those are less reliable)

## Food load cell.

Connect the foodcell to the HX711 board:

* Red wire: E+
* Black wire: E-
* White wire: A-
* Green wire: A+

Connect the 
Pin 23 to DT
Pin 24 to SCK




## Cat scale load cell
        self.cat_reader = SensorReader(name, 27, 17, sim, self.cat_scale.measurement)


## Servo motor pinout

The servo needs 5 volt and has one of the following pinouts:

![](img/servoconnect.jpg)

## Breadboard

Fit everything in a nice way on the breadboard.

Connect the power to all the parts:

* Make a ground-rail and connect all GND's to it.
* Make a 3v3 rail and connect the VCC of the HX711's to it.
* Make a 5v (USB) rail and connect the servo + to it.

**Connect nothing, except the servo to 5v. The IO-ports of the ESP32 will damage if you put 5v on them.**

## Connecting the signal pins

Now all that is left is to connect the signal pins to IO pins on the ESP32.

The pins are configurable via software, but not all pins are suitable for various reasons. (some are only output or input for example)

I made a screenshot of the pinconfig I use:

![](img/Selection_038.png)

Note that for a HX711 the order of the SCK and DT pins doesnt matter, the software detects them automaticly.


## Power it up

If nothing smokes, continue with the [Software part](Meowton-software). :)



