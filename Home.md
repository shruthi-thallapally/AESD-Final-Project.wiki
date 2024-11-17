# Project Overview

The **Remote Temperature Monitoring System** is designed to provide real-time temperature data from a remote location using a Raspberry Pi 3B board and an SHT21 sensor. The system leverages a custom Buildroot-generated Linux image optimized for IoT applications. Temperature readings are transmitted to remote devices via socket-based communication, enabling continuous monitoring and potential integration with alerting systems.
<img width="485" alt="image" src="https://github.com/user-attachments/assets/377956d6-cf7f-4387-b261-5772bd8f4d5c">


## Goals and Motivation

- To create a low-cost, real-time temperature monitoring solution for remote environments.
- To leverage open-source hardware and software to provide scalable and customizable temperature monitoring capabilities.
- To improve environmental monitoring for applications in smart homes, greenhouses, or industrial facilities.

## Target Build System

- **Buildroot** will be used as the primary build system, allowing for a lightweight and customizable Linux environment optimized for real-time video processing.

## Hardware Platform

The system will be deployed on a Raspberry Pi 3B, equipped with the following:

- SHT21 Sensor: A digital temperature and humidity sensor connected via I2C interface.
- Custom Buildroot Image: Tailored to support I2C drivers, the SHT21 sensor, and socket communication.
- Networking Module: Built-in WiFi or Ethernet on Raspberry Pi 3B for remote data transmission.

## Open Source Projects Used

- **Linux I2C Subsystem**: For communication with the SHT21 sensor.
- **Linux Socket Programming**: The code from assignments, for implementing client-server communication to send real-time alerts to remote devices.

## Previously Discussed Content

This project demonstrates the following course content:
- Use of build root
- Socket Programming
- Linux File Handling

## New Content
- **I2C Sensor Data Retrieval**: Using the Raspberry Pi's I2C bus to fetch temperature and humidity data from the SHT21 sensor.
- **Remote Communication**: Implementing a server-client model for transmitting sensor data to remote systems in real-time.
- **Sensor Integration**: Configuring and initializing the SHT21 driver within the Buildroot-generated image.

## Shared Material

None

## Source Code Organization

All the code related to this will be found at [my](https://github.com/shruthi-thallapally/AESD-Final-Project.git) repo.

## Group Overview
All the work in this project will be done by me(Shruthi Thallapally)

## Schedule Page
The schedule of this project can be found [here](https://github.com/users/shruthi-thallapally/projects/1/views/4)
