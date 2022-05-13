This is the report for our group project for ECE 387 (Embedded Systems), where we built a prototype for a ramen noodle vending machine.

## Group Members

- Yang Guo
- Cole Hengstebeck
- Christopher Lutz
- Jake Russell

## How It Works

The vending machine was inspired by Keurig machines for coffee, where the user inserts a cup and chooses a pod, then presses a button to make the coffee.  Our machine is similar, but for ramen noodles.  In a real version of the machine, the user would choose a cup of noodles (no included seasonings) and would place the cup into the machine.  Then, the user chooses the seasonings they'd like in their noodles (they can choose any number of seasonings).  Finally, the user presses the "Start Order" button and the machine begins working.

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

The Arduino handles the timings of the servos, which turn 180 degrees one direction to dispense the seasoning from a cup in the top of the drum, and then they rotate back into their upright position so they are ready for the next order.  If multiple seasonings are selected, all selected drums turn at the same time (instead of one by one).

### Water Dispenser

## Demonstration

Please see [this video](https://youtu.be/CGe3vBfs9eY) for a demonstration of the operation of our vending machine.

## Libraries and References Used

For the LCD, we used Elegoo's provided libraries (found [here](https://www.elegoo.com/products/elegoo-2-8-inches-tft-touch-screen)).

## Cost and Time Spent

Across all of our group members, we spent about XX hours building and testing the project.

Our total cost for the project was approximately $X.XX for the following components:
- [Arduino Mega](https://store.arduino.cc/products/arduino-mega-2560-rev3) ($42.40)
- [Elegoo 2.8in TFT LCD Touch Screen](https://www.amazon.com/dp/B01EUVJYME) ($15.99)