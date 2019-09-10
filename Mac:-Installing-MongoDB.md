## Check if Mongo is already is installed
Ref: https://canvas.cmu.edu/courses/10815/pages/installing-mongodb

If you get the following, mongo is either not installed at all, or maybe installed in a folder without global access. 

**$ mongo<br>**
**-bash: mongo: command not found<br>**
**$<br>**

If you get the following, mongo is already installed.

**$ mongo<br>**
**MongoDB shell version v4.2.0<br>**
**connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb<br>**
**Implicit session: session { "id" : UUID("e96b580f-d723-433c-a9e0-dba485398bcb") }<br>**
**MongoDB server version: 4.0.8<br>**
**...<br>**
**...<br>**
**improvements and to suggest MongoDB products and deployment options to you.<br>**

**To enable free monitoring, run the following command: db.enableFreeMonitoring()<br>**
**To permanently disable this reminder, run the following command: db.disableFreeMonitoring()<br>**
**---<br>**

**><br>**

## Pre-requisites for Installation
1. Remove any previously downloaded MongoDB installation files and directories. We will install everything from scratch.<br>
2. You will lose any previously created databases. <br>
Make sure Homebrew is on your computer. [https://github.com/mvdmanish4/APP-Workshops/wiki/Mac:-Installing-Homebrew](Click here to check). 

## Installing MongoDB

Install MongoDB Tap first, by running the following command. If this tap is already installed, it will simply return without printing anything. If homebrew has been just installed or is outdated, you may first see brew updating itself before installing the tap. This update may some times take a few minutes. 

**$ brew tap mongodb/brew<br>**
**==> Tapping mongodb/brew<br>**
**Cloning into '/usr/local/Homebrew/Library/Taps/mongodb/homebrew-brew'...<br>**
**remote: Enumerating objects: 13, done.<br>**
**remote: Counting objects: 100% (13/13), done.<br>**
**remote: Compressing objects: 100% (8/8), done.<br>**
**remote: Total 13 (delta 5), reused 6 (delta 3), pack-reused 0<br>**
**Unpacking objects: 100% (13/13), done.<br>**
**Tapped 6 formulae (45 files, 59.9KB).<br>**
**$<br>**

Check your taps with the following command. Make sure you see mongodb/brew

**$ brew tap<br>**
**homebrew/core<br>**
**mongodb/brew<br>**
**$<br>**

Next, install MongoDB Community Edition with the following command

**$ brew install mongodb-community<br>**
**==> Installing mongodb-community from mongodb/brew<br>**
**==> Downloading https://fastdl.mongodb.org/osx/mongodb-macos-x86_64-4.2.0.tgz<br>**
**######################################################################## 100.0%<br>**
**==> Caveats<br>**
**To have launchd start mongodb/brew/mongodb-community now and restart at login:<br>**
**brew services start mongodb/brew/mongodb-community<br>**
**Or, if you don't want/need a background service you can just run:<br>**
**mongod --config /usr/local/etc/mongod.conf<br>**
**==> Summary<br>**
**🍺 /usr/local/Cellar/mongodb-community/4.2.0: 21 files, 272.3MB, built in 32 seconds<br>**
**$<br>**

You can now see MongoDB in your list of services

**$ brew services list<br>**
**Name Status User Plist<br>**
**mongodb-community stopped<br>**
**$<br>**

To run MongoDB, use the following command. You can use the second command below to verify it is running.

**$ brew services run mongodb-community<br>**
**==> Successfully ran `mongodb-community` (label: homebrew.mxcl.mongodb-community)<br>**
**$ brew services list<br>**
**Name Status User Plist<br>**
**mongodb-community started app /usr/local/opt/mongodb-community/homebrew.mxcl.mongodb-community.plist<br>**
**$<br>**

You can now connect to MongoDB using the mongo client

**$ mongo<br>**
**MongoDB shell version v4.2.0<br>**
**connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb<br>**
**Implicit session: session { "id" : UUID("f4b55000-f222-4947-ba16-1c60882f5fe5") }<br>**
**MongoDB server version: 4.2.0<br>**
**Welcome to the MongoDB shell.<br>**
**For interactive help, type "help".<br>**
**...<br>**
**...<br>**
**The monitoring data will be available on a MongoDB website with a unique URL accessible to you<br>**
**and anyone you share the URL with. MongoDB may use this information to make product<br>**
**improvements and to suggest MongoDB products and deployment options to you.<br>**

**To enable free monitoring, run the following command: db.enableFreeMonitoring()<br>**
**To permanently disable this reminder, run the following command: db.disableFreeMonitoring()<br>**
**---<br>**

**> show dbs<br>**
**admin 0.000GB<br>**
**config 0.000GB<br>**
**local 0.000GB<br>**
**><br>**

You can stop MongoDB as below

**$ brew services stop mongodb-community<br>**
**Stopping `mongodb-community`... (might take a while)<br>**
**$ brew services list<br>**
**Name Status User Plist<br>**
**mongodb-community stopped<br>**
**$<br>**

To have MongoDB start automatically when your Mac boots, issue the following command

**$ brew services start mongodb-community<br>**
**==> Successfully started `mongodb-community` (label: homebrew.mxcl.mongodb-community)<br>**
**$ brew services list<br>**
**Name Status User Plist<br>**
**mongodb-community started app /Users/app/Library/LaunchAgents/homebrew.mxcl.mongodb-community.plist<br>**
**$<br>**


