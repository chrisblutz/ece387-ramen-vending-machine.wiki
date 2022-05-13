This is the report for our group project for ECE 387 (Embedded Systems), where we built a prototype for a ramen noodle vending machine.

## Group Members

- Yang Guo
- Cole Hengstebeck
- Christopher Lutz
- Jake Russell

## How It Works

The vending machine was inspired by Keurig machines for coffee, where the user inserts a cup and chooses a pod, then presses a button to make the coffee.  Our machine is similar, but for ramen noodles.  Our device is designed around this sequence:
1. The user takes a cup of noodles (no included seasonings) and places it into the machine.
2. Then, the user chooses the seasonings they'd like in their noodles (they can choose any number of seasonings).
3. Finally, the user presses the "Start Order" button and the machine begins working.

Once the user has finalized their order, the machine takes over and performs the remaining steps automatically. 
 First, the machine dispenses the chosen seasonings using a servo-driven hopper system.  Next, a water pump from our reservoir pumps water into the cup.  Since our design is a prototype, we didn't include a heating element for the water or the cup, so our device simulates a cooking period of about 10 seconds instead.  When this cycle completes, the user interface informs the user that their noodles are ready, and the cup can be safely removed from the machine.

## Design Components

The design of our device consists of three main components: the user interface and control unit, the servo-driven seasoning hoppers, and the water pump/reservoir system.  Each of them is detailed in their own section below.

### User Interface and Control

The user interface is an Elegoo LCD touchscreen attached as an I/O shield to an Arduino Mega.  The logic for the device uses a state machine to perform its actions, where each action breaks down as follows:
1. **Start screen**: in this state, the user is shown a button that creates a new order.  This is the state that the machine is in when it's not actually creating an order.  A help button is also shown here to give the user instructions on how to use the machine.
2. **Seasoning choice**: here, the user chooses from three different seasonings to add to the order.  The seasonings are not actually dispensed during this step.  From this step, the user can either cancel the order (going back to step 1) or start the order (continue to the next step).
3. **Seasoning dispensing**: in this step, the servos for the seasoning hoppers dispense the user's chosen seasonings into the noodle cup below.  After the dispensing has occurred, the device automatically continues to the next step.
4. **Water dispensing**: here, the water from the reservoir is pumped into the cup.  When the pump finishes, the device continues into the next step.
5. **Simulated cooking**: since our device does not actually include a heat source, this step merely imitates the cooking process that would take place in a real device.  After 10 seconds, the device continues to the next step.
6. **Finished!**: here, the order is complete, so the user interface tells the user that their noodles are ready and asks them to enjoy!  After a few seconds, the system resets back to the first step, where the user (or another user) can place an order.

At each step, the LCD includes a header (to tell the user what step the machine is on) and any buttons that the user can push appear on the screen.  For steps that do not include user input, the screen details what the step is doing.

### Seasoning Servos/Hoppers

The seasoning dispensing system consists of three servo motors that are attached to 3D-printed hoppers and drums.  Since we had three available seasonings, we attached three of these systems together to form our dispenser unit.  The servos were connected back into a servo motor driver (which was fed by a separate power supply), and the servo driver was then connected via I2C to the Arduino.

The Arduino handles the timings of the servos, which turn 180 degrees in one direction to dispense the seasoning from a cup on the top of the drum, and then they rotate back into their upright position so they are ready for the next order.  If multiple seasonings are selected, all selected drums turn at the same time (instead of one by one).

This system scales easily. The drum can be modified to hold a different amount of seasoning, multiple servings of a seasoning can be done, and more hoppers can be added to increase variety. This method can also be used to add certain toppings such as sesame seeds. All 3D STL files for the models are in this repository and can be printed.

### Water Dispenser

The water dispenser for our device consisted of a plastic tank (for our reservoir) and a submersed pump placed into the side of the reservoir and sealed.  The pump is then connected to a relay (since the pump required 12V power) which was fed by an external power supply and controlled by the Arduino.  The Arduino turns on the pump during the water dispensing step for a specified amount of time (which was calibrated by evaluating how much water was dispensed for different timings).

The pump is connected via a clear tube to the rest of the device, and it connects to the seasoning dispenser above the noodle cup so that water can be dispensed straight down onto the noodles.

### Device Construction

As our device was a prototype, we built the structure of our device out of cardboard.  The main unit was a large box with a hole cut out for noodles to be placed inside.  This box also had a hole cut out of the top for the seasoning dispensing unit and the water hose.  Beside this main box, another box housed the relay and servo motor drivers, which were connected to the Arduino Mega that sat on top (the Arduino had to be outside the box since it has the LCD screen attached to it).  The water reservoir sat in a lined bin behind the main box so that it didn't leak and damage the rest of the machine.

## Design Process

Since our device consists of many different components all working together, we built each individual component separately (servo system, user interface, water pump, etc.) and tested them individually to make sure that they operated as expected.  When each was operating as we wanted it to, we were able to link them all together into the state machine we were using for control, and we were then able to tweak timings for servo operation and water dispensing.

At this point, we were also able to test the full sequence of operations of the device, from choice of seasonings to water dispensing and simulated cooking, so we could do final bug fixes and testing.

After we had the devices themselves built and tested, we constructed the structure for the device from cardboard boxes and mounted the devices to them to produce the final result that we demoed.

## Wiring
See the parts list below for the parts used in this project.

The LCD touch screen gets placed on the Arduino as a hat. There should only be one possible way the pins align with the Arduino.

For the I2C servo controller, SCL and SDA get connected between the IC and the Arduino. Then 5V and GND are connected to power the IC. Lastly, external power needs to be connected to the terminals on the driver board. This is dedicated current for the servos to not overload the Arduino, 4.5V was used for our project.

The water pump needs to be operated using a relay. 5V and GND are connected to the relay board and the input pin is connected to Arduino pin 23. Again, an external power supply is used to power the pump. GND is connected directly between the power supply and the pump. The 9V wire from the power supply is connected to the normally closed port on the relay and the positive wire for the pump is connected to common.

## Demonstration

Please see [this video](https://youtu.be/CGe3vBfs9eY) for a demonstration of the operation of our vending machine.

## Libraries and References Used

For the LCD, we used Elegoo's provided libraries (found [here](https://www.elegoo.com/products/elegoo-2-8-inches-tft-touch-screen)).  The examples included in the Elegoo library were used as reference material for drawing shapes and text onto the display.

For the servo driver, we used the Adafruit library for the driver [here](https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library), along with the built-in Arduino Wire library for I2C communication.

The water pump did not use any libraries, as it is an on/off DC pump (no special control algorithm).

## Cost and Time Spent

Across all of our group members, we spent about XX hours building and testing the project.

Our total cost for the project was approximately $X.XX for the following components:
- [Arduino Mega](https://store.arduino.cc/products/arduino-mega-2560-rev3) ($42.40)
- [Elegoo 2.8in TFT LCD Touch Screen](https://www.amazon.com/dp/B01EUVJYME) ($15.99)
- [I2C Servo driver with 5 servos](https://www.amazon.com/dp/B08L7RQ1JJ?psc=1&ref=ppx_yo2ov_dt_b_product_details) ($18.99)
- [Relay module](https://www.amazon.com/Channel-Indicator-Arduino-Raspberry-Official/dp/B0899L3CC3/ref=sr_1_10?crid=7F6DB9LVF8Y4&keywords=arduino%2Brelay&qid=1652469365&sprefix=arduino%2Brelay%2Caps%2C89&sr=8-10&th=1) ($6.99)