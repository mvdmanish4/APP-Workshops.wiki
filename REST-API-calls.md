## Postman
Download: https://www.getpostman.com/downloads/


## API Calls

Source code: https://github.com/cmu-mirakle2000/app-base-2019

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
