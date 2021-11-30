# Smrt Grdyn | Garden Management System

## Group Members 
| Team Member | Role |
---|---
| Ryan Anderson | Team Lead, Back-end |
| Jose Torres | Embedded Systems |
| Noah Anderson | Database Schema Engineer, Back-end |
| Clay Freitas| Front-end |
| Jacob Whitlow | AI/ML, Embedded Systems |


## 1. **Introduction**
 Smrt Grdyn is a product that allows a user to remotely track and tend to their gardens health.

### 1.1 **Purpose**
>The purpose of this document is to document the required functionalities for the Smrt Grdyn Project. This document is for the 0.9 version of the >product. This document covers the main functionalities of the system as a whole, as well as some technical design aspects.

### 1.2  **Product Scope**
>The goal of this system is to allow users to be more informed about the health of their garden. By way of a sensor suite, this system provides >users with a set of data points that contain information about the health and status of their garden. These will be explored more in detail in >later sections. Smrt Grdyn also provides the user with some security and maintenance features, in the way of animal detection and automatic >watering. These will also be explained in more detail in later sections.

### 1.3  **Intended Audience and Document Overview**
>This document will serve as a guide for Clients (Professor)  and Developers (the squad) in understanding what this product offers to users. It >will discern all of the separate but interrelated functionalities, and provide a roadmap for developers to follow while building and\\or maintaining the system.

### 1.4    **Definitions, Acronyms and Abbreviations**
>**Animal Detection System:** This will refer to the Camera Sensor, OpenCV, and Speaker that is included with the physical devices that are installed at a physical garden.  
>  
>**Garden**: The term Garden will be used to refer to the sensor suite and raspberry pi that are installed at a physical garden, unless specified >otherwise.
>  
>**Sensor Suite**: This term will generally refer to  the Water Flow Meter, Humidity Sensor, Soil Moisture Sensor, Temperature Sensor, Water >Control Solenoid, and Raspberry Pi. There is a camera sensor included with all the other sensors, “Sensor Suite” will not be referring to this >unless otherwise specified.  

## 2 **Overall Description**

### 2.1  **Product Overview**
>Smrt Grdyn is a multi-functional garden monitoring system, designed for use with 100 - 300 sqft gardens. The main functionalities of this product >include: Garden Health Monitoring, Garden Security Monitoring, Automatic Watering. Each of these will be defined in detail later on. This product >can be split into 3 portions, the Client, Server, and Sensor Suite. All the data gathering is done by the physical sensors laid out in the garden, >and are then relayed to the Client(user)  via the server. The sensor suite will be described in detail later on. 

//Add High-level Overview image here

### 2.2    Product Functionality
> **Functional Requirements:**  
>
> * **FR1: User Registration**
>     * Description: Allow a user to register an account with Smrt Grdyn
>     * Dependency: FR3
> * **FR2: User Login**
>     * Description: Allow a user to login with their registered account
>     * Dependency: FR1, FR3
> * **FR3: Store User Account Information**
>     * Description: Provide a method to persist user account information used for login 
>     * Dependency: Database
> * **FR4: Garden Registration**
>     * Description: Allow a user to register a garden(s) with their account. 
>     * Dependency: FR1, FR15 
> * **FR5: Store Garden Information**
>     * Description: Store the connection information for registered gardens
>     * Dependency: FR15
> * **FR6: Measure Garden Health**
>     * Description: The sensors will take physical measurements, and translate those measurements into readable data.
>     * Dependency: Physical Sensors
> * **FR7: Store Garden Health Information**
>     * Description: The Garden Health Information will be saved with persistent storage for access later
>     * Dependency: FR15
> * **FR8: Viewable Garden Health Information**
>     * Description: Provide the Client with all the Garden Health information recorded by the sensor suite
>     * Dependency: FR 7
> * **FR9: Image Capture Upon Animal Detection**
>     * Description: A camera will be included with the sensor suite, it will be able to capture images when an animal is detected inside the garden
>     * Dependency: FR11
> * **FR10: Store Garden Images**
>     * Description: The images captured by camera included with the sensor suite will be able to be saved in persistent storage, for later access.
>     * Dependency: FR9
> * **FR11: Viewable Stored Images**
>     * Description: Allow the user to view any captured images taken by the animal detection system.
>     * Dependency: FR10
> * **FR12: Animal Detection**
>     * Description: The system will be able to detect when an animal crosses the garden border and enters into the garden.
>     * Dependency: Camera Sensor, OpenCV
> * **FR13: Automatic Watering**
>     * Description: Using data from the sensors, determine when the water should be on or off to promote best garden health
>     * Dependency: FR6
> * **FR14: User Controlled Watering**
>     * Description: Allow the user to remotely turn the water on or off, effectively overriding the automatic watering
>     * Dependency: FR15
> * **FR15: Garden to Server Communication**
>     * Description: Allow the Garden to send information to the server
>     * Dependency: Server Being Up
> * **FR16: Server To Garden Communication**
>     * Description: Allow the server to send certain control signals to the physical garden sensor suite.
>     * Dependency: FR5
> * **FR17: Notification upon animal detection**
>     * Description:  Upon animal detection, a notification will be sent to the user.
>     * Dependency: FR12, FR15
> * **FR18: Notification upon possible water leak**
>     * Description: Upon detection of a possible water leak, a notification will be sent to the user.
>     * Dependency: FR19
> * **FR19: Detect Water Leak**
>     * Description: Using the Garden Health information submitted to the server, determine if the soil moisture level is rising while the water is turned off
>     * Dependency: FR5, FR6, FR15
> * **FR20: Multiple Gardens**
>     * Description: User will be able to have One or More gardens connected to their user account
>     * Dependency: FR4
> * **FR21: Setting Default Garden**
>     * Description: User will be able to set which of their Registered Garden’s data they wish to see upon login.
>     * Dependency: FR4, FR21


