# **Smrt Grdyn | Garden Management System**

## Group Members 
| Team Member | Role |
---|---
| Ryan Anderson | Team Lead, Back-end |
| Jose Torres | Embedded Systems |
| Noah Anderson | Database Schema Engineer, Back-end |
| Clay Freitas| Front-end |
| Jacob Whitlow | AI/ML, Embedded Systems |

## 1. **Introduction**
 Smrt Grdyn is a Personal Gardening Management System that allows users to remotely track the status of their garden. 

### 1.1 **Purpose**
  The purpose of this document is to provide a clear description of this system and its components. It will address the physical and logical components of the system, and their respective constraints. This is intended to give User’s of the system a more in depth understanding of the product, and to provide developers a reference to the systems general structure.

   ### 1.2 **Scope**
  Smrt Grdyn is designed to help Users monitor the status of their garden at any time from anywhere, and manage their water usage. Many places have a limited amount of water they can receive and use, this system was designed with that in mind. Agriculture is a huge part of Central Californian culture, and many people have, and tend to their own gardens. This system seeks to aid users with management of their gardens, by not only providing them with crucial information, but also to efficiently manage their water usage. 

   ### 1.3 **Overview**
  This document will serve as a guide for Clients (Professor) and Developers (the squad) in understanding what this product offers to users. It will discern all of the separate but interrelated functionalities, and provide a roadmap for developers to follow while building and/or maintaining the system.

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
The user interface will consist of an existing login page with a simple username and password layout. Following the users login they will be presented with a page showing the most recent information received from the databases sorted into the categories of water usage, humidity and temperature all separated into graphs that will display the data for the day as it progresses. An additional tab will be available to display a history of up to a few months for each category.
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

A solenoid valve will be used to open and close a way for water to travel through the water lines. To add some safeguards to the system, the water flow meters will be used in series with the solenoid valves. If the flow meters are detecting the flow of water in the lines but the solenoid valve is registering as off or closed, then something must be wrong in the system. This could mean a break in the waterline, a bad solenoid, or a reverse in polarity for the valves. If this is the case, a notification should be sent out to the user admin(s) requesting them to fix the issue as soon as possible.



   ### 3.5 Animal Detection

A camera will be used in combination with computer vision technologies such as OpenCV to recognize any animals that are present in the garden. If an animal is detected in the garden then the user will get an optional push notification alerting them of such, along with a picture of the detected animal. This will allow the user to protect their garden from local wildlife that may eat their plants. An automated system will also be available which makes noise when an animal is detected in an attempt to scare them off.

   ### 3.6 Weed Detection

A camera will be used in combination with computer vision technologies such as OpenCV to recognize any weeds that are growing in the garden. This weed detection will be able to distinguish between the desired plants and weeds in the garden and alert the user of any suspected weeds.

   ### 3.7 Database
The database uses five SQL tables to store data collected from the various hardware sensors as well as user data. These tables are titled as follows: user_information, connection_information, sensor_data, garden_images, and registration_request. These are illustrated below.

**user_information**
username | salt | hashed_password | default garden
---|---|---|---
gardenUser1 | dfv08fv0a8jfvja | 1234 | 1
GreenFinger123 | ausdgap89g0as | 1111 | 2
  
This table contains the Unique username, generated salt, hashed password, and default garden of the user. When the user registers an account, they submit must submit a Unique username, and a plain-text password. Those two values are then passed to the server, and it is then the servers job to generate a salt and hashed password using this information. A 'salt' is a user-specific generated string that gets attached to the password, before the password is hashed. Once the server has generated the salt and hashed password, the username, salt, and hashed password are then saved to this table. When the user logs in the default garden (if one exists) will be automatically selected.


**connection_information**
username | garden_id | host | port | garden_name
--- | --- | --- | --- | ---
gardenUser1 | 1 | 127.3.14.4 | 69 | my garden
gardenUser1 | 3 | 10.1.1.197 | 44 | tomatoes
GreenFinger123 | 2 | 168.12.1.22 | 80 | my garden
  
