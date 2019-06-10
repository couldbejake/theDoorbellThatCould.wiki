Welcome to the theDoorbellThatCould wiki!

This application aims to provide users with a picture every time someone presses your doorbell.

This application requires the following dependencies:
- **A Raspberry Pi 2/3** (a, b, b+)**.
- **An Ethernet connection** (or optionally a WiFi connection)**.
- **A resistor of value 1k ohm** (depending on your doorbell setup)**.

#Setup

## Step 1  
Flash your Raspberry Pi with either **Raspbian Stretch** or **Raspbian Stretch lite**.



## Step 2

Install apache web server and PHP 6.0+

Reference: Use this guide to help you setup apache, and PHP:
https://howtoraspberrypi.com/how-to-install-web-server-raspberry-pi-lamp/

## Step 3

Clone this repository into /var/www/html/doorbell

## Step 4

Optionally create a CRONTAB job to automatically restart the script.

(more info coming soon)

## Step 5

Install Python 3.7, using the following

`wget https://www.python.org/ftp/python/3.7.0/Python-3.7.0.tar.xz`

`tar xf Python-3.7.0.tar.xz`

`cd Python-3.7.0`

`./configure`

`make -j 4`

`sudo make altinstall`

## Step 6

Setup a PUSHED account (this application will send a notification to the channel you create)

## Step 7

Go to your settings.json and keys and replace the default values in settings.json with the ones you find on the site.

## Step 8

Plug in your USB webcam.

[Supported Webcams](https://elinux.org/RPi_USB_Webcams) is a list of supported webcams, although despite mine not being on the list it still works. You can test fswebcam by typing `sudo fswebcam image.jpg` . If your webcam is supported a file should be saved to the directory named "image.jpg"

## Step 9

Connect your doorbell's bell to the raspberry pi using the following configuration:

![Circuit Diagram](https://i.imgur.com/oMOsFlq.png)

## Step 10

To run the script, type

`sudo python3 automate.py`