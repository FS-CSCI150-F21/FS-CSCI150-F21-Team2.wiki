# **Smrt Grdyn | AI-Powered Garden Management System**

## 1. **Introduction**
 Smrt Grdyn is an AI-powered Garden Management System that allows users to monitor the status of their garden at anytime from anywhere. This section is intended to give the reader a general idea of this product and its features, philosophy, and overall design. 

### 1.1 **Purpose**
  This documentation is intended to give the reader a stronger understanding of the product, its components, uses, and limitations. Included in this document should be general design specifications that denote all the interconnected components, as well as more specialized design documents that pertain to each of the components included. The reader will also be able to find guides on how to use set up, and use this system, and how to understand the product's User Interface.
   This is document is not intended to be used as a construction or de-construction reference for the system as a whole and is not a guide on how to make un-approved modifications to the product. Any and all modifications to the system will be done at the user's own risk.

   ### 1.2 **Scope**
  This product is intended for use as a personal Garden management system. The term "personal" here refers to a small garden that would be found in a private residence. This product currently does not provide support for industrial agriculture requirements. Services provided by this product include Intrusion Detection, Soil Humidity Status Monitoring, Soil PH Status Monitoring, Watering Management. The service titled "Intrusion Detection" refers to this product's ability to determine whether an invasive species, colloquially known as "weeds", or small mammals such as squires or rabbits are detected, and promptly notify the end-user or client.

   The monitoring services denote the product's ability to retrieve metrics from the garden via physical sensors (i.e. water flow, water on/off, temperature), and relay that information to the client upon request. The cornerstone of this product is the Water Management service, as this feature can be automated. The Water Management feature works in conjunction with the Soil Humidity Sensor to ensure the soil maintains appropriate moisture to encourage effective plant growth. All of these services will be explained and illustrated in this document.

   ### 1.3 **Overview**
   The rest of this document will contain apt descriptions of the key features of the product as well as the requirements that went into designing the system. In the following sections, a mix of technical and non-technical explanations and descriptions of the product, and its various components will be provided. This document is to serve as a reference to the developers of the product as well as a general reference document to the client or user of the product. 

For developers of this product, it is recommended to start with Section 2.3 to achieve a base understanding of the product as a whole, and continue on to section 3 which contains more technical descriptions of the various components. Users or Clients that which to deepen their understanding of how to use and understand this product are encouraged to read section 2.2 "Users". For those willing to challenge themselves to understand the product as a whole they are also encouraged to read section 2.3 "Design and Implementation Constraints".

## 2. **Description**

   ### 2.1 Product Components
   * **Hardware Components**

This project uses an Embedded Linux-enabled board with built-in wifi and Bluetooth. This will serve as the brains of the operation to interface with sensors to collect data. The board of choice is powerful for its price but can be limited in its own capacity. One of these limitations is the lack of an on-board ADC (analog to digital converter). Some of the sensors will require an Analog Input on the board like the water flow meter. To accomplish this, an additional ADC IC Chip like the ADS1115 will be used by connecting it to the I2C bus on the board. The I2C bus can also be used to expand the digital IO of the board. Depending on how many sensors are integrated with the system, it might be a requirement.

Here is a list of components:

      * RASPBERRY PI ZERO W BCM2835
      * 5MP RASPBERRY PI CAMERA
      * PLASTIC WATER SOLENOID VALVE 
      * TRANSISTOR NPN DARL 60V 5A TO-220
      * DIODE GEN PURP 50V 1A DO41
      * WATER FLOW SENSOR YF-B3
      * IC ADC 10BIT SAR 16SOIC
      * DIODE GEN PURP 50V 1A DO41
      * Blank Distribution Tubing Watering Drip Kit
      * MCP23017 I2C 16 IO Expander
      * DS18B20 Temperature Sensor
      * Capacitive Soil Moisture Sensor Module

   ### 2.2 Users
The users envisioned for this project will be people who have a smaller garden in their backyard who want to take care of and have that garden but may not have the time to or the ability to dedicate time to the garden's maintenance, such as watering.
   ### 2.3 Design and Implementation Constraints