### 2.3    **Design and Implementation Constraints**
>For all Diagrams, including Class, System and Use Case, the standard Unified Modeling Language will be used. The User Interface will be a web page >built on HTML CSS and Javascript. The “back-end” will be built on an Apache Tomcat server using the Spring Boot framework and the Java programming >language. Due to low budget, the server will be locally hosted on a developers computer. Access to the server will be made via a static ip address >and port number. For security purposes, all passwords will be salted and hashed using methods found in the Spring Security Framework. As user >accounts are created using Username instead of emails, unique usernames are required. The server will send information to a physical raspberry pi >board, due to lack of experience with connectivity, the raspberry pi must be reachable via a static ip and port number. 
>   
>The garden sensor suite will be connected to a central raspberry pi, per garden. To send and receive the appropriate data, the raspberry pi must >be connected to the internet. Due to the raspberry pi only allowing low power levels for operation, all software on board must make efficient use >of resources. Certain features, eg Animal Detection, will use a higher percentage of resources, thus other functions will have to be designed with >this constraint in mind.  
>  
>The raspberry pi has a limited number of Input and Output connections, thus scaling use for a larger garden is currently prohibited.


### 2.4    **Assumptions and Dependencies**  
  
> * The Sensors and Raspberry Pi will remain constant parts of the system
> * The Raspberry Pi will be internet connected
> * Garden will experience mostly fair weather
> * Spring Security Dependency won’t change salting and hashing algorithm
> * User allows Static IP and Port Forwarding for connection to Pi
> * Garden will be between 100 and 300 sqft
> * Each sensor works independently.
> * Database Server maintains 99% uptime or more

## 3 **Specific Requirements**  
  
### 3.1    **External Interface Requirements**

### 3.1.1    **User Interfaces**
> * Login/Registration  
//Insert Login/Registration wire-frame here

> * Dashboard  
//Insert Dashboard wire-frame here

> * Garden Registration  
//Insert Garden Registration wire-frame here

> * Notifications  
//Insert Notifications wire-frame here

### 3.1.2 **Hardware Interfaces**

**3.1.2.1 Sensors**
> An embedded Linux system (Raspberry Pi Zero W) will be used to control several IO (inputs and outputs) of the system to either collect data using sensors for our database or control the water valve for watering. The following is a list of the sensor suite used for the project:  
>
> * Camera: 5MP RASPBERRY PI CAMERA
> * Captured Images are JPG images
> * Water Control Valve: PLASTIC WATER SOLENOID VALVE
> * Signals are On/Off
> * Water Flow Sensor: WATER FLOW SENSOR YF-B3
> * Measure Flow in Liters/Second
> * This is a hall-effect sensor and is another analog device that will send information about how fast the water is going through the water lines.
> * Temperature Sensor: DS18B20 Temperature Sensor
> * Measures ambient temperature in Celsius
> * This specific sensor uses a one-wire data transmission model which the Raspberry Pi supports.
> * Soil Moisture Sensor: Capacitive Soil Moisture Sensor Module
> * Measure Soil Moisture in “bars”, one bar is equal in strength to the pressure of one atmosphere
> * A capacitive sensor, on the other hand, measures the change in capacitance, meaning it depends on a dielectric material in between two conducting plates


