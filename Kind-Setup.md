* Welcome to the Kind wiki!

* To install Kind we need Pre-installations
* 1. Golang
* 2. Docker

* Install Golang:

* $ wget https://golang.org/dl/go1.15.2.linux-amd64.tar.gz

* $ tar zxf go1.15.2.linux-amd64.tar.gz -C /usr/local

* $ export PATH=$PATH:/usr/local/go/bin

* $ go version
* go version go1.15.2 linux/amd64

* $ export PATH=$PATH:/usr/local/go/bin

* Install Docker:

* Update the apt package index and install packages to allow apt to use a repository

* $ sudo apt-get update

* $ sudo apt-get install \
*     apt-transport-https \
*     ca-certificates \
*     curl \
*     gnupg-agent \
*     software-properties-common

* Add Docker’s official GPG key:

* $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

* Verify that you now have the key with the fingerprint

* $ sudo apt-key fingerprint 0EBFCD88

* pub   rsa4096 2017-02-22 [SCEA]
*       9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
* uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
* sub   rsa4096 2017-02-22 [S]

* Use the following command to set up the stable repository.

* $ sudo add-apt-repository \
*    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
*    $(lsb_release -cs) \
*    stable"

* INSTALL DOCKER ENGINE

*  $ sudo apt-get update
*  $ sudo apt-get install docker-ce docker-ce-cli containerd.io

* Verify that Docker Engine is installed correctly by running the hello-world image.

* $ sudo docker run hello-world



