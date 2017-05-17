Welcome to the Pytwitter wiki!

# Note to Self
## Environment
* OS:Ubuntu 16.04 LTS
* MongoDB:3.2.13
* python:3.6.0

## Installing MongoDB
### Import the public key used by the package management system
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
### Create a list file for MongoDB
"xenial" : my ubuntu version 

    sudo echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
### Reload local package database
    sudo apt-get update
### Install the MongoDB packages
    sudo apt-get install -y mongodb-org

Reference: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/