**3.1.2.2 Raspberry Pi**
>The main control point of the Physical Components is a Raspberry Pi. All the sensors will feed data to the Pi, and the Pi in turn sends that data >to the server.  
>Raspberry Pi Model: PI ZERO W BCM2835

**3.1.2.3 Sensors and Raspberry Pi Connectivity**
> All Sensors in the physical sensor suite will be transmitting data to the Raspberry Pi. The Raspberry Pi in turn will take readings of the sensors in given time intervals.
> Some of the sensors will require an Analog Input on the board like the water flow meter. To accomplish this, an additional ADC IC Chip like the ADS1115 will be used by connecting it to the I2C bus on the board. The I2C bus can also be used to expand the digital IO of the board.  

**3.1.2.4 User Input to Raspberry Pi**  

**3.1.2.5 Raspberry Pi and Server Connectivity**
> The raspberry pi is required to be connected to the internet. When required, the Raspberry Pi will submit HTTP Requests to the Server. For the Reverse Connection, the Raspberry Pi will be required to be connected via a Static IP address and Reserved Port. 


### 3.1.3    **Software Interfaces**

**3.1.3.1 Raspberry Pi**  

**3.1.3.2 Server**  

**3.1.3.3 Server and Raspberry Pi Connectivity**  

**3.1.3.4 Client and Server Connectivity**  

### 3.2 **Functional Requirements**

**3.2.1 FR1: User Registration**
>The user shall be able to register an account using the website. When the user arrives at the landing page of the website, they shall be greeted with a “Login/Register” form. The user will be able to select “Register” and be presented with the appropriate form. To register an account, the user will submit a Unique Username and A password containing at least 8 characters. The password will contain at least 1 uppercase, 1 lowercase, and 1 special character. If the Username meets the requirements of being unique, and the password contains the above, then their account will be registered, and they will be logged in.  
  
**3.2.2 FR2: User Login**
>Once a User has registered an account, they will be able to log in with the same Username and Password they have registered their account with. There is currently no way to change the user’s password, future versions may contain this feature. Once logged in, they will be directed to the dashboard page. Invalid information will result in an Error message displaying, informing the user that the information they entered is incorrect.  
  
**3.2.3 FR3: Store User Account Information**
>When a User successfully registers their account, or when they add a garden to their account, the server will save this information in persistent storage.   
  
**3.2.4 FR4: Garden Registration**
>A user will be able to Register a Garden (Physical Sensor Suite) with their account. To do so, the User will enter their Username at the Raspberry Pi installed at their physical garden. The Raspberry Pi will then generate a “Registration Id”. Then the Pi will send a Registration request to the server containing both the Username and “Registration Id”. Upon successful transmission, the User will be presented with the “Registration Id” created by the PI. The user will then save this ID. The user will then log in, and find the “Add Garden” page where they will be presented with an input box that asks for the Registration ID. The user will enter the Registration ID, and click submit. The server will receive this information and complete the Logical registration. The user is then prompted to enter a User Friendly name for their new garden. The User will enter their desired name, and this completes the Total registration process.  
  
**3.2.5 FR5: Store Garden Information**
The Garden Information refers to the Unique Garden ID, Host Name, Port Number, Registered User, and Garden Name that are associated with a Physical Sensor Suite (Garden). This information will be able to be persistently stored by the Server.  
  
**3.2.6 FR6: Measure Garden Health**
>In this context, Garden Health refers to the values measured by the Physical Sensor Suite. These values include: Soil Moisture, Humidity Surrounding the Garden, Ambient Temperature of the Air, Amount of Water flowing to the Soil, and a Status Indicator that is used to tell if the Water is On or Off. The physical sensor suite will be responsible for measuring all of these values.  
  
**3.2.7 FR7: Store Garden Health Information**
>All values measured from FR6 will be able to be persistently stored through the server for later access.    
  
