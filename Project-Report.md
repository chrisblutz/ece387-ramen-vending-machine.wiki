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

### Seasoning Servos/Hoppers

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