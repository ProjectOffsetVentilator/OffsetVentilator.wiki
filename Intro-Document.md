# The Offset Ventilator Project, Design Round 1

## Table of Contents:
* Acronyms
* Quick Overview
* Status
* Specific Overarching Design Objects
* Overall Team Responsibilities
* Specific Team Objectives
* Important General Information

### Acronyms

BVM         Bag Valve Mask
TBD        To Be Determined
PSU        Power Supply Unit


## Quick overview:

Bag Valve Masks (BVMs) are devices that allow paramedics to quickly and manually ventilate a patient. This project aims to design a simple machine that can perform this task automatically, thus turning BVMs into mini-ventilators for use in a time of crisis.

The “Offset Ventilator” concept aims to use a single motor to drive a linkage mechanism that compresses and decompresses a BVM. Generally, the concept involves the motor spinning continuously in one direction, displacing a linkage that presses into the BVM bladder.

The simpler, the better.


# Status:

The original proposal was created quickly and does not contain files that are suitable for printing purposes, and is not to scale. Thus much work remains to be done.

### Specific Overarching Design Objectives:

* Minimal modification of the BVM. Hospitals should be able to grab a BVM, place it in an OV, follow a simple configuration process, then roll out the unit to a patient.
* Minimal maintenance. Target operation for 14 days continuous @ 20 cycles per minute (~400,000+ cycles of bvm). 
* Error states should be detected and alarmed.
* Ease of manufacture. Should be able to create with just a 3d printer, or just a laser cutter. A maker in their garage should be able to reliably make this device.
* Adjustability by medical personnel. Maintain ability to easily and predictably change volume output of device and the cycle rate of device.
* What about health & safety: if someone or something gets in the way of the linkage mechanism? Will we need to provide a casing of some type?
* Are we aiming to get a prototype together based on most common BVM as first step?

Overall Team Responsibilities




Specific Team Objectives:

## Motor Team
Tasked with motor selection, gearbox design,. 

Specific Projects:
* Motor Selection
* Gearbox design, including outer cover. 3D printed!
* Drive shaft interface
* Identify appropriate and easily sourceable control board
* Design Mechanical interface to change cycle rate at 1 cycle/min intervals with a single knob
* Program control board to react to sensor cluster input

## Sensor Cluster team
Tasked with designing and sourcing relevant sensors and getting them located in the unit

Specific Projects:
* Review specifications for relevant measurable variables
* Identify or design sensors to measure those variables
* Interface sensors with control board
* Design sensors to detect failure states
* Design alarm system (e.g., speakers, LEDs).

## Mechanical Design team
    Tasked with creating the overall body of the unit.

Specific Projects:
* Design primary body to be printable and laser cuttable. Emphasis on speed of manufacture (minimal material, flat bed printed).
* Calculate appropriate linkage distance and torque requirements.
* Design interface to accept varying shapes and radii of BVMs.
* Design backstop so that it will secure the BVM bladder in most reasonable orientations. 
* Stretch project: Make it lightweight enough that the BVM can operate while placed on a patient’s chest.

## Testing and Validation team
Tasked with testing any and all designs, and validating effectiveness / safety

Specific Projects:
* Create testing protocols out of specifications.
* Find resources for proper laboratory access.
* Simulate mechanical stresses of final designs.
* Identify all critical failure modes and create a list.
* Implement and run testing protocols. Provide feedback.
* “Redteam” when appropriate. Provide reasons why designs could fail.



Important general information:

* BVMs do not have standard threads, tubes, sizes, or materials. We have to maintain adjustability.
* Rice University had CO2 accumulation in their design (bad), because they added a tube between the BVM bladder and the facemask. The exhale valve on the BVM was next to the bladder. Because of the distance between the valve and the face, CO2 accumulated in that added tube. They also had motor trouble because the motor had to change speeds and direction constantly.
* Most BVMs have an “output” to the patient at a right angle from the bladder. 
* We need to define the outputs of design stage  e.g. prototype, final design build, Bill of Materials, CAD drawings


Specification

User Interface Functional Requirements

REQ-UI-FUNCTIONAL-1

The function and meaning of all elements of the user interface should be easily identifiable.

REQ-UI-FUNCTIONAL-2

The user interface shall be displayed in TBD language

REQ-UI-FUNCTIONAL-3

The user interface shall be be capable of being displayed in a TBD number of languages

REQ-UI-FUNCTIONAL-4

The user interface shall be as simple as possible

User Interface Test Requirements

REQ-UI-TEST-1
The device shall be tested by those that haven’t developed it 