**3.2.8 FR8: Viewable Garden Health Information**
>The User will be able to login and see the most recent data measured from the Physical Sensor Suite of their selected garden. They will also be able to view a range of past data presented in the form of a graph. The user will also be able to specify a specific range of data they would like to view, this will also be presented in a graph. Future plans include viewing a specific data point determined by the timestamp.  
  
**3.2.9 FR9: Image Capture Upon Animal Detection**
>The Camera sensor included with the Physical Components shall be able to capture an image when an animal is detected inside the garden boundary. It must not take a blank or black capture, but be an image that clearly depicts the contents.  
  
**3.2.10 FR10: Store Garden Images**
>All images captured by the Camera Sensor will be able to be persistently stored on the server for later use.  
  
**3.2.11 FR11: Viewable Stored Images**
>The captured images from FR10 will be able to be retrieved from the server and displayed for the user upon request. These photos will be accompanied by the “notification” they originated from.  
  
**3.2.12 FR12: Animal Detection**
>The Animal detection system will be able to visually detect when an animal has crossed the garden threshold. Upon detection, the system should capture and save an image to the server. Then a notification will be sent to the user. Future plans of this feature include the ability for the user to manually turn animal detection off when they enter their own garden.  
  
**3.2.13 FR13: Automatic Watering**
>A solenoid valve will be used to open and close a way for water to travel through the water lines. To add some safeguards to the system, the water flow meters will be used in series with the solenoid valves.   
   
**3.2.14 FR14: User Controlled Watering**
>When the User does not want the Water to be controlled by the system, they will have the option to turn it off. This will be done through the user’s account on the website. Under Settings, the user will be able to set the Automatic Watering Status to On or Off. Future plans include the user being able to deactivate Automatic watering for a set amount of time if they wish.  
  
**3.2.15 FR15: Garden to Server Communication**
>The installed Sensor suite will be able to routinely send information to the server without any interference from the user. The Sensor suite, 
or more specifically the Raspberry Pi, will have to have internet access to achieve this.  
  
**3.2.16 FR16: Server To Garden Communication**
>For the user to send signals to the Sensor suite, e.g. “Turning Water Off”, the server will have to retrieve relevant connection information to the Raspberry Pi. This includes things like the Host Name, and Port Number that the Pi listens for.  
  
**3.2.17 FR17: Notification upon animal detection**
>When an animal is detected, A notification will be generated. This notification includes the Day and Time of the Detection and the Image data.
The notification will be presented to the user when they next login.  
  
**3.2.18 FR18: Notification upon possible water leak**
>When a water leak is detected, a notification will be generated and stored. This notification will include the Day and Time the leak was detected, and Why the notification was generated. This notification will be presented to the user upon their next login.  
   
**3.2.19 FR19: Detect Water Leak**
>If the flow meters are detecting the flow of water in the lines but the solenoid valve is registering as off or closed, then something must be wrong in the system. This could mean a break in the waterline, a bad solenoid, or a reverse in polarity for the valves. If this is the case, a notification should be sent out to the user admin(s) requesting them to fix the issue as soon as possible.
  
## 3.3    **Use Case Model**

### 3.3.1    **Use Case: UC1 Smrt Grdyn User Access System**

// Add use case diagram here

> **Author** – Ryan Anderson  
>  
> **Purpose** - This diagram illustrates all the functionality directly available to the user. It does not contain any information about how the rest of the system works.   
>  
> **Priority** - This is the general use case of the system from a user perspective. It retains the highest priority for completion upon deployment.  
>  
> **Preconditions** - The user will have to have an internet connection, and have the sensor suite installed properly, before all functions in this use case are available. For data within a time range, a set time, e.g. 5 minutes, must have elapsed since the garden has been registered.   
>  
> **Post conditions** - The user will have a valid working account, and their installed sensor suite will be registered to their account. There will be at least 1 entry of data from the garden(sensor suite) to the server.   
>  
> **Actors** – Human, Client  
>  
> **Flow of Events**  
> **Basic Flow** - The user will register an account, and login. Then the user will register a garden(sensor suite) with their account. Once this is complete, then the user can either view their garden data, or make a control request.  

> Exceptions - If the garden(sensor suite) is not properly installed, the user will not be able to view their gardens data, or make control requests.   


