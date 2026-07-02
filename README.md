#  Arduino-Based Quadruped Robo Dog

An Arduino-powered quadruped robot designed to mimic basic canine movements and intelligent interaction. The robot utilizes multiple high-torque servos, inertial sensing, and camera-based object detection to achieve stable locomotion and environmental awareness.

##  Features

* Quadruped locomotion with 12 DOF
* Sitting, standing, and crawling motions
* Real-time posture sensing using MPU6050
* Camera-based object detection
* Servo calibration and smooth gait transitions
* Modular firmware architecture for future expansion
* Designed for AI and ROS2 integration

## Hardware Components

| Component                       | Quantity |
| ------------------------------- | -------- |
| Arduino Mega 2560               | 1        |
| MG995 Servo Motors              | 12       |
| MPU6050 IMU Sensor              | 1        |
| Camera Module                   | 1        |
| External Power Supply           | 1        |
| Servo Driver (optional PCA9685) | 1        |

##  Project Structure

```text
Arduino-Based-Quadruped-RoboDog/
│
├── BANKAI_150525.ino
├── config.h
├── functions.h
├── README.md
└── images/
```

##  Capabilities

* Sit
* Stand
* Crawl
* Maintain balance
* Detect nearby objects
* Execute predefined movement sequences

##  Software Stack

* Arduino IDE
* Embedded C/C++
* MPU6050 Library
* Servo Library
* Computer Vision
* Robotics Algorithms

##  Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Arduino-Based-Quadruped-RoboDog.git
```

Open the `.ino` file in Arduino IDE.

Install the required libraries:

* Servo
* MPU6050
* Wire

Upload the firmware to the Arduino Mega.

## Future Enhancements

* ROS2 integration
* Inverse Kinematics
* Autonomous navigation
* Gesture control
* AI-based object recognition
* Wireless control via Wi-Fi or Bluetooth

##  Author

**Sunam Jana**

ECE Student • Robotics • IoT • Embedded Systems • ROS2

## 📜 License

This project is intended for educational and research purposes.
