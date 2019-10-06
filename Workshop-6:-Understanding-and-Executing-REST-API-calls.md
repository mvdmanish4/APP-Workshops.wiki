## Introduction to the root project

Ensure the project setup as mentioned here has been completed: <br/> https://github.com/mvdmanish4/APP-Workshops/wiki/Workshop-6:-Installation-&-Project-Setup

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
   		* **HttpInternalServerException**: The 5OO Internal Server Exception returned by the server when the server encounters an unexpected condition that prevented it from fulfilling the request from a client. It is the general catch-all error when the server throws an exception. It is the error message when no more specific error message is suitable.
   		* **HttpNotFoundException**: The 404 Not Found Exception to indicate that the browser was able to communicate with a given server, but the server could not find what was requested.  
   		* **HttpUnauthorizedException**: The 401 Unauthorized Exception is an HTTP response status code indicating that the request sent by the client could not be authenticated.
   * **interfaces** 
   		* **HttpInterface**: Base class that defines the type of exceptions that can be caused as a result of the HTTP Interfaces defined.
   		* **MainHttpInterface**: Root path, the first interface that loads every time the project is executed.  
   		* **UserHttpInterface**: Details the endpoints that are supported by the resource "User".
   * **responses**
        * **AppResponse**: This class defines the structure of the response being returned.  
   * **utils**
		* **CORSFilter**: CORS (Cross Origin Resource Sharing) is a mechanism supported by W3C to enable cross-origin requests in web-browsers. CORS requires support from both browser and server to work. <Refer to the comments in the code to understand the request/response properties set to the project>. 
   		* **Patch**:
   * **AppApplication**:
     This class is being referenced in the "web.xml" file and is the basis for the execution of the project.

**3. managers** <br/>
This package contains all the actions associated with a resource. (Ex: Create, Update or Delete a resource).

   * Manager: 
   * UserManager: 

**4. models** <br/>
This package contains a list of all resources and their respective member attributes. 

   * User:  

**5. utils** <br/>
This package has a list of all actions and constants required across the whole project.

   * AppLogger:
   * Config:
   * MongoPool:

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
