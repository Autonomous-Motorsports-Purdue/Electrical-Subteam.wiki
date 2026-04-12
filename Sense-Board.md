# Sense Board

## Project Overview
The purpose of the Sense Board project is to give the cart a method of determining its orientation in space, as well as an absolute method of detecting the direction the wheels are facing. 

The project consists of a main PCB with a Pi Pico 2 as the microcontroller and a BNO055 IMU for gyroscope, accelerometer, and magnetometer capabilities. In addition, the project features a breakoff board with the AS5600 magnetic encoder to detect the absolute direction the cart's wheels are facing. 

## Contributors
- Elias Manis emanis@purdue.edu

## Project Status
Status Active

## Last Updated
2026-04-12

## Project Goals
1. IMU firmware - Complete - Firmware for getting the magnetometer, accelerometer, and gyroscope data from the BNO055 IMU sensor.
2. AS5600 firmware - Complete - Firmware for getting the absolute direction of the axis using the AS5600 magnetic encoder over I2C. The final project will utilize the AS504A magnetic encoder IC rather than the AS5600 because it has greater accuracy.
3. AS504A firmware - Not Started - Firmware for getting the absolute direction from the AS504A magnetic encoder over SPI. 
4. PCB - Design completed, needs to be ordered - PCB to hold the Pi Pico 2 and BNO055 IMU sensor. PCB design has been finalized and is awaiting fabrication.
