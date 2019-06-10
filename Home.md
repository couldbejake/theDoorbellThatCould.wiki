Welcome to the theDoorbellThatCould wiki!

The aim of this application is to:
- Alert users in channel to the doorbell ringing.
- Provide users with a picture of the doorbell ringer.
- Provide a gallery of the people who have rung the doorbell.
- Randomized messages for the same action.

We also plan on adding all suggestions, add them as an issue.

On the application layer the events are comepletely customizable, allowing for notifications if a button is pressed for example.

In our setup we use an button that's integrated into the shoe cupboard to take a picture in the case that someone we don't know is outside (or in an emergency situation).

Privacy is a big concern, so we've decided only to take pictures when the doorbell is pressed, furthurmore if you are using a Raspberry Pi Supported webcam, the light will turn on when taking an image.

This application requires the following dependencies:
- **A Raspberry Pi 2/3** (a, b, b+)
- **An Ethernet connection** (or optionally a WiFi connection)
- **A resistor of value 1k ohm** (depending on your doorbell setup)

Setup

# Step 1

Flash your Raspberry Pi with either **Raspbian Stretch** or **Raspbian Stretch lite**.

# Step 2

Install apache web server and PHP 6.0+

Reference: Use this guide to help you setup apache, and PHP:
https://howtoraspberrypi.com/how-to-install-web-server-raspberry-pi-lamp/

# Step 3

Clone this repository into /var/www/html/doorbell

# Step 4

Optionally create a CRONTAB job to automatically restart the script.

(more info coming soon)

# Step 5

Install Python 3.7, using the following

`wget https://www.python.org/ftp/python/3.7.0/Python-3.7.0.tar.xz`

`tar xf Python-3.7.0.tar.xz`

`cd Python-3.7.0`

`./configure`

`make -j 4`

`sudo make altinstall`

# Step 6

Setup a PUSHED account (this application will send a notification to the channel you create)

# Step 7

Go to your settings.json and keys and replace the default values in settings.json with the ones you find on the site.

# Step 8

Plug in your USB webcam.

[Supported Webcams](https://elinux.org/RPi_USB_Webcams) is a list of supported webcams, although despite mine not being on the list it still works. You can test fswebcam by typing `sudo fswebcam image.jpg` . If your webcam is supported a file should be saved to the directory named "image.jpg"

# Step 9

Connect your doorbell's bell to the raspberry pi using the following configuration:

![Circuit Diagram](https://i.imgur.com/oMOsFlq.png)

# Step 10

To run the script, type

`sudo python3 automate.py`