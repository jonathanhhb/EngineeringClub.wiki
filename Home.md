# Welcome to the EngineeringClub wiki!

## Raspberry Pi

### Webserver Stuff
Mod-WSGI:
http://modwsgi.readthedocs.io/en/develop/user-guides/quick-configuration-guide.html

    pi@raspberrypi:~ sudo apt-get install -y libapache2-mod-wsgi
    pi@raspberrypi:~ sudo nano vi /etc/apache2/apache2.conf
    pi@raspberrypi:~ sudo service apache2 restart

    WSGIScriptAlias /myapp /var/www/wsgi/myapp.wsgi

    pi@raspberrypi:~ sudo mkdir /var/www/wsgi
    pi@raspberrypi:~ sudo nano /var/www/wsgi/myapp.wsgi

### Dependencies (for turning on LEDs, LCDs, motors, etc.)
GPIO_ZERO: https://www.raspberrypi.org/blog/gpio-zero-a-friendly-python-api-for-physical-computing/

PIGPIO: http://abyz.co.uk/rpi/pigpio/python.html

    sudo pigpiod

From the pi, install git (if you don't already have it) and download the scripts here via:

    git clone https://github.com/jonathanhhb/EngineeringClub.git

(This copies my code to your local system.)

### LCD
Follow the instructions here:
http://www.raspberrypi-spy.co.uk/2012/07/16x2-lcd-module-control-using-python/

That works.

Now copy the "init_script" instructions from this page:

https://learn.adafruit.com/drive-a-16x2-lcd-directly-with-a-raspberry-pi/init-script

(copy that code, do the 'chmod', and the line below).
This makes it so your Pi displays the IP address on the LCD at boot.

### LED Control
Copy the led_switch.py file to /var/www/html/wsgi-scripts/

    cp led_switch.py /var/www/html/wsgi-scripts/

Give it execute permissions

    cd /var/www/html/wsgi-scripts/
    chmod +x led_switch.py