Hardware Requirements

Motor system

REQ-HW-MOTOR-1 
The motor shall rotate in a CW and/or CCW direction

REQ-HW-MOTOR-2
The motor shall be capable of rotating at a maximum rotational velocity of TBD turns/minute 

REQ-HW-MOTOR-3 
The motor shall be capable of rotating at a minimum rotational velocity of TBD turns/minute 

REQ-HW-MOTOR-4 
The motor shall be able to provide a maximum torque of TBD Nm

REQ-HW-MOTOR-5 
The motor shall be of type TBD 

Sensor system 

REQ-HW-SENSOR-1
The rotational speed of the drive mechanism shall be measured using a TBD device with an accuracy of TBD %

REQ-HW-SENSOR-2
The drive mechanism shall have a redundant sensor of type TBD to ensure that the mechanical system has not stopped working

Power supply

REQ-HW-PSU-1

The power supply shall be capable of providing TBD power to the computer, sensor and motor systems

REQ-HW-PSU-2

The power supply shall be capable of providing power for a TBD time in case of a power outage


Control Unit

REQ-HW-CPU-1

The CPU unit shall have a watchdog device

User interface

REQ-HW-UI-1

The user interface shall have an audio alarm of type TBD to indicate an error condition

REQ-HW-UI-2

The user interface shall have a redundant alarm of type TBD that indicates an error condition in case of failure of the first alarm mechanism.

REQ-HW-UI-3

The user interface shall have a red fault light of TBD type to give a visual warning of a fault condition

REQ-HW-UI-4

The user interface shall have a redundant red fault light of TBD type to give a visual warning of a fault condition in case of failure of the first indicator 

REQ-HW-UI-5

The user interface shall display the current number of cycles per minute

REQ-HW-UI-6

The user interface shall allow one to set the number of cycles per minute

REQ-HW-UI-7

The user interface shall allow one to set a profile of the number of cycles per minute as a function of time.

REQ-HW-UI-8

The user interface shall have a display that will be used to display information relevant to the operation of the ventilator (current number of cycles/min, alarm information, setting the cycle rate).

REQ-HW-UI-9

The user interface shall have several buttons that will be used to configure the ventilator

REQ-HW-UI-10

The user interface shall have a lock button in order to prevent changing the parameters of the ventilator by accident

Software Functional Requirements

REQ-SW-FUNCTIONAL-1

The software shall be able to calculate the number of rotations per minute based upon information from the sensors.

REQ-SW-FUNCTIONAL-2

The software shall be able to detect if the mechanism has blocked or stopped working and trigger an alarm.

REQ-SW-FUNCTIONAL-3 

The software shall operate in a closed loop (TBD PID controller) with the hardware (motors and sensors) to fix the rotational speed at a user defined level.

REQ-SW-FUNCTIONAL-4 

The software shall provide update a watchdog device every TBD seconds to prevent a CPU restart

REQ-SW-FUNCTIONAL-5 

The software shall ensure that the rotational speed cannot go above a predefined maximum value

REQ-SW-FUNCTIONAL-6 

The software shall ensure that the rotational speed cannot go below a predefined minimum value

REQ-SW-FUNCTIONAL-7

The software shall activate an alarm if the rotational speed goes above a predefined maximum value

REQ-SW-FUNCTIONAL-8

The software shall activate an alarm if the rotational speed goes below a predefined minimum value

REQ-SW-FUNCTIONAL-9

The software shall only allow changes to the configuration if the lock button is off

REQ-SW-FUNCTIONAL-10

The software shall be able to count the number of cycles that the ventilator has done over its lifetime (this will allow us to obtain information about mechanical failure rates).

REQ-SW-FUNCTIONAL-11

The software shall be able to count the number of cycles that the ventilator has done since the start of the current ventilation session

REQ-SW-FUNCTIONAL-12

The software shall be keep track of the time that the machine has been running for since the start of a ventilation session

REQ-SW-FUNCTIONAL-13

The software shall log at a TBD interval the number of cycles, the beginning and ending times of ventilation sessions, any error states into a log file that will be stored on an SD card.

REQ-SW-FUNCTIONAL-14

In case of reset (due to power failure or watchdog reset), the software shall ensure that the ventilator keeps ventilating using the same configuration as before the reset.

Software Test Requirements

REQ-SW-TEST-1

All developed functions shall be unit tested

REQ-SW-TEST-2

All developed functions shall be tested by another developer to the one that developed them

REQ-SW-TEST-3
All developed functions shall be reviewed by a group of developers
