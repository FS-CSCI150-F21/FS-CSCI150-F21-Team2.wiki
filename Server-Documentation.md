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

_Story:_ The user shall be able to register a garden with their user account. They will be able to send a "Registration Request" from the garden control module aka the Raspberry pi, to the server. They will then be able to login to their account and confirm registration.

_Dev Notes:_ The user will submit their username to the server using the raspberry pi. The the Pi will return a "registration id", which
the user will then need to save, and use for registration confirmation. To confirm registration, the user must login and enter the 
registration id they were given under the registration tab. The registration request will only stay active for 5 minutes, after that it is dropped from the server, and the user will have to try again.
To implement this, When the user submits their user name, the server will complete the following steps:  
* 1. Generate a UUID for the gardenId  
* 2. Store the Registration Request using the registration id, username, and gardenId  
* 3. Pull the connection information from the request, eg the host name and port number  
* 4. Store the connection information using the gardenId, username, host name, and port number  
* 5. Start a 5 minute timer  
* 6. After 5 minutes, drop the registration request and the corresponding garden connection information iff the registration request has not already been dropped.  

The user then confirms registration by entering in the registration id. The upon receiving the registration id, the server will then verify the request belongs to the logged in user. Then the server will pull the registration request, and add the gardenId field from it. The server then adds this gardenId to the User's account under registeredGardens. Once this is complete the server then drops the registration request from the server. Doing so will prevent the previous process from dropping the connection information. 
The registration request body will be in json format as follows:
```json
{  
 "piId":"csd8-ski9-aala-00a9",  
 "username":"someUsername"  
}  
```
The registration confirmation request body will also be in json format as follows:
```json
{  
 "piId":"csd8-ski9-aala-00a9"  
}  
```
NOTE: Upon user login, a session is begun on the server and that users information is stored until the session ends, there is no need to re-submit the username.
### Garden Data:

_Story:_ The garden shall be able to send the data gathered by the sensor suite at a given time interval. The user will then be able to access this data. This data contains:
* Timestamp
* Ph Balance
* Soil Moisture
* Ambient Temperature
* Waterflow (Volume Per Second)
* Water Status (Is the water on or off)


_Dev Notes:_ The Raspberry Pi will send data at regular intervals via a Post Request. The REQUIRED data from each request is: The UUID, and a Timestamp. Note the timestamp my be submitted as a long data type, and will be converted by the server into a DateTime format before storing. All other fields may be left blank. Other fields that can be included are:
humidity(double)
soilmoisture (double)
temperature (double)
waterflow (double)
wateractive (boolean)

The request will be an  HTTP Post Request, with a body in the json format as follows:
```json
{  
 "gardenId":"csd8-ski9-aala-00a9", 
 "timestamp": "1321543218513153" 
 "humidity":1.1,
 "soilmoisture": 5.0,
 "temperature": 24.0,
 "waterflow": 66.3,
 "wateractive": false
}
``` 

The Respective Database Table should look like:
|UUID|Timestamp|humidity|soilmoisture|temperature|waterflow|wateractive|
|:----:|:---------:|:---------:|:------------:|:-----------:|:---------:|:---------:|
|dasd-asda-1d1d-asc1|"2021-10-16T06:05:22+00:00"|7.0|10.2|64|15|false|
  
  

The server will verify that the garden is registered and store the data respectively
The server will also update the garden information to maintain a current Host Name and port number to ensure that any signals will be able to reach the physical board.

## UML Dataflow Diagram
![A UML Dataflow Diagram for SmrtGrdyn Server](https://drive.google.com/uc?export=view&id=https://drive.google.com/file/d/1DpxZHIbCa0UKf9PexipQ-CIdE65dvTn6)