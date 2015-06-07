#Software
The Software part consists of Raspberry Pi configuration and the script to toggle the GPIOs in the right way.

## Setup
The setup script (<git>/scripts/setup_raspberry.sh) does:
* install the Apache Webserver
* install PHP
* installs wiring Pi for GPIO access
* adds a gpio configuration startscript (<git>/scripts/gpio_access_rights.sh)
* adds the www-data user to the GPIO group
* copy the scripts from <git>/www to the apache www folder

## GPIO Definitions
To use other GPIOs you have to modify the gpio_access_rights.sh and the access_remote.sh scripts. 

## Other Products
To add your own products simply modify the _device_array_ in the velux.php script.
