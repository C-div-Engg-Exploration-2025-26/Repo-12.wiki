<html>
<body>
<!--StartFragment--><html><head></head><body><h1>2. Pertinent Information regarding 3D Scanner Systems</h1><h2>GATHERING PERTINENT INFORMATION</h2><h3>Introduction</h3><p>A 3D Scanner is a system used to capture the shape and dimensions of a physical object and convert it into a digital three-dimensional model. It collects data from multiple viewpoints and combines them to generate an accurate representation of the object.</p><p>The developed prototype uses a rotating platform, vertical positioning mechanism, stepper motors, and a controller to automate the scanning process.</p><hr><h2>Coordinate Systems Used in 3D Scanning</h2><h3>Cartesian Coordinate System</h3><p>The Cartesian coordinate system represents points using X, Y, and Z axes. It is widely used in 3D scanning and modeling to define the position of objects and scanned data points in space.</p><h3>Cylindrical Coordinate System</h3><p>The cylindrical coordinate system is useful for objects that rotate about a central axis. Since the developed scanner uses a rotating platform, cylindrical coordinates help represent object positions during scanning.</p><h3>Polar Coordinate System</h3><p>Polar coordinates represent locations using distance and angular position from a reference point. This coordinate system is commonly used when capturing rotational data from the turntable.</p><hr><h2>Basic Components of the 3D Scanner</h2>
Sl. No. | Component | Description
-- | -- | --
1 | Rotating Platform | Holds and rotates the object during scanning.
2 | Stepper Motors | Provide precise rotational and vertical motion.
3 | SG90 Servo Motor | Used for positioning and alignment.
4 | Rack and Pinion Mechanism | Converts rotational motion into linear vertical motion.
5 | Controller (Arduino) | Controls motors and scanning operations.
6 | Power Supply | Provides electrical power to the system.
7 | Acrylic Frame | Supports all mechanical components.
8 | Scanner/Camera Module | Captures images or data of the object.

<hr><h2>Actuators Used</h2><h3>Stepper Motor (NEMA 17)</h3><p>Stepper motors are brushless DC motors that divide a complete rotation into equal steps. They provide accurate position control and are widely used in CNC machines, 3D printers, and scanning systems.</p><p>Advantages:</p><ul><li><p>High positioning accuracy</p></li><li><p>Repeatable motion</p></li><li><p>Easy control using microcontrollers</p></li><li><p>Suitable for rotational and linear movement</p></li></ul><p>Applications:</p><ul><li><p>Rotary scanning platform</p></li><li><p>Vertical positioning mechanism</p></li></ul><hr><h3>SG90 Servo Motor</h3><p>A servo motor is a rotary actuator that allows precise control of angular position. The SG90 servo motor is compact, lightweight, and suitable for positioning applications.</p><p>Advantages:</p><ul><li><p>Precise angle control</p></li><li><p>Low power consumption</p></li><li><p>Easy interfacing with Arduino</p></li></ul><p>Applications:</p><ul><li><p>Sensor alignment</p></li><li><p>Camera positioning</p></li></ul><hr><h2>Motor Drivers</h2><p>Motor drivers act as an interface between the controller and motors. They receive low-current control signals from the controller and supply the required current to drive the motors.</p><p>Functions:</p><ul><li><p>Motor speed control</p></li><li><p>Direction control</p></li><li><p>Current amplification</p></li><li><p>Protection of control circuitry</p></li></ul><hr><h2>Controller</h2><h3>Arduino</h3><p>The Arduino serves as the main controller of the 3D Scanner prototype. It processes commands and controls the movement of the stepper motors and servo motor.</p><p>Functions:</p><ul><li><p>Motor control</p></li><li><p>Motion sequencing</p></li><li><p>Signal processing</p></li><li><p>System coordination</p></li></ul><hr><h2>Power Supply</h2><p>A regulated DC adapter is used to provide power to the motors and controller. Proper power selection ensures smooth operation and prevents voltage fluctuations during scanning.</p><hr><h2>Working Principle of the 3D Scanner</h2><p>The object to be scanned is placed on the rotating platform. A NEMA 17 stepper motor rotates the object through predefined angles while the scanner captures data from multiple viewpoints. Simultaneously, another NEMA 17 stepper motor drives the rack-and-pinion mechanism to adjust the vertical position of the scanning assembly. The captured data is then processed to generate a complete three-dimensional model of the object.</p><hr><h2>Advantages of the Developed System</h2><ul><li><p>Low-cost 3D scanning solution.</p></li><li><p>Accurate rotational positioning.</p></li><li><p>Adjustable scanning height.</p></li><li><p>Lightweight and compact structure.</p></li><li><p>Easy fabrication using acrylic components.</p></li><li><p>Suitable for educational and prototyping applications.</p></li></ul><hr><h2>Applications of 3D Scanners</h2><ul><li><p>Reverse Engineering</p></li><li><p>Product Design</p></li><li><p>Quality Inspection</p></li><li><p>Cultural Heritage Preservation</p></li><li><p>Medical Modeling</p></li><li><p>Rapid Prototyping</p></li><li><p>Industrial Automation</p></li></ul></body></html><!--EndFragment-->
</body>
</html>


## Sources of Information

### 1. 3D Scanning Technology

Description: Overview of 3D scanning, working principles, and applications.

Source:
https://en.wikipedia.org/wiki/3D_scanning

---

### 2. Stepper Motors

Description: Working principle, construction, and applications of stepper motors used for precise positioning.

Source:
https://en.wikipedia.org/wiki/Stepper_motor

---

### 3. Servo Motors

Description: Basics of servo motors and their applications in positioning systems.

Source:
https://en.wikipedia.org/wiki/Servomotor

---

### 4. Rack and Pinion Mechanism

Description: Mechanical system used to convert rotational motion into linear motion.

Source:
https://en.wikipedia.org/wiki/Rack_and_pinion

---

### 5. Arduino Controller

Description: Information regarding Arduino microcontrollers and their applications in automation systems.

Source:
https://www.arduino.cc/en/Guide/Introduction

---

### 6. NEMA 17 Stepper Motor

Description: Specifications and characteristics of NEMA 17 stepper motors.

Source:
https://components101.com/motors/nema17-stepper-motor

---

### 7. Coordinate Systems in 3D Modeling

Description: Understanding Cartesian and cylindrical coordinate systems used in 3D scanning and modeling.

Source:
https://en.wikipedia.org/wiki/Cartesian_coordinate_system

Source:
https://en.wikipedia.org/wiki/Cylindrical_coordinate_system

---

### 8. Reverse Engineering Using 3D Scanning

Description: Applications of 3D scanning in product design and reverse engineering.

Source:
https://www.autodesk.com/solutions/reverse-engineering

