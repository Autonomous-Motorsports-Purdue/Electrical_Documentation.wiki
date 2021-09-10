Electrical Theory Overview
==========================

#### This document is the aggregated electrical theory knowledge relating to the kart

MCU
---

### Serial

- [Serial Explained](https://learn.sparkfun.com/tutorials/serial-communication/all#:~:text=An%208%2Dbit%20data%20bus,one%20bit%20every%20clock%20pulse).

- Error Detection/Handling

    - [Error Handling Techniques](https://en.wikibooks.org/wiki/Serial_Programming/Error_Correction_Methods)

PCB
---

 subtasks

- research h-bridges for braking control
    - research what current is needed for a quick response (torque) to inputs
    - review [current solution](https://learn.adafruit.com/adafruit-drv8871-brushed-dc-motor-driver-breakout/overview) for ideas and limitations
- potentially could rip the components onto the AMP PCB
- review [differential amps](https://www.electronics-tutorials.ws/opamp/opamp_5.html) theory and investigate how this would help amplify a 0.55V - 2.75V signal to 0 - 12 volts.
- review [pwm theory](https://www.kompulsa.com/introduction-pwm-pulse-width-modulation-works/) and investigate how this can be applied to controlling motors

PCB Theory
==========

PCB:
----

![level shifter](img/pcb/LevelShifter.png)

[[/img/pcb/LevelShifter.png|level shifter]]

This circuit takes in the 0 to 3 volts PWM signal from the TI (for servo steering motor) and scales it to a 0 to 12 volt signal.  This is because the servo motor needs 12 volts to operate.

![all level shifters](img/pcb/AllLevelShifters.png))

These are all transistors (switches) that are used to set the motor voltages to set it to the proper mode.  Some are active high signals and some are active low.  This is the reason for the inclusion/exclusion of a pullup resistor (resistor connected to Vdd i.e. 12V).  The signals are sent in from the TI to the gates of these transistors to either short the output signal to ground (active low) or pull up the output to 12 volts (active high)

![state machine](img/pcb/Amplifier.png)

This is a simple amplifier circuit that will scale the TI DAC values (0 to 3 volts) up to the 0 to 12 volts needed for the motor.  Note that the gain of this amplifier is 10 / 3.