For the server to connect to the raspberry pi, it needs its ip address and the port number it receives information through. The fields host and port, respectively, store these values. Host is a String or VarChar type that will contain the host name, ie the public ip address, of the raspberry pi. Port is a numerical value Int, that will store the port number the the raspberry pi listens for.
The garden_id field will store a UUID, which is a 128-bit Universally Unique Identifier that is generated by the server upon garden registration.
The username field will contain a String or VarChar value that represents the unique username the user registered their account with. The garden name represents a user defined name for their garden that is not necessarily unique, and is used when displaying the garden information to the user or when selecting a garden to view on the webpage. 


**sensor_data**
garden_id | timestamp | water_flow | humidity | soil_moisture | temperature | water_active 
---|---|---|---|---|--- | ---
1 | 010520211500 | 0 | 34 | 15 | 95 | false
1 | 010520211530 | 10 | 35 | 16 | 92 | true
3 | 010520211530 | 0 | 30 | 13 | 92 | false
2 | 010520211500 | 10 | 37 | 14 | 94 | false
  
The sensor_data table is the cornerstone of the database. This table stores all the data that is read from the physical sensor suite. The primary key for this table is the garden_id, which stated above is a UUID type. However, due to the feature to search a time range for data, a composite key consisting of the primary key and timestamp will be used to identify entries. The timestamp will be a SQL TIMESTAMP value, which will denote the time the readings were taken. The water_flow field will store a DOUBLE that denotes the amount of water that is used per unit of time e.g. liters per second. The ph_balance will store an INT that denotes the acidity of the soil, using the standard pH scale. The soil moisture field will be a DOUBLE type that will reflect how wet or dry the soil is. The temperature field will also be a DOUBLE type that denotes the local ambient temperature of the garden in Celsius. Lastly the water_active field will be a BOOLEAN type that denotes whether the water is on or off at the time of the reading.  
  

**garden_images**
garden_id | timestamp | image_path
---|---|---
1 | 010520211500 | 1/img1.jpg
1 | 010520211530 | 1/img2.jpg
3 | 010520211630 | 3/img1.jpg  
  
This table uses the same data type for the garden_id and timestamp that the sensor_data table uses. The image_path field will be a VARCHAR type that denotes the relative file path to an image captured by the animal detection system. This table uses the garden_id as the primary key, and the timestamp for creating a composite key. This table also retains a foreign key relation through the garden_id field.

**registration_request**
registration_id | username | garden_id
--- | --- | ---
sd80sm90m | greenfinger | 1
00sks91 | johnSmith | 4  
  
This table is designed for user when a user wished to register a garden with their account. The unique registration_id created by the registration request is saved in the registration_id field, and will be a VARCHAR type. The username and garden_id fields are the same type as in the tables above. This table uses a foreign key relation through the garden_id field. Data in this table will be dropped after a set period of time, around 5 minutes. 

This schema uses foreign key relations that are based on some combination of username and garden_id. Because of this, users are restricted to registering with unique usernames. When a table contains the field 'garden_id', that field shall contain a UUID or Universally Unique Identifier. This identifier is a 128-bit unique identifier that is generated by the server. 
These foreign key relations allow users to have multiple gardens registered to them, and to allow multiple users to be connected to a single garden.

**notification_information**
garden_id | timestamp | notification_type
---|---|---
2 | 20150328233327 |  animal
1 | 20210913030334 |  water_leak

  The notification_information table contains information for a notification, including which garden it is for, the time the notification triggered, and the type of notification. The garden_id is a foreign key referencing the connection information table. The timestamp is another component of the primary key of each row, and functions the same as the timestamp in the sensor_data table. The notification_type is an enumerated string that describes the type of notification, which is either animal or water_leak, both of which are triggered by the sensor suite. The garden_id and notification_type will be stored as a VARCHAR and the timestamp will be stored as a timestamp data type.


