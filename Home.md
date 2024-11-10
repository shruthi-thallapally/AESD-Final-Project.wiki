# Project Overview

The **Smart Farm Security and Animal Detection System** is designed to enhance farm security by detecting and tracking animal movement within farm premises. The system uses a Raspberry Pi 3B for real-time video processing and socket-based communication for sending alerts to remote devices.

## Goals and Motivation

- To develop a real-time monitoring system that can detect animal presence within specified zones on a farm.
- To improve farm security by alerting users to potential intrusions by animals or wildlife that could harm crops or livestock.
- To build a cost-effective and scalable solution that leverages open-source software and hardware components.

## Target Build System

- **Buildroot** will be used as the primary build system, allowing for a lightweight and customizable Linux environment optimized for real-time video processing.

## Hardware Platform

- The system will be implemented on a **Raspberry Pi 3B**, equipped with a camera module for continuous video capture.
- Additional hardware details:
  - Self-sourced Raspberry Pi 3B board and compatible camera module.
  - Custom Buildroot image tailored to the requirements of video processing and network communication.

## Open Source Projects Used

- **OpenCV**: For animal detection and image processing. The project will utilize OpenCV for tasks such as motion detection, contour detection, and background subtraction.
- **Linux Socket Programming**: For implementing client-server communication to send real-time alerts to remote devices.

## Previously Discussed Content

- The project will build on concepts from previous assignments, including socket programming and custom kernel builds with Buildroot.
- Techniques like multithreading and scheduling policies (e.g., **SCHED_FIFO**) will be revisited for optimizing frame processing in real-time.

## New Content

- **Animal Detection Algorithms**: Utilizing OpenCV, the system will implement algorithms for detecting animals and filtering out non-relevant movements.
- **Real-time Communication**: A socket-based alert system will be developed to notify users immediately of animal presence, with the option to send images or video snippets of detected movement.
- **IoT Integration** (Optional): The system may be expanded to integrate with IoT platforms for remote data logging and analysis.

## Shared Material

- The Buildroot configuration and application code will be hosted in a GitHub repository at `[repository-link]`.
- The final documentation and source code will be shared as part of the repository.

## Source Code Organization

- The source code will be organized into distinct modules:
  - **Video Processing**: For handling frame capture and animal detection.
  - **Networking**: For managing socket communication and alert dispatch.
  - **Configuration Files**: For Buildroot and OpenCV setup.

