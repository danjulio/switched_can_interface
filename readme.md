# Switched CAN Interface
CAN Bus interface and smart power supply board for custom gauges and other automotive projects.

![Switched CAN Interface boards](pictures/switched_can_if.jpg)

Features

1. 6-position screwless terminal block.
2.  NXP TJA1057 based CAN bus interface with 3.3V or 5V logic levels.  Designed for microcontrollers with a built-in CAN bus peripheral (e.g. ESP32 TWAI).
3. Selectable 120 ohm termination resistor.
4. 5V, 500 mA Power supply with PTC fuse, reverse polarity and transient protection.  Approximately 8-16V input range (18V max).
5. Prototype area for local circuitry.
6. Auxiliary signal brought to connector header.

Power to the user's application can be controlled by a variety of methods.

1. Always On : Power available whenever 12V power is available.
2. Automatically Switched : Switches on when automotive power rail goes above about 13.2V and off when it goes below about 13V.  This allows the controlled device to be switched on when the car is switched on and the 12V battery charging is active and off when the car is switched off.
3. Remote Control : An external signal can control power.

Power consumption when switched off is nominally less than 100 uA.

The Auxiliary signal (AUX) may be used for any purpose.  My intention with it is to allow connecting an external dimming signal to gauge circuitry for integration into a vehicle's existing systems.

Parts may be ordered from my [Mouser shared project](https://www.mouser.com/Tools/Project/Share?AccessID=53bec2b4e7).

I originally designed this for EV Info Display.

![EV Info Display](pictures/in_use.jpg)

### Schematic

#### Power Supply

![Switched CAN Interface Power Schematic](pictures/switched_can_if_psu_schem.jpg)

U2 is a comparator with a built-in reference voltage used to enable U1 (buck converter).

#### CAN Interface

![Switched CAN Interface CAN Schematic](pictures/switched_can_if_can_schem.jpg)

The TJA1057 is powered by 5V but allows for either 3.3V or 5V logic levels on RXD/TXD through the use of a VIO pin connected to the micro-controller power rail.

### PCB
The two-sided PCB is 2.5 x 1.5" (63.5 x 38.1mm) and may be ordered as a [PCBWay shared project](https://www.pcbway.com/project/shareproject/Switched_CAN_Bus_interface_for_automotive_devices_ac2aabd7.html).

![Switched CAN Interface PCB Top](pictures/assembly_top.jpg)

![Switched CAN Interface PCB Bottom](pictures/assembly_bottom.jpg)

![Switched CAN Interface PCB Mounting hole dimensions](pictures/board_dimensions.jpg)

### Use Models

#### Always On

5V power enabled whenever vehicle 12V is energized.

![Always on wiring diagram](pictures/always_on_wiring.jpg)

#### Automatically Switched

![Automatic wiring diagram](pictures/automatic_wiring.jpg)

Power on when Vehicle 12V rises above approximately 13.2V.  Power off when Vehicle 12V falls below approximately 13V.

### Remote Control

![Remote enable wiring diagram](pictures/remote_enable_wiring.jpg)

Enable may be a logic-level (3.3V or 5V) or automotive-level (12V) active-high signal.

### CAN Signals 3.3V device

![3.3V Logic Level Wiring](pictures/can_3v3_wiring.jpg)

Insert J2 to terminate the CAN bus with a 120 ohm resistor.

### CAN Signals 5V device

![5V Logic Level Wiring](pictures/can_5v_wiring.jpg)
