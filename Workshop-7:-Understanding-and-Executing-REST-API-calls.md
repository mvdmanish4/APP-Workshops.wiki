## Introduction to the root project

Ensure the project is set up as mentioned here: <br/> https://github.com/mvdmanish4/APP-Workshops/wiki/Workshop-6:-Installation-&-Project-Setup

### Understanding the structure of the root project

**1. exceptions** <br/>
This package pertains to the exceptions that are raised at an application level.

   * **AppBadRequestException**: <Exception as explained below with HTTP Bad Request Exception, but at an application level>
   * **AppException**: Base class that defines the structure of the application exception being caused. 
   * **AppInternalServerException**: <Exception as explained below with HTTP Internal Server Exception, but at an application level>
   * **AppNotFoundException**: <Exception as explained below with HTTP App Not Found Exception, but at an application level>
   * **AppUnauthorizedException**: <Exception as explained below with App Unauthorized Exception, but at an application level> 

**2. http** <br/>
This package contains key properties required to create HTTP requests and responses.
   * **exceptions**
		* **ErrorModel**: This class defines the structure of the HTTP exception being caused.
   		* **HttpBadRequestException**: The 400 Bad Request Exception is an HTTP response status code that indicates that the 
          server was unable to process the request sent by the client due to invalid syntax. 
   		* **HttpInternalServerException**: The 5OO Internal Server Exception is returned by the server when the server encounters an unexpected condition that prevented it from fulfilling the request from a client. It is the general catch-all error when the server throws an exception. It is the error message when no more specific error message is suitable.
   		* **HttpNotFoundException**: The 404 Not Found Exception is to indicate that the browser was able to communicate with a given server, but the server could not find what was requested.  
   		* **HttpUnauthorizedException**: The 401 Unauthorized Exception is an HTTP response status code indicating that the request sent by the client could not be authenticated.
   * **interfaces** 
   		* **HttpInterface**: Base class that defines the type of exceptions that can be caused as a result of the HTTP Interfaces defined.
   		* **MainHttpInterface**: Root path, the first interface that loads every time the project is executed.  
   		* **UserHttpInterface**: Details the endpoints that are supported by the resource "User".
   * **responses**
        * **AppResponse**: This class defines the structure of the response being returned.  
   * **utils**
		* **CORSFilter**: CORS (Cross Origin Resource Sharing) is a mechanism supported by W3C to enable cross-origin requests in web-browsers. CORS requires support from both browser and server to work. <Refer to the comments in the code to understand the request/response properties set for this project>. 
   		* **Patch**: Jersey does not support the header "PATCH". This interface defines the access method "PATCH".
   * **AppApplication**:
     This class is being referenced in the "web.xml" file and is the basis for the execution of the project.

**3. managers** <br/>
This package contains all the actions associated with a resource. (Ex: Create, Update or Delete a resource).

   * **Manager**: Base class that defines the application-level exceptions that can be caused.
   * **UserManager**: Associated with the UserHttpInterface, this class has methods that interact with MongoDB and perform actions depending on the type of request. 

**4. models** <br/>
This package contains a list of all resources and their respective member attributes. 

   * **User**: The structure and attributes/properties supported by a resource are defined here. The attributes/properties should at the least have all the fields defined as a part of the collection in the database. 

**5. utils** <br/>
This package has a list of all actions and constants required across the whole project.

   * **AppLogger**: This class supports the logging required for the project.
   * **Config**: List of all constants used across the project.
   * **MongoPool**: This class is responsible for creating a connection with MongoDB.

## Querying using Postman

Ex: POST request
* Use the dropdown to the left of "Enter request URL". Change the method type to "POST". 
* Right beneath the "Enter request URL" input box, choose the tab "Body".
* Choose "raw" and change the type to "JSON".
* Provide the body as shown below.

![](https://cdn1.imggmi.com/uploads/2019/10/8/5989968c0ad2c2693fa68e4b2599ac1c-full.png)

* Hit Send and review the response to check the status of the request. 


## Executing root project - API Calls

Run your project and use Postman to execute the API calls.

### 1. POST (Insert)

**Sample Request** <br/>

URL: http://localhost:8080/api/users <br/>
Body: <br/>
```
{ 
 "username": "Bill Gates",
 "password": "bill123",
 "email": "bill@outlook.com"
}
```
**Sample Response** 
```
{
    "data": "Insert Successful",
    "httpStatusCode": 200,
    "success": true
}
```
### 2. GET (Select)

**Sample Request** <br/>

URL: http://localhost:8080/api/users <br/>
Body: N/A <br/>

**Sample Response** 
```
{
    "data": [
        {
            "email": "bill@outlook.com",
            "id": "5d903eb9edbd951ef662c298",
            "password": "bill123",
            "username": "Bill Gates"
        }
    ],
    "httpStatusCode": 200,
    "success": true
}
```

### 3. GET (Select Single Document)

**Sample Request** <br/>

URL: http://localhost:8080/api/users/5d903eb9edbd951ef662c298 <br/>
Body: N/A <br/>

**Sample Response** 
```
{
    "data": [
        {
            "email": "bill@outlook.com",
            "id": "5d903eb9edbd951ef662c298",
            "password": "bill123",
            "username": "Bill Gates"
        }
    ],
    "httpStatusCode": 200,
    "success": true
}
```

### 4. PATCH (Update)

**Sample Request** <br/>

URL: http://localhost:8080/api/users/5d903eb9edbd951ef662c298 <br/>
Body: <br/>
```
{
"username":"billgates",
"password":"check",
"email":"test@outlook.com"
}
```
**Sample Response** 
```
{
    "data": "Update Successful",
    "httpStatusCode": 200,
    "success": true
}
```
### 5. DELETE (Delete)

**Sample Request** <br/>

URL: http://localhost:8080/api/users/5d903eb9edbd951ef662c298 <br/>
Body: N/A <br/>

**Sample Response** 
```
{
    "data": "Delete Successful",
    "httpStatusCode": 200,
    "success": true
}
```
## Next Steps...
Complete the assignment here: <br/>
https://github.com/mvdmanish4/APP-Workshops/wiki/Workshop-7:-Lab-Exercise


