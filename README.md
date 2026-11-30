# Smart Door Lock with Face Recognition using ESP32-CAM

*Undergraduate Thesis (TCC) – Eduardo Carvalho Bastos*  
*Electrical Engineering – Federal Institute of Education, Science and Technology of São Paulo (IFSP)*  
*Sertãozinho Campus – São Paulo, Brazil*

## Overview

This repository contains the source code developed as part of the undergraduate thesis (Trabalho de Conclusão de Curso – TCC) of *Eduardo Carvalho Bastos*, a student of the Electrical Engineering program at the Federal Institute of Education, Science and Technology of São Paulo (IFSP), Sertãozinho Campus, Brazil.

The project presents the development of a low-cost smart door lock system based on facial recognition using the ESP32-CAM module.

The system combines computer vision, embedded programming, and electronic access control to provide an alternative to conventional door locks. The ESP32-CAM captures images of the user's face and performs face detection and recognition using the face detection and recognition components included in the ESP32 camera firmware.

When an authorized face is recognized, the system activates a relay module to control a 12 V solenoid lock, allowing the door to be unlocked for a predefined period. If the face is not recognized, access remains denied.

The firmware was developed in C/C++ using the Arduino IDE and is based on the CameraWebServer example and this code: https://www.viralsciencecreativity.com/post/esp32-cam-face-detection-door-lock-system, the original camera code can be found in the link, and was modified to implement the smart door lock functionality as needed.

## Features

- Face detection and recognition using ESP32 face recognition components
- Image capture using the OV2640 camera
- Face enrollment and recognition
- Access control based on facial recognition
- Relay-based control of a solenoid lock
- Visual indication of access status using LEDs
- Web interface for camera access and face recognition configuration
- Low-cost hardware implementation
- Embedded firmware developed for ESP32-CAM

## Hardware

The prototype uses the following components:

| Component | Description |
|---|---|
| ESP32-CAM | Main embedded platform |
| OV2640 | Camera sensor |
| ESP32-CAM-MB | USB-to-serial programming board |
| Relay module | 5 V, single-channel relay |
| Solenoid lock | 12 V electronic lock |
| LM7805 | Voltage regulator for 5 V supply |
| LEDs | Visual indication of access status |
| Resistors | Current limiting and circuit components |
| Power supply | 12 V DC |
| capacitor | 1000uF |

## Software and Technologies

- C/C++
- Arduino IDE
- ESP32 Arduino Core
- ESP32 camera driver
- Face detection and recognition components
- CameraWebServer
- Embedded systems
- Computer vision
- Wi-Fi communication

## Repository Structure

The repository contains the following source files:

text
smart-door-lock-esp32cam/
├── README.md
├── CameraFaceRecognitionDoorLock.ino
├── app_httpd.cpp
├── camera_index.h
└── camera_pins.h


### File Description

| File | Description |
|---|---|
| CameraFaceRecognitionDoorLock.ino | Main firmware. Initializes the camera, configures GPIOs, connects to Wi-Fi, starts the camera server, and controls the relay and LEDs. |
| app_httpd.cpp | Implements the HTTP camera server, video streaming, face detection, face recognition, and face enrollment functionality. |
| camera_index.h | Contains the embedded HTML interface served by the ESP32-CAM. |
| camera_pins.h | Defines the camera GPIO pin configuration for supported camera models, including the AI-Thinker ESP32-CAM. |

## System Operation

The system operates according to the following sequence:

1. The ESP32-CAM initializes the OV2640 camera.
2. The device connects to the configured Wi-Fi network.
3. The camera web server is started.
4. The user accesses the web interface through the IP address displayed in the Serial Monitor.
5. Face detection and recognition can be enabled through the camera interface.
6. During face enrollment, the system captures facial samples and registers the face.
7. When a registered face is recognized, the firmware sets the access authorization flag.
8. The main loop activates the relay and the blue LED.
9. The solenoid lock is released for approximately five seconds.
10. After the unlocking interval, the relay is deactivated, the blue LED is turned off, and the red LED is turned on.

If the face is not recognized, the system remains locked.

## Access Control and GPIO Configuration

The firmware uses the following GPIO signals:

| GPIO | Function |
|---|---|
| GPIO 13 | Red LED – access denied / locked |
| GPIO 12 | Blue LED – authorized access / unlocked |

The relay is activated when a registered face is recognized. The unlocking interval is defined in the firmware by the interval variable, currently set to 5000 milliseconds.

The relay controls the 12 V solenoid lock through its switching contacts.

## Installation and Setup

### Requirements

- Arduino IDE
- ESP32 Arduino Core
- ESP32-CAM AI-Thinker board
- OV2640 camera
- ESP32-CAM-MB or compatible USB-to-serial programming interface

### Arduino IDE Configuration

1. Install the Arduino IDE.
2. Install and configure the ESP32 board support package.
3. Select the appropriate ESP32-CAM board.
4. Place all source files in the same Arduino sketch folder.
5. Open CameraFaceRecognitionDoorLock.ino.
6. Configure the Wi-Fi credentials in the source code.
7. Compile and upload the firmware to the ESP32-CAM.

### Wi-Fi Configuration

Before uploading the firmware, configure the network credentials in the main source file:

cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";


Replace the placeholder values with the credentials of the Wi-Fi network to which the ESP32-CAM will connect.

### Accessing the Camera Interface

After uploading the firmware:

1. Open the Serial Monitor.
2. Set the baud rate to 115200.
3. Wait for the ESP32-CAM to connect to the Wi-Fi network.
4. Copy the IP address displayed in the Serial Monitor.
5. Open the IP address in a web browser.

The camera interface provides access to the video stream and face detection and recognition controls.

## Face Enrollment

The system supports face enrollment through the camera web interface.

During enrollment, the camera captures facial samples and registers the corresponding face ID for recognition.

The current implementation stores the face recognition data in the device's memory. Face registrations may be lost when the device is restarted or loses power.

## Disclaimer

This project is a prototype developed for educational and research purposes as part of an undergraduate thesis.

It should not be considered a certified security system.

The reliability of facial recognition depends on lighting conditions, camera positioning, image quality, and the limitations of the recognition algorithm.

Proper electrical protection and safe power supply design are required when assembling the hardware.

## Academic Project

*Student:* Eduardo Carvalho Bastos  
*Degree Program:* Electrical Engineering  
*Institution:* Federal Institute of Education, Science and Technology of São Paulo (IFSP)  
*Campus:* Sertãozinho  
*Location:* São Paulo, Brazil  

## License

The original camera server source code includes licensing information from Espressif Systems.

The original camera code is available here: https://www.youtube.com/watch?v=_VOmfJ4x-Fg&t=47s or https://www.viralsciencecreativity.com/post/esp32-cam-face-detection-door-lock-system 

The license for the complete project should be defined by the repository author. Please check the licensing terms of the ESP32 camera components and any third-party code included in this project before redistributing the firmware.
