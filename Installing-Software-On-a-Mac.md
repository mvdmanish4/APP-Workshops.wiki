### Installing Homebrew

### Installing MongoDB Community Edition

* Remove all previous references to mongodb
* Make sure you have homebrew installed
* Run `brew tap mongodb/brew`
* Run `brew info mongodb` to make sure mongodb is available on tap
* Run `brew install mongodb-community` to install mongdb
* Run `brew services start mongodb-community` to start mongodb and also set it up to run at startup
* Run `brew services stop mongodb-community` to stop mongodb and remove it from starting at startup

`
brew tap mongodb/brew
`