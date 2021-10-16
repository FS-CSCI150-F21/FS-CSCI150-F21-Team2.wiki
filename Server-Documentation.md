# Server Functionality:

> **ID: SF1**  
> Title: User Registration  
> Description: Register a New User and Save their info in the database.  
> Dependencies: None

> **ID: SF2**  
> Title: User Login  
> Description: Allow a user to Login and Maintain a session that allows them access to their private data.  
> Dependencies: SF1  

> **ID: SF3**  
> Title: User Control  
> Description: Allow the user to send control signals to their garden via the User Interface, directed through the server  
> Dependencies: SF1, SF5  

> **ID: SF4**  
> Title: User Logout  
> Description: Allow the user to logout of their session, preventing any unauthorized access to their data from that machine.  
> Dependencies: SF2  

> **ID: SF5**  
> Title: Garden Registration  
> Description: Allow the user to register a garden with their account.  
> Dependencies: SF1  

> **ID: SF6**  
> Title: Garden Data  
> Description: Allow the user to view the saved data pertaining to their registered gardens.  
> Dependencies: SF2  


## Elaboration:


### User Registration:
_Story:_ A user should be able to register for an account using an unique username and password of sufficient complexity. This complexity should be standard to: At least 8 characters, 1 or more uppercase characters, 1 or more lower case characters, and 1 or more special characters.

_Dev Notes:_ The user shall enter their password TWICE, to ensure correctness. Passwords will be scanned and cleaned of any SQL characters, most likely using Jsoup. The username will then be checked for completeness. The password will then be checked for satisfactory complexity. Finally the password will be salted and hashed using an approved hashing algorithm. Once this is complete, both the username and password will be saved into the database. The salt to be used with the password will most likely be saved in the application.properties file, or the application.yaml file and NOT stored on github.


### User Login:

_Story:_ Users should be able to begin a session by entering in their Username and Password when prompted. After successful login, the user should be able to access their garden’s information. In the case of an unsuccessful login attempt, the user shall be notified that they entered incorrect information regarding their username and password. It shall be a vague error message, as this prevents malicious users from knowing which field was incorrect.


_Dev Notes:_ Both the Username and Password will be tested for SQL injection and scrubbed via Jsoup. The password submitted to the server will undergo the same salt and hashing algorithm as laid out in the User Registration section. The server will then search the database for the submitted username. Upon a successful search, the server will retrieve the corresponding password, and compare it to the salt and hashed password submitted by the user. If they are equal, a user Session will be started on the server. The server will also send back a json containing {sessionActive: true}, to indicate to the front end, that they were successfully logged in and a session was started.


### User Control:

_Story:_ The user should be able to request a live snapshot of the data being recorded, as well as be able to manually turn the water on or off. By default, the user should be able to view the latest recorded data from their garden. The user should also be able to request historical data. That is, they should be able to access all previously recorded data as well.

_Dev Notes:_ A post request will have to be made to the server for each of these actions. For clarity, these actions mean, Viewing the Latest Saved Data, Viewing A Live Snapshot of the data, Viewing Historical Data, and manually turning the water on or off. With the exception of the last action, all actions are regarding accessing data, therefore these Posts requests may be made to the same API endpoint. To Post request must contain a JSON containing the fields id and option: ie { id: “(example UUID)”, option: ‘live’}. The option field can contain one of 3 values:
Latest, Live, or History. For the History option, a start and end field must also be included, and these have to denote the start and end of the range of data being requested. 
Example:  
```json
{  
  "id":"csd8-ski9-aala-00a9",  
  "option":"history",   
  "start":"2021-10-11T06:05:22+00:00",  
  "end":"2021-10-15T06:05:22+00:00"  
}  
```
  
All responses from the server will contain a JSON containing a list of all the requested data.
For the Water On/Off signal, the Post Request must be made to another API endpoint (TBD). This request will contain 2 fields, 1 for id, and 1 containing the desired state of the water as a boolean value. True denotes the water should be on, while false denotes the water to be turned off. 
Example:  
```json
{  
 "id":"csd8-ski9-aala-00a9",  
 "wateractive":"false"  
}  
```
In the case of a “Live” option, or a Water On/Off request, the server then retrieves the Raspberry Pi’s address using the provided UUID, and relays the request to the garden. The raspberry pi then determines the appropriate course of action, and returns a response accordingly. This response to the server is then relayed to the user.
All requests sent to the garden will be via a Java “Socket”, which requires a Host name, and a Port number to work.


### Garden Registration:

_Story:_ The user shall be able to register a garden with their user account. To do so, the user will start by submitting a “registration request” from their garden's physical board, the Raspberry Pi. To do so, they will select “Registration” and enter the username and password they registered their account with. Then the user would be able to select “Register Garden” from their online account, and be presented with a list of all “unregistered” gardens that have submitted registration requests with their login info. The user will then be able to select which garden(s) they wish to complete registration for. Upon doing so, the garden will then fully be registered and the user can access the information about that garden.

_Dev Notes:_ The User started by sending a registration request from the raspberry pi to the server. The server will verify the username and password, after SQL scrubbing is complete via JSoup, and the password salted and hashed. Upon verification,  The Host Name and Port Number will be pulled from the Request. An UUID will be generated and all information about the garden will be saved. The information saved will be:
Username: (String)
UUID: (String)
Host Name: (String)
Port Number: (int)
Registered: False
“False” in the registered field denotes that the garden has not been registered yet. When the user requests the list of unregistered gardens, only the gardens saved with their username and false in the Registered field will be presented. When the user confirms the registration for the desired garden, the Database is updated to reflect a “True” in the related Registered Field. Then the server will also send the UUID generated to the Raspberry Pi via the Host Name and Port Number. The Raspberry Pi should save the UUID number, and send it with every subsequent request under the “id” field of a json object. This UUID tells the server where to properly save the data to. On the occasion of an invalid UUID the server will throw an IllegalStateException with the message “Invalid Garden Id”.


### Garden Data:

_Story:_ The garden shall be able to send the data gathered by the sensor suite at a given time interval. The user will then be able to access this data. This data contains:
* Timestamp
* Ph Balance
* Soil Moisture
* Ambient Temperature
* Waterflow (Volume Per Second)
* Water Status (Is the water on or off)


_Dev Notes:_ The Raspberry Pi will send data at regular intervals via a Post Request. The REQUIRED data from each request is: The UUID, and a Timestamp. All other fields may be left blank. Other fields that can be included are:
phbalance (double)
soilmoisture (double)
temperature (double)
waterflow (double)
wateractive (boolean)

The Respective Database Table should look like:
|UUID|Timestamp|phbalance|soilmoisture|temperature|waterflow|wateractive|
|:----:|:---------:|:---------:|:------------:|:-----------:|:---------:|:---------:|
|dasd-asda-1d1d-asc1|"2021-10-16T06:05:22+00:00"|7.0|10.2|64|15|false|
  
  

The server will verify that the garden is registered and store the data respectively
The server will also update the garden information to maintain a current Host Name and port number to ensure that any signals will be able to reach the physical board.

## UML Dataflow Diagram
![A UML Dataflow Diagram for SmrtGrdyn Server](https://raw.githubusercontent.com/FS-CSCI150-F21/FS-CSCI150-F21-Team2/main/ServerDataflowUML.png)