![Entity Relation Diagram](https://drive.google.com/uc?export=view&id=1GYyoHwUPj-d8ZUacR04A5j0KD2jAdpj1)

## 4. **Non-Functional Requirements**
   ### 4.1 Performance Requirements
The main performance goals concern the response time when communicating between subsystems. Firstly, there is the communication stemming from the user interacting with the web page. The response time for any user request should not exceed 1 minute. These user requests include requests to display data, to take a data snapshot, to modify user attributes, and to add a new garden. In order to achieve this each connection between subsystems will need to meet performance goals. The response time for the server contacting the sensor suite through the raspberry pi should not exceed 30 seconds. Any query or push to the database from the server should not take longer than 10 seconds. Secondly, the entire system should not be unavailable for extended periods. Specifically, any portion of the online system should not be inaccessible for longer than 1 consecutive hour, and total downtime should not exceed 20 hours in any calendar month.
   ### 4.2 Safety and Security Requirements
The main focus of safety and security requirements are with password confidentiality and data integrity. Password data will be secured through a hashing and salting process. Concretely, salts will be added to a password and then it will be passed through the Bcrypt algorithm before being stored in the database. Passwords will not be stored in any other form throughout the system, meaning that plain text passwords can not be exposed through other data security flaws. Passwords will be further protected by constraints on the users passwords. Specifically, passwords must contain at least 8 characters, with at least one uppercase letter, one lower case letter, one symbol, and one number. This makes potential user passwords sufficiently complicated enough to deter brute force attacks.

The system will ensure data integrity through database constraints, as well as other protective measures. First, the garden registration process will ensure that both the physical owner of the raspberry pi, as well as the registered user the garden is being registered to, are aware of the registration. The pi will be confirmed by requiring an install package to be downloaded and run as well as the user’s username to be entered into the pi. The user will be required to log into the web page to confirm the registration request initiated by the pi. Together these two constraints ensure that only the pi owner and account owner can register a given garden to a given user. This shows data integrity since it means that invalid garden-user pairings can not be added to the database. Secondly, once a garden has been registered, the garden’s unique id will be stored among other information in the connection_information table. All other data about the garden stored in other tables, such as sensor readings in the sensor_data table, will have a garden_id column which is a foreign key referencing the garden_id column of the connection_information table. This constraint ensures that any other garden-related data added to the database must reference an existing garden. This further ensures data integrity by disallowing extraneous data from being added to the database. Furthermore, this ensures that garden-related data in the database must be retrievable. This is true because the garden_id being referenced must be associated with a real user’s username in the connection_information table since the username comes from the registration process which involves the user logging in to the system. This means that gardens must be associated with an already registered user, meaning that when that user logs in, the system will be able to use their username to look up garden(s) associated with them, and then access any other garden data using the garden_id. Lastly, data uploaded from the raspberry pi will always be accompanied by the unique id generated during the registration process. This ensures that only the pi that went through the registration process can upload data to the database, further ensuring data integrity. 
   ### 4.3 Software Quality Attributes 
   #### 4.3.1 Adaptability
The system will be adaptable in order to be able to function correctly regardless of location, plant choice, or other garden-specific factors. One way this is achieved is though the hardware specifications. The sensors and watering system are flexible to be able to apply to a range of garden sizes. Specifically, the system should function for gardens sized 100 to 300 square feet . Another aspect of adaptability lies in the ability for one user to control multiple garden systems. This allows for further adaptability since one user can have multiple systems and each could be responsible for small gardens or parts of a larger garden. Specifically, the system should support one user having an arbitrary number of gardens registered to them, and each individual garden should maintain the same level of functionality as if the user only had one garden. 
   #### 4.3.2 Interoperability 
Interoperability will be important for this system, since several different subsystems will need to communicate with each other in a secure, predictable manner. The subsystems involved will be the webpage, server back end, database, and the sensor suite. Interoperability will be achieved in different ways for each connection between subsystems. The connection from the server to the database will do this through data constraints. The database will receive information locally through the server backend. The database will ensure normalcy through constraints which will ensure that the server can not push invalid or inaccessible data. The server backend will access data in the database locally through SQL queries. The webpage will take in input from the user and go through the server backend locally to request information from either the database or send information to the sensor hardware. Explicitly, the user will obtain or send information first by going through the web page, which will then send requests to the appropriate subsystem through the server backend. Lastly the sensor hardware will communicate with the raspberry pi locally, which will then send HTTP requests to the server backend. The raspberry pi will receive information from the server backend through a Java WebSocket.