# Welcome to the EngineeringClub wiki!

## Raspberry Pi

### Webserver Stuff
Mod-WSGI:
http://modwsgi.readthedocs.io/en/develop/user-guides/quick-configuration-guide.html

### Dependencies (for turning on LEDs, LCDs, motors, etc.)
https://www.raspberrypi.org/blog/gpio-zero-a-friendly-python-api-for-physical-computing/

### LCD
Follow the instructions here:
http://www.raspberrypi-spy.co.uk/2012/07/16x2-lcd-module-control-using-python/

That works.

From the pi, install git and download the script here via:

git clone https://github.com/jonathanhhb/EngineeringClub.git

Then edit /home/pi/.bashrc

and add a single line at the end:

/home/pi/EngineeringClub/showip.py
