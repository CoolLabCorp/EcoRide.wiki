First of all you are going to have to install two things, if you do not have it installed already.

First one is the **Virtual Box**:
### Download Virtual Box ([https://www.virtualbox.org/wiki/Downloads](VirtualBox))
![Virtual Box Download](https://drive.google.com/uc?id=0B4ProIXK0KamNm1kX1o1dXB1czg)
### and go through its installation process:
![Virtual Box Installation](https://drive.google.com/uc?id=0B4ProIXK0KameFYxdDdaYXpRSVU)

***

Second one is the **Vagrant**:
### Download Vagrant ([https://www.vagrantup.com/downloads.html](Vagrant))
![Download Vagrant](https://drive.google.com/uc?id=0B4ProIXK0KamZm5LdjRDQ2llWWs)
### and go through its installation process:
![Vagrant Installation](https://drive.google.com/uc?id=0B4ProIXK0KamZnlsSXp4QWNXWG8)

***
### Checking vagrant installation
You might need to reboot your system after the installations.
To check if the installation went okay run _vagrant -v_ on the command line.

![vagrant -v](https://drive.google.com/uc?id=0B4ProIXK0KamalNnNzhjU0pVUTA)

***

### Getting the code to work
Clone this repo and navigate to the /api diretory
![Clone and Navigate to /api diretory](https://drive.google.com/uc?id=0B4ProIXK0KamZi1XbU1SYmcxbk0)

Turn the environment up by running _vagrant up_
![Vagrant Up](https://drive.google.com/uc?id=0B4ProIXK0KamaXZ0MURJX1I2SDg)

***

At this point we do not have any automate code to run the server, so you might run _vagrant ssh_ to enter the vagrant machine, navigate to the /vagrant directory and run _node server_ 
![node server](https://drive.google.com/uc?id=0B4ProIXK0KamLVBCN3pRUnpyUXM)

***
Now you can access the test content on you browser. Just go to [http://192.168.24.69:3000](Access to the API)
![Browser accessing the server](https://drive.google.com/uc?id=0B4ProIXK0KamMmhMTDZEcGNvWVU)