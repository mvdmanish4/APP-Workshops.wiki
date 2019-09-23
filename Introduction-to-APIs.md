## Essentials for Building REST API
* Database
* Application Server
* Development Environment
* Testing

## Application Server
* Listens to the network for HTTP requests and responds to them.
* Understand Java classes and know which classes to invoke for what type of requests. 

## Apache Tomcat
* Tomcat hosts our Java web applications.
* It uses Jersey to interpret our REST classes.

## Hands-on Tomcat 
* First make sure you have JDK8 on your machine
* Mac Installation: http://www.codebind.com/mac-osx/install-apache-tomcat-mac-os-x/
* Setting default user and password: https://serverfault.com/questions/340569/how-to-change-default-user-and-password-for-tomcat

Access: http:/localhost:8080/manager

## Load Data for your API
* Open a terminal
* Go to the “resources” folder of your project in a terminal (“cd” to it)
* Type “mongo add-driver.js”
* Use mongo shell to check that data is loaded
    * “use APP2019_Workshop5”
    * “db.driver.find()”

## Setup Postman
* Download: https://www.getpostman.com/downloads/ 



