# Project Overview

The **Smart Farm Security and Animal Detection System** is designed to enhance farm security by detecting and tracking animal movement within farm premises. The system uses a Raspberry Pi 3B for real-time video processing and socket-based communication for sending alerts to remote devices.
<img width="509" alt="image" src="https://github.com/user-attachments/assets/9cbab3e4-ef86-4cd6-ad8c-dc153c264e15">


## Goals and Motivation

- To develop a real-time monitoring system that can detect animal presence within specified zones on a farm.
- To improve farm security by alerting users to potential intrusions by animals or wildlife that could harm crops or livestock.
- To build a cost-effective, scalable solution leveraging open-source software and hardware components.

## Target Build System

- **Buildroot** will be used as the primary build system, allowing for a lightweight and customizable Linux environment optimized for real-time video processing.

## Hardware Platform

- The system will be implemented on a **Raspberry Pi 3B**, equipped with a camera module for continuous video capture.
- Additional hardware details:
  - Raspberry Pi 3B board and compatible camera module from e-store.
  - Custom Buildroot image tailored to the requirements of video processing and network communication.

## Open Source Projects Used

- **OpenCV**: For animal detection and image processing. The project will utilize OpenCV for tasks such as motion detection, contour detection, and background subtraction.
- **Linux Socket Programming**: For implementing client-server communication to send real-time alerts to remote devices.

## Previously Discussed Content

This project demonstrates the following course content:
- Use of build root
- Socket Programming
- Linux File Handling

## New Content
- **Live feed capture**: Getting the video input from the webcam.[reference](https://github.com/shruthi-thallapally/Computer-Vision-Project-Real-time-Continuous-Transformation-Analysis-.git)
- **Motion Detection**:Detecting the motion from the live feed. [reference](https://www.instructables.com/Raspberry-Pi-Motion-Detection-Security-Camera/) 
- **Animal Detection Algorithms**: Utilizing OpenCV, the system will implement algorithms for detecting animals and filtering out non-relevant movements. [reference](https://www.hackster.io/eric_tang2017/wild-animal-detecting-and-monitoring-043da5)


## Shared Material

This project extends work from the previous semester(ECEN 5623), which involved implementing a comprehensive suite of image transformation algorithms to process video frames in real-time using OpenCV.

## Source Code Organization

All the code related to this will be found at [my](https://github.com/shruthi-thallapally/AESD-Final-Project.git) repo.

## Group Overview
All the work in this project will be done by me(Shruthi Thallapally)

## Schedule Page
The schedule of this project can be found [here](https://github.com/users/shruthi-thallapally/projects/1/views/4)
