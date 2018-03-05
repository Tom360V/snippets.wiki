* download etcher
* download image: image_2017-10-11-Hassbian.zip
* Use etcher to flash image to sd-card
* create file named 'ssh' in root of ssd card
  * login to pi
  * change passwd
  * sudo apt-get update
  * sudo apt-get upgrade
  * sudo systemctl start install_homeassistant.service
  * sudo hassbian-config install duckdns
  * sudo hassbian-config install mosquitto
  * [Install Samba](Samba)
  * 
* copy configurations file (*.yaml) to homeassistant directory