## 4. **Non-Functional Requirements**
### **4.1 Performance Requirements**
> The main performance goals concern the response time when communicating between subsystems. Firstly, there is the communication stemming from the user interacting with the web page. The response time for any user request should not exceed 1 minute. These user requests include requests to display data, to take a data snapshot, to modify user attributes, and to add a new garden. In order to achieve this each connection between subsystems will need to meet performance goals. The response time for the server contacting the sensor suite through the raspberry pi should not exceed 30 seconds. Any query or push to the database from the server should not take longer than 10 seconds. Secondly, the entire system should not be unavailable for extended periods. Specifically, any portion of the online system should not be inaccessible for longer than 1 consecutive hour, and total downtime should not exceed 20 hours in any calendar month.  

### **4.2 Safety and Security Requirements**  
> The main focus of safety and security requirements are with password confidentiality and data integrity. Password data will be secured through a hashing and salting process. Concretely, salts will be added to a password and then it will be passed through the Bcrypt algorithm before being stored in the database. Passwords will not be stored in any other form throughout the system, meaning that plain text passwords can not be exposed through other data security flaws. Passwords will be further protected by constraints on the users passwords. Specifically, passwords must contain at least 8 characters, with at least one uppercase letter, one lower case letter, one symbol, and one number. This makes potential user passwords sufficiently complicated enough to deter brute force attacks.  
>  
> The system will ensure data integrity through database constraints, as well as other protective measures. First, the garden registration process will ensure that both the physical owner of the raspberry pi, as well as the registered user the garden is being registered to, are aware of the registration. The pi will be confirmed by requiring an install package to be downloaded and run as well as the user’s username to be entered into the pi. The user will be required to log into the web page to confirm the registration request initiated by the pi. Together these two constraints ensure that only the pi owner and account owner can register a given garden to a given user. This shows data integrity since it means that invalid garden-user pairings can not be added to the database. Secondly, once a garden has been registered, the garden’s unique id will be stored among other information in the connection_information table. All other data about the garden stored in other tables, such as sensor readings in the sensor_data table, will have a garden_id column which is a foreign key referencing the garden_id column of the connection_information table. This constraint ensures that any other garden-related data added to the database must reference an existing garden. This further ensures data integrity by disallowing extraneous data from being added to the database. Furthermore, this ensures that garden-related data in the database must be retrievable. This is true because the garden_id being referenced must be associated with a real user’s username in the connection_information table since the username comes from the registration process which involves the user logging in to the system. This means that gardens must be associated with an already registered user, meaning that when that user logs in, the system will be able to use their username to look up garden(s) associated with them, and then access any other garden data using the garden_id. Lastly, data uploaded from the raspberry pi will always be accompanied by the unique id generated during the registration process. This ensures that only the pi that went through the registration process can upload data to the database, further ensuring data integrity.  

### **4.3 Software Quality Attributes**  

### **4.3.1 Adaptability**  
> The system will be adaptable in order to be able to function correctly regardless of location, plant choice, or other garden-specific factors. One way this is achieved is though the hardware specifications. The sensors and watering system are flexible to be able to apply to a range of garden sizes. Specifically, the system should function for gardens sized 100 to 300 square feet . Another aspect of adaptability lies in the ability for one user to control multiple garden systems. This allows for further adaptability since one user can have multiple systems and each could be responsible for small gardens or parts of a larger garden. Specifically, the system should support one user having an arbitrary number of gardens registered to them, and each individual garden should maintain the same level of functionality as if the user only had one garden.  

### **4.3.2 Interoperability**  
> Interoperability will be important for this system, since several different subsystems will need to communicate with each other in a secure, predictable manner. The subsystems involved will be the webpage, server back end, database, and the sensor suite. Interoperability will be achieved in different ways for each connection between subsystems. The connection from the server to the database will do this through data constraints. The database will receive information locally through the server back-end. The database will ensure normalcy through constraints which will ensure that the server can not push invalid or inaccessible data. The server back-end will access data in the database locally through SQL queries. The webpage will take in input from the user and go through the server back-end locally to request information from either the database or send information to the sensor hardware. Explicitly, the user will obtain or send information first by going through the web page, which will then send requests to the appropriate subsystem through the server back-end. Lastly the sensor hardware will communicate with the raspberry pi locally, which will then send HTTP requests to the server back-end. The raspberry pi will receive information from the server back-end through a Java WebSocket.
