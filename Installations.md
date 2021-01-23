Installations

##### Table of Contents  
[Apache Server](#Apache Server)  
[PHP](#PHP)  
[PI Control](#PI Control)
[WiringPI](#WiringPI)  
[NTP](#NTP)  
[FTP](#FTP)
[VNC](#VNC) 

#Apache Server
With the following command Apache will be installed:

`sudo apt-get install apache2dd`

After the installation which will take some minutes the function could be tested by browsing with your Internet Explorer to the IP Address of your raspberry. You will see the default home page of apache.

***
#PHP
To allow your Apache server to process PHP files, you'll need to install PHP5 and the PHP5 module for Apache. Type the following command to install these:

`sudo apt-get install php5 libapache2-mod-php5 -y`

To make Apache recognize the updated version you will need to restart Apache:

`sudo service apache2 restart`

***
#PI Control
With Pi Control you have the full information and status of your pi. Install with :

`curl https://pi-control.de/pic_installer | sudo bash`


***
#WiringPI
goto Gordons website: http://wiringpi.com/download-and-install/

***
#NTP
Normaly the NTP Tool is already installed on the PI. If not you can install it with the following command:

`sudo apt-get install ntp`

and restart to activate the Installation

`sudo /etc/init.d/ntp start`

***
#FTP

***
#VNC

***
