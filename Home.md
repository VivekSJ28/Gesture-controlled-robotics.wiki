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

**Applications of gesture based robotics.**
 
 robots are used in military applications to operate robots
 robots are used in medical applications for the purpose of surgery
 robotics are used in the construction field
 robotics are used in industries to control trolly and lift.
 robotics are used in controlling remotely hand held devices 
 robotics are used in medical field providing artificial arm.
 robotics are used in navigation.
robotics are used in VR (virtual reality)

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

**Components.**
ACCELEROMETER
 

COMPARATOR 

ENCODER 

IF TRANSMITTER 

RF RECEIVER 

DECODER

MICROCONTROLLER 

IR SENSOR 

ULTRA SONIC SENSOR

MOTOR DRIVER 

MICRO CONTROLLER

GPS MODULE 

BLUETOOTH MODULE

PROPELLoR

SENSOR

**Accelerometer .**

![](https://www.vexrobotics.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/2/7/276-2332-analog-accelerometer_1.jpg)

An accelerometer is a device that measures proper acceleration. Proper acceleration, being the acceleration (or rate of change of velocity) of a body in its own instantaneous rest frame, is not the same as coordinate acceleration, being the acceleration in a fixed coordinate system. For example, an accelerometer at rest on the surface of the Earth will measure an acceleration due to Earth's gravity, straight upwards (by definition) of g ≈ 9.81 m/s2. By contrast, accelerometers in free fall (falling toward the center of the Earth at a rate of about 9.81 m/s2) will measure zero.
An accelerometer measures proper acceleration, which is the acceleration it experiences relative to freefall and is the acceleration felt by people and objects. Put another way, at any point in spacetime the equivalence principle guarantees the existence of a local inertial frame, and an accelerometer measures the acceleration relative to that frame. Such accelerations are popularly denoted g-force; i.e., in comparison to standard gravity.

**Comparator.**

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f2/Fensterkomperator.svg/400px-Fensterkomperator.svg.png)

In electronics, a comparator is a device that compares two voltages or currents and outputs a digital signal indicating which is larger. It has two analog input terminals and and one binary digital output . The output is ideally.A dedicated voltage comparator will generally be faster than a general-purpose operational amplifier pressed into service as a comparator. A dedicated voltage comparator may also contain additional features such as an accurate, internal voltage reference, an adjustable hysteresis and a clock gated input.

A dedicated voltage comparator chip such as LM339 is designed to interface with a digital logic interface (to a TTL or a CMOS). The output is a binary state often used to interface real world signals to digital circuitry (see analog to digital converter). If there is a fixed voltage source from, for example, a DC adjustable device in the signal path, a comparator is just the equivalent of a cascade of amplifiers. When the voltages are nearly equal, the output voltage will not fall into one of the logic levels, thus analog signals will enter the digital domain with unpredictable results. To make this range as small as possible, the amplifier cascade is high gain. The circuit consists of mainly Bipolar transistors. For very high frequencies, the input impedance of the stages is low. This reduces the saturation of the slow, large P-N junction bipolar transistors that would otherwise lead to long recovery times. Fast small Schottky diodes, like those found in binary logic designs, improve the performance significantly though the performance still lags that of circuits with amplifiers using analog signals. Slew rate has no meaning for these devices.

**Encoder.**

