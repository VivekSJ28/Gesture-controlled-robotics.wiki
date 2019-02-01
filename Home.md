**Welcome to the Gesture-controlled-robotics.**

![](http://smartroboticsindia.com/img/dummies/bg5.jpg)

**Introduction.**

the robot is usually an electro-mechanical machine that can perform task automatically.Some robots require some degree of guidance which may be done using a remote control or with a computer interference.Robots can be done autonomous semi autonomous or remotely controlled.Robots have evolved so much and are capable of mimicking humans and they seem to have a mind of their own.

An important aspect of a successful robotic system is the human machine interaction.In the early years the only way to communicate with a robot is science and robotics was to program which required extensive hard work.With the development in science and robotics gesture based recognition came into picture.Gesture originated from face to hand.Gesture recognition came into life.Gesture recognition can be considered as a way or a computer to understand human body language.This has minimize the need of the text interfaces and guis.Gesture recognition technologies are much younger in the world of today.At this time there is much active research in the field and little in the way of publicly available implementations.
A Gesture Controlled robot is a kind of robot which can be controlled by hand gestures and not the old fashioned way by
using buttons. The user just needs to wear a small transmitting device on his hand which includes a sensor which is an accelerometer in our case. Movement of the hand in a specific direction will transmit a command to the robot which will then move in a specific direction. The transmitting device includes a Comparator IC for assigning proper levels to the input voltages from the accelerometer and an Encoder IC which is used to encode the four bit data and then it will be transmitted by an RF Transmitter module. At the receiving end an RF Receiver module will receive the encoded data and
decode it by using a decoder IC. This data is then processed by a microcontroller and passed onto a motor driver to rotate the motors in a special configuration to make the robot move in the same direction as that of the hand.

**WORKING PRINCIPLE.**

Gesture controlled robot works on the principle of accelerometer which records hand movements and sends that data to the
comparator which assigns proper voltage levels to the recorded movements. That information is then transferred to an encoder which makes it ready for RF transmission. On the receiving end, the information is received wirelessly via RF, decoded and then passed onto the microcontroller which takes various decisions based on the received information.
These decisions are passed to the motor driver IC which triggers the motors in different configurations to make the robot move in a specific direction.

**Excisting Solution for need statement **

1.Manually working.

2.Using rollers.

3.Use of magnets for diffrent type of mechanism.

**DIY PROJECTS.**

1.MOBILE ROBOTICS.

2.SENSOR BASED ROBOTICS.

3.BLUETOOTH ROBOTICS.

4.VOICE CONTROLLED ROBOTICS.

5.GESTURE BASED ROBOTICS.

**Applications of gesture based robotics.**
 
Robots are used in military applications to operate robots
 
Robots are used in medical applications for the purpose of surgery
 
Robotics are used in the construction field
 
Robotics are used in industries to control trolly and lift.
 
Robotics are used in controlling remotely hand held devices 
 
Robotics are used in medical field providing artificial arm.
 
Robotics are used in navigation.

Robotics are used in VR (virtual reality)

**Components .**

ELECTRICAL EQUIPMENTS.

AUDRINO UNO

ACCELEROMETER
 
COMPARATOR 

RF TRANSMITTER. 

RF RECEIVER 

IR SENSOR 

MOTOR DRIVER 

MICRO CONTROLLER

GPS MODULE 

BLUETOOTH MODULE

SUPER SENSOR

**MECHANICAL COMPONENTS.**

ROBOTIC CLAW

ACRYLIC SHEETS

TILT BRACKET

NUTS AND BOLTS

RC WHEELS.

MECHANISM OF ELECTRICAL COMPONENTS.

#AUDRINO UNO.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Arduino_Uno_-_R3.jpg/220px-Arduino_Uno_-_R3.jpg)

The Arduino UNO is an open-source microcontroller board based on the Microchip ATmega328P microcontroller and developed by Arduino. The board is equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards (shields) and other circuits.The board has 14 Digital pins, 6 Analog pins, and programmable with the Arduino IDE (Integrated Development Environment) via a type B USB cable. It can be powered by a USB cable or by an external 9 volt battery, though it accepts voltages between 7 and 20 volts. It is also similar to the Arduino Nano and Leonardo. The hardware reference design is distributed under a Creative Commons Attribution Share-Alike 2.5 license and is available on the Arduino website. Layout and production files for some versions of the hardware are also available. "Uno" means one in Italian and was chosen to mark the release of Arduino Software (IDE).The Uno board and version 1.0 of Arduino Software (IDE) were the reference versions of Arduino, now evolved to newer releases.The Uno board is the first in a series of USB Arduino boards, and the reference model for the Arduino platform.The ATmega328 on the Arduino Uno comes preprogrammed with a bootloader that allows uploading new code to it without the use of an external hardware programmer. It communicates using the original STK500 protocol. The Uno also differs from all preceding boards in that it does not use the FTDI USB-to-serial driver chip. Instead, it uses the Atmega16U2 (Atmega8U2 up to version R2) programmed as a USB-to-serial converter.

1.**Accelerometer .**

![](https://www.vexrobotics.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/2/7/276-2332-analog-accelerometer_1.jpg)

An accelerometer is a device that measures proper acceleration. Proper acceleration, being the acceleration (or rate of change of velocity) of a body in its own instantaneous rest frame, is not the same as coordinate acceleration, being the acceleration in a fixed coordinate system. For example, an accelerometer at rest on the surface of the Earth will measure an acceleration due to Earth's gravity, straight upwards (by definition) of g ≈ 9.81 m/s2. By contrast, accelerometers in free fall (falling toward the center of the Earth at a rate of about 9.81 m/s2) will measure zero.
An accelerometer measures proper acceleration, which is the acceleration it experiences relative to freefall and is the acceleration felt by people and objects. Put another way, at any point in spacetime the equivalence principle guarantees the existence of a local inertial frame, and an accelerometer measures the acceleration relative to that frame. Such accelerations are popularly denoted g-force; i.e., in comparison to standard gravity.

2.**Comparator.**

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f2/Fensterkomperator.svg/400px-Fensterkomperator.svg.png)

In electronics, a comparator is a device that compares two voltages or currents and outputs a digital signal indicating which is larger. It has two analog input terminals and and one binary digital output . The output is ideally.A dedicated voltage comparator will generally be faster than a general-purpose operational amplifier pressed into service as a comparator. A dedicated voltage comparator may also contain additional features such as an accurate, internal voltage reference, an adjustable hysteresis and a clock gated input.

A dedicated voltage comparator chip such as LM339 is designed to interface with a digital logic interface (to a TTL or a CMOS). The output is a binary state often used to interface real world signals to digital circuitry (see analog to digital converter). If there is a fixed voltage source from, for example, a DC adjustable device in the signal path, a comparator is just the equivalent of a cascade of amplifiers. When the voltages are nearly equal, the output voltage will not fall into one of the logic levels, thus analog signals will enter the digital domain with unpredictable results. To make this range as small as possible, the amplifier cascade is high gain. The circuit consists of mainly Bipolar transistors. For very high frequencies, the input impedance of the stages is low. This reduces the saturation of the slow, large P-N junction bipolar transistors that would otherwise lead to long recovery times. Fast small Schottky diodes, like those found in binary logic designs, improve the performance significantly though the performance still lags that of circuits with amplifiers using analog signals. Slew rate has no meaning for these devices.

3.**Rf transmitter module.**

![](https://robokits.co.in/bmz_cache/0/0658ba8a93c4809a24e11a259a24ec7d.image.1066x800.jpg)

An RF module (radio frequency module) is a (usually) small electronic device used to transmit and/or receive radio signals between two devices. In an embedded system it is often desirable to communicate with another device wirelessly. This wireless communication may be accomplished through optical communication or through radio frequency (RF) communication. For many applications the medium of choice is RF since it does not require line of sight. RF communications incorporate a transmitter and a receiver. They are of various types and ranges. Some can transmit up to 500 feet. RF modules are widely used in electronic design owing to the difficulty of designing radio circuitry. Good electronic radio design is notoriously complex because of the sensitivity of radio circuits and the accuracy of components and layouts required to achieve operation on a specific frequency.

An RF transmitter module is a small PCB sub-assembly capable of transmitting a radio wave and modulating that wave to carry data. Transmitter modules are usually implemented alongside a micro controller which will provide data to the module which can be transmitted. RF transmitters are usually subject to regulatory requirements which dictate the maximum allowable transmitter power output, harmonics, and band edge requirements.

4.**Micro controller .**

![](https://predictabledesigns.com/IntroMCU/STM32.jpg)

A microcontroller (MCU for microcontroller unit, or UC for μ-controller) is a small computer on a single integrated circuit. In modern terminology, it is similar to, but less sophisticated than, a system on a chip (SoC); an SoC may include a microcontroller as one of its components. A microcontroller contains one or more CPUs (processor cores) along with memory and programmable input/output peripherals. Program memory in the form of ferroelectric RAM, NOR flash or OTP ROM is also often included on chip, as well as a small amount of RAM. Microcontrollers are designed for embedded applications, in contrast to the microprocessors used in personal computers or other general purpose applications consisting of various discrete chips.

Microcontrollers are used in automatically controlled products and devices, such as automobile engine control systems, implantable medical devices, remote controls, office machines, appliances, power tools, toys and other embedded systems. By reducing the size and cost compared to a design that uses a separate microprocessor, memory, and input/output devices, microcontrollers make it economical to digitally control even more devices and processes. Mixed signal microcontrollers are common, integrating analog components needed to control non-digital electronic systems. In the context of the internet of things, microcontrollers are an economical and popular means of data collection, sensing and actuating the physical world as edge devices.

5.**Motor driver.**

![](http://fr.hobbytronics.co.uk/image/cache/data/pololu/drv8833-dual-motor-driver-500x500.jpg)

A motor controller is a device or group of devices that serves to govern in some predetermined manner the performance of an electric motor.[1] A motor controller might include a manual or automatic means for starting and stopping the motor, selecting forward or reverse rotation, selecting and regulating the speed, regulating or limiting the torque, and protecting against overloads and faults.

6.**GPS MODULE.**

![](https://www.electronicwings.com/public/images/user_images/images/Sensor%20%26%20Modules/GPS%20Module/pin%20description.jpg)

A GPS navigation device, GPS receiver, or simply GPS is a device that is capable of receiving information from GPS satellites and then to calculate the device's geographical position. Using suitable software, the device may display the position on a map, and it may offer directions. The Global Positioning System (GPS) is a global navigation satellite system (GNSS) made up of a network of a minimum of 24, but currently 30, satellites placed into orbit by the U.S. Department of Defense.[1]

The GPS was originally developed for use by the United States military, but in the 1980s, the United States government allowed the system to be used for civilian purposes. Though the GPS satellite data is free and works anywhere in the world, the GPS device and the associated software must be bought or rented.

7.**IR SENSOR.**

![](https://images-na.ssl-images-amazon.com/images/I/61gbfMxD%2BrL._SX342_.jpg)

An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings. An IR sensor can measure the heat of an object as well as detects the motion.These types of sensors measures only infrared radiation, rather than emitting it that is called as a passive IR sensor.

8.**BLUETOOTH MODULE.**

![](https://5.imimg.com/data5/WE/LC/MY-12329929/hc-05-bluetooth-module-breakout-500x500.jpg)

Bluetooth is a wireless technology standard for exchanging data over short distances using short-wavelength UHF radio waves in the ISM band from 2.400 to 2.485 GHz from fixed and mobile devices, and building personal area networks (PANs). It was originally conceived as a wireless alternative to RS-232 data cables.

Bluetooth is managed by the Bluetooth Special Interest Group (SIG), which has more than 30,000 member companies in the areas of telecommunication, computing, networking, and consumer electronics. The IEEE standardized Bluetooth as IEEE 802.15.1, but no longer maintains the standard. The Bluetooth SIG oversees development of the specification, manages the qualification program, and protects the trademarks.[3] A manufacturer must meet Bluetooth SIG standards to market it as a Bluetooth device.[4] A network of patents apply to the technology, which are licensed to individual qualifying devices.

**MECHANISM OF MECHANICAL COMPONENTS.**

ROBOTIC CLAW.

![](http://www.hobbytronics.co.uk/image/cache/data/sparkfun/robotic_claw-500x500.jpg)

A robotic arm is a type of mechanical arm, usually programmable, with similar functions to a human arm; the arm may be the sum total of the mechanism or may be part of a more complex robot. The links of such a manipulator are connected by joints allowing either rotational motion (such as in an articulated robot) or translational (linear) displacement.[1][2] The links of the manipulator can be considered to form a kinematic chain. The terminus of the kinematic chain of the manipulator is called the end effector and it is analogous to the human hand.

1.Acrylic sheet:

![](https://5.imimg.com/data5/RY/QB/MY-58142724/transparent-2mm-pvc-sheet-500x500.jpg)

Cast acrylic sheet is a material with unique physical properties and performance characteristics. It weighs half as much as the finest optical glass, yet is equal to it in clarity and is up to 17 times more impact resistant. Cast acrylic sheet is made in over 250 colors, in thicknesses from .030" to 4.25' and can transmit ultraviolet light or filter it out, as required. Aircraft manufacturers use Cast Acrylic sheet in jets and helicopters. Because of its light and energy transmission properties architects find Cast acrylic sheet ideal for skylights, sun screens, fascia panels and dome structures. Expansion and Contraction: Cast acrylic sheet responds to temperature changes by expanding or contracting at a far greater rate than glass Flexibility: Cast acrylic sheet is much more flexible than glass or many other building materials. When using large sheets for windows, it is important that rabbets or channels be deep enough to provide support against high winds.

2.Tilt brackets:

![](http://www.hobbytronics.co.uk/image/cache/data/sparkfun/pan-tilt-bracket-3-500x500.jpg)

The Pan Tilt Bracket from Syrp allows you to create dynamic 2-axis and 3-axis time-lapse and real-time videos with varied combinations of Genie and Genie Minis. Two individual brackets are included: one to mount a Genie Mini in a vertical orientation onto a second Genie Mini (or Genie), and one to mount your camera. Used together, the two brackets allow you to use the base Genie/Genie Mini to control pan axis, with the vertically oriented Genie Mini controlling the tilt axis. For 3-axis movements, use with brackets in conjunction with a slider-mounted Genie.

3.Glove

![](http://www.keyglove.net/wp-content/uploads/2010/10/sudoglove.jpg)

Various sensor technologies are used to capture physical data such as bending of fingers. Often a motion tracker, such as a magnetic tracking device or inertial tracking device, is attached to capture the global position/rotation data of the glove. These movements are then interpreted by the software that accompanies the glove, so any one movement can mean any number of things. Gestures can then be categorized into useful information, such as to recognize sign language or other symbolic functions. Expensive high-end wired gloves can also provide haptic feedback, which is a simulation of the sense of touch. This allows a wired glove to also be used as an output device. Traditionally, wired gloves have only been available at a huge cost, with the finger bend sensors and the tracking device having to be bought separately.

4.NUTS AND BOLTS 

![](https://i.ebayimg.com/images/g/pJAAAOSw1JVZ7Tyo/s-l300.jpg)


**SOME OF THE OBSTACLES **


**Gesture complexity.**

 The biggest obstacle described by researchers at Linnaeus University is the sheer complexity of physical gestures; to be effective, their recognition systems need to be able to gather and recognize thousands of tiny data points and interpret complex patterns to “understand” what movement is being attempted. Moreover, this big data-based interpretation needs to happen in real-time—especially for applications like live robotics control, or engagement in a VR-based video game. That demands not only an incredibly intelligent system, but a processor that can operate quickly.

**Accessibility.**

 Gesture recognition systems would likely be developed to accommodate a “standard” human model, such as a “standard” right human hand. How would the system accommodate somebody whose hand was missing, or who is missing a few fingers? What about left-handed people? And people with Parkinson’s disease, or who are unable to operate their hands with precision control?

**Applications.**

 For gestures to be accepted as a mainstream way to interact with robotics and virtual environments, robotics and virtual environments need to be available. Virtual reality (VR) technology has been advancing strongly for the past several years and is poised to take a big step forward in user adoption by 2020, but until those user adoption numbers are reliable, the demand for gestural systems is relatively low. Using hand movements and other physical gestures to control a two-dimensional screen, for example, would be largely ineffective.

**Reference links.**

https://www.youtube.com/watch?v=rejZmqRrKMc 1

https://www.youtube.com/watch?v=9evF9PnZ3dw 2

diy https://www.instructables.com/id/Gesture-Control-Robot/ 3

diy https://www.skyfilabs.com/workshops/gesture-based-robotics 4

https://www.instructables.com/id/Gesture-Controlled-Robotic-Arm/ 5
 
https://www.youtube.com/watch?v=iiUXG7elxWE 6

http://www.project-jarvis.com/dting-worlds-first-gesture-controlled-robot/ 7

https://www.youtube.com/watch?v=_-4Qo0dxLqo 8

https://www.youtube.com/watch?v=JKWuiXcfezQ 9

https://www.instructables.com/id/GESTURE-controlled-Arduino-based-Rover/ 10

https://www.youtube.com/watch?v=zGZeEcbcP8A 11

NITIN AND NARESH "GESTURE CONTROLLED ROBOT PPT",URL AVAILABLE (http../seminarproject.com/s/hand-gesture control-robot-ppt

NAVNEET KUMAR,NEERAJ PUROHOIT GESTURE CONTROLLED TANK TOY USER GUIDE URL AVAILABLE (http://www.slideshare.net/neeraj18290/wireless-gesture-controlled-tank-toy-transmitter)

BHOSLE PRASAD S,BUNAGE YOGESH B AND SINDHE SWAPNIL.B.HAND GESTURE CONTROLLED ROBOT URL AVAILABLE(http:/www.enginersgarage.com/contribution/accelerometer-hand-gesture-controlled-robot).
