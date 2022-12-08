Welcome to the ece4180finalprojectsmartthermostat.github.io wiki!

This is the Project information for our Smart Thermostat project.

Here is a link to our original video: [Video](https://youtu.be/oKFxgwFuwjk)

Here is a link to our new video that shows our project actuating a fan: https://www.youtube.com/watch?v=iH2fa_qoqYc

Here is a link to our code: [Code](https://github.com/ece4180finalprojectsmartthermostat/ece4180finalprojectsmartthermostat.github.io)

Here is a link to our original website: https://ece4180finalprojectsmartthermostat.github.io/home.html


Group members (and our sections): Prerna Sarkar(A), Jacob A Sussman(B), Aishwarya Shashikumar(A)

# Smart Thermostat

A Thermostat that displays Temperature, Pressure and Humidity measurements and allows the user to set the desired temperature using their smartphone. There are several different modes the Thermostat can be in: 
1. The temperature can be displayed in either degC or degF mode.
2. The temperature, pressure and humidity measurements can either display current readings or average readings.
3.  Depending on the desired temperature the Thermostat can either be in heating or cooling mode. 
4. The thermostat can be also be set to a mode that allows a user to change the current temperature via bluetooth.

# Hardware Used

●	Mbed LPC1768

●	uLCD-144G2 – LCD for Display

●	BME280 – Temperature, Pressure, Humidity sensor

●	Bluetooth module 

●	2 Pushbuttons – to change units and to see rolling average of values

●	RGB Led – to show status (Heating(Red)/Cooling(Blue))

●	Speaker

●	Jumper wires

●	Breadboard

●	Power Switch

●	Fan


# Software Implementation

●	Thread 1(Main): Display values from Temperature, Pressure, Humidity sensor, based on set temp, display whether Heating or Cooling (along with speaker beep)

●	Thread 2: Display the Desired Temp

●	Thread 3: mbed's LED (heartbeat)

●	Thread 4: Read bluetooth control commands – Set Mode/Desired Temp values

●	PushButton interrupts

# Device Pinouts

![](https://static.wixstatic.com/media/c8da49_0c1d3b6ea99640519ac2c4a6c92d0ed8~mv2.png/v1/fill/w_323,h_750,al_c,q_85,enc_auto/c8da49_0c1d3b6ea99640519ac2c4a6c92d0ed8~mv2.png)

![](https://static.wixstatic.com/media/c8da49_4a6154b805f44e2694a0da3dfc19200d~mv2.png/v1/fill/w_546,h_717,al_c,q_90,enc_auto/c8da49_4a6154b805f44e2694a0da3dfc19200d~mv2.png)


# Summary of Results

●	We successfully created an embedded Thermostat demo with multiple modes and capabilities.

●	Possible Future Work for this project would be to actually integrate the heating and cooling functions into real-world heating and cooling devices in a home.