#### Software Limitations

   * Due to the low-power nature of the Raspberry Pi, the software will have to be designed to work efficiently and not take up too many resources. Certain features that use image processing, such as animal detection and weed detection, are going to use much more processing power than more basic features such as automatic watering and sensor conditions monitoring. This means that real-time monitoring of the garden must be done on small portions of the video feed instead of the entire video feed to ensure there are ample resources for other features to run.

#### Hardware Limitations

   * The Raspberry Pi Zero W does not have a built-in Analog to Digital Converters (ADC). This means that an additional IC Chip will be required to be integrated into the system through the I2C bus. The Raspberry Pi also is limited with the I2C bus, so it requires an additional setup step to enable I2C on the Raspberry Pi. The sensors that depend on an analog input at the controller are a temperature sensor, soil moisture sensor, and flow meter sensor. 
   * The controller also only has a limited amount of Digital Inputs/Outputs. Depending on the required Digital Inputs and Outputs required, an additional IO expander will have to be added to the I2C bus.

With these limitations, the scalability of a single controller is limited in size.


#### Other Limitations

* Since the entirety of this project revolves around being able to interact with the Raspberry Pi over the internet, the garden must have access to the internet to be remotely controlled. This imposes a limitation on the location of the device as it must have access through the internet by way of the wireless access point or 4G LTE connectivity.


### 2.4 Assumptions and Dependencies

   * The sensors and hardware we intend to use won't change
   * Hardware works well with out system
   * The garden being used will be small
   * Garden environment wont cause hardware damage
   * Front end will rely on database for user interface display
   * Wifi will be available
   * Database relies on the hardware for information
   * Hardware works well with out system
   * All of our separate hardware components will work properly

## 3. Requirements

   ### 3.1 User Interface
The user interface will consist of an existing login page with a simple username and password layout. Following the users login they will be presented with a page showing the most recent information received from the databases sorted into the categories of water usage, humidity, temperature and ph all separated into graphs that will display the data for the day as it progresses. An additional tab will be available to display a history of up to a few months for each category.
   ### 3.2 Physical Devices for Monitoring

An embedded Linux system (Raspberry Pi Zero W) will be used to control several IO (inputs and outputs) of the system to either collect data using sensors for our database or control the water valve for watering. The following is a list of the sensor suite used for the project:

   * Temperature Sensor

This specific sensor uses a one-wire data transmission model which the Raspberry Pi supports. Once the Raspberry Pi collects the temperature information, it will serve it up to the database on the server. This information should be gathered in a preset, but modifiable period. If the user would like to see this information, a new request to the physical system should be made to collect the most recent information (for all data). 

Note: A temperature sensor is being used over pulling the weather information from the internet because the temperature sensor will be more accurate for the location of the garden.

   * Capacitive Soil Moisture Sensor

A capacitive soil moisture sensor was chosen over a resistive one for this project because it is a lot more durable. A resistive sensor measures the resistance between two exposed probes which allows for corrosion and oxidation. A capacitive sensor, on the other hand, measures the change in capacitance, meaning it depends on a dielectric material in between two conducting plates. Those two plates can be thought of as a protective layer for the material inside. 

This information is collected through an analog input on the Raspberry Pi's added ADC which is then translated by the Raspberry Pi using a specific library for proper data collection. Delivery of the data should be treated similarly to that of the temperature sensor.

   * Water Flow Meter

This is a hall-effect sensor and is another analog device that will send information about how fast the water is going through the water lines. For this application, we are checking the speed and making sure it is under some threshold. If the water flow is too fast, it is likely because a sprinkler head is broken or there is a broken water line. Data will be collected in a similar manner as the soil moisture sensor.

This system should be able to display as close as possible to real-time water flow when requested by the user at the front end.



   ### 3.3 Notifications
3.3 Notifications

There are various issues the user gets notified about. Notifications of this version will appear on the User Interface after the user logs in. Future plans include push notifications to the Users mobile device as well. 
Notifications Include:

    Water being turned On/Off
    Possible Water Leak Detected
    Small Mammal Intrusion Detection
    Weed Detection Notifications

Water Turned On/Off

This system is designed to determine when the garden needs to be watered, and will turn the water on or off depending on need. The need is to be determined by the Soil Moisture detection values. The User only receives this notification when the Solenoid controlling the water value is turned On or Off.

