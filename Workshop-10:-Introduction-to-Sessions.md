Sessions Source Code: <br/> 
https://github.com/mvdmanish4/app-base-2019

In addition to the project structure mentioned [here](https://github.com/mvdmanish4/APP-Workshops/wiki/Workshop-7:-Understanding-and-Executing-REST-API-calls). The following classes have been added:
* **SessionHTTPservice:** Contains the endpoint required to create a session. 
* **SessionManager:** Associated with SessionHTTPservice, this class contains the logic required to create session token.
* **Session:** Attributes of the virtual resource "Session" is mentioned here.
* **APPCrypt:** Contains the logic for encryption and decryption of session tokens.

For the source code provided, PATCH method for the resource "User" has the sessions functionality enabled. <br/>
Ex:<br/>

a) Create a session token as shown below: <br/>
![test](https://i.ibb.co/j6K4jdp/Screen-Shot-2019-10-28-at-5-08-26-PM.png) <br/>

b) Use the session token as part of the PATCH request to authorize the User. <br/> 

Add the generated token from "step a" to the request header as shown below: <br/>    
![](https://i.ibb.co/xj4gzds/Screen-Shot-2019-10-28-at-5-14-00-PM.png)<br/>

Create a request as follows:<br/>
![](https://i.ibb.co/HKK4NKx/Screen-Shot-2019-10-28-at-5-14-22-PM.png)
