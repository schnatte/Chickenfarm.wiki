### Table of Contents  
[Apache](#Apache)  
[Activate_I2C](#Activate_I2C)  
[Webcam](#Webcam)
[Autostart](#Autostart)  
[fff](#fff)  
[fff](#fff)
[fff](#fff)
***
#Apache

To enable .htaccess files goto the apache2.conf file and change AllowOverride None to AllowOverride All to enable usage.

<Directory /var/www/>
  Options Indexes FollowSymLinks
  AllowOverride All
  Require all granted
</Directory>


Generate a .htaccess file and store it to the folder you want to protect.

Generate .htpasswd file with apache2 command

`sudo htpasswd -c /var/www/html/chickenfarm/config/.htpasswd pi`

Then restart Apache:

`sudo service apache2 restart`

Generate new folder in the www space. goto /var/www/html and generate new folder with.
`sudo mkdir chickenfarm`  

***
#Activate_I2C

`sudo raspi-config`

![Pi config Interface](https://github.com/schnatte/Chickenfarm/blob/master/Images/PIconfiginterface.png)


got to point: 5 Interfacing Options and enable I2C Interface
Click OK and after Finish.

***
#Webcam

Before all shutdown your PI and connect your camera module to your CSI port.

To activate the CSI port you have to config this in the raspberry config. Either you have a own option for the camera or you have to go to point5 Interfacing Options.

`sudo raspi-config`

After the activation you have to reboot your pi. You an make a little test with raspistill and take a photo. For working as a Webcam with a lifestream I choose the tool motion. The tool motion support either an USB or a PI camera connected over the CSI port.

`sudo apt-get install motion -y`

the following package is also needed

`wget https://github.com/ccrisan/motioneye/wiki/precompiled/ffmpeg_3.1.1-1_armhf.deb`

`sudo dpkg -i ffmpeg_3.1.1-1_armhf.deb`

and this one

`sudo apt-get install curl libssl-dev libcurl4-openssl-dev libjpeg-dev libx264-142 libavcodec56 libavformat56 libmysqlclient18 libswscale3 libpq5`

If a USB CAM is connected you can check with

`lsusb`

if the cam is connected and recognized. With the following command you will see a list with all connected video devices.

`ls /dev/video*`

If you have connected a PI cam you have to do the following, even better in the autostart handler to show the cam immediately.

`sudo modprobe bcm2835-v4l2`

For automatically start after reboot do the following:
Goto the motion configuration file in

`sudo nano /etc/init.d/motion`


and add the following line:

`sudo modprobe bcm2835-v4l2`

For the configuration execute the following command to see the details:

`v4l2-ctl -V`

my output was the following:
Format Video Capture:
	Width/Height  : 1024/768
	Pixel Format  : 'JPEG'
	Field         : None
	Bytes per Line: 0
	Size Image    : 786432
	Colorspace    : JPEG (JFIF/ITU601)
	Flags         :

Now we have to configure the motion cons file

`sudo nano /etc/motion/motion.conf`

Change the following
`
>############################################################
># Daemon
>############################################################
># Start in daemon (background) mode and release terminal (default: off)
>daemon on
>
>############################################################
># Live Stream Server
>############################################################
># Restrict stream connections to localhost only (default: on)
>stream_localhost off
>
>############################################################
># Snapshots (Traditional Periodic Webcam File Output)
>############################################################
># Target base directory for pictures and films
># Recommended to use absolute path. (Default: current working directory)
># target_dir /var/lib/motion
>target_dir /home/pi/Monitor
>
>###########################################################
># Capture device options
>############################################################
>v4l2_palette 9
># Image width (pixels). Valid range: Camera dependent, default: 352
>width 1024
># Image height (pixels). Valid range: Camera dependent, default: 288
>height 768
># Maximum number of frames to be captured per second.
># Valid range: 2-100. Default: 100 (almost no limit).
>framerate 10`

Save the file and activate the demon:

`sudo nano /etc/default/motion`

set the no to yes
# set to 'yes' to enable the motion daemon

#start_motion_daemon=no
start_motion_daemon=yes

Save and Exit

Now the folder for storage needs to be created
`mkdir /home/pi/Monitor
sudo chgrp motion /home/pi/Monitor
chmod g+rwx /home/pi/Monitor`
and now the service can be started:
`sudo service motion start`

***
#Autostart

`sudo nano /etc/rc.local`

>#!/bin/sh -e
>#
># rc.local
>#
># This script is executed at the end of each multiuser runlevel.
># Make sure that the script will "exit 0" on success or any other
># value on error.
>#
># In order to enable or disable this script just change the execution
># bits.
>#
># By default this script does nothing.

># Print the IP address
>_IP=$(hostname -I) || true
>if [ "$_IP" ]; then
>  printf "My IP address is %s\n" "$_IP"
>fi
>
>./home/pi/chickenfarm/chickenfarm #Start Chickenfarm
>
>exit 0

***
#Timezone

The Timezone can be changed with tzdata
First the continent and after the capital (Berlin for Germany) needs to be entered.

`sudo dpkg-reconfigure tzdata`  

***