Water Leak

The notification for this issue is sent out if a number of conditions exist. Under ideal conditions, the data from the water flow sensor is consistent and unchanging, unless the water is turned On/Off. If the Solenoid is turned off, and it is detected that the flow of water has not stopped, or has reached the minimum value can indicate a leak somewhere in the water lines. Alternatively, if the soil moisture is detected to be rising while the water is off, this could also be an indication of a leak. For this case, it will also use a weather service API to determine whether it is currently raining or not.

Small Mammal Intrusion/Weed Detection

Using openCV on the raspberry pi controller, this system is able to detect potential weed growth, and small mammals such as rabbits and squirrels. For weeds, this is determined by openCV processing images and detecting change in “unauthorized” areas. An “Authorized area” denotes  a section of the garden that plants are expected to grow, and any detected slow changes over time are acceptable. Growth outside of the areas may be due to weeds, spread seeds, or a number of other factors which will result in a notification sent to the user. Small mammal detection works in a similar fashion, but the change in images detected will exceed a determined threshold. Since plants grow slowly, this “excessive” change would indicate a foreign body, and this too will result in a notification sent to the user.

All notifications are sent to the user via their “portal” or homepage when they log in, future plans include push notifications to the users mobile device.

   ### 3.4 Automatic Watering

A solenoid valve will be used to open and close a way for water to travel through the water lines. Instead of using a sensor to detect weather the garden is currently watering, the solenoid will be used to determine what is sent to the server. If the solenoid is closed, then the watering is off and vice versa. To add some safeguards to the system, the water flow meters will be used in series with the solenoid valves. If the flow meters are detecting the flow of water in the lines but the solenoid valve is registering as off or closed, then something must be wrong in the system. This could mean a break in the waterline, a bad solenoid, or a reverse in polarity for the valves. If this is the case, a notification should be sent out to the user admin(s) requesting them to fix the issue as soon as possible.



   ### 3.5 Animal Detection

A camera will be used in combination with computer vision technologies such as OpenCV to recognize any animals that are present in the garden. If an animal is detected in the garden then the user will get an optional push notification alerting them of such, along with a picture of the detected animal. This will allow the user to protect their garden from local wildlife that may eat their plants. An automated system will also be available which makes noise when an animal is detected in an attempt to scare them off.

   ### 3.6 Weed Detection

A camera will be used in combination with computer vision technologies such as OpenCV to recognize any weeds that are growing in the garden. This weed detection will be able to distinguish between the desired plants and weeds in the garden and alert the user of any suspected weeds.

   ### 3.7 Database
The database uses three SQL tables to store data collected from the various hardware sensors as well as user data. The user table consists of usernames and passwords, the garden ownership table contains usernames (which references the user table) as well as a garden id associated with that user, and the garden table contains the garden id, the date/time of the recording, and a reading from each of the physical sensors discussed in 3.2. An example of each of the tables are shown below:

Username | Password
---|---
gardenUser1 | 1234
GreenFinger123 | 1111

Username | Garden_ID
--- | ---
gardenUser1 | 1
gardenUser1 | 3
GreenFinger123 | 2

Garden_ID | Date/Time | Water Flow | pH | Soil Moisture | Temperature | Image
---|---|---|---|---|---|---
1 | 010520211500 | 0 | 7 | 15 | 95 | 1/img1.jpg
1 | 010520211530 | 10 | 7 | 16 | 92 | 1/img2.jpg
3 | 010520211530 | 0 | 7 | 13 | 92 | 3/img1.jpg
2 | 010520211500 | 10 | 7 | 14 | 94| 2/img1.jpg

Each user has a unique user name that serves as the primary key for that table. This same value is then used in the garden ownership table to associate it with garden(s). Each user can show up many times in the garden ownership table, showing that they own multiple gardens. The garden has a similar unique identifier, the garden id, which is a numerical value assigned to each garden. This alone is not enough to distinguish each row, however, since each garden will have many readings. This means that for the garden data table, each row will have a key consisting of the garden id and the date/time of the reading. In other words, the garden ids are used in conjunction with a date and time to look up various recorded sensor data for a specific garden.