![](http://encoder.com/core/files/encoder/blog/07b6a7d288a3ca619b1f65c33867ac52.jpg)
![](https://media.rs-online.com/t_large/F7445312-01.jpg)

An encoder is a device, circuit, transducer, software program, algorithm or person that converts information from one format or code to another, for the purpose of standardization, speed or compression.
Simply put, an encoder is a sensing device that provides feedback. Encoders convert motion to an electrical signal that can be read by some type of control device in a motion control system, such as a counter or PLC. The encoder sends a feedback signal that can be used to determine position, count, speed, or direction.

**Rf transmitter module.**

![](https://robokits.co.in/bmz_cache/0/0658ba8a93c4809a24e11a259a24ec7d.image.1066x800.jpg)

An RF module (radio frequency module) is a (usually) small electronic device used to transmit and/or receive radio signals between two devices. In an embedded system it is often desirable to communicate with another device wirelessly. This wireless communication may be accomplished through optical communication or through radio frequency (RF) communication. For many applications the medium of choice is RF since it does not require line of sight. RF communications incorporate a transmitter and a receiver. They are of various types and ranges. Some can transmit up to 500 feet. RF modules are widely used in electronic design owing to the difficulty of designing radio circuitry. Good electronic radio design is notoriously complex because of the sensitivity of radio circuits and the accuracy of components and layouts required to achieve operation on a specific frequency.

An RF transmitter module is a small PCB sub-assembly capable of transmitting a radio wave and modulating that wave to carry data. Transmitter modules are usually implemented alongside a micro controller which will provide data to the module which can be transmitted. RF transmitters are usually subject to regulatory requirements which dictate the maximum allowable transmitter power output, harmonics, and band edge requirements.

**Decoder.**

![](https://image.slidesharecdn.com/pptencodersanddecoders1-151229031706/95/encoders-and-decoders-16-638.jpg?cb=1451359050) 

In digital electronics, a binary decoder is a combinational logic circuit that converts binary information from the n coded inputs to a maximum of 2ⁿ unique outputs. They are used in a wide variety of applications, including data demultiplexing, seven segment displays, and memory address decoding.

**Micro controller .**

![](https://predictabledesigns.com/IntroMCU/STM32.jpg)

A microcontroller (MCU for microcontroller unit, or UC for μ-controller) is a small computer on a single integrated circuit. In modern terminology, it is similar to, but less sophisticated than, a system on a chip (SoC); an SoC may include a microcontroller as one of its components. A microcontroller contains one or more CPUs (processor cores) along with memory and programmable input/output peripherals. Program memory in the form of ferroelectric RAM, NOR flash or OTP ROM is also often included on chip, as well as a small amount of RAM. Microcontrollers are designed for embedded applications, in contrast to the microprocessors used in personal computers or other general purpose applications consisting of various discrete chips.

Microcontrollers are used in automatically controlled products and devices, such as automobile engine control systems, implantable medical devices, remote controls, office machines, appliances, power tools, toys and other embedded systems. By reducing the size and cost compared to a design that uses a separate microprocessor, memory, and input/output devices, microcontrollers make it economical to digitally control even more devices and processes. Mixed signal microcontrollers are common, integrating analog components needed to control non-digital electronic systems. In the context of the internet of things, microcontrollers are an economical and popular means of data collection, sensing and actuating the physical world as edge devices.

**Motor driver.**

![](http://fr.hobbytronics.co.uk/image/cache/data/pololu/drv8833-dual-motor-driver-500x500.jpg)

A motor controller is a device or group of devices that serves to govern in some predetermined manner the performance of an electric motor.[1] A motor controller might include a manual or automatic means for starting and stopping the motor, selecting forward or reverse rotation, selecting and regulating the speed, regulating or limiting the torque, and protecting against overloads and faults.

**GPS MODULE.**

![](https://www.electronicwings.com/public/images/user_images/images/Sensor%20%26%20Modules/GPS%20Module/pin%20description.jpg)

A GPS navigation device, GPS receiver, or simply GPS is a device that is capable of receiving information from GPS satellites and then to calculate the device's geographical position. Using suitable software, the device may display the position on a map, and it may offer directions. The Global Positioning System (GPS) is a global navigation satellite system (GNSS) made up of a network of a minimum of 24, but currently 30, satellites placed into orbit by the U.S. Department of Defense.[1]

The GPS was originally developed for use by the United States military, but in the 1980s, the United States government allowed the system to be used for civilian purposes. Though the GPS satellite data is free and works anywhere in the world, the GPS device and the associated software must be bought or rented.

**IR SENSOR.**

![](https://images-na.ssl-images-amazon.com/images/I/61gbfMxD%2BrL._SX342_.jpg)

An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings. An IR sensor can measure the heat of an object as well as detects the motion.These types of sensors measures only infrared radiation, rather than emitting it that is called as a passive IR sensor.

**BLUETOOTH MODULE.**

![](https://5.imimg.com/data5/WE/LC/MY-12329929/hc-05-bluetooth-module-breakout-500x500.jpg)

An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings. An IR sensor can measure the heat of an object as well as detects the motion.These types of sensors measures only infrared radiation, rather than emitting it that is called as a passive IR sensor.


**SOME OF THE OBSTACLES **


**Gesture complexity.**

 The biggest obstacle described by researchers at Linnaeus University is the sheer complexity of physical gestures; to be effective, their recognition systems need to be able to gather and recognize thousands of tiny data points and interpret complex patterns to “understand” what movement is being attempted. Moreover, this big data-based interpretation needs to happen in real-time—especially for applications like live robotics control, or engagement in a VR-based video game. That demands not only an incredibly intelligent system, but a processor that can operate quickly.

**Accessibility.**

 Gesture recognition systems would likely be developed to accommodate a “standard” human model, such as a “standard” right human hand. How would the system accommodate somebody whose hand was missing, or who is missing a few fingers? What about left-handed people? And people with Parkinson’s disease, or who are unable to operate their hands with precision control?

**Applications.**

 For gestures to be accepted as a mainstream way to interact with robotics and virtual environments, robotics and virtual environments need to be available. Virtual reality (VR) technology has been advancing strongly for the past several years and is poised to take a big step forward in user adoption by 2020, but until those user adoption numbers are reliable, the demand for gestural systems is relatively low. Using hand movements and other physical gestures to control a two-dimensional screen, for example, would be largely ineffective.